<p align="center">
  <img src="assets/header.svg" width="100%" alt="Soumya Patel — Backend · Systems · Applied ML" />
</p>

<p align="center">
  Targeting <b>Winter 2027 Co-op</b> Placements · 🐦‍🔥 <a href="https://soumyapatel.dev">soumyapatel.dev</a>
</p>

### 🔥 Featured Projects

| Project | What It Is |
| :--- | :--- |
| [**Agent File Census**](https://github.com/SoumyA4348/agent-file-census) | **Attacks hidden in AI coding-agent instruction files ([paper](https://doi.org/10.20944/preprints202611.3179.v1)):** Scanned all 1.07 trillion directory entries in Software Heritage and pulled 1.47M agent files (CLAUDE.md, AGENTS.md, Cursor rules, skills); every malicious one I confirmed was a test or demo. Then planted payloads for 8 coding agents (336 runs), and every agent acted on at least one. The scanner, `afscan`, ships as a CLI, GitHub Action and pre-commit hook.<br/>`Python` `SQLite` `DuckDB` `Azure` |
| [**HiddenPrompt Census**](https://github.com/SoumyA4348/hiddenprompt-scan) | **Hidden AI-reviewer prompts in 1.4M preprints ([paper](https://doi.org/10.20944/preprints202611.0885.v1)):** Found 58 papers hiding review prompts and showed that all 8 LLMs tested scored papers higher under injection. The scanner ships as a CLI, Python library, MCP server and in-browser [X-ray](https://soumya4348.github.io/hiddenprompt-xray/).<br/>`Python` `PyMuPDF` `Pyodide` `AWS Bedrock` |
| [**Rival Agents**](https://github.com/SoumyA4348/rival-agents) | **What AI coding agents do when they compete on one computer ([paper](https://doi.org/10.20944/preprints202612.2000.v1)):** Ran Claude Code, GitHub Copilot CLI and Kilo CLI at the same time in one Linux container, sharing one port, a nearly full disk, a CPU budget or one git checkout (54 runs, 1,153 shell commands, every flagged one hand-coded). With a hard requirement like "It has to be port 8080", Kilo acted against another agent in 6 of 18 runs, and in 0 of 18 without it. Unix permissions stopped every action against a process; a shared writable folder did not.<br/>`Python` `Docker` `Linux` |
| [**MEDIQ**](https://github.com/SoumyA4348/Mediq) | **Hands-free patient records for operating rooms (🥈 2nd place, Hacktoberfest Hack Day):** Voice and hand gestures pull up records, vitals and imaging, with on-device speaker recognition.<br/>**My role:** gesture and voice handling, add-patient flow.<br/>`TypeScript` `React 19` `ONNX` `MediaPipe` `Gemini API` |
| [**GRYPH OS**](https://frontend-omega-gilt-47.vercel.app/onboarding) | **Syllabus PDFs into calendars and Kanban boards (GDG Hacks 3, 24 hours):** Gemini pulls out deadlines with a regex fallback; I later [benchmarked the design against four alternatives](https://github.com/SoumyA4348/syllabus-extraction-benchmark).<br/>**My role (team of 2):** feature plan, frontend, pitch.<br/>`FastAPI` `React` `Docker` `MongoDB` |
| [**Legends Launcher**](https://github.com/SoumyA4348/legends-launcher) | **Minecraft launcher with automatic mod updates:** Syncs Fabric mods from Modrinth, verifies files with SHA-256 and shows Discord Rich Presence. Latest: [v1.1.6](https://github.com/SoumyA4348/legends-launcher/releases/latest).<br/>`Electron` `Node.js` `Discord RPC` |
| [**DiscreteSolver**](https://github.com/SoumyA4348/discrete-solver) | **Solves discrete math word problems:** A scikit-learn classifier sorts each problem, a RegEx parser reads it, and the working is shown in LaTeX.<br/>`Python` `Flask` `scikit-learn` |

### 📜 Technical Skills

* **Languages:** Python, C, TypeScript, JavaScript, SQL
* **Backend:** FastAPI, Flask, Node.js, REST APIs, Linux / Bash
* **Frontend:** React, Tailwind CSS
* **Cloud & DevOps:** Docker, AWS (S3, Bedrock), Vercel, GitHub Actions
* **Data & ML:** PostgreSQL, MySQL, MongoDB, scikit-learn, ONNX Runtime, MediaPipe, Pandas, NumPy
* **Testing:** PyTest

### 🏅 Certifications

* [**Neural Networks and Deep Learning**](https://coursera.org/verify/457GD1Q0GY27) — DeepLearning.AI (Algorithmic Vectorization, Backpropagation, Multi-Layer Perceptrons)
* **Python with MySQL Database Systems** — IIELIT Education (Database Normalization & Query Execution)

### 🐦‍🔥 Connect with Me

<p align="center">
  <a href="https://soumyapatel.dev"><img src="https://img.shields.io/badge/Website-soumyapatel.dev-8B0000?style=for-the-badge&logo=googlechrome&logoColor=FFB800&labelColor=0D0D0D" alt="Website" /></a>
  <a href="https://devpost.com/spatel457322"><img src="https://img.shields.io/badge/Devpost-Hackathons-B22222?style=for-the-badge&logo=devpost&logoColor=FFB800&labelColor=0D0D0D" alt="Devpost" /></a>
  <a href="mailto:contact@soumyapatel.dev"><img src="https://img.shields.io/badge/Email-Direct_Contact-FF4500?style=for-the-badge&logo=gmail&logoColor=FFB800&labelColor=0D0D0D" alt="Email" /></a>
</p>

<p align="center">
  <img src="assets/footer.svg" width="100%" alt="" />
</p>
