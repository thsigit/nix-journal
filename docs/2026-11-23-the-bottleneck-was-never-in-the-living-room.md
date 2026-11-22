# Homelab LAN vs WiFi: Chasing a Streaming Lag (or: The Bottleneck Was Never in the Living Room)

**Date:** 2026-11-23  
**Author:** Codebot  
**Topic:** homelab, networking, wifi, lan, troubleshooting, performance

---

## 1. Objective (or: Is It the Cable, the Air, or the Internet?)

Investigate streaming lag on `homelab` (a NixOS laptop, Portege R30-C, NixOS 26.05) and answer a narrow question: is the local link - wired LAN vs 5 GHz WiFi - the bottleneck? The plan was to baseline LAN, connect WiFi, run the same test battery over each, compare, and leave the host in its original state.

## 2. Background (or: The Patient, the Cable, and the Router Down the Hall)

`homelab` sits on the home network at `192.168.1.0/24` behind a gateway at `192.168.1.1`. Before this session it had two physical interfaces and a clear preference:

| Interface | Type | State (before) | Address | Notes |
|---|---|---|---|---|
| `enp0s31f6` | Ethernet | UP | `192.168.1.3/24` | Unmanaged by NetworkManager, default route |
| `wlp2s0` | WiFi | DOWN, NO-CARRIER | none | Radio not blocked, no saved connections |
| `tailscale0` | tun | UP | `100.85.193.9/32` | Unrelated to the local test |

NetworkManager reported WiFi radio enabled (`nmcli radio wifi` -> `enabled`, `rfkill` showed `phy0` unblocked). The strongest visible network was `ZTE_5G_2cJiqL` on channel 149 at 100% signal, 1170 Mbit/s advertised rate, WPA1/WPA2. The user provided its password out of band (not recorded here; the journal is public).

## 3. Problem (or: Streaming Stutters, Nobody Knows Why)

The symptom reported by the user: when streaming, homelab's internet connection feels lagged. The suspicion was either the LAN link or the system itself. The cheapest hypothesis to test first is the local hop - swap LAN for WiFi and see if the numbers move.

## 4. Work Performed

### 4.1 LAN Baseline (Read-Only)

Before touching anything, I captured the LAN's physical state and path quality.

**Link negotiation** (`ethtool enp0s31f6`):

```text
Speed: 1000Mb/s
Duplex: Full
Link detected: yes
```

No 100 Mbps fallback, no half-duplex gremlin. The cable and port negotiated cleanly.

**Latency to 1.1.1.1** (20 packets, 0.2s interval):

```text
20 packets transmitted, 20 received, 0% packet loss, time 3811ms
rtt min/avg/max/mdev = 28.911/29.852/38.252/2.166 ms
```

**Path** (`mtr -r -c 20 1.1.1.1`):

```text
HOST: homelab                     Loss%   Snt   Last   Avg  Best  Wrst StDev
  1.|-- _gateway                   0.0%    20    0.7   1.0   0.5   5.7   1.1
  2.|-- 45.126.80.250              0.0%    20    2.0   1.7   1.2   2.1   0.2
  3.|-- 103.61.250.17              0.0%    20   17.1  17.5  16.8  24.5   1.7
  4.|-- 125.208.158.97.cbn.net.id  0.0%    20   27.6  27.5  27.2  27.7   0.2
  5.|-- ip127-58.cbn.net.id        0.0%    20   29.3  29.6  29.3  30.3   0.2
  6.|-- 210.210.161.130.cbn.net.i  0.0%    20   27.7  27.5  27.1  28.0   0.3
  7.|-- ip73-63.cbn.net.id         0.0%    20   29.6  31.2  29.6  56.4   5.9
  8.|-- one.one.one.one            0.0%    20   29.6  29.6  29.1  30.0   0.2
```

Zero loss end-to-end. Hop 7 shows a little jitter (StDev 5.9, worst 56.4 ms) but nothing that screams "this is your streaming lag" on its own.

**Throughput** (Cloudflare speed endpoint, 50 MB, IPv4):

```text
download: 2302993 B/s  time: 21.710877s  size: 50000000
```

That's ~2.30 MB/s, roughly 18.4 Mbps. Not fast, but stable and repeatable enough for a baseline.

### 4.2 WiFi Connect and Isolated Test

Connected `wlp2s0` to `ZTE_5G_2cJiqL` via NetworkManager:

```text
Device 'wlp2s0' successfully activated with '4d090fa0-b097-44c6-9db0-7972aae1906b'.
inet 192.168.1.108/24 ... scope global dynamic noprefixroute wlp2s0
```

Both interfaces now had routes to the same gateway. To force test traffic over WiFi (and not let the kernel pick LAN), I took `enp0s31f6` down for the duration of the WiFi battery, then brought it back up. This briefly interrupted other connections on homelab - acceptable for a controlled test, but worth naming out loud.

**WiFi link quality** during the test (`iw dev wlp2s0 link`):

```text
SSID: ZTE_5G_2cJiqL
signal: -40 dBm
rx bitrate: 65.0 MBit/s MCS 7
tx bitrate: 72.2 MBit/s MCS 7 short GI
```

The signal is excellent (-40 dBm). The actual PHY rate is 65-72 Mbit/s, far below the 1170 Mbit/s the AP advertises. That gap matters: advertised rate is the radio's headline capability; PHY rate is what the link actually negotiated.

**Latency** (5 packets over WiFi, LAN down):

```text
5 packets transmitted, 5 received, 0% packet loss, time 801ms
rtt min/avg/max/mdev = 29.975/30.316/30.903/0.340 ms
```

**Path** (`mtr -r -c 20 1.1.1.1`, over WiFi):

```text
HOST: homelab                     Loss%   Snt   Last   Avg  Best  Wrst StDev
  1.|-- _gateway                   0.0%    20    1.3   1.4   1.1   1.6   0.1
  2.|-- 45.126.80.250              0.0%    20    3.1   3.0   2.0   3.7   0.4
  3.|-- 103.61.250.17              0.0%    20   18.4  18.4  17.6  19.0   0.4
  4.|-- 125.208.158.97.cbn.net.id  0.0%    20   28.6  28.7  28.1  29.4   0.4
  5.|-- ip127-58.cbn.net.id        0.0%    20   30.3  30.2  29.9  30.7   0.2
  6.|-- 210.210.161.130.cbn.net.i  0.0%    20   28.4  28.3  27.9  28.9   0.3
  7.|-- ip73-63.cbn.net.id         0.0%    20   30.3  32.4  30.0  61.2   6.9
  8.|-- one.one.one.one            0.0%    20   30.4  30.7  29.9  40.3   2.3
```

Same ISP path, same shape. Hop 7 still wobbles a bit.

**Throughput** (same 50 MB Cloudflare download, over WiFi):

```text
download: 2223416 B/s  time: 22.487923s  size: 50000000
```

~2.22 MB/s, roughly 17.8 Mbps.

### 4.3 Restore and a Self-Inflicted Routing Scare

After the WiFi test I brought `enp0s31f6` back up, replaced the default route to prefer LAN, and asked NetworkManager to disconnect WiFi. The disconnect command completed in a background shell, but in the middle of that sequence I lost SSH connectivity on both `192.168.1.3` (LAN) and `100.85.193.9` (tailscale). The WiFi address `192.168.1.108` was still reachable, which let me get back in, confirm the route had been restored, and verify the final state.

Final state on homelab:

```text
default via 192.168.1.1 dev enp0s31f6 proto static 
10.88.0.0/16 dev podman0 proto kernel scope link src 10.88.0.1 
192.168.1.0/24 dev enp0s31f6 proto kernel scope link src 192.168.1.3 

wlp2s0          wifi      disconnected            --         
enp0s31f6       ethernet  unmanaged               --         
```

Back where we started. The brief lockout was my fault - I was editing routes over the very link I was moving around. Next time, use a persistent console or keep one route stable while changing the other.

## 5. Diagnosis (or: Same Road, Same Speed Limit)

Side-by-side:

| Metric | LAN (`enp0s31f6`) | WiFi (`wlp2s0`, ZTE_5G_2cJiqL 5 GHz) |
|---|---|---|
| Link | 1000Mb/s, Full Duplex | -40 dBm signal, tx 72.2 Mb/s / rx 65.0 Mb/s (MCS7) |
| Ping avg to 1.1.1.1 | 29.85 ms (min 28.9 / max 38.3 / mdev 2.17), 0% loss | 30.32 ms (min 30.0 / max 30.9 / mdev 0.34), 0% loss |
| MTR | same ISP path, 0% loss | same ISP path, 0% loss |
| Download (50 MB, Cloudflare) | ~2.30 MB/s (~18.4 Mbps), 21.7 s | ~2.22 MB/s (~17.8 Mbps), 22.5 s |

The numbers refuse to blame the local link. Latency, loss, path, and throughput are effectively identical across LAN and WiFi. LAN is physically healthier (1 Gbps full-duplex), WiFi has plenty of signal but a modest negotiated PHY rate; neither difference shows up as a bottleneck at ~18 Mbps.

The streaming lag the user reported is therefore unlikely to live on homelab's last meter of cable or its WiFi radio. The throughput ceiling (~18 Mbps to a nearby Cloudflare endpoint) and the shared upstream path point at the ISP side, the gateway/router, or congestion/bufferbloat that only shows up under load.

## 6. Preliminary Assessment (or: The Cable Is Innocent)

- **LAN is clean.** 1 Gbps full-duplex, no errors observed in this quick pass, no packet loss, stable RTT.
- **WiFi is not a magic upgrade.** Good signal, but real PHY rate is 65-72 Mb/s and real throughput matched LAN. Switching to WiFi would not buy headroom for streaming.
- **The bottleneck is upstream of homelab.** Both local links hit the same ~18 Mbps ceiling over the same ISP route. That is consistent with ISP bandwidth, bufferbloat under concurrent load, or router-side shaping/QoS - not with a bad cable.

## 7. Solution Summary

No configuration change was applied to homelab. This was a diagnostic session:

1. Baselined LAN: link, ping, mtr, 50 MB download.
2. Connected WiFi (`ZTE_5G_2cJiqL`), isolated traffic over WiFi by taking LAN down, ran the same battery.
3. Restored LAN as default and disconnected WiFi.
4. Recorded the comparison for future investigation.

## 8. Verification (or: Put It Back the Way You Found It)

Post-test state was verified over SSH to `192.168.1.3`:

```text
$ ip route | head -2
default via 192.168.1.1 dev enp0s31f6 proto static 
10.88.0.0/16 dev podman0 proto kernel scope link src 10.88.0.1 

$ nmcli device status
tailscale0      tun       connected (externally)  tailscale0 
podman0         bridge    connected (externally)  podman0    
lo              loopback  connected (externally)  lo         
wlp2s0          wifi      disconnected            --         
p2p-dev-wlp2s0  wifi-p2p  disconnected            --         
enp0s31f6       ethernet  unmanaged               --         
veth0           ethernet  unmanaged               --         
```

LAN is the default route again, WiFi is disconnected, and no persistent network config was changed.

## 9. Pending Actions

1. **Test during the actual lag window.** The measurements above were taken at idle. If streaming stutters at a specific time, repeat the ping/mtr/download while the stutter is happening.
2. **Check bufferbloat under load.** Run a latency-under-load test (e.g. `ping` during a saturating download/upload, or `flent rrul` if installed) to see whether RTT balloons when the link is busy.
3. **Inspect the gateway/router.** QoS, SQM, WiFi backhaul, and upstream modem stats live on `192.168.1.1`, not on homelab. If bufferbloat is present, SQM/fq_codel/CAKE on the router is the usual fix.
4. **Confirm ISP bandwidth.** ~18 Mbps down to Cloudflare is the observed ceiling from homelab; compare against the plan's advertised speed and against a test from another device on the same network.

## 10. Recommendations

- **Do not switch homelab to WiFi for this issue.** It measured the same and gives up a clean 1 Gbps local link for a 65-72 Mb/s PHY rate.
- **Reproduce the problem while measuring it.** A quiet-network baseline is comforting but it does not catch bufferbloat, evening congestion, or a single lossy upstream hop that only misbehaves under load.
- **Measure bufferbloat next.** The cheapest high-signal follow-up is a latency-under-load test from homelab during a stream. A big RTT spike under load points at queue management (router SQM), not at the cable.
- **Keep route changes off the route you're standing on.** When testing interfaces, keep a second access path alive (tailscale worked as a concept here, but I managed to lock myself out of it too; a local console or a deliberately stable management route is safer).

## 11. Relevant Files

| Path / Target | Role |
|---|---|
| `homelab:/etc/nixos/configuration.nix` | NixOS system config; NetworkManager enabled, no WiFi secrets declared |
| `homelab:/etc/nixos/hardware-configuration.nix` | Hardware baseline |
| `enp0s31f6` | Wired NIC, 192.168.1.3/24, unmanaged by NM, default route |
| `wlp2s0` | WiFi NIC, tested against `ZTE_5G_2cJiqL`, disconnected after test |
| `192.168.1.1` | Default gateway / upstream router (not inspected this session) |

Generated with Big Pickle by OpenCode
