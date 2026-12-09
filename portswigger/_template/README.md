# <Machine Name>

| Field | Value |
| --- | --- |
| Platform | PortSwigger Web Security Academy |
| Difficulty | Easy |
| Link | <room url> |
| Plan phase | 1.2 Easy CTFs I |
| Date | YYYY-MM-DD |
| Time spent | ~ h |

## Summary
2-3 lines: what the box looks like and the full attack chain.

## Recon
```bash
nmap -sC -sV -oN nmap/initial <IP>
nmap -p- --min-rate 5000 -oN nmap/allports <IP>
```
**Open ports & services:**

| Port | Service | Version | Notes |
| --- | --- | --- | --- |
| | | | |

## Enumeration
What you checked and what you found (directories, users, vulnerable versions).

## Initial Access (Foothold)
The vulnerability exploited, how you spotted it, and the steps to get a shell.

## Privilege Escalation
How you went from low-priv user to root / SYSTEM.

## Flags
Don't paste flags in cleartext — just note where you found them.
- [ ] user
- [ ] root

## Lessons Learned
- New technique or tool:
- Mistake to avoid next time:
- Add to Obsidian notes:

## References
-