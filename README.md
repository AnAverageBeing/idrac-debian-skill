# iDRAC 9 → Debian Provisioning Skill

A reusable skill (agent playbook) for installing Debian on a Dell PowerEdge server
through iDRAC 9 only — virtual media, Redfish automation, the text installer in the
eHTML5 console, post-install networking and SSH — including every failure encountered
and how it was fixed.

- **[SKILL.md](SKILL.md)** — the complete playbook (start here).

## What it covers

- Accessing iDRAC: RDP + browser, direct Redfish, and a Windows `netsh portproxy`
  bridge when iDRAC sits on a private network.
- Getting a verified Debian netinst ISO.
- Attaching the ISO as virtual media via browser upload **and** via Redfish
  `VirtualMedia.InsertMedia` with an HTTP URL (the more reliable, session-independent way).
- Boot override (`Cd`/`Hdd`, UEFI) and `ForceRestart` through Redfish.
- Driving the noVNC console with Chrome DevTools + OCR for headless text-installer steps.
- Debian text installer flow (partitioning only the OS virtual disk, keeping the Data array).
- Post-install: static network via `/etc/network/interfaces`, DNS, apt sources,
  openssh-server, sudo, users.
- Troubleshooting table (session timeouts, "another instance of virtual media",
  missing `/dev/sr0`, media-change loops, keyboard layout gotchas like `@`→`2`,
  root SSH quirks, Chrome certificate bypass, etc.).
- Example hardware profile from a real install (PowerEdge R640 / PERC H730P).

No credentials are stored in this repository.
