# microvm API reference

The REST + SSE API served by `microvmd`. The contract is
[`api/openapi.yaml`](../api/openapi.yaml); the server's wire types and the SDKs are
generated from it, so when this page and the spec disagree, the spec wins. See
[The spec is the source of truth](../README.md#the-spec-is-the-source-of-truth) for
the conventions.

Every route needs a bearer token except `GET /v1/health`.

## Contents

- [Sandboxes and tasks](#sandboxes-and-tasks)
- [Endpoints](#endpoints)
- [Executions: start, then watch](#executions-start-then-watch)
- [Errors](#errors)
- [Idempotency and retries](#idempotency-and-retries)
- [Buying more time](#buying-more-time)
- [Tags](#tags)
- [Uploading a project](#uploading-a-project)
- [Seeding from a repo or a tarball](#seeding-from-a-repo-or-a-tarball)
- [Tenant storage policies](#tenant-storage-policies)

## Sandboxes and tasks

Two ways to run code, and the difference matters:

- **Sandbox**: you hold a VM and run commands in it. Creation fails when the node
  is full, so backpressure is yours.
- **Task**: you hand work to the queue. It never fails for capacity; it waits for
  a slot anywhere in the fleet.

Use a sandbox for several commands sharing state, a task for throughput.

## Endpoints

```
POST   /v1/sandboxes                                   create (optional name + get_or_create)
GET    /v1/sandboxes                                   list (cursor paginated), ?tag=k:v narrows it
GET    /v1/sandboxes/{sb}                              state + live stats
DELETE /v1/sandboxes/{sb}                              destroy, returns the final cost
POST   /v1/sandboxes/{sb}/extend                       buy more time, bounded from creation
POST   /v1/sandboxes/{sb}/suspend                      snapshot to disk, tear the VM down
POST   /v1/sandboxes/{sb}/resume                       boot a fresh VM from the snapshot

POST   /v1/sandboxes/{sb}/executions                   start a command, returns at once (tty optional)
GET    /v1/sandboxes/{sb}/executions                   list
GET    /v1/sandboxes/{sb}/executions/{exe}             output, even after the VM is gone
GET    /v1/sandboxes/{sb}/executions/{exe}/stream      SSE: replays, then follows
POST   /v1/sandboxes/{sb}/executions/{exe}/cancel      signal the process group
POST   /v1/sandboxes/{sb}/executions/{exe}/resize      resize a tty execution's window

POST   /v1/sandboxes/{sb}/files                        upload
POST   /v1/sandboxes/{sb}/files/batch                  upload up to 100, in order
POST   /v1/sandboxes/{sb}/dirs                         mkdir -p, for the empty one
GET    /v1/sandboxes/{sb}/files?path=...               download

POST   /v1/tasks                                       queue work
GET    /v1/tasks/{tsk}                                 status + result
GET    /v1/queue                                       depth + this node's slots
GET    /v1/images                                      what this node can run

GET    /v1/tenants                                     tenants with a storage policy (admin only)
GET    /v1/tenants/{tenant}                            a tenant's cap, policy and usage (admin only)
PUT    /v1/tenants/{tenant}                            set a tenant's storage cap and policy (admin only)

GET    /v1/health                                      liveness (no token)
```

Suspend and resume are described under
[Cold starts](../README.md#cold-starts) in the README, together with what snapshots
do not do yet.

## Executions: start, then watch

**Starting a command and watching it are two calls**, and the split earns its keep
twice. The execution belongs to its sandbox rather than to an HTTP request, so a
dropped connection no longer kills a running job. It used to, because the
request's context was the exec's context. And because output is buffered on the
host, the stream *replays from the beginning* before it follows: connecting late or
reconnecting after a blip loses nothing. A single create-and-stream call cannot
offer either.

How an execution ended is in its status; see
[Logs and statuses](../README.md#logs-and-statuses).

## Errors

Errors are one shape, always, including for routes that do not exist:

```json
{"error":{"type":"capacity_error","code":"node_at_capacity",
          "message":"This node has no free capacity. Retry shortly, or submit a task instead...",
          "request_id":"req_01JZ8QK3M4N5P6R7S8T9V0W1X2"}}
```

`type` is what to branch on: it says what to *do*. `capacity_error` is worth
retrying; `invalid_request_error` never is. No amount of parsing the message tells
you which you have.

## Idempotency and retries

**`Idempotency-Key` on every create.** A request whose reply is lost cannot be
known to have happened, so the caller's only options are to retry (and maybe run
the work twice) or not to (and maybe never run it). A key gives them a third: retry
and get the original answer. Reusing a key with a different body is an
`idempotency_error` rather than a silent replay of the wrong reply.

Four routes take no key and are still safe to retry, because repeating them is a
no-op by construction rather than by bookkeeping: `extend` never brings a deadline
forward, a file write is an overwrite, and `dirs` is `mkdir -p`. All three SDKs
retry them for that reason. Otherwise they would be the routes where a rate
limit's 429 reaches your code as a hard failure, which is to say the routes you
upload a project with.

## Buying more time

`POST /v1/sandboxes/{sb}/extend` pushes the TTL out, for work that turned out
longer than you guessed at create time. The alternative is creating a second
sandbox, which does not have the first one's state.

The new deadline is bounded by the host's maximum lifetime measured **from
creation**, never from now. That is the whole design: extension buys time and can
never buy immortality, so a caller heartbeating in a forgotten loop still ends up
with a sandbox that dies rather than a slot pinned for a week. Measured from now,
the bound would move with every call and the lifetime hostile code is held to would
stop existing.

Asking past the bound is a `400` naming the seconds that are left, not a silent
trim to the maximum: a caller told `200` for an hour they did not get plans for an
hour and finds out when their work is killed halfway. Read `expires` off the reply
either way. The request says how long you want; the reply says what you have.

It deliberately does **not** touch the idle timeout. A long TTL is not a reason to
keep an idle VM's memory reserved; nothing except running something is.

## Tags

`tags` on create, and a repeatable `?tag=key:value` on the list, ANDing so a second
tag narrows the page rather than widening it. At most 10 pairs, keys 64 bytes and
values 256. They are held for the sandbox's whole life, so the caps are the reason a
create call is not a way to park megabytes in the daemon's heap.

Two things they deliberately are not:

- **Not fleet-wide.** They are node-local, like the list they filter: this searches
  the sandboxes one node holds, not the fleet's, so finding a tagged sandbox across
  a fleet means asking each node.
- **Not configuration.** Nothing about them reaches the guest, which is what
  separates a tag from `env`. A tag names a sandbox; it does not configure one. That
  is also why tags are returned and `env` is not: a tag is a label, never a secret.

## Uploading a project

`POST /v1/sandboxes/{sb}/files/batch` writes up to 100 files in one request, and
`POST /v1/sandboxes/{sb}/dirs` creates a directory and its parents.

Validation is all-or-nothing and writing is not, because writing cannot be: there
is no unwriting the third file. So every entry is checked before the first byte
reaches the guest (a batch with one bad mode writes nothing), the files go in the
order given, and a batch that fails partway names the entry it stopped at. That
ordering is what lets you say which files landed. Each path may be named once,
since two entries for one path would report two sizes for one file.

`dirs` exists for the directory that stays empty: an upload already creates its
parents, so the only ones you have to ask for are the ones nothing is written into,
such as somewhere a command puts its output, or a layout a build tool expects before
it starts.

A transfer counts as activity, so staging a project for minutes without running
anything does not look idle. It used to: only executions touched the idle clock,
and the reclaim took the VM away mid-batch.

## Seeding from a repo or a tarball

`source` on create seeds the sandbox before the call returns, so the first
execution already has the project:

```json
{"image": "python",
 "source": {"type": "tarball",
            "url": "https://github.com/acme/widgets/archive/refs/tags/v1.2.3.tar.gz",
            "strip_components": 1}}
```

`{"type":"git","url":"...","ref":"main","credential_ref":"github-ci"}` clones
instead. Without `source`, getting code in is one request per file, or a clone
inside the guest, which needs `network: true`, is impossible for a
network-isolated sandbox, and puts your credential inside a VM that is untrusted by
design.

**The fetch happens on the host.** The daemon downloads the source, expands it, and
writes the tree in over the same file endpoints an upload uses. Nothing in the guest
reaches the network to do it, which is why it works with `network: false` and why a
private repository's token never enters the VM: the clone is host-side, only the
working tree is copied in, and `.git` is not written at all. `credential_ref` names
a credential the operator configured. The name travels; the secret does not.

**A credential is bound to a URL prefix, by the operator, and a `credential_ref`
outside it is refused.** Otherwise it would be a confused deputy: the map is shared
by every caller, so naming a credential on some other repository would spend the
operator's token on code they never handed over, and naming it on a host the caller
influences would hand over the token itself, since git offers its credential to
anything that challenges for one.

**It is off until an operator allowlists hosts**, with `-source-fetch` *and* at
least one `-source-allow-host`; either one missing refuses every source. That gate
is not paperwork, it is the feature. "Fetch this URL for me" hands a caller an
outbound request made by the daemon, and the daemon runs *outside* the firewall it
installs for its guests: nftables blocks RFC1918 and `169.254.169.254` for a
sandbox and protects nothing here. Since the caller then reads the result out of
their own sandbox, an unfiltered fetcher would be a full SSRF read primitive: the
host's LAN, the daemon's own API on loopback, and the cloud metadata service that
holds the host's identity. So it is https only, no proxy, every redirect hop
re-checked against the allowlist, and where a name resolves, vetted again on the
syscall path. A name that rebinds to the metadata address between the check and
the connect gets no socket.

**Seeding is all-or-nothing.** A failure at any stage destroys the VM and fails the
create, so no half-seeded sandbox is returned, listed or billed. Anything refused
before a byte leaves the host is one `source_not_permitted` (400) with one message;
a caller who could tell "no such host" from "that is a private address" would have
a port scanner with the host's routing table. An origin that was reached and
misbehaved is `source_fetch_failed` (502), which is worth retrying with the same
`Idempotency-Key`. A tree too big for the sandbox is refused before the VM boots,
naming `mem_mib` and `disk_mib`, rather than becoming an `ENOSPC` from somewhere
inside the guest.

**Seeding does not spend the TTL.** `ttl_seconds` is time to run things in, and the
clock is restarted once the tree is in the guest, so a slow fetch cannot hand back a
sandbox whose `expires_at` elapsed during the create. A `ttl_seconds` shorter than
the seed itself is refused, naming that field.

The SDK helpers for building a `source` are under
[Clients](../README.md#clients) in the README. The operator side is
[DEPLOY.md](../DEPLOY.md) §10.

## Tenant storage policies

The `/v1/tenants` routes are **admin only**. They set and read the per-tenant cap
on sandbox file storage (see [Storage](../README.md#storage)):

- `PUT /v1/tenants/{tenant}` sets a tenant's storage cap and what happens when it
  is full: `preserve` rejects writes, `evict` deletes the tenant's oldest objects to
  make room. Setting `evict` is a decision to allow that deletion.
- `GET /v1/tenants/{tenant}` returns the cap, the policy and how much of the cap is
  used right now. The usage is read from the object store, so it is the real total,
  not an estimate.
- `GET /v1/tenants` lists every tenant with a policy set. A tenant with no policy is
  unlimited and does not appear.

`{tenant}` is the tenant namespace, for example from a sandbox's
`storage.namespace`.
