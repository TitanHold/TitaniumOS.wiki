# Hardened Chromium Browser

Pillar 3 models TitaniumOS's Chromium configuration directly after **GrapheneOS Vanadium** through build-time GN arguments, enterprise managed policy JSON, runtime command-line flags, and upstream default patches.

## 1. Compile-Time GN Flags (`gn/chromium-titanium.args`)

- **Memory Safety & Control-Flow Integrity**:
  - `is_official_build = true`, `is_cfi = true`, `use_cfi_cast = true`, `use_cfi_icall = true`, `use_thin_lto = true`
  - `use_partition_alloc = true`, `use_partition_alloc_as_malloc = true`, `enable_backup_ref_ptr_support = true` (MiraclePtr)
  - `use_seccomp_bpf = true`, `use_linux_boot_config = true`
- **De-Googling & Attack Surface Reduction**:
  - `google_api_key = ""`, `google_default_client_id = ""`, `google_default_client_secret = ""`, `use_official_google_api_keys = false`
  - `enable_reporting = false`, `enable_crash_dialog = false`, `enable_rlz = false`, `enable_mdns = false`, `enable_remoting = false`, `enable_widevine = false`, `proprietary_codecs = false`

## 2. Managed Policies (`/etc/chromium/policies/managed/titaniumos-hardening.json`)

| Policy Key | Enforced Value | Purpose |
| :--- | :--- | :--- |
| `DefaultJavaScriptJitSetting` | `2` (Block) | Disables V8 JIT compiler globally by default (users can enable per-site). |
| `SitePerProcess` | `true` | Dedicated renderer process per origin across all sites. |
| `HttpsOnlyMode` | `"force_enabled"` | Upgrades and warns before plaintext HTTP navigation. |
| `DnsOverHttpsMode` / `DnsOverHttpsTemplates` | `"secure"` / `https://dns.quad9.net/dns-query` | Encrypts browser DNS lookups without falling back to plaintext ISP DNS. |
| `WebRtcIPHandling` | `"disable_non_proxied_udp"` | Prevents leaking local LAN / VPN interface IPs over WebRTC ICE. |
| `Disable3DAPIs` | `true` | Disables WebGL / 3D GPU shader exposure in untrusted web content. |
| `DefaultWebBluetoothGuardSetting`, `WebUsb`, `Serial`, `Hid` | `2` (Block) | Blocks silent hardware device enumeration/access. |
| `DefaultGeolocationSetting`, `DefaultSensorsSetting`, `FileSystemRead/Write` | `2` (Block) | Denies sensor, location, and local file handle prompts by default. |
| `BlockThirdPartyCookies` | `true` | Prevents cross-site cookie tracking. |
| `PrivacySandbox*` (`Prompt`, `AdMeasurement`, `AdTopics`, `SiteEnabledAds`) | `false` | Disables all Privacy Sandbox ad measurement and Topics APIs. |
| `BrowserSignin` / `SyncDisabled` | `0` / `true` | Disables browser sign-in and Google Sync. |
| `MetricsReportingEnabled`, `CloudReportingEnabled`, `FeedbackAllowed`, `SearchSuggestEnabled` | `false` | Eliminates telemetry, search suggestions, and remote spellcheck/translate pings. |

## 3. Browser Runtime Flags (`/etc/chrome_dev.conf`)

Installed by `chromeos-base/titaniumos-browser-policy`:
```text
--site-per-process
--disable-background-networking
--disable-component-update
--disable-breakpad
--disable-domain-reliability
--disable-client-side-phishing-detection
--disable-field-trial-config
--disable-sync
--disable-webgl
--disable-webgl2
--no-pings
--no-report-upload
--enforce-webrtc-ip-permission-check
--enable-strict-mixed-content-checking
--enable-strict-powerful-feature-restrictions
--disable-features=AutofillServerCommunication,InterestFeedContentSuggestions,OptimizationHints,MediaRouter,NetworkTimeServiceQuerying,PrivacySandboxSettings4,TopicsAPI,Fledge,BrowsingTopics,AttributionReportingCrossAppWeb,WebGPU
```

## 4. Upstream Defaults Patch (`0004-chromium-vanadium-hardening.patch`)

Updates `components/content_settings/core/browser/content_settings_default_provider.cc` and `chrome/browser/chrome_content_browser_client.cc` so `JAVASCRIPT_JIT`, `SENSORS`, `WEBUSB_GUARD`, `BLUETOOTH_GUARD`, and `SERIAL_GUARD` default to `CONTENT_SETTING_BLOCK` even prior to policy evaluation, while keeping per-site ContentSettings opt-in functional.
