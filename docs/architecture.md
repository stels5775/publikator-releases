# CLOUD-UPDATE architecture — proposal
Status: DESIGN / HOLD production. No paid infrastructure.
## Distribution
Public GitHub Releases stores immutable versioned installer assets. Source stays local. Tags distinguish tk-vX.Y.Z and electron-vX.Y.Z. Draft releases are staging only. Separate signed channel pointers under channels/{tk,electron}/{dev,beta,stable}.json select exact release and asset IDs; never use global releases/latest. Channels are selection policy, not access isolation. All published assets are public; confidential test builds must remain outside this repository.
## Access
Anonymous HTTPS downloads; no employee accounts, tokens or credential storage. Publisher uses a separate scoped credential locally. Validate HTTPS and allowed redirect hosts; never send publisher credentials from clients. Handle anonymous API rate limits with caching, backoff and static signed channel pointers. No paid Actions or server.
## Trust
Signed manifest bytes with detached Ed25519 signature, pinned public key; private signing key offline/separate from publisher. Verify signature before parsing, schema, product/channel/platform, sequence, expiry, version, minimum compatible core, size and SHA-256. Reject replay and downgrade except explicitly signed recovery policy. Authenticode separately evaluated; no claim that custom signatures replace Windows signing. Never execute unverified files.
## Manifest
schema_version, product, channel, sequence, issued_at, expires_at, version, release_tag, asset_id, asset_name, size_bytes, sha256, min_updater_version, core_compatibility, release_notes, rollback_policy. Signature covers exact UTF-8 bytes. No live pointers until acceptance.
## Runtime
Shared Python update service candidate subject to audit; Electron main process uses narrow IPC. Compare anonymous downloader versus electron-updater public provider; use native NSIS install only after verifying behavior and compatibility. Separate package formats; no implicit Tk-to-Electron migration. Download to isolated staging, verify before installation, acquire update lock, stop new jobs, wait for active jobs and readback, checkpoint/backup SQLite and configuration, stop core gracefully, install, health check, restore compatible binaries/data if failed. Do not promise rollback until tested. No silent forced restart.
## Release
Build locally; scan for secrets and user data; test; upload draft; verify remote hashes; independent acceptance and explicit release approval; publish immutable assets then atomically update signed channel pointer. Promote identical bytes. On incident stop rollout and publish signed recovery instruction. No production release under UPD-01/04.
