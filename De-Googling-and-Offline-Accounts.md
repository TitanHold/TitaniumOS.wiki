# De-Googling & Offline Accounts

Pillar 1 severs mandatory cloud accounts, behavioral telemetry, crash upload endpoints, RLZ partner tracking, and Google Omaha servers across both Portage configuration and ChromiumOS `platform2` patches.

## 1. Offline Local TPM2 Accounts (`0001-oobe-local-offline-accounts.patch`)

Upstream ChromiumOS expects Google Gaia OAuth login during Out-of-Box Experience (OOBE) and links `cryptohome` AuthFactors to online account recovery flows.

TitaniumOS patches `src/platform2`:
- **`cryptohome/userdataauth.h` & `cryptohome/userdataauth.cc`**:
  - Adds `UserDataAuth::IsLocalAccountOnlyMode() const { return true; }`.
  - In `UserDataAuth::AddAuthFactorWithSession()`, rejects `user_data_auth::AUTH_FACTOR_TYPE_CRYPTOHOME_RECOVERY` with `CRYPTOHOME_ERROR_INVALID_ARGUMENT` so cloud/Gaia recovery escrow factors cannot be registered.
  - User encrypted home directories remain bound to local passphrase scrypt + TPM 2.0 PCR sealing (`-tpm tpm2 -tpm_dynamic` plus `0011-vboot-tpm2-uefi-nvread-authread.patch` and `0012-libhwsec-tpm2-uefi-current-user-pcr11.patch` on production profiles).
- **`login_manager/chrome_setup.cc`**:
  - In `AddUiFlags()`, passes `--disable-gaia-services`, `--disable-cloud-import`, and `--disable-sync` to route OOBE directly to local offline account provisioning (complemented by `--oobe-skip-postlogin` in `/etc/chrome_dev.conf` and `0008-titaniumos-autologin-session.patch`).

## 2. Stripping Telemetry, Probes, & Cloud Daemons

### Portage Profile Level (`overlay-amd64-titanium/profiles/base/`)
- **`make.defaults`**: Disables telemetry, cloud, enterprise AD/SMB, cross-device, and peripheral USE flags (`-metrics_uploader -rlz -crash_reporting -google_apis -feedback -chromecast -arc -arcvm -arcpp -featured -ml_service -ondevice_speech -ondevice_text_suggestions -ondevice_document_scanner -ondevice_grammar -ondevice_handwriting -odml -federated_service -kerberos -kerberos_daemon -samba -diagnostics -diagnostics-minidiag -avahi -zeroconf -hiberman -cros_ec -ec_efs -hammerd -hps -nearby -phonehub -smart_lock -fast_pair -assistant -cellular -modemmanager -fusebox -cros_p2p -missive -secagent -racc -smbprovider -rgbkbd -biod -rmad -private_computing -network_time -usb_bouncer`).
- **`package.mask`**: Masks Google telemetry, experimentation, cloud, enterprise, time-probe, and auto-mount packages:
  - `missive`, `private_computing`, `drivefs`, `ml`, `odml`, `federated-service`
  - `crash-reporter`, `google-breakpad`, `rlz`, `feedback`
  - `authpolicyd`, `smbprovider`, `smbfs`, `rmad`, `diagnostics`, `hiberman`
  - `p2p`, `net-dns/avahi`, `sys-fs/rar2fs`, `sys-fs/fuse-zip`, `sys-fs/avfs`, `hammerd`, `hps`, `rgbkbd`, `biod`, `modemmanager`, `hermes`, `net-misc/tlsdate`, `usb_bouncer`
- **Library-Only & ABI Stub Overrides (`featured` & `titaniumos-cups-stub`)**:
  - `chromeos-base/featured` (`featured-0.0.1-r1000.ebuild`) strips `/sbin/featured`, D-Bus activation, Upstart jobs, and `platform-features.json` while keeping `libfeatures.so` / `libfeatures_c.so` C++ ABI for `platform2` linkage.
  - `chromeos-base/titaniumos-cups-stub` provides a fail-closed `libcups.so.2` ABI stub so prebuilt `chromeos-chrome` binaries run cleanly while `net-print/cups` stays masked.
- **Branding & Local Start Page (`titaniumos-branding`)**:
  - Sets `NAME=TitaniumOS` and `ID=chromiumos` in `/etc/os-release`, configures DuckDuckGo as the default search engine and `file:///usr/share/chromeos-assets/titaniumos/start/index.html` as the offline start/new-tab page (`titaniumos-branding.json`), and strips Google/Chrome UI branding in `en-US.pak`/`en-GB.pak` and `resources.pak` via `rebrand_chrome_paks.py`.

### `platform2` Runtime & Time Sync (`0003`, `0005`, `0008`, `0009` + `chrony-nts.conf`)
- **`0003-disable-telemetry-metrics-rlz.patch`**: Turns `MetricsDaemon::SendSample()`, `MetricsDaemon::SendLinearSample()`, and `MetricsDaemon::RunUploaderTest()` into no-ops, forces `uploads_enabled` to `false` in `MetricsDaemon::OnInit()`, and blocks external `crash_sender` transmission in `RunChildMain()` unless `flags.dry_run` is explicitly invoked.
- **`0005-degoogle-captive-portal-and-time.patch`**: Sets `PortalDetector::IsEnabled()` to `false` and clears `kDefaultCheckPortalList` in `shill/network/portal_detector.{h,cc}` to stop silent `clients3.google.com/generate_204` probes, and disables `ArchiveMounter::CanMount()` in `cros-disks/archive_mounter.cc`.
- **`0009-cros-disks-optional-smbfs-helper.patch`**: Guards `SmbfsHelper` registration in `cros-disks/fuse_mount_manager.cc` on `fuse-smbfs` user presence so masking `smbfs` leaves `cros-disks` healthy.
- **`0008-titaniumos-autologin-session.patch`**: Sets `GOOGLE_API_KEY`, `GOOGLE_DEFAULT_CLIENT_ID`, and `GOOGLE_DEFAULT_CLIENT_SECRET` to `"titaniumos-offline"` in `login_manager/chrome_setup.cc` so the missing-Google-API-keys infobar never appears, and enforces Vanadium runtime browser flags unconditionally.
- **`/etc/chrony/chrony.conf` (`chrony-nts.conf`)**: Replaces `tlsdated` (masked via `net-misc/tlsdate`) with RFC 8915 Network Time Security (`time.cloudflare.com iburst nts`, `nts.netnod.se iburst nts`).

## 3. Pinning `update_engine` to Offutt (`0002-update-engine-offutt-pinning.patch`)

`make.defaults`, `titaniumos-offutt-config`, and `0002-update-engine-offutt-pinning.patch` redirect all OS updates strictly to **Offutt**:

- **`/etc/lsb-release` template** (`lsb-release.template` — `CHROMEOS_RELEASE_NAME` stays `Chromium OS` because `base::SysInfo::IsRunningOnChromeOS()` checks for it, while `CHROMEOS_RELEASE_DESCRIPTION` and `/etc/os-release` identify `TitaniumOS`):
  ```ini
  CHROMEOS_RELEASE_APPID={717A4105-A3D6-46E2-9E41-717A41050001}
  CHROMEOS_RELEASE_BOARD=amd64-titanium
  CHROMEOS_RELEASE_DESCRIPTION=TitaniumOS (amd64-titanium)
  CHROMEOS_RELEASE_NAME=Chromium OS
  CHROMEOS_RELEASE_TRACK=stable-channel
  CHROMEOS_RELEASE_VERSION=2026.12.08.1
  CHROMEOS_AUSERVER=https://offutt.ca/service/update2
  CHROMEOS_DEVSERVER=
  ```
- **`/etc/titaniumos/update_engine.conf`** (staged under `/etc/titaniumos/` to avoid Portage collision-protect with `chromeos-base/update_engine` and read by `update_engine/cros/image_properties_chromeos.cc` and `omaha_request_action.cc`):
  ```ini
  AUSERVER=https://offutt.ca/service/update2
  DEVSERVER=
  APPID={717A4105-A3D6-46E2-9E41-717A41050001}
  BOARD=amd64-titanium
  P2P_ENABLED=false
  ALLOW_HTTP_UPDATES=false
  PUBLIC_KEY_PATH=/usr/share/update_engine/update-payload-key.pub.pem
  OFFUTT_ED25519_PUBKEY_PATH=/usr/share/update_engine/offutt-ed25519.pub
  OFFUTT_MLDSA87_PUBKEY_PATH=/usr/share/update_engine/offutt-mldsa87.pub
  REQUIRE_PQC_HYBRID_SIG=true
  ```
- `update_engine/cros/omaha_request_action.cc` refuses any update URL not prefixed by `https://offutt.ca/`, disables LAN P2P updates (`disable_p2p_ = true`), and enforces hybrid Ed25519 + FIPS 204 ML-DSA-87 + SHA-512 verification (`require_pqc_hybrid_sig_ = true`).

See the [Offutt Wiki](https://github.com/TitanHold/Offutt/wiki) for server-side verification details.
