# Maintenance record — 2026-12-25

Purpose: record the approved fleet package maintenance, rollback checkpoints, controlled restarts,
verification and operator handover. Current deployment facts belong in [PLAN.md](../../PLAN.md).

## Approved scope and preflight

The operator approved 80 package changes across eight targets, rollback checkpoints, and controlled
Oneill, Carter and Seerr restarts. Hosts were handled separately, with recovery checked before the
next host stage. Apophis and management remain online; their kernel activation is deferred to the
operator's Apophis console restart. Grafana's previously deferred feature upgrade remains separate.
HA appliance and pinned application-image upgrades, credential/firewall changes, destructive
cleanup and recovery drills are outside this window.

Fresh signed apt indexes, no-removal simulations and clean package-database audits covered all
21 running apt targets. Five planned package changes were classified by apt repository origin as
security updates. Both patch timers were enabled and active on all eighteen apt guests. All three
hosts exceeded the 3 GiB available-memory guardrail, their pools were online, active task queues
were empty, both cluster members had two-vote quorum and replication had zero failures. Both
Tailscale routers were online. All eighteen monitoring targets and four probes were healthy; all
five recurring backup groups were fresh, approximately 11–14 hours old.

Apophis was already running its previously staged kernel at preflight, resolving the preceding
window's operator-reboot action. Existing failed-unit and container-health baselines were recorded.
The finance-dashboard container's existing unhealthy Docker status is outside this package scope;
no finance records or report contents were inspected.

## Package stages and rollback

| Target | Approved package changes | Result |
| --- | ---: | --- |
| Oneill | 9 | Installed; host and seven-container restart recovery verified |
| Carter | 9 | Installed; host and four-guest restart recovery verified |
| Minecraft CT 129 | 1 | Installed; consistent checkpoint and service checks passed |
| Vaultwarden VM 118 | 13 | Installed; new kernel, application and container checks passed |
| Actual VM 127 | 13 | Installed; new kernel, application and container checks passed |
| Apophis | 9 | Installed; remains online for operator-console reboot |
| Management VM 100 | 13 | Installed; remains online with deliberate reboot pending |
| Seerr VM 125 | 13 | Installed; new kernel, applications, containers and local VPN checks passed |

All eight changed targets retain `maintenance-20261225` rollback checkpoints. Host roots and the
Minecraft root use ZFS snapshots; the four Ubuntu VMs use disk-only Proxmox snapshots. Minecraft's
service was stopped briefly for a consistent checkpoint and restarted immediately afterward.
External container bind mounts are outside root checkpoints. Existing snapshots, images and
backups were retained; these checkpoints supplement the existing backup decisions.

Protected target-local records are under `/var/log/homelab-maintenance-20261225/`, including the
exact package/version plan, simulations, installation log and result. Each installation used a
detached, once-only systemd worker so SSH or guest-agent interruption would not terminate apt.
The worker revalidated the exact approved plan immediately before installation, forbade removals,
retained configuration and installed kernels, and preserved Ubuntu phasing. Post-install checks
verified exact installed versions, clean package state, no remaining eligible packages, unchanged
boot identity and no new failed units. Installation and restart requests were separate; no
automatic retry, rollback or forced reset was used.

## Restart and service verification

Oneill completed its controlled restart. Changed host/container boot identities, the new kernel,
both patch timers, exact package versions and failed-unit baselines were checked. Primary DNS,
PBS, Samba, Prometheus, Grafana, Alertmanager, Glance, the LAN-bound portal and the independent
subnet router passed service checks. Grafana retained its installed version and rejected anonymous
user-list access. All eighteen monitoring targets, four probes and fresh backup groups recovered
before Carter's package stage began.

Carter then completed its controlled restart. Both containers and both normal Ubuntu VMs returned;
cold VMs remained stopped. Two-vote quorum returned without an expected-vote override, and a fresh
replication run retained zero failures. DNS, Minecraft, Vaultwarden and Actual passed their service
checks. The normal VMs activated their new kernels and cleared reboot markers. Container IDs,
image IDs, running states, network modes and eventual health states matched their baselines,
including finance-dashboard's pre-existing unhealthy status after its startup grace period.

Apophis retained its host boot identity and the management and Home Assistant QEMU processes.
Its media services, both routers, storage, quorum and replication passed checks. Seerr completed
its separate graceful VM restart and activated its new Ubuntu kernel; its Seerr and Prowlarr
endpoints passed. No Apophis or management reboot was requested or armed.

### Management relay restart

The configured automatic `needrestart` policy restarted `codex-telegram.service` while applying
the management VM's `libexpat1` update. The scoped apt log explicitly records that restart, and
systemd records a successful stop/start at 05:17:53 UTC. The relay returned active with `Result=success`
and `NRestarts=0`, and its replacement process identity remained stable during final checks.
The management VM itself did not reboot. The original relay process was therefore **not** preserved.
The system bubblewrap package, executable hash, root ownership and non-setuid mode matched baseline.

### ByParr health timing and VPN checks

ByParr's initial post-boot Docker health probe ran before its HTTP listener was ready. Its existing
health interval is fifteen minutes, so Docker continued to display `starting` while the live local
health endpoint already returned HTTP 200. The existing schedule and containers were preserved.
The next scheduled Docker probe returned healthy, and the final container-health audit matched
baseline. Local route checks select the VPN interface inside Gluetun and the ordinary interface
in the VM; Prowlarr and ByParr retain the original Gluetun namespace. Gluetun's configured health
probe passes. Native qBittorrent, WireGuard and
nftables are active, local route selection uses WireGuard, its handshake is recent, and
input/forward/output policies remain default-drop. No external public-IP comparison was run;
these checks establish local routing and protection rather than observed external-IP separation.

## Locally packaged software review

[Upstream bubblewrap releases](https://github.com/containers/bubblewrap/releases) still identify
0.13.1 as the latest release. The
[upstream advisory](https://github.com/containers/bubblewrap/security/advisories/GHSA-pxhw-h44j-8pfx)
and [Ubuntu CVE status](https://ubuntu.com/security/CVE-2026-87766) retain the sandbox-setup fix in
0.12.0 and identify Noble's vendor package as vulnerable. The installed local 0.13.1 package was
preserved; the refreshed signed index still offers vendor 0.9.0-1ubuntu0.3 below it. No vendor
downgrade or managed-runtime replacement was selected.

The [libcap release notes](https://sites.google.com/site/fullycapable/release-notes-for-libcap)
identify the 2.78 security fix; the local package builder records `libcap-static 2.78-r0`. The
[December musl archive](https://www.openwall.com/lists/musl/2026/12/) was reviewed, but the upstream
release page was unavailable and the build record does not establish an exact musl patch level.
Static-dependency security clearance remains open; this package window does not close that finding.

## Final verification and operator handover

All 80 approved package changes completed. Final package, boot, patch-timer and failed-unit audits
passed on all 21 running apt targets. Container identities, images, network modes and health states
matched baseline after startup checks settled; no new failed units appeared. All eight rollback
checkpoints were independently verified retained. All three pools have zero READ/WRITE/CKSUM
counters and no known data errors, memory exceeds the
guardrail, task queues are idle, quorum is two votes and replication has zero failures.

All seven maintenance collectors and the backup-freshness collector refreshed with newly completed
audit timestamps. Refreshed monitoring reports 18/18 targets and 4/4 probes healthy, fourteen enrolled
LXCs, five fresh backup groups all under fifteen hours old, zero pending security-classified packages
and only the deferred Grafana feature upgrade eligible. Only Apophis and management retain deliberate
reboot signals.
There are no firing alerts; their deliberate-reboot alerts are pending. No thresholds or silences
were changed.

**Apophis's operator-console reboot remains outstanding**, along with management's kernel activation.
Its restart interrupts management, HA, Seerr and its five containers. Follow the
[patching runbook](runbooks.md#patching--updates-adr-015), then verify host/guest recovery, both DNS
resolvers, quorum, replication, monitoring and VPN protection. These post-Apophis restart checks
remain unperformed. Retain rollback checkpoints pending operator acceptance.
