<div align="center">

<img src="assets/header.svg" width="100%" alt="Bruno Resende Silva, Frontend-focused Full-Stack Developer. An interface builds itself from wireframe to design to interaction." />

</div>

# 👋 Hi there

I'm Bruno Resende Silva, a frontend-focused full-stack developer. I build the screens people use to run their business and their money, and the systems underneath them.

> "Talk is cheap. Show me the code." — Linus Torvalds

# 🚀 What I do

**Tech Lead at [Sommus](https://github.com/sommus).** I lead the frontend architecture and UI design of SommusGestor, a cloud ERP used by companies across Brazil. Over the years I've shipped 100+ features on it, from bank reconciliation to the SPED tax filings every Brazilian company has to submit.

**Frontend Engineer at Scale AI.** On Outlier, I review, test and correct frontend code written by AI models, so they learn what good frontend code looks like.

**Plug4IA.** I own the releases of WhatsApp AI agents that let companies ask about their sales, finance and stock by chat.

**Before that**, at Mobilus, I built the front-end of AGF+, an investment app that grew past **1M users**, and Suppe, an event app with **200k+**.

# 📌 Featured projects

| | Project | What it does | Stack |
|---|---|---|---|
| 🤖 | [**bruno-agent-pipeline**](https://github.com/resende-bruno/bruno-agent-pipeline) | Send a coding task from my phone; a gateway agent refines it and dispatches it to a sandboxed coding agent on my dev machine. The diff comes back and I commit by hand. I use it every day. | `Docker` `PowerShell` `SSH` `Claude Code` |
| 📐 | [**simp-file-builder**](https://github.com/resende-bruno/simp-file-builder) | Python library [on PyPI](https://pypi.org/project/simp-file-builder/) that writes native Software Ideas Modeler files. The format is undocumented, so I worked it out from saved files. | `Python` `XML` `PyPI` |
| 🌎 | **SpeakSphere** *(in progress)* | Language and community app for newcomers to Canada. User research and a 15-screen high-fidelity prototype; now turning it into a real app. | `Figma` `UX research` |
| 📈 | **AGF+** *(work project, Mobilus)* | Investment app that grew past 1M users. I built the front-end and the sync of users' B3 stock portfolios. | `Flutter` `Node.js` |

# 🎨 How I build

I start from what the person is trying to get done, design the flow, then build it with the empty, loading and error states that usually get skipped.

I work AI-first with guardrails: agents draft, and I review every line before it ships. This is the pipeline I use for that:

```mermaid
flowchart LR
    A["📱 Task from my phone"] --> B["Gateway agent<br/>refines it, I confirm"]
    B --> C["Sandboxed coding agent<br/>Docker, on my dev machine"]
    C --> D["Uncommitted diff<br/>and logs"]
    D --> E(["I review and commit"])
```

# 🧪 Right now

- 🧠 Building a neural network from scratch, to understand what's under the tools
- 📱 Turning **SpeakSphere** from a Figma prototype into a real app

# 💻 Tech Stack

<div align="center">

![TypeScript](https://img.shields.io/badge/TypeScript-1b0f38?style=for-the-badge&logo=typescript&logoColor=C4AAFF)
![JavaScript](https://img.shields.io/badge/JavaScript-1b0f38?style=for-the-badge&logo=javascript&logoColor=C4AAFF)
![Vue.js](https://img.shields.io/badge/Vue.js-1b0f38?style=for-the-badge&logo=vuedotjs&logoColor=C4AAFF)
![Nuxt](https://img.shields.io/badge/Nuxt-1b0f38?style=for-the-badge&logo=nuxt&logoColor=C4AAFF)
![Angular](https://img.shields.io/badge/Angular-1b0f38?style=for-the-badge&logo=angular&logoColor=C4AAFF)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-1b0f38?style=for-the-badge&logo=tailwindcss&logoColor=C4AAFF)
![HTML5](https://img.shields.io/badge/HTML5-1b0f38?style=for-the-badge&logo=html5&logoColor=C4AAFF)
![CSS](https://img.shields.io/badge/CSS-1b0f38?style=for-the-badge&logo=css&logoColor=C4AAFF)
![Figma](https://img.shields.io/badge/Figma-1b0f38?style=for-the-badge&logo=figma&logoColor=C4AAFF)
<br/>
![C#](https://img.shields.io/badge/C%23-1b0f38?style=for-the-badge&logo=dotnet&logoColor=C4AAFF)
![.NET](https://img.shields.io/badge/.NET-1b0f38?style=for-the-badge&logo=dotnet&logoColor=C4AAFF)
![Python](https://img.shields.io/badge/Python-1b0f38?style=for-the-badge&logo=python&logoColor=C4AAFF)
![FastAPI](https://img.shields.io/badge/FastAPI-1b0f38?style=for-the-badge&logo=fastapi&logoColor=C4AAFF)
![Node.js](https://img.shields.io/badge/Node.js-1b0f38?style=for-the-badge&logo=nodedotjs&logoColor=C4AAFF)
![MySQL](https://img.shields.io/badge/MySQL-1b0f38?style=for-the-badge&logo=mysql&logoColor=C4AAFF)
<br/>
![React Native](https://img.shields.io/badge/React%20Native-1b0f38?style=for-the-badge&logo=react&logoColor=C4AAFF)
![Flutter](https://img.shields.io/badge/Flutter-1b0f38?style=for-the-badge&logo=flutter&logoColor=C4AAFF)
<br/>
![Claude](https://img.shields.io/badge/Claude-1b0f38?style=for-the-badge&logo=claude&logoColor=C4AAFF)
![LangGraph](https://img.shields.io/badge/LangGraph-1b0f38?style=for-the-badge&logo=langgraph&logoColor=C4AAFF)
![Docker](https://img.shields.io/badge/Docker-1b0f38?style=for-the-badge&logo=docker&logoColor=C4AAFF)
![AWS](https://img.shields.io/badge/AWS-1b0f38?style=for-the-badge)
![Git](https://img.shields.io/badge/Git-1b0f38?style=for-the-badge&logo=git&logoColor=C4AAFF)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-1b0f38?style=for-the-badge&logo=githubactions&logoColor=C4AAFF)

</div>

<!-- Activity card: shows 0 until "Include private contributions" is on in GitHub settings. Turn that on, check the card shows your real streak, then delete this comment line and the closing one below.

# 📊 Activity

<div align="center">

<img src="https://streak-stats.demolab.com?user=resende-bruno&hide_border=true&background=1B0F38&ring=A779FF&fire=B794FF&currStreakLabel=D9C9FF&sideLabels=D9C9FF&dates=9A8BB8&stroke=3B2A5E&currStreakNum=FFFFFF&sideNums=FFFFFF" alt="GitHub contribution streak" />

</div>

-->

# 🌐 Socials

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-1b0f38?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHZpZXdCb3g9JzAgMCAyNCAyNCc%2BPHBhdGggZmlsbD0nI0M0QUFGRicgZD0nTTIwLjQ1IDIwLjQ1aC0zLjU2di01LjU3YzAtMS4zMy0uMDItMy4wNC0xLjg1LTMuMDQtMS44NSAwLTIuMTQgMS40NS0yLjE0IDIuOTR2NS42N0g5LjM0VjloMy40MXYxLjU2aC4wNWMuNDgtLjkgMS42NC0xLjg1IDMuMzctMS44NSAzLjYgMCA0LjI3IDIuMzcgNC4yNyA1LjQ2djYuMjh6TTUuMzQgNy40M2EyLjA2IDIuMDYgMCAxIDEgMC00LjEzIDIuMDYgMi4wNiAwIDAgMSAwIDQuMTN6TTcuMTIgMjAuNDVIMy41NlY5aDMuNTZ2MTEuNDV6TTIyLjIyIDBIMS43N0MuNzkgMCAwIC43NyAwIDEuNzN2MjAuNTRDMCAyMy4yMy43OSAyNCAxLjc3IDI0aDIwLjQ1Yy45OCAwIDEuNzgtLjc3IDEuNzgtMS43M1YxLjczQzI0IC43NyAyMy4yIDAgMjIuMjIgMHonLz48L3N2Zz4%3D)](https://www.linkedin.com/in/resendebruno365)
[![PyPI](https://img.shields.io/badge/PyPI-simp--file--builder-1b0f38?style=for-the-badge&logo=pypi&logoColor=C4AAFF)](https://pypi.org/project/simp-file-builder/)

</div>
