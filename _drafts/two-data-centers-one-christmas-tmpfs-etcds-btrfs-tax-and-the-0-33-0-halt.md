---
title: "Two Data Centers, One Christmas: A /run tmpfs Outage, Btrfs's etcd Tax, and Stopping at Node One"
published: false
layout: post
disqus: yes
fbcomments: no
category: blog
tags:
  - devlog
  - postmortem
  - systems-engineering
  - linux
  - btrfs
  - kubernetes
  - sre
photo_url: /img/2026-12-26-christmas-outage-postmortem-banner.jpg
description: "An honest Christmas Day systems postmortem: how /run tmpfs assets and a partial hotfix took down two sites, why Btrfs copy-on-write penalized etcd by 5.3x (1,932 ms to 362 ms after chattr +C), four compounding release-tornado bugs, and why halting a rolling upgrade at node 1 of 5 matters."
---

There is a special flavor of irony in publishing a morning blog post about `/run` `tmpfs` traps and deterministic boot safety—and then watching your fleet step on **every single rake in the yard** before midnight.

This Christmas was a three-act horror show. No sugarcoating, no victorious myth-making: just the exact chain of mistakes that broke two sites, the real filesystem and packaging bugs we unearthed at 1 AM, and the one boring rule that kept things from getting even worse.

![Four-act Christmas postmortem overview: /run tmpfs deadlock at Site 1, partial hotfix severing Site 2, Btrfs etcd CoW latency and missing nfs-common, and halting the v0.33.0 rollout at node 1 of 5](/img/2026-12-26-christmas-timeline-pulse.svg)

---

## 1. Act I — The `/run` `tmpfs` Catch-22 (6:28 AM)

Site #1 upgraded cleanly on paper from Axonwall to [`Eluvixos/eluvixos`](https://github.com/Eluvixos/eluvixos) `v0.30.0`, passed pre-flight checks, and rebooted.

Then the hosted edge VM refused to start: its Cloud-Init `user-data` / `meta-data` files **and** its `.efi` kernel lived under `/run/libvirt/qemu/...`. Because `/run` is `tmpfs`, the reboot wiped them clean. No edge VM meant no WAN uplink—which meant no network to download the missing `.efi`.

Even rolling back threw a curveball: `snapper rollback` aborted with `cannot detect am since default subvolume is unknown`. The magic flag when Btrfs doesn't have an explicit default subvolume is:

```sh
sudo snapper --ambit classic rollback <snapshot-id>
sudo reboot
```

Lesson #1: **if a service needs files under `/run` to establish networking, nothing downstream can heal it after a reboot.** Either store them on persistent storage or recreate them via a boot unit *before* starting the VM.

---

## 2. Act II — Repeating the Mistake on a Remote Gateway (10:54 PM)

The moment Site #1 came back online, we committed the cardinal sin of incident response: **we copied a single unit-file fix instead of shipping a complete, tested `.deb`**, dropped it into the staged ZFS Boot Environment of Site #2's remote gateway, and rebooted it *with zero out-of-band console access*.

It didn't come back. With the gateway offline, the management VPN terminated on that box went dark too. *Two data centers, one Christmas.*

> **Takeaway:** A partial hotfix that "probably matches" what rescued Site #1 is not a release. Never reboot a remote site's only gateway without verified OOB/IPMI access *and* a full packaged upgrade already proven on a non-gateway host.

---

## 3. Act III — Btrfs's 5.3× `etcd` CoW Tax & Missing `nfs-common`

Midnight moved to a five-node `k3s` cluster, which promptly became a diagnostic arcade:

- **Load average `152.5` → `3.39`:** One overloaded node dropped straight back to earth the moment we drained it (respecting PodDisruptionBudgets).
- **1.93-second `etcd` latency on Btrfs:** While the four ZFS peers sat happily at **`6–116 ms`**, the single Btrfs node stalled WAL replay with `fdatasync` times around **`1,932 ms`**. Setting `NOCOW` (`chattr +C`) on a fresh directory and copying with `--reflink=never` dropped latency **5.3×** to **`362 ms`**:

```sh
mkdir /var/lib/rancher/k3s/server/db/etcd.new
chattr +C /var/lib/rancher/k3s/server/db/etcd.new
cp -a --reflink=never /var/lib/rancher/k3s/server/db/etcd/. \
                      /var/lib/rancher/k3s/server/db/etcd.new/
```

- **Five silent NFS mounts:** The same Btrfs node was missing `nfs-common` (`mount.nfs`), stranding five RWX persistent-volume pods in `ContainerCreating` until installed and added to OS packaging.

Meanwhile, a sweeping `Axonwall` → `EluvixOS` rebrand collided with 20+ dependency bumps and **four releases in a single night** (`v0.30.0` → `v0.33.0`), turning up legacy signing-key allowlist mismatches, missing `RuntimeDirectory=`/`LogsDirectory=` entries, and Debian/Alpine GRUB theme drift.

![Dark isometric hardware cutaway contrasting a hollow virtual-machine chassis whose cyan contents evaporate upward off a frosted slab against a glowing amber stack of copy-on-write platters beside a sleek titanium platter firing a straight emerald laser](/img/2026-12-26-tmpfs-evaporation-and-btrfs-cow-amplification.jpg)

![Side-by-side diagram tracing the /run tmpfs reboot deadlock and snapper --ambit classic rollback on the left, and a bar chart showing etcd latency dropping from 1,932 ms to 362 ms on Btrfs after chattr +C compared to 6-116 ms on ZFS peers](/img/2026-12-26-tmpfs-rollback-and-btrfs-nocow.svg)

---

## 4. Act IV — Stopping at Node One (2:26 AM)

After getting all five cluster nodes green on `v0.30.0`, we rolled `v0.33.0` onto Node 1 first. Seven minutes post-reboot: no ping, no ARP.

And for the first time all day, we did the exact right thing: **we stopped immediately.** Nodes 2, 3, 4, and 5 remained untouched, `Ready`, and serving traffic on `v0.30.0`. Nobody gets a medal for hitting a hat trick at 2:30 AM.

![Dark macro editorial illustration showing five brushed-titanium server modules along an optical bus where the first crimson-amber faulted module is cleanly isolated behind a glowing emerald circuit-breaker gate keeping the four cyan modules behind it completely safe](/img/2026-12-26-blast-radius-circuit-breaker-and-rebrand-storm.jpg)

![Diagram showing four compounding release-tornado bugs across v0.30.0 to v0.33.0 above the v0.33.0 rolling upgrade circuit breaker halting at Node 1 while Nodes 2 through 5 stay Ready](/img/2026-12-26-release-tornado-and-circuit-breaker.svg)

---

## Quick Recap

| Act | What Broke | What Fixed It / What It Taught |
| :--- | :--- | :--- |
| **Site #1 (`06:28`)** | `/run` `tmpfs` wiped VM seeds + `.efi`; `snapper` refused plain rollback | `snapper --ambit classic rollback`; regenerate assets pre-start |
| **Site #2 (`22:54`)** | Partial hotfix rebooted remote gateway without OOB access | Never deploy unpackaged diffs to single points of failure |
| **Cluster (`00:00`)** | Load `152.5`; `etcd` `1,932 ms` on Btrfs; missing `nfs-common` | Drain, `chattr +C` (`362 ms`, 5.3× faster), package `nfs-common` |
| **`v0.33.0` (`02:26`)** | Node 1 silent on ping/ARP after 7 minutes | Halted immediately — 4 of 5 nodes stayed `Ready` |

## Three Rules Earned the Hard Way

- **Never put reboot-critical assets on `tmpfs`.** If losing `/run` strands your network uplink, your rollback path just became a physical drive.
- **Btrfs + `etcd` needs `chattr +C` before the files land.** Copy-on-write on a write-ahead log turns millisecond commits into multi-second stalls.
- **Circuit breakers beat heroics.** When Node 1 doesn't answer ARP, stop typing, keep the other four alive, and go to sleep.
