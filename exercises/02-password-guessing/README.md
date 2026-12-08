# 02: Hardening SSH against brute force

| | |
|---|---|
| Date | 2026-11-14 (key auth verified 2026-11-16; log audit 2026-12-07) |
| Technique (MITRE ATT&CK) | T1110.001 Brute Force: Password Guessing |
| Target | Ubuntu Server 26.04 (`10.10.10.3`) |
| Attacker | Kali Linux 2026.3 (`10.10.10.4`) |
| Outcome | Blocked with `AllowUsers` (0/58 attempts succeeded) and mitigated password guessing via SSH key authentication |

> Exercise performed in my isolated lab, against machines I own.

## Goal
Re-run the attack from [exercise 01](../01-ssh-brute-force/README.md) against SSH hardening defenses, verify where each defense stops the attack, and confirm the detection trail in `/var/log/auth.log`.

## Baseline
Same disposable lab victim and attack as exercise 01: account `suporte` with a weak lab-only password (`princess`, from the top 50 of `rockyou.txt`) attacked with Hydra from `10.10.10.4`. Without defenses (2026-11-11), Hydra got `Accepted password for suporte` in a few seconds after 7 failed attempts.

## Round 1: restrict who can use SSH (`AllowUsers`)

### Defense
File `/etc/ssh/sshd_config.d/10-allowusers.conf`:

```text
AllowUsers v1c-g4b
```

Validated with `sudo sshd -t` and applied with `sudo systemctl restart ssh`.

### Prediction
Hydra would find the password, but SSH authorization would block the login.

### Result
`1 of 1 target completed, 0 valid password found.`
Why: SSH treats unlisted accounts as invalid and responds the same way whether the password is right or wrong.

### Log trail

```bash
grep "AllowUsers" /var/log/auth.log.1 | tail -3
```
```text
2026-11-14T03:46:15.878640+00:00 v1c sshd-session[6685]: User suporte from 10.10.10.4 not allowed because not listed in AllowUsers
2026-11-14T03:46:17.779494+00:00 v1c sshd-session[6689]: User suporte from 10.10.10.4 not allowed because not listed in AllowUsers
2026-11-14T03:46:19.753656+00:00 v1c sshd-session[6695]: User suporte from 10.10.10.4 not allowed because not listed in AllowUsers
```

```bash
grep -E "sshd.*Failed password for invalid user suporte" /var/log/auth.log.1 | wc -l
```
```text
58
```

### Limits
- Applies only to SSH; the weak password still exists locally until the account is hardened or removed.
- Concentrates exposure on the allowed user (`v1c-g4b`), which still needs strong authentication.

## Round 2: SSH keys instead of passwords

### Defense
Configured `ED25519` SSH key authentication from Kali (`10.10.10.4`) to the Ubuntu VM and disabled password authentication (`PasswordAuthentication no` in `sshd_config`).

### Prediction
With password authentication disabled, password brute-force tools like Hydra have no password login surface to attack.

### Result
SSH key login succeeded without a password prompt, and password brute force is eliminated as an attack vector on SSH.

### Log trail

```bash
grep -E "sshd.*Accepted publickey" /var/log/auth.log
```
```text
2026-11-16T03:33:25.344817+00:00 v1c sshd-session[11994]: Accepted publickey for v1c-g4b from 10.10.10.4 port 40650 ssh2: ED25519 SHA256:<redacted>
```

### Limits
- Does not stop an attacker who already gains access to the host (or steals the private key) from injecting a public key into `~/.ssh/authorized_keys` to persist without needing a password.

## How to detect
- **Priority signal:** look for `Accepted password` or `Accepted publickey` after a burst of `Failed password` events from the same source IP. Repeated failures are an alert; a success in the middle is the critical incident.
- **Avoid false positives:** always filter for `sshd` (e.g., `grep -E "sshd.*Failed password"`). Running `sudo grep "Failed password"` logs itself into `/var/log/auth.log` and inflates the count (which turned 58 SSH failures into 59 before filtering).
- **Check rotated logs:** if `/var/log/auth.log` looks empty, check `/var/log/auth.log.1` (or `.gz`) and `journalctl -u ssh`.

## Comparison

| Defense | Stops password brute force? | Log signature | Limits / side effects |
|---|---|---|---|
| `AllowUsers` | Blocks unlisted users (0/58 on `suporte`) | `not allowed because not listed in AllowUsers` + `Failed password for invalid user` | Allowed user remains exposed if password login stays on |
| SSH keys + `PasswordAuthentication no` | Yes (removes password login from SSH) | `Accepted publickey ... ED25519 SHA256:<redacted>` | Risk shifts to private key theft and unauthorized `~/.ssh/authorized_keys` injection |

*(Note: automated IP banning such as `fail2ban` was left out of this lab scope as a future hardening layer.)*

## Extra findings
- **Self-logging trap:** running `sudo grep "Failed password" /var/log/auth.log` creates new `sudo:` lines containing `"Failed password"` in the same file. Reading `/var/log/auth.log` as a user in group `adm` avoids `sudo`, and filtering by `sshd` prevents false positives.
- **Account state shows in the log:** before `AllowUsers`, failed attempts logged `Failed password for suporte`; after `AllowUsers`, they logged `Failed password for invalid user suporte`.

## What I learned
- Filtering large auth logs with `grep` makes it fast to separate background noise (`Failed password`) from high-severity compromises (`Accepted password` / `Accepted publickey`).
- Disabling password login in favor of SSH keys eliminates password brute force, but does not replace host security: if an attacker already has access, injecting a key into `~/.ssh/authorized_keys` still grants passwordless entry.
- Always validate `sshd` configuration (`sudo sshd -t`) before restarting SSH to avoid locking yourself out.
