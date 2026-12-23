<p align="center">
  <img src="assets/terminal.svg" alt="Sourav Garg. AI engineer, building in stealth. Go, Python, LLM agents, distributed systems. Gurgaon, India." width="880" />
</p>

<p align="center">
  <a href="https://srv333-portfolio.vercel.app">portfolio</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/srv333/">linkedin</a> &nbsp;·&nbsp;
  <a href="mailto:srvgarg332003@gmail.com">email</a>
</p>

#### `~/now`

AI engineer, currently **building in stealth**. I can't share details yet.

I work where LLM agents meet backend systems that have to stay up: tool calling, real-time pipelines, and the queues and caches underneath them. I came to AI from the infrastructure side, so I care as much about latency, retries and observability as I do about prompts.

#### `~/shipped`

- **[go_music](https://github.com/SRV332003/go_music)** `Go` `CLI` `Concurrency`<br>
  A terminal music player. It searches YouTube in under 200ms, then downloads and plays without leaving the shell. Ships as cross-platform binaries on GitHub Releases and through a [Homebrew tap](https://github.com/SRV332003/homebrew-go_music).

  ```sh
  # macOS / Linux
  curl -fsSL https://raw.githubusercontent.com/SRV332003/go_music/main/install.sh | sh
  # or, with Go installed
  go install github.com/SRV332003/go_music@latest
  ```

- **[github roaster](https://github.com/SRV332003/githubroaster)** `Python` `LLaMA` `Streamlit` `AWS EC2`<br>
  An LLM that reads your GitHub profile and roasts it. Built with [Nakshatra Chandna](https://srv333-portfolio.vercel.app/projects/github-roaster). 6K developers used it on launch day, served from EC2 behind Nginx.

- **[lc police](https://srv333-portfolio.vercel.app/projects/lc-police)** `Python` `LLaMA-3` `Flask`<br>
  Plagiarism detection for competitive programming contests. It normalizes submissions with an LLM, scores them with an in-house similarity model, and shows the evidence side by side. Built with Dhruv Mehta and Gautam B. 14.5K page views and 3.5K visitors in the first 15 hours. Archived.

- **[bingechat](https://github.com/SRV332003/BingeChatBackend)** `Go` `Gin` `WebRTC` `WebSockets`<br>
  Random video chat with peer-to-peer media, OAuth2/JWT auth, and structured logging with Zap. 2.5K+ impressions on launch day.

#### `~/numbers`

<p align="center">
  <img src="assets/metrics.svg" alt="6K developers on github roaster on day one. 14.5K page views at the lc police launch. Under 200ms YouTube search in go_music. 1000+ warehouses on one sync flow. 40% lower server load from a dynamic rate limiter. 2 seconds cut from voice-agent response latency." width="880" />
</p>

#### `~/lab`

Smaller things I've built to learn something or scratch an itch.

| repo | what it is | built with |
|---|---|---|
| [agent-maya](https://github.com/SRV332003/agent-maya) | A personal voice assistant with RAG-backed memory, swappable LLMs (Ollama, OpenAI, Claude, Gemini, Groq) and tunable speech-to-text and text-to-speech | `Python` `Qdrant` `Deepgram` |
| [GroupTabs](https://github.com/SRV332003/GroupTabs) | A Chrome extension that auto-groups your tabs using regex rules you define | `JavaScript` `Manifest V3` |
| [envdaemon](https://github.com/SRV332003/envdaemon) | A CLI that injects `.env` variables into a Dockerfile at a placeholder | `Go` |
| [XDP_eBPF](https://github.com/SRV332003/XDP_eBPF) | Drops TCP packets on a chosen port and interface, in the kernel, with eBPF | `Go` `cilium/ebpf` |
| [ImageClassifier](https://github.com/SRV332003/ImageClassifier) | An image classifier trained in PyTorch and wrapped as a command-line app | `Python` `PyTorch` |

#### `~/problems-i-liked`

<details>
<summary><b>Rate limiting that changes without a deploy</b></summary>
<br>

Client APIs needed per-client limits that ops could change on the fly. I built a cache-backed dynamic rate limiter where the limits live in the database and are served from cache, so an update takes effect under live traffic. Server load dropped by 40%.

</details>

<details>
<summary><b>Inventory sync for 1000+ warehouses</b></summary>
<br>

Syncing stock from external warehouse systems hit scaling limits as clients grew. I designed a generic sync flow that scales horizontally to 1000+ warehouses and 100K+ SKUs per client, then put a distributed caching layer in front of it. Database and inter-service calls fell by more than 30%, and each new integration takes about 20% less effort.

</details>

<details>
<summary><b>Two seconds off a voice agent</b></summary>
<br>

On a phone call, a pause feels broken long before it feels slow. I worked through the AI calling pipeline stage by stage and cut agent response latency by up to 2 seconds. I also added call transfer and tool calling that work mid-conversation.

</details>

<details>
<summary><b>Catching copied code that doesn't look copied</b></summary>
<br>

Contest cheaters rename variables and reorder code, so plain text diffing misses them. lc police first normalizes each submission with an LLM, then scores pairs with an in-house similarity model, then shows the matches side by side so a human can judge.

</details>

#### `~/log`

```text
2026  ▸ AI engineer            building in stealth

2025  ▸ Omniful                software developer, supply-chain platform
        · inventory sync that scales horizontally to 1000+ warehouses
          and 100K+ SKUs per client
        · cache-backed dynamic rate limiter on client APIs, 40% lower server load
        · distributed caching layer, 30%+ fewer database and inter-service calls
        · structured logging and alerting, 40–60% faster issue lookup
        · 300+ production bugs resolved

2024  ▸ SeedsAI                AI voice-calling agents
        · cut agent response latency by up to 2 seconds
        · live call transfer and dynamic tool calling mid-conversation
      ▸ Arcadia Hospitality    full-stack, booking workflows

2023  ▸ Creatvise              backend, Go on Google Cloud
        · file-upload microservice, 35% lower infrastructure cost
        · OAuth2 authorization service
      ▸ Luneblaze              QA, then React

2022  ▸ won Hacked 2022, started my first internship
```

#### `~/stack`

```yaml
ai:        [LLM agents, tool calling, LLaMA, prompt engineering, PyTorch]
languages: [Go, Python, JavaScript, C/C++, Java]
backend:   [Gin, FastAPI, GORM, WebSockets, WebRTC, microservices, event-driven design]
data:      [PostgreSQL, Redis, Kafka, AWS SQS]
infra:     [AWS, Google Cloud, Docker, Linux]
observe:   [Prometheus, Grafana, CloudWatch, Zap]
```

#### `~/principles`

- **Own it through production.** A feature isn't finished until it has logs, alerts and someone who will answer when it breaks.
- **Measure before and after.** If I can't show the number moved, I don't claim the win.
- **Write it down.** Clear PRs and docs beat meetings, especially on async teams.
- **Keep it boring where it counts.** A queue, a cache and a good schema solve most problems.

#### `~/ask-me-about`

```text
▸ building AI agents that call tools reliably
▸ rate limiters, caches and queues under real traffic
▸ Go concurrency and writing CLIs people install
▸ WebRTC and WebSockets for real-time apps
▸ launching side projects that get used on day one
▸ guitar, if you have time
```

#### `~/misc`

- 🏆 1st place, Hacked 2022 (university hackathon)
- ☁️ AWS AI & ML Scholar, 2023
- ⭐ 3★ on CodeChef, SnackDown pre-eliminator
- 🎓 B.Tech in Computer Engineering, YMCA University of Science & Technology, 2021–2025
- 🧑‍🏫 Joint Secretary of Manan, the university coding society. Ran workshops for 500+ students
- 🎸 Guitarist with Tarannum, the university music club. Also into philosophy, psychology and cooking

---

<p align="center"><sub><code>$ exit</code> &nbsp;·&nbsp; thanks for scrolling. say hi on <a href="https://www.linkedin.com/in/srv333/">linkedin</a>.</sub></p>
