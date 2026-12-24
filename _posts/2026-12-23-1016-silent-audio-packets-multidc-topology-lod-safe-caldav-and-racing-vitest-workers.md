---
title: "1,016 Silent Audio Packets, Multi-DC Topology LOD, Safe CalDAV, and Racing Vitest Workers"
published: true
layout: post
disqus: yes
fbcomments: no
category: blog
tags:
  - devlog
  - systems-engineering
  - wearos
  - kubernetes
  - networking
  - security
  - typescript
  - testing
photo_url: /img/2026-12-23-silent-watch-topology-caldav-workers-banner.jpg
description: "Four sharp stories from the past 24 hours: why Wear OS Do Not Disturb silently muted 1,016 decoded TTS packets, building zoom-aware Multi-DC Topology Studio with failure simulation, hardening CalDAV sync against SSRF and credential redirects, and catching an OpenCode v1 schema bug plus a parallel Vitest temp-file race."
---

There is nothing quite as humbling as watching **1,016 audio packets** cross your network, decode cleanly on a smartwatch with zero errors, and produce complete, unbroken silence.

That was the centerpiece of a lively 24 hours—alongside giving multi-datacenter topology maps zoom-aware sanity, wiring up CalDAV sync without accidentally building an SSRF cannon, and catching two sneaky "works on my machine" traps in OpenCode and Vitest.

![Overview of four stories: silent Wear OS audio caused by Do Not Disturb aliasing, Multi-DC Topology Studio with zoom LOD and failure simulation, hardened CalDAV sync invariants, and OpenCode v1 plus Vitest worker isolation fixes](/img/2026-12-23-systems-engineering-pulse.svg)

---

## 1. 1,016 Decoded Audio Packets—and Dead Silence on the Wrist

When a voice assistant stops talking, you naturally suspect the LLM, the TTS engine, the WebSocket, or the codec. Here, every single one of those reported **100% green**:

- Server STT → LLM → TTS finished with `0` errors.
- The Wear OS client ([`WatchTalk/watchtalk-wearos`](https://github.com/WatchTalk/watchtalk-wearos), split out with full commit history via `git subtree split` earlier this month) received **`1,016` downlink packets (~89 KB)**.
- Decode failures: **`0`**.

Then `dumpsys audio` over wireless `adb` delivered the punchline in three lines:

1. **Wear OS aliases `STREAM_TTS` to `STREAM_MUSIC`.**
2. **Do Not Disturb (`zen_mode=1`) flipped `STREAM_MUSIC: Muted: true`**—even while `volume_music_speaker` happily reported `11`. (`STREAM_VOICE_CALL` stayed unmuted the whole time.)
3. **Wear OS blocks `adb` from clearing `zen_mode`.** No clever shell command could save the day; it took an actual human finger swiping down on the watch face to turn Do Not Disturb off.

Right alongside that, the backing router graduated from a single-host `systemd` unit into `k3s` behind internal cluster DNS (`<service>.<namespace>.svc.cluster.local`). Swapping static IPs for cluster DNS made failover cleaner, after clearing two classic `k3s` bumps: adding the toleration for `CriticalAddonsOnly=true:NoExecute`, and deleting the old pod so the `RWO` PVC detached cleanly.

> **Takeaway:** Always check the *final* mute gate on the device before rewriting your audio pipeline. Telemetry saying "decoded OK" only proves the bits arrived—not that the OS let the speaker make noise.

---

## 2. Multi-DC Topology Studio: Fighting Network Spaghetti With Zoom LOD

Once a network spans multiple datacenters, virtualized firewalls, VPN meshes, and Kubernetes clusters, drawing every port and pod at once turns your screen into a glowing bowl of ramen.

The Multi-DC Topology Studio update in [`axonwall/axonwall`](https://github.com/axonwall/axonwall) (`634e74d`, shipped in `v0.27.0`) attacks that problem with game-engine instincts:

- **Zoom-aware LOD (`lodMode: 'auto'`) and wallboard presets:** Views like *NOC Wallboard* collapse ports and workload clutter when zoomed out, expanding Kubernetes namespaces and interface details only as you zoom closer.
- **Three edge color modes + live NetFlow:** Toggle between `health`, `heatmap`, and `protocol` (`https`, `vpn`, `k3s`, `dns`, `ha`, `ssh`) with live animated traffic flow and RTT / packet-loss overlays.
- **Failure simulation and blast-radius focus:** `focusDepth` and `focusIsolate` highlight affected paths *before* you touch a live cluster.

![Dark isometric hardware cutaway showing emerald acoustic waves halting against a glowing amber ring in a matte-black wrist speaker core on the left, and a three-layer smoked-glass multi-datacenter network topology cube with pulsing cyan, emerald, and amber fiber arcs on the right](/img/2026-12-23-wearos-audio-and-multidc-topology.jpg)

![Side-by-side diagram contrasting Wear OS STREAM_TTS aliasing under Do Not Disturb on the left with the Multi-DC Topology Studio stack of auto LOD, NetFlow edge modes, and failure simulation on the right](/img/2026-12-23-wearos-zen-and-topology-lod.svg)

---

## 3. Secretary Mode 2.0: Syncing CalDAV Without Building an SSRF Cannon

Adding bidirectional CalDAV sync, read-only `.ics` feeds, approval queues, and spoken TTS briefings (`POST /api/v1/briefing/speak`) to [`Eluvixrouter/eluvix`](https://github.com/Eluvixrouter/eluvix) (`fdab3d7`) is awesome—until you realize "fetch a user-configured calendar URL" is the textbook recipe for an SSRF vulnerability.

So `caldav-sync.ts` and the briefing endpoints bake five non-negotiable invariants directly into the sync layer:

- **SSRF guard + DNS pinning:** Every outbound URL runs through `validateUpstreamHttpEndpoint`—even when unit tests inject a mock `fetchImpl`—and production traffic uses `fetchWithPinnedDnsAndRedirects` to block DNS rebinding.
- **Same-origin `href` checks:** Remote `href` paths returned by a CalDAV server must match the exact origin of `collectionUrl`, stopping a hostile server from redirecting credentials to another host.
- **Fail-closed mutations:** Outbound `PUT` / `DELETE` writes are refused unless `caldav.writeEnabled === true`.
- **Strict bounds:** HTTPS is required off loopback (plain HTTP only on loopback or an explicitly enabled LAN), `.ics` bodies cap at **`1 MiB` (`MAX_ICS_BYTES`)**, and requests time out after **`12s`**.
- **Dual-scope spoken briefings:** `POST /api/v1/briefing/speak` requires *both* `report` and `audio` scopes, while resolved secrets are never logged or returned.

---

## 4. Two Classic "Works on My Machine" Bugs Caught Live

### The One-Letter Schema Bug (`"providers"` vs `"provider"`)
The first live end-to-end Harness² dispatch through Eluvix using a local Ollama `qwen3:4b` model returned `HTTP 200` and a real deliverable—and immediately caught a real bug in the shipped integration ([PR #81](https://github.com/Eluvixrouter/eluvix/pull/81)).

The shipped runner and docs emitted OpenCode's **v2** config key (`"providers"`), which pinned OpenCode `v1.14.18` rejects at startup with `Unrecognized key: "providers"`. Switching to singular `"provider"` + `"npm": "@ai-sdk/openai-compatible"` + `options.apiKey: "{env:ELUVIX_API_KEY}"` (keeping the key strictly in the environment) fixed it cleanly—along with documenting `OLLAMA_CONTEXT_LENGTH=16384`, because Ollama's default `4096` context window quietly starves OpenCode's prompt.

### The Parallel Vitest Worker That Stole Another Test's Config
In CI, 1 of 331 Next.js tests failed (a pre-existing race, not a regression from the merge that preceded it) with `expected ['next-lemonade'], got ['sglang-1']` ([PR #80](https://github.com/Eluvixrouter/eluvix/pull/80)). The suite *already* isolated XDG directories per worker—yet `deployLocal()` bypassed XDG and wrote to a single shared `os.tmpdir()/eluvix-test-config/config.json`.

Whenever the SGLang compose test landed between another worker's seed and read-back, the assertion flipped. Four lines ended the race permanently:

```ts
export function getTestLocalConfigDir(): string {
  const worker = process.env.VITEST_WORKER_ID ?? String(process.pid);
  return path.join(os.tmpdir(), `eluvix-test-config-${worker}`);
}
```

![Dark macro hardware-and-optics illustration showing an emerald calendar crystal core protected by concentric cyan optical shield rings deflecting a rogue crimson beam on the left, beside two parallel brushed-aluminum worker channels separated by a thick glass partition carrying isolated cyan and violet data ribbons on the right](/img/2026-12-23-caldav-ssrf-shield-and-isolated-workers.jpg)

![Diagram showing four CalDAV SSRF and security guard cards on top above two side-by-side cards comparing OpenCode v1 vs v2 schema drift and parallel Vitest worker temp-directory isolation](/img/2026-12-23-caldav-guards-and-live-traps.svg)

---

## Quick Recap

| Story | What Went Wrong / Challenge | The Fix |
| :--- | :--- | :--- |
| **Wear OS silent audio** | `1,016` packets decoded cleanly, zero sound | `STREAM_TTS` aliased to muted `STREAM_MUSIC` under `zen_mode=1` |
| **Multi-DC Topology** | Full-graph network maps collapse into clutter | Zoom-aware LOD, NetFlow edge modes, RTT/loss, failure sim |
| **Secretary CalDAV sync** | Fetching calendar URLs invites SSRF & redirect leaks | DNS pinning, same-origin `href`, fail-closed writes, `1 MiB` cap |
| **OpenCode & Vitest** | `"providers"` rejected on v1.14; shared `/tmp` test race | Singular `"provider"` + env ref; `VITEST_WORKER_ID` temp dir |

## Three Rules to Keep

- **Check the dumbest mute switch first.** Zero decode errors means your transport works—not that the OS speaker isn't muted by Do Not Disturb.
- **Keep security invariants next to `fetch()`.** Validate outbound URLs, pin DNS, check `href` origins, and fail closed on mutations *even inside tests*.
- **Never trust a fixed temp path in parallel CI.** One shared `/tmp` filename will always pass locally and flake at the worst possible time.
