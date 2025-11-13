# 🌕 Prompt Mastery Program — 13 → 16 Nov 2025

A 3-day deep-practice + 1-day reflection plan designed by **Satya Nani** to master
**AI & Coding Prompts, SEO & Marketing Prompts, and Creative & Portfolio Prompts**.
All work is version-controlled and auto-committed via GitHub Actions.

---

## 🧩 Day 1 — AI & Coding Prompts (13 Nov 2025)

**Goal:** learn to communicate with Generative AI like a senior developer.

### 🧠 Concept Lab (10 – 1)
- Prompt-anatomy: role · goal · constraint  
- Optimisation prompt  
You are a senior Java dev. Optimise this Spring-Boot loop for performance.

markdown
Copy code
- Output: before/after code + explanation (batching, parallelism).

### 🧰 Hands-on Build (2 – 5)
- CRUD generator prompt  
Generate full-stack CRUD (Flask + MySQL + TailwindCSS) with comments.

diff
Copy code
- Streamlit + LangChain prompt  
Create Streamlit chatbot using LangChain + Ollama LLaMA3 model.

yaml
Copy code
- Output: `.py` files + architecture notes.

### 🔍 Review (6 – 9)
- Document learnings in `AI_Prompt_Notes.md`.
- Commit & push → triggers `auto-commit.yml`.

---

## 🔍 Day 2 — SEO & Marketing Prompts (14 Nov 2025)

**Goal:** build AI-driven growth & analytics skills.

### 🧠 Morning (10 – 1)
- ```
You are an SEO strategist. Generate keyword clusters for a Java + AI developer portfolio.
scss
Copy code
Write meta-titles & descriptions (≤ 160 chars) for top 5 blogs.
🧩 Afternoon (2 – 5)
scss
Copy code
Create LinkedIn content calendar (5 posts / week) promoting AI projects.
css
Copy code
Build Power BI prompt chain to visualise keyword rank vs traffic.
📊 Evening (6 – 9)
Save results → SEO_Marketing_Prompts_14Nov25/

Commit message:
Uploaded SEO & Marketing prompt stack – Keyword + Meta + Blog

✍️ Day 3 — Creative & Portfolio Prompts (15 Nov 2025)
Goal: craft your professional narrative & brand tone.

🧠 Morning (10 – 1)
pgsql
Copy code
Write an "About Me" blending tech excellence with humility and faith.
csharp
Copy code
Summarise 42 certifications into 4 lines (ATS + SEO friendly).
🧩 Afternoon (2 – 5)
java
Copy code
Draft case-study for Streamlit chatbot project (problem → solution → impact).
mathematica
Copy code
Write sample LinkedIn post celebrating 37 GitHub repos.
🎨 Evening (6 – 9)
Save outputs → Creative_Portfolio_Prompts_15Nov25/

Commit message:
Added creative portfolio prompts + LinkedIn storytelling examples

🌿 Day 4 — Rest & Reflection (16 Nov 2025)
Goal: integrate learning & recharge spiritually.
Tasks:

Journal insights in Reflections_16Nov25/Reflection.md

Optional gratitude note acknowledging Jesus & Lord Jagannāth.

No screens ≥ 6 h; plan next cycle for Jupiter–Venus phase.

🧰 GitHub Workflow
Structure
arduino
Copy code
PromptMastery_Nov2025/
├── AI_Coding_Prompts_13Nov25/
├── SEO_Marketing_Prompts_14Nov25/
├── Creative_Portfolio_Prompts_15Nov25/
├── Reflections_16Nov25/
└── .github/workflows/auto-commit.yml
auto-commit.yml
yaml
Copy code
name: Daily Auto Commit
on:
  schedule:
    - cron: '45 17 * 11 4-6'   # 17:45 UTC → 23:15 IST (Thu–Sat)
  workflow_dispatch:
jobs:
  push:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: |
          git config user.name "Satya Nani"
          git config user.email "your-email@example.com"
          git add .
          git commit -m "Auto-commit: Daily prompt uploads $(date)"
          git push
Daily manual push
bash
Copy code
git add .
git commit -m "Added Day-X prompts and outputs"
git push origin main
✨ Outcome
By 16 Nov 2025, this repository will contain:

Module	Deliverable
AI & Coding	Complete prompt toolkit + optimized Java example
SEO & Marketing	Keyword plans + ad/LinkedIn content templates
Creative & Portfolio	Case studies + personal brand assets
Reflection	Journal + gratitude note

💫 Effort documented = Effort multiplied.
With discipline and faith, every commit marks growth in skill and spirit.

yaml
Copy code

---

This `README.md` becomes the **index** for your GitHub repository—clearly showing visitors what each folder, prompt, and workflow does.






