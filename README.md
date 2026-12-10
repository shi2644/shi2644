<div align="center">
  <img src="https://raw.githubusercontent.com/shi2644/shi2644/main/assets/banner.svg" width="100%" alt="Cason Skye — MSc CIE at CUHK-Shenzhen, ex-Huawei and Hikvision" />
</div>

<div align="center">
  <sub><a href="#education">Education</a> · <a href="#experience">Experience</a> · <a href="#projects">Projects</a> · <a href="#toolbox">Toolbox</a> · <a href="#contact">Contact</a></sub>
</div>

## About

MSc student in Computer and Information Engineering at CUHK-Shenzhen. Before grad school I spent two years as a test engineer at Huawei and Hikvision, building automation tooling and, at Hikvision, an ML pipeline for camera-trigger validation.

Now I build LLM applications end to end — product definition, agent orchestration, and the evaluation that shows whether it actually works.

**Open to 2027 summer internships** in LLM application and agent engineering.

## Education

**The Chinese University of Hong Kong, Shenzhen**<br/>
MSc, Computer and Information Engineering · `2026 – 2028 (expected)`

**Taiyuan University of Technology**<br/>
B.Eng., Software Engineering · `2020 – 2024` · GPA 3.87 · 211 university

## Experience

**Hikvision** · Test Development Engineer<br/>
`Aug 2025 – Jun 2026`

- Built a board-level automation test framework for embedded Linux interfaces: a wrapper over Python `unittest`, UART and SSH transports, and a business-semantic API layer that decouples test cases from the framework.
- Contributed to an ML validation pipeline for PIR-triggered cameras: a PyTorch temporal model over full-day footage predicts when a capture should fire, then compares against actual trigger timestamps to flag missed and extra captures.

**Huawei** · Test Engineer<br/>
`Jun 2024 – Aug 2025`

- Wrote a Python packet-capture parser and validator that was merged into the test environment and exposed as an internal API.
- Authored 100+ test cases and found 40+ defects; the module I owned entered the live network with zero defects.
- Took ~40% of the test scope on a live-network upgrade project, delivered and implemented the hardware and software upgrade plan, and supported end-to-end integration across teams.

## Projects

<table>
<tr>
<td width="40%" align="center" valign="middle">
  <a href="https://github.com/shi2644/MailKit"><img src="https://raw.githubusercontent.com/shi2644/MailKit/main/docs/assets/showcase/v1/page_01.png" width="148" alt="MailKit — welcome screen" /></a>
  <a href="https://github.com/shi2644/MailKit"><img src="https://raw.githubusercontent.com/shi2644/MailKit/main/docs/assets/showcase/v1/page_06.png" width="148" alt="MailKit — inbox" /></a>
</td>
<td width="60%" valign="top">
<h3><a href="https://github.com/shi2644/MailKit">MailKit</a> · AI email gatekeeper</h3>
<p>Reads every incoming email, surfaces only what actually needs action, archives the rest, and turns deadlines into calendar events.</p>
<ul>
<li>LLM triage on DeepSeek — prompt + few-shot, JSON-schema repair, caching, traceable reasoning</li>
<li>Agent orchestration — the model only routes; seven whitelisted handlers execute</li>
<li>Regression evaluation across eight agent categories</li>
<li>15-page WeChat mini program on FastAPI + PostgreSQL + Redis + Docker</li>
</ul>
<p><a href="https://github.com/shi2644/MailKit"><strong>Repository</strong></a> · <code>Python</code> <code>FastAPI</code> <code>PostgreSQL</code> <code>Redis</code> <code>Docker</code></p>
</td>
</tr>
</table>

## Toolbox

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

## Contact

<div align="center">

[![Email](https://img.shields.io/badge/Email-226010142@link.cuhk.edu.cn-0EA5E9?style=flat-square&logo=minutemailer&logoColor=white)](mailto:226010142@link.cuhk.edu.cn)
[![GitHub](https://img.shields.io/badge/GitHub-shi2644-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/shi2644)

<sub>Shenzhen · open to 2027 summer internships</sub>

</div>
