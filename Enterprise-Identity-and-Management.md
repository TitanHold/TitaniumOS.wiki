# Enterprise Identity & Management (Planned)

> [!NOTE]
> **Status: Planned Design — Target Beta / v1.** Shipped Alpha builds (`2026.12.15.4-alpha.1`) run `dev-autologin` for VM and hardware evaluation only. Full protocol schemas and ADRs live in [`docs/ENTERPRISE_ARCHITECTURE.md`](https://github.com/TitanHold/TitaniumOS/blob/main/docs/ENTERPRISE_ARCHITECTURE.md) and [`Offutt/docs/ENTERPRISE_FLEET_AND_MIRROR.md`](https://github.com/TitanHold/Offutt/blob/main/docs/ENTERPRISE_FLEET_AND_MIRROR.md).

TitaniumOS is designed to preserve **strict zero-telemetry unmanaged defaults** while providing **opt-in ChromeOS Enterprise parity** backed by **Cloudflare Zero Trust**, a **sovereign Synology DSM 7.2+ NAS**, or **Windows Server (2022/2025) + Active Directory (AD DS)** — with zero dependency on Google Workspace, DMServer, or legacy C Samba/Kerberos/LDAP/`SYSVOL` client stacks.

---

## 1. Interactive Local User Accounts (`profiles/base`)

- First-boot OOBE (`PATCH-IDENT-ASH`) replaces the disabled Gaia webview with a local provisioning flow requiring **zero network access**:
  - Creates `<user>@titaniumos.local` sealed to TPM 2.0 PCR 11 (`0011` + `0012` UEFI fixes) via `cryptohomed`.
  - Supports optional hardware-backed **PIN unlock** (`AUTH_FACTOR_TYPE_PIN` via `le_credentials`).
  - Mints the TPM-backed Device Owner key (`/var/lib/devicesettings/owner.key`) for multi-user controls (`Add Person`, guest session toggle).
  - Keeps `AUTH_FACTOR_TYPE_CRYPTOHOME_RECOVERY` permanently disabled.

## 2. Directory & Identity Backends (Synology & Windows Server AD DS)

All enterprise authentication runs inside **`titanium-entd`**, a privilege-separated pure-Rust daemon (`minijail0` + `seccomp-bpf` + non-root UID). `authpolicyd`, `samba`, `krb5`, and `smbfs` stay permanently masked (no endpoint AD domain join or `SYSVOL`/`Registry.pol` GPO parsing).

| Directory Backend | Best For | Schema / Group Lookup | Primary Login Flow |
| :--- | :--- | :--- | :--- |
| **Windows Server 2022/2025 AD DS** | Corporate Windows Server forests with `AD CS` / `NPS` / `IIS` | AD `memberOf` + transitive `LDAP_MATCHING_RULE_IN_CHAIN` (`1.2.840.113556.1.4.1941`) + `userAccountControl` / expiry checks | **AD FS (`OIDC + PKCE`)** + pure-Rust `LDAPS` (`TCP/636`, TLS 1.3, multi-DC failover) |
| **Synology Directory Server** (Samba 4 AD DC) | Mixed Windows Pro/Enterprise PCs + AD SMB shares on NAS | AD `memberOf` (nested groups supported) | **Synology SSO Server (`OIDC + PKCE`)** + pure-Rust `LDAPS` (`TCP/636`, TLS 1.3) |
| **Synology LDAP Server** (OpenLDAP `slapd`) | Pure TitaniumOS / Linux / DSM fleets (lighter RAM/CPU) | RFC 2307 `posixAccount` / `posixGroup` (`memberUid`) | **Synology SSO Server (`OIDC + PKCE`)** + pure-Rust `LDAPS` (`TCP/636`, TLS 1.3) |

**Recommended pattern:** Deploy **OIDC + PKCE** (**Cloudflare Access**, **Synology SSO Server**, or **Windows Server AD FS**) in front of your directory so TitaniumOS shares one unified pure-Rust OIDC verifier. Cleartext LDAP (`TCP/389`) and `StartTLS` downgrade are unconditionally rejected.

## 3. Triple Control Planes: Cloudflare vs. Synology DSM 7.2+ vs. Windows Server AD

| Layer | Cloudflare Zero Trust | Synology DSM **`Tier A` / `Tier B`** | Windows Server AD **`Tier A` / `Tier B`** |
| :--- | :--- | :--- | :--- |
| **Interactive Auth** | Cloudflare Access `OIDC + PKCE` + WARP posture | Synology SSO Server (`OIDC`) or direct `LDAPS 636` | AD FS (`OIDC`) or direct AD DS `LDAPS 636` (multi-DC, `IN_CHAIN`, UAC) |
| **Device Auth / PKI** | Access Service Token + `chapsd` PKCS#11 mTLS | Pinned org CA + `chapsd` PKCS#11 mTLS | **AD CS Enterprise CA** (CRL/OCSP) + `chapsd` PKCS#11 mTLS |
| **Policy & Action Hosting** | `titanium-fleet-ingest` Worker + D1 + R2 | **Web Station HTTPS** (`Tier A`) or **`offutt-fleet` container** (`Tier B`) | **IIS HTTPS + DFSR** (`Tier A`, AD OU/group paths) or **`offutt-fleet` Windows Service** (`Tier B`) |
| **Telemetry & Audit Logs** | Worker -> Analytics Engine + R2 + DEX/Gateway | **Synology Log Center** (`RFC 5424` TLS `6514`) / `offutt-fleet` | Direct **SIEM TLS `6514`** (`Tier A`) or **Windows Event Log `TitaniumOS-Enterprise`** (`Tier B`) |
| **OTA Mirroring** | `offutt.ca` / R2 CDN | **Web Station HTTPS local LAN Offutt mirror** | **IIS + DFSR branch-replicated HTTPS Offutt mirror** |

## 4. Offline PQC Authority & Bounded Lifecycle Actions

Both backends are **untrusted for integrity**. Offline keys sign all authoritative envelopes with hybrid **Ed25519 + NIST FIPS 204 ML-DSA-87**:

- `titanium-enroll-v1` — Organization trust anchors, endpoints, and enrollment policy.
- `titanium-policy-v1` — Signed Chrome/OS policies, Org CA, `802.1X` RADIUS, WARP/WireGuard, DoH, USBGuard allowlists, and Offutt mirror/channel/maintenance settings. Checked against TitaniumOS's **Immutable Hardening Floor** (`dm-verity`, `kCFI`, `MODULE_SIG_FORCE`, `SitePerProcess`, `HttpsOnlyMode`, PQC TLS, and zero Google telemetry cannot be weakened).
- `titanium-action-v1` — **Five bounded lifecycle actions only** (zero arbitrary command execution):
  1. `FORCE_OTA_CHECK`
  2. `LOCK_SESSION`
  3. `REVOKE_AUTH_LEASE`
  4. `REBOOT_SCHEDULED`
  5. `REMOTE_WIPE` (requires exact `tpm_ek_sha256` match + monotonic `action_seq`)

## 5. ChromeOS Enterprise Parity Snapshot

- **Session modes:** `persistent` (TPM 2.0 + configurable offline lease), `ephemeral`, `managed_guest`, and `kiosk_pwa`.
- **Network & PKI:** Org Root CA (Cloudflare Gateway G1 CA, Synology Root CA, or Windows AD CS), `802.1X` EAP-TLS (`chapsd` system token) against Synology RADIUS or Windows Server NPS, DoH, WARP/WireGuard/IKEv2, and dynamic `nftables` `@enterprise_allowed_endpoints` (preserving guest `crosvm` RFC1918 isolation).
- **Local Offutt Mirror:** LAN-speed gigabit/10GbE payload delivery from Synology Web Station or Windows Server IIS + DFSR while `update_engine` still verifies offline `Ed25519 + ML-DSA-87 + RSA-4096 + SHA-256 + SHA-512` signatures and freshness epochs.
- **Transparency:** Read-only `chrome://titanium-management` inspector displays active org key IDs, policy epoch, telemetry tier, and outbound byte/event counters.

## 6. Planned Delivery Waves

1. **Wave 1:** Interactive local account creation (`PATCH-IDENT-ASH`), Device Owner key, TPM 2.0 PIN (`profiles/base`).
2. **Wave 2:** `titanium-entd` core daemon, `offutt-ctl` offline signing (`enroll`/`policy`/`action`), Hardening Floor Validator, Synology Web Station / Windows IIS `Tier A` static fetch.
3. **Wave 3:** Unified `OIDC + PKCE`, pure-Rust `LDAPS 636` (multi-DC, `IN_CHAIN`, UAC checks), `persistent`/`ephemeral`/`managed_guest`/`kiosk_pwa`, `chapsd` mTLS enrollment (Cloudflare / Synology / AD CS).
4. **Wave 4:** Org CA / `802.1X` (Synology RADIUS / Windows NPS) / WARP-WireGuard-IKEv2 / DoH ONC, `@enterprise_allowed_endpoints`, USBGuard org drop-ins, `PATCH-OTA-MIRROR`.
5. **Wave 5:** `RFC 5424` TLS `6514` Log Center/SIEM telemetry, Cloudflare Worker + D1/AE/R2 pipeline, `offutt-fleet` container & Windows Service (`TitaniumOS-Enterprise` Event Log), 5 bounded actions, transparency UI.
