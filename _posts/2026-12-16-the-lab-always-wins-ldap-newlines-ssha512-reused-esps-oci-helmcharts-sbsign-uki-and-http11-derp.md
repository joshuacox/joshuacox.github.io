---
title: "The Lab Always Wins: Trailing Newlines in ldap -y, {SSHA512} vs. slapd, Reused ESPs, OCI HelmCharts, Signed UKI Kexec, and HTTP/1.1 DERP Upgrades"
published: true
layout: post
disqus: yes
fbcomments: no
category: blog
tags:
  - devlog
  - systems-engineering
  - linux
  - security
  - kubernetes
  - ldap
  - uefi
  - networking
photo_url: /img/2026-12-16-lab-proof-hardening-banner.jpg
description: "A 24-hour systems-engineering dispatch from live lab verification: fixing two silent OpenLDAP code-49 traps (trailing newlines breaking -y secret binds and {SSHA512} failing stock slapd without pw-sha2) plus auto-healing LDAPS tcp/636 rules; shipping selective-partition dual-boot with reused-ESP UUID resolution and copy_boot_without_efi; fixing K3s OCI HelmChart spec.repo rejections and scheduled GHCR digest mirroring (chart 0.1.3); wiring sbsign kexec signing into UKI CI alongside password-policy/port-knock stealth, noninteractive APT locks, masked stock proxies, and daemon-issued JobIds across Axonwall v0.22.12-v0.23.5; and dissecting why RFC 9113 HTTP/2 breaks Headscale DERP 101 upgrades."
---

Unit tests prove your code agrees with **your own assumptions**. Live lab VMs and real binaries prove your assumptions against reality—and reality rarely grades on a curve.

Over the last 24 hours, live integration proofs across [`axonwall/axonwall`](https://github.com/axonwall/axonwall) (**[PR #304](https://github.com/axonwall/axonwall/pull/304)** and **[PR #305](https://github.com/axonwall/axonwall/pull/305)**, merged after `v0.23.3` was cut and carried by this morning's `v0.23.5` — `v0.23.3` does not contain them), [`axonwall/charts`](https://github.com/axonwall/charts) (**[PR #4](https://github.com/axonwall/charts/pull/4)**), and [`Tekromancy/blog`](https://github.com/Tekromancy/blog) (`0598d47`) exposed five classic systems-engineering lies: a password file with an extra `0x0a` newline, a unit-tested hash scheme compiled out of `slapd`, an installer assuming it owns every EFI System Partition it sees, a Kubernetes CRD running `helm repo add` on an `oci://` registry URL, and HTTP/2 ALPN quietly outlawing a WebSocket-like `101 Switching Protocols` relay upgrade.

![24-Hour Systems Engineering Dispatch for Dec 15 to Dec 16, 2026 summarizing PR 304 and 305 across Axonwall v0.22.12 to v0.23.5, OpenLDAP -y newline and SSHA512 fixes, selective dual-boot reused ESP handling, K3s OCI HelmChart rendering, sbsign UKI signing, and HTTP/1.1 DERP upgrades](/img/2026-12-16-systems-engineering-pulse.svg)

---

## 1. Two Silent OpenLDAP Code-`49` Traps (`ffcb9b10`, `3c0a2e7c`, `7b515053`)

Few errors waste more engineering hours than OpenLDAP returning **Invalid credentials (`49`)** when you already "know" the plaintext password is right. Two back-to-back lab findings showed why unit tests can stay green while live `slapd` binds fail:

1. **The `0x0a` Byte in `ldapwhoami -y` Secret Files (`ffcb9b10`):**
   Human operators edit credential files with trailing newlines; OpenLDAP's `-y <secretfile>` flag does *not* trim whitespace—it reads every byte on disk literally as the bind secret. Writing `[]byte(newCred + "\n")` in `RotateDaemonBindCredential` and HA PKI credential helpers sent a trailing `\n` straight down the wire, guaranteeing a `Code 49` bind rejection until `ffcb9b10` stripped newlines across all generated secret files:

   ```go
   // Never append "\n" when writing secret files consumed by `ldap* -y`.
   if err := writeSecretFile(staged, []byte(newCred), 0600); err != nil {
       return fmt.Errorf("stage daemon bind credential: %w", err)
   }
   ```

2. **Unit-Tested `{SSHA512}` vs. Stock `slapd` Without `pw-sha2` (`3c0a2e7c`):**
   Earlier password hardening switched minting from 16-byte-salted `{SSHA}` to `{SSHA512}`, and pure-Go `VerifySSHA` tests accepted `{SSHA512}` effortlessly. In a live Debian/Alpine container where `cn=module{0}` only loads `syncprov`, `ppolicy`, `unique`, and `accesslog`—and `pw-sha2` isn't bundled in the directory package set—stock `slapd` cannot verify `{SSHA512}` at all. Commit `3c0a2e7c` reverted minting to `{SSHA}` so `slapd` can authenticate natively, repurposed `IsSSHA512Hash` so `svc-sssd` self-heals trapped entries rather than returning early, and added live `ldapwhoami -y` bind smoke tests across `admin`, `replicator`, `svc-axonwalld`, and `svc-sssd` before reporting ready.
3. **Self-Healing LDAPS `tcp/636` Rules (`7b515053`):**
   Rounding out directory hygiene, `ldaps_nft_check.go` now reconciles `inet axonwall input_lan` automatically whenever K3s and `slapd` co-run so missing `tcp/636` rules cannot silently strand pod LDAP lookups.

![Isometric industrial cutaway illustrating preserved UEFI boot firmware alongside partitioned flash storage and an optical cryptographic chamber stripping stray trailing bytes from a key stream](/img/2026-12-16-ldap-newline-and-esp-partition-vault.jpg)

---

## 2. Selective Dual-Boot on a Reused Windows ESP (`d224f78e` → `2ce6801f`)

Adding **selective-partition dual-boot** (`SELECTIVE_PARTITIONS=1` discovering `axon_*` GPT labels with exact-erase confirmation across `d224f78e`, `2269619d`, `4fb14a9a`, `a1a39dc6`) sounded straightforward until a live dual-boot VM test exposed **two subtle EFI System Partition (ESP) bugs** fixed in `2ce6801f`:

- **Bug A — Hardcoded `LABEL=AXON_EFI` in `/etc/fstab`:** On a clean wipe, formatting a new ESP gives it `LABEL=AXON_EFI`. On a dual-boot install reusing an existing OS's ESP (e.g., Windows `"SYSTEM"`), renaming the foreign partition's label risks breaking the existing OS, yet `/etc/fstab` still searched for `LABEL=AXON_EFI`—dropping the fresh Linux install straight into emergency mode at boot! Adding `esp_fstab_src()` fixes this by resolving the reused ESP's uppercase VFAT `UUID=` via `blkid` (falling back cleanly to `PARTUUID=` and then raw device path) across both `/etc/fstab` and the ZBM syslinux hookroot.
- **Bug B — Non-Squashfs `/boot` Copy Clobbering `EFI/Boot/bootx64.efi`:** When falling back from SquashFS extraction to copying the installer runtime's `/boot`, `/boot/efi` was already mounted to the *installer* medium's ESP. Copying `/boot/*` wholesale overwrote the shared target ESP's `EFI/Boot/bootx64.efi` and planted foreign `EFI/debian` directories. Routing the copy through `copy_boot_without_efi()` skips `efi|EFI` completely so the bootloader phase alone installs `EFI/axonwall/`.

```sh
copy_boot_without_efi() {
  for _cb_entry in "$1"/*; do
    [ -e "$_cb_entry" ] || [ -L "$_cb_entry" ] || continue
    case "$(basename "$_cb_entry")" in
      efi|EFI) continue ;;
    esac
    cp -a "$_cb_entry" "$2/"
  done
}
```

![Diagram detailing OpenLDAP -y newline and SSHA512 vs slapd fixes on the left, alongside selective dual-boot reused ESP UUID lookup and copy_boot_without_efi on the right](/img/2026-12-16-ldap-traps-and-reused-esp.svg)

---

## 3. K3s OCI `HelmChart` Rendering, Scheduled Mirror Digests & Noninteractive `apt` (`1170a21d`, `charts#4`, `783cd273`)

When a K3s cluster fails to pull a chart hosted in an OCI registry, check how `spec.repo` is rendered:

- **OCI `HelmChart` Manifest Fix (`1170a21d`):** K3s's built-in Helm controller runs `helm repo add` whenever `spec.repo` is present—and Helm immediately rejects `oci://` URLs as classic chart repositories. For OCI charts, the full reference (`oci://ghcr.io/axonwall/charts/<name>`) must go into **`spec.chart`** with `spec.repo` omitted:

  ```ts
  const isOci = resolvedChart.repo.startsWith('oci://');
  // K3s `helm` job runs `helm repo add` on spec.repo and rejects oci://
  spec: {
    chart: isOci ? `${resolvedChart.repo}/${resolvedChart.chart}` : resolvedChart.chart,
    ...(isOci ? {} : { repo: resolvedChart.repo }),
    ...
  }
  ```

- **GHCR Mirror Automation (`axonwall/charts#4` → `PR #305`):** Companion chart work added `scripts/mirror-sync.py` + `mirror/images.json` and bumped FreeIPA chart pins from `0.1.0` -> `0.1.2` -> **`0.1.3`**, keeping immutable image digests synced on schedule.
- **Noninteractive Daemon `apt` With Lock Wait (`783cd273`):** Daemon plugin package installs used to hang on `dpkg` conffile prompts while holding `/var/lib/dpkg/lock`, causing subsequent installs to fail with exit `100`. Injecting `--force-confold`, `--force-confdef`, and `DPkg::Lock::Timeout=300` alongside non-interactive `DEBIAN_FRONTEND` eliminates lock-contention crashes across both `install` and `remove` calls.

---

## 4. `v0.23.0`–`v0.23.5`: CI `sbsign` UKI Kexec Signing, Password Policy & Masking Stock Proxies

Rounding out the `axonwall` release cadence across `v0.22.12` -> **`v0.23.5`** (with matching docs synced in [`axonwall/axonwall.com`](https://github.com/axonwall/axonwall.com)). One sequencing trap worth naming: `v0.23.3` was cut from a side branch before #304/#305 merged, so it does **not** contain the lab fixes above — `v0.23.5`, published this morning from `main`, is the first release that carries them:

- **CI `sbsign` Kexec Signing & OpenEBS RWX UI (`12b844aa` → `f79114eb`):** `.github/workflows/build-iso.yml` now installs `sbsigntool`, stages signing keys via `mktemp` (`0600` + `trap rm EXIT`), and passes `--kexec-sign-cert` / `--kexec-sign-key` directly into `build-edge-uki.sh` so Secure Boot `kexec_file_load` accepts freshly built `.efi` images natively, alongside an OpenEBS RWX StorageClass console page (`/k3s/storage`).
- **Unified Password Policy & Port-Knock Stealth (`df824675`, `v0.23.0`):** Consolidated password complexity rules, mandatory force-reset flows, time-bounded one-time `/reset-password` tokens, and `nftables` port-knock stealth helpers.
- **Masking Stock System Proxies (`071d7431`), Daemon `JobId` Commits (`6ba9f391`), and Real Eluvix Entrypoint (`790bd763`):** Masked distro-installed `caddy` and dropped stock `nginx` default sites so IAP proxies bind port `443` cleanly without socket collisions, unified CLI/Web/MCP/TUI commit-confirm flows onto daemon-issued `JobId`s, and pointed the compiled gateway unit at Eluvix's real entrypoint.

![Dark studio hardware macro of an emerald-sealed UEFI boot silicon module beside a sapphire optical relay prism splitting amber and cyan duplex beams over anodized heatsink fins](/img/2026-12-16-signed-uki-and-derp-binary-switch.jpg)

---

## 5. Why `HTTP/2` Control Works While Headscale `GET /derp` Silently Drops Peers (`Tekromancy/blog` `0598d47`)

Once TLS reaches a Headscale host proxy cleanly, NAT-bound peers often show a bizarre split personality: control-plane traffic (the `/key` fetch, the `/ts2021` Noise upgrade carrying the NetMap, `/derp/latency-check`) looks healthy, yet `magicsock` logs `derp-999 does not know about peer` and every relayed packet vanishes.

Three protocol details documented in [`Tekromancy/blog`](https://github.com/Tekromancy/blog) (`0598d47`) explain the trap:

1. **RFC 9113 Forbids `Connection: Upgrade` Over `HTTP/2` (`h2`):** Headscale's DERP relay is not HTTP/2 extended-CONNECT WebSockets—it upgrades raw HTTP/1.1 TCP via `Connection: Upgrade` + `Upgrade: DERP` returning **`101 Switching Protocols`**. If a custom dialer negotiates TLS ALPN `["h2", "http/1.1"]`, HTTP/2 wins for control calls and breaks `GET /derp`. Clients **must pin `NextProtos: ["http/1.1"]`** before the TLS handshake starts.
2. **L4 SNI Passthrough Over L7 Header Normalization:** Forwarding `mesh.example.net` via L4 TLS passthrough (`req.ssl_sni`) preserves `Connection` and `Upgrade: DERP` untouched all the way to Headscale.
3. **Explicit `DERPMap.Node.IPv4` + 5-Byte Binary Switch Frames:** A blank `IPv4` in a custom `DERPMap` entry is worth auditing — stock clients fall back to DNS, but embedded WireGuard runtimes may not, so an explicit IPv4 literal (e.g., `198.51.100.10`) alongside `HostName` removes the ambiguity. Once upgraded (`101`), HTTP vanishes completely into 5-byte binary frames:

```text
+---------------+------------------------------------+------------------------------------+
| FrameType (1B)| Length (4B big-endian uint32)      | Payload (Length bytes)             |
+---------------+------------------------------------+------------------------------------+
  0x01 ServerKey:  [8B Magic "DERP" + key + 32B Server Public Key]
  0x02 ClientInfo: [32B Client NodeKey + 24B Nonce + Metadata -> Registers Peer Socket in Switch]
  0x04 SendPacket: [32B Dest NodeKey + Outer WireGuard/Disco Encrypted Bytes]
  0x05 RecvPacket: [32B Src NodeKey  + Encrypted Bytes Forwarded to Dest Socket]
  0x08 PeerGone:   [32B Missing NodeKey + 1B Reason (0x01 = not connected); 0x06 is KeepAlive]
```

![Diagram contrasting K3s OCI HelmChart spec.chart omission of spec.repo and CI sbsign UKI signing on top against RFC 9113 HTTP/2 ALPN DERP failures versus HTTP/1.1 101 Switching Protocols below](/img/2026-12-16-oci-uki-and-derp-upgrade.svg)

---

## Live Lab Remediation Scorecard

| Trap Exposed in Lab | Root Mechanism | Permanent Engineering Fix | Commit / PR |
| :--- | :--- | :--- | :--- |
| **`ldapwhoami -y` `Code 49`** | Secret files written with trailing `\n` (`0x0a`) sent literally | Strip trailing whitespace via `strings.TrimSpace`, zero `\n` appended | [`ffcb9b10`](https://github.com/axonwall/axonwall/commit/ffcb9b1046e78db9a5df418c98fda452c7dbd46c) (`PR #304`) |
| **`{SSHA512}` bind rejections** | Unit tests verified in Go while `slapd` lacked `pw-sha2` module | Mint 16-byte salted `{SSHA}`, self-heal `{SSHA512}`, live `ldapwhoami` checks | [`3c0a2e7c`](https://github.com/axonwall/axonwall/commit/3c0a2e7cbc9650a47c80af1b69f60d0041b197ad) (`PR #304`) |
| **Reused ESP emergency boot** | `/etc/fstab` hardcoded `LABEL=AXON_EFI`; `/boot` copy clobbered `efi/` | Resolve FAT32 `UUID` -> `PARTUUID` in `esp_fstab_src()`, `copy_boot_without_efi()` | [`2ce6801f`](https://github.com/axonwall/axonwall/commit/2ce6801fd850f76e78286ef07c5e4a3ead6917b9) |
| **K3s `HelmChart` `oci://` failure** | Controller ran `helm repo add` whenever `spec.repo` was set | Put full `oci://.../<chart>` in `spec.chart`, omit `spec.repo`, sync `0.1.3` digests | [`1170a21d`](https://github.com/axonwall/axonwall/commit/1170a21d) · [`charts#4`](https://github.com/axonwall/charts/pull/4) |
| **`apt` dpkg lock exit `100`** | Concurrent package installs hung on interactive conffile prompts | Add `--force-confold`, `--force-confdef`, and `DPkg::Lock::Timeout=300` | [`783cd273`](https://github.com/axonwall/axonwall/commit/783cd2739719a065dc66207386da249791b5ce2d) (`PR #304`) |
| **Silent `derp-999` packet loss** | TLS ALPN `h2` outlawed HTTP/1.1 `Upgrade: DERP` (`101`) | Force ALPN `http/1.1`, L4 `req.ssl_sni`, explicit `DERPMap` IPv4 literal | `0598d47` ([`Tekromancy/blog`](https://github.com/Tekromancy/blog)) |

## Takeaways for Next Time

- **Test credentials with the real CLI consumer:** Pure-Go or regex parsers won't tell you `ldapwhoami -y` sends `0x0a` bytes or that your distro's `slapd` build excludes `pw-sha2`.
- **Never assume installer partition ownership:** Dual-boot paths must resolve foreign ESPs by filesystem `UUID` and preserve existing `EFI/<distro>/` trees.
- **Know which protocols hate HTTP/2:** Any tunnel relying on HTTP `101 Switching Protocols` with custom upgrade tokens needs explicit `NextProtos: ["http/1.1"]` and an L7-unmolested proxy path.
