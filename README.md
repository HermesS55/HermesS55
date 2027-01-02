# Nihatcan Şatıroğlu

**I break into practice machines, then learn to spot the same tricks in the logs.**

📍 Samsun, Turkey · Looking for my first role: **SOC analyst, junior pentester, IT support or NOC**. Internships welcome, on-site or remote.  
📫 [nihatcan55508@gmail.com](mailto:nihatcan55508@gmail.com)

## Start with these two

### 🔵 Defense: [Investigating an encoded PowerShell command](https://github.com/HermesS55/cybersecurity-portfolio/blob/main/reports/encoded-powershell.md)

I wrote a log filter for hidden PowerShell commands, then got past it by shortening one parameter to `-enc`. The fixed filter turned up an event I did not recognise, so I decoded it, traced where it came from and closed the case.

`Windows Event Logs` `PowerShell` `Base64` `MITRE ATT&CK`

### 🔴 Offense: [Pickle Rick, from web page to root](https://medium.com/@HermesS55/pickle-rick-web-enumerasyonundan-roota-tam-bir-s%C4%B1zma-hikayesi-a7e869798af6) (in Turkish)

A full TryHackMe machine: a username left in the page source, a login page found with ffuf, a reverse shell through a command panel, then root through a careless `sudo` rule.

`Nmap` `ffuf` `Reverse shell` `Linux privilege escalation`

## What I've done so far

- **Finished OverTheWire Bandit**, all the way to the last level. I got through it with hints instead of ready answers, and learned SSH, file permissions, cron jobs, Git and shell scripting along the way.
- **[Investigated failed logons in Windows logs](https://github.com/HermesS55/cybersecurity-portfolio/blob/main/reports/failed-logons.md).** The status codes disproved my first explanation: four attempts were wrong passwords, the fifth was blocked by an account restriction.
- **Sold a website to a real client.** I built it with AI coding tools and still handle the client's change requests.

## What I'm building

- **[Cybersecurity Portfolio](https://github.com/HermesS55/cybersecurity-portfolio)**: my lab reports, detection queries and PowerShell scripts.
- **[@nihatsec](https://instagram.com/nihatsec)**: short videos in Turkish that show an attack and the trace it leaves in the logs.
- **[Torqvia](https://torqvia.net)**: a marketplace connecting vehicle owners with mechanics. I run it solo, from product to launch, and build it with AI coding tools (React, Supabase, Vercel).

## Tools I use

| Area | Tools | What I did with them |
|---|---|---|
| 🔴 Offense | Kali Linux, Nmap, ffuf, SecLists, Burp Suite | Solved TryHackMe machines: scanning, finding hidden pages, getting to root |
| 🔵 Log analysis | Windows Event Logs, PowerShell | [Found and decoded a hidden command](https://github.com/HermesS55/cybersecurity-portfolio/blob/main/reports/encoded-powershell.md), [read 4625 status codes](https://github.com/HermesS55/cybersecurity-portfolio/blob/main/reports/failed-logons.md) to find out why logons failed |
| 🌐 Network & files | Wireshark, ExifTool | Saw my own Nmap scan in the traffic, pulled a photo out of an HTTP capture and read its GPS data |
| 🍯 Honeypots | Cowrie, Docker, Python | [Attacked my own Cowrie honeypot](https://github.com/HermesS55/cybersecurity-portfolio/blob/main/reports/cowrie-honeypot.md) and found what gives it away |
| 🧪 Lab | VMware, Linux command line, Git | Run attacker and target on my own computer |

**Learning now:** Python, Sysmon · **Next:** Active Directory, Wazuh

## More write-ups (in Turkish)

[Capture!](https://medium.com/@HermesS55/capture-captcha-korumal%C4%B1-login-sayfas%C4%B1n%C4%B1-brute-force-ile-a%C5%9Fmak-025e1b3fdd45) · [Mr. Robot](https://medium.com/@HermesS55/tryhackme-mr-robot-ctf-walkthrough-0978630baaec) · [Room 404](https://medium.com/@HermesS55/tryhackme-room-404-walkthrough-ve-%C3%B6%C4%9Frenme-notlar%C4%B1-3a4e97756581)

<sub>All testing is done on my own machine or on TryHackMe and OverTheWire.</sub>
