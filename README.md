### Hi, I'm Srijan.

I'm a founding engineer at [Pavo AI](https://www.pavoai.com/) in Seattle, building the knowledge layer AI agents work from. I came to agents from recommender systems, and it shapes how I see them: choosing what an agent sees is a ranking problem.

My essays, talks and papers are at **[srijansaket.com](https://srijansaket.com)**.

---

#### 🔨 Currently building

<a href="https://github.com/srijansk/crewlore"><img alt="crewlore" src="https://raw.githubusercontent.com/srijansk/crewlore/main/docs/assets/wordmark.png" width="280"></a>

- **[crewlore](https://github.com/srijansk/crewlore)** — a local-first compiler that turns coding-agent sessions and agent-authored pull requests into a plaintext, citable team-knowledge book in your git repo. Every claim quotes the exact line it came from and records whether the team adopted it or tried it and declined. That field exists because of a measurement that ships in the repo: on 120 real agent PRs, a schema without it stored the rejected approach as current practice in roughly half of the declined ones. `pipx install crewlore`. v0.6.0 (December 2026) adds a GitHub Action that comments on a pull request when it touches something the team already tried and declined.

- **[agent-relay](https://github.com/srijansk/agent-relay)** — multi-agent workflows that learn from their own past runs. Plans, reviews, build logs and audits live in your git repo as markdown; `relay distill --llm` compresses past reviewer rejections into forward-looking lessons the next planner reads automatically. v0.2 launched April 2026. [Captured proof](https://github.com/srijansk/agent-relay/tree/main/docs/demo-output) — Run 1 (no lessons) hit the iteration cap; Run 2 (lessons in prompt) was approved on first pass with the reviewer citing each lesson by name.

- **[asof-bench](https://github.com/srijansk/asof-bench)** — a pre-registered benchmark for the memory and retrieval systems that give agents their context: 905 questions about what Python and Ethereum proposals had decided as of a past date, with every answer key computed from git history. The questions were frozen on 1 November 2026, before any system answered. No benchmark results yet.

- **The tribal-knowledge layer at [Pavo AI](https://www.pavoai.com/)** — compiling, conflict-resolving, and task-conditionally surfacing organisational context so enterprise agents can reason reliably over it. Founding engineering team.

#### 📚 Background

- **Sourcegraph** (IC-5 MLE) — LLM-driven code-search quality.
- **ShareChat** (Staff MLE, 7 years) — scaled recommendations from 1M → 200M users; multi-objective ranking, real-time feature stores serving millions of requests/sec.
- **Fidelity Investments** — algorithmic strategy systems.
- **IIT Kanpur** — Bachelors and Masters.

Papers at **SIGIR** and **WWW**, and workshops at **NeurIPS**, **RecSys** and **CIKM**. **US Patent** on human-assisted chatbot conversations. **Book co-author** — practical guide to applied ML. **Keynote** — FIRE 2023 (Industrial track). **PC member** — CIKM 2024 Industry track.

#### ✍️ Where I write

Essays on my site:

- [Agent Context Is a Recommendation Problem](https://srijansaket.com/writing/agent-context-is-a-recommendation-problem/)
- [Your Eval Has a Noise Floor](https://srijansaket.com/writing/your-eval-has-a-noise-floor/)
- [Retrieval Is Not Delivery](https://srijansaket.com/writing/retrieval-is-not-delivery/), with Susnato Dhar
- [All writing](https://srijansaket.com/writing/)

I also co-write **[Bits & Neurons](https://bitsnneurons.substack.com)**, on infrastructure and AI, with [Vivek Chandela](https://github.com/vchandela).

#### 📫 Connect

[![Website](https://img.shields.io/badge/Website-srijansaket.com-333333?style=flat)](https://srijansaket.com)
[![X](https://img.shields.io/badge/𝕏-@srijanskt2-000000?style=flat&logo=x)](https://x.com/srijanskt2)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-srijansaket-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/srijansaket/)
[![Scholar](https://img.shields.io/badge/Scholar-Srijan%20Saket-4285F4?style=flat&logo=googlescholar)](https://scholar.google.com/citations?user=hheK6oIAAAAJ)
[![Substack](https://img.shields.io/badge/Substack-Bits%20%26%20Neurons-FF6719?style=flat&logo=substack)](https://bitsnneurons.substack.com)
