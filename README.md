<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:4C72B0,100:8172B2&height=210&section=header&text=Minahil%20Kashif&fontSize=48&fontColor=ffffff&animation=fadeIn&desc=AI%20%2F%20ML%20Engineer%20%7C%20CS%20%40%20FAST%20NUCES&descAlignY=62&descSize=18&fontAlignY=35" width="100%"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/minahil-kashif-1117mk"><img src="https://img.shields.io/badge/LinkedIn-minahil--kashif-4C72B0?style=flat-square&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:minahilkashif1117@gmail.com"><img src="https://img.shields.io/badge/Email-minahilkashif1117%40gmail.com-DD8452?style=flat-square&logo=gmail&logoColor=white" /></a>
  <a href="https://portfolio-mina-hills-projects.vercel.app"><img src="https://img.shields.io/badge/Portfolio-minahil--kashif-4C9F8A?style=flat-square&logo=googlechrome&logoColor=white" /></a>
  <img src="https://img.shields.io/badge/Islamabad%2C%20Pakistan-8172B2?style=flat-square&logo=googlemaps&logoColor=white" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&pause=1400&color=4C72B0&center=true&vCenter=true&width=680&lines=Building+LLM+agents+that+show+their+work;RAG+pipelines%2C+MCP+servers+and+multi-agent+systems;Medical+imaging+models+with+Grad-CAM;CUDA%2C+OpenACC+and+OpenMP+for+HPC" alt="Typing SVG" />
</p>

I build AI systems that have to work outside a notebook: RAG pipelines, LLM agents, and medical imaging models, plus the backends that run them. What I keep coming back to is verifiability, so my agents ground their wording in evidence, my trust engine reports its own uncertainty, and my X-ray classifier shows which lung regions drove its call. Open to AI, backend, full-stack and HPC roles, and to internships.

---

## Currently

- 🎓 **BS Computer Science**, FAST NUCES Islamabad, 2023 to present
- 🏘️ **Final Year Project:** Digital Mohalla, a trust-based lending platform for neighbours ([live demo](https://digitalmohalla-web.onrender.com))
- 🕌 **Secretary of Events and Decor**, FAST Islamic Society, Aug 2026 to present
- 🤝 **Lead of Operations**, Bait ul Noor Welfare Initiative, 2025 to present

## Experience

**AI Engineering Intern @ Codistan Ventures, Islamabad** (Jul to Aug 2025)

- Built a production **RAG system** that auto-syncs Google Drive PDFs and DOCX into ChromaDB through background OAuth workers, with metadata tracking to avoid redundant re-embedding, and a FastAPI Q&A endpoint over OpenAI and LLaMA embeddings. Fully Dockerized.
- Developed a **voice-enabled restaurant ordering agent**: LangGraph for multi-turn state, LangChain for tool orchestration, Google TTS/STT for real-time voice over WebSockets.
- Implemented **MCP servers over HTTP** with FastAPI and Tavily so assistants like Cursor can use live web search as schema-validated tools ([repo](https://github.com/mina-hill/MCP-Servers-over-Streamable-HTTP)).
- Built multi-step **agentic reasoning pipelines** with LangGraph and Groq-hosted LLaMA, exploring tool use, memory and multi-agent state.

## Featured projects

| Project | What it is | Proof |
|---|---|---|
| [**Digital Mohalla**](https://github.com/Areeba444/DigitalMohalla) · [live](https://digitalmohalla-web.onrender.com) *(FYP, team)* | Neighbourhood lending and donation platform whose core is a trust and risk engine: it decides if a handover is safe from sparse, possibly manipulated evidence, reports its uncertainty, and recommends safeguards or a moderator. I own moderation, evaluation and the apps. | 623 backend tests · 97% coverage · CI/CD to Render |
| [**GigBid**](https://github.com/mina-hill/GigSim) · [live](https://gigsim.onrender.com) *(solo)* | Multi-agent freelancer copilot: LangGraph agents find jobs, judge if they're worth bidding on, write evidence-grounded proposals and handle client chat, with a human approving every message. | 42/42 planted prompt injections flagged · 0/42 false alarms |
| **Google Drive RAG QA** *(internship, private)* | Q&A over a Drive folder, grounded in the documents, with background sync into ChromaDB. | Production RAG · Dockerized |
| [**TrajectoryCoach**](https://github.com/Areeba444/TrajectoryCoach) *(research, group head)* | An agent that watches a learner's IDE activity and decides whether to ask one metacognitive question or stay quiet, with a timing gate and an evidence floor. | Interruptions 0.127 → 0.021 · unsupported claims 55% → 0% |
| **Voice Restaurant Agent** *(internship, private)* | Voice ordering agent that holds state across turns, with concurrent WebSocket callers. | Real-time STT/TTS |
| [**Pneumonia Detection**](https://github.com/mina-hill/pneumonia-detection) *(research)* | Chest X-ray classifier: a from-scratch CNN vs. MobileNetV2 transfer learning, with Grad-CAM overlays. | 88% accuracy · 0.96 pneumonia recall |

### Systems and HPC

| Project | What it is |
|---|---|
| [**KLT Feature Tracker on the GPU**](https://github.com/AdeenaZaib/KLT-Feature-Tracking) *(team)* | Profiled with gprof, ported the hot paths to CUDA, then OpenACC, profiled with Nsight. **16.7 s → 2.8 s** on the large dataset. |
| [**Cache-Aware Parallel FFT**](https://github.com/Areeba444/cache-aware-parallel-fft) *(team)* | Cooley-Tukey FFT for big-integer multiplication, layered with OpenMP, cache tiling and AVX2. I ran the benchmarks and the roofline analysis (memory-bound at ~19 GFLOP/s). |

### More work

- **AI/ML:** [Diabetic Retinopathy Detection](https://github.com/mina-hill/Diabetic-Retinopathy-Detection-DenseNet121) (Infyma AI Hackathon 2025) · [Dyslexia AI Tutor](https://github.com/areeshahussain22/dyslexia-ai-tutor) (Atomcamp Hackathon 2026, multi-agent RAG built in 4 hours) · [RACE Quiz Lab](https://github.com/Fatima-Khursheed20/race_rc_proj) (team)
- **Full-stack:** Chicken Shed Management System (Spring Boot 3, React 19, PostgreSQL; in active development, private) · [ShopSmart](https://github.com/Seeratzahra500/ShopSmart) (team; JWT refresh rotation, atomic checkout, Jest suite) · [Minimalist Story Publishing Platform](https://github.com/mina-hill/Minimalist-Story-Publishing-Platform)
- **Algorithms and compilers:** [KuchBhi lexer](https://github.com/bohathassan/CompilerConstruction-) · [Merkle Tree Verifier](https://github.com/mina-hill/Amazon-Review-Merkle-Tree-Integrity-Verifier) · [DAA Suite](https://github.com/mina-hill/Design-and-Analysis-of-Algorithms-Suite) · [2D Linked List Text Editor](https://github.com/mina-hill/Console-Based-2D-Linked-List-Text-Editor) · [Plagiarism Checker](https://github.com/mina-hill/Cosine-Similarity-Document-Plagiarism-Checker)
- **Desktop, mobile, games:** [TravelEase](https://github.com/mina-hill/TravelEase-Desktop-Travel-Booking-System) · [Flutter MVVM To-Do](https://github.com/mina-hill/Flutter-MVVM-ToDo-List-App) · [Plants vs Zombies](https://github.com/mina-hill/Plant_vs_Zombies) · [Centipede](https://github.com/mina-hill/Centipede-Arcade-Game-Clone-SFML-CPP)

Full list with write-ups: **[portfolio](https://portfolio-mina-hills-projects.vercel.app)**.

## Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,cpp,java,js,ts,fastapi,react,nextjs,nodejs,spring,tensorflow,docker,postgres,mongodb,redis,tailwind,flutter,git" />
</p>

| Area | Tools |
|---|---|
| **Languages** | Python, C++, SQL, Java, JavaScript, TypeScript, C#, Dart |
| **LLM / agents** | LangGraph, LangChain, RAG (ChromaDB, FAISS), MCP, OpenAI API, Groq (LLaMA), Tavily |
| **ML / vision** | TensorFlow, Keras, scikit-learn, CNNs, MobileNetV2, DenseNet121, Grad-CAM |
| **Backend** | FastAPI, Spring Boot, Node.js, Express, WebSockets, PostgreSQL, MongoDB, SQL Server |
| **Frontend** | React, Next.js, React Native (Expo), Tailwind CSS, Streamlit |
| **Systems & HPC** | CUDA, OpenACC, OpenMP, pthreads, Nsight, Docker |

## Journey so far

```mermaid
timeline
    title Journey so far
    2020 – 2022 : A Levels (Physics, Maths, Chemistry), Roots IVY International School
    2023 : Started BS Computer Science, FAST NUCES Islamabad
    2024 : Flutter Bootcamp '24
         : Plants vs Zombies and the linked-list text editor (coursework)
    2025 : Infyma AI Hackathon, diabetic retinopathy detection
         : AI Engineering Intern, Codistan Ventures (Jul to Aug)
         : KLT feature tracker on the GPU
         : Head of Events, FAST Islamic Society
         : Lead of Operations, Bait ul Noor Welfare Initiative
    2026 : Atomcamp Hackathon, Dyslexia AI Tutor
         : TrajectoryCoach research paper (group head)
         : GigBid multi-agent copilot
         : Digital Mohalla FYP, live demo
         : Secretary of Events and Decor, FAST Islamic Society
```

## GitHub activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=mina-hill&theme=default&hide_border=true&background=FCFCFB&ring=4C72B0&fire=DD8452&currStreakLabel=4C72B0" alt="GitHub streak stats" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mina-hill/mina-hill/output/snake-dark.svg">
    <img src="https://raw.githubusercontent.com/mina-hill/mina-hill/output/snake.svg" alt="Contribution snake animation" width="100%" />
  </picture>
</p>
