# NEXSEC 2025 CTF write-up

Write-up by team **InsyaAllah Final** for the NEXSEC 2025 Intervarsity Cyber Forensic Capture Challenge. We placed 5th in the national finale.

**[Read the full write-up (PDF, 71 pages)](WRITEUP%20MCMC.pdf)**

## Team

| Handle | Name | Challenges written up |
|---|---|---|
| 171k | Razlan bin Ramli | 29 |
| Mejik | Abdul Haziq bin Sujif | 12 |
| Pokok | Mohamad Aiman bin Hasan | 16 |

The PDF names the author of every solution.

## My challenges (Pokok)

| Challenge | Category | What I did |
|---|---|---|
| Residual Implant | Reverse engineering | Found the XOR key generator in a decompiled binary and scripted the decryption to reveal its command server |
| Breadcrumbs #1 to #5 | Incident response | Used web access logs to identify the attacker, the uploaded web shell and the commands run through it |
| Breadcrumbs #6 to #13 | Incident response | Followed the reverse shell in Wireshark, including the SUID search and cron persistence |
| Here's the Dump #1 and #2 | Incident response | Found a deleted malware file in the Windows Amcache hive, then its download source in PowerShell logs (Event ID 4104) |

**Tools:** Wireshark, Windows Event Viewer, CyberChef, grep, Python.

For education only. The challenges belong to the NEXSEC organisers.
