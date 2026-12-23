# Runbooks

Common operational procedures for Simon's homelab. Keep entries short — what to run, what to check, what success looks like.

---

## Home Assistant metrics — verified LAN TLS

This is the operator bootstrap for S05 in the [2026-10-11 security audit](security-audit-2026-10-11.md).
The operator selected LAN-local TLS. HA-side administration is required: the existing monitoring
credential is rejected for addon administration, and VM 200 guest-agent execution is unavailable.
The endpoint and live HTTPS scrape were verified on 2026-10-11. The operator confirmed the
expanded automatic-backup selection and encryption; a fresh protected archive containing the
proxy addon and SSL/share folders was verified on the backup share. Restore of these additions
remains pending the next isolated HA-native drill; see step 7.

Use the official [NGINX Home Assistant SSL proxy](https://github.com/home-assistant/addons/tree/master/nginx_proxy)
on HAOS. Its unencrypted backend hop stays inside the appliance's addon network; the monitoring-to-HA
LAN hop uses verified TLS. No new guest, Cloudflare metrics route, or public forwarding is required.
The addon normally proxies the full HA API/UI; restrict this listener to the monitoring source.

1. Confirm the encrypted HA native backup is fresh. Through the existing HA admin UI, inspect
   installed addons, existing certificate files and HTTP reverse-proxy settings. Preserve
   Cloudflared's existing routes/trust. If HTTP settings need changing, obtain an attended restart
   window before saving them; current HA versions restart Core when HTTP settings are saved.
2. Install the official NGINX proxy addon if absent. If it is already used, review its current
   consumers before changing ports or customizations. Do not overwrite an existing certificate,
   key, proxy customization or listener. Map only container TCP 443 to host **8443**; leave TCP 80
   and UDP/QUIC unmapped. Use `domain: ha-metrics.home.arpa`, `cloudflare: false`, and
   `use_ssl_backend: false` for an existing plain HTTP Core backend. Check the actual Core backend
   port instead of assuming an appliance-version default.
3. Generate a dedicated self-signed server certificate **on HAOS** using an approved terminal/editor
   with access to `/ssl`. Keep its private key on HAOS; never place it in Git, chat, Prometheus, or
   a world-readable file. Check that the filenames below do not exist before running:

   ```bash
   set -euo pipefail
   umask 077
   test ! -e /ssl/ha-metrics.key && test ! -e /ssl/ha-metrics.crt
   openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -days 365 \
     -subj '/CN=ha-metrics.home.arpa' \
     -addext 'subjectAltName=DNS:ha-metrics.home.arpa' \
     -addext 'basicConstraints=critical,CA:FALSE' \
     -addext 'extendedKeyUsage=serverAuth' \
     -keyout /ssl/ha-metrics.key -out /ssl/ha-metrics.crt
   openssl x509 -in /ssl/ha-metrics.crt -noout -fingerprint -sha256 -enddate
   ```

   Set addon `certfile: ha-metrics.crt`, `keyfile: ha-metrics.key`, and empty HSTS for this dedicated
   internal listener. Check its documentation/schema at installation time. The certificate SAN
   verifies the stable identity. Both scrape and probe URLs use that DNS name so their HTTP Host
   header matches the addon virtual host. Ansible manages a monitoring-only `/etc/hosts` alias to
   the HA LAN address; neither shared DNS nor public DNS is needed. The alias stays outside
   Proxmox's managed hosts section and conflicting unmanaged aliases stop the playbook.
4. Restrict the proxy's default server using its documented `/share` customization mechanism:
   set `customize.active: true`, `customize.default: nginx_proxy_default_metrics.conf`, and use a
   previously unused servers include pattern. In `/share/nginx_proxy_default_metrics.conf` put
   only the following, replacing the placeholder locally:

   ```nginx
   allow YOUR_MONITORING_IP;
   deny all;
   access_log off;
   ```

   HA's reverse-proxy settings must trust the actual addon source address or its necessary narrow
   addon subnet. Retain existing trusted proxies; never trust the entire LAN or all sources. The
   [official addon instructions](https://github.com/home-assistant/addons/blob/master/nginx_proxy/DOCS.md)
   describe this prerequisite. Apply a required Core restart only in the approved window.
5. Transfer **only the public certificate** to mgmt-vm at `~/.ha-metrics/server.crt` and compare its
   SHA-256 fingerprint with the one read through the independent HA admin path. An unauthenticated
   certificate downloaded from the new listener is not a trust bootstrap. Add the following to
   the gitignored local Ansible configuration:

   ```yaml
   ha_metrics_port: 8443
   ha_metrics_server_name: ha-metrics.home.arpa
   ha_metrics_ca_file: "{{ lookup('env', 'HOME') }}/.ha-metrics/server.crt"
   ```

6. Start the addon and confirm that only the monitoring source reaches port 8443. The secure
   preflight checks CA trust, SAN identity, expiry, private token-file permissions and authenticated
   `/api/prometheus` output before configuration promotion:

   ```bash
   cd ~/homelab/ansible
   ansible-playbook playbooks/secure-ha-metrics.yml
   ```

   This updates only HA transport plus its certificate probe/alerts, validates candidate configs
   with native tools, restarts the blackbox exporter and reloads Prometheus. It preserves other
   scrape jobs, HA metric filters and the existing HA `instance` identity. It never mints tokens or
   restarts HA. Success requires the authenticated HTTPS target and the credential-free TLS probe
   to become healthy. The TLS probe requests the public login page (`/`) and expects HTTP 200;
   keep it off `/api/prometheus`, where anonymous HTTP 401 creates HA authentication warnings.
   The actual metrics scrape stays authenticated. A wrong/untrusted certificate fails before the token is read/sent. There is
   no HTTP fallback. Failure retains protected diagnostic staging inside the monitoring guest;
   prior configuration, public trust and probe files are retained under the guest's protected
   `/root/ha-metrics-rollback/` directory before replacement. Restore only known-good TLS/trust
   artifacts if necessary; do not restore a plaintext bearer-token scrape. Review retained
   diagnostic/rollback copies after acceptance rather than deleting them during failure recovery.
7. Extend the encrypted partial HA backup to include the proxy addon, **SSL folder**, and **share
   folder** customization alongside the existing HA/Zigbee/MQTT/Cloudflared selection. Verify these
   selections in the new backup metadata and verify that a protected backup lands. Future restore
   drills must recover the certificate/key and source restriction as well as HA configuration.
   The server key remains in the encrypted HA recovery path; Prometheus trust is public and can
   be recovered from the authenticated HA admin path. Do not assume the prior partial backup
   automatically included SSL/share.
8. The operator owns annual rotation; `HomeAssistantMetricsCertificateExpiring` warns 30 days
   before expiry. Generate distinct new filenames on HAOS, keep old protected key/certificate for
   rollback, and add the new public certificate to the existing trust bundle **before** switching
   the listener. Verify the new identity and authenticated metrics, rerun the focused playbook,
   then remove old public trust after acceptance and take a fresh encrypted backup. Retain the
   last validated TLS configuration for rollback. If TLS cannot be restored, declare a monitoring
   outage and repair it; do not bypass certificate validation or return to HTTP.

## Disaster recovery — scenario index (start here in an outage)

**Pick what's broken, read the recovery model, jump to the steps.** This is a front
door only — the detailed commands live in the sections it links to, never duplicated
here. Logical facts (VMIDs, which node owns what) are owned by [PLAN.md](../../PLAN.md);
real addresses/secrets are **not** in this repo (ADR-006) — they live in the gitignored
Ansible config and your password manager. The credentials these procedures reference
(PBS encryption key, Technitium admin password, HA backup key, 2FA recovery codes) are
Tier-1/2 anchors in Keychain/Google Password Manager — **not** in Vaultwarden, so
recovery stays non-circular.

**Drill status legend:** ✅ proven by a real restore drill · ⚠️ procedure written but
**never drilled** (a hypothesis until run) · ❌ known gap, no recovery path yet.

| What's down | Recovery model (one line) | Drill | Jump to |
|---|---|---|---|
| **apophis** (32 GB management/HA/media node) dies | Vaultwarden remains on Carter; CT 126 preserves remote routing → recover VM 200 from its Carter replica and start cold VM 128 if needed → rebuild Apophis and return VM 200 | ✅ rebuild executed 2026-06-25 · VM 200 replica boot proven · cold VM 128 validated 2026-07-18 | [Rebuild Apophis](#phase-4b-rebuild-apophis-on-zfs-one-time--infra-designer-reviewed-2026-06-22) · [Cold secondary management VM](#cold-secondary-management-vm) |
| **carter** (Vaultwarden/Actual host) dies | VM 200 remains on Apophis → make Apophis quorate → shed media load as needed → move only VM 118's config and start its replica → rebuild Carter and move VM 118 home | ⚠️ replicated-recovery procedure written; current 32 GB sequence not drilled | [Capacity-aware manual failover](#capacity-aware-manual-failover-vm-118-when-carter-is-truly-dead--adr-009) · [Rebuild Carter](#rebuild-carter-the-vaultwardenactual-host--dr-runbook) |
| **oneill** (standalone services hub) dies | DNS/monitoring/backup outage only — CT 117 covers DNS; production unaffected if apophis is up → fresh PVE+ZFS → no-sub repo → re-run the oneill playbooks | ⚠️ not drilled | [Recovery model → "oneill dies"](#recovery-model--what-recovers-what-avoid-doubling-up) |
| **mgmt-vm** (VM 100) dies | not recreatable from code → `qmrestore` its PBS image to a new VMID | ✅ 2026-06-17 | [Restore a guest from PBS](#restore-a-guest-from-pbs) · [Restore drills](#restore-drills-a-backup-you-havent-restored-is-a-hypothesis) |
| **mgmt-vm2** (cold VM 128) is lost | reproducible → re-run `provision-secondary-mgmt.yml` from VM 100; a fresh distinct automation key is rolled out automatically | n/a — deliberately not imaged | [Cold secondary management VM](#cold-secondary-management-vm) |
| **Home Assistant** (VM 200) dies | restart on Apophis; if Apophis is lost, recover its Carter replica; ultimate fallback is HA's native partial backup | ✅ HA restore 2026-06-18 · ✅ replica boot 2026-06-25 | [HA native partial backup](#home-assistant--native-partial-backup-primary-for-ha) · [Rebuild Apophis](#phase-4b-rebuild-apophis-on-zfs-one-time--infra-designer-reviewed-2026-06-22) |
| **Vaultwarden** (VM 118) dies | restart on Carter; if Carter is lost, recover its Apophis replica; ultimate fallback is the PBS image | ✅ PBS restore 2026-06-26 | [Restore a guest from PBS](#restore-a-guest-from-pbs) · [Capacity-aware failover](#capacity-aware-manual-failover-vm-118-when-carter-is-truly-dead--adr-009) |
| **Actual Budget** (VM 127) dies | playbook rebuilds VM+container; finance **data** comes from its Carter→oneill PBS image or portable Actual ZIP | ✅ PBS restore 2026-07-15 | [Actual Budget component](../components/actual-budget.md) · [Restore a guest from PBS](#restore-a-guest-from-pbs) |
| **Minecraft Bedrock** (CT 129) dies | restart/reprovision the LXC; recover the family world from its dedicated stop-mode PBS image | ✅ isolated restore 2026-08-28 | [Minecraft component](../components/minecraft-bedrock.md) · [Minecraft operations](#minecraft-bedrock--ct-129) · [Restore a guest from PBS](#restore-a-guest-from-pbs) |
| **Jellyfin** (CT 120) dies | reproducible from code → re-run `provision-jellyfin.yml`, redo wizard + re-add `/media/library`; **media persists on the USB SSD**, config not routinely imaged (cheap to recreate). For an upgrade regression, use the retained whole-state checkpoint | no booted migration restore trial; operator waived it | [jellyfin.md](../components/jellyfin.md) · [Upgrade rollback](#jellyfin-major-upgrades-and-rollback) |
| **qBittorrent** (CT 121) dies | reproducible → re-run `provision-qbittorrent.yml` (needs WG config + IP in gitignored `all.yml`); downloads persist on the USB SSD; killswitch must pass leak-test after | n/a — not imaged by design | [qbittorrent.md](../components/qbittorrent.md) · [leak-test](#qbittorrent--wireguard-killswitch-ct-121--adr-021-phase-6b) |
| **Sonarr** (CT 123) dies | reproducible → re-run `provision-sonarr.yml --limit apophis`; re-add qBittorrent download client + root folder (`/media/library/tv`) in web UI; indexers re-sync from Prowlarr. **Wanted-list (monitored series) is lost** — re-add manually or from a Sonarr backup export. | n/a — not imaged by design | [sonarr.md](../components/sonarr.md) |
| **Radarr** (CT 124) dies | reproducible → re-run `provision-radarr.yml --limit apophis`; re-add qBittorrent download client + root folder (`/media/library/movies`) in web UI; indexers re-sync from Prowlarr. **Wanted-list (monitored movies) is lost** — re-add manually or from a Radarr backup export. | n/a — not imaged by design | [radarr.md](../components/radarr.md) |
| **Seerr / Prowlarr / ByParr** (VM 125) dies | reproducible → re-run `provision-jellyseerr.yml` (no `--limit`; needs `prowlarr_vpn_wg_config` + `jellyseerr_ip` in gitignored `all.yml`); redo Jellyfin OAuth sign-in; re-add Sonarr/Radarr with new API keys; re-add indexers + ByParr FlareSolverr proxy (`http://localhost:8191`) in Prowlarr. | n/a — not imaged by design | [jellyseerr.md](../components/jellyseerr.md) · [prowlarr.md](../components/prowlarr.md) |
| **Technitium DNS** (CT 111 oneill / CT 117 carter) | reproducible from code → re-run `provision-technitium.yml --limit <node>`; the other resolver covers DNS during the rebuild. **Needs the admin/API password at the prompt** | ⚠️ not drilled (reprovision drill pending) | [Recover CT 111](#recover-ct-111-lost--corrupted-or-oneill-rebuilt) |
| **Tailscale** (CT 110) / **Glance** (CT 115) / **Monitoring** (CT 114) / **infra-portal** (CT 116) / **HA share** (CT 113) / **PBS** down | all reproducible from code → re-run the matching `provision-*.yml` / `install-node-exporter.yml` | ⚠️ not drilled | [Recovery model](#recovery-model--what-recovers-what-avoid-doubling-up) |
| **PBS datastore / oneill SSD lost** (backup data, not production) | single local copy today → loses restore history, not production. **Off-site copy is the real fix and is still deferred** | ❌ off-site GAP (ADR-012) | [Recovery model → "Backing up the hub"](#recovery-model--what-recovers-what-avoid-doubling-up) |
| **Both nodes / site disaster** | infra rebuilds from git (Ansible + private repo); VM **data** is lost until the off-site copy exists | ❌ off-site GAP | [Recovery model → "Both / site disaster"](#recovery-model--what-recovers-what-avoid-doubling-up) |

> **Two soft spots to know before you need them:** (1) backup **data** on oneill is a
> single copy — the off-site leg (ADR-012) is unresolved, so a site disaster loses VM
> data; (2) the CT 111/117 reprovision and oneill-rebuild paths are **documented but
> not yet drilled** — treat their RTO as an estimate, not a fact, until run.

### Seerr migration rollback record (2026-07-20)

VM 125 migrated in place from Jellyseerr 2.1.0 to official Seerr 3.3.0. Before first Seerr start,
the stopped Jellyseerr config and old Compose file were archived with numeric ownership and copied
off VM 125 to
`~/backups/seerr-migration-20260720/jellyseerr-pre-seerr-20260720T055806Z.tar.gz` on mgmt-vm.
The source and destination SHA-256 checksums matched; permissions are `0600`. The duplicate archive
in VM 125's `/tmp` was then removed.

Automated validation passed: Seerr reports 3.3.0 and healthy; 1 user, 4 requests and 8 media records
survived; Jellyfin sync completed; the stored Sonarr and Radarr credentials reached both APIs;
Prowlarr retained 3 indexers, 2 app connections and 1 download client; Gluetun/ByParr are healthy;
and Prowlarr still exits through ProtonVPN. The operator subsequently confirmed Jellyfin sign-in
and existing request history in the browser. The temporary archive remains only for migration
rollback and may be removed after the observation period is accepted.

If rollback is required, stop Seerr, preserve the failed migrated config separately, copy the
archive back to VM 125, and extract it under `/opt/jellyseerr`; its included `docker-compose.yml`
restores the old Jellyseerr image and service name together with the matching pre-migration
database. Start that Compose project and verify Jellyfin login plus all four requests. Never point
Jellyseerr 2.1.0 at the migrated Seerr database.

### Jellyfin major upgrades and rollback

Major upgrades require an attended window: first start can rewrite the database, so package
downgrade alone is not rollback. Review upstream migration notes, plugins and username case
collisions; check SQLite integrity, active playback/tasks, exact apt changes, rootfs capacity,
the USB mount, and the host's ≥3 GiB available-memory guardrail. Cache the reviewed packages
through the signed apt repository before interrupting service.

Stop CT 120 before taking a rootfs ZFS snapshot and full local `vzdump` image. Its USB bind mounts
are excluded from the image; empty mount directories are expected. Keep the dump directory mode
`0700` and artifacts `0600`. Run `vzdump` with its normal `022` temporary-file umask inside that
private directory: a globally restrictive `077` mask prevents the mapped container user from
reading Proxmox's temporary configuration directory. Verify image decompression, required
database/config files and media-content exclusion. Also archive all of `/var/lib/jellyfin`,
`/etc/jellyfin`, service defaults and drop-ins with numeric ownership, ACLs and xattrs; compare
that archive against the stopped filesystem. Host-side application archives retain the LXC's
mapped ownership and are intended for host-side restoration to its rootfs.

Normally prove old-version restoration and the migration in an isolated guest before changing
production. If the operator explicitly waives that trial, record the exception and do not claim
booted rollback proof. Take a fresh stopped snapshot/application archive immediately before
installation. Prevent service autostart while installing the exact reviewed package versions,
then start Jellyfin and allow migrations to finish. Verify accounts, password hashes, libraries,
SQLite integrity/foreign keys, encoding settings, hardware encoding as the service user and
Seerr connectivity. Confirm all configured media paths are present before running the required
full library scan; check its successful completion and request client playback acceptance.

The [2026-10-18 maintenance record](maintenance-jellyfin-2026-10-18.md) owns the retained artifact
locations, including the final pre-install snapshot and matching `120.conf`. With rollback
authorised, stop CT 120 and preserve the failed state separately, then roll back the rootfs to that snapshot
and start the CT. This restores old packages and their matching database/configuration together.
Check the retained CT configuration if host-side settings have changed. Review any newer snapshots
first; do not add a recursive destruction flag to force rollback past them. Verify the old
version, accounts, catalogue and encoding after recovery. The full image is the alternative
whole-rootfs recovery source; USB media is outside both recovery paths.

Retain rollback artifacts until the operator accepts the upgrade and separately authorises
cleanup. These same-host maintenance copies do not protect against host loss and do not change
the recurring-backup decision.

---

## Proxmox host (apophis)

### Check host health
```bash
ssh root@YOUR_PROXMOX_IP 'pvesh get /nodes/apophis/status --output-format json | python3 -m json.tool'
```
Look for: `uptime`, `mem.used` vs `mem.total`, `cpu`.

### List running VMs and LXCs
```bash
ssh root@YOUR_PROXMOX_IP 'qm list && echo "---" && pct list'
```

### Check storage
```bash
ssh root@YOUR_PROXMOX_IP 'pvesm status'
```

---

## Home Assistant

### Check HA is reachable
- Local: http://YOUR_HA_IP:8123
- Remote: via Cloudflare Tunnel URL

### Restart HA (from Proxmox)
```bash
ssh root@YOUR_PROXMOX_IP 'qm reboot 200'
```

### Check Zigbee coordinator
Zigbee2MQTT connects to SLZB-06 at `YOUR_ZIGBEE_COORD_IP`. If Zigbee devices stop responding:
1. Check HA → Zigbee2MQTT add-on logs
2. Ping coordinator: `ping -c 3 YOUR_ZIGBEE_COORD_IP`
3. Restart Zigbee2MQTT add-on from HA UI

**Cross-subnet path (HA on Home VLAN → SLZB-06 on IoT VLAN).** HA (Home Network, **Secure** zone)
reaches the coordinator (IoT Network, **Unsecure** zone) via two UniFi zone rules: **Allow
Secure→Unsecure** (Home→IoT, subnet-wide) for HA→coordinator, and the **Allow** return
(IoT-subnet→Home-subnet) for replies. Z2M talks to the SLZB-06 over **TCP** (serial-over-IP). The
Home→IoT allow is **subnet-wide, not scoped to the HA IP** — a *hardening backlog item* is to tighten
it to `HA-IP → coordinator-IP` only. (This breadth is also why the restore-drill test HA must sit on a
fully-isolated VLAN, not the Home VLAN — see Restore drills.)

---

## mgmt-vm

### Codex phone access

Telegram source is prepared but not deployed. Use the
[Codex messaging component procedures](../components/codex-messaging.md) for the disabled keyless
installation, enrollment gates, local controls, backup/restore and rollback. No phone operator
currently has infrastructure authority; retain the existing desktop/Tailscale recovery path.

### Check mgmt-vm connectivity
```bash
ping -c 3 YOUR_MGMT_VM_IP
```

### SSH to mgmt-vm
```bash
ssh simon@YOUR_MGMT_VM_IP
```

## Cold secondary management VM

VM 128 `mgmt-vm2` is an independent Ubuntu control node on Carter at
`YOUR_SECONDARY_MGMT_IP`. It is not a clone of VM 100. Its own hostname, MAC, machine identity, SSH
host keys and automation key allow a controlled test alongside the primary without an address or
identity collision. It is normally `stopped`, has `onboot=0`, and is protected against accidental
deletion.

**Build validation passed 2026-07-18:** Ubuntu 24.04.4, 2 cores / 8 GB / 64 GB thin zvol, unique
machine and SSH host identity, both operator login keys, key-only SSH, passwordless sudo, DNS, guest
agent, clean checkout, and Ansible `pong` from Apophis/Carter/Oneill. It returned to stopped/protected
state after the test. ZFS actual use was 2.28 GB; `refreservation=none` prevents a cold VM from
reserving its full virtual size.

### Commissioning status (2026-07-18)

- VM 128 `mgmt-vm2` is live on Carter and deliberately left `stopped`, with `onboot=0`,
  `protection=1`, and tags `cold-standby;recovery`.
- Operator SSH, passwordless sudo, DNS, QEMU guest agent, the clean repository checkout, security
  patching, and Ansible access to all three PVE hosts have been tested successfully.
- Public HTTPS fetches work. Before the first push, display `~/.ssh/id_ed25519_github.pub` and add
  that repo-scoped key under the GitHub repository's **Settings → Deploy keys** with write access.
  Do not copy or register the primary management VM's account key.
- **AI-ready refresh codified 2026-07-19, live refresh pending:** the playbook now installs Claude
  Code from Anthropic's signed stable apt channel and Codex from OpenAI's official npm package in
  `~/.local/npm`. It validates both binaries but deliberately copies no agent credentials or state.
- A cold VM cannot start itself. When the operator is away from the authorized desktop, Carter
  still needs a separate authenticated access path before `qm start 128`; direct operator-only
  Tailscale SSH to Carter remains a backlog item.

The checkout is `/home/simon/src/homelab`; the real gitignored `hosts.ini` and `group_vars/all.yml`
are copied there during provisioning. Its distinct automation public key is authorized on all PVE
hosts. The checkout uses public HTTPS for credential-free fetches. A separate
`~/.ssh/id_ed25519_github` is generated for SSH pushes without copying the primary's account key;
register its `.pub` once under the repository's **Settings → Deploy keys** with write access. Agent
sign-in is deliberately not copied from the primary.

After the AI-ready playbook refresh, complete the one-time agent commissioning interactively on
`mgmt-vm2`; never copy `~/.claude`, `~/.codex`, tokens, sessions, or browser credentials from VM 100:

```bash
claude --version
codex --version
claude auth login
codex login
```

Both sign-in flows use a browser. For Codex over a headless SSH session, `codex login --device-auth`
is the documented fallback when the localhost browser callback is unavailable. Confirm the final
state without printing tokens:

```bash
claude auth status --text
codex login status
```

For VS Code, connect with Remote SSH and confirm the status bar identifies `mgmt-vm2`. Install the
Claude Code and Codex extensions in the remote window when VS Code offers **Install in SSH:
mgmt-vm2**, then sign in there. Do not rely on the primary VM's extension or cached authentication
appearing in the remote extension host.

### Use the recovery VM

Use `mgmt-vm2` when the primary management VM is unavailable, when planned work takes the primary
offline, or when an independent control node on Carter is needed to diagnose or recover the PVE
hosts. It is not a highly available service host and should not remain powered on after the
management session.

Start it from an authenticated Carter session, connect to it, and validate its control-plane view
before making changes:

```bash
ssh root@YOUR_CARTER_IP 'qm status 201'
# If VM 201 exists, it must report stopped. Shut it down and re-check before continuing.
ssh root@YOUR_CARTER_IP 'qm start 128'
ssh simon@YOUR_SECONDARY_MGMT_IP
cd ~/src/homelab
git status --short --branch
git pull --ff-only
cd homelab/ansible
ansible proxmox -m ping
claude --version
codex --version
```

Stop if the checkout has uncommitted changes, is not on the intended branch, cannot fast-forward,
or any host expected to be available does not return `pong`. Once validated, use the same playbooks
and runbook procedures as on the primary management VM. Commit and push completed infrastructure
changes before shutting down so the primary can later resume from the repository's canonical state.

If Apophis is actually down, Carter first loses quorum. Confirm this is a real node outage rather
than a network partition, then use the already-authorized operator desktop path:

```bash
ssh root@YOUR_CARTER_IP 'qm status 201'
# VM 201 must be stopped before recovery capacity is activated.
ssh root@YOUR_CARTER_IP 'pvecm expected 1 && pvecm status && qm start 128'
```

Never lower expected votes while Apophis might still be running. A remote Tailscale client retains
the network route through CT 126 on Oneill, but it still needs an authorized way to SSH to Carter;
the cold VM cannot start itself.

### Working and shutdown rules

- Pull with `git pull --ff-only` before editing. Register the generated repo-scoped deploy key once
  before the first push; no `gh auth login` is used.
- Never run both management VMs from the same working branch. Finish, commit and push from one
  control node before continuing that branch on the other.
- Treat the copied inventory as a point-in-time recovery copy. Re-run the provisioning playbook
  after meaningful local-only inventory changes to refresh and revalidate the standby.
- Treat Claude and Codex authentication as independent recovery-node state. Sign in interactively;
  never copy the primary VM's agent directories or credential files.
- Do not add VM 128 to normal autostart or GuestDown alerting; powered off is its healthy state.

Return it to cold state from inside the VM, then verify from Carter:

```bash
sudo poweroff
ssh root@YOUR_CARTER_IP 'qm status 128; qm config 128 | grep -E "^(onboot|protection):"'
# expect: stopped, onboot: 0, protection: 1
```

Build or refresh deliberately from the primary control node:

```bash
cd ~/homelab/ansible
ansible-playbook playbooks/provision-secondary-mgmt.yml
```

---

## Tailscale (CT 110, subnet router)

Unprivileged LXC 110 on apophis (LAN `YOUR_TAILSCALE_LAN_IP`, Tailscale IP `YOUR_TAILSCALE_IP`).
Advertises `YOUR_LAN_CIDR` for remote LAN access. Provisioned via Ansible
(`ansible-playbook playbooks/provision-tailscale.yml`, idempotent).

### Check status (from apophis)
```bash
pct exec 110 -- tailscale status
```

### Restart Tailscale
```bash
pct exec 110 -- systemctl restart tailscaled
```

### Change advertised routes
Edit `tailscale_advertise_routes` in `ansible/inventory/group_vars/all.yml`, re-run
the playbook, then **approve the new route** in the Tailscale admin console.

### If remote access stops working
1. `pct status 110` — is the CT running?
2. `pct exec 110 -- tailscale status` — is Tailscale up?
3. Confirm the subnet route is still approved (admin console → Machines → node).
4. `pct exec 110 -- sysctl net.ipv4.ip_forward` — should be `1`.

---

## Technitium DNS (CT 111, DNS-only resolver)

Unprivileged LXC 111 on **oneill** (KAMRUI Essenx E2, `YOUR_NUC_IP`). **DNS only — UniFi keeps DHCP**
(ADR-011). Provisioned via Ansible
(`ansible-playbook playbooks/provision-technitium.yml --limit oneill`, idempotent). Web
console on port `5380`, DNS on `53`.

> **DNS-by-VLAN-role (important):** Technitium serves the **home VLAN only** (same subnet as
> the resolver). **IoT + guest VLANs use the gateway (Auto) for DNS** — they're isolated and
> can't reach a main-LAN resolver (it lives on the home VLAN), and cloud appliances (Sensibo, Roborock…) break on
> blocklist NXDOMAINs. Pointing an isolated/appliance VLAN at Technitium silently breaks its
> devices (queries never arrive — confirmed by zero such clients in Technitium's logs).
> Camera/management have no internet, so no resolver.

> **Config invariant:** all Technitium config (forwarders, blocking, blocklists) is applied
> by the playbook via the API from `technitium_*` group_vars. Treat the web console as
> **read-only** — make changes in group_vars and re-run, or they'll be overwritten and lost
> on the next run (and the reprovision/restore path won't reproduce them).

### Check status (on oneill)
```bash
ssh root@YOUR_NUC_IP 'pct exec 111 -- systemctl status dns.service --no-pager'
```

### Test resolution (from the mgmt-vm)
```bash
dig @YOUR_TECHNITIUM_IP example.com +short                    # should resolve
dig @YOUR_TECHNITIUM_IP securepubads.g.doubleclick.net +short # should be blocked (NXDOMAIN)
```
Note: test with a hostname that is **actually in the list** (e.g. `securepubads.g.doubleclick.net`,
`accounts.doubleclick.net`). OISD lists ad/tracking *hostnames*, not bare apex domains — so
`doubleclick.net` itself resolving is expected and is not a sign blocking is broken.

### Restart Technitium
```bash
pct exec 111 -- systemctl restart dns.service
```

### Logs
Console → **Logs**, or: `pct exec 111 -- journalctl -u dns.service -n 50 --no-pager`

---

### First-run config — automated by the playbook

Forwarders (DoH), blocking type (NX Domain), and the blocklist (OISD Big) are applied by
`provision-technitium.yml` via the Technitium API from the `technitium_*` group_vars — no
manual console setup. To change them, edit the vars and re-run the playbook (the config
tasks are idempotent and run every time; they read the settings back and fail if anything
didn't apply). **Verify** with the `dig` tests above; the Dashboard **Block List** count
should read ~300k+ once OISD finishes downloading.

To configure manually instead (console at `http://YOUR_TECHNITIUM_IP:5380`): Settings →
Proxy & Forwarders for upstreams; Settings → Blocking to enable, set NX Domain, add
`https://big.oisd.nl/domainswild2`, Save, then Update Now.

### DHCP → DNS cutover (the actual switch)

The switch is **one UniFi DHCP field**, not a service migration. Reversible.

1. **Pre-flight:** confirm the two `dig` tests above pass against `YOUR_TECHNITIUM_IP`.
   Reserve/exclude `YOUR_TECHNITIUM_IP` in UniFi so the LXC IP never changes.
2. **Cut over (per-network, low-traffic window):** UniFi → Settings → Networks → (your
   LAN/VLAN) → DHCP → **DNS Server** → set to `YOUR_TECHNITIUM_IP`. Leave the secondary
   **blank** by default — a public secondary (e.g. `1.1.1.1`) silently bypasses blocking
   whenever it's used (ADR-011). Add one only if you accept that trade-off for resilience.
3. **Propagate:** clients pick up the new resolver on lease renewal. Force it on a test
   client (`ipconfig /renew`, or toggle Wi-Fi) and confirm `nslookup` shows the new server.
4. **Watch** the Technitium dashboard — query volume should climb as clients renew.
5. **Per-VLAN policy (DNS-by-VLAN-role):** only point a VLAN at Technitium if it can *reach*
   the resolver and benefits from blocking — i.e. the **home VLAN**. **Leave isolated/appliance VLANs
   (IoT, guest) on the gateway (Auto)** — they can't reach a main-LAN resolver and appliances
   break on blocklists. Don't blanket-roll-out to every VLAN.

### Rollback (if DNS misbehaves)

1. UniFi → the network's DHCP → **DNS Server** → set back to the previous resolver
   (gateway or `1.1.1.1`).
2. Renew a client lease to confirm recovery.
3. Technitium can stay running while you debug — clients no longer depend on it.

### Planned maintenance on oneill (DNS goes down with it)

Technitium is a single instance with no DHCP secondary (ADR-011), so taking oneill down
drops DNS for the **home VLAN** (IoT/guest use the gateway, so they're unaffected). Before planned maintenance:
1. UniFi → each affected network's DHCP → set **DNS Server 2 = `1.1.1.1`** (temporary fallback).
2. Do the maintenance.
3. **Remove** the `1.1.1.1` secondary afterwards (so blocking is never silently bypassed).

DNS redundancy is now live (Phase 4 ✓ 2026-06-25): CT 117 `technitium2` on carter. The remaining operator step is to hand **both** resolver IPs out as DHCP DNS servers (primary + secondary) on the home VLAN so clients fail over automatically — then planned oneill maintenance no longer needs the temporary `1.1.1.1` secondary above.

### Recover CT 111 (lost / corrupted, or oneill rebuilt)

Technitium is stateless relative to Ansible — all config is in `technitium_*` group_vars.
Recovery is a reprovision, RTO ~15–20 min:
```bash
ssh root@YOUR_NUC_IP 'pct stop 111 && pct destroy 111'   # if the CT still exists
cd ~/homelab/ansible && ansible-playbook playbooks/provision-technitium.yml --limit oneill
```
Then verify with the `dig` tests above. If the whole oneill SSD died: fresh PVE install
(ZFS-on-root) → `ssh-copy-id` → re-run the playbook. (Untested — see the reprovision-drill
backlog item.)

---

## Monitoring + alerting (CT 114 on oneill) — ADR-013

- **Prometheus + Grafana** in unprivileged CT 114 on oneill (needs `features nesting=1` — their
  systemd sandboxing fails 226/NAMESPACE without it). TSDB on a quota'd ZFS bind-mount, 30d.
  - Prometheus: `http://YOUR_MONITORING_IP:9090` (`/targets` for scrape health).
  - Grafana: `http://YOUR_MONITORING_IP:3000` (admin) — LAN/Tailscale only. Import dashboards
    (e.g. 1860 Node Exporter Full); export edits back to the repo per ADR-013.
- **node_exporter** on apophis, carter, and oneill (`:9100`) via
  `install-node-exporter.yml`.
- **Exporters:** pve-exporter (`:9221`, PVE API, read-only `PVEAuditor` token), unpoller
  (`:9130`, UniFi read-only user), Home Assistant `/api/prometheus` (long-lived token). All creds
  are `vars_prompt`/vault — never committed (ADR-006).
- **Alerting chain:** Prometheus rules (`/etc/prometheus/rules/*.yml`, sourced from
  `ansible/files/monitoring/alert-rules.yml`) → **Alertmanager** (`:9093`, localhost-routed) →
  **am-ntfy bridge** (`/usr/local/bin/am-ntfy.py`, a stdlib webhook→ntfy translator on
  `127.0.0.1:9095`, since ntfy isn't a native AM receiver) → **ntfy** (private topic; subscribe the
  app). The topic is a secret — gitignored `group_vars/all.yml` (`ntfy_topic`), never committed; the
  bridge reads it from `/etc/am-ntfy/env` (0600). AM's cluster port (`:9094`) is disabled (single
  instance). Rules: `TargetDown`, `NodeFilesystemSpaceLow`, `NodeMemoryHigh`, `PVEStorageFull`,
  **`GuestDown`** (`min by(id) (pve_up{id=~"lxc/.*|qemu/.*",id!="qemu/128"}) == 0` — a default-on guest stopped/crashed while its host is up;
  `up`/TargetDown only covers *scraped* targets, so this is what catches a service LXC like Tailscale
  or Technitium dying on its own. VM 128 is excluded because powered off is the cold standby's
  healthy state. Media guests 120/121/123/124/125 are covered after returning to the default-on
  tier on 2026-07-28. A clustered survivor may continue reporting a dead node's guests as down, so
  a whole-host outage can also produce `GuestDown` alongside `TargetDown`; the next real node-down
  drill must confirm whether that is noisy). VM 125's direct node-exporter target is also covered
  by `TargetDown`.
  - **Test the pipeline:** `pct exec 114 -- amtool --alertmanager.url=http://localhost:9093 alert add
    alertname=PipelineTest severity=critical --annotation=summary="test"` → ntfy push after the 30s
    group_wait (auto-resolves ~5 min later). Confirm delivery without a phone:
    `curl -s "https://ntfy.sh/<topic>/json?poll=1&since=3m"`.
  - **Validated on a real outage (2026-06-18):** apophis powered off for a RAM upgrade → oneill's
    Prometheus fired `TargetDown` (critical) for `node`/`pve-apophis`/`home-assistant` ~5 min in
    (respecting `for: 5m`), then `RESOLVED` when it came back — full path Prometheus → Alertmanager →
    am-ntfy → ntfy → phone confirmed. Gap found + closed in the same test: the service LXCs weren't
    individually watched (added `GuestDown`).
- **Dead-man's-switch:** `provision-deadmans-switch.yml` installs **Apophis-only**
  `oneill-watch.timer` (every five minutes), also included in `provision-host.yml`. It checks
  Oneill's Prometheus HTTP health and Technitium TCP/53 listener, then directly publishes urgent
  ntfy alerts, 30-minute reminders and a recovery notification. Bounded HTTPS delivery retries
  with verified, literal-IP-bootstrapped DoH if normal DNS/delivery fails. The private URL stays in
  root-only `/etc/default/oneill-watch`; never print/source it in a diagnostic shell with tracing.
  See [notification behavior and limits](../components/monitoring.md#independent-oneill-outage-notifications).
  - Install/repair: `ansible-playbook playbooks/provision-deadmans-switch.yml` from `ansible/`.
  - On Apophis: `systemctl is-enabled oneill-watch.timer`; `systemctl list-timers oneill-watch.timer`;
    `systemctl start oneill-watch.service`; `journalctl -u oneill-watch.service -n 20`.
    Use the service so systemd supplies its private EnvironmentFile. Healthy checks send no push.
  - Inspect `/var/lib/prometheus/node-exporter/homelab_oneill_watch.prom`. A current heartbeat,
    `probe_success=1` and `delivery_success=1` are expected. Delivery success means no outstanding
    failed attempt; an ordinary healthy run does not send a notification or prove phone delivery.
  - `OneillWatchMissing` catches missing/stale heartbeats, including an entirely missing install.
    `OneillWatchDeliveryFailed` catches failed sends; inspect the service journal and internet
    connectivity. Neither rule replaces the independent notifier during a Oneill outage.

#### Isolated fallback delivery drill

Run on Apophis as root. This deliberately sends **DRILL** outage/recovery messages while production
checks and services keep running. A private mount namespace replaces only the drill's resolver with
a non-working one, forcing verified DoH delivery. Separate state/metrics keep the drill out of the
production heartbeat. Never disable TLS validation to make this pass.

```bash
install -d -m 0700 /run/oneill-watch-drill
printf 'nameserver 127.0.0.1\noptions timeout:1 attempts:1\n' > /run/oneill-watch-drill/resolv.conf
systemd-run --unit=oneill-watch-drill-failure --wait --pipe --collect \
  -p EnvironmentFile=/etc/default/oneill-watch \
  -p BindReadOnlyPaths=/run/oneill-watch-drill/resolv.conf:/etc/resolv.conf \
  /usr/bin/env STATE_DIR=/run/oneill-watch-drill/state \
  TEXTFILE_DIR=/run/oneill-watch-drill/metrics NOTIFY_PREFIX=DRILL \
  MONITORING_URL=http://127.0.0.1:1/ /usr/local/bin/oneill-watch.sh
systemd-run --unit=oneill-watch-drill-recovery --wait --pipe --collect \
  -p EnvironmentFile=/etc/default/oneill-watch \
  -p BindReadOnlyPaths=/run/oneill-watch-drill/resolv.conf:/etc/resolv.conf \
  /usr/bin/env STATE_DIR=/run/oneill-watch-drill/state \
  TEXTFILE_DIR=/run/oneill-watch-drill/metrics NOTIFY_PREFIX=DRILL \
  /usr/local/bin/oneill-watch.sh
rm -r /run/oneill-watch-drill
```

Confirm both messages in retained ntfy history using the private-topic poll procedure above;
print only titles, priorities and timestamps, never the private URL. HTTP acceptance confirms server
delivery; the operator must separately confirm the subscribed phone/watch displayed or sounded it.
Local regressions: `python3 tests/test-oneill-watch.py`; rule behavior:
`promtool test rules tests/fixtures/oneill-watch-alerts.yml` (from the `homelab/` project root).

### Persistent host hardware and ZFS health

`install-node-exporter.yml` deploys a read-only five-minute collector to all three physical hosts.
It exports each `rpool` state, READ/WRITE/CKSUM counters, known-data-error state, latest scrub time
and result, SMART/NVMe health and error indicators, disk temperature, NVMe unsafe-shutdown count,
and current-boot kernel hardware/storage-event count. It also repairs and enables Debian's
`prometheus-node-exporter-smartmon.timer` on every host.

This monitoring is **failure-only**. Healthy collections only update Prometheus metrics: they do
not call ntfy and there is no PASS alert. Prometheus alerts only when the collector is absent or
stale, a health/error metric crosses a failure threshold, or Apophis remains below its accepted
3 GiB `MemAvailable` guardrail. Alertmanager's normal resolved state may close a real incident, but
there is no recurring healthy notification.

The same play enables the native monthly `zfs-scrub-monthly@rpool.timer` and
`zfs-trim-monthly@rpool.timer` units. Continuous `autotrim` remains off deliberately: the
[OpenZFS TRIM guidance](https://openzfs.github.io/openzfs-docs/Basic%20Concepts/Operations/TRIM.html)
notes that continuous TRIM can add workload on lower-end devices, while periodic on-demand TRIM is
the conservative policy for these consumer SSD pools. The
[OpenZFS scrub service](https://openzfs.github.io/openzfs-docs/man/v2.2/8/zpool-scrub.8.html)
provides the recurring integrity check. Never start a second scrub or trim merely because its
timer is active; inspect `zpool status` first.

Deploy the host collectors and then the versioned Prometheus rules from VM 100:

```bash
cd ~/homelab/ansible
ansible-playbook playbooks/install-node-exporter.yml
ansible-playbook playbooks/deploy-monitoring-rules.yml
```

The first play disables the superseded fixed-date `apophis-recovery-monitor.timer`, removing its
recurring PASS notifications. The second stages and validates the candidate rules with `promtool`,
promotes them atomically, and reloads only Prometheus; it does not recreate API tokens or restart
the monitoring stack. The old temporary script and journal evidence remain available until a
separate cleanup is approved.

Verify each host and the monitoring CT:

```bash
ansible proxmox -m shell -a \
  'systemctl is-active homelab-host-health.timer prometheus-node-exporter-smartmon.timer zfs-scrub-monthly@rpool.timer zfs-trim-monthly@rpool.timer && cat /var/lib/prometheus/node-exporter/homelab_host_health.prom'
ssh root@YOUR_NUC_IP \
  "pct exec 114 -- promtool check rules /etc/prometheus/rules/homelab.yml"
```

In Prometheus, confirm `homelab_host_health_last_check_timestamp_seconds` has one fresh series for
each of `apophis`, `carter`, and `oneill`. Do not generate a synthetic disk or ZFS failure merely
to test delivery; use the existing Alertmanager pipeline test above.

When a host-health alert fires:

1. Stop new and optional writes on the affected host. On Apophis, stop the newest optional media
   workload first and preserve the 3 GiB memory floor.
2. Capture `zpool status -v`, `smartctl -x <device>`, `journalctl -k -b`, and the alert labels.
3. Do **not** run `zpool clear`, another scrub, a SMART self-test, or a reboot until the evidence is
   reviewed. Those actions can erase timing/context or add load.
4. Treat a non-ONLINE pool, known data error, new NVMe media error, failed SMART health, or kernel
   MCE/uncorrectable error as an incident. Use the Apophis recovery procedure as the storage
   evidence-preservation model; do not assume another DIMM is the cause.

### Temporary Apophis post-recovery monitor

The completed 2026-07-23 ZFS recovery had a bounded observation window through Sunday 2026-07-26.
`provision-apophis-recovery-monitor.yml` installs a read-only oneshot check plus three fixed systemd
timer runs at 09:00 AEST on July 24, 25, and 26. The playbook runs the check immediately when the
units are first installed. Every run sends an ntfy result; failures use high priority.

The monitor checks `rpool` health, the clean recovery scrub result, zero pool/device
READ/WRITE/CKSUM counters, selected NVMe health fields, post-recovery kernel recurrence signatures,
and the 3 GiB `MemAvailable` guardrail. Memory is sampled six times over one minute and fails only
when every sample is below the guardrail; the notification reports the minimum and low-sample
count. Carter-owned replication remains covered continuously by the source-aware
`ReplicationFailing` and `ReplicationStale` Prometheus alerts. Notifications contain no device
identity, credentials, or raw kernel output. The monitor does not scrub, clear errors, change
replication, start or stop guests, or mutate storage.

**Corrected commissioning passed 2026-07-23.** The first run exposed two monitor-design issues, not
storage recurrence: Apophis cannot list Carter-owned `pvesr` jobs locally, and one instantaneous
memory sample did not implement the documented sustained guardrail. Replication was left to the
existing source-aware alerts, and memory was changed to six samples over one minute. The corrected
run reported clean ZFS/NVMe/kernel checks and a 5.5 GiB minimum `MemAvailable`; ntfy delivery passed,
the timer was active, and its next event was Friday July 24 at 09:00 AEST.

Deploy from VM 100:

```bash
cd ~/homelab/ansible
ansible-playbook playbooks/provision-apophis-recovery-monitor.yml
```

Confirm the commissioning notification and inspect the fixed schedule:

```bash
ssh root@YOUR_PROXMOX_IP \
  'systemctl status apophis-recovery-monitor.timer --no-pager; systemctl list-timers apophis-recovery-monitor.timer'
```

The permanent host-health deployment disables this fixed-date timer so only failure alerts remain.
Leave the evidence in the journal until the observation result is documented, then remove the
inert service, timer, script, and root-only notification environment deliberately in a later
cleanup pass. Any failed historical result is recurrence evidence: stop media workloads, preserve
the output, and assess the documented full Apophis rebuild fallback before making changes.

#### Temporary media GuestDown silence

During the recovery observation, the live Prometheus rule emitted `GuestDown` for the intentionally
stopped CTs 121/123/124 and VM 125 even though the versioned rule excludes the capacity tier. A
seven-day Alertmanager silence was added for exactly those four guest IDs and expires automatically
at 2026-07-30 10:22 UTC. It does not match Jellyfin CT 120 or any alert other than `GuestDown`.

This silence is a bounded noise-control measure, not the permanent fix. After the observation
window, compare the deployed `GuestDown` expression with
`ansible/files/monitoring/alert-rules.yml` and reconcile it deliberately. Preserve alerts for any
media guest that becomes a normal running service, and never broaden this silence to host, ZFS,
NVMe, memory, replication, or recovery-monitor signals.

---

## Glance dashboard (CT 115 on oneill) — ADR-014

- **What:** the front-door operator dashboard — `http://YOUR_GLANCE_IP:8080`, LAN/Tailscale only,
  **no auth**. Single Go binary at `/opt/glance/glance` (pinned `glance_version`), config
  `/etc/glance/glance.yml` **rendered from the committed template `ansible/templates/glance/glance.yml.j2`**.
  `Overview` puts core telemetry, a three-host CPU/RAM/ZFS pulse with local-ZFS GB detail plus compact
  PBS/Media USB capacity, and host-grouped service links first. Maintenance explicitly separates
  automatic, monthly, and immediate action; update review is exception-only and sits lower down.
  `Infrastructure` holds visual host/workload resources and the fleet baseline.
  Stateless — nothing to back up.
- **Manage:** edit the **template** (`glance.yml.j2`) and/or `glance_*` vars (`glance_prometheus_url`,
  `glance_hosts`, `glance_version`, service IP vars) in `group_vars`, then
  `ansible-playbook playbooks/provision-glance.yml --limit oneill`. Never edit the live config by
  hand — the playbook stages + `config:print`-validates the render, then promotes it (a bad render
  can't break the running dashboard) and overwrites the live file each run.
- **Health/restart:** `pct exec 115 -- systemctl status glance`; `... journalctl -u glance -n 50`;
  `... curl -fsS -o /dev/null -w '%{http_code}' http://localhost:8080/` (expect `200`); content:
  `curl -fsS http://YOUR_GLANCE_IP:8080/api/pages/overview/content/` and
  `curl -fsS http://YOUR_GLANCE_IP:8080/api/pages/infrastructure/content/` (neither should contain `ERROR`).
- **A metric/status pane is empty or red:** a `custom-api` pane needs Prometheus (CT 114) reachable
  — check it first; a `monitor` tile red means that service is unreachable; for self-signed HTTPS
  tiles (Proxmox/PBS/UniFi) the template sets `allow-insecure: true` + `alt-status-codes`.
- **Recovery:** stateless → reprovision (RTO ~10 min). Bumping Glance: change `glance_version`,
  re-run, eyeball the page (pre-1.0 config-key renames — see ADR-014).
- **Not this:** graphs/history → Grafana; household wall-tablet control → Home Assistant (Phase 5 HA-expansion).

---

## Patching & updates (ADR-015)

- **Apt guests (auto security):** `provision-patching.yml` puts **`unattended-upgrades`** on every
  running CT (discovered via `pct list`) plus Ubuntu VMs 100/118/125. HAOS remains excluded. Policy:
  **security-only** (Debian security/point-release defaults; Ubuntu security plus release-pocket
  dependencies; never `-updates`), **no auto-reboot**,
  applied at **12:00 local** (`patching_timezone`, pinned in the systemd calendar so the UTC CTs
  still fire at local noon), **ntfy on failure** (OnFailure hook → your topic). **`needrestart`
  (mode `a`)** auto-restarts services on updated libs so the patch takes effect immediately. LXCs
  **never need a manual reboot** because they share the host kernel. Ubuntu VMs can require a
  real-kernel reboot, but that remains a deliberate monthly action.
  - Apply/refresh: `cd homelab/ansible && ansible-playbook playbooks/provision-patching.yml --ask-become-pass`
    (idempotent; all PVE hosts + the three Ubuntu VMs).
  - Check a guest: `pct exec <ctid> -- systemctl list-timers apt-daily-upgrade.timer` (next = local noon);
    `pct exec <ctid> -- unattended-upgrade --dry-run` (shows allowed origins + candidates).
  - Check an Ubuntu VM: `systemctl list-timers apt-daily-upgrade.timer`; `sudo unattended-upgrade --dry-run`.
  - Logs: `/var/log/unattended-upgrades/` inside the target. A failure pushes an ntfy alert.
  - Visibility: the daily maintenance collector on each PVE host reports enrollment, all pending
    packages, security-classified pending packages, and last unattended-upgrades activity. A new
    CT that was not enrolled turns the Glance Maintenance State pane red and raises
    `GuestPatchEnrollmentMissing` after one hour.
  - Glance semantics: **Automatic at daily patch window** means leave security updates to
    `unattended-upgrades`; **Monthly action** means ordinary packages or a PVE-host update should be
    handled in the planned window; **Action required** means automatic patching is overdue, enrollment
    is missing, or a deliberate reboot is outstanding. Security updates become overdue only after the
    existing three-day alert threshold, avoiding a false emergency before the next daily run.
- **PVE hosts + remaining Ubuntu work (manual):** deliberate **monthly window — last day of month,
  12:00 AEST** (be present for fallout). One node at a time via
  **`update-pve-host.yml --limit <host>`** (upgrades +
  reports reboot need; add `-e do_reboot=true` to reboot in-window), order **oneill → carter →
  apophis** (apophis last — it holds mgmt-vm + the HA VM, so **its reboot is out-of-band**; never run
  it as one block — see the per-host steps + danger box below). Ubuntu VM **non-security updates and
  reboots** are handled by hand. A persistent mgmt-vm timer sends an ntfy reminder at the
  start of the window; open Glance's **Maintenance State** pane and Renovate PRs from that reminder.
- **Ubuntu VMs (100 mgmt-vm, 118 vaultwarden, 125 Seerr; hostname remains `jellyseerr`):** security updates now auto-apply at
  local noon. Ordinary Ubuntu packages and any required reboot wait for the monthly window. Docker
  images on 118/125 remain pinned and are bumped separately (see below).
  After 125 reboots, confirm Gluetun's VPN egress ≠ home WAN.
- **HAOS:** update via the HA UI on your cadence; take/confirm a partial backup first (ADR-012).
- **Note (PBS repo):** the PBS CT must stay on `pbs-no-subscription` — `provision-pbs.yml` disables
  the shipped `pbs-enterprise` repo (it 401s and breaks `apt-get update` / unattended-upgrades).
- **Proxmox host repos:** fresh nodes ship the enterprise repos (401 without a sub) → switch to
  `pve-no-subscription`. Now codified: `provision-host-base.yml` (or `provision-host.yml`, which
  runs it first). See the [Host rebuild — ordered recipe](#host-rebuild--ordered-recipe).

> **Why hosts and Ubuntu VMs can still show a pile of updates:** only guest **security** updates run
> daily. PVE packages and ordinary Ubuntu updates batch monthly, so they accumulate between windows.
> Normal — Glance separates the security count so overdue exposure is visible independently.

### Run it yourself — ONE tier at a time (never as a single block)

> ⚠️ **Do not run the whole cycle as one script.** Two operations below can take the lab down if
> chained blindly — a real incident on **2026-07-07** did exactly that (rebooting the DNS host broke
> name resolution lab-wide, then a from-mgmt-vm apophis reboot killed the control node + dropped
> cluster quorum, forcing a power-cycle). Run each host as its own deliberate step and **verify
> recovery before moving on.**
>
> **The two hard rules:**
> 1. **apophis reboot is OUT-OF-BAND only.** apophis hosts **mgmt-vm (where you run this) + the HA
>    VM**, and is half the 2-node cluster. Rebooting it kills your control node *and* drops the
>    cluster to 1/2 votes → carter's `/etc/pve` goes **read-only** (looks online, won't manage). Do
>    it from the **Proxmox console/IPMI**, not SSH-from-mgmt-vm, and give carter a temporary
>    single-vote quorum first (see below).
> 2. **Never reboot the DNS-hosting node (oneill → CT 111) without checking the secondary first.**
>    Rebooting oneill drops primary DNS; resolution then leans on CT 117 (carter). If failover isn't
>    clean, every `ssh root@<host>` starts failing with *"Temporary failure in name resolution".*
>    (Underlying fix TODO: make resolvers list BOTH Technitium instances so either can reboot cleanly.)

| Tier | Cadence | Reboot? | Tool |
|------|---------|---------|------|
| Guest LXCs | security auto, daily 12:00 local; other monthly | never (share host kernel) | `unattended-upgrades` |
| PVE hosts (oneill/carter/apophis) | manual, monthly | only if kernel/PVE | `update-pve-host.yml` |
| Ubuntu VMs (100, 118, 125) | security auto daily; other monthly | deliberate if kernel | `unattended-upgrades` + monthly `sudo apt` |
| HAOS (200) | manual, your cadence | yes (appliance) | HA UI |
| Docker images (pinned) | manual, deliberate | n/a | bump digests |

**Apt guests — automatic security.** Re-run after adding a CT/Ubuntu VM, or to force one target:
```bash
cd ~/homelab/ansible
ansible-playbook playbooks/provision-patching.yml --ask-become-pass  # enrol CTs + VMs 100/118/125
pct exec <ctid> -- unattended-upgrade -v                 # (optional) force one now
sudo unattended-upgrade -v                              # on an Ubuntu VM; optional immediate run
```

**PVE hosts — one at a time, verify between each.** Upgrade first (safe from mgmt-vm); reboot is a
separate, in-window decision. **All `ansible-playbook` commands below run from `~/homelab/ansible`.**

*oneill (standalone; hosts primary DNS CT 111 + PBS/monitoring/glance/portal):*
```bash
ansible-playbook playbooks/update-pve-host.yml --limit oneill                    # upgrade only
dig @<carter-ct117-ip> github.com +short                                         # confirm secondary DNS answers BEFORE reboot
ansible-playbook playbooks/update-pve-host.yml --limit oneill -e do_reboot=true  # reboot (in-window; drops DNS/PBS ~2-3m)
ssh root@oneill 'pveversion; pct list'                                           # verify: all 6 CTs (incl. 111) running
```

*carter (clustered):*
```bash
ansible-playbook playbooks/update-pve-host.yml --limit carter
ansible-playbook playbooks/update-pve-host.yml --limit carter -e do_reboot=true  # in-window
ssh root@apophis 'pvecm status | grep Quorate'                                   # expect Quorate once carter returns
```

*apophis (LAST — SPECIAL, out-of-band reboot):*
```bash
ansible-playbook playbooks/update-pve-host.yml --limit apophis                   # upgrade packages ONLY (no reboot)
# If it needs a reboot, do NOT reboot from mgmt-vm. At the Proxmox console/IPMI:
#   1. reboot apophis from its console. mgmt-vm + HA VM drop with it; carter loses quorum and
#      /etc/pve becomes read-only. Carter GUI/TOTP login also FAILS while quorum is absent, but its
#      running guests (incl. CT 117 DNS) keep serving, and DNS stays up on oneill.
#   2. when it's back:   ssh root@apophis 'pvecm status | grep Quorate'   # auto-restores to 2 votes
# RECOVERY ACCESS (verified 2026-07-18):
#   - mgmt-vm normally reaches Carter as root, but mgmt-vm is hosted by apophis and disappears with it.
#   - Carter has an independent operator-desktop key in root's node-local authorized_keys. Direct
#     desktop-to-Carter root SSH was tested successfully on 2026-07-18. Recheck with:
#     ssh root@carter 'hostname; pvecm status'
#   - Away from home, the LAN remains reachable through the HA subnet router CT 126 on oneill if
#     CT 110/apophis is down. Subnet routing does not provide SSH authentication: the remote client
#     still needs its own Carter-authorized key. Never copy the desktop private key to another device.
#   - Proposed keyless remote recovery is Tailscale directly on Carter with operator-only Tailscale
#     SSH policy. It is not deployed; treat it as a separate security/host change and test before use.
# NOTE: do NOT run `pvecm expected 1` as a pre-step — corosync rejects lowering expected below the
#       live vote count (CS_ERR_INVALID_PARAM). It is a RECOVERY step ONLY, valid once apophis is
#       actually down (carter = 1 live vote): if apophis does not return promptly or you need the
#       Carter GUI, SSH from the operator desktop and run `ssh root@carter 'pvecm expected 1'`. Confirm
#       apophis is truly down first; never do this for an uncertain network partition.
# ACCEPTED: manual quorum recovery is the intended 2-node operating model. No QDevice is planned.
```

**mgmt-vm — monthly non-security packages / deliberate reboot (control node):**
```bash
sudo apt update && sudo apt full-upgrade                 # reboot if it asks (ends any live SSH/agent session)
sudo systemctl start homelab-maintenance.service         # refresh Glance immediately if not rebooting yet
# stuck dpkg lock (D-state unattended-upgr = unkillable) → reboot the VM:
#   sudo systemctl stop apt-daily.timer apt-daily-upgrade.timer apt-daily.service apt-daily-upgrade.service
#   last resort: from apophis -> qm reset 100
```

**Docker OS-VMs (118, 125) — monthly non-security packages, one at a time:**
```bash
ssh simon@YOUR_VAULTWARDEN_IP 'sudo apt update && sudo apt full-upgrade -y && sudo systemctl reboot'   # 118
ssh simon@YOUR_JELLYSEERR_IP  'sudo apt update && sudo apt full-upgrade -y && sudo systemctl reboot'   # 125
ssh simon@YOUR_JELLYSEERR_IP  'sudo docker ps; sudo docker exec gluetun wget -qO- https://api.ipify.org'  # egress != home WAN
```

The maintenance collector runs three minutes after boot. If an OS VM does not need a reboot, refresh
its dashboard state immediately with `sudo systemctl start homelab-maintenance.service`.

**HAOS (200):** HA UI → partial backup (ADR-012) → Settings → Updates.

For an approved VM restart, if `qm reboot 200` times out, invoke HA's
`hassio.host_shutdown` action from an authenticated operator session. Wait for `qm status 200`
to report `stopped`, then run `qm start 200` on Apophis. Verify HA readiness, its existing Core
version, and authenticated monitoring after startup. This graceful shutdown/start path was
verified during the [2026-11-06 maintenance window](maintenance-2026-11-06.md); retain a fresh
native partial backup before the window.

**Docker images (pinned):** Renovate proposes tag/digest changes against the committed
`all.yml.example`; review the upstream release notes, copy the accepted value into the gitignored
live `all.yml`, and re-run the owning provision play. Renovate never automerges or deploys. The
repository-side `renovate.json` is ready; proposal PRs begin only after the Renovate GitHub App is
enabled for this repository.

### Locally packaged system bubblewrap

VM 100 uses the reviewed local `bubblewrap` 0.13.1 security package described in the
[November security remediation record](security-remediation-2026-11-15.md). The separate managed
relay runtime remains independently pinned. Do not assume unattended upgrades maintain this local
package: its version outranks Noble's 0.9.0 vendor packages, including future backports.

At every monthly maintenance window, check upstream bubblewrap advisories/releases and Ubuntu's
bubblewrap CVE status against the installed system and managed-runtime versions. Record the review
and either build/review a fixed local artifact or transition to a verified vendor backport. Review
musl/libcap advisories for the static artifact as well. A vendor transition must demonstrate that its
patches cover the tracked CVEs, retain a rollback checkpoint, and explicitly select the reviewed
version through the package manager (a lower version requires `--allow-downgrades`). Verify the
installed hash/package, root ownership, non-setuid mode, normal user namespace behavior, existing
AppArmor profiles and unchanged sysctls before declaring the transition complete. Never weaken
sandbox policy to make a package test pass.

### Package-cache cleanup on ZFS hosts

To review cached package downloads, use `du -sh /var/cache/apt/archives` and
`apt-get --simulate clean`. After operator approval, `apt-get clean` removes cached downloads
while preserving installed packages. Compare `zpool list` and
`zfs list -o name,used,referenced,usedbysnapshots` before and after cleanup: retained maintenance
snapshots can keep the removed cache blocks allocated. Report cache bytes removed separately
from physical pool space reclaimed. Snapshot retirement needs its own exact-scope approval;
preserve existing rollback and replication checkpoints during a cache-only cleanup.

### Docker VM image cleanup

After application updates, review `sudo docker system df`, `sudo docker image ls --no-trunc`,
and `df -h /` inside the Docker VM. Old tagged images remain on disk after container replacement;
with Docker's containerd image store, their data can live under `/var/lib/containerd` rather than
`/var/lib/docker`.

Before deletion, obtain operator approval for an exact image list. Compare candidate image IDs
with `sudo docker inspect --format '{{.Image}}' $(sudo docker ps -aq)` so stopped containers are
also protected. Keep images needed for the agreed rollback, then remove only approved unused IDs
with `sudo docker image rm <IMAGE_ID> ...`, without force. Preserve application bind mounts,
volumes, and Proxmox snapshots; avoid a broad system prune.

Check free space, container health, and application HTTP endpoints afterward. Wait for the next
Prometheus scrape/rule evaluation and confirm `NodeFilesystemSpaceLow` clears in both Prometheus
and Alertmanager. Review image retention during each deliberate application-update window.

### Maintenance visibility — deploy or refresh

The collector is read-only. It can count packages and compare kernels but cannot upgrade or reboot:

```bash
cd ~/homelab/ansible
ansible-playbook playbooks/provision-maintenance-monitoring.yml --ask-become-pass  # PVE + Ubuntu VMs + monthly reminder
ansible-playbook playbooks/provision-monitoring.yml              # scrape Ubuntu VMs + load alert rules
ansible-playbook playbooks/provision-glance.yml --limit oneill   # render Maintenance State
```

The become prompt is for the local `simon` account on mgmt-vm. The playbook never patches or reboots;
its monthly timer only sends the operator reminder.

On PVE, `/var/run/reboot-required` is often absent after a kernel upgrade. The collector therefore
uses the same reliable rule as `update-pve-host.yml`: **running kernel != newest installed `-pve`
kernel** means a reboot is required. This is only a status signal. `update-pve-host.yml` still does
not reboot unless `-e do_reboot=true` is explicitly supplied, and apophis reboot remains an
out-of-band operation per the danger box above.

Useful checks:

```bash
systemctl start homelab-maintenance.service
cat /var/lib/prometheus/node-exporter/homelab_maintenance.prom
systemctl list-timers homelab-maintenance-reminder.timer  # on mgmt-vm; confirm next monthly reminder
curl -s 'http://YOUR_MONITORING_IP:9090/api/v1/query?query=homelab_reboot_required'
```

If `MaintenanceAuditStale` fires despite a successful collector run, compare the audit timestamp
with the host's current clock and boot journal before treating it as a failed service:

```bash
timedatectl show -p NTPSynchronized -p TimeUSec
journalctl -b -u chrony -u homelab-maintenance.service --no-pager
systemctl list-timers --all homelab-maintenance.timer
grep '^homelab_maintenance_last_check_timestamp_seconds' /var/lib/prometheus/node-exporter/homelab_maintenance.prom
```

On 2026-12-23, Carter's boot clock was in April when the collector completed. Chrony subsequently
stepped the clock forward to December, leaving a successful audit with a stale timestamp until
the next daily run. Once time synchronization is confirmed, run
`systemctl start homelab-maintenance.service` and verify its successful exit, a current audit
timestamp, and alert clearance in Prometheus and Alertmanager after their next scrape/evaluation.
Check `hwclock --show --utc` against the synchronized system clock; investigate RTC persistence
if incorrect boot time recurs. Refreshing the audit does not upgrade packages or reboot the host.

---

## Backups (PBS + Home Assistant) — ADR-012

**oneill is the backup hub.** Two layers, local cross-host (cloud off-site deferred).

### PBS — whole VM/CT images
- **PBS** runs as unprivileged CT **112** on oneill (`YOUR_PBS_IP`), datastore `main` on a
  bind-mounted ZFS dataset `rpool/data/pbs-datastore` (quota 150 G). UI: `https://YOUR_PBS_IP:8007`.
  Provisioned by `provision-pbs.yml` (`--limit oneill`).
- **apophis → PBS wiring** (one-time, done live; recorded here for rebuild):
  - PBS API token `root@pam!apophis` with role **DatastorePowerUser** on `/datastore/main`
    (backup + prune for retention) — `proxmox-backup-manager user generate-token` + `acl update`
    inside CT 112.
  - apophis storage `pbs-oneill` added with that token + the datastore **fingerprint**
    (`proxmox-backup-manager cert info` on PBS).
- **Scheduled cluster job:** **VM 100 (mgmt-vm) + VM 118 (vaultwarden) + VM 127 (Actual)** →
  `pbs-oneill`, daily **02:30**, snapshot mode, retention **keep-daily 7 / keep-weekly 4**.
  `provision-actual.yml` idempotently enrols VM 127 and takes its first image immediately.
  A cluster backup job follows each selected VM to its current node; a separate Carter schedule is
  unnecessary. Stateful Minecraft CT 129 has a separate Carter-owned daily **stop-mode** job with
  the same retention. Other CTs are excluded because they rebuild from playbooks; HA uses the native
  partial below. These four images contain state that Ansible cannot reproduce.
- **GC:** datastore `main` runs garbage collection daily.
- **Encryption (2026-06-17, ADR-012):** client-side encryption is **on** (`pvesm set pbs-oneill
  --encryption-key autogen`) — backups are encrypted before leaving apophis. The key lives at
  `/etc/pve/priv/storage/pbs-oneill.enc` (a credential — **never** committed) and a copy + its
  fingerprint are in **Google Password Manager**. **DR:** to restore on replacement hardware you
  must first put that key file back at `/etc/pve/priv/storage/pbs-oneill.enc` — no key, no restore.
  The pre-encryption `…T16:30:03Z` snapshot remains unencrypted as a fallback.

#### Restore a guest from PBS
```bash
ssh root@YOUR_PROXMOX_IP "pvesm list pbs-oneill"                                            # list points
ssh root@YOUR_PROXMOX_IP "qmrestore pbs-oneill:backup/vm/118/<ISO-timestamp> <newvmid>"     # Vaultwarden
ssh root@YOUR_CARTER_IP "qmrestore pbs-oneill:backup/vm/127/<ISO-timestamp> <newvmid>"       # Actual Budget
ssh root@YOUR_CARTER_IP "pct restore <newvmid> pbs-oneill:backup/ct/129/<ISO-timestamp>"       # Minecraft
# Other CTs are reprovisioned from Ansible rather than restored from PBS.
```

### Home Assistant — native partial backup (primary for HA)
- HA protects itself via a **scheduled partial backup** (Settings → System → Backups). Written
  to the **Samba/CIFS share on oneill** (CT 113, `//YOUR_HA_BACKUP_SHARE_IP/ha-backups`, user
  `habackup`) added in HAOS as network storage. Portable — restores onto any HAOS.
- **Backup location must be the share**, not just "this device" — confirm the automatic backup
  writes to oneill (files land in CT 113 `/srv/ha-backups`), otherwise it only stays local.
- **Failed or missed backup:** inspect `event.backup_automatic_backup` (`event_type` and
  `failed_reason`) alongside `sensor.backup_last_attempted_automatic_backup` and
  `sensor.backup_last_successful_automatic_backup`. An attempted time is not a successful result.
  After the destination recovers, use **Create automatic backup** (`backup.create_automatic`) to
  retry with the existing selection, encryption and destination. Verify HA reports completion,
  then independently confirm the new archive's date/size and readable `backup.json` metadata on
  the Oneill share. Refresh inventory using `systemctl start backup-freshness.service` on Oneill.
  Do not change the destination or disable encryption merely to make a failing job appear green.
- **Alerting:** the [backup-specific monitoring signals](../components/monitoring.md#backup-failure-and-missing-data-signals)
  catch an unsuccessful attempt after a ten-minute grace plus two-minute hold, missing HA result
  timestamps, missing native HA archives even when PBS data exists, and a missing/stalled inventory
  collector. The 36-hour freshness budget plus 30-minute hold remains a separate safety net.
  While Oneill is down these Prometheus rules cannot run; the Apophis notifier is the independent
  hub-outage alarm. Once the hub returns, alert hold periods start again, so inspect missed jobs
  immediately rather than waiting for the freshness alarm. HA's own failure event currently has
  no separate direct push automation; the fast attempt check and independent host alarm cover
  these two paths without copying HA credentials or restarting the appliance.
- **Regression checks** (from `homelab/`): `python3 tests/test-ha-backup-monitoring.py`,
  `bash tests/test-backup-freshness.sh`, and
  `promtool test rules tests/fixtures/ha-backup-alerts.yml`.
- **Selection (keep current as you add apps):** HA config + the **stateful add-ons** —
  Zigbee2MQTT (critical: avoids re-pairing), Mosquitto, Cloudflared, etc. **media excluded**;
  recorder DB kept small via `recorder` `purge_keep_days` (~10–14). ⚠️ **When you add a new
  stateful add-on, add it to the partial-backup selection** — it isn't picked up automatically.
- **Status (2026-06-17):** automatic partial backup **confirmed landing** on the share (CT 113,
  recurring, ~131 MB). Scope verified from `backup.json`: HA core + Zigbee2MQTT + Mosquitto +
  Cloudflared, compressed, no media. The mgmt-vm `vzdump-qemu-100` interim images on apophis `local`
  were **deleted** (PBS covers mgmt-vm off-box). **`vzdump-qemu-200` (HA) retired 2026-06-18** — the
  partial backup was proven restorable end-to-end (see Restore drills below), so the whole-VM
  fallback is no longer needed. No `vzdump-qemu` images remain on apophis `local`.
- **⚠️ Encryption key:** HAOS backups are **encrypted** (`"protected": true` in `backup.json`). The
  key (HAOS → Settings → System → Backups → ⋮ → "Show encryption key") **must be stored off-box** —
  losing it makes every encrypted backup unrestorable. It's a **Tier 2 anchor (ADR-018)** — it stays
  in Keychain/Google Password Manager, deliberately **outside** Vaultwarden so recovery is non-circular
  (Vaultwarden may itself be down). Vaultwarden is now live (VM 118, Phase 5) but Tier 2 secrets do not move into it.

### Recovery model — what recovers what (avoid doubling up)

Principle: **back up what code can't recreate.** Most services rebuild from git, so they
don't need image backups — only genuinely stateful or hand-built things do.

| Layer | Recreates | Lives |
|---|---|---|
| Ansible playbooks | **the LXCs end-to-end** — `pct create` + config (Tailscale, Technitium, PBS, share) | git (public) |
| Private repo (ADR-007) | real inventory/group_vars/host_vars, `.claude` | git (private) |
| PBS images | **mgmt-vm** + **vaultwarden VM 118** + **Actual VM 127** + **Minecraft CT 129** (stateful world) | oneill |
| HA native partial | HA config + Zigbee2MQTT + add-ons (restore onto a fresh HAOS) | oneill share |
| Terraform (ADR-008) | **planned** — declarative VM/LXC definitions; not yet imported (empty scaffold) | git (public) |

**Reality check (2026-08-28):** Terraform manages nothing yet (no state). LXCs are created and
configured by their Ansible playbooks today. Most CTs deliberately remain outside PBS because the
playbooks rebuild them. **mgmt-vm, the HA VM, Vaultwarden (VM 118), Actual (VM 127), and Minecraft
(CT 129) are the stateful exceptions:** mgmt-vm relies on its PBS image; HA
relies on manually creating a HAOS VM then restoring the native partial; Vaultwarden's playbook
rebuilds the VM+container but its vault data comes from the PBS image (or carter replica); Actual's
playbook rebuilds the VM+container but its finance data comes from PBS or the portable ZIP; Minecraft's
playbook rebuilds the service but its family world comes from PBS. VM 118's PBS restore path is
**proven ✅ 2026-06-26**, VM 127's is **proven ✅ 2026-07-15**, and CT 129's is
**proven ✅ 2026-08-28** (see Restore drills table). The playbook rebuild path is unproven
until the **CT 111 reprovision drill** (pending) actually runs it.

**Restore by scenario:**
- **A guest is lost/corrupted:** reproducible service → re-run its playbook; mgmt-vm (or any
  quick full restore) → `qmrestore` / `pct restore` from `pbs-oneill`; HA → restore its
  partial backup from the share onto HAOS.
- **oneill (backup hub + simple services) dies:** production is unaffected if apophis is up
  (oneill holds Technitium, PBS, the HA share, and monitoring — all rebuildable from code).
  Rebuild: fresh PVE + ZFS → **switch to the PVE no-subscription repo** (a fresh PVE 9 ships
  the enterprise repos, which 401 without a subscription and break `apt`; disable
  `pve-enterprise`/`ceph` `.sources` and add a `pve-no-subscription.sources`) → `ssh-copy-id`
  → re-run `install-node-exporter.yml`, `provision-technitium.yml`, `provision-pbs.yml`,
  `provision-ha-backup-share.yml`, `provision-monitoring.yml`. **The backup data on oneill is a
  single copy** — protected only once the off-site sync exists; an oneill SSD failure today
  loses restore history, not production.
- **apophis dies:** its guests' images are safe on oneill → restore to replacement hardware.
- **Both / site disaster:** infra rebuilds from git (Terraform + Ansible + private repo); VM
  *data* is lost until the off-site copy exists — the deferred-off-site gap.

**Backing up the hub itself:** don't copy oneill's backups to apophis (circular, same-site).
The backups are protected by the **off-site copy** (ADR-012 deferred leg — encrypted sync of
both datasets to cloud). That, not a second local copy, is "backing up oneill."

### Restore drills (a backup you haven't restored is a hypothesis)

Safe pattern for the mgmt-vm PBS restore (mgmt-vm is the box you're on — **never** boot a clone
with networking, or it fights the live VM for its IP):

```bash
# on apophis. 199 = throwaway VMID; --unique regenerates the MAC.
qmrestore pbs-oneill:backup/vm/100/<UTC-timestamp> 199 --unique 1 --storage local-lvm
qm set 199 --delete net0          # strip NIC so it can't conflict with live mgmt-vm
qm start 199
qm agent 199 ping                 # agent up ⇒ the clone booted to a working OS
qm guest exec 199 -- /bin/ls /home/simon/homelab/ansible/inventory/group_vars/   # real config present?
qm stop 199 && qm destroy 199 --purge
```

**Historical HA native partial restore record.** The 2026-06-18 drill proved that an encrypted
native backup could restore Home Assistant configuration and the Zigbee2MQTT pairing database to a
throwaway HAOS VM without connecting the coordinator. Its former command sequence is intentionally
not retained as a current runbook: it predated ADR-026, allowed broad Test-to-External access, used
an unauthenticated temporary HTTP server, and did not establish the current exact-guest pre-restore
deny evidence. Do not repeat that procedure.

The next recovery-replica drill requires its own reviewed, attended runbook. Before the encrypted
backup is uploaded or the restored appliance can boot, prove the exact disposable guest is denied
access to production subnets, MQTT, coordinators, discovery, vendor clouds, notifications, tunnels,
and External. Transfer the backup only through an authenticated, narrowly bound path; never attach
a production coordinator or reuse the persistent synthetic VM. Preserve the historical result below
as recovery evidence, not implementation authority.

| Date | Backup tier | Result |
|------|-------------|--------|
| 2026-06-17 | PBS mgmt-vm (VM 100) | ✅ PASS — restored 24 s, booted, `group_vars/all.yml` + git repo present |
| 2026-06-18 | HA native partial → fresh HAOS (isolated Test VLAN) | ✅ PASS — encrypted backup restored into HAOS 17.3, config/entities + **Zigbee device DB** present. Held `vzdump-qemu-200` retired. |
| 2026-06-25 | **VM 200 `pvesr` failover (apophis→carter)** | ✅ PASS — disabled job 200-0, `zfs clone` of the latest `__replicate__` snapshot → **no-network** test VM 299 on carter; HAOS **booted off the replicated copy** (~1 GB read / 119 MB written, CPU climbing). Procedure validated (clone→create→start). Live HA untouched; clones+VM destroyed; replication re-enabled + re-synced OK. *Bootability proven non-destructively; full app-on-network is the real failover's job (uses VM 200's own config/IP).* |
| 2026-06-26 | **PBS image of VM 118 (Vaultwarden)** | ✅ PASS — `qmrestore` of the 02:01Z image → throwaway VM 119 (NIC stripped, never on the tailnet), restored in 11 s. Guest agent up; `/opt/vaultwarden/data/db.sqlite3` present (272 KB, non-zero) + `rsa_key.pem` intact. 119 destroyed; live 118 untouched. **Vault recovery is now proven, not a hypothesis.** |
| 2026-07-15 | **Encrypted PBS image of VM 127 (Actual Budget)** | ✅ PASS — restored the data-bearing 05:22Z image to throwaway VM 197 on Carter, removed its NIC before boot, and verified the account database, non-empty budget files, and Compose definition. RTO 155 s. VM 197 destroyed; live VM 127 remained running. **Finance-state recovery is proven.** |
| 2026-07-23 | **Encrypted PBS image of VM 100 (mgmt-vm)** | ✅ PASS — restored the newest known-good `2026-07-21T16:30:01Z` image to protected VM 198 on Carter in 49 s, removed every NIC before first boot, and verified guest boot, readable filesystems, clean normal Git history, and required local-only Ansible inventory. A zero-valued Codex checkpoint ref was isolated from normal Git refs. VM 198 was retained running and isolated through recovery, then destroyed with its disks after final acceptance checks passed. |
| 2026-08-28 | **Encrypted stop-mode PBS image of CT 129 (Minecraft Bedrock)** | ✅ PASS — restored to throwaway CT 130 on Carter with no NIC and `onboot=0`; verified the pinned binary, world data, two allow-list entries, Bedrock service, and health endpoint. RTO 150 s. CT 130 and its disk were destroyed; live CT 129 remained running and untouched. |
| _pending_ | CT 111 / CT 117 Ansible reprovision | untested — records the real RTO |
| _pending_ | CT 123 (Sonarr) Ansible reprovision | untested — simplest Phase 7 drill (no VPN credential dep); re-add qBit + root folder, verify hardlink import |
| _pending_ | CT 124 (Radarr) Ansible reprovision | untested — same drill path as Sonarr |
| _pending_ | VM 125 (Seerr + Prowlarr + ByParr) Ansible reprovision | untested — needs `prowlarr_vpn_wg_config` in `all.yml`; verify Prowlarr egress = ProtonVPN after rebuild |

### Home Assistant synthetic VM

This is the persistent automation-development environment from ADR-026, not the disposable native
backup restore drill above. It uses fresh HAOS plus the private repository's Git-owned mock package;
do not restore a production backup into it.

1. Commission a dedicated UniFi network and attach it to the existing named Test zone. The
   2026-08-25 read-only preflight found that zone empty and its predefined Test→External and
   Test→Gateway actions permissive. Add higher-priority rules that:

   - allow only the minimum gateway DHCP, DNS and NTP services actually selected for the guest;
   - block all remaining Test→Gateway and Test→External traffic;
   - retain Test→every internal/production zone blocks, including MQTT, coordinators and multicast
     discovery; and
   - allow one named commissioning source to Test TCP 8123 with stateful return traffic, while all
     other ingress stays blocked.

   Do not enable mDNS reflection or attach an SSID. In gitignored
   `ansible/inventory/group_vars/all.yml`, set the actual Test VLAN tag while leaving
   `ha_synthetic_activation: staged`. Before allocation, export the effective network, zone, rule
   order and negative canary results to a local evidence file and calculate its SHA-256. The
   Proxmox host downloads the pinned HAOS image; guest bootstrap is not authority for a general
   internet path.
2. **Deploy the qemu/201 expected-off rules before allocation** so its normal stopped state does not
   create a false GuestDown incident or clutter the workload table:

   ```bash
   cd /home/simon/homelab/ansible
   ansible-playbook playbooks/deploy-monitoring-rules.yml
   ansible-playbook playbooks/provision-glance.yml --limit oneill
   ```

3. Generate a new mode-0600 allocation approval from the current preflight evidence. The helper
   binds VMID, image digest, storage and actual VLAN, expires it after 15 minutes, and refuses to
   overwrite an old approval. Then stage the stopped guest:

   ```bash
   cd /home/simon/homelab/ansible
   ../scripts/new-ha-synthetic-approval.sh allocate YOUR_TEST_VLAN_TAG \
     YOUR_LOCAL_PREFLIGHT_EVIDENCE_FILE YOUR_LOCAL_ALLOCATION_APPROVAL_JSON
   ansible-playbook playbooks/provision-ha-synthetic.yml --limit carter
   ```

   The playbook must report VM 201 stopped. It fails if the VMID is foreign, Carter recovery guests
   conflict, capacity is below the guardrail, the pinned image fails verification, or a backup or
   replication job would capture the VM.
4. Review the stopped VM's generated NIC/MAC and repeat the rule-order/canary review for its exact
   reservation while guest egress remains deny-all. Capture that result in a separate evidence
   file, generate a distinct `start` approval, set `ha_synthetic_activation: start`, and run the
   playbook within the approval's 15-minute lifetime. Allocation and start approvals cannot be the
   same file and neither is a standing grant.

   ```bash
   cd /home/simon/homelab/ansible
   ../scripts/new-ha-synthetic-approval.sh start YOUR_TEST_VLAN_TAG \
     YOUR_LOCAL_START_EVIDENCE_FILE YOUR_LOCAL_START_APPROVAL_JSON
   ansible-playbook playbooks/provision-ha-synthetic.yml --limit carter \
     -e ha_synthetic_activation=start
   ```
5. Before onboarding or loading the Git fixture, run active deny tests from the exact VM 201 guest
   for every production subnet and named endpoint class above. Correlate the attempts with firewall
   logs. Also prove only the intended operator-to-test-HA TCP 8123 path.
   Stop the VM immediately if guest-specific DHCP, identity, or firewall behavior differs from the
   reviewed canary.
6. If fresh HAOS needs Core or add-on artifacts, open a separately attended, time-bounded update
   window only after the exact-guest deny proof, with no production credentials or integrations
   present. Record destinations, close the window, and repeat the external deny test before loading
   the fixture. Then onboard with test-only credentials and load only the private repository's
   synthetic package.
   Do not add production integrations, MQTT, Zigbee/Thread radios, mobile-app notifications,
   Cloudflare, backup storage, or vendor accounts.

   The approved HA-15 administrative MCP exception uses stable HA-MCP 8.3.0. Before installation,
   create a named HA backup. Temporarily allow only the exact guest to its selected public DNS on
   TCP/UDP 53, the HAOS NetworkManager connectivity check on TCP 80, and artifact retrieval on TCP
   443. Install from the reviewed upstream repository, then configure:

   - boot with HAOS and watchdog enabled, while the VM itself remains `onboot=0`;
   - secret redaction and automatic per-edit backups enabled;
   - mandatory and strict best-practice gating enabled;
   - snapshot deletion disabled;
   - raw-YAML, filesystem and custom-tool beta tools disabled; and
   - one exact management source to the guest on TCP 9583, above inter-zone denies.

   Store the generated capability URL only in the management client's mode-0600 global MCP
   configuration, with client write-tool approvals enabled. Never record it in Git, inventory,
   screenshots or evidence. Restart the client session after adding the server so its tool catalogue
   reloads. Then close all temporary DNS/HTTP/HTTPS egress, prove those probes fail from the exact
   guest, and prove TCP 9583 still works only from the management source. Runtime MCP edits are drift
   until exported, reviewed and reproduced by the private renderer and tests. The kill switch is to
   stop/uninstall HA-MCP, remove the TCP 9583 rule and remove the client entry.
7. Keep `onboot=0`. Stop VM 201 before starting VM 128, recovering VM 200 onto Carter, or doing
   Carter recovery/maintenance. The VM has no PBS or replication lifecycle; rebuild it from the
   pinned HAOS image and Git-owned fixture if lost.
8. At the end of commissioning or a test session, return the appliance to its healthy cold state:

   ```bash
   ssh root@YOUR_CARTER_IP 'qm shutdown 201 --timeout 120; qm status 201'
   # expect: status: stopped
   ```

   Record the runtime HAOS, Core and Supervisor versions, the fixture commit, validation result,
   host/ZFS/replication health, and observed rebuild or test duration without recording addresses or
   credentials.

> **Timezone note:** apophis runs **AEST (UTC+10)**. Backup-job schedules (e.g. `02:30`) are
> local; PBS snapshot names are **UTC** (`…T16:30:03Z` = 02:30 AEST). Don't mistake the offset
> for a missing run.

---

## Power-loss & autostart resilience (ADR-009)

This lab uses **manual failover, not the Proxmox HA manager** (ADR-009 — automatic HA is unsafe on a
single-network-path lab). So a host's own auto-recovery after a reboot/power event is what keeps
services up. Two independent things must both be true: the **host powers itself back on**, and its
**default service tier starts automatically without exceeding the host's capacity**.

### A. Per-host: power on after AC loss

After a power blip, a host only comes back if its firmware is set to power on. How to check/set it:

- **apophis (ThinkCentre M720q) / carter (ThinkStation P330 Tiny) — REMOTE, no console needed.** Recent kernels expose the
  Lenovo BIOS via the `thinklmi` driver, so set it over SSH (no BIOS password is set here):
  ```bash
  base="/sys/class/firmware-attributes/thinklmi/attributes/After Power Loss"
  cat "$base/current_value"                  # Power On / Power Off / Last State
  printf "Power On" > "$base/current_value"   # set it; applies on the next power event
  ```
  (If an Admin BIOS password is ever enabled — `.../authentication/Admin/is_enabled` = 1 — write it
  to `.../authentication/Admin/current_password` first.) **apophis set to "Power On" 2026-06-22;
  carter verified "Power On" 2026-07-14.**
- **oneill (KAMRUI Essenx E2 N150, AMI Aptio BIOS) — NO remote interface** (`/sys/class/firmware-attributes/`
  absent). ✅ **FIXED 2026-06-22.** Root cause: BIOS **"State After G3" = S5** (stay off after power
  loss); changed to **S0** (power on) — confirmed self-boots on AC restore. On this board the setting
  is under **"State After G3" (S0/S5)**, *not* "Restore AC Power Loss"; if you're back in this BIOS,
  also check **Deep Sleep/ErP = Disabled**. Entry key: Del (try F2/Esc). No remote/SSH path for it.
- **UPS:** confirm the UPS also feeds the **network device** (gateway/switch) — else a blip still
  causes the common-mode outage ADR-009 warns about.

#### Oneill firmware baseline (2026-07-14)

The purchase record identifies Oneill as a **KAMRUI Essenx E2**, Twin Lake-N N150, 16 GB DDR4 and
512 GB M.2 SSD; that configuration also matches
[KAMRUI's E2 product page](https://kamrui.com/products/kamrui-essenx-basic-e2). Its SMBIOS identity
fields all contain `Default string`, so Linux alone cannot identify its manufacturer, product, SKU,
family, or baseboard. The installed AMI BIOS is **`TWL_P0_AK_10_0108_AMI.15W` (2025-01-17)**,
revision 5.27. It runs PVE 9.2.4 and kernel
`7.0.14-4-pve` in UEFI mode. Secure Boot is disabled and the platform is in Setup Mode (no enrolled
platform key); this is recorded state, not a reason to enable Secure Boot during routine maintenance.

| Setting / capability | Verified value |
|---|---|
| Boot mode | UEFI; ZFS root |
| Secure Boot | Disabled; platform in Setup Mode |
| CPU virtualization | VT-x exposed |
| Firmware settings from Linux | None (`/sys/class/firmware-attributes/` absent) |
| State After G3 | S0 / power on; set and AC-restore tested 2026-06-22 |
| Active watchdog | Software Watchdog (`softdog`), 10-second timeout, `nowayout=0` |
| Chipset watchdog candidate | Alder Lake-N PCH; `iTCO_wdt` module available but untested/not loaded |
| Wired NIC wake | Supported, but disabled (`Wake-on: d`) |

**Do not flash Oneill from a BIOS image inferred from the BIOS version string.** The purchase record
establishes the E2/N150 model, but the blank SMBIOS still prevents the machine from validating an
image itself. Before any update, obtain an image and checksum from KAMRUI support with explicit
confirmation that it applies to the Essenx E2 N150 and current `TWL_P0_AK` firmware family. The
2025 BIOS date creates no immediate update pressure in the absence of a model-specific security
advisory or a firmware fault. Loading or testing `iTCO_wdt` is a separate controlled maintenance
task; module availability alone does not prove the watchdog is usable.

#### Apophis firmware baseline and update record (2026-07-20)

Apophis is a **ThinkCentre M720q**, type 10T8, with an i7-8700T. Its pre-update BIOS was
**`M1UKT6AA` (2022-04-21)**. It uses the same Lenovo `M1U` firmware family and model-compatible
`M1UKT79A` bootable ISO recorded for Carter below.

**Update confirmed live 2026-07-20:** DMI reports BIOS **`M1UKT79A`**, release date
**`03/12/2026`**, and the expected ThinkCentre M720q product. After the update, `thinklmi` confirmed
the critical settings: UEFI Only, CSM and Secure Boot disabled, AHCI, VT-x and VT-d enabled, all CPU
cores/Turbo/EIST enabled, C-states enabled, TPM 2.0 enabled, After Power Loss = Power On, Wake on
LAN = Automatic, PXE enabled, M.2 first in the primary boot sequence, rollback allowed, and Windows
UEFI firmware updates enabled.

The operator then physically disconnected, moved, and reconnected Apophis; it powered on
unattended and returned to the healthy two-node cluster. This proves the AC-restore setting survived
the update. The update shutdown reached a clean `poweroff.target`; it was not an ordinary warm
reboot, so the controlled warm-reboot test remains pending. If that test still hangs on current
firmware, evaluate `reboot=cold,pci` separately rather than combining kernel and firmware changes.

#### Carter firmware baseline and update record (2026-07-14 to 2026-07-19)

Carter was previously documented as an M920q; DMI confirms it is a **ThinkStation P330 Tiny**, type
`30CE`, machine type/model `30CES0DW00`, with an i5-8500. It runs PVE 9.2.4 and kernel
`7.0.14-4-pve`. Its pre-update BIOS was **`M1UKT23A` (2018-12-05)**. Lenovo's model-compatible,
recommended release is [M1UKT79A (2026-03-30)](https://support.lenovo.com/ag/en/downloads/DS503907),
available as bootable ISO `m1uj979usa.iso`; use the checksum shown by Lenovo at download time.

**Update confirmed live 2026-07-19:** DMI reports BIOS **`M1UKT79A`**, release date
**`03/12/2026`**, and machine type/model **`30CES0DW00`**. The DMI firmware date precedes Lenovo's
public package date and is not a mismatch. This confirms the intended image is installed on the
correct model, but the version alone does not prove operational behavior. The operator confirmed on
2026-07-19 that the recorded settings survived the update. The controlled Carter warm-reboot test
passed during the [2026-10-09 maintenance window](maintenance-2026-10-09.md); Apophis remains pending.

Record these values again immediately before flashing and restore them if the update resets setup:

| Setting | Verified value |
|---|---|
| Boot mode / CSM | UEFI Only / Disabled |
| Secure Boot | Disabled |
| Primary boot sequence | M.2 Drive 1 first; Linux Boot Manager is current EFI entry |
| SATA | Controller enabled; AHCI |
| Intel Virtualization Technology / VT-d | Enabled / Enabled |
| Core multiprocessing / Turbo / EIST | Enabled / Enabled / Enabled |
| C-state support | C1/C3/C6/C7/C8 |
| Security chip | TPM 2.0 enabled; discrete TPM selected |
| After Power Loss | Power On |
| Wake on LAN / NIC wake | Automatic / magic-packet enabled |
| PXE | Option ROM plus IPv4/IPv6 stacks enabled; after local storage in primary sequence |
| OS Optimized Defaults | Enabled |
| BIOS rollback | Allowed |
| BIOS administrator password | Not enabled |
| Windows UEFI firmware updates | Enabled |

The active watchdog remains **Software Watchdog (`softdog`)**, timeout 10 seconds, `nowayout=0`;
there is no proven hardware-backed watchdog. Do not load or experiment with `iTCO_wdt` during the
firmware window. The upgrade from 23A to 79A is strongly justified: Lenovo's cumulative changelog
includes security fixes, CPU microcode, NVMe detection/support, POST-hang fixes, and BIOS-update
reliability changes. Before taking either cluster node down, confirm SSH access to the survivor and
keep `pvecm expected 1` available as a recovery-only step. Update one Lenovo per maintenance window
with a local display and power control available.

### B. Apophis 16 GB capacity gate

The 2026-07-22 RAM failure made the old "all Apophis guests autostart" policy unsafe. Accepted
default tiers are:

| Node | `onboot=1` | Deliberately cold / `onboot=0` |
|---|---|---|
| Apophis | VM 100, CT 110 | VM 125; CTs 120, 121, 123, 124 |
| Carter | VMs 118, 127, 200; CT 117 | VM 128 |
| oneill | CTs 111–116, 126 | none |

After any Apophis boot, check `free -h` before starting media. Maintain at least **3 GiB
`MemAvailable`** through a representative workload. Start only one media guest at a time; a quiet
snapshot is not proof that the next service fits. Sustained availability below the guardrail,
memory PSI, guest swap pressure, or any OOM event fails the 16 GB trial.

The optional full-media proposal is not accepted runtime state: it requires validating VM 100 at
6 GB, moving VM 125 to Carter, then staging CTs 120/121/123/124. Until that work is separately
approved and tested, their autostart remains off.

### One-at-a-time hardware confidence tests

These are maintenance tests, not monitoring jobs. Run only one host test at a time, with local
power/console access, current backups, the other cluster node healthy, and both DNS resolvers
proven. Do not combine a memory test, disk test, firmware change, and reboot into one window:
separating them preserves the diagnostic signal.

**Carter and Oneill disk self-tests:**

1. Reconfirm the device path immediately before each test with `smartctl --scan-open`. The
   2026-07-24 paths were `/dev/nvme0` on Carter and `/dev/sda` on Oneill; do not rely on those paths
   after hardware or reinstall changes.
2. Start a short test with `smartctl -t short <device>`, wait the duration printed by smartctl, then
   record `smartctl -l selftest -l error -H -A <device>`.
3. If the short test passes and ZFS remains clean, schedule the extended test in a later quiet
   window with `smartctl -t long <device>`. Do not reboot, scrub, trim, or start another self-test
   while it runs. Record the final self-test log and `zpool status -v`.
4. Any failed/interrupted test, new media/error count, or ZFS counter increase ends the test plan
   and enters the failure-response procedure above.

**Carter memory:** boot MemTest86 from trusted removable media and complete at least two full
passes across both installed DIMMs. Carter has mixed SK Hynix 2667 MT/s and Samsung 2400 MT/s
modules operating at 2400 MT/s; that is context, not a failure. A single error fails the test.
Photograph or transcribe the final result and module layout before returning Carter to service.

**Lenovo warm reboots:** validate Carter first in its own window. Confirm independent SSH access to
Apophis, backups, replication state, and cluster health; then perform one normal Carter reboot and
verify the new boot, quorum, guests, ZFS, monitoring, and replication. Validate Apophis in a later
window with Carter healthy, VM 100 access replaced by the independent operator path, and local
power control available. If Apophis again reaches `reboot.target` without starting a new boot,
preserve the surviving journal and evaluate `reboot=cold,pci` as a separate change. Never lower
expected votes during an uncertain network partition and never reboot both cluster nodes together.

### C. Per-guest: autostart + ordering

Check every guest auto-starts and in a sane order (DNS first → dependencies → HA VM). Audit current
state per host:

```bash
# VMs
for v in $(qm list | awk 'NR>1{print $1}'); do echo "VM $v:"; qm config $v | grep -E 'onboot|startup' || echo '  (no onboot/startup → defaults: onboot off)'; done
# CTs
for c in $(pct list | awk 'NR>1{print $1}'); do echo "CT $c:"; pct config $c | grep -E 'onboot|startup' || echo '  (no onboot/startup)'; done
```

Set autostart + ordering (lower `order` starts first; `up=` is a post-start delay in seconds):

```bash
qm set <vmid> --onboot 1 --startup order=3,up=30      # e.g. HA VM: later, after DNS
pct set <ctid> --onboot 1 --startup order=1,up=10      # e.g. Technitium: first
```

Suggested order: Technitium/DNS = 1 → Tailscale/PBS/monitoring = 2 → Home Assistant VM = 3. Do not
turn `onboot` back on for an excluded capacity-tier guest merely to restore the numeric order.

### D. Verify (don't assume)

- **Autostart only** (safe, no power risk): reboot a non-critical guest's host in a window, or
  `qm stop` then reboot the host, and confirm guests come up unattended in order.
- **Full power-loss test** (the real proof): in a maintenance window, physically cut power to one
  host (or its UPS outlet) and confirm it powers back on **and** its guests autostart. Do one host
  at a time; never two (quorum). Record the result + recovery time here.

### Power-continuity validation

The documents currently disagree on whether the installed rack is protected directly by a UPS or
only by the SigEnergy whole-home battery. Treat the power path as **unverified** until the physical
feeds are traced; firmware auto-power-on is not a substitute for graceful shutdown.

Before testing, record which source/outlet feeds Apophis, Carter, Oneill, the UniFi gateway, and
the switch. Identify the installed battery/UPS management interface, its observable state-of-charge
signal, and the mechanism—if any—that can request a clean Proxmox shutdown. Do not create an
automatic low-charge shutdown from a guessed Home Assistant entity or undocumented vendor API.

Run the validation with a person at the rack, no upgrade/scrub/SMART test active, current backups,
and a tested recovery path:

1. Prove transfer behavior with a controlled input-power interruption while watching all hosts and
   network equipment. Confirm the gateway and switch remain powered; record transfer time and any
   host reboot from `last -x`.
2. Restore input power and verify every `rpool` is ONLINE with zero error counters, cluster quorum
   is healthy, replication resumes, PBS is active, and the host-health collectors are fresh.
3. In a separate exercise, lower the battery only to the vendor-supported test threshold and prove
   the warning signal reaches the intended controller. Test the clean-shutdown command manually on
   **one host at a time** before enabling any automation.
4. Only after the signal and command are proven should a low-state-of-charge policy be designed.
   It must use a sustained threshold/hysteresis, shut down optional workloads first, preserve DNS
   and network longest, avoid two-node split-brain behavior, and require stable restored power
   before restart.
5. Record the installed topology, thresholds, timestamps, shutdown order, automatic-start result,
   and recovery time here. A failed transfer, an unexpected reboot, a missing network feed, or a
   dirty ZFS/kernel result fails the exercise and blocks automation.

The physical power interruption and battery rundown are intentionally operator-run. The repository
cannot safely complete them until the actual topology and management signal are confirmed.

---

## Host rebuild — ordered recipe

**What runs, in order, to bring a reinstalled PVE node fully back.** The node-specific sections
below ([apophis 4b](#phase-4b-rebuild-apophis-on-zfs-one-time--infra-designer-reviewed-2026-06-22),
[carter DR](#rebuild-carter-the-failover-target--dr-runbook)) carry the cluster-join detail and
lessons; this is the master checklist so nothing is silently skipped (the NIC-hardening + watchdog
are easy to forget — that's the whole point of `provision-host.yml`).

**Split: some steps can't be codified (they precede or wrap Ansible), the rest are one command.**

| # | Step | How | Codified? |
|---|------|-----|-----------|
| 1 | Install PVE from ISO → **ZFS (RAID0)**, set hostname + network | at the console | ✋ manual (ISO installer) |
| 2 | Re-add the mgmt-vm root SSH key | `ssh-keygen -R <ip>` then `ssh-copy-id root@<ip>` from mgmt-vm | ✋ manual (bootstrap trust) |
| 3 | **Base host config** — no-sub repos, key-only SSH, node_exporter, NIC-hardening, net-watchdog, Apophis-only Oneill notifier | `ansible-playbook playbooks/provision-host.yml --limit <node>` | ✅ `provision-host.yml` |
| 4 | `apt dist-upgrade` the host | `ansible-playbook playbooks/update-pve-host.yml --limit <node>` | ✅ `update-pve-host.yml` |
| 5 | **Cluster join** (apophis/carter only — oneill is standalone) | `pvecm add …` on the node's TTY — **mind the 2FA join blocker** | ✋ manual — see per-node section |
| 6 | Storage + replication (cluster nodes) | `pvesm set local-zfs --nodes …`; `pvesr create-local-job …` | ✋ manual — see per-node section |
| 7 | **Node-specific guests/services** (below) | per-node playbooks | ✅ playbooks (secrets prompted) |

**Step 7 — which service plays to run, by node** (each is idempotent; secrets are pasted from
Vaultwarden at the prompt where noted):

| Node | Run after base |
|------|----------------|
| **apophis** | `provision-tailscale.yml --limit apophis` · `provision-patching.yml` · media plays (`provision-jellyfin/qbittorrent/sonarr/radarr/jellyseerr.yml`); independent Oneill notifications already included in base |
| **carter** | `provision-technitium.yml --limit carter` (admin pw) · restore stateful VM 127 from PBS (or `provision-actual.yml` only for a clean deployment with no finance data) · `provision-patching.yml` |
| **oneill** | `provision-monitoring.yml` (Grafana pw) · `provision-tailscale.yml --limit oneill -e tailscale_ctid=126 …` (see [tailscale.md](../components/tailscale.md)) · `provision-technitium.yml --limit oneill` · `provision-pbs.yml` · `provision-ha-backup-share.yml` |

> **Note (cluster nodes):** most guest **config** returns automatically via cluster-shared
> `/etc/pve` on rejoin (users/2FA/ACLs/storage.cfg/VM configs) — the plays above rebuild the
> **node-local** bits (node_exporter, NIC/watchdog) and re-create guests that live only as code
> (Tailscale, Technitium). Imaged guests (VM 118 Vaultwarden) restore from PBS, not a play.

## Phase 4b: rebuild apophis on ZFS (one-time) — infra-designer-reviewed 2026-06-22

Goal: move apophis from LVM-thin to **ZFS-on-root** so it can host `pvesr`-replicated VMs for
manual failover (ADR-009). apophis hosts VM 100 (mgmt-vm, the Ansible/Claude host), VM 200 (HAOS),
CT 110 (Tailscale). Strategy: evacuate everything to **carter**, reinstall apophis on ZFS, rejoin,
migrate back, set up replication. HA stays up on carter throughout. **Do this in a maintenance
window**, one step at a time, honouring every VERIFY gate.

### Pre-flight gates (all must pass before the destructive step)
- **Migration method / CPU type.** Both VMs are `cpu: host`, which **blocks live migration**. Pick one:
  - *Live (zero-downtime move):* `qm set 100 --cpu x86-64-v2-AES` and `qm set 200 --cpu x86-64-v2-AES`, then **restart each VM** (stop/start, to apply), then live-migrate. Portable type is also correct cluster hygiene long-term. *(host is still fine for cold failover — only live migration needs this.)*
  - *Offline (simpler, brief downtime):* leave `cpu: host`, `qm shutdown`, then `qm migrate <id> carter --targetstorage local-zfs --with-local-disks`, then start on carter. ~2–3 min downtime per VM.
- **carter AC power-recovery** must be set to power-on (PLAN backlog) — carter is the *sole* host running production during the reinstall; if it loses power and stays off, both VMs are down with no path back.
- **PBS encryption key:** lives in cluster-shared `/etc/pve/priv/storage/` → carter retains a copy and it returns to apophis on rejoin, so the reinstall won't lose it. Still confirm an **off-box** copy exists (fingerprint `70:ed:…:79:81` in the password manager) as whole-cluster-loss insurance.
- **Fresh backups:** trigger a manual PBS backup of VM 100; confirm the latest HAOS native backup landed on CT 113 (<24h).
- **SSH trust:** cluster root keys return via shared `/etc/pve`; the **mgmt-vm's** root key is node-local → re-added in step 6 (`ssh-copy-id`). No need to hand-save it.

> **Key fact — `/etc/pve` is cluster-shared.** Reinstalling apophis wipes only its *node-local* state. On `pvecm add`, apophis pulls the cluster filesystem from carter, so **users, 2FA, ACLs, the monitoring PVE token, the PBS key, storage.cfg, and VM configs all return automatically.** Node-local things to redo: SSH host key, mgmt-vm's root authorized_key, no-sub apt repos, node_exporter.

### Sequence (VERIFY at each gate; rollback notes inline)
1. **Migrate VM 200 → carter** (`--targetstorage local-zfs`, with local disks). *Drive from the apophis GUI, not from inside mgmt-vm.* **VERIFY:** HA UI loads, Z2MQTT connected, Zigbee devices respond. *Rollback: migration is non-destructive — source stays until success; if it fails, 200 is still on apophis.*
2. **Migrate VM 100 → carter.** *Drive from a browser NOT inside mgmt-vm* (this session drops + reconnects; same IP via the UniFi MAC reservation). **VERIFY:** SSH to mgmt-vm works, `hostname`=mgmt-vm, git repo intact.
3. ~~**Rebuild Tailscale on oneill**~~ — **SKIPPED (2026-06-25): Tailscale stays on apophis** (decided; supersedes the earlier "→ oneill" intent). CT 110 was migrated carter→apophis during 4b instead. See execution notes below.
4. **Remove apophis from the cluster.** Power apophis off first, then on **carter**: `pvecm expected 1` (else carter, now 1/2, goes read-only) → `pvecm delnode apophis`. **VERIFY:** `pvecm status` on carter = Quorate, Expected 1; VMs 100+200 running on carter.
5. **Reinstall apophis** from the PVE 9.2.3 ISO → **ZFS (RAID0)** on the SSD, hostname `apophis`. Then re-add the mgmt-vm key (`ssh-keygen -R YOUR_PROXMOX_IP` + `ssh-copy-id root@YOUR_PROXMOX_IP`) and run the **codified base**: `ansible-playbook playbooks/provision-host.yml --limit apophis` (no-sub repos + key-only SSH + node_exporter + NIC-hardening + net-watchdog), then `update-pve-host.yml` for the dist-upgrade. **VERIFY:** boots, `pveversion`=9.2.3, `zpool list` shows rpool. *(This replaces the old by-hand repo switch — see [Host rebuild — ordered recipe](#host-rebuild--ordered-recipe).)*
6. **Rejoin (carter root has 2FA — cluster-wide):** from mgmt-vm `ssh-keygen -R YOUR_PROXMOX_IP` (clear apophis's old host key) then `ssh-copy-id root@YOUR_PROXMOX_IP` (re-add the node-local mgmt-vm key); on **apophis's shell (a TTY)** run `pvecm add YOUR_CARTER_IP` — enter carter's root pw **+ 2FA OTP** (the GUI/API join fails with 2FA, as when we first formed the cluster). On rejoin apophis pulls the cluster-shared `/etc/pve` → users/2FA/ACLs/monitoring-token/storage.cfg return automatically. **VERIFY:** `pvecm status` = 2 nodes, Quorate, Expected 2.
7. **Fix storage:** `pvesm set local-zfs --nodes apophis,carter` and `pvesm remove local-lvm` (apophis has no LVM now). **VERIFY:** local-zfs active on both.
8. **Migrate 100 + 200 back to apophis** (`--targetstorage local-zfs`). **VERIFY:** HA + mgmt-vm healthy on apophis.
9. **Verify monitoring resumes:** the PVE monitoring token is in cluster-shared `/etc/pve` → it returns on rejoin, so apophis's pve-exporter should auth automatically. **node_exporter** is node-local but already reinstalled by `provision-host.yml` at step 5 (re-run `install-node-exporter.yml --limit apophis` only if you skipped it). **VERIFY:** apophis node + pve-exporter targets up in Prometheus; only re-run `provision-monitoring.yml` if the pve target stays down.
10. **2FA — no re-enrollment needed:** root@pam + simon@pve TOTP lives in cluster-shared `/etc/pve/priv/tfa.cfg` and returns on rejoin. **VERIFY:** log into apophis's GUI with TOTP to confirm it works.
11. **Restore split-direction replication.** On Apophis, run
    `pvesr delete 200-0 --force 1` if the stale job exists, then
    `pvesr create-local-job 200-0 carter --schedule '*/15'` and run it. Apophis's rebuild erased VM
    118's replication target, so on Carter run `pvesr delete 118-0 --force 1`, recreate it with
    `pvesr create-local-job 118-0 apophis --schedule '*/15'`, and run it. **VERIFY:** each job
    reports State OK and FailCount 0 on its source; Carter has a fresh VM 200 `__replicate__`
    snapshot and Apophis has a fresh VM 118 snapshot. *(Job IDs are `<vmid>-<n>`; the older
    `pvesr create --guest …` form does not exist on PVE 9.)*

> **Execution notes — what actually happened on 2026-06-25 (corrections to the plan above):**
> - **Step order was violated:** apophis was physically pulled and reinstalled **before** `pvecm delnode` (step 4). carter then dropped to 1/2 and went **read-only**. Recovery: on carter `pvecm expected 1` → `pvecm delnode apophis` → `rm -rf /etc/pve/nodes/apophis` (stale node dir), which freed the name to rejoin. **Do step 4 first** — but if you slip, this is the recovery.
> - **Step 10's "2FA returns automatically, no re-enrollment" was WRONG in practice.** The cluster-shared TOTP *did* return, but the `pvecm add` TTY OTP prompt **kept returning `401 authentication failure`** for both `root@pam` and `simon@pve` — even with carter's clock NTP-synced (verified <1 s skew) and after a phone time-correction. Root cause was an authenticator/secret mismatch, not clock. **Fix that unblocked the join:** over SSH (key auth bypasses 2FA) `pveum user tfa delete root@pam --id <id>` to drop root's TOTP, after `cp -a /etc/pve/priv/tfa.cfg /root/tfa.cfg.bak.$(date +%s)`. `pvecm add` then needs only carter's root **password** (no OTP). **Afterwards, re-enroll fresh TOTP** for `root@pam` *and* `simon@pve` via Datacenter → Permissions → Two Factor (the old `simon@pve` secret was also stale — delete + re-add). Lesson: treat 2FA as a join blocker; have the SSH-removal path ready.
> - **Live-migration tunnel dropped intermittently** (`mirror-<disk>: Input/output error (io-status: ok)` then `writing to tunnel failed: broken pipe`) when running at near-line-rate on the shared **1 Gb** NIC — network itself was clean (0 % ping loss, corosync stable). **Fix:** cap with `qm migrate <vmid> apophis --online --with-local-disks --bwlimit 100000` (~80 MB/s ≈ 80 % of 1 Gb, leaving corosync headroom). First uncapped attempt failed ~24 %; capped retry completed. Apply the same `--bwlimit` to every cross-node migration on this single-NIC pair.
> - **CTs can't live-migrate** — CT 110 used `pct migrate 110 <node> --restart` (brief stop). zfspool→zfspool works fine now both nodes are ZFS (the old lvmthin→zfspool block is gone).
> - **Step 3 (rebuild Tailscale CT 110 on oneill) was skipped** — CT 110 was instead migrated to carter then back to apophis. **Keeping Tailscale on apophis is the accepted placement (decided 2026-06-25)** — the earlier "Tailscale → oneill" intent is superseded.

## Rebuild carter (the Vaultwarden/Actual host) — DR runbook

Carter normally hosts **VM 118 (Vaultwarden)**, **CT 117 `technitium2`**, and stateful **VM 127
`actual`**. VM 118 replicates Carter→Apophis; Apophis-owned VM 200 replicates to Carter. A Carter
loss therefore leaves Home Assistant running and requires recovery of only VM 118 before rebuild
work. Shed media load if needed to retain the 3 GiB Apophis guardrail. Actual remains unavailable
until its encrypted PBS image is restored, and DNS rides on CT 111 (oneill) alone. Do this in a
maintenance window.

> **Key fact — `/etc/pve` is cluster-shared.** Reinstalling carter wipes only its *node-local*
> state. On `pvecm add`, carter pulls the cluster filesystem from apophis, so **users, 2FA, ACLs,
> the monitoring PVE token, the PBS key, storage.cfg, and VM configs return automatically.**
> Node-local to redo: SSH host key, mgmt-vm's root authorized_key, no-sub repos, node_exporter,
> the `local-zfs` node list, the replication jobs, and CT 117.

> **Prereq:** carter's BIOS **AC power-recovery = Power On** (verified 2026-07-14) — so an unattended
> power blip brings the failover target back by itself.

1. **Evacuate or recover VM 118 first.** If Carter is alive for planned maintenance, shed Apophis
   media load as needed, prove direct operator access to Apophis, use VM 100 for pre-flight checks,
   then normally migrate VM 118 to Apophis with `--bwlimit 100000`. If Carter is already dead,
   follow [Capacity-aware manual failover](#capacity-aware-manual-failover-vm-118-when-carter-is-truly-dead--adr-009).
   **VERIFY:** Vaultwarden works on Apophis; HA remains on Apophis; CT 110 and VM 100 are up; and
   `free -h` reports at least 3 GiB available.
2. **Remove carter from the cluster** (do this *before* wiping it). On apophis:
   confirm Carter is powered off, run `pvecm expected 1`, then `pvecm delnode carter`; if the node
   dir lingers, remove `/etc/pve/nodes/carter` only after confirming VM 118's config now belongs to
   Apophis. **VERIFY:** Carter is gone from `pvecm status` and the GUI; VMs 118/200 keep running on
   Apophis.
3. **Reinstall carter** from the PVE 9.2.3 ISO → **ZFS (RAID0)** on its SSD, hostname `carter`. Then
   re-add the mgmt-vm key (`ssh-keygen -R YOUR_CARTER_IP` + `ssh-copy-id root@YOUR_CARTER_IP`) and run
   the **codified base**: `ansible-playbook playbooks/provision-host.yml --limit carter` (no-sub repos
   + key-only SSH + node_exporter + NIC-hardening + net-watchdog), then `update-pve-host.yml` for the
   dist-upgrade. **VERIFY:** boots, `pveversion`, `zpool list` shows rpool.
   *(See [Host rebuild — ordered recipe](#host-rebuild--ordered-recipe).)*
4. **Rejoin — mind the 2FA join blocker.** apophis's `root@pam` has cluster-wide 2FA; the `pvecm add`
   OTP prompt **will likely fail `401`** (this bit us on the apophis join). Pre-empt it: from mgmt-vm
   (key auth bypasses 2FA) on **apophis** `cp -a /etc/pve/priv/tfa.cfg /root/tfa.cfg.bak.$(date +%s)`
   then `pveum user tfa delete root@pam --id <id>`. From mgmt-vm `ssh-keygen -R YOUR_CARTER_IP` +
   `ssh-copy-id root@YOUR_CARTER_IP`. On **carter's TTY**: `pvecm add YOUR_PROXMOX_IP` — now needs only
   apophis's root **password**. **VERIFY:** `pvecm status` = 2 nodes, Quorate, Expected 2. Then
   **re-enroll TOTP** for `root@pam` (and check `simon@pve`) via Datacenter → Permissions → Two Factor,
   and `pvecm expected 2`.
5. **Fix storage:** `pvesm set local-zfs --nodes apophis,carter`. **VERIFY:** local-zfs active on both.
6. **node_exporter** — already reinstalled by `provision-host.yml` at step 3 (re-run
   `install-node-exporter.yml --limit carter` only if you skipped it). The PVE monitoring token is
   cluster-shared → carter's pve-exporter re-auths automatically. **VERIFY:** carter node + pve
   targets up in Prometheus.
7. **Move VM 118 home and recreate split-direction replication.** From an active cluster node,
   remove stale job definitions with `pvesr delete 118-0 --force 1` and
   `pvesr delete 200-0 --force 1` (skip a command if that job no longer exists). Normally migrate
   VM 118 to Carter with local disks, `local-zfs`, and `--bwlimit 100000`. On Carter, create and run
   `pvesr create-local-job 118-0 apophis --schedule '*/15'`. On Apophis, create and run
   `pvesr create-local-job 200-0 carter --schedule '*/15'`.
   **VERIFY:** HA works on Apophis; Vaultwarden works on Carter; both jobs report enabled, State OK,
   FailCount 0 on their respective source nodes; and each target has a fresh `__replicate__`
   snapshot. Only then restore media `onboot=1` and start the normal media stack.
8. **Reprovision CT 117 `technitium2`** (reproducible from code; admin password pasted from Vaultwarden
   at the prompt): `ansible-playbook playbooks/provision-technitium.yml --limit carter`. **VERIFY:**
   `dig @YOUR_TECHNITIUM2_IP example.com +short` resolves and a blocked domain returns NXDOMAIN.
9. **Restore VM 127 `actual` from PBS** to Carter using the newest `vm/127` image. Do not run
   `provision-actual.yml` over a replacement VM when finance data already exists; the PBS image is the
   authoritative full recovery. **VERIFY:** Tailscale Serve URL loads, `/opt/actual/data` is present,
   and VM 127 remains selected in the cluster backup job. For a prolonged Carter outage, restore 127
   to apophis instead; its fixed MAC/IP let the UniFi reservation follow it without a network change.
10. **Restore freshness/quorum baseline:** confirm 0 firing alerts, `pvecm status` Expected 2,
   VM 118 recovery on Apophis, and VM 200 recovery on Carter (fresh replication snapshots present).

> **Lessons carried from the apophis 4b rebuild (2026-06-25):** do the `delnode` *before* wiping
> (else the survivor goes read-only — recover with `pvecm expected 1`); treat 2FA as a **join
> blocker** and have the SSH `pveum user tfa delete` path ready; cap any cross-node migration on the
> 1 Gb NIC with `--bwlimit 100000`. The live carter-rebuild drill itself is deferred — this runbook
> is the tested-on-paper plan; the apophis execution proved the symmetric procedure.

## Capacity-aware manual failover (VM 118, when Carter is truly dead) — ADR-009

No auto-HA and no fencing. This is a deliberate recovery-only procedure. **Never move configs or
start replicas during an uncertain network partition**: duplicate owners can corrupt both copies.

1. **Confirm Carter is actually dead**, not merely unreachable through a shared gateway/switch
   fault. Confirm Apophis itself is stable and CT 126 on oneill preserves the independent remote
   route.
2. On **Apophis**, temporarily disable autostart for every media guest, then stop each one:
   ```bash
   for vmid in 120 121 123 124; do
     pct set "$vmid" --onboot 0
     pct stop "$vmid"
   done
   qm set 125 --onboot 0
   qm stop 125
   ```
   An already-stopped response is harmless. Confirm all five report `onboot: 0`; this prevents a
   host reboot from reintroducing media load during recovery.
3. Check `pvecm status`. Only when Carter is confirmed dead, run `pvecm expected 1`. This makes
   `/etc/pve` writable solely for vital recovery work; do not make unrelated cluster changes.
4. Confirm VM 118's replica exists before moving ownership:
   ```bash
   zfs list -t snapshot -o name,creation | grep -E 'vm-118-.*__replicate__'
   ```
   Stop if VM 118 has no replica snapshot. Vaultwarden also has its PBS image as the ultimate
   fallback.
5. Disable the now-orphaned job, then reassign the failed owner's node-scoped config exactly as
   Proxmox's replicated-guest recovery procedure requires:
   ```bash
   pvesr disable 118-0
   mv /etc/pve/nodes/carter/qemu-server/118.conf /etc/pve/nodes/apophis/qemu-server/118.conf
   ```
   **VERIFY:** the destination config exists and the Carter source config no longer exists.
6. Keep VMs 100/200 and CT 110 running on 32 GB Apophis so management, Home Assistant, and remote
   access remain available throughout recovery.
7. Start `qm start 118`. **VERIFY:** Vaultwarden loads; HA, VM 100, and CT 110 remain healthy; and
   `free -h` shows at least 3 GiB available. Keep all media stopped until Carter returns.
8. Rebuild/rejoin Carter using the section above. To fail back, delete the stale replication job
   definition with `pvesr delete 118-0 --force 1`, normally migrate VM 118 to Carter with
   `--bwlimit 100000`, recreate Carter→Apophis job `118-0`, run it, and verify a fresh replica.
   Confirm Apophis→Carter job `200-0` is healthy after Carter returns. Then restore the normal media
   boot flags:
   ```bash
   for vmid in 120 121 123 124; do
     pct set "$vmid" --onboot 1
   done
   qm set 125 --onboot 1
   ```
   Start CTs 120/121/123/124 in order, followed by VM 125, to restore the standard running state.

If Apophis dies in the accepted placement, Vaultwarden remains on Carter. Before recovering VM 200
or starting cold VM 128, run `qm status 201` on Carter and require `status: stopped` (shut down the
synthetic guest first if necessary). Then recover VM 200 from its Carter replica and start cold VM
128 for an independent management plane.

## Minecraft Bedrock — CT 129

CT 129 on Carter runs the official native Bedrock server. It is a non-critical, shed-first guest:
stop it before Carter absorbs recovery load if the host approaches the 3 GiB memory guardrail.

### Health, logs, and restart

```bash
# Healthy only when the minecraft-owned BDS process exists and UDP 19132 is bound
ssh root@YOUR_CARTER_IP 'pct exec 129 -- curl -fsS http://127.0.0.1:9098/'

# Logs and current players
ssh root@YOUR_CARTER_IP 'pct exec 129 -- journalctl -u minecraft-bedrock --since today'
ssh root@YOUR_CARTER_IP 'pct exec 129 -- /usr/local/bin/minecraft-console list'

# Controlled restart
ssh root@YOUR_CARTER_IP 'pct exec 129 -- systemctl restart minecraft-bedrock'
```

Expected health output is `OK`. `MinecraftUnavailable` warns if the CT remains reachable while BDS
or its UDP listener is unhealthy for five minutes; `GuestDown` covers the whole LXC.

### Player access

The accepted temporary setting is `minecraft_online_mode: false`. BDS therefore runs with both
`online-mode=false` and `allow-list=false`; its stored allow-list entries are dormant. Admission is
enforced only by the guest's LAN-source firewall and the Tailscale policy. Do not use `allowlist` or
`op` console commands in this mode: player names are unauthenticated, and provisioning deliberately
keeps `permissions.json` empty. Use the Carter console for administration.

To return to authenticated admission, first prove a current client can complete an authenticated
join, set `minecraft_online_mode: true` in the gitignored inventory, and rerun the playbook. It will
reenable BDS's allow list and apply the preserved private gamertag lists. After the parent joins and
BDS resolves its XUID, rerun provisioning to apply the declared operator grant.

Home clients use `YOUR_MINECRAFT_IP:19132/udp`; Switch should discover it as a LAN game. Remote iPad
or Windows clients run Tailscale and enter the same LAN address. Operator access already follows the
existing broad operator policy; the restricted child grant in `tailscale-acl.hujson` must be copied
to the live Tailscale admin-console policy before child identities can use it remotely. Remote Switch
play, public port forwarding, DNS-redirection proxies, Cloudflare, and Funnel are outside the accepted
design.

If CT 129 has not yet been commissioned, run `stage-minecraft-bedrock.yml --limit carter` once. It
creates the allocation stopped with DHCP only so Proxmox generates a MAC without sending traffic.
Read that MAC from the CT network device, reserve its final Home-LAN address in UniFi, record both in
the gitignored inventory, and only then run the production playbook that sets the static network and
boots the guest.

### Update BDS

1. Confirm a fresh `ct/129` PBS image exists.
2. Query Minecraft's official download API and record the stable Linux URL/version.
3. Download the official archive temporarily, calculate SHA-256, and update
   `minecraft_bds_version`, `minecraft_bds_url`, and `minecraft_bds_sha256` together.
4. Run `bash homelab/tests/test-minecraft-bedrock.sh`, then re-run
   `provision-minecraft-bedrock.yml --limit carter`.
5. Verify local health and join from the current iPad, Windows, and Switch clients. Keep the prior
   release directory until the observation is accepted.

### Restore drill

Restore the newest PBS image to an unused CTID with no NIC or on the isolated Test network. Do not
attach it to the Home LAN while CT 129 is running. Verify the world directory, allow list,
permissions, current release symlink, and successful service start. Record the RTO in the restore
drills table before removing the throwaway. The first such drill passed on 2026-08-28 in 150 seconds;
repeat it after material storage or backup changes.

---

## Onboarding a new guest / node / storage (ADR-017)

Observability + a continuity plan are part of provisioning, not a later add-on. Work
top-to-bottom; most monitoring is automatic, so the list is short.

**1. Provision**
- [ ] Reserve the static IP in UniFi *before* provisioning (DHCP collisions bite — see Glance `.12`).
- [ ] Add the `<svc>_*` block to `group_vars/all.yml` (+ placeholder in `all.yml.example`).
- [ ] Write/run `provision-<svc>.yml` (Terraform creates / Ansible configures per ADR-008).
- [ ] **Enrol in auto-patching (ADR-015):** for a new **CT**, re-run `provision-patching.yml`
      (it discovers running CTs via `pct list`, so a new one is only covered after a re-run) —
      otherwise the CT **never security-patches**. Confirm with
      `pct exec <ctid> -- systemctl list-timers apt-daily-upgrade.timer`. For a new **Ubuntu VM**,
      add it to the direct targets in `provision-patching.yml` and
      `provision-maintenance-monitoring.yml`, then add its node_exporter endpoint to
      `provision-monitoring.yml`; re-run all three so it auto-patches security updates and Glance
      reports its state. Ordinary packages, Docker image changes, and reboots remain manual.

**2. Monitoring — mostly automatic, confirm + register**
- Automatic (no action): `GuestDown` (`pve_up`) and Glance workload CPU/RAM/Disk
  (`pve_guest_info` + `guest:*` recording rules). A new node's `local-zfs` joins Host Pulse;
  other physical/shared storage needs an explicit semantic decision so overlapping backends are not summed.
- [ ] Add a tile to **`glance_services`** (group_vars), including `node` + `workload` placement;
      re-run `provision-glance.yml`.
- [ ] If it has GitHub releases, add to **`glance_release_repos`**.
- [ ] If its configured pin is a reliable version tag, add it to **`glance_version_currency`**.
- [ ] If it exposes its own metrics, add a `scrape_config` to `provision-monitoring.yml`
      (+ a Grafana dashboard under `files/monitoring/dashboards/`).
- [ ] Update the `GuestDown` id-map comment in `alert-rules.yml`.

**3. Alerting**
- [ ] Confirm `GuestDown`/`TargetDown` cover it. Add a service-specific rule only for a
      real failure mode beyond "process down".

**4. Backup — a deliberate decision (ADR-012), then make it visible**
- [ ] Pick one and record it in PLAN.md / `components/<svc>.md`:
  - **Reproducible-from-playbook** (most LXCs) — the playbook is the backup; no image.
  - **App-native** (e.g. HA partial) — configure + land off-box.
  - **PBS image** (stateful, not reproducible from code) — add to the Proxmox backup job.
- [ ] Register freshness: PBS groups + the HA share are auto-discovered by
      `backup-freshness.sh` → `BackupStale`/`BackupAbsent` + Glance "Backup State" +
      the Grafana "Backups & Recoverability" dashboard cover it for free. A new *kind*
      of target (new datastore/share) → teach the script that path, then re-run
      `provision-backup-monitoring.yml`. Retained one-off rollback images are not recurring
      backup targets; list their `type/id` group in `backup_freshness_ignored_pbs_groups` so they
      do not create permanent stale alerts.

**5. Continuity — prove it**
- [ ] Run a restore/reprovision drill; record the RTO in the Restore drills table above.

**6. Docs**
- [ ] Update `PLAN.md` (infra table + single source of truth) and add `docs/components/<svc>.md`.

**Node-specific:** also add to `monitoring_pve_nodes` and `glance_hosts`; run
`install-node-exporter.yml`; mint the PVEAuditor token (play 1 of
`provision-monitoring.yml`, no `--limit`). **Storage-specific:** `PVEStorageFull` +
Storage Pools cover it automatically; if it's a new backup datastore, extend
`backup-freshness.sh`.

---

## Media USB monitoring — apophis

The media stack expects a distinct filesystem at `/mnt/usb-media`. Debian's node_exporter excludes
all `/mnt` paths from its filesystem collector. On apophis, `install-node-exporter.yml` therefore
enables the built-in systemd collector and restricts it to the generated
`mnt-usb\x2dmedia.mount` unit. This reports mount state without calling `statfs` on the USB disk.
The configuration clears node_exporter's default `.mount` exclusion; the anchored include still
restricts per-unit collection to this one mount.
An inactive or absent active-state series means the mount is absent; an unavailable
`node="apophis"` target is host/exporter loss. A separate textfile collector runs every six hours,
caches exact used/total/available bytes plus its successful-sample timestamp, and leaves its last
good sample untouched when the mount is absent. Prometheus scrapes only the cached file, so neither
Prometheus nor a dashboard refresh calls `statfs` on the USB filesystem.

Deploy or refresh both consumers from `~/homelab/ansible`:

```bash
ansible-playbook playbooks/install-node-exporter.yml --limit apophis
ansible-playbook playbooks/provision-media-storage-monitoring.yml
ansible-playbook playbooks/provision-monitoring.yml
ansible-playbook playbooks/provision-glance.yml --limit oneill
```

The node_exporter play restarts only apophis's exporter when its arguments change. The monitoring
play reloads `MediaStorageNotMounted` (critical after 5m while apophis remains reachable),
`MediaStorageSpaceLow` (warning above 85% used), and `MediaStorageCapacityStale` (warning when no
successful sample exists for 18h). The existing `TargetDown` alert covers host/exporter loss.
Glance shows mount state, cached used/total capacity, and sample age.

Useful checks on apophis:

```bash
mountpoint /mnt/usb-media
findmnt /mnt/usb-media
systemctl status homelab-media-storage.timer
cat /var/lib/prometheus/node-exporter/homelab_media_storage.prom
```

If the mount is absent, stop media writes and correct the USB device/mount first. If the mount is
present but Prometheus has no active-state series, confirm `prometheus-node-exporter` is running,
check its metrics for `node_systemd_unit_state`, and inspect the `node` target on Prometheus's
Targets page.

### Capacity collector incident and revised cadence — 2026-07-17/18

The first deployment of a dedicated `df`-based textfile collector coincided with a complete apophis
lock at 18:54 AEST during timer enablement or the immediate service run. The previous boot ended
without USB, UAS, xHCI, NIC, OOM, panic, or hung-task diagnostics; after a physical power cycle the
Samsung T5 mounted cleanly. The deployment remains correlated with the incident, but no evidence
proved that one filesystem-allocation query caused it; the active media services also access this
filesystem continuously. The original five-minute collector was therefore not restored. Capacity
sampling returned at a deliberately low six-hour cadence, starts 15 minutes after boot, records its
age, and is never used to determine mount state. A userspace timeout is still not claimed as a kernel
I/O safeguard. Keep the Lenovo firmware investigation open and retire capacity sampling again if
USB/UAS/xHCI or repeat lock evidence appears.

---

## Selective media cleanup

Remove only titles explicitly authorised by the operator. Keep the title inventory and deletion
receipt local; do not publish personal library contents in this repository.

1. Match exact Sonarr/Radarr records, Seerr requests, torrent hashes, and library/download paths.
   Record retained titles and baseline their file inode, size, and modification time. Verify the
   media mount and reject symlinks or paths outside it.
2. Remove matching requests and automation records so existing requests cannot download the titles
   again. Use import-list exclusions when appropriate. When removing files with an exact filesystem
   manifest, delete automation records with `deleteFiles=false` first.
3. Remove only matching torrents, if any, before deleting their data. Preserve unrelated torrents.
   Delete the selected library files and leftover downloads: hardlinked download copies otherwise
   retain the same media bytes. Estimate reclaimed space from unique inodes whose last links were
   removed, rather than summing both copies.
4. Verify retained files and records are unchanged, and matching files/queues are absent. Refresh
   Jellyfin and confirm its catalogue reflects the cleanup. Avoid an ad-hoc USB `df` poll; see the
   capacity-collector incident above. The existing media backup decision provides no rollback claim.

---

## qBittorrent + WireGuard killswitch (CT 121) — ADR-021, Phase 6b

Provisioned by `provision-qbittorrent.yml`. All egress is forced through a ProtonVPN
WireGuard tunnel; an nftables killswitch (default-drop output — only `lo`, established,
`wg0`, and the WG handshake to the Proton endpoint are allowed) means a tunnel drop = **zero
leak**. qBittorrent also binds torrents to `wg0`. LAN reaches only the Web-UI + SSH.

### Leak-test — MUST pass before trusting it (run after provisioning)
```bash
CT=121
# 1) Tunnel up + egress is a Proton IP (NOT your home WAN IP):
pct exec $CT -- wg show wg0 | grep -E 'latest handshake|transfer'   # a recent handshake
pct exec $CT -- curl -s --max-time 8 https://api.ipify.org; echo    # must be a ProtonVPN exit IP
# 2) Pause recovery/download activity, stop WireGuard, and confirm egress STOPS:
pct exec $CT -- systemctl stop qbittorrent-vpn-health.timer qbittorrent-vpn-health.service
pct exec $CT -- systemctl stop natpmp-renew.timer natpmp-renew.service qbittorrent
pct exec $CT -- systemctl stop wg-quick@wg0
pct exec $CT -- bash -c 'curl -s --max-time 5 https://api.ipify.org; echo "exit:$?"'  # must TIME OUT (non-zero)
pct exec $CT -- bash -c 'dig +time=3 +tries=1 example.com >/dev/null; echo "dns:$?"'  # must FAIL (no DNS leak)
# 3) Restore only after a real handshake and tunnel DNS response:
pct exec $CT -- systemctl start wg-quick@wg0
pct exec $CT -- /usr/local/bin/qbittorrent-vpn-ready.sh
pct exec $CT -- systemctl start natpmp-renew.timer qbittorrent-vpn-health.timer qbittorrent
```
If step 2 returns an IP or resolves DNS, **stop** — the killswitch is leaking; do not torrent
until fixed (check the nftables `output` policy is `drop` and the only accepts are lo/established/
wg0/handshake). If restoration cannot prove the tunnel, leave qBittorrent stopped.

### First-run + port forwarding
- **Web-UI password (set immediately):** the first-run temp password is logged —
  `pct exec 121 -- journalctl -u qbittorrent | grep -i 'temporary password'`. Log in at
  `http://<qbittorrent_ip>:{{ webui_port }}` (LAN/Tailscale), set a real password.
- **NAT-PMP forwarded port:** the renewal uses Proton's WireGuard gateway shown below.
  `pct exec 121 -- journalctl -u natpmp-renew | tail` shows the
  forwarded public port and the synchronization event. Confirm qBittorrent's listening port matches;
  the renewal service updates it automatically whenever Proton changes the assignment.

```bash
PROTON_NATPMP_GATEWAY=10.2.0.1  # scan-allow
```
- **Save path:** completed downloads land in `/media/downloads` (shared with Jellyfin); move/
  hardlink into `/media/library/{movies,tv}` for Jellyfin to index.

### Recovery
Reproducible from code → re-run `provision-qbittorrent.yml` (needs `qbittorrent_wg_config` +
`qbittorrent_ip` in the gitignored `all.yml`). Not imaged; downloads on the USB SSD persist.

---

## Git / repo

### Push latest changes
```bash
git add <files> && git commit -m "..." && git push
```

### Check what's uncommitted
```bash
git status && git diff
```

---

## Vaultwarden VM build — codified in `provision-vaultwarden.yml` (manual recipe below for reference)

VM 118 `vaultwarden`, built on Apophis and currently running on Carter: Ubuntu 24.04 cloud image +
official Docker container + Tailscale Serve.
**Lessons (why this shape):** a Debian-12 cloud image **kernel-panics** on emulated CPU models
(`x86-64-v2-AES`, `Skylake-Client`) — Ubuntu boots fine; building Vaultwarden from source OOMs a small
guest. So: Ubuntu cloud image, the official container, `Skylake-Client-noTSX-IBRS` CPU (boots **and**
migrates the Coffee-Lake pair).

```bash
# --- on apophis: create the VM from the Ubuntu cloud image + cloud-init ---
wget -P /var/lib/vz/template https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img
echo "<mgmt-vm pubkey>" > /tmp/k.pub
qm create 118 --name vaultwarden --memory 2048 --cores 1 --cpu Skylake-Client-noTSX-IBRS \
  --net0 virtio,bridge=vmbr0 --scsihw virtio-scsi-pci --machine q35 --ostype l26 \
  --agent enabled=1 --onboot 1 --startup order=2,up=10
qm set 118 --scsi0 local-zfs:0,import-from=/var/lib/vz/template/noble-server-cloudimg-amd64.img
qm set 118 --ide2 local-zfs:cloudinit --boot order=scsi0
qm disk resize 118 scsi0 10G
qm set 118 --ciuser simon --sshkeys /tmp/k.pub --ipconfig0 ip=<vw-ip>/24,gw=<gw> --nameserver <gw>
qm start 118    # boots in ~15s, cloud-init brings up the IP + SSH key + sudo

# --- in the VM (ssh simon@<vw-ip>): guest agent, Docker, Tailscale ---
sudo apt-get install -y qemu-guest-agent && sudo systemctl enable --now qemu-guest-agent
# Docker official apt repo (docker-ce + compose-plugin); Tailscale: curl -fsSL https://tailscale.com/install.sh | sudo sh
sudo tailscale up --authkey=<reusable,non-ephemeral,pre-approved> --hostname=vaultwarden --ssh=false

# --- deploy the container (in /opt/vaultwarden) ---
# admin token: TOKEN=$(openssl rand -base64 24); HASH=$(printf %s "$TOKEN" | argon2 "$(openssl rand -base64 12)" -id -t 3 -m 16 -p 4 -l 32 -e)
#   put HASH in the env file; store the plaintext TOKEN in Vaultwarden (Tier 1), not on the VM
#   (the as-built /root/vw-admin-token.txt was deleted 2026-06-26 once it was in the vault).
# env file NAMED vaultwarden.env (NOT .env — compose treats .env as interpolation source) AND
#   escape every $ in ADMIN_TOKEN as $$ (this compose version interpolates env_file values too).
# vaultwarden.env: DOMAIN=https://vaultwarden.<tailnet>.ts.net, ROCKET_ADDRESS=0.0.0.0, ROCKET_PORT=8080,
#   SIGNUPS_ALLOWED=false (true only for first registration), INVITATIONS_ALLOWED=false, login rate-limit, ADMIN_TOKEN=<$$-escaped hash>
# docker-compose.yml: image vaultwarden/server:1.36.0, env_file vaultwarden.env, volume ./data:/data,
#   ports "127.0.0.1:8080:8080", security_opt [no-new-privileges:true], cap_drop [ALL]
sudo docker compose up -d
sudo tailscale serve --bg --https=443 http://127.0.0.1:8080   # needs HTTPS+Serve enabled on the tailnet (one-time)
```

**Onboarding done:** `pvesr create-local-job 118-0 carter --schedule '*/15'`; added 118 to the PBS vzdump
job + immediate backup; OS password locked (key-only). **Health:** `curl https://vaultwarden.<tailnet>.ts.net/alive`;
`docker compose -f /opt/vaultwarden/docker-compose.yml logs`. **Restart:** `cd /opt/vaultwarden && sudo docker compose restart`.
**Lock signups after registering:** set `SIGNUPS_ALLOWED=false`, `docker compose up -d --force-recreate`.

**Tailnet ACL (the vault is reachable only by your devices):** the live policy is the versioned
reference at [`ansible/files/tailscale-acl.hujson`](../../ansible/files/tailscale-acl.hujson). The
node is tagged `tag:vaultwarden`; default-deny means only `group:operators` reach it on `:443`.
ACLs are console/API-only — edit at login.tailscale.com/admin/acls and keep the reference file in
sync. The file's header documents the safe staged rollout (declare tags → tag machines → tighten acls).

---

*Add new entries as services are deployed. Each service should have: how to check health, how to restart, where to find logs.*
