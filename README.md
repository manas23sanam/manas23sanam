<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=26&duration=3500&pause=1200&color=7C6FF6&center=true&vCenter=true&width=600&repeat=true&lines=Hey%2C+I'm+Manas+Ranjan+%F0%9F%91%8B" alt="Hey, I'm Manas Ranjan" />

**ECE '28 @ BIT Mesra** · Edge AI, Computer Vision & AI Agents · Intern [@ e-Yantra, IIT Bombay](#-experience) · Founder [@ Riyoshi](#-experience) · Building [Manas AI](#-manas-ai--multi-agent-swarm-orchestrator)

<a href="https://github.com/manas23sanam"><img src="https://img.shields.io/badge/@manas23sanam-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>
<a href="mailto:manasfio20@gmail.com"><img src="https://img.shields.io/badge/manasfio20@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://www.linkedin.com/in/manas-ranjan-9b74b4320/"><img src="https://img.shields.io/badge/manas--ranjan-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<img src="https://komarev.com/ghpvc/?username=manas23sanam&style=flat-square&color=7C6FF6&label=Profile+views" alt="Profile views" />

</div>

---

### 🌱 About me

```python
manas = {
    "studying": "B.Tech ECE @ BIT Mesra (2024 – 2028)",
    "building": [
        "Manas AI — turns one complex goal into a live, validated agent swarm",
        "A smart fitness mirror — real-time pose & depth sensing on edge hardware",
    ],
    "working_on": ["multi-agent orchestration", "edge computer vision", "pose estimation", "on-device inference"],
    "contributes_to": ["kubernetes/minikube", "fossasia/voxbento", "fossasia/visdom", "kubernetes/website"],
    "founded": "Riyoshi — salon discovery & booking, 500+ active users",
}
```

<p>
<img src="https://img.shields.io/badge/Focus-Edge%20AI-7C6FF6?style=flat-square" />
<img src="https://img.shields.io/badge/Focus-Computer%20Vision-7C6FF6?style=flat-square" />
<img src="https://img.shields.io/badge/Building-Manas%20AI%20%C2%B7%20Agent%20Swarms-7C6FF6?style=flat-square" />
<img src="https://img.shields.io/badge/Hardware-Verilog%20%2F%20Digital%20Design-5A67D8?style=flat-square" />
<img src="https://img.shields.io/badge/Open%20Source-CNCF%20%C2%B7%20FOSSASIA-4A5568?style=flat-square" />
<img src="https://img.shields.io/badge/Founder-Riyoshi-4A5568?style=flat-square" />
</p>

---

## 🛠️ Works

### ⭐ Featured Projects

#### 🧠 [Manas AI](https://github.com/manas23sanam/manas-ai) — Multi-Agent Swarm Orchestrator
<sub>**Plan · Delegate · Execute · Validate · Synthesize** — turn one complex goal into a live, durable, validated agent swarm · Co-built with [Anshu Aman](https://github.com/mightbeanshuu)</sub>

- A **planner** breaks the goal into a task **DAG**; **workers** run ready tasks in parallel, **validators** request focused revisions, and a **synthesizer** writes the final answer — every event rendered live in a **React Flow** graph.
- **Low / Auto / Max modes** set DAG size (1–8 tasks), revision budget and context caps; mode-specific budgets keep prompt growth bounded as the swarm scales.
- **Durable by design:** **Temporal** runs orchestration outside the HTTP process; **Redis** holds run state, replayable events and per-user rate limits.
- **Real-time telemetry:** swarm events go to **Kafka**; a separate **Go** consumer exports **Prometheus** metrics and fans events out over **gRPC** streaming and **WebSocket**, with SSE as an automatic fallback.
- **Researcher agents** run bounded **Firecrawl** web searches and cite their sources; attachments (text, public GitHub repos, images via **Cloudinary** + a vision model) enter as untrusted context.
- **Production-shaped:** Better Auth sessions on PostgreSQL, **Stripe** Free/Pro billing with signed webhooks, **Zod**-validated LLM outputs, and a read-only **MCP server** so Claude Code or Codex can pull finished deliverables.

`Next.js` · `TypeScript` · `Temporal` · `Redis` · `Kafka` · `Go` · `gRPC` · `WebSocket` · `PostgreSQL` · `Stripe` · `Vercel AI SDK` · `OpenRouter` · `MCP` · `Docker`

#### 🪞 [Mirage](https://github.com/manas23sanam/mirage-frontend) — Depth-Sensing Physiotherapy Coach

- An **Intel RealSense D435** feeds **MediaPipe** pose tracking through a local camera bridge, which streams joint angles over **WebSocket** to a FastAPI + PostgreSQL backend and a Next.js 14 client.
- Live form scoring, rep counting and corrective feedback across **five rehab exercises**.
- JWT auth and per-session progress history.

`Intel RealSense D435` · `MediaPipe` · `WebSocket` · `FastAPI` · `PostgreSQL` · `Next.js 14` · `JWT`

#### 🏋️ [Miraze](https://github.com/manas23sanam/eyantra_miraze) — Smart-Mirror Exercise Form Tracker
<sub>Built at **e-Yantra, IIT Bombay** · Training data & pipeline: [EYANTRAIITB](https://github.com/manas23sanam/EYANTRAIITB)</sub>

- Real-time **3D exercise and physiotherapy form tracker** using an Intel RealSense depth camera plus MediaPipe pose estimation.
- Runs on a **Raspberry Pi** behind a smart mirror.
- Form classifier trained on a custom exercise dataset ([EYANTRAIITB](https://github.com/manas23sanam/EYANTRAIITB)).

`Python` · `Intel RealSense` · `MediaPipe` · `Raspberry Pi`

#### 🔌 [ece_minor](https://github.com/manas23sanam/ece_minor) — 8085-Compatible 8-bit ALU in Verilog
<sub>ECE minor project · BIT Mesra</sub>

- Built bottom-up: **gate-level full adder → 1-bit ALU slice → two 4-bit slices on a carry chain**.
- Rotate unit (RLC / RRC / RAL / RAR), flag generator (**S, Z, AC, P, CY**) and an **S0–S5 FSM controller**.
- Testbenches for each layer.

`Verilog` · `Bit-slice design` · `FSM` · `Testbenches`

### 🧩 More Projects

| Project | What it does | Stack |
|---|---|---|
| **[EYANTRAIITB](https://github.com/manas23sanam/EYANTRAIITB)** | Exercise dataset and the model-training pipeline behind the form classifier used in Miraze. | Python, ML |
| **On-device CV fitness app** <sub>e-Yantra, IIT Bombay</sub> | Fitness app with computer vision running fully on-device. | React Native, TensorFlow.js |
| **Riyoshi** <sub>Startup</sub> | Salon aggregator for Ranchi — discovery, booking and slot management; grew to **500+ active users**. | Node.js, Express, MongoDB, PostgreSQL |

### 🤝 Open Source

**16 pull requests** and **11 issues** across **6 upstream repositories** — CNCF and FOSSASIA projects, mostly input-validation and robustness bugs found by reading the code paths rather than the docs.

**[kubernetes/minikube](https://github.com/kubernetes/minikube)** — found and reported a cluster of validation gaps in the CLI, then sent the fixes
- `minikube config set profile` accepted profile names that every other command rejects — fix adds the same validation at config-set time ([#23983](https://github.com/kubernetes/minikube/issues/23983)).
- `--registry-mirror` with an unparsable URL panicked instead of printing a usage error ([#23985](https://github.com/kubernetes/minikube/issues/23985)).
- `--disk-size` from config or `MINIKUBE_DISK_SIZE` skipped the minimum-size check ([#24026](https://github.com/kubernetes/minikube/issues/24026)).
- Built the benchmark chart generators out of the hack module ([#23988](https://github.com/kubernetes/minikube/pull/23988)).

**[fossasia/voxbento](https://github.com/fossasia/voxbento)** — open-source AI interpretation platform · merged PRs on the auth surface
- Display-name validation on register and invite-accept: a 5,000-character name or one with control characters was being saved, while the profile form rejected both ([#1258](https://github.com/fossasia/voxbento/pull/1258)).
- Per-IP rate limit on magic-link and forgot-password, which were only limited per email address ([#1272](https://github.com/fossasia/voxbento/pull/1272)).
- Reported the 500 on login and register when a password exceeds 72 bytes.

**[fossasia/visdom](https://github.com/fossasia/visdom)** — real-time visualisation for ML experiments
- Added a timeout to the client login request, which hung forever when the server never answered ([#2097](https://github.com/fossasia/visdom/pull/2097)).

**[kubernetes/website](https://github.com/kubernetes/website)** — documentation fixes and clarifications, 6 open PRs.

---

## 💼 Experience

**🤖 Intern — e-Yantra, IIT Bombay** <sub>Summer 2026</sub>
- Built a **C++ edge computer-vision engine** on Raspberry Pi — **BlazePose** inference over a **V4L2** capture pipeline.
- Hand-optimised with **NEON SIMD** for real-time pose estimation on-device.
- Shipped an on-device CV fitness app in **React Native** and **TensorFlow.js**.

**🚀 Founder — Riyoshi** <sub>2025 – Present</sub>
- Founded a salon-aggregator startup in Ranchi — discovery, booking and slot management.
- Built the backend on **Node/Express** with **MongoDB** and **Postgres**; grew it to **500+ active users**.

---

## 🧰 Skills

**Languages & HDL**

<p>
<img src="https://skillicons.dev/icons?i=cpp,python,ts,js,go&theme=dark" alt="C++, Python, TypeScript, JavaScript, Go" />
<img src="https://img.shields.io/badge/Verilog-4A5568?style=flat-square" alt="Verilog" />
</p>

**Edge AI & Computer Vision**

<p>
<img src="https://skillicons.dev/icons?i=tensorflow,raspberrypi&theme=dark" alt="TensorFlow, Raspberry Pi" />
<img src="https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=mediapipe&logoColor=white" alt="MediaPipe" />
<img src="https://img.shields.io/badge/BlazePose-4A5568?style=flat-square" alt="BlazePose" />
<img src="https://img.shields.io/badge/Intel%20RealSense-0071C5?style=flat-square&logo=intel&logoColor=white" alt="Intel RealSense" />
<img src="https://img.shields.io/badge/V4L2-4A5568?style=flat-square" alt="V4L2" />
<img src="https://img.shields.io/badge/NEON%20SIMD-4A5568?style=flat-square&logo=arm&logoColor=white" alt="NEON SIMD" />
</p>

**AI Agents & Distributed Systems**

<p>
<img src="https://skillicons.dev/icons?i=redis,kafka,docker,prometheus&theme=dark" alt="Redis, Kafka, Docker, Prometheus" />
<img src="https://img.shields.io/badge/Temporal-000000?style=flat-square&logo=temporal&logoColor=white" alt="Temporal" />
<img src="https://img.shields.io/badge/gRPC-244C5A?style=flat-square&logo=grpc&logoColor=white" alt="gRPC" />
<img src="https://img.shields.io/badge/Vercel%20AI%20SDK-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel AI SDK" />
<img src="https://img.shields.io/badge/OpenRouter-4A5568?style=flat-square" alt="OpenRouter" />
<img src="https://img.shields.io/badge/MCP-4A5568?style=flat-square" alt="Model Context Protocol" />
<img src="https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white" alt="Zod" />
<img src="https://img.shields.io/badge/Stripe-635BFF?style=flat-square&logo=stripe&logoColor=white" alt="Stripe" />
</p>

**Backend & Web**

<p>
<img src="https://skillicons.dev/icons?i=fastapi,nodejs,express,nextjs,react&theme=dark" alt="FastAPI, Node.js, Express, Next.js, React" />
<img src="https://img.shields.io/badge/React%20Native-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React Native" />
<img src="https://img.shields.io/badge/WebSocket-4A5568?style=flat-square" alt="WebSocket" />
<img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT" />
</p>

**Data & Platforms**

<p>
<img src="https://skillicons.dev/icons?i=postgres,mongodb,kubernetes,git,github&theme=dark" alt="PostgreSQL, MongoDB, Kubernetes, Git, GitHub" />
</p>

---

## 🎓 Education

- **B.I.T Mesra** — B.Tech, Electronics & Communication Engineering <sub>(2024 – 2028)</sub>
<sub>B.Tech project: *Design and Verification of a Pipelined 8-bit ALU for the 8085*, under Prof. Vijay Nath, Dept. of ECE</sub>

---

## 📊 GitHub at a glance

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=manas23sanam&theme=github_dark" alt="Manas's GitHub profile summary" />

<img height="180" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=manas23sanam&theme=github_dark" alt="GitHub stats" />
<img height="180" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=manas23sanam&theme=github_dark" alt="Repos per language" />
<img height="180" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=manas23sanam&theme=github_dark" alt="Most commit language" />

<img src="https://streak-stats.demolab.com?user=manas23sanam&hide_border=true&background=00000000&ring=7C6FF6&fire=7C6FF6&currStreakLabel=7C6FF6&sideLabels=8B949E&dates=8B949E&currStreakNum=8B949E&sideNums=8B949E&stroke=30363D" alt="GitHub streak" />

</div>

<div align="center">

<sub>Thanks for stopping by ✨</sub>

</div>
