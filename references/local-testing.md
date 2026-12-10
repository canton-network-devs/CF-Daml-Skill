# Local Canton Testing (Sandbox & Splice LocalNet)

Last verified against Canton `3.7.4`, Splice LocalNet `0.10.3`, and `dpm 1.1.4`. Match `sdk-version` and LocalNet `IMAGE_TAG` to the target network's Splice/Canton pairing in `references/canton35.md` and https://docs.canton.network/release-notes.

When targeting another release, verify release-specific values from the local toolchain and checkout before editing:
- SDK and sandbox flags: `dpm version` and `dpm sandbox --help` (`--multi-sync` works without a feature flag on Canton `3.7+` / PV 37).
- LocalNet services, profiles, and memory caps: `./localnet/compose.yaml` and `./localnet/resource-constraints.yaml`.
- LocalNet ports and JWT settings: `./localnet/env/common.env` and `./localnet/env/*-auth-*.env`.
- Traffic polling config key: `./localnet/conf/splice/app.conf`.

## 1. Choose the smallest test tier

| Requirement | Use |
|---|---|
| Daml contract logic, authorization, clock movement | `dpm test` (no network) |
| Ledger API calls on one participant | `dpm sandbox` |
| Parties on separate participants, two synchronizers, or Daml-only CIP-56 transfers | `dpm sandbox --multi-sync` |
| Wallet API, Scan API, validator APIs, live rounds/rewards, or persistent Postgres ledger | Splice LocalNet |

Default to `dpm sandbox --multi-sync` whenever the test needs multiple participants but no Splice services. Do not hand-write custom multi-participant Canton configs or boot LocalNet for pure Daml tests.

## 2. Multi-participant sandbox (`dpm sandbox --multi-sync`)

Default topology verified on Canton `3.7.x` (three pre-connected participants and two synchronizers in one JVM):

| Participant | gRPC | HTTP JSON API | Connected synchronizers |
|---|---:|---:|---|
| `sandbox` | `6865` | `6864` | `synchronizer-1`, `synchronizer-2` |
| `pebblebox` | `7865` | `7864` | `synchronizer-1`, `synchronizer-2` |
| `sidebox` | `8865` | `8864` | `synchronizer-2` |

- **Explicit `synchronizerId` required:** Query `GET /v2/state/connected-synchronizers` first and pass a shared `synchronizerId` (for example `synchronizer-1`) on `/v2/parties`, `/v2/packages`, `/v2/dars`, and `/v2/commands/submit-and-wait`.
- **Two-participant `dpm script` config:** Pass `--participant-config participants.json`:

```json
{
  "default_participant": {"host": "localhost", "port": 6865},
  "participants": {
    "p1": {"host": "localhost", "port": 6865},
    "p2": {"host": "localhost", "port": 7865}
  },
  "party_participants": {}
}
```

- **Clock control:** Pass `--static-time` to both `dpm sandbox` and `dpm script` (single-participant sandbox only).

## 3. Splice LocalNet (headless CI & Wallet API)

Start only backend services (`postgres canton splice`), include `-f ./localnet/resource-constraints.yaml` so JVMs do not expand uncapped on high-RAM hosts, and enable only required validator profiles (`sv` + `app-user` for two validators; add `app-provider` when testing `app-user` <-> `app-provider`):

```bash
IMAGE_TAG=<splice-version> PARTY_HINT=localnet-localparty-1 \
SV_PROFILE=on APP_USER_PROFILE=on APP_PROVIDER_PROFILE=on \
docker compose --project-name localnet --project-directory ./localnet \
  --env-file ./localnet/compose.env --env-file ./localnet/env/common.env \
  -f ./localnet/compose.yaml -f ./localnet/resource-constraints.yaml \
  --profile sv --profile app-user --profile app-provider \
  up -d --wait postgres canton splice
```

### Wallet API quick reference (verified on Splice `0.10.x`)

- Direct validator base URLs (no nginx required; confirm suffixes in `./localnet/env/common.env`):
  - `app-user`: `http://127.0.0.1:2903/api/validator/v0/wallet` (`sub`: `"app-user"`)
  - `app-provider`: `http://127.0.0.1:3903/api/validator/v0/wallet` (`sub`: `"app-provider"`)
  - `sv`: `http://127.0.0.1:4903/api/validator/v0/wallet` (`sub`: `"sv"`)
- Auth: HS256 JWT signed with secret `unsafe`, claim `"aud": "https://canton.network.global"` (confirm in `./localnet/env/*-auth-*.env`).
- Endpoints:
  - `GET /user-status` (`user_onboarded`, `party_id`)
  - `GET /balance` (`effective_unlocked_qty`)
  - `POST /tap` with `{"amount": "100.0"}`
  - `POST /token-standard/transfers` with `{receiver_party_id, amount, description, expires_at, tracking_id}` (`expires_at` in epoch microseconds; returns `output.transfer_instruction_cid`)
  - `POST /token-standard/transfers/<cid>/accept` with `{}`

### Memory override (8 GB hosts or parallel CI)

Append a Compose override (`-f localnet-small-limits.yaml`) after `resource-constraints.yaml` when running on 8 GB machines or alongside other containers:

```yaml
services:
  postgres:
    environment: { PGCTLTIMEOUT: "300" }
    healthcheck: { start_period: 300s }
  canton:
    mem_limit: 2560mb
    environment: { _JAVA_OPTIONS: "-XX:-UseCompressedOops -Xms512m -Xmx1280m -XX:-UseBASE64Intrinsics" }
  splice:
    mem_limit: 2g
    environment: { _JAVA_OPTIONS: "-XX:-UseCompressedOops -Xms512m -Xmx1280m -XX:-UseBASE64Intrinsics" }
```

### Repeated LocalNet runs (saved ledger)

Wait until validators log `Successfully bought extra traffic`, run `docker compose stop --timeout 60`, archive the Docker volumes, and restore them into empty volumes before `docker compose up` on the same Splice release to skip network bootstrap.

## 4. Troubleshooting matrix

| Symptom | Cause | Fix |
|---|---|---|
| `PARTY_ALLOCATION_CANNOT_DETERMINE_SYNCHRONIZER` or `PACKAGE_SERVICE_CANNOT_AUTOVET_WITHOUT_SYNCHRONIZER` | `--multi-sync` connects `sandbox` and `pebblebox` to two synchronizers | Pass `synchronizerId` from `GET /v2/state/connected-synchronizers` on every JSON API call |
| `HTTP 409 HEAP_MEMORY_OVER_LIMIT` in a `< 1,792 MiB` container with `-Xmx256m` | OpenJDK switches from G1GC to SerialGC below 1,792 MiB, capping old-gen below Canton's live set | Pass `-XX:+UseG1GC` alongside `-Xmx256m` |
| `docker logs` hides Canton warnings/errors (such as `HEAP_MEMORY_OVER_LIMIT`) | Default Canton log profile writes to `log/canton.log` inside the container | Pass `--log-profile container` to `/canton/bin/canton` so logs emit to stdout |
| Host `curl` to `-p 127.0.0.1:6864:6864` fails against Canton in Docker | Canton sandbox binds its HTTP JSON API to `127.0.0.1` inside the container | Pass `-C canton.participants.sandbox.http-ledger-api.address=0.0.0.0` paired with host-side `-p 127.0.0.1:6864:6864` (never bare `-p 6864:6864`), or run `curl` via `docker exec` |
| `HTTP 429 Traffic balance below reserved traffic amount` right after LocalNet reports healthy | `TopupMemberTrafficTrigger` polls every 30 s and misses its first tick before wallets exist | Set `automation.topup-trigger-polling-interval = 1s` inside `_validator_backend` in `conf/splice/app.conf`, and retry HTTP 429 on initial tap/transfer |
