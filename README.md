# Linux Hardening

CIS-aligned hardening for Ubuntu and Debian, plus an audit script that reports what is and is not in place rather than silently changing your system.

---

## Audit first, change second

Most hardening scripts apply changes immediately and break something. This one reports.

```bash
sudo ./audit.sh
```

You get a pass/fail per control with the remediation command next to each failure. Read it, decide what applies to your environment, apply deliberately.

Applying a hardening baseline blindly to a production server is how you take down an application at 2am.

---

## Controls covered

**SSH** — root login disabled, key-only authentication, protocol and cipher selection, idle timeout, login grace period

**Accounts** — password ageing, no empty passwords, no duplicate UIDs, no unexpected UID 0 accounts, `sudo` group membership review

**Filesystem** — separate partitions for `/tmp`, `/var`, `/home` where practical, `nodev`/`nosuid`/`noexec` mount options, world-writable file audit, unowned files

**Network** — IP forwarding, source routing, ICMP redirects, SYN cookies, martian logging

**Auditd** — rules for command execution, privilege escalation, file access to sensitive paths, and identity changes

**Logging** — rsyslog configuration, log file permissions, remote log shipping

**Services** — unnecessary services disabled, listening port review

---

## The auditd rules matter most for detection

Hardening reduces attack surface. Auditd rules give you the telemetry to notice when someone gets in anyway.

The included ruleset covers:

```
-w /etc/passwd -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/sudoers -p wa -k privilege
-a always,exit -F arch=b64 -S execve -k exec
-w /var/log/auth.log -p wa -k logtamper
```

That last one is worth having. Log tampering is one of the clearest signals available, and almost nobody watches for it.

---

## What this does not do

It does not make a server secure. It removes the low-hanging fruit and gives you evidence when something happens.

A hardened server with no monitoring is a server you will not notice being compromised.

---

## License

MIT. Maintained by [Ongalo Glenn](https://glenn456.github.io) — security analyst, Nairobi.
