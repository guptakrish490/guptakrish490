 <!-- ═══════════════════════════════════════════════════════════════ -->
<!--                         HERO                                   -->
<!-- ═══════════════════════════════════════════════════════════════ -->

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=220&color=0:080B16,45:101B35,100:087F75&text=KRISH%20GUPTA&fontSize=58&fontColor=FFFFFF&fontAlignY=40&desc=ENGINEERING%20BEYOND%20THE%20SURFACE&descSize=14&descAlignY=62&animation=fadeIn" />

<br/>

<a href="https://readme-typing-svg.demolab.com">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&duration=2800&pause=900&color=14B8A6&center=true&vCenter=true&width=600&lines=Full-Stack+Developer;Backend-leaning+Engineer;Building+systems%2C+one+problem+at+a+time;Curious+about+what+happens+under+the+hood" />
</a>

<br/>

<p>
  <img src="https://img.shields.io/badge/CSE_UNDERGRAD-101B35?style=flat-square" />
  <img src="https://img.shields.io/badge/IIIT_SRI_CITY-101B35?style=flat-square" />
  <img src="https://img.shields.io/badge/OPEN_TO_OPEN_SOURCE-087F75?style=flat-square" />
</p>

<br/>

<a href="https://github.com/guptakrish490">
  <img src="https://img.shields.io/badge/GitHub-161B22?style=for-the-badge&logo=github&logoColor=FFFFFF" />
</a>
<a href="https://leetcode.com/u/MjsIZ2lfL7/">
  <img src="https://img.shields.io/badge/LeetCode-161B22?style=for-the-badge&logo=leetcode&logoColor=FFA116" />
</a>
<a href="https://www.linkedin.com/in/krish--gupta/">
  <img src="https://img.shields.io/badge/LinkedIn-161B22?style=for-the-badge&logo=linkedin&logoColor=0A66C2" />
</a>
<a href="mailto:guptakrish490@gmail.com">
  <img src="https://img.shields.io/badge/Email-161B22?style=for-the-badge&logo=gmail&logoColor=EA4335" />
</a>

<br/><br/>

<img src="https://komarev.com/ghpvc/?username=guptakrish490&style=flat-square&color=087F75&label=PROFILE+VIEWS" />

<br/><br/>

<sub>LEARN · BUILD · BREAK · DEBUG · REPEAT</sub>

</div>
<br/>

## `01 / SYSTEM.IDENTITY` 👨‍💻

```ts
const krish = {
  education: "B.Tech CSE @ IIIT Sri City",
  role: "Full-Stack Developer",
  focus: "Backend Engineering",

  interests: [
    "Backend Architecture",
    "Databases & Query Optimization",
    "Concurrency & Distributed Systems",
    "Search & Information Retrieval",
    "Infrastructure & Open Source"
  ],

  philosophy: "Understand the system. Then build it."
};
```

I'm a Computer Science undergraduate who enjoys building software across the stack, with a deeper interest in backend engineering.

I like working beyond the surface level — understanding how APIs, databases, workers, transactions, and asynchronous systems fit together. I care about writing software that doesn't just work, but handles failures, scales sensibly, and makes engineering sense.

Currently strengthening my backend fundamentals, exploring infrastructure, and building things that challenge me to think deeper.

<br/>


## 🚀 02 / SELECTED.WORK

### 🔍 NovaSearch
**A search engine built from the ground up.**

Built a search engine with a BFS-based web crawler, content processing pipeline, and PostgreSQL inverted index. Implemented BM25, TF-IDF, and Frequency Ranking, along with query-based sliding-window snippets.

Designed a PostgreSQL-backed crawl queue with concurrent background workers, safe URL claiming using `FOR UPDATE SKIP LOCKED`, and database optimizations.

Deployed the React frontend on Cloudflare Pages, with the API, worker, PostgreSQL, and Redis running through Docker Compose and Cloudflare Tunnel.

Benchmarks: ~9 ms average BM25 search time; ~2,400 requests/sec in an Autocannon API load test (10 connections, 30 seconds).

<p align="left">
  <img src="https://img.shields.io/badge/TypeScript-0B1720?style=for-the-badge&logo=typescript&logoColor=3178C6" />
  <img src="https://img.shields.io/badge/Fastify-0B1720?style=for-the-badge&logo=fastify&logoColor=FFFFFF" />
  <img src="https://img.shields.io/badge/React-0B1720?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/PostgreSQL-0B1720?style=for-the-badge&logo=postgresql&logoColor=4169E1" />
  <img src="https://img.shields.io/badge/Redis-0B1720?style=for-the-badge&logo=redis&logoColor=DC382D" />
  <img src="https://img.shields.io/badge/Docker-0B1720?style=for-the-badge&logo=docker&logoColor=2496ED" />
</p>

<p>
  <a href="https://novasearch-738.pages.dev/">Live Demo</a> ·
  <a href="https://github.com/guptakrish490/NovaSearch">Source Code</a>
</p>

---

### ⚡ FlowForge
**A fault-tolerant, concurrent background job processing system.**

Built a job processing system focused on reliability and concurrency, featuring PostgreSQL row locking, worker ownership, lease-based recovery, and automatic retries.

Benchmarked at approximately **415 jobs/sec**, up from 3.3 jobs/sec — roughly **125× improvement**.

<p align="left">
  <img src="https://img.shields.io/badge/TypeScript-0B1720?style=for-the-badge&logo=typescript&logoColor=3178C6" />
  <img src="https://img.shields.io/badge/Fastify-0B1720?style=for-the-badge&logo=fastify&logoColor=FFFFFF" />
  <img src="https://img.shields.io/badge/Node.js-0B1720?style=for-the-badge&logo=nodedotjs&logoColor=5FA04E" />
  <img src="https://img.shields.io/badge/PostgreSQL-0B1720?style=for-the-badge&logo=postgresql&logoColor=4169E1" />
</p>

<p>
  <a href="https://github.com/guptakrish490/FlowForge">Source Code</a>
</p>

---

### 🌍 Bloom & Roam
**Backend for a travel and community platform.**

Building a modular backend using TypeScript, Express, and PostgreSQL. Implemented registration, email OTP verification, JWT-based authentication, and cookie-based sessions with authentication middleware.

Email verification includes cryptographically generated OTPs, hashed storage, expiry, attempt limits, and transactional verification.

<p align="left">
  <img src="https://img.shields.io/badge/TypeScript-0B1720?style=for-the-badge&logo=typescript&logoColor=3178C6" />
  <img src="https://img.shields.io/badge/Node.js-0B1720?style=for-the-badge&logo=nodedotjs&logoColor=5FA04E" />
  <img src="https://img.shields.io/badge/Express-0B1720?style=for-the-badge&logo=express&logoColor=FFFFFF" />
  <img src="https://img.shields.io/badge/PostgreSQL-0B1720?style=for-the-badge&logo=postgresql&logoColor=4169E1" />
</p>

<p>
  <a href="https://github.com/guptakrish490/Bloom-Roam-server">Source Code</a>
</p>

---

### 📈 DevTrack Pro
**A full-stack developer productivity and progress tracking platform.**

Built 14+ REST APIs with authentication, refresh-token sessions, HTTP-only cookies, Zod validation, and rate limiting. Includes activity tracking, streaks, search, pagination, and a personalized dashboard.

<p align="left">
  <img src="https://img.shields.io/badge/React-0B1720?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Node.js-0B1720?style=for-the-badge&logo=nodedotjs&logoColor=5FA04E" />
  <img src="https://img.shields.io/badge/Express-0B1720?style=for-the-badge&logo=express&logoColor=FFFFFF" />
  <img src="https://img.shields.io/badge/MongoDB-0B1720?style=for-the-badge&logo=mongodb&logoColor=47A248" />
  <img src="https://img.shields.io/badge/Zod-0B1720?style=for-the-badge&logo=zod&logoColor=3E67B1" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-0B1720?style=for-the-badge&logo=tailwindcss&logoColor=06B6D4" />
</p>

<p>
  <a href="https://devtrackpro.vercel.app/">Live Demo</a> ·
  <a href="https://github.com/guptakrish490/DevTrack-Pro">Source Code</a>
</p>

---

### 🧠 CogniLab
**A platform for conducting structured psychology experiments.**

Developed a multi-trial experiment platform with anonymous participant sessions, timed workflows, browser calibration, reliability scoring, and researcher analytics. Built during the **BIT N BUILD '26 six-hour hackathon**.

<p align="left">
  <img src="https://img.shields.io/badge/React-0B1720?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Vite-0B1720?style=for-the-badge&logo=vite&logoColor=646CFF" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-0B1720?style=for-the-badge&logo=tailwindcss&logoColor=06B6D4" />
  <img src="https://img.shields.io/badge/Node.js-0B1720?style=for-the-badge&logo=nodedotjs&logoColor=5FA04E" />
  <img src="https://img.shields.io/badge/Express-0B1720?style=for-the-badge&logo=express&logoColor=FFFFFF" />
  <img src="https://img.shields.io/badge/MongoDB-0B1720?style=for-the-badge&logo=mongodb&logoColor=47A248" />
</p>

<p>
  <a href="https://novasearch-738.pages.dev/">Live Demo</a> ·
  <a href="https://github.com/guptakrish490/CogniLab">Source Code</a>
</p>

---


## `03 / TECHNOLOGY.STACK` ⚙️

<div align="center">

### LANGUAGES

<img src="https://skillicons.dev/icons?i=cpp,c,java,js,ts&theme=dark" />

<br/><br/>

### FRONTEND

<img src="https://skillicons.dev/icons?i=react,html,css,tailwind,vite&theme=dark" />

<br/><br/>

### BACKEND

<img src="https://skillicons.dev/icons?i=nodejs,express&theme=dark" />
<img src="https://cdn.simpleicons.org/fastify/FFFFFF" height="48" />

<br/><br/>

### DATABASES & INFRASTRUCTURE

<img src="https://skillicons.dev/icons?i=postgres,mongodb,mysql,redis,docker&theme=dark" />

<br/><br/>

### TOOLS

<img src="https://skillicons.dev/icons?i=git,github,vscode,postman&theme=dark" />

</div>

<br/>

### `CURRENTLY EXPLORING` 🔭

<div align="center">

<img src="https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white" />
<img src="https://img.shields.io/badge/Integration_Testing-6E56CF?style=for-the-badge" />
<img src="https://img.shields.io/badge/CI%2FCD-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
<img src="https://img.shields.io/badge/System_Design-00A98F?style=for-the-badge" />

</div>
</div>

<br/>

## `04 / BEYOND.CODE` 🌱

### IOTA — Technical Club

**Web Development Domain**

- Contributed to the development and deployment of the club's official website.
- Built major website features and worked on key technical projects for the club.
- Handled team coordination and project execution across collaborative initiatives.
- Led multiple team projects, coordinating development efforts and driving delivery.

### Open Source — freeCodeCamp

- Contributed to the Node.js curriculum.
- Improved the explanation of `globalThis` to make the concept clearer for learners.
- Contribution successfully merged.

<br/>

## 🧩 05 / PROBLEM.SOLVING

**Consistent practice. Stronger problem-solving fundamentals.**

- **200+ problems solved** on LeetCode
- Focus areas: Data Structures, Algorithms, Problem Solving
- Currently strengthening: Trees, Graphs, Dynamic Programming, and core algorithmic patterns

<p align="center">
  <a href="https://leetcode.com/u/MjsIZ2lfL7/">
    <img src="https://leetcard.jacoblin.cool/MjsIZ2lfL7?theme=dark&font=JetBrains%20Mono&ext=contest" alt="LeetCode Stats" />
  </a>
</p>

<p align="center">
  <a href="https://leetcode.com/u/MjsIZ2lfL7/">
    <img src="https://img.shields.io/badge/VIEW_LEETCODE_PROFILE-0B1720?style=for-the-badge&logo=leetcode&logoColor=FFA116" />
  </a>
</p>

## `06 / GITHUB.ACTIVITY` 📊

<div align="center">

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=guptakrish490&show_icons=true&hide_border=true&bg_color=0D1117&title_color=00D9B5&icon_color=00D9B5&text_color=C9D1D9&rank_icon=github" />

<img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=guptakrish490&layout=compact&hide_border=true&bg_color=0D1117&title_color=00D9B5&text_color=C9D1D9" />

<br/><br/>

<img width="90%" src="https://github-readme-streak-stats.herokuapp.com/?user=guptakrish490&hide_border=true&background=0D1117&ring=00D9B5&fire=00D9B5&currStreakLabel=00D9B5&sideLabels=C9D1D9&dates=888888" />

</div>

<br/>

## `07 / ROOTS` 🎓

**Indian Institute of Information Technology, Sri City**

B.Tech — Computer Science and Engineering · `2025–2029`

- CGPA: **8.35 / 10**
- Relevant coursework: DSA, Algorithms, OOP, Operating Systems, DBMS.

**Milestones**

| Achievement | |
|:--|:--|
| JEE Main | AIR 28,858 among 1.6M+ candidates |
| Dakshana | Selected for the one-year JDST scholarship among 650 students across India |
| NCC | 'A' Certificate |

<br/>

## `08 / CONTRIBUTION.GRAPH` 🐍

<div align="center">

<img src="https://raw.githubusercontent.com/guptakrish490/guptakrish490/output/github-contribution-grid-snake-dark.svg" width="100%" alt="Contribution graph snake animation" />

</div>

<br/>

## `09 / CONNECT` 🤝

<div align="center">

<a href="https://github.com/guptakrish490">
<img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
</a>
<a href="https://www.linkedin.com/in/krish--gupta/">
<img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>
<a href="mailto:guptakrish490@gmail.com">
<img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" />
</a>
<a href="https://leetcode.com/u/MjsIZ2lfL7/">
<img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" />
</a>

<br/><br/>

**Open to interesting projects, open-source contributions, and meaningful collaborations.**

<br/>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=140&color=0:00C9A7,50:123B52,100:080B16&section=footer&text=while%20(alive)%20%7B%20learn()%3B%20build()%3B%20repeat()%3B%20%7D&fontSize=18&fontColor=FFFFFF&fontAlignY=65" />

</div>
