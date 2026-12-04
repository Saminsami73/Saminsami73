<div align="center">

<!-- HEADER BANNER — capsule-render (actively maintained, Vercel-hosted) -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:0a2a4a,100:00ffe7&height=180&section=header&text=Samin%20Sami&fontSize=55&fontAlignY=38&animation=fadeIn&fontColor=ffffff" alt="header banner" />

### Creative 3D Web & AI Engineer · Dhaka, Bangladesh

<!-- BADGES ROW — plain shields.io badges only (no unverified logo slugs) -->
<img src="https://img.shields.io/badge/Profile%20Status-Active-00b894?style=for-the-badge" alt="Active" />
<img src="https://img.shields.io/badge/Based%20in-Dhaka%2C%20Bangladesh-0984e3?style=for-the-badge" alt="Location" />
<img src="https://img.shields.io/badge/Industry%20Since-2018-ffb703?style=for-the-badge" alt="Industry since 2018" />
<img src="https://komarev.com/ghpvc/?username=Saminsami73&style=for-the-badge&color=00b894&label=PROFILE+VIEWS" alt="Profile views counter" />

<br/><br/>

[![GitHub](https://img.shields.io/badge/GitHub-Saminsami73-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Saminsami73)
[![Contra](https://img.shields.io/badge/Contra-saminsami-FF5C00?style=for-the-badge)](https://contra.com/saminsami/work)
[![Zenodo DOI](https://img.shields.io/badge/Zenodo-DOI%20Published-1682D4?style=for-the-badge)](https://doi.org/10.5281/zenodo.23554876)
[![Email](https://img.shields.io/badge/Email-samin.sami%4010x.ai-333333?style=for-the-badge&logo=maildotru&logoColor=white)](mailto:samin.sami@10x.ai)

</div>

---

## 👤 About Me

I'm **Samin Yasar Al Sami**, known professionally as **Samin Sami** — a Creative 3D Web & AI Engineer based in **Dhaka, Bangladesh**. I'm the current Lead Developer at **Open Network**, and I've been active in the tech industry, working with a variety of clients and organisations, **since 2018**.

My work sits at the intersection of disciplines that don't usually meet: bare-metal assembly and synthetic biology, erasure-coded networking math and in-flight data persistence, real-time 3D graphics and public infrastructure for disaster response. I like problems that make people say *"wait, that shouldn't be possible."*

This isn't a self-written claim sitting in isolation — every statement below links to an external, independently hosted, and independently dated record: a research DOI, a rated freelance marketplace profile, or a public GitHub repository with its own commit and release history. Follow any link to verify it directly.

---

## 🕰️ Professional Timeline

| Year | Milestone | Verifiable Source |
|---|---|---|
| **2018** | Began active professional work in the tech industry, taking on client and organisational projects | [Contra profile bio](https://contra.com/saminsami/work) |
| **2018 – Present** | Continuous freelance and contract engineering work across web, systems, and applied research | [Contra project history](https://contra.com/saminsami/work) · [Contra reviews (5.0 rating)](https://contra.com/saminsami/reviews) |
| **Ongoing** | Lead Developer, Open Network | Cited in [Contra "About"](https://contra.com/saminsami/about) |
| **Recent** | Published peer-indexed research via Zenodo (CERN's open research archive) | [DOI 10.5281/zenodo.23554876](https://doi.org/10.5281/zenodo.23554876) |
| **Recent** | Public GitHub repositories with full, inspectable commit history | [github.com/Saminsami73](https://github.com/Saminsami73) |

> **A note on verification:** GitHub's own "joined" date reflects when this account was created on the platform — not when my engineering career began. The two are different things, and I'd rather be precise about that than let a platform date stand in for a career date. The 2018 start of my professional work is documented independently on Contra (a verified, rated freelance marketplace used by companies to vet contractors) rather than asserted here alone. If you want to confirm it yourself, the Contra link above is the primary source.

---

## 🔬 Flagship Projects

### 🧬 [SaminOS — 512-Byte OS Stored in a Single DNA Molecule](https://github.com/Saminsami73/SaminOS_DNA)

A 16-bit x86 bare-metal operating system that fits inside 512 bytes — the exact size of a Master Boot Record. Using a 2-bit-per-nucleotide encoding scheme, the compiled binary maps to exactly 2,048 DNA base pairs: the length of a single bacterial gene, meaning the OS can exist as one continuous, unfragmented DNA molecule.

**What it does:**
- Interactive CLI shell (`samin>`) with a live prompt, keystroke buffering, and backspace editing
- Reads the motherboard's real-time clock via BIOS interrupt `0x1A` and displays local Dhaka time (GMT+6)
- Six working commands: `help`, `info`, `time`, `say`, `cls`, `reboot`
- Maps to real restriction-enzyme recognition sites — enzymes like SmaI/XmaI, NsiI, and AgeI/SalI can physically cut specific functions (boot signature, keyboard handler, a "Dhaka" ASCII marker) out of the DNA strand
- Full Python toolchain (`samin_dna_tools.py`) for two-way binary ↔ DNA conversion

**Sources (all independently hosted):**
- Research record with DOI: [doi.org/10.5281/zenodo.23554876](https://doi.org/10.5281/zenodo.23554876)
- Code repository: [github.com/Saminsami73/SaminOS_DNA](https://github.com/Saminsami73/SaminOS_DNA)
- 61-page technical guidebook (PDF, in-repo): [SaminOS_Complete_Guidebook.pdf](https://github.com/Saminsami73/SaminOS_DNA/blob/main/SaminOS_Complete_Guidebook.pdf)
- Research paper v2 (PDF, in-repo): [SaminOS_Research_Paper_v2.pdf](https://github.com/Saminsami73/SaminOS_DNA/blob/main/SaminOS_Research_Paper_v2.pdf)
- Project writeup: [contra.com/p/7UqAlAWr](https://contra.com/p/7UqAlAWr-samin-os-a-full-operating-system)

---

### 🌐 [ALS SubZero — In-Flight Network Memory Filesystem](https://github.com/Saminsami73/als-subzero)

A filesystem that stores files inside network packets in transit — not on a disk, SSD, or USB drive. As long as the packets keep moving through fibre and routers, the data exists. **ALS** stands for *Al Sami* — the first three letters of the surname *Yasar AL Sami*.

**What it does:**
- Erasure coding using Galois field (GF(256)) arithmetic and Cauchy generator matrices
- CRC32C integrity checks on every reconstructed file
- 20/20 automated tests passing; tolerates 10% simulated packet loss
- 21 pages of hand-solved mathematical proofs (Gauss-Jordan inversion, field arithmetic) included as a scanned PDF alongside the formal paper

**Sources:**
- Code repository (paper + handwritten proofs included): [github.com/Saminsami73/als-subzero](https://github.com/Saminsami73/als-subzero)

---

### 📡 [KUTNI MCC470 — Bangladesh National Cellular Digital Twin](https://tower-map-pulse.base44.app)

A live infrastructure-intelligence platform built on **8,600 verified physical cell towers** across Bangladesh (Grameenphone, Robi, Banglalink, TeleTalk — MCC 470), built to address a real problem: during monsoon floods in Sylhet, Sunamganj, and Feni, people with basic feature phones (no GPS, no data) cannot share their location with emergency responders.

**What it does:**
- Lets a rescue dispatcher triangulate a caller's approximate location from the Location Area Code and Cell ID shown on any basic phone's diagnostic screen, using the Haversine formula against real tower coordinates
- Generates a bilingual (English + Bengali) field dispatch sheet with compass bearings for boat crews
- Identifies 1,000+ locations where competing carriers built towers within 250 metres of each other, and estimates the annual savings (in BDT) from shared infrastructure
- Analyses 4G/3G/2G coverage along Bangladesh's four major highway corridors (N1, N2, N5, N8)
- Includes an in-browser WebAssembly x86 sandbox that boots real operating systems (KolibriOS, BusyBox) for offline diagnostics

**Sources:**
- Live platform: [tower-map-pulse.base44.app](https://tower-map-pulse.base44.app)
- Project writeup: [contra.com/p/qUlEWm36](https://contra.com/p/qUlEWm36-kutni-mcc470-bangladesh-national-cellular)

---

### 📊 [SaaS-Math — Mathematical SaaS Reference](https://github.com/Saminsami73/SaaS-Math)

A self-contained LaTeX reference document covering the core formulas needed before starting a SaaS business: recurring revenue, customer acquisition cost, churn, retention, conversion, and pricing — with both handwritten and typeset digital versions included.

- Repository: [github.com/Saminsami73/SaaS-Math](https://github.com/Saminsami73/SaaS-Math)

---

### 💻 Browser-Native Operating Systems

| Project | Description | Link |
|---|---|---|
| **Win95 in Browser** | A functioning recreation of Windows 95 running entirely in a browser tab | [win95bysamin.netlify.app](https://win95bysamin.netlify.app) |
| **AetherOS** | An AI-agent-driven OS environment running from a single HTML file | [aetherosbysamin.netlify.app](https://aetherosbysamin.netlify.app) |

---

### 🧠 Additional Published Work

| Project | Description | Link |
|---|---|---|
| **Face Detection HUD** | Client-side-only ML: 68-point facial landmarks, age/gender estimation, live emotion scoring for multiple faces in one frame | [codepen.io/saminSalma](https://codepen.io/saminSalma/pen/ogZwEpp) |
| **Neon Flow 3D** | Three.js/WebGL custom GLSL shaders animating neon colour maps across a 3D human figure | [jsfiddle.net/Saminsami](https://jsfiddle.net/Saminsami/dz1p0ws6/1) |
| **LONGWAVE UV Cabinet** | Interactive UV-fluorescence simulator toggling between 5500K daylight and 365nm longwave UV | [samincollection2.netlify.app](https://samincollection2.netlify.app/fluorspar/) |

---

## 🛠️ Technical Skills

<div align="center">

**Core & Systems**
<img src="https://img.shields.io/badge/x86%20Assembly-Bare--Metal-003366?style=flat-square" alt="x86 Assembly" />
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" />
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />

**Web & 3D**
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
<img src="https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js" />
<img src="https://img.shields.io/badge/WebGL-990000?style=flat-square" alt="WebGL" />
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
<img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
<img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />

**AI, Data & Math**
<img src="https://img.shields.io/badge/WebAssembly-654FF0?style=flat-square&logo=webassembly&logoColor=white" alt="WebAssembly" />
<img src="https://img.shields.io/badge/Client--Side%20ML-Face%20%26%20Emotion%20Detection-00b894?style=flat-square" alt="Client-side ML" />
<img src="https://img.shields.io/badge/Galois%20Field%20GF(256)-Erasure%20Coding-4a4e69?style=flat-square" alt="Galois Field math" />
<img src="https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white" alt="LaTeX" />

</div>

---

## 📈 GitHub Stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=Saminsami73&show_icons=true&theme=tokyonight&bg_color=0d1117&title_color=00ffe7&icon_color=00ffe7&text_color=ffffff&border_color=30363d&hide_border=false&count_private=true" alt="GitHub Stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Saminsami73&layout=compact&theme=tokyonight&bg_color=0d1117&title_color=00ffe7&text_color=ffffff&border_color=30363d" alt="Top Languages" />

<br/>

<img src="https://streak-stats.demolab.com/?user=Saminsami73&theme=tokyonight&background=0d1117&ring=00ffe7&fire=00ffe7&currStreakLabel=00ffe7&border=30363d" alt="GitHub Streak" />

</div>

> These stat cards are generated live by [github-readme-stats](https://github.com/anuraghazra/github-readme-stats) and [github-readme-streak-stats](https://github.com/DenverCoder1/github-readme-streak-stats), two widely used open-source services (70k+ and 7k+ stars respectively). If a card fails to render, it's almost always temporary upstream rate-limiting on their free hosting tier — refreshing the page or waiting a few minutes resolves it. This is a known, documented limitation of these third-party services, not a broken link.

---

## 🌐 Verified External Profiles

Every entry below is hosted on an independent platform that Google and other search engines crawl and index on their own — none of this is self-hosted content.

| Platform | What It Confirms | Link |
|---|---|---|
| **GitHub** | Public code, commit history, releases | [github.com/Saminsami73](https://github.com/Saminsami73) |
| **Contra** (freelance marketplace) | Verified professional profile, 5.0 rating, dated project history, "since 2018" bio statement | [contra.com/saminsami](https://contra.com/saminsami/work) |
| **Zenodo** (CERN's open research repository) | DOI-registered, timestamped research publication | [doi.org/10.5281/zenodo.23554876](https://doi.org/10.5281/zenodo.23554876) |
| **Personal Website** | Portfolio and direct professional contact | [saminsami.tech](https://saminsami.tech) |
| **Direct Email** | Primary professional contact | [samin.sami@10x.ai](mailto:samin.sami@10x.ai) |

---

## 📄 Research & Written Work

| Title | Format | Link |
|---|---|---|
| SaminOS: 512-Byte Bare-Metal OS and 2,048 bp Synthetic DNA Genome | Zenodo research record (DOI) | [doi.org/10.5281/zenodo.23554876](https://doi.org/10.5281/zenodo.23554876) |
| SaminOS Complete Guidebook (61 pages) | PDF | [In repository](https://github.com/Saminsami73/SaminOS_DNA/blob/main/SaminOS_Complete_Guidebook.pdf) |
| ALS SubZero: Dynamic Delay-Line Network Memory Filesystem with Erasure-Coded Flight Persistence | Research paper + handwritten proofs (PDF) | [In repository](https://github.com/Saminsami73/als-subzero) |
| SaaS Formulas: A Practical Reference | LaTeX / PDF | [In repository](https://github.com/Saminsami73/SaaS-Math) |

---

## 📬 Contact

<div align="center">

[![Email](https://img.shields.io/badge/Email-samin.sami%4010x.ai-333333?style=for-the-badge)](mailto:samin.sami@10x.ai)
[![Website](https://img.shields.io/badge/Website-saminsami.tech-0984e3?style=for-the-badge)](https://saminsami.tech)
[![Hire on Contra](https://img.shields.io/badge/Hire%20Me-Contra-FF5C00?style=for-the-badge)](https://contra.com/saminsami/work)

</div>

---

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:00ffe7,50:0a2a4a,100:0d1117&height=100&section=footer" alt="footer" />

**Samin Yasar Al Sami** · Creative 3D Web & AI Engineer · Dhaka, Bangladesh

</div>
