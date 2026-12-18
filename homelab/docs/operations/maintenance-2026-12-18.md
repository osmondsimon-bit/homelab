# Maintenance record — 2026-12-18

Purpose: record the approved package maintenance, rollback checkpoints, controlled restarts,
verification and operator handover. Current deployment facts belong in [PLAN.md](../../PLAN.md).

## Approved scope and preflight

The operator approved 167 package changes across ten targets and controlled Oneill/Carter
restarts. Each host is handled separately with service recovery verified before advancing.
Apophis and management remain online; Apophis's new kernel activation is reserved for the
operator console. Grafana's feature upgrade is deferred for separate review. HA appliance and
pinned application-image upgrades, credential/firewall changes, destructive cleanup and recovery
drills are outside this window.

Fresh signed apt metadata, no-removal simulations and clean package-database audits covered all
21 running apt targets. The approved plan includes 73 changes classified by apt repository origin
as distribution security updates. Both patch timers were active on all eighteen apt guests.
Both subnet routers were online and their route-health endpoints passed. All three host pools
were healthy, both cluster nodes were quorate, replication had zero failures, active task queues
were empty and each host exceeded the 3 GiB available-memory guardrail. All eighteen monitoring
targets and four probes were healthy; all five recurring backup groups were fresh, approximately
4–6 hours old.

Preflight found all three hosts already running their previously installed kernel, resolving the
prior Apophis operator-reboot action before this window. Existing failed-unit and application
health baselines were recorded for comparison; the pre-existing finance-dashboard Docker-health
failure is separate from this package scope. No finance records or report contents were inspected.

## Package stages

| Target | Approved package changes | Result |
| --- | ---: | --- |
| Oneill | 25 | Installed; reboot, seven-container recovery and package/boot audits passed |
| Tailscale2 CT 126 | 1 | Installed; online/route-health checks and restart audit passed |
| Carter | 25 | Installed; reboot and four-guest package/boot audits passed |
| Minecraft CT 129 | 7 | Installed; consistent checkpoint and service checks passed |
| Vaultwarden VM 118 | 21 | Installed; application and container checks passed |
| Actual VM 127 | 21 | Installed; application and container checks passed |
| Apophis | 25 | Installed; host remains online for operator-console reboot |
| Tailscale CT 110 | 1 | Installed; online/route-health checks passed after reconnection |
| Management VM 100 | 21 | Installed; relay and sandbox identity preserved, no reboot |
| Seerr VM 125 | 20 | Installed; application, local VPN and container checks passed |

Changed targets retain `maintenance-20261218` rollback checkpoints. Hosts and containers use root
ZFS snapshots; normal Ubuntu VMs use disk-only Proxmox snapshots. Minecraft is stopped briefly for
a consistent root checkpoint and then restarted. External bind mounts are outside root checkpoints;
these artifacts supplement the existing backup decisions. No previous images or checkpoints are
deleted.

Protected target-local records are under `/var/log/homelab-maintenance-20261218/`. Each installation
uses a once-only detached systemd worker so an SSH/guest-agent interruption does not terminate apt.
The exact approved package/version plan is checked again immediately before installation. Package
removals are forbidden, local configuration is retained, and post-install checks cover the package
database, remaining eligible packages and unchanged boot identity. Installation and reboot requests
are separate; an uncertain result never triggers an automatic retry or rollback.

## Restart and service verification

Oneill completed its controlled restart on `7.0.14-35-pve`. Changed host/guest boot identities,
all seven running containers, healthy storage, unchanged failed-unit baselines and patch enrollment
were verified. DNS, PBS, Samba, Prometheus, Grafana, Alertmanager, Glance, the LAN-bound portal and
the independent subnet router passed their checks. Grafana retained its existing version and
anonymous-user API rejection. All eighteen monitoring targets, four probes and five fresh backup
groups recovered before Carter's stage began.

Carter completed its controlled restart on `7.0.14-35-pve`. Both containers and both normal
Ubuntu VMs returned; cold guests stayed stopped. Two-vote quorum returned without an expected-vote
override, and replication retained zero failures. DNS, Minecraft, Vaultwarden and Actual passed
service checks. Changed host/guest boot identities, exact approved package versions, patch enrollment
and unchanged failed-unit baselines were verified. All monitoring targets/probes and fresh backup
groups recovered before Apophis package work began.

Apophis completed its host/guest package stage while preserving all apt-target boot identities.
Management, Seerr and HA retained their existing QEMU processes. Media services, management relay,
storage, quorum and replication checks passed. Both routers are online on their selected Linux
maintenance release; the Apophis router needed a short control-plane reconnection after its update,
so further installs paused until online readiness was confirmed. Its installation was not repeated.

Seerr and Prowlarr endpoints succeeded, and Gluetun/ByParr's configured health probes passed.
Prowlarr and ByParr still share the original Gluetun namespace. Local route lookups select the VPN
interface while the ordinary VM route uses its normal interface. qBittorrent, WireGuard and nftables
are active; local routing selects WireGuard and input/forward/output policies remain default-drop.

Automatic approval review rejected a proposed public-IP egress comparison because it would disclose
source/public-IP metadata to an external service. That comparison was not run or retried through
another route. The replacement checks inspected local route selection, namespaces, firewall policy
and existing configured health probes. They do not establish an observed external-IP comparison.

Management's system Node.js security update completed with its relay process/start identity
unchanged. The local bubblewrap package, executable hash, root ownership and non-setuid mode match
the reviewed baseline. All application container IDs, image IDs, running states and network modes
match their baselines. The finance-dashboard container returned to its pre-existing unhealthy
Docker status after its normal reboot startup grace period; no application data was inspected.

## Vendor and locally packaged software review

Management's selected Node.js update is the
[24.24.0 security release](https://nodejs.org/en/blog/release/v24.24.0), retained within its existing
release series. The selected Linux Tailscale candidate follows the
[1.106.6 maintenance release notes](https://tailscale.com/changelog). Router updates are separated
so the alternate remains available. Application container/image identities and network modes are
recorded independently of operating-system package changes.

Current [bubblewrap release metadata](https://api.github.com/repos/containers/bubblewrap/releases/latest)
reports 0.13.1. The
[upstream advisory metadata](https://api.github.com/repos/containers/bubblewrap/security-advisories)
still identifies the traversal fix in 0.12.0 and the earlier setuid fixes. Management's baseline
is the reviewed local 0.13.1 package, root-owned and non-setuid. The refreshed Ubuntu index still
offers 0.9.0-1ubuntu0.3 below the installed local package. No vendor downgrade or managed-relay
runtime change is selected. The [libcap release notes](https://sites.google.com/site/fullycapable/release-notes-for-libcap)
were reviewed; exact static musl/libcap patch-level verification remains open. Cached browser results
and unavailable musl archive pages do not establish a current dependency-security clearance.

## Final verification and operator handover

All 167 approved package changes completed across ten targets. Final audits of all 21 running
apt targets found clean package databases and no pending security-classified packages. Exact
installed versions match the approved plans; only the deliberately deferred Grafana feature
upgrade remains eligible. All eighteen guest patch timers are enabled and active. No new failed
systemd units appeared. All ten rollback checkpoints were independently verified retained.

All seven maintenance collectors and the backup-freshness collector refreshed successfully.
Final monitoring reports 18/18 targets and 4/4 probes healthy, zero missing patch enrollments and
five fresh backup groups, approximately 4–7 hours old. Backup inventory heartbeat is current.
All host pools are healthy, each host exceeds the memory guardrail, task queues are idle, both
cluster nodes have two-vote quorum and replication has zero failures.

After scrape/rule evaluation, security-update alerts cleared. There are no firing alerts and
Alertmanager has no active alerts. Only Apophis's deliberate-reboot alert is pending. No alert
thresholds or silences were changed. All four normal Ubuntu VMs report no independent reboot
requirement.

**Apophis remains online on its current kernel with the newer kernel installed for the operator's
console reboot.** Its restart will interrupt management, HA, Seerr and its five containers.
Oneill's independent router preserves the network path, while Carter temporarily loses quorum
under the accepted two-node model. Follow the
[patching runbook](runbooks.md#patching--updates-adr-015), then verify host/guest recovery, both DNS
resolvers, quorum, replication, monitoring and VPN protection. These post-Apophis restart checks
remain unperformed. No Apophis or management reboot is requested or scheduled by this task.
