# GH-300 Mock Exam: GitHub Copilot Certification Prep

**▶ Live site: https://deepa-sudo.github.io/gh300-mock-exam/**

A free mock exam and study guide for the **GitHub Copilot certification (Exam GH-300)**: 161 practice questions, a 100-minute timed mode, practice mode with explanations, and scores for each domain.

> Not affiliated with GitHub or Microsoft. Exam details below come from the official Microsoft Learn pages (checked December 2026). Copilot and the exam change often, so always confirm with the [official study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/gh-300).

---

## About the exam

| | |
|---|---|
| **Exam code** | GH-300 |
| **Certification** | GitHub Copilot |
| **Level** | Intermediate |
| **Duration** | 100 minutes (proctored; may include interactive questions) |
| **Passing score** | 700 out of 1000 (scaled) |
| **Languages** | English, Spanish, Portuguese (Brazil), Korean, Japanese |
| **Price** | Depends on the country you take it in. Check the certification page when booking |
| **Delivered by** | Pearson VUE: online or at a test center |
| **Validity** | 2 years (GitHub certifications) |
| **Who it's for** | Developers, DevOps engineers, app makers and technology managers |

**Expected background:** you know GitHub basics, can work in at least one programming language, and have used GitHub Copilot hands-on.

**Exam content:** questions mostly cover features that are generally available, plus some widely used Preview features. The skills list was last updated on **7 August 2026**.

---

## What the exam covers

| # | Domain | Weight |
|---|---|---|
| 1 | Use GitHub Copilot responsibly | 15–20% |
| 2 | Use GitHub Copilot features | 25–30% |
| 3 | Understand GitHub Copilot data and architecture | 10–15% |
| 4 | Apply prompt engineering and context crafting | 10–15% |
| 5 | Improve developer productivity with GitHub Copilot | 10–15% |
| 6 | Configure privacy, content exclusions, and safeguards | 10–15% |

### 1. Use GitHub Copilot responsibly (15–20%)
- Risks and limitations of generative AI, ethical use, possible harms and how to reduce them
- Checking AI output before you trust it, and using Copilot responsibly

### 2. Use GitHub Copilot features (25–30%), the biggest domain
- **In the IDE:** turning Copilot on; inline suggestions, chat, CLI and agent mode; content exclusions
- **Copilot CLI:** what it is, how to install it, key commands, interactive sessions, scripts and file handling
- **Features:** Agent Mode, Copilot Edits, MCP, agent sessions and sub-agents, code review, Spaces, Spark, pull request summaries, instructions files, prompt files, chat commands and limits
- **Organization settings:** policies, code review policies, which features each plan has, audit log events, managing subscriptions through the REST API
- **Plans:** Free, Pro, Pro+, Business and Enterprise: who each is for and what each includes

### 3. Understand GitHub Copilot data and architecture (10–15%)
- How your data is used, shared and processed
- How a prompt becomes a suggestion: gathering context → building the prompt → proxy filtering → the model → post-processing
- The life cycle of a code suggestion, and the limits of LLMs and Copilot

### 4. Apply prompt engineering and context crafting (10–15%)
- How to structure a prompt and choose the right context
- Zero-shot and few-shot prompting; best practices
- Chat participants (`@workspace`), chat variables (`#file`), slash commands (`/explain`, `/fix`, `/tests`) and chat history

### 5. Improve developer productivity with GitHub Copilot (10–15%)
- Generating, refactoring and documenting code; learning a new language; creating sample data; modernizing legacy code
- Unit and integration tests, edge cases, assertions, security and performance suggestions

### 6. Configure privacy, content exclusions, and safeguards (10–15%)
- Content exclusions: who can set them, what they can and can't do, how long changes take to apply
- Editor settings, who owns Copilot's output, and its limits
- The public code matching (duplication) filter
- Troubleshooting missing suggestions and exclusions that don't work

---

## Study material

### Official (start here)
- 📘 [GH-300 study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/gh-300): the exact list of skills measured
- 🎓 [GitHub Copilot Fundamentals, Part 1](https://learn.microsoft.com/training/paths/copilot/): free learning path
- 🎓 [GitHub Copilot Fundamentals, Part 2](https://learn.microsoft.com/training/paths/gh-copilot-2/): Agent Mode, MCP and advanced features
- 📝 [Certification page](https://learn.microsoft.com/credentials/certifications/github-copilot): booking, price and a free official practice assessment
- 🖥️ [Exam sandbox](https://aka.ms/examdemo): try the exam interface before test day

### By domain
| Domain | Resources |
|---|---|
| Responsible AI | [Responsible AI with GitHub Copilot](https://learn.microsoft.com/training/modules/responsible-ai-with-github-copilot/) |
| Features & plans | [Plans for GitHub Copilot](https://docs.github.com/copilot/about-github-copilot/plans-for-github-copilot) · [Copilot docs](https://docs.github.com/en/copilot) |
| Data & architecture | [GitHub Trust Center](https://github.com/trust-center) |
| Prompt engineering | [Prompt engineering for Copilot Chat](https://docs.github.com/copilot/using-github-copilot/copilot-chat/prompt-engineering-for-copilot-chat) |
| Productivity | [Developer use cases for AI with Copilot](https://learn.microsoft.com/training/modules/developer-use-cases-for-ai-with-github-copilot/) |
| Testing | [Develop unit tests using Copilot tools](https://learn.microsoft.com/training/modules/develop-unit-tests-using-github-copilot-tools/) |
| Privacy & safeguards | [Content exclusion](https://docs.github.com/copilot/managing-copilot/configuring-and-auditing-content-exclusion) |

---

## Facts worth memorizing

- **Passing score:** 700 / 1000
- **Content exclusions** take **up to 30 minutes** to apply. They're set in repository, organization or enterprise settings, and they **aren't available on Copilot Individual/Pro**, so you need Business or Enterprise.
- **Excluded files** get no suggestions and aren't used as context. Copilot can still see their contents if code that isn't excluded refers to them.
- **Business & Enterprise data:** prompts and suggestions are kept for up to **28 days** (IDE code completions aren't kept at all); user engagement data is kept for **2 years**. Business and Enterprise data isn't used to train the model.
- **Public code filter:** blocks suggestions of about **150 characters** that match public code. It's set in org or enterprise **Settings → Copilot → Policies**. Leaving it on is a condition of GitHub's **IP indemnity**.
- **Knowledge bases** were an Enterprise feature; check whether **Spaces** have replaced them in the current docs.
- **Audit logs** track admin activity such as policy and setting changes and seat assignments, *not* individual suggestions.
- **CLI:** the older `gh copilot suggest` / `gh copilot explain` (aliases `ghcs` / `ghce`) vs the newer standalone **Copilot CLI** (`npm install -g @github/copilot`). Know both.
- **Prompting:** be clear, specific and short; give examples (few-shot); keep related files open; use `@workspace`, `#file` and slash commands.

---

## Using the mock exam

| Mode | What it does |
|---|---|
| **Mock exam** | Random questions, a 100-minute timer, answers revealed only after you submit. Scored out of 1000 with a breakdown by domain. |
| **Practice** | Check each answer as you go and see the explanation. |
| **My wrong answers** | Repeats every question you've missed until you get it right. |
| **Practice this domain** | One-click practice for a single domain, from the study material section. |

Extras: flag questions for review, keyboard shortcuts (`1–5` choose, `←` `→` move, `F` flag, `Enter` check/next), and progress saved in your browser.

**Note:** a few questions have disputed or outdated answers. These show a **"Check this"** note explaining the issue. The 2026 exam update added newer topics (Copilot CLI, Spaces, Spark, sub-agents, instructions and prompt files) that this question bank covers only lightly, so study them from the official docs.

### Suggested 4-week plan
1. **Week 1:** read the study guide, finish Fundamentals Part 1, and take one mock exam as a baseline.
2. **Week 2:** finish Part 2, then use practice mode domain by domain, weakest first.
3. **Week 3:** try Chat, the CLI, Agent Mode and content exclusions in a real project, and redo your wrong answers.
4. **Week 4:** take 2–3 full timed mock exams plus the official practice assessment. Book when you score a steady 800+.

---

## Exam-day tips
- Register with a **personal Microsoft account** (Microsoft recommends this over a work or school account).
- Try the **exam sandbox** first so the interface feels familiar.
- For online exams: test your system ahead of time, clear your desk, and keep a photo ID ready.
- Read every "Choose two/three" carefully: you need *all* of the correct answers to get the point.
- Flag hard questions and come back to them; don't let one question eat your time.

---

## Disclaimer
This is an independent study aid. It is not affiliated with, endorsed by or sponsored by GitHub or Microsoft. GitHub Copilot is a trademark of GitHub, Inc. Questions are for practice only and don't guarantee exam results.
