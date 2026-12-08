# Grid Node Registry

The **authoritative record of GridWorks grid nodes**: every GNode (the copper
backbone of ConnectivityNodes and MarketMakers, the LeafTransactiveNodes and
TerminalAssets behind them, and the logical services), its immutable
`GNodeId`, its dotted **alias** (a materialized path — the parent relation is
derived from the alias, never stored), its lifecycle status, and the non-tree
copper edges the alias tree cannot express. The Fleet Index Service consults
it to authorize runtime instances; provisioning and analytics read it; anyone
may read its topology.

Two surfaces, one handler core:

- **Writes ride RabbitMQ** as sema commands (`g.node.create.cmd`,
  `g.node.reparent.cmd`); every applied command is content-hashed into an
  append-only `command_log`, and each mutation broadcasts the affected
  forest (`g.node.forest`) on the audience-known radio channel.
- **Reads ride HTTP** — a **public, read-only API** (see below). Privacy is
  carried by the data shape: topology only, opaque position-point ids.

The registry's Postgres is a materialized view of the logged command stream;
rebuild-from-capture is the durability story, not database backups.

## Universes

Every GNode alias begins with a **universe** segment, and its first letter is
the kind — a ladder where each step adds a requirement:

- `d` = **delete** — all simulated, nothing kept, nothing trusted: every
  participant is a simulation, no one keeps the data, and a reader cannot know
  where it came from. It runs on a laptop or a shared box alike; a `d`
  universe holds no real asset and its broker has no public DNS name (the
  test harness and CI are `d` universes).
- `h` = **hybrid** — the most flexible: distributed comms, real and simulated
  participants mixed, re-runnable (broker vhost `hw1__1`, `hw1__2`, … — one
  durable GNode set, many executions of time against it).
- `w` = **production** — Scadas and MarketMakers require Validation certs, and
  it is the only place real money moves. A `w…` registry refuses to boot until
  its trust machinery exists.

A registry instance is scoped to exactly one universe (`GNR_UNIVERSE`,
required, no default); every alias it holds or accepts carries that segment
first. **The universe segment is a namespace, not a GNode** — so every alias
has at least two words, and the registry holds a **forest** of copper
subtrees whose roots are the top-level copper nodes.

## Invariants (why the registry exists)

Enforced at every write (and auditable via `gnr.db.validate.validate_registry`):

- **Alias uniqueness through time** — an alias, once bound to a `GNodeId`, is
  permanently owned by it; aliases are never recycled across identities.
- **The active forest is parent-closed** — every active non-root's parent
  exists and is active.
- **Edges are non-tree only** — parent-child structure is the alias prefix;
  `connectivity_edges` holds only ties/loops/meshes.
- **Class hierarchy** — TerminalAsset under LeafTransactiveNode under the
  CopperNode backbone (ConnectivityNode/MarketMaker), up to a forest root.
- **Active physical nodes hold their PositionPoint** — a physical GNode may
  not be Active on an opaque position id alone; until its position is real it
  stays Pending.

## Configuration & secrets

One `.env` at the repo root, one `GNR_` prefix (`pydantic-settings`; nested
fields via `__`, e.g. `GNR_RABBIT__URL`). Start from the template and edit:

```
cp template.env .env
```

Broker and database credentials live only in `.env`, never in code.

**Write authorization (stop-gap):** when `GNR_WRITE_PROOF_SHA256` is set,
every create/re-parent command must carry a `Proof` whose sha256 matches, or
it is refused before touching anything. The secret stays with the operators
(`gnr create` reads it from `GNR_WRITE_PROOF` or prompts); the deploy holds
only the hash; rotation is a `.env` edit + service restart. Retired when
certificate-based identity lands.

**Operator setup (writes against the deployed registry):**

```
cp template.operator.env operator.env   # gitignored
# fill in from the team 1Password: "Grid Node Registry Write Proof"
# + the hw1 broker credential
source operator.env
uv run gnr create                       # the wizard, now aimed at prod
```

## Local dev

A `docker-compose.yaml` runs a Postgres 16 for development:

```
docker compose up -d           # starts container `gnr-postgres`
uv run alembic upgrade head    # create the schema (single squashed baseline)
```

It publishes the container's 5432 on **host port 5435** (not 5432): a
host-local Postgres commonly holds `127.0.0.1:5432`, and macOS resolves
`localhost` to `::1` first, so a `5432:5432` publish gets shadowed and you see
`role "gnr" does not exist`. The matching URL is in `template.env` — note the
`+psycopg` driver (psycopg v3, the installed one). If you ever change the
container's credentials, remove the named volume first (`docker compose down`
then `docker volume rm gnr_pgdata`) — Postgres only runs its init on an empty
data dir.

To load the dev universe (the `d1` mirror of a small fleet: two local
markets, their Active homes plus one Pending, and the simulation services)
into an empty registry:

```
uv run gnr seed-dev          # --wipe replaces the d1 nodes already there
```

The seed is the one source of d1 GNode identity. `dev-universe/` is its
export, one `g.node.gt` file per GNode named
`<alias>-g.node.gt-<version>.json`, and a test keeps the folder equal to a
fresh `uv run gnr export-dev dev-universe`. A repo that needs a d1 alias,
GNodeId or PositionPointId copies its file from here and records the
registry commit beside the copy.

It refuses a database holding any node outside `d1.`. A seeded node
gets the default display name (`gnr.display_name`): a house's
TerminalAsset is the house ("Fir"), its scada and LTN append the class
("Fir Scada", "Fir LTN"), anything else is its last alias segment.
The same default fills `gnr create` when no name is given. The twins'
TerminalAssets are the exception: `beech1.ta` is "beech-at" and
`beech2.ta` is "beech-buf", the variant each twin is for, and `elm1.ta`
and `elm2.ta` are "elm-at" and "elm-buf" in the same way.

## The public read API

`uv run gnr api` serves the read façade (loopback :8000 by default, the port
the deployed TLS proxy fronts; `template.env` binds 8010 so a dev laptop keeps
8000 for scada live tests). Interactive docs at `/docs` — every request and
response body is a **sema word** (a versioned, immutable, registry-published
schema), and each schema in the docs links to its canonical definition.

- `POST /gnr/g-node-forest-request` — the forest under the requested roots
- `GET /gnr/g-node-by-id/{g_node_id}` — one GNode by immutable id
- `GET /gnr/g-node-by-alias/{alias}` — current owner of an alias; a
  renamed-away alias resolves to the same GNode in its current form (compare
  queried vs returned `Alias` to detect staleness)

Responses are byte-identical to the sema wire form (PascalCase keys, unset
fields absent), CORS-open, strictly read-only.

## Running as a service

`service/` holds the systemd units; on a box they are **copied** to
`/etc/systemd/system/` (a unit change = edit in repo, re-copy,
`sudo systemctl daemon-reload`). The box runs a clean checkout of a pushed
SHA — never edit on the box; update = `git pull && uv sync --frozen` +
restart.

| Process | What it is | Logs |
|---|---|---|
| `gnr-rabbit.service` | rabbit write loop (commands in, forest broadcasts out) + the periodic forest-snapshot broadcast (`GNR_SNAPSHOT_INTERVAL_S`, the first one `GNR_SNAPSHOT_STARTUP_DELAY_S` after start) | `~/.local/state/gridworks/gnr/log/<service-alias>.log` (rotating) + `journalctl -u gnr-rabbit` |
| `gnr-api.service` | public read-only HTTP façade, loopback :8000 (a TLS proxy fronts it) | `journalctl -u gnr-api` |
| `gnr-postgres` (docker) | Postgres 16 | `docker logs gnr-postgres` |

## The image

Every push that changes the code, the migrations or the Dockerfile
builds one image for linux/amd64 and linux/arm64, each platform on its
own runner, and pushes it to `ghcr.io/thegridelectric/gnr`, tagged
`<YYYYMMDD>__<short sha>` (the commit's UTC date and its first seven
hex); a push to `main` also moves `latest`. A branch's image is what an
experiment pins before the branch merges. Pin the dated tag:

```
docker pull ghcr.io/thegridelectric/gnr:20261126__3e9c863
```

The full commit sha is inside the image as the label
`org.opencontainers.image.revision`.

The image runs `gnr`, and its command picks the process (`rabbit` by
default). It has no `.env`: every setting is a `GNR_` environment
variable. A dev universe comes up from an empty Postgres in three runs
of the same image:

```
docker run --env-file gnr.env --entrypoint alembic <image> upgrade head
docker run --env-file gnr.env <image> seed-dev --wipe
docker run --env-file gnr.env <image> rabbit
```

To build it locally, with the same tag grammar and a `__dirty` suffix
so it cannot be mistaken for a published image:

```
docker build -t gnr:$(TZ=UTC git show -s --format=%cd --date=format-local:%Y%m%d)__$(git rev-parse --short=7 HEAD)__dirty .
```

## New instance — bring-up and populate

A fresh box holds nothing the registry needs beyond its config: the
durable content is the seed ear's capture of the command stream (the seed
store bucket), and the registry is rebuilt from it. Order:

1. **Postgres** on the box's encrypted volume — `gnr-postgres`, Postgres 16,
   loopback only; the DB URL goes in `.env` (`GNR_DB_URL`).
2. **Schema:** `uv run alembic upgrade head` from the checkout.
3. **Services:** copy `service/*.service` to `/etc/systemd/system/`,
   `daemon-reload`, enable `gnr-rabbit` and `gnr-api`; front `:8000` with
   the TLS proxy. `gnr-rabbit`
   must be the only consumer on the registry's queue — stop the old
   instance before starting the new one.
4. **Populate**, one of:
   - **Rebuild from the seed store** (the normal restore):
     ```
     gnr rebuild --seedstore --from YYYYMMDD [--to YYYYMMDD] [--wipe]
     ```
     Reads the ear's eventstore objects day by day from
     `<world_instance>/eventstore/`, selects the three replay types by
     name (`g.node.create.cmd`, `g.node.reparent.cmd`, `g.node.forest`),
     replays them in `persisted-ms` order through the handler core, and
     checks every captured forest broadcast against the rebuilding
     registry (send time excluded). Needs `GNR_SEEDSTORE__PROFILE` (a
     named profile in `~/.aws/{credentials,config}` whose `endpoint_url`
     aims boto3 at the S3-compatible host), `GNR_SEEDSTORE__BUCKET`, and
     `GNR_SEEDSTORE__WORLD_INSTANCE` (the broker vhost, e.g. `hw1__1`).
     `--from` is the first day of the current stream epoch: an epoch
     begins whenever the stream is restarted under new schema versions,
     and objects before it are history, not input. `--wipe` empties an
     occupied registry first, `command_log` included. Exit status is
     non-zero on any checkpoint mismatch or invariant violation.
     `--capture-dir DIR` reads the same objects from a directory instead
     (an ear's local retry cache, or a mirrored tree).
   - **Regenesis** (restart the stream): when the captured commands are
     under superseded schema versions, re-enter every node through the
     operator path — `gnr create <alias> <class> --g-node-id <id>
     --display-name <name>`, parents first, sourced from the latest
     `g.node.forest` snapshots — so identity carries over (same GNodeId
     and alias) under current versions and the seed ear witnesses a new
     epoch. Needs the operator environment (`operator.env`).

Verify: `GET /gnr/g-node-by-alias/<root>` on the public API, and the seed
store showing the new instance's broadcasts.

## Tests

```
uv run pytest
```

Unit tests always run; the integration tiers (real Postgres and RabbitMQ via
`testcontainers`, or an already-running broker via `GNR_TEST_RABBIT_URL`)
self-skip when Docker isn't available. CI runs all tiers.
