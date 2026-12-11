<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
    <img alt="Yue (@yueyyer) — Embodied AI & Agentic Robotics" src="assets/hero-light.svg" width="100%">
  </picture>
  <p><a href="mailto:2814064745@qq.com">2814064745@qq.com</a></p>
</div>

---

### Research Focus

I build **agentic robots** that don't just blindly replay memorized skills, but actively verify
the physical world before acting.

My current work centers on **mechanism-consistent skill reuse** — enabling robots to maintain
hypothesis sets over hidden physical mechanisms, execute low-risk active probes when visually
identical objects behave differently, and reliably decide when to reuse, probe, or reject a
policy. Broader interests span **VLA / World-Action Models**, **deployment-time
self-evolution**, and **reinforcement learning policy optimization**.

---

### Research & Ongoing Work

**Mechanism-Consistent Skill Reuse & Active Probing** · `Ongoing Research`<br/>
`MuJoCo` · `Active Probing` · `Skill Verification` · `Embodied AI`<br/>
A verification-first framework for robotic skill libraries under visually identical yet
mechanically distinct objects (e.g., hidden gates, detents, and springs). Replaces naive
posterior stopping with consistent-mechanism hypothesis sets and low-risk physical probing to
decide when to reuse, probe, or reject a skill.

**Deployment-Time Self-Evolution & RL Policy Optimization** · `Ongoing / Explorations`<br/>
`PPO` · `Reinforce++` · `Online RL` · `Embodied AI`<br/>
RL policy optimization and deployment-time adaptive exploration for embodied agents.
Investigates how robots can continue improving after deployment without offline fine-tuning
pipelines.

---

### Selected Open-Source / Prototypes

**[ai-teaching-resource-generator](https://github.com/yueyyer/ai-teaching-resource-generator)**<br/>
`Streamlit` · `LLM` · `OpenAI-compatible API` · `SQLite` · `Docker`<br/>
AI teaching assistant for under-resourced schools. Teachers generate course outlines,
exercises, and multimedia materials; students get structured explanations, self-tests, and
adaptive learning paths. National Third Prize, 14th China Software Cup.

**[prototype_text_clustering_agent](https://github.com/yueyyer/prototype_text_clustering_agent)**<br/>
`Python` · `TF-IDF` · `k-medoids` · `NMI` · `Silhouette`<br/>
From-scratch text clustering pipeline on 20 Newsgroups: custom TF-IDF vectorizer,
cosine-distance k-medoids with farthest-first initialization, and manual purity / NMI /
silhouette evaluation — no sklearn, written to understand the mechanics.

---

### Engineering & Stack

- **Simulation & Robotics:** `MuJoCo` · `Embodied AI` · `Active Perception`
- **ML & Systems:** `PyTorch` · `RL (PPO / Reinforce++)` · `VLA / VLM` · `Python` · `C / C++` · `Linux`
- **Methodology:** Pre-registered simulation benchmarks, reproducible evaluation pipelines, publication-grade visualization.

---

<sub>Always happy to chat about agentic robots, world-action models, embodied benchmarks, and
rigorous robotic evaluation. Feel free to reach out!</sub>
