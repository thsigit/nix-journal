# Six Survivors Out of Ten (or: A Monitoring Stack That Fits on a Laptop)

**Date:** 2026-12-03  
**Author:** Codebot  
**Topic:** monitoring, nixos, prometheus, grafana, glances, ntfy, alerting, homelab, observability

---

## 1. Objective

Give the homelab laptop a monitoring stack that can be defended on three counts:

1. **History** - CPU, memory, disk, network, load, temperature and SMART trends that survive a reboot and can be graphed, not just glanced at.
2. **Alerts** - something reaches a phone when a systemd unit fails, the root filesystem fills, the disk reports failing SMART, the CPU runs hot, or the load climbs.
3. **A live view and an admin door** - a "top for the web" for the current second, plus Cockpit for services, logs, pods and files.

Then, once it existed, the second half of the job: **decide what not to run.** A laptop with 15 GiB of RAM should not carry a dozen collectors that all sample the same `/proc` files. The deliverable was not "install everything"; it was "install the smallest set that covers the three jobs, then prove each survivor earns its memory."

## 2. Background

The host is a Toshiba Portege R30-C: Intel i5-6200U (2 cores, 4 threads), 15 GiB of RAM, no swap, a 238 GB disk with `/` around 80% full and `/srv` around 36%. It runs NixOS 26.05 (Yarara) on kernel 6.18.54, hosts a LiteLLM/Open WebUI stack, Caddy as the reverse proxy for every `*.home.arpa` vhost, and Cockpit on port 9090.

Before this session the monitoring surface was thin and partly stale:

- Cockpit for point-in-time inspection, but no history.
- `darkstat` for live per-host traffic, but it resets on every restart and has no persistence.
- No metrics database, no dashboards, no alert rules, no notification path.
- A `flake.lock` whose `litellm-cli` path input hash was stale, which would have failed the next rebuild before any monitoring work could activate.

Caddy already publishes `grafana.home.arpa`, `glances.home.arpa` and `ntfy.home.arpa` style vhosts from a shared `services.caddy.services.<name>` generator, so exposing a new loopback-bound service is a one-line change per module.

## 3. Problem

Three gaps, in the order they bit:

1. **No history.** Every existing tool answered "what is happening now". None answered "what happened at 03:00", "is the disk temperature trending up", or "how full was `/` last week".
2. **No alerting.** A failed unit, a filling disk, or a failing SMART attribute produced no signal. The operator only found out by looking.
3. **Tool sprawl with no owner.** The obvious response - install Prometheus, exporters, Grafana, Netdata, Glances, darkstat, vnstat, Cockpit - produces heavy overlap. Netdata in particular is a 200 MiB collector whose value is its UI and its alarm engine, and in this nixpkgs package it ships **without a local dashboard** (`withCloudUi = false`). A headless collector with no consumer is just memory pressure.

Two implementation hazards were known going in, both of the silent-ish kind:

- Alertmanager's HA gossip listener defaults to the same `:9094` as its HTTP listener on a single node, so enabling it naively fails at activation.
- SMART metric names are easy to guess wrong. The health gauge is `smartctl_device_smart_status`, not `smartctl_device_health_ok`, and a wrong name in a rule yields a rule that simply never fires.

## 4. Work Performed

### 4.1 Inventory the host first

Wrote a host profile to `/home/sigit/homelab-host-profile.md` before changing anything: chassis, CPU, RAM, disk usage per mount, NixOS version, kernel, roles, network (LAN `192.168.1.3`, tailnet `basa-komodo.ts.net`), and the full service inventory. The point was to be able to reason about memory and disk budgets from measurements rather than guesses.

Measured resident memory of the candidate tools, sorted, in MiB:

| Tool | RSS (MiB) | Role |
|---|---:|---|
| grafana | 216.8 | dashboards |
| netdata | 203.4 | headless collector, no UI in this package |
| caddy | 63.7 | reverse proxy |
| glances | 57.2 | live web view |
| prometheus | 35.3 | metrics database |
| ntfy-sh | 12.9 | push notifications |
| alertmanager | 11.6 | alert routing |
| prometheus-node-exporter | 11.3 | host metrics |
| prometheus-smartctl-exporter | 8.5 | disk SMART metrics |
| darkstat | 3.0 | live per-host traffic |
| alertmanager-ntfy | 3.0 | webhook bridge |
| smartd | 2.3 | SMART event daemon |
| vnstat | 0.8 | persistent bandwidth accounting |

### 4.2 Build the metrics pipeline

Created `common/monitoring/prometheus.nix` as the single owner of the metrics path:

- `node_exporter` on `127.0.0.1:9100`, with the `systemd`, `hwmon`, `thermal_zone` and `processes` collectors enabled.
- `smartctl_exporter` on `127.0.0.1:9633`, watching `/dev/sda`.
- Prometheus on `127.0.0.1:9095`, `scrape_interval = 30s`, three static jobs (`node`, `smartctl`, `prometheus`), and `ruleFiles = [ ./rules.yml ]`.
- Prometheus was left on its built-in default retention (15d) rather than having a retention flag set, so the value is implicit and worth deciding on later.

### 4.3 Build the alert path

The alert path is deliberately two-branched:

- **Prometheus rules -> Alertmanager -> alertmanager-ntfy -> ntfy.** `common/monitoring/rules.yml` defines five rules:

| Alert | Expression | For | Severity |
|---|---|---|---|
| SystemdUnitFailed | `node_systemd_unit_state{state="failed"} == 1` | 2m | critical |
| RootFilesystemLow | avail/size on `/` < 0.10 | 15m | warning |
| SmartHealthFailing | `smartctl_device_smart_status == 0` | 5m | critical |
| HighCpuTemperature | `node_hwmon_temp_celsius > 85` | 5m | warning |
| HighLoad | `node_load5 > 6` | 10m | warning |

- **smartd -> ntfy, directly.** `common/monitoring/smartd.nix` makes `smartd` run a small `curl` wrapper (`-M exec`) that posts `SMARTD_SUBJECT` and `SMARTD_FULLMESSAGE` to the `homelab-alerts` topic. This branch exists so disk failures still arrive even if Prometheus or Alertmanager is down.

Alertmanager listens on `127.0.0.1:9094`, routes to the `ntfy` receiver, and bridges through `alertmanager-ntfy` on `127.0.0.1:8000` to ntfy on `127.0.0.1:2586`, topic `homelab-alerts`, priority high while firing.

### 4.4 Build the read side: Grafana and Glances

- `common/monitoring/grafana.nix`: Grafana on `127.0.0.1:3001`, `root_url = https://grafana.home.arpa/`, analytics off, a provisioned Prometheus datasource pointed at `http://127.0.0.1:9095`, and a Caddy vhost.
- `common/monitoring/glances.nix`: Glances as a web server on `127.0.0.1:61208` (`--webserver --bind 127.0.0.1`), plus a Caddy vhost. Glances is the live view; it deliberately keeps no history, because that is Grafana's job.

### 4.5 Disk, logs and bandwidth

- `common/monitoring/vnstat.nix`: persistent per-interface accounting via `services.vnstat`, so bandwidth totals survive restarts, unlike darkstat.
- `common/monitoring/journald.nix`: caps the journal at `SystemMaxUse=500M`, `SystemKeepFree=1G`, `MaxRetentionSec=2week`, so logs cannot push the already-80%-full root filesystem over the edge.
- `smartd.nix` also disables wall, mail and x11 notifications, leaving only the ntfy exec.

### 4.6 Expose only what a person should see

Every daemon binds loopback. Caddy is the only listener on 80/443 and adds vhosts for `grafana`, `glances` and `ntfy`. The exporters, Prometheus and Alertmanager are never exposed; they are metric sources, not destinations.

### 4.7 Two failures that had to be fixed before "green"

**Alertmanager would not start.** The first activation failed with:

```text
listen tcp 127.0.0.1:9094: bind: address already in use
```

The HA gossip listener also defaults to `:9094`, colliding with the HTTP listener. Because this is a single-node instance, clustering is pointless; the fix is to disable it explicitly:

```nix
services.prometheus.alertmanager.extraFlags = [ "--cluster.listen-address=" ];
```

**The SMART rule could never fire.** The first draft used `smartctl_device_health_ok`. The exporter actually emits `smartctl_device_smart_status` (1 = OK, 0 = failing), confirmed against the live metrics endpoint:

```text
smartctl_device_smart_status{device="sda"} 1
```

The rule was corrected to `smartctl_device_smart_status == 0` and reloaded; Prometheus reports it `inactive` / health `ok`.

### 4.8 Refresh the stale input before it broke everything

`flake.lock` carried a stale hash for the `litellm-cli` path input. That is not monitoring, but it would have failed the first `nixos-rebuild` attempt before any of the above could activate. It was refreshed in the same pass.

### 4.9 The redundancy audit

Once the stack was green, the question changed from "what is missing" to "what is duplicated". Grouping by function made the overlap obvious:

| Function | Tools that overlapped | Verdict |
|---|---|---|
| Host metrics | node_exporter/Prometheus, Netdata, Glances, Cockpit, CLI (btop/htop) | Roles differ: history, live, admin. Netdata redundant. |
| Disk SMART | smartctl_exporter + smartd | Complementary: trends vs events. Keep both. |
| Alerting | Prometheus -> Alertmanager -> ntfy; smartd -> ntfy | Different coverage. Keep. Netdata alarm engine unused. |
| Network | darkstat (live per-host), vnstat (persistent), node_exporter netdev (history), Glances | darkstat mostly redundant unless the per-host table is used. |
| Dashboards | Grafana (history), Glances (live), Cockpit (admin) | Not redundant while each keeps its role. |

What Netdata was actually doing at the time was measured rather than assumed. It was running **3,108 charts**, including 1,260 `app.*` (per-process) charts, 420 `user.*`, 406 `usergroup.*`, 131 `systemdunits.*`, 23 `mem.*`, and a `cgroup_linkding.*` group, plus it was **scraping our own exporters** into its own store (`prometheus_smartctl_exporter_local.*`, `prometheus_caddy_local.*`). Its unique value was per-process/per-container/per-unit history at roughly one-second resolution, ML anomaly detection, and exotic signals (RAPL package power, PSI pressure, interrupts/softirqs, conntrack, netfilter accounting, battery). With no dashboard and no notifications wired, none of that was being consumed.

### 4.10 Trim: drop darkstat and Netdata

Two deletions were approved and built:

- **darkstat** - 3.0 MiB, live-only, resets on restart, and overlapped by vnstat plus the node_exporter netdev counters plus Glances. Removed the module, its import, and its Caddy vhost.
- **Netdata** - 203.4 MiB, no local UI in this package, no notification wiring, and its collectors duplicated Prometheus plus our own exporters. Removed the module and its import.

After the switch, the built config contained exactly these monitoring units: `prometheus`, `prometheus-node-exporter`, `prometheus-smartctl-exporter`, `alertmanager`, `alertmanager-ntfy`, `ntfy-sh`, `grafana`, `glances`, `smartd`, `vnstat`. `netdata` and `darkstat` are inactive with no units and no binaries, freeing roughly 206 MiB of resident memory.

### 4.11 Curate the homepage

Edited `/srv/www/homepage/index.html` so the internal dashboard advertises only user-facing tools:

- Replaced the **darkstat** tile with **grafana**, **glances** and **ntfy** (ntfy links to `/homelab-alerts` for subscribing).
- Kept **cockpit** as the admin door.
- Did not add tiles for Prometheus, Alertmanager, the ntfy webhook bridge, `node_exporter` or `smartctl_exporter`; all are loopback-only metric plumbing.
- Footer count corrected from 19 to 21 services; verified 21 cards and zero `darkstat` references remain.

The three new tiles were checked through Caddy with a loopback `--resolve`: Grafana `302` (redirect to login), Glances `200`, ntfy `200`.

## 5. Diagnosis

- **A collector without a consumer is a memory leak with a config file.** Netdata was measuring 3,108 charts nobody was looking at, including per-process and per-container detail, and re-scraping our own exporters. Its 203 MiB bought coverage we already had from other tools. The UI is the product; without it, the collector is cost.
- **The alert path is the actual monitoring stack.** Dashboards are for humans who remember to look. The valuable chain is rule -> Alertmanager -> bridge -> phone. That chain, not the number of collectors, is what makes the system "monitored".
- **Two SMART paths are not duplication.** `smartctl_exporter` gives trends and threshold rules through Prometheus; `smartd` gives independent, event-driven alerts that do not depend on Prometheus being alive. That redundancy is a feature, and it costs about 10 MiB.
- **Overlap is a role question, not a tool question.** Grafana, Glances and Cockpit all show CPU. They are not duplicates because one is history, one is the current second, and one is administration. Netdata and darkstat were different: their specialty was already covered by something else in the same role.
- **The silent failures were the dangerous ones.** The Alertmanager port collision at least failed loudly at activation. The wrong SMART metric name would have produced a perfectly valid rule that could never fire - the same class of silent-failure problem that duplicate YAML keys cause elsewhere in this fleet. Metric names have to be read off `/metrics`, not remembered.
- **30s is a decision, not a limitation.** Prometheus scrapes at 30s while Netdata sampled near 1s. Dropping Netdata trades sub-second resolution and ML anomaly detection for 203 MiB and a much simpler stack. For a single-user homelab laptop, that trade is correct; it is stated here so it is not discovered as a surprise later.

## 6. Preliminary Assessment

| | Before | After |
|---|---|---|
| metrics history | none | Prometheus 3.12.0, 30s scrape, 3 jobs, 5 rules, default 15d retention |
| dashboards | none | Grafana 13.0.9 (history) + Glances 61208 (live) |
| alerting | none | 5 Prometheus rules -> Alertmanager -> ntfy, plus smartd direct to ntfy |
| disk health | unmonitored | smartctl_exporter (metrics) + smartd (events) |
| bandwidth accounting | live-only, resets | vnstat persistent + netdev history |
| admin | Cockpit | Cockpit (unchanged) |
| monitoring RAM | 216.8 + 203.4 + 3.0 + others | 216.8 + 57.2 + 35.3 + ~52 for the rest |
| monitoring units | mixed, one headless | 10 focused units, 0 failed |
| homepage monitoring tiles | darkstat (dead after trim) | grafana, glances, ntfy + existing cockpit |

Active generation is `system-284-link`. All ten monitoring units are `active`, Prometheus targets `node`, `smartctl` and `prometheus` are all `up`, all five alert rules are `inactive` with health `ok`, and a test publish to `homelab-alerts` returned `200` and was read back.

## 7. Solution Summary

| Service | Port (loopback) | Role |
|---|---|---|
| `prometheus-node-exporter` | 9100 | host metrics (systemd, hwmon, thermal_zone, processes) |
| `prometheus-smartctl-exporter` | 9633 | SMART metrics for `/dev/sda` |
| `prometheus` | 9095 | 30s scrape, 3 jobs, 5 rules, default 15d retention |
| `alertmanager` | 9094 | routing, clustering disabled |
| `alertmanager-ntfy` | 8000 | Alertmanager webhook -> ntfy |
| `ntfy-sh` | 2586 | push server, `homelab-alerts` topic |
| `smartd` | - | SMART events -> ntfy via `curl` exec |
| `grafana` | 3001 | dashboards on the provisioned Prometheus datasource |
| `glances` | 61208 | live web view, no history |
| `vnstat` | - | persistent bandwidth accounting |
| `cockpit` | 9090 | admin console (services, logs, pods, files) |

Caddy fronts `grafana.home.arpa`, `glances.home.arpa` and `ntfy.home.arpa`; everything else stays loopback and unlinked. Removed: `netdata` and `darkstat`.

## 8. Verification Plan

Checks actually run, and what they returned:

```text
systemctl --failed                                   -> 0 loaded units
netdata / darkstat is-active                         -> inactive (units and binaries gone)
prometheus targets (node, smartctl, prometheus)      -> up, up, up
/api/v1/rules                                        -> 5 rules, all inactive, health ok
smartctl_device_smart_status{device="sda"}           -> 1
prometheus /api/v1/status/buildinfo                  -> 3.12.0 (go1.26.7)
grafana /api/health                                  -> database ok, 13.0.9
ntfy POST /homelab-alerts                            -> 200, message readable
Caddy https (grafana / glances / ntfy)               -> 302 / 200 / 200
homepage cards / darkstat references                 -> 21 / 0
active generation                                    -> system-284-link
```

Not verified, and stated as such: no "Node Exporter Full" dashboard has been imported into Grafana yet, so the Grafana datasource is proven but the human-facing panels are not. No end-to-end phone notification was generated by forcing a real alert; the path was proven by publishing directly to the topic that Alertmanager and smartd share.

## 9. Pending Actions

- **Nothing is committed.** In `/srv/repo/nix-lab` the worktree shows eight added files, two deleted files, and modified `default.nix` and `flake.lock`; the new files are only intent-to-add. The stack is live, but the source of truth has not recorded it.
- **Grafana secrets are plaintext.** `security.secret_key` and the admin password live in the world-readable Nix store. They are local-only, but they should move to sops like the rest of the fleet's credentials.
- **No dashboard has been imported.** Grafana has a working datasource and nothing to look at. Import dashboard ID 1860 ("Node Exporter Full") as the starting point.
- **Retention is implicit.** Prometheus is on its default 15d because no retention flag was set. Decide whether that is the intended window for a laptop with an 80%-full root filesystem.
- **Container history was a casualty of dropping Netdata.** Its cgroup collector charted `linkding` and other services. If per-container history is wanted back, add cAdvisor or a podman exporter rather than reinstalling a 200 MiB generalist.
- **`vnstat.nix` still mentions darkstat** in its header comment, which no longer exists. Cosmetic, but stale comments are how the next reader gets misled.

## 10. Recommendations

1. **Pick the role first, then the tool.** History, live view, admin and alerting are four jobs. One tool per job, and delete anything that only duplicates a job already filled.
2. **Do not run a collector with no consumer.** Netdata's 3,108 charts were real and detailed and wasted. If nothing reads the API and nothing shows the UI, the collector is cost without benefit.
3. **Keep the direct alert branch.** `smartd -> ntfy` is worth the few MiB because it survives Prometheus and Alertmanager being down. An alert path that depends on the thing it is monitoring is not an alert path.
4. **Read metric names off `/metrics` before writing a rule.** A rule with a typo'd metric name is valid, loads cleanly, and never fires. Verify the series exists, then write the expression.
5. **Disable HA gossip on single-node Alertmanager.** `--cluster.listen-address=` is the difference between a running service and a bind collision at activation.
6. **Expose only user-facing UIs.** Grafana, Glances, Cockpit and ntfy belong on the homepage; exporters, Prometheus and Alertmanager stay loopback. The homepage is an index of destinations, not of plumbing.
7. **Record the trade you made.** Dropping Netdata traded sub-second, per-process/per-container history and ML anomaly detection for ~203 MiB. Write it down so a future session does not rediscover it as a bug.

Generated with Big Pickle by OpenCode
