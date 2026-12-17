# Martyra

End-to-end cryptographic evidence preservation — from Android camera sensor and hardware Keystore signing to immutable Polygon blockchain anchoring.

[![Kotlin / Android](https://img.shields.io/badge/Android-Kotlin%20%7C%20CameraX-7F52FF?logo=android&logoColor=white)](app/)
[![Node.js / Fastify](https://img.shields.io/badge/Backend-Node.js%20%7C%20Fastify-000000?logo=fastify&logoColor=white)](server/)
[![Solidity / Polygon](https://img.shields.io/badge/Blockchain-Solidity%20%7C%20Polygon%20Amoy-8247E5?logo=polygon&logoColor=white)](contracts/)
[![Supabase](https://img.shields.io/badge/Database-Supabase%20PostgreSQL%20%2B%20RLS-3ECF8E?logo=supabase&logoColor=white)](supabase/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](contracts/MartyraAnchor.sol)

[Overview](#overview) · [How It Works](#how-it-works) · [Security Guarantees](#security-guarantees) · [Repository Structure](#repository-structure) · [Quick Start](#quick-start) · [Verification](#verification) · [Threat Model](#threat-model)

---

## Overview

Digital photos and videos captured on mobile devices are trivially altered, backdated, or stripped of metadata before reaching investigators or the public. **Martyra** closes the chain-of-custody gap for field journalism, human-rights documentation, and legal evidence by cryptographically binding every captured frame and metadata field at the exact moment of capture. Once sealed, media integrity is independently auditable by any third party without trusting Martyra's servers or storage provider.

![Martyra Capture & Verification Flow](assets/preview.png)

---

## How It Works

```mermaid
flowchart LR
    subgraph Device["1. Android Client (:capture + WorkManager)"]
        A["CameraX 9:16 Capture<br/>3s Video Segments / Photos"] --> B["SHA-256 + ECDSA P-256 Sign<br/>(Android Keystore)"]
        B --> C["AES-256-GCM Seal + SQLCipher Queue<br/>(WorkManager HttpUploader)"]
    end

    subgraph Backend["2. Fastify API Server"]
        D["Bearer Auth + ECDSA Verify<br/>Re-hash Received Bytes"] --> E["Merkle Batch Worker<br/>(Domain-Separated SHA-256 Tree)"]
    end

    subgraph Cloud["3. Supabase Cloud"]
        F["Private Storage Bucket<br/>(evidence)"]
        G["PostgreSQL + RLS<br/>(Append-Only Trigger Guard)"]
    end

    subgraph Chain["4. Polygon Amoy (Chain ID 80002)"]
        H["MartyraAnchor.sol<br/>anchor(bytes32 root, uint32 count)"]
    end

    subgraph Audit["5. Independent Audit"]
        I["Zero-Dependency Admin Viewer<br/>(Double-Buffer Player + Web Crypto)"]
        J["CLI Tamper Verifier<br/>(npm run verify)"]
    end

    C -->|HTTPS Chunked Stream| D
    D -->|Store Media| F
    D -->|Insert Status 2| G
    G -->|Unbatched Leaves| E
    E -->|Anchor Merkle Root| H
    H -->|Confirm Block -> Status 3 / 4| G
    F & G --> I
    F & G & H --> J
```

- **Capture & Hardware-Backed Signing (`app/`):** Captures 9:16 photos and continuous 3-second video segments in an isolated `:capture` foreground process. Each segment is hashed with SHA-256, bound to a canonical pipe-delimited record (`martyra1|fp|sha256|session|seq|ts|lat|lon|kind|device`), signed with a non-exportable ECDSA P-256 key in the Android Keystore, encrypted at rest with AES-256-GCM, tracked in a SQLCipher database, and uploaded via WorkManager (`HttpUploader`).
- **Ingestion & Immutable Storage (`server/` + `supabase/`):** The Fastify server authenticates anonymous Supabase JWTs before reading payloads, verifies the ECDSA signature and user key binding (`403 key_mismatch` on key swap), independently hashes the uploaded bytes, stores the media in a private Supabase Storage bucket (`evidence`), and inserts an append-only row (`status = 2`) guarded by PostgreSQL Row-Level Security (RLS) and immutability triggers.
- **On-Chain Blockchain Anchoring (`contracts/` + `server/anchor.js`):** A background worker periodically collects unbatched records (up to `BATCH_MAX`, default 500, every `BATCH_SECONDS`, default 300s), builds a domain-separated Merkle tree (`0x00` leaf prefix, `0x01` internal node prefix), and submits the 32-byte Merkle root to `MartyraAnchor.sol` on Polygon Amoy (`status = 3` on anchor, advancing to `status = 4` after `CONFIRMATIONS` blocks).
- **Independent Verification & Admin Audit (`viewer/` + `server/verify.js`):** A zero-dependency web dashboard streams time-limited 600s signed URLs through a gapless double-buffered video player and verifies hashes in-browser using `crypto.subtle`, while the CLI verifier audits every cryptographic link from raw bytes to the Polygon smart contract.

---

## Tech Stack

| Component | Technologies | Security & Engineering Role |
|---|---|---|
| **Android App** | Kotlin, Jetpack Compose, CameraX, Android Keystore, AES-256-GCM, SQLCipher, WorkManager | Multi-process capture isolation (`:capture`), hardware-backed ECDSA P-256 signing, encrypted at-rest vault, and WakeLock-safe chunked upload retries |
| **API Backend** | Node.js (ESM), Fastify, `ethers`, `@supabase/supabase-js` | Pre-body JWT authentication, server-side ECDSA & SHA-256 validation, idempotent upload handling, and periodic Merkle batch anchoring |
| **Database & Storage** | Supabase PostgreSQL, RLS, PL/pgSQL Triggers, Private S3-backed Storage | Enforces forward-only status transitions (`2 → 3 → 4`), rejects hash/record/signature mutations, computes `hash_ok` via generated column, and isolates user rows |
| **Smart Contract** | Solidity `^0.8.20`, Polygon Amoy (Chain ID `80002`) | Minimal, non-upgradeable notary contract (`MartyraAnchor.sol`) mapping `bytes32` Merkle roots to immutable `uint64` block timestamps |
| **Admin Viewer & CLI** | Vanilla HTML/CSS/JS, Web Crypto API (`crypto.subtle`), Node.js CLI | Strict CSP + SRI-pinned static dashboard with gap detection and double-buffered playback; offline/online cryptographic audit tool |

---

## Security Guarantees

### What `VERIFIED` Cryptographically Proves

1. **Byte-Level Media Integrity:** The SHA-256 digest of the media file matches the digest inside the canonical record signed by the device's registered ECDSA P-256 private key (`hash_ok = true`).
2. **Metadata Integrity:** The capture timestamp (`ts`), GPS coordinates (`lat`, `lon`), media kind, sequence index (`seq`), session ID, and sanitized device model cannot be modified in the database without breaking the device signature and Merkle leaf.
3. **Append-Only Database Immutability:** PostgreSQL `evidence_guard` triggers block any backward status regression or mutation of `sha256`, `claimed_sha256`, `path`, `received_at`, `record`, or `sig` after ingestion.
4. **Upper-Bound Existence Timestamp:** Querying `anchoredAt(root)` on `MartyraAnchor.sol` proves the Merkle root—and every leaf beneath it—existed on Polygon Amoy no later than the recorded block timestamp.

### Threat Model

Martyra delivers **independently verifiable tamper-evidence**, not absolute proof of physical truth. Known boundaries include:

- **Staged Physical Scenes:** Signing proves the camera sensor encoded those bytes, not that the scene itself was authentic (e.g., filming a pre-recorded screen still produces a valid signature).
- **Rooted or Instrumented Devices:** Without hardware key attestation or Play Integrity enforcement, a compromised device can invoke its legitimate Android Keystore key to sign fabricated frames.
- **Pre-Anchor Batch Window:** Between capture upload and on-chain anchoring (governed by upload latency plus `BATCH_SECONDS`), a compromised API server could drop or fabricate unanchored records. Once anchored, historical alteration is detectable.
- **Deleted Media Availability:** If a file is deleted from storage, the blockchain anchor still proves a file with that fingerprint existed at the anchored block time, but the media content itself can no longer be viewed.
- **Testnet Permanence & Single-Instance Server:** Polygon Amoy is a public testnet that can be reset; production deployments require an EVM mainnet. `server/server.js` must run as a single instance so anchoring ticks do not race.

---

## Repository Structure

```text
Martyra/
├── app/                         # Android Kotlin client (Jetpack Compose, CameraX, Keystore, SQLCipher)
│   └── src/main/kotlin/com/martyra/app/
│       ├── CaptureService.kt    # Isolated :capture process for gapless 3s video & photo capture
│       ├── Vault.kt             # Android Keystore ECDSA P-256 signing & AES-256-GCM sealing
│       ├── Db.kt                # Encrypted SQLCipher local queue tracking PENDING/SYNCING/UPLOADED
│       ├── Net.kt               # Anonymous Supabase Auth & 64 KB chunked HTTPS streaming
│       ├── Upload.kt            # WorkManager outbox drainer with atomic concurrency guard
│       ├── MainActivity.kt      # IPC binding, permissions, and lifecycle coordination
│       ├── Screens.kt           # 9:16 viewfinder and tactile recording UI
│       └── Intro.kt             # Cold-start animation and brand typography
├── contracts/
│   └── MartyraAnchor.sol        # Minimal Solidity ^0.8.20 Merkle root notarization contract
├── server/
│   ├── server.js                # Fastify ingestion API (JWT auth, ECDSA check, storage, DB insert)
│   ├── anchor.js                # Background worker for Merkle batching, anchoring, and confirmations
│   ├── merkle.js                # Domain-separated SHA-256 Merkle tree (shared with verifier)
│   ├── verify.js                # End-to-end cryptographic CLI verifier
│   └── .env.example             # Environment variable template for server & verifier
├── supabase/
│   ├── schema.sql               # Core tables (profiles, evidence), RLS policies, and Storage bucket
│   ├── phase3.sql               # Device pubkey, anchor_batches, signature columns, and guard trigger
│   ├── fix_gaps.sql             # Recreates evidence_sessions view with max_seq and missing count
│   └── make_admin.sql           # Grants admin role in auth.users metadata for viewer/verifier access
└── viewer/
    ├── index.html               # Strict-CSP, SRI-pinned entry point (zero build step)
    ├── style.css                # Dark-mode layout and double-buffer video container styles
    └── app.js                   # Admin dashboard, gap detection, A/B video player, Web Crypto audit
```

---

## Quick Start

### 1. Smart Contract Deployment (`contracts/`)

1. Create a dedicated wallet (e.g., MetaMask) exclusively for anchoring gas transactions and fund it with test `POL` on **Polygon Amoy** (Chain ID `80002`).
2. Open [Remix IDE](https://remix.ethereum.org/), load `contracts/MartyraAnchor.sol`, compile with Solidity `^0.8.20`, and deploy via **Injected Provider** on Polygon Amoy.
3. Save the deployed contract address for your server environment.

### 2. Supabase Setup (`supabase/`)

1. Create a new project in [Supabase](https://supabase.com/) and enable **Anonymous Sign-Ins** under **Authentication → Providers**.
2. In the **SQL Editor**, execute the migration scripts in order:
   1. `supabase/schema.sql` — creates `profiles`, `evidence`, `evidence_sessions`, RLS policies, and the private `evidence` Storage bucket.
   2. `supabase/phase3.sql` — adds `pubkey`, `anchor_batches`, signature columns, and updated `evidence_guard` immutability triggers.
   3. `supabase/fix_gaps.sql` — updates `evidence_sessions` to expose `max_seq` and `missing` segment counts.
3. In **Authentication → Users**, create an admin email/password account, then run `supabase/make_admin.sql` (replacing `you@example.com` with your admin email). Sign out and back in so the JWT picks up `"role": "admin"`.

### 3. API Server & Batch Anchoring (`server/`)

1. Configure `server/.env` from `server/.env.example`:
   ```env
   SUPABASE_URL=https://<your-project>.supabase.co
   SUPABASE_SECRET_KEY=<your-service-role-secret-key>
   PORT=3000
   HOST=127.0.0.1

   # Blockchain anchoring (optional: omit to run ingestion without anchoring)
   CHAIN_RPC_URL=https://rpc-amoy.polygon.technology
   CHAIN_PRIVATE_KEY=<your-dedicated-anchoring-wallet-private-key>
   CONTRACT_ADDRESS=<your-deployed-MartyraAnchor-address>
   CHAIN_ID=80002

   # Batch tuning (defaults: 300s / 500 items / 20 blocks)
   BATCH_SECONDS=300
   BATCH_MAX=500
   CONFIRMATIONS=20

   # CLI verifier credentials
   SUPABASE_KEY=<your-publishable-anon-key>
   ADMIN_EMAIL=admin@example.com
   ADMIN_PASSWORD=<your-admin-password>
   ```
2. Install dependencies and start the server (single instance only):
   ```bash
   cd server
   npm install
   npm start
   # For rapid local verification: BATCH_SECONDS=30 CONFIRMATIONS=2 npm start
   ```

### 4. Android App (`app/`)

1. Add your Supabase and server endpoints to the project root `local.properties`:
   ```properties
   supabase.url=https://<your-project>.supabase.co
   supabase.key=<your-publishable-anon-key>
   server.url.debug=http://localhost:3000
   server.url.release=https://your-production-server.com
   ```
2. *(Optional)* Place the licensed brand font at `app/src/main/assets/gondens.otf` (git-ignored; falls back cleanly to the system typeface if omitted).
3. Connect an Android device (`minSdk 26`) via USB, forward the local API port, and build the APK:
   ```bash
   adb reverse tcp:3000 tcp:3000
   ./gradlew assembleDebug
   adb install -r app/build/outputs/apk/debug/app-debug.apk
   ```

### 5. Admin Viewer (`viewer/`)

1. Update `SUPABASE_URL` and `SUPABASE_KEY` in `viewer/app.js` (and the `connect-src` / `media-src` / `img-src` CSP directives in `viewer/index.html`) to match your Supabase project host.
2. Serve the static files on port `8080` (leaving `3000` free for the API server):
   ```bash
   npx serve -l 8080 viewer/
   ```
3. Open `http://localhost:8080` and sign in with your admin account:
   - `#/` — List all registered device profiles
   - `#/u/<userId>` — Inspect recorded sessions, total sizes, and hash status
   - `#/s/<userId>/<session>` — Seamless A/B double-buffered playback, missing-segment gap warnings, and one-click Web Crypto SHA-256 verification

---

## Verification

Use the standalone CLI verifier (`server/verify.js`) to independently audit any evidence segment without trusting the ingestion API server. It fetches the database record, verifies the device ECDSA signature, recomputes the Merkle leaf and batch root, and queries `anchoredAt(root)` directly from Polygon Amoy.

```bash
cd server

# Verify a segment directly from Supabase Storage
npm run verify -- <user_id> <session> <seq>

# Verify a local media file against the signed record and on-chain anchor (for tampering tests)
npm run verify -- <user_id> <session> <seq> path/to/local_file.mp4
```

### Verifier Exit Codes

| Exit Code | Status | Meaning |
|---|---|---|
| `0` | `VERIFIED` | Record metadata, SHA-256 file hash, ECDSA signature, Merkle proof, and on-chain `anchoredAt` timestamp all pass |
| `1` | `TAMPERED` | One or more cryptographic checks failed (byte mismatch, invalid signature, broken Merkle proof, or unanchored root) |
| `2` | `NOT YET ANCHORED` | Evidence row exists in Supabase (`status = 2`), but has not yet been included in an anchored batch |
