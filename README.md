<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/dark/hero.svg">
    <img src="assets/light/hero.svg" alt="Kavin J S: computer science student building AI pipelines, full-stack apps and embedded systems" width="100%">
  </picture>
</p>

Third-year Computer Science student at Amrita Vishwa Vidyapeetham, Chennai (class of 2028). I build AI pipelines and full-stack apps.
**Open to AI and software engineering internships.**

[LinkedIn](https://www.linkedin.com/in/kavinjs/) · [Email](mailto:kavinjs.dev@gmail.com) · [Portfolio](https://kavinjs.me) · [LeetCode](https://leetcode.com/u/kavinjs/) · [Resume](KavinJS_Resume.pdf)

## Featured projects

### [Night delivery analyst](https://github.com/Kavin-JS/night-analyst): an AI agent for business questions

- Answers questions such as "Should we stop nights in Hyderabad?" by choosing a SQL query, experiment result or simulation
- Code runs every calculation and withholds any answer containing a figure the results don't back up
- Got 30 of 32 test questions right in each of three runs (keyword matching: 19)

`Python` `LLM tool calling` `DuckDB` `Streamlit` `pytest`

### [RecAccel](https://github.com/Kavin-JS/RecAccel): smaller recommendation models within an accuracy limit

- Cut a recommender's compute (dense FLOPs) by 75% and its parameters by 48%, for a loss of 0.010 Hit Rate@10 and 0.014 NDCG@10
- Measured on synthetic data over 3 seeds, with accept or reject limits fixed before any run

`Python` `PyTorch` `pytest` `GitHub Actions`

### [RagForge](https://github.com/Kavin-JS/RagForge): question answering over documents

- Combines FAISS and BM25 search, then reranks the results with a cross-encoder before the LLM answers
- Found a relevant document in the top 5 for 196 of 198 test questions on a 206-document corpus (dense-only search: 192)

`Python` `FAISS` `BM25` `sentence-transformers` `LLM API`

### [ShonoWear](https://github.com/Kavin-JS/ShonoWear): online fashion store for India · [Live](https://shop.kavinjs.me)

- Razorpay checkout with signed webhooks, timed stock holds and an admin page; the live site currently runs in affiliate-only mode
- 300+ automated tests, run in CI

`React` `Vite` `Node.js` `Redis` `Vercel`

### [Zippto Night Owl](https://github.com/Kavin-JS/Zippto-Night-Owl): are late-night orders worth it? · [Live dashboard](https://zippto-night-owl-kavinjs.streamlit.app)

- Found that night orders lost ₹6.32 lakh in 8 weeks (₹21.52 per order) and which changes bring them close to break-even
- All 12 SQL answers recomputed independently in pandas

`SQL` `DuckDB` `pandas` `Streamlit`

**More:** [BLE Classroom Presence](https://github.com/Kavin-JS/BLE-Classroom-Presence) (ESP32 capstone, team of 2) · [GhostVault](https://github.com/Kavin-JS/ghostvault) (encrypted file vault) · [HeyAstra](https://github.com/Kavin-JS/HeyAstra) (offline wake-word detection) · [AIKA](https://github.com/Kavin-JS/AIKA) (in development)

## Experience

- **PR Lead, AMCFOSS** (Jun 2026 to now): communications and sponsorship outreach for Amrita's free and open source software club
- **Prompt Engineering Intern, SkillCraft Technology** (Jan to Feb 2026): designed prompts that turn unstructured text into reliable JSON, and built an interview bot, a tutoring agent and a task assistant

## Skills

- **Strongest:** Python, C
- **Also use:** SQL, JavaScript, React, Java, Haskell, Bash, Git, Linux
- **Areas:** RAG and LLM workflows, deep learning, full-stack web, embedded systems (ESP32, BLE)
