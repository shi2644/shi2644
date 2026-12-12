<div align="center">
  <img src="https://raw.githubusercontent.com/shi2644/shi2644/main/assets/banner.svg" width="100%" alt="Cason Skye — MSc CIE at CUHK-Shenzhen, ex-Huawei and Hikvision" />
</div>

<div align="center">
  <sub><a href="#about">About</a> · <a href="#education">Education</a> · <a href="#experience">Experience</a> · <a href="#projects">Projects</a> · <a href="#stack">Stack</a> · <a href="#contact">Contact</a></sub>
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
<td width="34%" align="center" valign="middle">
  <a href="https://github.com/shi2644/MailKit"><img src="https://raw.githubusercontent.com/shi2644/MailKit/main/docs/assets/showcase/v1/page_06.png" width="170" alt="MailKit — inbox" /></a>
</td>
<td width="66%" valign="top">
<h3><a href="https://github.com/shi2644/MailKit">MailKit</a> · AI email gatekeeper</h3>
<p>Reads every incoming email, surfaces only what actually needs action, archives the rest, and turns deadlines into calendar events.</p>
<ul>
<li>LLM triage on DeepSeek — prompt + few-shot, JSON-schema repair, caching, traceable reasoning</li>
<li>Agent orchestration — the model only routes; seven whitelisted handlers execute</li>
<li>Regression evaluation across eight agent categories</li>
<li>15-page WeChat mini program on FastAPI + PostgreSQL + Redis + Docker</li>
</ul>
<p><a href="https://github.com/shi2644/MailKit"><strong>Repository</strong></a></p>
</td>
</tr>
<tr>
<td width="34%" align="center" valign="middle">
  <a href="https://github.com/shi2644/thermal-trigger-defect-detection"><img src="https://raw.githubusercontent.com/shi2644/thermal-trigger-defect-detection/main/outputs/figures/prediction_timeline_EU-02.png" width="170" alt="Thermal trigger defect detection" /></a>
</td>
<td width="66%" valign="top">
<h3><a href="https://github.com/shi2644/thermal-trigger-defect-detection">Thermal Trigger Defect Detection</a> · PIR trigger QA</h3>
<p>Reproduction of an industrial thermal-camera pipeline: sliding-window model plus ±2s event matching, producing missed / false trigger lists.</p>
<ul>
<li>50-dim features + GBDT; lightweight CNN + LSTM / Mean</li>
<li>Per-device median/IQR normalization; whole-country OOD test</li>
<li>Missed 5.71% / false 19.51% on synthetic business eval</li>
<li>5,748 windows across 12 devices / 4 countries</li>
</ul>
<p><a href="https://github.com/shi2644/thermal-trigger-defect-detection"><strong>Repository</strong></a></p>
</td>
</tr>
</table>

## Stack

**Languages** — Python, C++<br/>
**ML & serving** — PyTorch, FastAPI<br/>
**Data & infrastructure** — PostgreSQL, Redis, Docker, Linux, Git

## Contact

<div align="center">

Shenzhen · [shihaoyu202509@163.com](mailto:shihaoyu202509@163.com) · [github.com/shi2644](https://github.com/shi2644)

</div>
