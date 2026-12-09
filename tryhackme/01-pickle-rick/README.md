# Pickle Rick

|                     |                                       |
| ------------------- | ------------------------------------- |
| **Piattaforma**     | TryHackMe                             |
| **Difficoltà**      | Easy                                  |
| **Link**            | https://tryhackme.com/room/picklerick |
| **Fase del piano**  | 1.2 CTF facili I                      |
| **Data**            | 2026-12-09                            |
| **Tempo impiegato** | 5m                                    |

## Sommario
Macchina Linux con web server sulla porta 80. Il sito espone username nel codice sorgente e password in robots.txt; da un pannello di login si ottiene esecuzione comandi, e un sudo mal configurato (NOPASSWD: ALL) porta a root. Tre ingredienti recuperati.

## Ricognizione
```bash
nmap -sC -sV -oN nmap/initial <IP>
nmap -p- --min-rate 5000 -oN nmap/allports <IP>
```
Porte e servizi trovati:
- 22/tcp  SSH   OpenSSH
- 80/tcp  HTTP  Apache httpd
Via d'ingresso: il web (porta 80).

## Enumerazione
- Codice sorgente della home (Ctrl+U) → commento HTML con Username: R1ckRul3s
- /robots.txt → stringa usata come password: Wubbalubbadubdub
- gobuster → pagina nascosta login.php
- Comando: gobuster dir -u http://IP -w /usr/share/wordlists/dirb/common.txt -x php

## Accesso iniziale
Login su login.php con R1ckRul3s + Wubbalubbadubdub da robots.txt.
Il pannello "Commands" esegue comandi lato server (command execution).
`cat` era filtrato → aggirato con `less`.
Elenco file con `ls -la`, primo ingrediente letto con `less <file>`.

## Privilege escalation
`sudo -l` → l'utente può eseguire QUALSIASI comando come root senza password (NOPASSWD: ALL).
Lettura del terzo ingrediente: `sudo less /root/3rd.txt`.

## Flag
Non pubblicare le flag in chiaro: scrivi solo dove le hai trovate.
- [x] user
- [x] root

## Cosa ho imparato
- Tecnica o tool nuovo: command execution via pannello web; aggirare un comando filtrato (cat → less).
- Errore da non ripetere: all'inizio non avevo guardato robots.txt, dove c'era la password.
- Da aggiungere alle note di Obsidian: `sudo -l` come primo check di privilege escalation.

## Riferimenti
- https://tryhackme.com/room/picklerick
