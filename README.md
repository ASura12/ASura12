<div align="center">
<img src="https://www.gitskins.com/readme-assets/resume-wave.svg" width="100%" alt="" />
<h1>Ashish Pathak</h1>
<p><b>Python Backend Developer · CSE Student · Networking & Security</b></p>
<p><a href="https://github.com/DenverCoder1/readme-typing-svg"><img src="https://readme-typing-svg.demolab.com/?font=JetBrains+Mono&weight=600&size=22&duration=3000&pause=1000&color=A78BFA&center=true&vCenter=true&width=720&lines=Python%20%C2%B7%20FastAPI%20%C2%B7%20PostgreSQL;Redis%20%C2%B7%20Docker%20%C2%B7%20CI%2FCD;Networking%20%C2%B7%20Scapy%20%C2%B7%20Security" alt="" /></a></p>
<p><img src="https://img.shields.io/badge/Location-Kolkata%2C_West_Bengal-4c1d95?style=flat&labelColor=1e1b4b&logo=googlemaps&logoColor=white" alt="Location: Kolkata, West Bengal" />
<img src="https://img.shields.io/badge/Open_to-Python%20%2F%20Backend_roles-7c3aed?style=flat&labelColor=1e1b4b" alt="Open to Python / Backend roles" /></p>
<p><img src="https://komarev.com/ghpvc/?username=asura12&label=Profile%20views&color=7c3aed&style=flat" alt="Profile views" />
<img src="https://img.shields.io/github/followers/asura12?label=Followers&style=flat&color=7c3aed&labelColor=1e1b4b&logo=github" alt="GitHub followers" /></p>
</div>

## About

I'm a Computer Science student who builds Python backend services and network security tools. I care about well-tested code: my projects ship with CI pipelines, high test coverage and load testing against real databases.

<table>
<tbody>
<tr><td align="left"><b>Based in</b></td><td align="left">Kolkata, West Bengal</td></tr>
<tr><td align="left"><b>Education</b></td><td align="left">B.Tech CSE, JIS College of Engineering, Kalyani (MAKAUT), expected 2027 · CGPA 8.91/10</td></tr>
<tr><td align="left"><b>Core stack</b></td><td align="left">Python, FastAPI, PostgreSQL, MongoDB, Redis, Docker, C++</td></tr>
<tr><td align="left"><b>Certifications</b></td><td align="left">Cisco CCNA, Cisco CCNP ENCOR, Google Cybersecurity (Coursera)</td></tr>
<tr><td align="left"><b>Experience</b></td><td align="left">Network Security Associate Virtual Internship, AICTE &amp; EduSkills (Fortinet), Oct–Dec 2025</td></tr>
<tr><td align="left"><b>Looking for</b></td><td align="left">Python developer and backend engineering roles</td></tr>
</tbody>
</table>

## Featured projects

### <a href="https://github.com/ASura12/url-shortener">URL Shortener with Analytics</a> · <a href="https://url-shortener-2dai.onrender.com">Live demo</a>

A backend service for short links with custom aliases, expiry, JWT authentication and per-user rate limiting. Click analytics (country, device, day) are recorded in background tasks.

- Redis redirect cache with automatic PostgreSQL fallback during Redis outages
- Found and fixed a connection-pool exhaustion bug and a multi-worker startup race through load testing
- 54 pytest tests (~92% coverage) and a GitHub Actions pipeline that smoke-tests the Docker Compose stack

<img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white" alt="FastAPI" /> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" alt="PostgreSQL" /> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white" alt="Redis" /> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" alt="Docker" /> <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white" alt="GitHub Actions" />

> The demo runs on Render's free tier, so the first request after idle time may take a few seconds to wake up.

### <a href="https://github.com/ASura12/NetGuardViz">NetGuardViz</a> · <a href="https://github.com/ASura12/NetGuardViz">Live demo</a>

A network monitoring and security visualization platform (FastAPI + React). My work covers its test suite, CI and a wireless analyzer.

- 204 pytest unit and integration tests at 90% statement coverage, with an in-memory MongoDB and mocked external services
- Risk-based test plan that found 10 issues, including a committed API key and a fail-open threat-intelligence check
- Mutation-style check: planted 14 deliberate bugs, and the suite caught all 14
- GitHub Actions CI on Python 3.11 and 3.12 with a coverage gate
- Scapy-based 802.11 analyzer that detects deauthentication floods, evil-twin access points and beacon floods from live capture or pcap files

<img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white" alt="FastAPI" /> <img src="https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black" alt="React" /> <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white" alt="MongoDB" /> <img src="https://img.shields.io/badge/Scapy-1e1b4b?style=flat" alt="Scapy" /> <img src="https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white" alt="JWT" />

### <a href="https://github.com/ASura12/HideMasterMind">HideMasterMind</a>

Motif-based mastermind concealment against GNN detection: a framework that hides a key node in a network by editing at most 45 edges.

- Motif counting (triangles, open wedges, 4-cycles) with edge scoring and rerouting cut the node's motif signature by up to 97%
- Latency guard rolls back edits that raise average path length above 1.05×, keeping the increase under 1%
- Motif counting 5–138× faster than sampled betweenness through incremental updates and parallel runs
- Node2Vec + GCN attacker and SIR epidemic simulation built from scratch in NumPy, tested on four SNAP networks (up to 100K edges)

<img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/NetworkX-1e1b4b?style=flat" alt="NetworkX" /> <img src="https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white" alt="NumPy" /> <img src="https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white" alt="SciPy" /> <img src="https://img.shields.io/badge/GNN-7c3aed?style=flat" alt="Graph Neural Networks" />

### Other projects

- <a href="https://github.com/ASura12/port_scanner_gui">port_scanner_gui</a>: Python port scanner with a GUI
- <a href="https://github.com/ASura12/HTTP-WEB-Server">HTTP-WEB-Server</a>: HTTP web server written in Python
- <a href="https://github.com/ASura12/Backend-for-DeepTrace">Backend-for-DeepTrace</a>: backend for the DeepTrace project

## Skills

### Languages

<p><img src="https://skillicons.dev/icons?i=py,cpp,c,postgres&theme=dark&perline=12" alt="Python, C++, C, SQL" /></p>

### Backend and databases

<p><img src="https://skillicons.dev/icons?i=fastapi,postgres,mongodb,mysql,redis,docker,githubactions&theme=dark&perline=12" alt="FastAPI, PostgreSQL, MongoDB, MySQL, Redis, Docker, GitHub Actions" /></p>

`REST APIs` · `JWT auth` · `pytest` · `CI/CD`

### Networking and security

<p><img src="https://skillicons.dev/icons?i=linux&theme=dark&perline=12" alt="Linux" /></p>

`TCP/IP` · `IPv4/IPv6` · `VLANs` · `OSPF` · `ACLs` · `NAT` · `DNS` · `DHCP` · `Wireshark` · `Nmap` · `Scapy` · `Windows Server 2022` · `Active Directory` · `GPO`

### Tools

<p><img src="https://skillicons.dev/icons?i=git,github,vscode&theme=dark&perline=12" alt="Git, GitHub, VS Code" /></p>

`Cisco Packet Tracer` · `VMware`

## GitHub activity

<p align="center">
<img src="https://github-readme-stats.vercel.app/api?username=asura12&show_icons=true&theme=midnight-purple&hide_border=true" alt="GitHub stats" height="165" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=asura12&layout=compact&theme=midnight-purple&hide_border=true" alt="Top languages" height="165" />
</p>

## Contact

<p>
<a href="mailto:ashishpathak1205@gmail.com"><img src="https://img.shields.io/badge/Email-ashishpathak1205%40gmail.com-4c1d95?style=for-the-badge&labelColor=1e1b4b&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://www.linkedin.com/in/YOUR-LINKEDIN-USERNAME"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&labelColor=1e1b4b&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://github.com/asura12"><img src="https://img.shields.io/badge/GitHub-Follow-24292f?style=for-the-badge&labelColor=1e1b4b&logo=github&logoColor=white" alt="GitHub" /></a>
<a href="https://leetcode.com/u/YOUR-LEETCODE-USERNAME"><img src="https://img.shields.io/badge/LeetCode-Profile-FFA116?style=for-the-badge&labelColor=1e1b4b&logo=leetcode&logoColor=white" alt="LeetCode" /></a>
<a href="https://tryhackme.com/p/YOUR-TRYHACKME-USERNAME"><img src="https://img.shields.io/badge/TryHackMe-Profile-212C42?style=for-the-badge&labelColor=1e1b4b&logo=tryhackme&logoColor=white" alt="TryHackMe" /></a>
</p>

<img src="https://www.gitskins.com/readme-assets/resume-wave-footer.svg" width="100%" alt="" />

<sub>Résumé README · made with <a href="https://www.gitskins.com/github-profile-readme-generator?utm_source=github_readme&amp;utm_medium=readme&amp;utm_campaign=footer&amp;utm_content=asura12">GitSkins</a></sub>
