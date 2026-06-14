# KYC — Know Your Customer

**A free AI-powered tool that helps you understand your target audience at a deep, psychological level — so you can write marketing copy that actually converts.**

---

## What It Does

Most businesses know *who* their customer is on paper but not *why* they buy, *what* they really want, or *what words* they use to describe their own problems. Without that, marketing copy feels generic and fails to convert.

KYC runs you through a structured 20-minute session — asking focused questions about your business, your best customers, and your product. At the end, it produces a complete **Target Audience Knowledge File** you can hand to a copywriter, feed into an AI writing tool, or use directly to write ads, emails, and landing pages.

---

## What You Get

An 11-section audience brief covering:

- **The One-Sentence Truth** — the single emotional reality that drives your customer
- **Identity Snapshot** — who they believe they are and who they want to become
- **The Problem Layer** — surface problem, real problem, and root emotional problem
- **The Desire Layer** — stated vs. unstated wants and the dream outcome
- **Before/After Transformation** — exactly what changes for them
- **Buying Psychology** — objections, trust triggers, fears, and what tips them to buy
- **Competitive Landscape** — what they've tried before and why it failed them
- **Language & Voice Profile** — the exact words and phrases your customers use
- **Message Hierarchy** — what to lead with, what closes the deal, why now
- **Copy Application Guide** — how to apply all of this across ads, emails, landing pages, and social

---

## Requirements

- A [Claude](https://claude.ai) account
- **Claude Pro recommended** ($20/month) — sessions are long and generate large outputs. Free accounts may hit usage limits before the session completes.

---

## Setup — 10 Minutes

### Step 1 — Create a Claude Project

1. Go to [claude.ai](https://claude.ai) and sign in
2. In the left sidebar, click **Projects**
3. Click **Create Project** or the **+** button
4. Name it: `KYC — Know Your Customer`
5. Click **Create**

---

### Step 2 — Upload the Four Reference Files

Inside your new Project, find the **Project Knowledge** section and upload these four files:

| File | What it does |
|---|---|
| `question_bank.md` | Every question Claude can ask, with fallbacks and branch routing |
| `orchestration_logic.md` | The rules governing how Claude runs each session |
| `output_schema.md` | The 11-section template Claude fills in at the end |
| `output_example.md` | A worked example showing what a great output looks like |

> Do not upload `project_instructions.md` or `README.md` — these are not reference files for Claude.

---

### Step 3 — Add the Project Instructions

1. Inside the Project, find the **Project Instructions** field (usually at the top or in Project Settings)
2. Open `project_instructions.md` from this repo
3. Copy the **entire contents** and paste them into the Project Instructions field
4. Click **Save**

---

### Step 4 — Test It

1. Inside the Project, click **New Chat**
2. Type exactly: `Begin`
3. Hit Enter

Claude should respond immediately with a welcome message and the first question. If it does, you're ready to go.

---

## Running a Session

1. Open your KYC Project and start a **New Chat**
2. Type `Begin` and press Enter
3. Answer each question as it comes
4. **For multiple choice questions** — type the option that applies. You can add extra detail in the same message for a richer output. For example: `"Corporate professional — most of my customers are marketing managers at mid-size SaaS companies"`
5. **For open-ended questions** — write as much or as little as you know. More specific = better output.
6. At the end, Claude generates the full Target Audience Knowledge File automatically
7. Copy or save the output

Each new chat is a fresh session. Run as many sessions as you like — one per business, one per customer segment, or one per product.

---

## Tips for Better Results

**Answer with specifics.** "My customers feel overwhelmed" is more useful than "they have problems." The more concrete your answers, the more specific and usable the output.

**Use your customers' actual words.** When asked about language or phrases, give Claude the words you hear in calls, read in reviews, or see in DMs. Verbatim beats paraphrased every time.

**Add context on multiple choice questions.** When you pick a multiple choice option, you can add a sentence or two of extra detail in the same message. Claude treats this as enrichment and produces a richer output.

**One segment per session.** If you serve multiple types of customers, run a separate session for each. A profile for everyone is a profile for no one.

**Don't overthink it.** If you don't know an answer, say so. Claude will either try a simpler follow-up or make a reasoned inference and flag it as `[ASSUMPTION]` in the output. You can review and replace those later.

---

## What the [ASSUMPTION] Flag Means

When Claude cannot get a clear answer to a question, it makes a reasoned inference based on everything else it knows about your business and customers — and flags it with `[ASSUMPTION]` directly in the output.

This is intentional. An educated inference is more useful than a blank section. But you should review every `[ASSUMPTION]` before using the output in live copy, and replace inferred content with real customer data where you can.

Language-related assumptions carry an extended flag: `[ASSUMPTION — VERIFY WITH REAL CUSTOMER LANGUAGE BEFORE USE IN COPY]`

---

## File Guide

```
kyc-know-your-customer/
├── README.md                   ← You are here
├── project_instructions.md     ← Paste this into Claude Project Instructions
├── question_bank.md            ← Upload to Claude Project Knowledge
├── orchestration_logic.md      ← Upload to Claude Project Knowledge
├── output_schema.md            ← Upload to Claude Project Knowledge
└── output_example.md           ← Upload to Claude Project Knowledge
```

---

## How It Works (for the curious)

KYC uses five documents to turn Claude into a structured intake strategist:

- **Project Instructions** tell Claude what role it's playing and the rules it must follow
- **Question Bank** contains 40+ questions across five layers — Demographics, Foundation, Core Insight, Depth (branching by business type), and Gap Fillers — each with fallback questions and depth prompts
- **Orchestration Logic** governs every decision during the session: which questions to ask, how to handle each type of answer, how to detect gaps, and when to close
- **Output Schema** is the 11-section template Claude fills in at the end of every session
- **Output Example** is a fully populated reference output Claude uses as its quality bar

Claude also uses its built-in web search capability to silently research your business after you answer the first foundation question — reading your website, Google Business Profile, and customer reviews to enrich the output without interrupting the session.

---

## License

Free to use and share. If you build on this or share it with others, a credit back to the original is appreciated but not required.

---

*Built with Claude · v2.0*
