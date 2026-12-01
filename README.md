[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1000&color=58A6FF&center=true&vCenter=true&width=600&lines=AI%2FML+Engineer+%C2%B7+Full-Stack+Developer;Forensic+NLP+%C2%B7+Seismic+ML+%C2%B7+Next.js)](https://git.io/typing-svg)

# Akhil Sajan Mathew

**Computer Science Engineering graduate (2026)** · Kerala, India · MBCCET Peermade

## About me

I specialize in **AI/ML** and **full-stack web development**, building end-to-end systems — from forensic NLP models that detect psychological manipulation, to a retrieval-augmented question-answering app for farmers, to high-performance Next.js applications with headless CMS backends.

I build systems that detect manipulation in text and earthquakes in waveforms — then ship the websites that present them.

When I'm not training models, you'll find me leading technical ops for college fests and hackathons.

## Currently

- 📡 **Running** [Job Radar](https://github.com/akhil-sajan-mathew/job-radar-agent) — an LLM pipeline that finds, filters and scores job postings every 2 hours and sends matches to Telegram
- 🧠 **Researching** [ManTacAi](https://github.com/akhil-sajan-mathew/ManTacAi) — forensic NLP with fine-tuned BERT & DistilRoBERTa
- 🌾 **Building** [Krishi RAG](https://github.com/akhil-sajan-mathew/krishi-rag) — answers farmers' questions in English and Hindi from official PDFs, with page citations
- 🌱 **Learning** model deployment pipelines and Three.js

## Tech stack

**AI / ML**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)

**Web / Tools**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Sanity](https://img.shields.io/badge/Sanity-F03E2F?style=for-the-badge&logo=sanity&logoColor=white)

## Featured work

### Krishi RAG — Farmer Question Answering
**RAG** · Python · FastAPI · Postgres + pgvector · bge-small embeddings · Redis · Docker

A question-answering app for Indian farmers in English and Hindi. It answers only from six official agricultural PDFs, cites the document and page, and says so when the sources don't cover a question.

- Hybrid retrieval (vector + keyword search with rank fusion), a cross-encoder reranker, and code that validates every citation
- **88%** of questions have the right page in the top 5 results · **~76%** of English answers fully correct (60 hand-checked questions)
- Hindi retrieval recall **0.86** after question translation, up from **0.00** without it
- Deployed and tested with Docker and Caddy for HTTPS; the deployment guide is in the repo

[![Source code](https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/akhil-sajan-mathew/krishi-rag)

---

### Job Radar — LLM Job-Matching Pipeline
**LLM engineering** · Python · Gemini API · SQLite · GitHub Actions · Cloudflare Workers

A pipeline I use every day: it collects postings from 25+ company career boards, a jobs API and alert emails, removes duplicates, senior roles and paid-course scams in code, scores the rest against my resume with Gemini, and sends the matches to Telegram.

- Runs every **2 hours** via GitHub Actions, started by a Cloudflare Worker that also answers Telegram commands in about a minute
- Stays within free-tier limits: daily request budget, fallback model, every quota-limited API call counted before it's made
- Prompt-injection filtering, cover notes from a draft-review loop whose code checks every fact, **116** automated tests

[![Source code](https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/akhil-sajan-mathew/job-radar-agent)

---

### ManTacAi — Forensic AI System
**Forensic NLP** · Python · PyTorch · BERT · DistilRoBERTa

Engineered a forensic NLP pipeline to detect psychological manipulation in conversational text.

- Fine-tuned DistilRoBERTa on nearly **10,000** examples across **18** manipulation tactics
- **94.3%** accuracy · **0.94** weighted F1 on a held-out test set
- **0.99** F1 on emergency (self-harm and violence) messages · **1.00** on coercive control
- Embedding-based detection of coded threats, a context engine that tracks the cycle of abuse, and Word/PDF evidence reports

[![Source code](https://img.shields.io/badge/Source_Code-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/akhil-sajan-mathew/ManTacAi)

---

### SeismicQuake — Earthquake Wave Classifier
**Team project** · Python · TensorFlow · Scikit-learn · Pandas

Deep learning models for early earthquake detection from seismic waveforms. **YIP 7.0 District Winner.**

- Trained on **1.2M+** seismic traces from the Stanford Earthquake Dataset (STEAD)
- Earthquake detection **96.8%** accuracy (AUC 0.996) · P/S/surface wave classification **99.7%**
- Magnitude estimated from the first 4 seconds of the P-wave, within ±1.0 for **93%** of events

*My role: ML pipeline, feature engineering, and model evaluation*

[![Team repo](https://img.shields.io/badge/Team_Repo-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/JustineBijuPaul/seismicquake)

---

### Vinayak & Varghese Architecture Platform
**Private client project** · Next.js · Tailwind CSS · Framer Motion · Sanity CMS

Delivered a production website for an architecture firm (Feb - May 2026): animated project galleries, Portable Text rendering, an embedded Sanity Studio so the firm edits its own content (migrated from Grav CMS), and an SMTP contact form.

*Client project: the codebase is private. Screenshots and a walkthrough are available on request.*

## Leadership

| Role | Event | When |
|------|-------|------|
| Head Technical Coordinator | College Tech Fest — MBCCET Peermade | Jan – Feb 2026 |
| Organizing Core Committee | HashItUp Hackathon (24hr national) — MBCCET | Jun – Sep 2025 |

## GitHub stats

<img height="180" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=akhil-sajan-mathew&theme=github_dark" />
<img height="180" src="https://streak-stats.demolab.com/?user=akhil-sajan-mathew&theme=dark&hide_border=true&ring=58a6ff&fire=58a6ff&currStreakLabel=58a6ff&sideLabels=c9d1d9&dates=c9d1d9&background=0D1117" />

## Certifications

- Deep Learning Specialization - **DeepLearning.AI**
- Python for Data Science — **NPTEL** (Silver Distinction)
- Python Automation — **Google**

## Connect

[![Email](https://img.shields.io/badge/Email-asajanmathew%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:asajanmathew@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/akhil-sajan-mathew)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/akhil-sajan-mathew)

## Contribution graph

![Snake animation](https://raw.githubusercontent.com/akhil-sajan-mathew/akhil-sajan-mathew/output/github-contribution-grid-snake-dark.svg)

---

<sub>B.Tech CSE (2026) @ MBCCET · KTU · CGPA 7.56</sub>
