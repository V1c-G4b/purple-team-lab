# Incident Investigation Report: SSH Brute Force & Key Persistence (`srv-app-01`)

| Field | Value |
|---|---|
| **Case** | Detetive de Logs · Case 01 (simulated lab incident) |
| **Target Host** | `srv-app-01` (Ubuntu Server) |
| **Date / Window (UTC)** | 2026-12-08 · `02:14:03Z` to `02:19:12Z` |
| **MITRE ATT&CK** | `T1110.001` (Password Guessing) · `T1098.004` (SSH Authorized Keys) |
| **Compromised Account** | `suporte` (uid `1001`, non-sudoer) |
| **Attacker IP** | `203.0.113.42` (RFC 5737 lab address) |
| **Impact** | Unauthorized shell access as `suporte` and SSH key persistence; privilege escalation to `root` blocked |

## Executive Summary
An external IP (`203.0.113.42`) brute-forced the `suporte` account over SSH, logged in with a valid password after 12 failed attempts, tried and failed to read `/etc/shadow` via `sudo`, and planted an `ED25519` public key in `/home/suporte/.ssh/authorized_keys` to re-enter without a password four minutes later. Least privilege (`sudoers`) prevented root compromise.

## Timeline (UTC)

| Time | Source / Event | Detail |
|---|---|---|
| `01:12:18` | `auth.log` (legitimate) | Admin `ana` logged in via `ED25519` key from internal IP `10.20.0.5` |
| `01:44:10–01:44:26` | `auth.log` (noise/scan) | `198.51.100.77` generated 6 failed attempts (`root`, `admin`, `postgres`); 0 logins |
| `02:14:03–02:14:27` | `auth.log` (attack) | `203.0.113.42` generated **12** `Failed password for suporte` events |
| `02:14:29` | `auth.log` (initial access) | `Accepted password for suporte from 203.0.113.42 port 51920 ssh2` |
| `02:15:10` | `auth.log` + `.bash_history` | `suporte` ran `sudo cat /etc/shadow` -> **blocked** (`user NOT in sudoers`) |
| `02:15–02:16` | `.bash_history` (persistence) | Created `~/.ssh` (`700`), appended `ssh-ed25519 ... attacker@ops` to `~/.ssh/authorized_keys` (`600`) |
| `02:18:45` | `auth.log` (verified persistence) | `Accepted publickey for suporte from 203.0.113.42` (`SHA256:exampleAttackerKeyFingerprint999`) |
| `08:06:02` | `auth.log` (false positive) | Admin `ana` ran `sudo grep Failed password /var/log/auth.log` (self-logged by `sudo`) |

## Key Evidence
- **Initial access & persistence (`auth.log`):** correlation between `Accepted password` (`02:14:29Z`) and `Accepted publickey` (`02:18:45Z`) for `suporte` from `203.0.113.42`.
- **Blocked privilege escalation (`auth.log`):** `sudo: suporte : user NOT in sudoers ; ... COMMAND=/usr/bin/cat /etc/shadow`.
- **Post-exploitation commands (`suporte_bash_history.log`):** local enumeration (`id`, `whoami`, `ls -la /home`, `cat /etc/shadow`), `sudo` attempt, and key injection into `~/.ssh/authorized_keys`.

## Containment & Remediation
1. **Immediate containment:** remove the unauthorized key from `/home/suporte/.ssh/authorized_keys`, terminate active `suporte` sessions, lock/rotate the `suporte` account, and block `203.0.113.42` at the firewall. Do not disrupt `ana` (no indicators of compromise).
2. **Hardening:** restrict SSH access via `AllowUsers ana`, disable password login (`PasswordAuthentication no` validated with `sshd -t`), and keep least privilege in `/etc/sudoers`.
3. **Detection rules:** alert on `Failed password` bursts followed by `Accepted password`, any `user NOT in sudoers` event, and unexpected `Accepted publickey` logins on accounts without registered keys. Always filter `sshd` to avoid `sudo grep` false positives.
