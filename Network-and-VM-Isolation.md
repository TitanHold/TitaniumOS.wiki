# Network & VM Isolation

Pillar 4 enforces strict host firewalling, wireless identifier privacy, and hardened `crosvm` defaults via `chromeos-base/titaniumos-net-vm-isolation` and `0010-vm-tools-concierge-hardening.patch`.

## 1. Host & Guest VM Firewall (`titaniumos-firewall.nft`)

Loaded at `started shill` by `/etc/init/titaniumos-net-hardening.conf` into `table inet titaniumos_fw`:

```mermaid
flowchart LR
    EXT["External Interface (eth0 / wlan0)"] -->|"Input hook: policy drop (established/DHCP/rate-limited ICMP only)"| HOST["TitaniumOS Host"]
    VM["crosvm Guest (vmtap* / arcbr0)"] -->|"Forward hook"| CHECK{"Destination in private_ipv4 or private_ipv6?"}
    CHECK -->|"RFC1918 / CGNAT / Link-Local / Loopback / ULA"| DROP["REJECT (admin-prohibited)"]
    CHECK -->|"Routed Public Internet"| EXT
```

- **`input` chain**: Default `policy drop`. Permits only `lo`, `established,related`, rate-limited ICMP/ICMPv6 neighbor discovery, and DHCPv4 client replies (`sport 67 dport 68`). Drops all unsolicited inbound probes.
- **`forward` chain**: Default `policy drop`. Explicitly rejects traffic from `@guest_ifaces` (`arcbr0`, `vmtap*`) destined for:
  - IPv4 `@private_ipv4`: `10.0.0.0/8`, `100.64.0.0/10`, `127.0.0.0/8`, `169.254.0.0/16`, `172.16.0.0/12`, `192.168.0.0/16`, `224.0.0.0/4`, `240.0.0.0/4`
  - IPv6 `@private_ipv6`: `::1/128`, `fc00::/7`, `fe80::/10`, `ff00::/8`
  - Allows outbound routed internet access (`iifname @guest_ifaces oifname != @guest_ifaces accept`).

## 2. Per-Interface & Scan-Time Wi-Fi MAC Randomization (`randomize-mac.sh`)

Invoked by `/etc/init/titaniumos-net-hardening.conf`:
1. Sets `shill` D-Bus property `WiFi.ScanMACPolicy` to `"Random"` on `org.chromium.flimflam`.
2. Scans `/sys/class/net/*` for wireless devices (`wireless/` or `phy80211/`) not currently `up`, generates a cryptographically random locally-administered unicast MAC (`x2:xx:xx:xx:xx:xx` from `/dev/urandom`), and applies it via `ip link set address` before association.

## 3. Hardened `crosvm` Defaults (`vm-hardening.json`, `0010`, & `crosvm-seccomp-strict.policy`)

- **`0010-vm-tools-concierge-hardening.patch`** (`vm_tools/concierge/vm_builder.cc` `VmBuilder::BuildRunParams()`) reads `/etc/titaniumos/vm-hardening.json` at launch time to strip `--gpu`, `--gpu-render-server`, `--shared-dir`, and `--disable-sandbox`, and append `--no-smt` and `--no-usb`.
- **`/etc/titaniumos/vm-hardening.json`**:
  - `sandbox_enabled: true`
  - `enable_gpu_virgl: false` and `enable_vulkan: false` (eliminates untrusted host virglrenderer 3D GPU shader parsing from guest VMs)
  - `enable_usb_passthrough: false`, `enable_audio_capture: false`, `enable_clipboard_sharing: false`
  - `shared_folder_default: "none"`, `disable_smt: true`
- **`/usr/share/policy/crosvm-seccomp-strict.policy`**:
  - Returns `EPERM` inside `crosvm` jails for `io_uring_setup`, `io_uring_enter`, `io_uring_register`, `userfaultfd`, `bpf`, `kexec_load`, `kexec_file_load`, `ptrace`, `process_vm_readv`, `process_vm_writev`, `perf_event_open`, `keyctl`, `add_key`, and `request_key`.
- **`profiles/appliance`**: Strips `crosvm`, `vm_host_tools`, `chunnel`, `seneschal`, and `termina-dlc` entirely while retaining host `nftables` and MAC randomization (`titaniumos-net-vm-isolation`).
