# Post-Quantum Cryptography (PQC)

TitaniumOS (`amd64-titanium`) and **Offutt** (`offutt.ca`) layer hybrid post-quantum signatures, post-quantum TLS 1.3 key exchange, and 256-bit symmetric/hash hygiene across the OS and update infrastructure to defend against both **"Harvest Now, Decrypt Later" (HNDL)** surveillance and future **Cryptographically Relevant Quantum Computers (CRQCs)**.

## Threat Model & Defenses

| Quantum Risk | Classical Impact | TitaniumOS & Offutt Defense |
| :--- | :--- | :--- |
| **Harvest Now, Decrypt Later (Shor on ECDHE/RSA TLS)** | Captured TLS sessions decrypted later by a CRQC | Managed policy sets **`PostQuantumKeyAgreementEnabled: true`** (`X25519MLKEM768` / FIPS 203 ML-KEM-768), **`SSLVersionMin: "tls1.2"`**, and **`--enable-features=EncryptedClientHello`**; `offutt.ca` reverse proxy prefers `X25519MLKEM768` |
| **Shor on OTA Release Signing (Ed25519 / RSA)** | Forged update catalogs or payloads signed via key recovery | Offutt schema v2 enforces **mandatory hybrid dual signatures**: **Ed25519 + NIST FIPS 204 ML-DSA-87** (Category 5, pure-Rust `fips204`) on catalogs (`offutt-catalog-v2`) and payloads (`offutt-payload-pqc-v1`), alongside `MetadataSignatureRsa` (`RSA-4096`) |
| **Grover / BHT on Symmetric Ciphers & Digests** | Collision/preimage margins halved ($2^{128} \to 2^{64}$ on 128-bit primitives) | Offutt payloads include streaming **SHA-512** (`OffuttSha512`, `sha512_hex`/`sha512_b64`); Linux 6.6 Kconfig enables **`SHA512`**, **`SHA3`**, **`AES`**, **`XTS`**, and **`CHACHA20POLY1305`** while compiling out `MD4`, `DES`, `3DES`, `BLOWFISH`, `CAST5/6`, and `ARC4` |

## 1. Offutt Hybrid Catalog & Payload Signing

- **Key Hierarchy (`scripts/generate-keys.sh --offutt-ctl` / `offutt-ctl keygen`)**:
  - `offutt-ed25519.{key,pub}` — Classical Ed25519 catalog & payload key
  - `offutt-mldsa87.{key,pub}` — FIPS 204 **ML-DSA-87** PQC signing & verification key
  - `update-payload-key.{pem,pub.pem}` — RSA-4096 key retained for upstream ChromiumOS `update_engine` `MetadataSignatureRsa`
- **Dual Verification**:
  - `offutt-server` requires **both** `signature_ed25519` and `signature_ml_dsa_87` (context `offutt-catalog-v2`) to validate before serving `/service/update2` or accepting `SIGHUP` reloads.
  - Device sysroot configuration (`/etc/update_engine.conf` and `0002-update-engine-offutt-pinning.patch`) pins `OFFUTT_MLDSA87_PUBKEY_PATH=/usr/share/update_engine/offutt-mldsa87.pub` (`REQUIRE_PQC_HYBRID_SIG=true`) inside the `dm-verity` root filesystem.
  - Omaha v3 `<action>` responses expose `OffuttSha512`, `OffuttSignatureEd25519`, and `OffuttSignatureMlDsa87` attributes, and JSON APIs expose `pqc_key_id`, `catalog_signature_ml_dsa_87`, `sha512_hex`, and `payload_signature_ml_dsa_87`.

## 2. Browser TLS 1.3 & Encrypted Client Hello

- `titaniumos-hardening.json` enforces `"PostQuantumKeyAgreementEnabled": true` (`X25519MLKEM768`) and `"SSLVersionMin": "tls1.2"`.
- `/etc/chrome_dev.conf` enables `--enable-features=EncryptedClientHello` (paired with Quad9 DoH) so server names (SNI) are encrypted against passive wire observers.

## 3. Kernel Symmetric & Hash Hygiene

`kernel/configs/titaniumos-amd64-hardening.config` explicitly sets:
- **Enabled (`=y`)**: `CONFIG_CRYPTO_SHA512`, `CONFIG_CRYPTO_SHA3`, `CONFIG_CRYPTO_AES`, `CONFIG_CRYPTO_XTS`, `CONFIG_CRYPTO_CHACHA20POLY1305`.
- **Disabled (`is not set`)**: `CONFIG_CRYPTO_MD4`, `CONFIG_CRYPTO_DES`, `CONFIG_CRYPTO_DES3_EDE_X86_64`, `CONFIG_CRYPTO_BLOWFISH`, `CONFIG_CRYPTO_CAST5`, `CONFIG_CRYPTO_CAST6`, `CONFIG_CRYPTO_ARC4`.

## 4. Honest Hardware & Firmware Boundaries

- **UEFI Secure Boot & ChromiumOS `vboot`**: Commodity x86_64 motherboard UEFI firmware (`PK`/`KEK`/`db`) and ChromiumOS `vboot` currently verify RSA signatures and do not yet ship standardized ML-DSA or stateful hash-based (`LMS`/`XMSS`) signature verification in ROM. TitaniumOS mitigates boot tampering via RSA-4096 + TPM 2.0 measured boot + `dm-verity` until vendor UEFI firmware adopts PQC boot verification.
- **Key Generation on OpenSSL `< 3.5`**: Standard OpenSSL 3.0 lacks native `ML-DSA-87` keygen; pass `--offutt-ctl /path/to/offutt-ctl` to `scripts/generate-keys.sh` (which uses pure-Rust `fips204`) or run on OpenSSL `>= 3.5`.
- **Verification**: See [Installation & Verification](Installation-and-Verification) and [Verified Boot & Key Management](Verified-Boot-and-Key-Management).
