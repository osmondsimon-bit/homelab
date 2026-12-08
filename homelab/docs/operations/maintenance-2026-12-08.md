# Maintenance record — 2026-12-08

Purpose: record the approved fleet package maintenance, controlled restarts, rollback checkpoints,
verification and remaining operator action. Current deployment facts belong in
[PLAN.md](../../PLAN.md).

## Approved scope and preflight

The operator approved 172 reviewed package changes across eleven targets, including controlled
restarts of Oneill, Carter and service VMs as needed. Apophis remains an operator-console reboot;
its management VM is not restarted from this session. Pinned application images, HA appliance
updates, destructive cleanup and recovery drills are outside this package window.

Fresh signed apt metadata, no-removal upgrade simulations and clean package-database audits covered
all 21 running apt targets. Eleven had eligible changes, including 41 packages classified by apt's
repository origins as security updates; ten were already current. All eighteen guest security
timers were enabled and active. Cold VMs and HAOS are excluded from apt work.

Preflight confirmed verified SSH identities, both online Tailscale routers, healthy ZFS pools,
two-vote quorum, zero replication failures, all eighteen monitoring targets up and no failed service
probes. All five recurring backup groups were fresh, approximately 13–16 hours old. Apophis was
already running its previously installed `7.0.14-31-pve` kernel without a reboot marker, resolving
the previous window's outstanding restart before this work began.

## Package stages

| Target | Approved changes | Result |
| --- | ---: | --- |
| Oneill | 27 | Installed; reboot and seven-container recovery verified |
| Tailscale2 CT 126 | 1 | Installed; router and enrollment healthy |
| Carter | 27 | Installed; reboot and four-guest recovery verified |
| Minecraft CT 129 | 7 | Installed; process/listener health passed |
| Vaultwarden VM 118 | 17 | Installed; alive endpoint, container identity and Tailscale verified |
| Actual VM 127 | 25 | Installed; app endpoint, container identities and Tailscale verified |
| Apophis | 16 | Installed; operator-console reboot pending |
| Tailscale CT 110 | 1 | Installed; router health and online state verified |
| qBittorrent CT 121 | 2 | Installed; WireGuard and default-drop firewall policies verified |
| Management VM 100 | 25 | Installed; relay active, deliberate reboot pending |
| Seerr VM 125 | 24 | Installed; VM reboot, application readiness and VPN checks passed |

Each changed machine retains a `maintenance-20261208` rollback checkpoint: root ZFS snapshots for
hosts and containers, and disk-only Proxmox snapshots for VMs. These checkpoints supplement the
existing backup decisions; external container bind mounts are not included. Existing checkpoints
and application images are retained.

Protected target-local records are under `/var/log/homelab-maintenance-20261208/`, including the
approved package/version simulation, installation log and result. Installation uses a detached
systemd worker so a guest-agent or SSH service restart does not terminate apt. The worker checks
the exact plan again immediately before installation, refuses removals, retains existing local
configuration and verifies a clean audit, no remaining eligible packages and an unchanged boot
identity. An existing maintenance directory prevents an automatic installation retry. No automatic
host reboot is part of that worker.

## Restart and service verification

Oneill completed its separately invoked approved reboot on `7.0.14-32-pve`. Its changed boot
identity, healthy pools, idle task queue, seven running containers and unchanged failed-unit
baseline were verified. Both DNS resolvers answered checks; PBS, Samba, monitoring, Grafana, Glance,
the portal and the independent Tailscale router passed health checks. All eighteen monitoring
targets and service probes recovered before Carter's package stage began.

Carter then completed its controlled reboot on `7.0.14-32-pve`; two-vote quorum returned without an
expected-vote override. Both containers and both normal VMs returned automatically, while cold VMs
128/201 stayed stopped. Vaultwarden and Actual run their newest installed Ubuntu kernel
`6.8.0-155-generic`, retain their container/image identities, respond successfully and report online
Tailscale access. DNS and Minecraft checks passed. No new failed units appeared; pools remained
healthy, replication reported zero failures and all eighteen monitoring targets/probes recovered
before Apophis's package stage began. Actual had approximately 1.7 GiB free after its restart;
no image cleanup was performed. Its finance-dashboard container retained its pre-existing
unhealthy Docker status; no finance data or report contents were inspected.

Apophis's package stage preserved its boot identity and all expected guests remained running.
Pools, quorum, replication and media services passed checks; no new failed host units appeared.
Kernel `7.0.14-32-pve` is installed but the host still runs `7.0.14-31-pve`. The two Tailscale
routers were updated separately with the alternate available and both passed online/route health
checks. CT 121's two kernel-package changes completed with qBittorrent, WireGuard and nftables
active and input/forward/output policies still default-drop. The LXC shares Apophis's kernel and
does not need a separate kernel reboot; its existing guest marker is not a host reboot signal.

Seerr completed its approved VM restart on `6.8.0-155-generic`. All four container/image identities
were preserved. Seerr and Prowlarr returned success, ByParr's configured in-container health probe
passed, and Gluetun was healthy. VPN egress differed from ordinary VM egress, and Prowlarr/ByParr
still shared the original Gluetun container's network namespace.

Management's package stage completed without rebooting the control node. Its relay remained active,
and the system bubblewrap package, executable hash, root ownership and non-setuid mode matched the
reviewed baseline after installation. Its new Ubuntu kernel requires a deliberate reboot.

## Monthly local-package review

Management's system bubblewrap remains the reviewed `0.13.1-0homelab1`, with the expected executable
hash, root ownership and mode `0755`. [Upstream releases](https://github.com/containers/bubblewrap/releases)
still list 0.13.1, and [upstream advisories](https://github.com/containers/bubblewrap/security/advisories)
were reviewed. Ubuntu's available 0.9.0-1ubuntu0.3 remains the
[regression release that reverted the traversal fix](https://ubuntu.com/security/notices/USN-8779-2);
no vendor downgrade is selected. [Libcap release notes](https://sites.google.com/site/fullycapable/release-notes-for-libcap)
and the maintainer's [November](https://www.openwall.com/lists/musl/2026/11/) and
[December musl discussions](https://www.openwall.com/lists/musl/2026/12/) were reviewed. Exact static
dependency patch-level verification remains open as in the prior security record; this package
window does not claim a complete runtime vulnerability clearance or change the managed relay.

## Final verification and remaining operator action

All eleven package stages completed: 172 approved changes, clean package-database audits and zero
remaining eligible packages/security packages across all 21 targets. All eighteen guest security
timers remain enabled and active. Final boot checks match the deliberate restart scope; no new
failed systemd units appeared on any target. Existing host OpenIPMI failures and the recorded
container failed-unit baselines remain separate. OS-VM container/image identities and running
states were preserved. All seven maintenance collectors were refreshed successfully.

Final monitoring reports all eighteen targets up, zero failed service probes, zero missing guest
patch enrollments and all five backup groups fresh, approximately 14–16 hours old. The backup
collector heartbeat is current. All host pools are healthy; both cluster nodes are quorate, both
replication jobs report zero failures and no Proxmox task is active. All hosts remain above the
3 GiB available-memory guardrail. No alert thresholds or silences were changed.

After the refreshed metrics were scraped and rules evaluated, all security-update alerts cleared
and no alert was firing. The only pending alerts were `DeliberateRebootOverdue` for Apophis and
management, matching their two remaining reboot signals.

**Apophis's operator-console reboot remains outstanding** under the
[patching runbook](runbooks.md#patching--updates-adr-015). It still runs `7.0.14-31-pve` with
`7.0.14-32-pve` installed. Management still runs `6.8.0-151-generic` with `6.8.0-155-generic`
installed and will restart with Apophis. This also interrupts HA and the Apophis media guests.
Oneill's independent Tailscale router preserves the network path, while Carter temporarily loses
quorum. Verify host/guest recovery, both DNS resolvers, quorum, replication and monitoring after
the console restart. No automatic Apophis or management reboot is armed.
