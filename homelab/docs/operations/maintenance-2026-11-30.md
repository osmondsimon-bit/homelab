# Maintenance record — 2026-11-30

Purpose: record the requested Oneill and Carter restarts, approved Apophis package updates,
verification and remaining operator action. Current deployment facts belong in
[PLAN.md](../../PLAN.md).

## Ordered host restarts

The operator requested Oneill followed by Carter. Preflight checked both DNS resolvers, the
independent Tailscale router, healthy ZFS pools, fresh backups, guest autostart, idle Proxmox task
queues, cluster quorum and both replication jobs.

Oneill completed a graceful reboot first. Its changed boot identity, active Proxmox services and
all seven running containers were verified before proceeding. DNS, PBS, Samba, monitoring,
Grafana, Glance, nginx and Tailscale health checks passed. Carter then completed a graceful
reboot; its two containers and two normally running VMs returned, while cold VMs 128/201 stayed
stopped. Secondary DNS, Minecraft, Vaultwarden and Actual health checks passed. Two-vote quorum
returned automatically. Both hosts retained kernel `7.0.14-30-pve`, healthy pools and their
pre-existing OpenIPMI unit failure. All eighteen monitoring targets and service probes recovered.

## Apophis package updates

A fresh metadata refresh and no-removal upgrade simulation identified thirteen package changes:
twelve upgrades and one new kernel package. The operator approved that reviewed plan. No package
was labelled as a security update by apt's repository-origin classification.

Preflight confirmed healthy storage, approximately 9.8 GiB available memory, two-vote quorum,
zero replication failures, no active Proxmox tasks, all eighteen monitoring targets up, successful
service probes and all five recurring backup groups within their freshness budgets. Apophis was
already running kernel `7.0.14-30-pve` without a reboot marker at the start of this stage.

Retain the root ZFS checkpoint `rpool/ROOT/pve-1@maintenance-20261130-apophis`. It supplements the
existing recovery decisions; it does not replace guest backups. The exact package/version plan
was checked again before installation. A single transient systemd worker applied the approved
signed apt packages with removals forbidden and existing configuration retained. Protected
simulation, installation, audit and continuity records are under
`/var/log/homelab-maintenance-20261130-apophis/` on Apophis. An existing maintenance directory
prevents automatic reruns.

All thirteen package changes completed, including Proxmox VE 9.3.1 and kernel
`7.0.14-31-pve`. The package database audit is clean, and a fresh upgrade simulation reports no
remaining eligible package changes. The host boot identity, all five container boot identities
and the three running VM process identities were preserved. Proxmox services, media container
services, the qBittorrent/WireGuard/nftables services and the Tailscale router passed checks.
Storage remains healthy, both replication jobs report zero failures, and the only failed host
unit remains the pre-existing OpenIPMI service. Maintenance metrics were refreshed.
Final monitoring checks found all eighteen targets up, no failed service probes and all five
recurring backup groups fresh.

## Remaining operator action

Apophis still runs `7.0.14-30-pve`; the newly installed kernel requires a deliberate console reboot
under the [patching runbook](runbooks.md#patching--updates-adr-015). The management VM, Seerr and
Home Assistant will stop with that host. Carter temporarily loses quorum while Apophis is down;
the independent Tailscale router on Oneill preserves the remote network path. Verify host and
guest recovery, two-vote quorum, replication and monitoring after the operator reboot.
