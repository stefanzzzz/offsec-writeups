# Easy Roadmap — Offensive (TryHackMe)

Goal: build offensive foundations for **PT1 → BSCP → OSCP**.
Order is by **skill theme**, not popularity — techniques compound when practiced in blocks.
Do the **core**, then move to **Medium**. Don't grind every easy box (diminishing returns).

## Done
- [x] 01 Pickle Rick
- [x] 02 RootMe
- [x] 03 Simple CTF
- [x] 04 Basic Pentesting
- [x] 05 Brooklyn Nine Nine

## Phase 1 — Linux + Web fundamentals
*Theory first: Pentesting Fundamentals, Network Services / Network Services 2, Intermediate Nmap*
- [ ] Vulnversity — file upload bypass
- [ ] Kenobi — ProFTPD, NFS, SUID
- [ ] Agent Sudo — FTP, stego, sudo
- [ ] Bounty Hacker — FTP, hydra, sudo
- [ ] Overpass — web auth flaw, cron privesc
- [ ] LazyAdmin — CMS exploit, sudo
- [ ] Ignite — CMS CVE
- [ ] Startup — anonymous FTP upload, log poisoning

## Phase 2 — Linux privesc depth
- [ ] Brute It — hydra, SUID/sudo
- [ ] Wgel CTF — SSH key, sudo wget
- [ ] tomghost — Ghostcat (Tomcat AJP), PGP cracking
- [ ] Cyborg — encrypted backup, cron
- [ ] Chill Hack — command-injection filter bypass, sudo
- [ ] Year of the Rabbit — stego, sudo vi (GTFOBins)

## Phase 3 — Windows + Metasploit
*Theory first: Metasploit: Introduction*
- [ ] Blue — EternalBlue (MS17-010)
- [ ] Steel Mountain — Rejetto HFS, Windows privesc (PowerUp)
- [ ] Alfred — Jenkins RCE, token impersonation
- [ ] HackPark — brute force + CVE, Windows privesc
- [ ] Blueprint — Windows SMB / CVE
- [ ] Anthem — Windows enumeration

## Phase 4 — Web deeper (also feeds BSCP)
- [ ] Mr Robot — WordPress, hydra
- [ ] Game Zone — SQLi, SQLmap, SSH tunneling
- [ ] Daily Bugle — Joomla SQLi, yum sudo privesc
- [ ] Skynet — SMB, LFI/RFI, cron
- [ ] Internal — WordPress + Jenkins, pivoting
- [ ] Relevant — SMB, IIS upload, SeImpersonate

## Phase 5 — Active Directory (CRITICAL for OSCP)
*Theory first: Active Directory Basics*
- [ ] Attacktive Directory — enum, AS-REP/Kerberoast, secretsdump
- [ ] VulnNet: Roasted — AS-REP + Kerberoasting chain
- [ ] Breaching AD — initial AD access techniques

## Phase 6 — Pivoting / multi-machine (capstone)
- [ ] Wreath — network pivoting, chaining several hosts

---

## THEN → MOVE TO MEDIUM (do not grind more easy)
After this core you've met every easy pattern. Real OSCP-level growth is at Medium.
- **TryHackMe:** Red + Medium + Most Popular.
- **HackTheBox:** the **TJ Null OSCP-prep list** (mostly medium) — the gold standard.
- Weight toward **Windows + Active Directory**: most tested, most under-practiced.

## Optional extra easy (only for more reps on a weak spot)
GamingServer, Lian_Yu, Fowsniff CTF, Gallery, Res, IDE, Library, ColddBox: Easy,
Thompson, Jack-of-All-Trades, VulnNet: Internal, Cheese CTF, Source, Archangel.

## Skip (off-path for PT1/BSCP/OSCP)
OSINT (OhSINT, Smag Grotto, Searchlight) · Crypto (Cipher's Secret Message, DarkMatter,
Cryptosystem, Order, Flag Vault) · AI/LLM (Evil-GPT, BankGPT, Oracle 9, LLMborghini) ·
Code review (The Game, PassCode) · KoTH (KoTH Food CTF).
