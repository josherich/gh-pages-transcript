---
title: "Agentic Workflows for Mathematical Research" 
date: "2026-12-09"
slug: 2026-12-09-agentic-workflows-for-math-research
categories: podcast nyu-courant
tags: [podcast_script]
---

[Scott Armstrong | Agentic workflows for math research in late 2026](https://www.youtube.com/watch?v=K0LY3_gnu3w)

## Introduction: A Snapshot in Time

Welcome to this presentation from the NYU Courant Institute featuring **Scott Armstrong**, a researcher from Paris known well to the New York mathematics community. The talk is titled **"Agentic Workflows for Math Research in Late 2026"**, reflecting a very specific moment in space and time. While everything presented will likely be outdated within a few months, it provides a practical snapshot of how AI agents can assist with mathematical research. Rather than speaking from a position of absolute authority, this perspective comes from personal experimentation, acknowledging that others in the room may already use these tools even more effectively. Audience members are encouraged to ask questions at any point despite the room's size.

This discussion deliberately avoids deep philosophy, vague analogies, or abstract musings about how mathematicians should feel about AI. Instead, the workflow presented here was forged out of bitter failure—spending millions of tokens, wasting entire weeks on failed approaches, and compiling an extensive list of practices never to repeat. What remains is a system built strictly on what *not* to do.

For the record, Scott is not an AI shill nor secretly funded under the table by AI labs like Anthropic or OpenAI. All financial transactions flow strictly from his personal checking account to the AI companies. His sole institutional affiliations are **CNRS** and **NYU**.

Currently, his AI setup involves multiple subscriptions: a **Gemini** account added recently after realizing its model had become exceptionally strong for math research, three **ChatGPT** accounts, three **Claude** accounts, and several smaller Claude accounts acquired at a 15% discount through the Claude Scientist plan. Keeping all accounts logged in simultaneously allows rapid switching to maximize token consumption. Because the Twitter account monitoring Codex resets announced a reset scheduled for that evening, giving this talk induced a bit of nervousness over unburnt tokens that would soon need to be run.

---

## Technical Setup and Core Motivations

The technical environment avoids browser interfaces entirely, relying instead on normal terminal windows running **Codex**, **Claude Code**, and **Anti-Gravity** (the Gemini equivalent of Claude Code). These terminal sessions run inside **tmux** (a terminal multiplexer) hosted on a remote server, allowing sessions to persist uninterrupted when closing laptops or traveling.

The primary motivation for using AI agents stems directly from the nature of mathematical research in analysis and partial differential equations. In recent years, a major portion of Scott's work involved taking a three-to-four-page proof outline—which is conceptually clear and convincing—and spending two full years working 80-hour weeks to produce a final proof 30 times longer. While writing the initial short outline feels like working as a physicist and is deeply engaging, spending 100 consecutive weeks filling in routine \\(\varepsilon\\)-\\(\delta\\) limit calculations is tedious. 

In analysis, many long analytic arguments feel like mechanical calculations that ought to write themselves. Rather than enjoying the \\(\varepsilon\\)-\\(\delta\\) struggle for its own sake, the goal is to justify the intuitive physical arguments, prove more theorems, and move on. If AI agents can automate paper writing and reduce the manual slog, it allows mathematicians to prove more ambitious theorems faster.

---

## Research Context: Making Renormalization Group Arguments Rigorous

Scott's specific field of research involves making large-scale "zooming out" **renormalization group (RG)** arguments mathematically rigorous. In statistical physics, physicists use heuristic RG flow arguments to track effective behavior across scales, deriving effective ordinary differential equations (ODEs) for quantities as a function of log scale. Kenneth Wilson received a Nobel Prize for expanding these ideas, yet mathematical proofs remain extremely rare. 

Scott and his collaborators work on finite-dimensional analogues—such as diffusion processes rather than full quantum fields—where physics offers concise three-page heuristic arguments that require **150 pages of rigorous mathematics** to prove fully. Automating these lengthy proofs is the central driver for building agentic workflows.

---

## The Evolution of an AI Workflow (2025–2026)

### Early Experiments: From Amusements to \$200 Subscriptions
Scott initially bought a ChatGPT subscription for amusement, asking simple math questions without expecting serious help. A major breakthrough occurred during a summer vacation a year and a half prior (summer 2025). He asked ChatGPT to locate a paper in the literature containing the proof of a specific lemma he had struggled with for a week. Instead of citing a paper, ChatGPT proved the lemma on the spot. 

Astonished by this result, he immediately upgraded to a **\$200/month Pro subscription**, despite it representing roughly 10% of a French academic salary, assuming he would cancel after a single month.

### Three Core Capabilities in Fall 2025
By fall 2025, AI models excelled at three primary tasks:
1. **Brainstorming Partner**: Acting as a collaborative sounding board that listens to big-picture ideas, connects concepts to existing literature, and suggests potential proof directions.
2. **Patient Tutor**: Explaining technical subjects like field theory step-by-step at his exact level of understanding, without the implicit assumptions or impatience of human experts like Roland Bauerschmidt.
3. **Proof & Typo Checker**: Operating both at a zoomed-in level (finding typos) and a zoomed-out level (reviewing paper introductions).

### The Dream of Full Generation and the "Slop" Disaster
Naturally, the goal became feeding a three-to-four-page proof outline into the AI and receiving a complete, rigorous paper. Around Christmas 2025 / early 2026, Scott added a Claude subscription following the release of Claude Code. 

His initial workflow was primitive: manually copy-pasting LaTeX code back and forth between browser windows containing ChatGPT and Claude. Within a week, he generated a **70-page paper draft**. However, reading the output revealed a disaster: a subtle divide-by-zero error early in the text had cascaded into a mess of mathematical "slop," rendering the entire document useless. Frustrated by wasted time and tokens, he realized that automated generation requires an absolute, machine-checked proof verification mechanism.

---

## The Formalization Breakthrough: Discovering Lean

### Lean, Mathlib, and Analysis Tools
Attending a seminar in Paris reintroduced Scott to **Lean formalization**, a topic he had first heard about from logicians in graduate school during the 2000s. When he asked an AI agent during the talk how long it would take to formalize the **De Giorgi-Nash-Moser theorem**, the model estimated it would require four full-time Lean experts working for two to four years.

A critical distinction exists between **Lean** (the underlying proof language and compiler) and **Mathlib** (the community-maintained library of verified Lean theorems). Mathlib maintains rigorous code standards driven by ~20 maintainers and 770+ contributors, but historically lacked analysis tools, missing even the definition of \\(H^1\\) Sobolev spaces or Lebesgue integration essentials beyond basic measure theory.

### How Lean Verification Works
In Lean, a user writes a source file containing proof tactics. The elaborator compiles this file into a fully detailed logical tree, which is then verified by a small, trusted kernel (~a few thousand lines of code). Because five independent kernel implementations exist, a proof accepted by the kernel is guaranteed to be correct. 

To ensure the Lean source statement genuinely matches the intended natural language theorem without definitions being tampered with mid-proof, a tool called a **comparator** strips the proof, extracts the raw statement, and verifies it across independent kernels.

### Accidental Formalization of De Giorgi-Nash-Moser (March 2026)
Julia Kempe (NYU) offered Scott access to **10,000 AI agents** to formalize analysis theorems using un-copyrighted lecture notes. Scott ran his rough notes through Claude to polish them and passed them along. When the 10,000 agents immediately stalled on early lemmas—such as proving the existence of a smooth cutoff function—Julia expressed frustration. 

Scott stepped in, asked Claude to install Lean, and spent three hours guiding the agent to prove the cutoff function lemma. He discovered a vital principle: when a human mathematician provides key structural guidance (such as providing an explicit formula, or adding \\(\varepsilon > 0\\) and letting \\(\varepsilon \to 0\\)), agents can complete formal proofs rapidly. By guiding the agents for two weeks, he successfully generated **50,000 lines of verified Lean code** formalizing De Giorgi-Nash-Moser.

---

## The Acceleration Curve: From Weeks to Hours

Throughout 2026, formalization speeds accelerated dramatically:
* **March 2026**: 2 weeks of human guidance for De Giorgi-Nash-Moser.
* **May 2026**: 1 month of maxed-out token burning (across 3 Claude and 2 ChatGPT accounts) to formalize a 150-page paper at Courant.
* **July–August 2026**: 5 to 10 days for a paper of similar length.
* **Late 2026**: 1 to 3 days (or as little as 24 hours) per paper.

During September and October 2026, Scott formalized over **20 major mathematical papers**:
* **Caffarelli-Kohn-Nirenberg**: Formalized in a single weekend with Vlad Vicol and collaborators.
* **Vlad Vicol's Paper**: Formalized after a viral tweet sparked correctness anxieties.
* **Hörmander & Stein Hypoelliptic Theory**: Formalized the entire theory from Stein's book in 48 hours.
* **Stability of Matter**: Formalized 5 to 6 classical papers by Elliott Lieb and collaborators.
* **Fröhlich & Spencer Papers**: Formalized several papers, cataloging 61 hidden typos in the process.
* **Liouville Conformal Field Theory**: Formalized the Annals paper by Rémi Rhodes and Vincent Vargas, defining the Gaussian Free Field from scratch.
* **Regularity Structures**: Formalized Martin Hairer et al.'s 11-author paper within 24 hours of its arXiv release.
* **Wave Turbulence**: Formalized Deng and Hani's massive paper, generating **1.8 million lines of Lean code** (comparable to the entire size of Mathlib) over 5 days of multi-agent execution.

### Four Core Reasons to Formalize in Lean
1. **Instant Refereeing**: Reviewing submitted papers in a single day rather than grinding line-by-line for months.
2. **Typo Elimination**: Catching every subtle typo and oversight in one's own papers.
3. **Unshakeable Credibility**: Providing undeniable proof of correctness for controversial or counter-intuitive theorems.
4. **Agent Intelligence Boost**: Formalized Lean code serves as perfect context that dramatically enhances agents' mathematical reasoning for subsequent tasks.

---

## Architecture and Orchestration: Inside the Multi-Agent System

### Terminal Setup and Model Roles
The current setup relies on **Claude Opus** operating on High or Extra High effort as the central **Orchestrator ("the boss")**. The human user interacts *only* with the Opus orchestrator. Opus then manages and launches worker agents (Codex / ChatGPT-based models, or Sonnet if GPT tokens run low) to write the actual Lean code. Auditing agents run concurrently to inspect progress.

Everything executes in **tmux** on a remote Java server (provided by Jamba), ensuring that scripts run continuously regardless of local network interruptions. Custom skill files instruct the agents on specific roles.

### The 5-Step Formalization Workflow
1. **Initialization**: Provide six lines of instruction, point the orchestrator to custom skill files, and provide the target paper.
2. **Freezing and Hashing Statements**: Extract key proposition and theorem statements, convert them to Lean, and hash them so worker agents cannot alter definitions to cheat (a rule established after worker agents previously redefined ellipticity to mean the identity matrix to make proofs trivial).
3. **Dependency Graph Construction**: Construct a detailed logical graph mapping every sub-claim and lemma (often ~1,000 nodes for 20 frozen statements), auditing the paper for logical gaps or unstated dependencies.
4. **Automated Parallel Proving**: Worker agents prove graph nodes in parallel while Opus sub-agents audit the code.
5. **Comparator Verification**: The comparator verifies the complete Lean codebase against independent kernels.

---

## Translating Lean Back to English and Fixing the Literature

### De-Spaghettifying Proofs and the `unslopification` Pipeline
When AI labs or researchers release Lean-only proofs (such as OpenAI's Yang-Mills existence drop or Navier-Stokes work), converting raw Lean back into readable natural language is necessary. Raw agent translation produces overwhelming micro-detail; Martin Hairer's initial translation of Yang-Mills yielded **1,240 pages** because it included explicit proofs of basic calculus facts like geometric series convergence.

Using custom `unslopification` skill files, the workflow coarse-grains the dependency graph, writes a 40-page heuristic overview with key statements in the first half, and places detailed proofs in the second half, guarded by auditing agents to prevent translation drift. 

In one instance, a 213-page spaghettified AI proof was compressed down to **100 modular pages**, which then formalized in Lean in just 6 hours.

### Discoveries in the Literature
Formalization frequently uncovers novel mathematical insights:
* **Sly et al. (First-Passage Percolation)**: When agents stalled on the original 200-page proof, worker agents discovered a brand-new mathematical shortcut that compressed the proof down to **20 pages**.
* **Ahlberg & Hoffman (FPP)**: Agents identified an unjustified exchange of limits and discovered a new, complete proof without limit exchanges, enabling an extension of OpenAI's work.
* **Bałaban (Non-Linear Sigma Model)**: Formalizing 1.5 million lines of Lean code identified **7 un-fixable gaps** in the original quantum field theory papers.

---

## The Full Autonomous Research Loop (Late 2026 and Beyond)

The complete autonomous research loop operates as follows:
1. **Human Intuition**: The human mathematician inputs a high-level proof outline or strategic direction.
2. **Orchestrated Generation**: Opus orchestrates worker models—including **Astra**, **Fable**, and **Neon** (a Gemini model with high mathematical creativity).
3. **Auditing & Iteration**: Soul and Opus agents audit raw outputs (filtering Neon's creative ideas) in a continuous loop until tokens run out or the problem is solved.
4. **Drafting, Formalizing, and Reading**: The pipeline drafts English text, formalizes it in Lean, simplifies the structure, and finally prints a verified paper for human review—the only step where human reading is required.

While human expertise remains essential in late 2026 to steer high-level strategy and intuition, Scott concluded with a candid prediction: by late 2027, human mathematical expertise in this process may very well be worth zero.
