# Manas Ranjan

BIT Mesra ECE '28 · Edge AI & Computer Vision · Intern [@ e-Yantra, IIT Bombay](#experience) · Founder [@ Riyoshi](#experience)

[![manas23sanam](https://img.shields.io/badge/@manas23sanam-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/manas23sanam)
[![Email](https://img.shields.io/badge/manasfio20@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:manasfio20@gmail.com)
[![LinkedIn](https://img.shields.io/badge/manas--ranjan-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/manas-ranjan-9b74b4320/)

## Works

### Open Source

16 pull requests and 11 issues across 6 upstream repositories — CNCF and FOSSASIA projects, mostly input-validation and robustness bugs found by reading the code paths rather than the docs.

1. **[kubernetes/minikube](https://github.com/kubernetes/minikube)**: Found and reported a cluster of validation gaps in the CLI, then sent the fixes.
   * `minikube config set profile` accepted profile names that every other command rejects ([#23983](https://github.com/kubernetes/minikube/issues/23983)) — fix adds the same validation at config-set time.
   * `--registry-mirror` with an unparsable URL panicked instead of printing a usage error ([#23985](https://github.com/kubernetes/minikube/issues/23985)).
   * `--disk-size` from config or `MINIKUBE_DISK_SIZE` skipped the minimum-size check ([#24026](https://github.com/kubernetes/minikube/issues/24026)).
   * Built the benchmark chart generators out of the `hack` module ([#23988](https://github.com/kubernetes/minikube/pull/23988)).

2. **[fossasia/voxbento](https://github.com/fossasia/voxbento)** — open-source AI interpretation platform. Merged PRs on the auth surface.
   * Display-name validation on register and invite-accept: a 5,000-character name or one with control characters was being saved, while the profile form rejected both ([#1258](https://github.com/fossasia/voxbento/pull/1258)).
   * Per-IP rate limit on magic-link and forgot-password, which were only limited per email address ([#1272](https://github.com/fossasia/voxbento/pull/1272)).
   * Reported the 500 on login and register when a password exceeds 72 bytes.

3. **[kubernetes/website](https://github.com/kubernetes/website)**: Documentation fixes and clarifications, 6 open PRs.

4. **[fossasia/visdom](https://github.com/fossasia/visdom)** — real-time visualisation for ML experiments. Added a timeout to the client login request, which hung forever when the server never answered ([#2097](https://github.com/fossasia/visdom/pull/2097)).

### Projects

1. **Mirage** ([mirage-frontend](https://github.com/manas23sanam/mirage-frontend)): A depth-sensing physiotherapy coach. An Intel RealSense D435 feeds MediaPipe pose tracking through a local camera bridge, which streams joint angles over WebSocket to a FastAPI + PostgreSQL backend and a Next.js 14 client. Live form scoring, rep counting and corrective feedback across five rehab exercises, with JWT auth and per-session progress history.

2. **[eyantra_miraze](https://github.com/manas23sanam/eyantra_miraze)**: Real-time 3D exercise and physiotherapy form tracker, built at e-Yantra, IIT Bombay. Intel RealSense depth camera plus MediaPipe pose estimation, running on a Raspberry Pi behind a smart mirror. Python.

3. **[ece_minor](https://github.com/manas23sanam/ece_minor)**: 8085-compatible 8-bit ALU in Verilog, built bottom-up — gate-level full adder, 1-bit ALU slice, two 4-bit slices on a carry chain, rotate unit (RLC/RRC/RAL/RAR), flag generator (S, Z, AC, P, CY) and an S0–S5 FSM controller, with testbenches for each layer.

4. **[EYANTRAIITB](https://github.com/manas23sanam/EYANTRAIITB)**: Exercise dataset and the model-training pipeline behind the form classifier used in Miraze.

### Experience

1. **Intern — e-Yantra, IIT Bombay** *(Summer 2026)*: Built a C++ edge computer-vision engine on Raspberry Pi — BlazePose inference over a V4L2 capture pipeline, hand-optimised with NEON SIMD for real-time pose estimation on-device. Also shipped an on-device CV fitness app in React Native and TensorFlow.js.

2. **Founder — Riyoshi** *(2025 – Present)*: Founded a salon-aggregator startup in Ranchi — discovery, booking and slot management. Built the backend on Node/Express with MongoDB and Postgres; grew it to 500+ active users.

### Education

- **B.I.T Mesra** — B.Tech, Electronics & Communication Engineering *(2024 – 2028)*
- B.Tech project: *Design and Verification of a Pipelined 8-bit ALU for the 8085*, under Prof. Vijay Nath, Dept. of ECE.

## Activity

[![Manas's contribution graph](https://github-readme-activity-graph.vercel.app/graph?username=manas23sanam&theme=github-light&hide_border=true&hide_title=true&area=true)](https://github.com/manas23sanam)
