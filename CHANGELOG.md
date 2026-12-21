# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [26.12.3] - 2026-12-21
### Changed
- rebuilt on zebra 8.0.1 with the current Debian security updates (perl, openssl, util-linux and
  others); same `zebrad` binary, state and config as 26.12.2. The support window is unchanged:
  halts after block 3,777,123, ~12 January 2027

## [26.12.2] - 2026-12-17
### Changed
- bump to zebra 8.0.1 (patch release, drop-in from 8.0.0: same v30 state and config)
  - more reliable reconnection at startup or after losing all peers: configured seed
    peers first, then built-in DNS results and cached peers
  - the peer cache keeps up to 75 outbound peers that replied in the last three hours
  - end-of-support messages name the last supported Mainnet block; the support window
    is unchanged (warns from block 3,752,931, ~5 January 2027; halts after block
    3,777,123, ~12 January 2027)

## [26.12.1] - 2026-12-15
### Changed
- bump to zebra 8.0.0 (network upgrade release)
  - **Mainnet NU8 activates at block 3,685,000**: nodes on 7.x stop following Mainnet there
    (7.2.0 halts earlier anyway, around block 3,684,728 on 17 December 2026)
  - **one-way state migration v29 -> v30**: back up `state/v29` under the cache dir before the
    first start if a rollback to 7.2.0 must stay possible
  - from NU8, V7 transactions can carry new RPC fields: `pqvin`/`pqvout` (post-quantum
    transparent inputs and outputs), `valuePoolDeltas`, and a transaction-level `coinbase`
    object on V7 coinbase transactions, which have no transparent coinbase input
  - support window: warns from ~5 January 2027 (block 3,752,931), halts around
    12 January 2027 (block 3,777,123); the next bump must be deployed before then
  - security: fixes a denial of service via very long address strings in address RPCs
    (GHSA-7vxv-9632-vrcj)
  - new optional settings, not used in our config: `consensus.shielded_pool_freeze_heights`;
    new RPC `preciousblock`

## [26.12.0] - 2026-12-02
### Changed
- bump to zebra 7.2.0 (security and performance release; no state format change or config
  migration listed, so no resync)
  - **short support window again**: this release warns from ~13 December 2026 (block 3,670,904)
    and halts around 17 December 2026 (block ~3,684,728); the next bump must be deployed before then.
    7.1.0 warns from ~3 December and halts around 10 December
  - transparent scripts are now verified by the Rust `zcash_script` interpreter instead of
    zcashd's C++ interpreter
  - faster Orchard/Sapling proof verification, note commitment tree updates and block decoding
  - mempool minimum relay fee lowered to 400 zatoshis per logical action (800 per transaction)
  - new optional settings, all off by default and not used in our config: static RPC credentials
    (`rpc.rpc_user`), JSON logs (`tracing.log_format`), compact block relay
    (`network.compact_block_relay`)
  - `getblockchaininfo` and verbose `getblock` gain `nsmValueBalance`; verbose `getblock` now omits
    `valueDelta`/`valueDeltaZat` when the parent's balances are missing (e.g. during a reorg)
  - breaking only for OpenTelemetry users: `OTEL_TRACES_SAMPLER_ARG` is now a ratio (not used here)
  - Prometheus metric label changes (`zcash.net.peers.missing_services`, `zcash.net.peers.initial`)
  - fixes initial sync stalling on pruned Zakura peers (mainnet syncs from genesis were ~50% slower)
  - security: GHSA-65g4-c4v4-9rfq and GHSA-g9wm-xjq3-x3c2 (peers stalling sync on a block),
    GHSA-64rh-c68m-hq57 (stack overflow from many invalid Orchard/Ironwood proofs)

## [26.11.0] - 2026-11-17
### Changed
- bump to zebra 7.1.0 (security release fixing ten advisories; no consensus changes, state format
  stays at v29, so no migration or resync; 7.0.0 can still open the state if we need to roll back)
  - **very short support window**: this release warns from ~3 December 2026 (block 3,638,752) and
    halts around 10 December 2026 (block ~3,662,944); the next bump must be deployed before then
  - **memory**: non-finalized state indexes are now capped (~5-7 GB worst case) and shared between
    forks; 16 GB RAM recommended. During initial sync, queued checkpoint blocks can use up to ~4 GB
  - the `elasticsearch` feature is removed and its `[state]` config fields now fail to load
    (not used in our config)
  - RPC requests without valid cookie credentials now get HTTP 401 with a JSON-RPC error body
    (cookie auth is disabled in our config)
  - failed sync rounds now log at WARN; the INFO lines `temporary error obtaining/extending tips`
    are gone
  - nodes without outbound peers now re-resolve DNS seeders and retry cached peers every 5 minutes
    instead of waiting for a restart
  - security: GHSA-m44m-9r8r-r64j, GHSA-g9rc-89v4-hhvf, GHSA-hvw5-x88g-2q8w, GHSA-7jvw-68q7-xfh4
    and GHSA-vw2c-5w35-x5q6 (peers stalling initial sync or restarting sync rounds),
    GHSA-8qxv-5f2c-452c and GHSA-j8gf-c4rj-6jv5 (unbounded memory from queued blocks and blocks
    dense in transparent outputs), GHSA-hj54-2mfv-4xg8 (OOM via concurrent address balance
    requests), GHSA-423j-2vj4-j5x4 and GHSA-2wx4-g5cf-32pf (mempool verification CPU waste)

## [26.10.0] - 2026-10-22
### Changed
- bump to zebra 7.0.0 (**mandatory upgrade**: activates NU7 on mainnet at height 3,543,405 and
  advertises protocol version 170190; nodes must be upgraded before that height)
  - **database format moves from v28 to v29**: the existing state is migrated in place on first
    start (no resync), but zebra 6.x cannot read v29, so rolling back requires a full resync.
    Back up `data/state/v28` before deploying
  - **shorter support window**: this release halts ~56 days (8 weeks instead of 12) after its
    estimated release height; plan the next bump accordingly
  - NU7 consensus: ZIP 218 25-second block spacing (halving intervals tripled, per-block rewards
    divided by three), per-block shielded action limits, NSM value pool and reissuance (ZIP 237)
  - `getstandardfee` reports 5000 zatoshis per logical action until height 3,590,000, then 1000;
    the mempool keeps accepting 1000
  - `getblocktemplate` no longer lists `transactions`/`prevblock` as mutable (mining only, unused here)
  - `getaddresstxids`/`getaddressutxos` return an error for queries matching more than 100,000
    results, and address RPCs accept at most 10,000 addresses; page with `startHeight`/`maxEntries`
  - per-peer labels removed from peer/connection metrics (metrics endpoint not enabled here)
  - Testnet/Regtest/custom-network configuration validation is stricter (mainnet config unaffected)
  - sync robustness: fewer near-tip stalls, better peer rotation for block discovery, retries
    from other peers on failed block requests
  - security: GHSA-9hq5-pfgc-cx5h and GHSA-2w9f-9wx8-f5c8 (initial sync stalls via forged
    checkpoint block bodies), GHSA-6v36-c42v-v98p (panic on peer disconnect),
    GHSA-jq45-ghw5-v37x (peers sending invalid transparent scripts are now banned), quadratic
    CPU cost in coinbase maturity checks (regression from 6.4.0), per-IP mempool download cap

## [26.09.2] - 2026-09-28
### Changed
- bump to zebra 6.4.2 (security release; non-breaking, no resync required, state format stays at 28.0.0)
  - security: GHSA-h5rr-8pqv-grp9 (remotely triggerable denial of service when processing
    malformed V6 transactions)

## [26.09.1] - 2026-09-24
### Changed
- bump to zebra 6.4.1 (non-breaking; no resync required, state format stays at 28.0.0)
  - **end of support moves earlier to ~2026-11-02** (halt window shortened from 15 to 12 weeks)
    ahead of NU7 (tentatively 2026-11-05); the next zebra release is expected to add NU7 support
    and must be deployed before then
  - mempool minimum fee lowered to 1000 zatoshis per ZIP-317 logical action (was 5000);
    `getstandardfee` now reports 1000
  - equal-work chain forks are now resolved in favor of the tip received first (protocol-conformant)
  - `rpc.max_response_body_size` capped at 4,294,967,295 bytes (not set here)
  - peer limits and bans now apply per IPv6 `/64`; bans expire after 24 hours
  - Orchard/Ironwood/Sapling bundle verification results are cached between mempool and block validation
  - new experimental lightwalletd gRPC server (`rpc.lightwalletd_listen_addr`, unused here) and
    value pool metrics
  - fixes: syncer restart loops on transient UTXO lookup timeouts near the tip; `z_gettreestate`
    null commitments during concurrent reorgs; mempool peer download slots leaking on timeouts
  - security: GHSA-4f6v-mj46-gxg3 (coinbase scriptSig rewrite), GHSA-3c94-hf7p-g5mf (forged block
    bodies stalling the syncer); peers advertising blocks with duplicate transactions are scored
  - 6.4.1: fixes a permanent sync stall after a sync restart near the chain tip introduced in 6.4.0

## [26.07.5] - 2026-08-17
### Changed
- bump to zebra 6.3.0 (non-breaking; no resync required, state format stays at 28.0.0)
  - security: canonicalizes IPv4-mapped IPv6 inbound peers, so bans apply and the per-IP
    inbound limit counts them once (GHSA-g95h-hw6g-pvgv, GHSA-qhr3-cvch-5fh2,
    GHSA-8hh2-hrf2-cqf4 also fix tip-discovery delay via forged coinbase heights, honest
    peers being banned during IBD, and gossiped invalid blocks never being scored)
  - fixes a sync stall: a peer's only unknown block hash in a short `FindBlocks` response is
    now downloaded, so nodes near the tip keep advancing
  - rejects blocks whose total chain value pool would exceed `MAX_MONEY`
  - `getblocksubsidy` returns NU6-era funding stream metadata for NU6.1+ (amounts unaffected)
  - adds the `getdeprecationinfo` RPC; adds `seeder.zec.rocks` DNS seeders
  - end of support moves to block 3564960 (~105 days after the 6.3.0 release height 3444000)

## [26.07.4] - 2026-07-28
### Changed
- bump to zebra 6.2.3 (non-breaking; no resync required)
  - 6.2.0: experimental zcashd-compat sidecar mode (unused here); regtest-only
    `generatetoaddress` RPC
  - 6.2.1: testnet minimum-difficulty `getblocktemplate` fix; mempool CPU-exhaustion mitigation
  - 6.2.2: `getblock`, `getblockheader` and `gettxout` now pin their state queries to a
    block hash for consistent responses; faster first peer disk-cache write
  - 6.2.3: peer set connectivity fixes (outbound slots no longer held by non-serving peers,
    dropped connections replaced proactively, larger `getaddr` responses)

## [26.07.3] - 2026-07-17
### Changed
- bump to zebra 6.1.0 (non-breaking; no resync required)
  - adds the `getstandardfee` RPC method (ZIP-317 marginal fee)
  - security: fixes a sync stall caused by peers sending rejected block bodies for valid header hashes
  - security: removes quadratic overhead in transparent value validation for transaction-heavy blocks
  - security: penalizes peers that send consensus-invalid transactions

## [26.07.2] - 2026-07-13
### Changed
- bump to zebra 6.0.0 (no resync required; the state database migrates in place to format 28.0.0 on first start)
  - activates the NU6.3 (Ironwood) network upgrade at mainnet height 3428143 (~2026-07-28); upgrading before that height is mandatory
  - rejects mempool transactions with non-standard transparent inputs before script verification (DoS fix)
  - end of support at block 3528960 (~105 days after release)

## [26.07.1] - 2026-06-22
### Changed
- bump to zebra 5.2.0 (non-breaking; no resync required)
  - 5.1.0: fixes a genesis-to-tip sync stall during initial block download
  - 5.1.1: lowers the end-of-support window ahead of the NU7 network upgrade (expected end of July 2026)
  - 5.2.0: increases the local rollback window (MAX_BLOCK_REORG_HEIGHT) from 99 to 1000 blocks

## [26.07.0] - 2026-06-22
### Changed
- BREAKING: Zebra is now the mainline node on `master`; the `-zebra` version suffix is dropped (plain versions = Zebra, going forward).
- BREAKING: REQUIRES RESYNC when migrating from a zcashd-based image (incompatible on-disk state).
- The legacy zcashd variant is maintained on the `zcashd` branch; its releases now carry a `zcashd` suffix (e.g. `v26.07.0zcashd`).
- ships zebra 5.0.0 (activates NU6.2 network upgrade at mainnet height 3364600)

## [26.06.0zebra] - 2026-06-03
### Changed
- bump to zebra 5.0.0 (activates NU6.2 network upgrade at mainnet height 3364600)

## [26.05.0zebra] - 2026-4-20
### Changed
- bump to zebra 4.4.1

## [26.04.2zebra] - 2026-4-20
### Changed
- bump to zebra 4.3.1

## [26.04.1zebra] - 2026-4-20
### Changed
- bump to zebra 4.4.0

## [26.04.0zebra] - 2026-4-1
### Changed
- bump to zebra 4.3.0


## [26.01.0zebra] - 2026-1-14
### Changed
- bump to zebra 3.1.0


## [25.10.0zebra-dev1] - 2025-10-20
### Changed
- bump to zebra 2.5.0


## [25.05.0rc2] - 2025-05-12
### Changed
- BREAKING: REQUIRES RESYNC switching to zebra since zcashd is about to be retired
- switch to zebra 2.3.0

## [25.04.0] - 2025-04-22
### Changed
- update container to ubuntu 24.04

## [25.01.1] - 2025-02-12
### Changed
- update container to ubuntu 24.04


## [25.01.0] - 2025-01-23
### Changed
- Updated Zcash version v6.0.0 -> v6.1.0

## [24.11.0] - 2024-11-06
### Changed
- Updated Zcash version v5.10.0 -> v6.0.0

## [24.09.0] - 2024-09-13
### Changed
- Updated Zcash version v5.9.1 -> v5.10.0
- 
## [24.06.0] - 2024-06-18
### Changed
- Updated Zcash version v5.9.0 -> v5.9.1

## [24.04.0] - 2024-04-24
### Changed
- Updated Zcash version v5.8.0 -> v5.9.0

## [24.01.0] - 2024-01-05
### Changed
- Updated Zcash version v5.7.0 -> v5.8.0
- retired semantic versions, new versions are based on vYEAR.MONTH.VERSION

## [23.09/1.8.0] - 2023-10-12
### Changed
- Updated Zcash version v5.6.1 -> v5.7.0

## [23.09/1.7.1] - 2023-09-20
### Changed
- setup automatic docker file publish on github packages

## [23.09/1.7.1] - 2023-09-20
### Changed
- remove hardcoded graphsense RPC credentials

## [23.09/1.6.1] - 2023-09-20
### Changed
- Updated Zcash version v5.5.1 -> v5.6.1

## [23.06/1.5.1] - 2023-09-04
### Changed
- Updated Zcash public signing key

## [23.06/1.5.0] - 2023-06-12
### Changed
- Updated Zcash client to v5.5.1

## [23.03/1.4.0] - 2023-03-29
### Changed
- Updated Zcash client to v5.4.2

## [23.01/1.3.0] - 2023-01-30
### Added
- Updated Zcash client to v5.3.2
- standard dev Makefile

## [22.11] - 2022-11-24
### Changed
- Updated Zcash client to v5.3.0

## [22.10] - 2022-10-10
### Changed
- Updated Zcash client to v5.2.0

## [1.0.0] - 2022-07-08
### Changed
- Updated Zcash client to v5.0.0

## [0.5.2] - 2022-03-08
### Changed
- Updated Zcash client to v4.6.0-1

## [0.5.1] - 2021-11-17
### Changed
- Updated Zcash client to v4.5.1-1
- Renamed client config file

## [0.5.0] - 2021-05-31
### Changed
- Updated Zcash client to v4.4.0
- Build from source is broken, use provided `apt` package in Docker

## [0.4.5] - 2020-11-16
### Changed
- Use shallow clone with truncated history ([#6](https://github.com/graphsense/btc-client/issues/6))
- Updated Zcash client to v4.1.0
- Changed Docker base image to Ubuntu 20.04

## [0.4.4] - 2020-06-12
### Changed
- Updated Zcash client to v3.0.0

## [0.4.3] - 2020-05-11
### Changed
- Updated Zcash client to v2.1.1
- Added Docker Compose file
- Removed options rpcuser/rpcpassword (deprecated)

## [0.4.2] - 2019-12-19
### Changed
- Updated Zcash client to v2.1.0-1
- Using --cap-drop all option in docker run command

## [0.4.1] - 2019-06-28
### Changed
- Multi-stage Dockerfile to reduce image size
- Updated Zcash client to v2.0.5-2
- Add docker bridge network (172.17.0.1) to allowed RPC IP addresses

## [0.4.0] - 2019-02-01
### Changed
- Updated Zcash client to v2.0.2
