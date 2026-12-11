# Post-Quantum Cryptography (PQC)

TitaniumOS (`amd64-titanium`) and **Offutt** (`offutt.ca`) layer hybrid post-quantum signatures, post-quantum TLS 1.3 key exchange, and 256-bit symmetric/hash hygiene across the OS and update infrastructure to defend against both **"Harvest Now, Decrypt Later" (HNDL)** surveillance and future **Cryptographically Relevant Quantum Computers (CRQCs)**.

## Threat Model & Defenses

| Quantum Risk | Classical Impact | TitaniumOS & Offutt Defense |
| :--- | :--- | :--- |
| **Harvest Now, Decrypt Later (Shor on ECDHE/RSA TLS)** | Captured TLS sessions decrypted later by a CRQC | Managed policy sets **`PostQuantumKeyAgreementEnabled: true`** (`X25519MLKEM768` / FIPS 203 ML-KEM-768), **`SSLVersionMin: "tls1.2"`**, and **`--enable-features=EncryptedClientHello`**; `offutt.ca` reverse proxy prefers `X25519MLKEM768` |
| **Shor on OTA & Release Signing (Ed25519 / ECDSA / RSA)** | Forged update catalogs, payloads, or disk images via key recovery | Offutt schema v3 enforces **mandatory hybrid dual signatures**: **Ed25519 + NIST FIPS 204 ML-DSA-87** (Category 5, pure-Rust `fips204`) on catalogs, per-response freshness statements (`offutt-freshness-v1`), and bound v2 payloads (`offutt-payload-v2` / `offutt-payload-pqc-v2`), alongside `MetadataSignatureRsa` (**RSA-4096**), OpenSSH **ECDSA P-521** `.sig` release signatures, detached `.offutt.sig.json` image manifests, and **RSA-8192 + SHA-512** `vboot` root/recovery keys |
| **Grover / BHT on Symmetric Ciphers & Digests** | Collision/preimage margins halved ($2^{128} \to 2^{64}$ on 128-bit primitives) | Offutt payloads and `SHA512SUMS.txt` enforce **SHA-512** (`OffuttSha512`, `sha512_hex`/`sha512_b64`, verified on device alongside SHA-256 in `DeltaPerformer::VerifyPayload()` with `update-state-offutt-sha-512-context` resume checkpointing); Linux 6.6 Kconfig enables **`SHA512`** (including `CONFIG_MODULE_SIG_SHA512=y`), **`SHA3`**, **`AES`**, **`XTS`**, and **`CHACHA20POLY1305`** while compiling out `MD4`, `DES`, `3DES`, `BLOWFISH`, `CAST5/6`, and `ARC4` |

## 1. Offutt Hybrid Catalog, Release, & `vboot` Signing

- **Key Hierarchy (`scripts/generate-keys.sh --offutt-ctl` / `offutt-ctl keygen`)**:
  - `offutt/offutt-ed25519.{key,pub}` — Classical Ed25519 catalog & payload key
  - `offutt/offutt-mldsa87.{key,pub}` — FIPS 204 **ML-DSA-87** PQC signing & verification key
  - `offutt/update-payload-key.{pem,pub.pem}` — **RSA-4096** minimum key (`2048`-bit prohibited) retained for `update_engine` `MetadataSignatureRsa`
  - `release/{id_ecdsa,id_ecdsa.pub,allowed_signers}` — OpenSSH **ECDSA P-521** (`ecdsa-sha2-nistp521`) signing factory disk images (`.bin.sig`) and full OTA payloads (`.sig`)
  - `vboot/{root_key,recovery_key,kernel_data_key}` — **RSA-8192** (`root_key`, `recovery_key`) and **RSA-4096** (`kernel_data_key`) with **SHA-512** (`futility create --hash_alg 3`)
  - `uefi/{PK,KEK,db}` — **RSA-4096** X.509 certificates + `.der`/`.esl`/`.auth` signed enrollment payloads
- **Keys at Rest (`scripts/encrypt-keys.sh`)**:
  - Encrypts PKCS#8 keys (`uefi/{PK,KEK,db}.key`, `vboot/{root_key,recovery_key,kernel_data_key}.pem`, `offutt/update-payload-key.pem`, and OpenSSL-compatible `offutt/offutt-ed25519.key`) inside `/dev/shm` tmpfs using **PKCS#8 `scrypt` + AES-256** (`openssl pkcs8 -topk8 -scrypt`), and OpenSSH `release/id_ecdsa` using OpenSSH `bcrypt` (`ssh-keygen -p -o -a 100`). Raw FIPS 204 `offutt-mldsa87.key` (and `offutt-ctl`-generated RFC 5958 v2 `offutt-ed25519.key`) remain on encrypted offline storage (e.g., LUKS2).
- **Dual Verification**:
  - `offutt-server` requires **both** `signature_ed25519` and `signature_ml_dsa_87` (plus unexpired offline-signed `offutt-freshness-v1` freshness statements) to validate before serving `/service/update2` or accepting `SIGHUP` reloads.
  - Device sysroot configuration (`/etc/titaniumos/update_engine.conf` and `0002-update-engine-offutt-pinning.patch`) pins `OFFUTT_ED25519_PUBKEY_PATH=/usr/share/update_engine/offutt-ed25519.pub` and `OFFUTT_MLDSA87_PUBKEY_PATH=/usr/share/update_engine/offutt-mldsa87.pub` (`REQUIRE_PQC_HYBRID_SIG=true`) inside the `dm-verity` root filesystem, verified in-process via OpenSSL 3.5+ `VerifyOffuttFreshness()` and `VerifyOffuttHybridPqcResponse()`, strict `YYYY.MM.DD.RR` anti-downgrade checks, and streaming dual SHA-256 + SHA-512 payload verification in `DeltaPerformer::VerifyPayload()`.
  - Omaha v3 `<updatecheck>` and `<action>` responses expose `OffuttEpoch`, `OffuttExpires`, `OffuttFreshnessEd25519`, `OffuttFreshnessMlDsa87`, `OffuttSha512`, `OffuttSignatureEd25519`, and `OffuttSignatureMlDsa87` attributes (with lowercase hex `<package hash_sha256>`), and `build-image.sh` emits detached `<image>.offutt.sig.json` (`ML-DSA-87 + Ed25519 + RSA-4096 + SHA-512`) alongside `<image>.sig` (`ecdsa-sha2-nistp521`).

## 2. Browser TLS 1.3 & Encrypted Client Hello

- `titaniumos-hardening.json` enforces `"PostQuantumKeyAgreementEnabled": true` (`X25519MLKEM768`) and `"SSLVersionMin": "tls1.2"`.
- `/etc/chrome_dev.conf` and `0008-titaniumos-autologin-session.patch` enable `--enable-features=EncryptedClientHello` (paired with Quad9 DoH) so server names (SNI) are encrypted against passive wire observers.

## 3. Kernel Symmetric, Module Signing, & Hash Hygiene

`kernel/configs/titaniumos-amd64-hardening.config` explicitly sets:
- **Enabled (`=y`)**: `CONFIG_CRYPTO_SHA512`, `CONFIG_CRYPTO_SHA3`, `CONFIG_CRYPTO_AES`, `CONFIG_CRYPTO_XTS`, `CONFIG_CRYPTO_CHACHA20POLY1305`, and `CONFIG_MODULE_SIG_FORCE=y` + `CONFIG_MODULE_SIG_SHA512=y` (ephemeral RSA-4096 + SHA-512 module signing).
- **Disabled (`is not set`)**: `CONFIG_CRYPTO_MD4`, `CONFIG_CRYPTO_DES`, `CONFIG_CRYPTO_DES3_EDE_X86_64`, `CONFIG_CRYPTO_BLOWFISH`, `CONFIG_CRYPTO_CAST5`, `CONFIG_CRYPTO_CAST6`, `CONFIG_CRYPTO_ARC4`.

## 4. Honest Hardware & Firmware Boundaries

- **UEFI Secure Boot & ChromiumOS `vboot`**: Commodity x86_64 motherboard UEFI firmware (`PK`/`KEK`/`db`) and ChromiumOS `vboot` currently verify RSA signatures and do not yet ship standardized ML-DSA or stateful hash-based (`LMS`/`XMSS`) signature verification in ROM. TitaniumOS raises UEFI keys to **RSA-4096** and `vboot` root/recovery keys to **RSA-8192 + SHA-512**, paired with TPM 2.0 measured boot and `dm-verity` (`eio`), until vendor UEFI firmware adopts PQC boot verification.
- **Key Generation on OpenSSL `< 3.5`**: Standard OpenSSL 3.0 lacks native `ML-DSA-87` keygen; pass `--offutt-ctl /path/to/offutt-ctl` to `scripts/generate-keys.sh` (which uses pure-Rust `fips204`) or run on OpenSSL `>= 3.5`.
- **Verification**: See [Installation & Verification](Installation-and-Verification) and [Verified Boot & Key Management](Verified-Boot-and-Key-Management).
