# Changelog

## v1.5.0 (2026-12-14)

- Build with Go 1.26.12 (`go.mod` now says `go 1.26.12`, up from `go 1.24.0`). Consumers building from source need Go 1.26.12 or newer; builder images that set `GOTOOLCHAIN=local`, such as the official `golang:*` images, won't download a newer toolchain and fail with `go.mod requires go >= 1.26.12`. This clears all 44 called Go standard library vulnerabilities reported by `govulncheck` (now 0).
- Move the Docker test harness to testcontainers-go v0.45.0 and the `moby/moby` client and API modules, replacing the vulnerable `docker/docker` module. This only affects tests.
- Pin the Docker test node to `junocashd` 0.9.13 on a digest-pinned `ubuntu:24.04` base image.
- `types.OrchardSpendNote.NoteID` is now always serialized as `note_id` (`<txid>:<action index>`) instead of being omitted when empty, so plan validators get an unambiguous note identity before signing.
- `types.DepositEvent.DiversifierIndex` is now always serialized, so a zero diversifier index is preserved instead of being dropped from the JSON.

## v1.4.0 (2026-07-21)

- Add authenticated juno-scan access, event epochs, immutable UFVK fingerprints, external deposit origin, birthday-aware wallet registration, typed historical backfill progress, bounded resume calls, address-filtered note queries, typed address balances, and scanner readiness/cache health fields.
- Add typed verbose `junocashd` transaction lookup with optional raw hex and mined/mempool helpers.
- Preserve structured HTTP, API, and JSON-RPC error metadata for gateway retry and status mapping.

## v1.3 (2026-02-10)

- Add `types.TxStateExpired` for representing deterministically expired transactions.
- Expose `pending_spent_expiry_height` on `junoscan.WalletNote`.
- Add `OutgoingOutput*` event kinds and payload types for juno-scan wallet events.
