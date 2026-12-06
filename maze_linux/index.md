# Maze Linux media VM — setup and hardening

**Completed and functionally verified:** December 6, 2026.

## Purpose

An experimental Maze Linux KDE VM on Proxmox provides a desktop for media downloads, occasional processing, and uploads to a dedicated Jellyfin SMB share. Jellyfin remains a separate service.

The VM uses six virtual CPU cores, a 64 GB virtual disk, and 6 GB RAM. Memory was increased from 4 GB after a large update ran out of memory. After the update, the operator reported that the previously observed setup/UI bugs appeared resolved.

## Access and containment design

| Layer | Responsibility |
|---|---|
| Guest firewalld | Default inbound DROP; SSH and RDP accepted only from the administrative desktop |
| OpenSSH | Public-key authentication, root login disabled, allowed user restricted |
| KDE KRDP | Remote access to an existing logged-in Plasma session |
| Proxmox firewall | Restrict guest-initiated access to private networks while allowing required infrastructure |
| TrueNAS ACLs | Authorize access and uploads to the media dataset |

Inbound policy remains in the guest. The Proxmox layer provides an independent outbound boundary for the experimental desktop.

## Guest firewall

The active firewalld zone uses a DROP target. Broad SSH/RDP service allowances were replaced with source-scoped rich rules. DHCPv6 client support and the existing incoming SMB/discovery port drops were retained.

A generalized administrative exception looks like:

```text
rule family="ipv4" source address="<admin-ip>/32" service name="ssh" accept
rule family="ipv4" source address="<admin-ip>/32" service name="rdp" accept
```

Runtime changes were tested using fresh connections, persisted, and rechecked after reload. A reload discards changes that exist only in runtime configuration.

Existing incoming SMB blocks do not prevent the VM from connecting to the NAS as an SMB client.

## SSH configuration

A local sshd drop-in requires public-key authentication and disallows root, password, and keyboard-interactive login. A dedicated client key was installed with directory/file permissions of 700/600.

The effective configuration was checked with `sshd -T`, syntax validated with `sshd -t`, and a new SSH connection tested. Effective configuration matters when a distribution supplies its own authentication drop-ins. This build printed mixed-case option names, so filtered checks used case-insensitive matching.

## Persistent SMB uploads

The VM mounts a dedicated media share through CIFS with a root-only credentials file. The setup uses fstab with a systemd automount, network-mount handling, and startup/mount timeout options. Credentials are not embedded in fstab or documentation.

Creating a folder at the share root initially worked while uploading into an existing Movies directory failed. The cause was NAS ACL inheritance: the upload account's Modify permission did not apply to existing content. Correcting inheritance and applying the intended ACL to existing media resolved uploads.

Recursive ACL replacement can overwrite intentional child permissions; review dataset scope before repeating that operation.

## Proxmox egress rules

Rules are ordered to allow:

1. TCP445 to the media NAS.
2. UDP/TCP53 to the guest's DNS gateway.
3. UDP123 to that gateway if used.
4. Then drop other destinations in the configured private/link-local address sets.

Other internet traffic remains permitted. This provides private-network containment rather than an internet destination allowlist. Stateful replies allow administrator-initiated SSH/RDP sessions to continue working.

The configuration was first staged disabled, parsed through the Proxmox API, backed up, then enabled. Applied legacy iptables rules and final firewall status were inspected.

## Validation

| Check | Result |
|---|---|
| DNS through the gateway | Successful response |
| Public HTTPS | Successful |
| NAS management HTTPS from the VM | Timed out, consistent with intended containment |
| SMB uploads to existing media folders | Working |
| Fresh administrative SSH | Working |
| Administrative RDP | Working |
| Hypervisor firewall | Enabled/running; pending changes cleared |

The results cover those tested paths rather than every possible destination or protocol.

## Operational lessons

### RDP after reboot

KRDP requires a logged-in Plasma session. After reboot, logging into the graphical desktop through the hypervisor console made RDP available. Remote access to that session must be distinguished from remote login at the initial greeter. Automatic graphical login was not configured as part of this work.

### GUI and CLI disagreement

Before the update, firewall GUIs displayed misleading service information and, in one case, listed source-based ACCEPT rules under blocked addresses. CLI inspection showed that the administrative SSH/RDP exceptions still accepted traffic.

The operator later reported that the large update appeared to resolve the observed bugs. If a future mismatch occurs, inspect runtime and permanent firewalld rules before using GUI deletion/unblock controls.

### Address changes

A MAC privacy feature changed the guest identity and DHCP address during setup. A stable VM network identity is important for administration and routing. Verify the current address before treating an unavailable RDP endpoint as a firewall failure.

### Login lockout

Repeated password mistakes caused by Num Lock can trigger PAM failed-login accounting. Inspect the account's counter and reset it from an existing authorized session rather than weakening the password policy.

### Related monitoring repair

Validation surfaced a malformed section header in another guest's Proxmox firewall file. Removing stray terminal characters restored parsing; firewall status and monitoring operation were checked afterward.

## Outcome

The tested hardening scope is complete: administrative access and media uploads work, DNS/internet remain available, and unnecessary private-network access is restricted. Exact deployment rules, internal inventory, recovery details, and follow-up items are maintained in the private operational repository.

## References

- [KDE KRDP](https://github.com/KDE/krdp)
- [firewalld documentation](https://firewalld.org/documentation/)
- [Proxmox firewall documentation](https://pve.proxmox.com/pve-docs/chapter-pve-firewall.html)
