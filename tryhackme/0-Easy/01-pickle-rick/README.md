# Pickle Rick

- **Platform:** TryHackMe
- **Difficulty:** Easy
- **Link:** https://tryhackme.com/room/picklerick
- **Plan phase:** 1.2 Easy CTFs I
- **Date:** 2026-12-09
- **Time spent:** 5min

## Summary
Linux box with a web server on port 80. The homepage source leaks a username and robots.txt leaks the password. A login panel gives command execution on the server, and a misconfigured sudo (NOPASSWD: ALL) leads to root. Three ingredients recovered.

## Recon

```bash
nmap -sC -sV -oN nmap/initial <IP>
```

**Open ports & services:**

| Port | Service | Version | Notes |
| --- | --- | --- | --- |
| 22 | SSH | OpenSSH | No creds |
| 80 | HTTP | Apache | Entry point |

## Enumeration
- Page source (Ctrl+U) → HTML comment with `Username: R1ckRul3s`
- `/robots.txt` → string used as the password
- `gobuster` → hidden page `login.php`

```bash
gobuster dir -u http://<IP> -w /usr/share/wordlists/dirb/common.txt -x php
```

## Initial Access (Foothold)
Logged in to `login.php` with R1ckRul3s + the password from robots.txt. The "Commands" panel runs commands server-side (command execution). `cat` was filtered, bypassed with `less`. Listed files with `ls -la`, read the first ingredient with `less`.

## Privilege Escalation
`sudo -l` showed the user can run any command as root without a password (NOPASSWD: ALL). Read the third ingredient with `sudo less /root/3rd.txt`.

## Flags
- [x] user → found via web shell / in /home/rick (2nd ingredient)
- [x] root → found in /root/ via sudo

## Lessons Learned
- New technique or tool: command execution via a web panel; bypassing a filtered command (cat → less).
- Mistake to avoid next time: I didn't check robots.txt first, where the password was.
- Add to Obsidian notes: `sudo -l` as the first privilege-escalation check.

## References
- https://tryhackme.com/room/picklerick