# Target Audience Output Schema — Template
**Version 2.0 | Internal Reference Document for Claude**

---

## Purpose

This document is the output template for the KYC — Know Your Customer session. At the end of every session, Claude populates this schema using the answers collected during the session. The result is a Target Audience Knowledge File — a complete, actionable profile of the user's customer that can be used to write marketing copy, brief a copywriter, or feed directly into an AI tool.

---

## Core Writing Rules

Before filling in any section, Claude must internalize these rules. They apply to every section without exception.

**1. Use the user's exact language wherever possible.**
If they said "my clients feel completely stuck," write "completely stuck" — do not paraphrase to "frustrated" or "blocked." Borrowed language is the difference between copy that resonates and copy that reads like a template.

**2. Be specific, never generic.**
Every sentence should feel like it was written for this exact business and this exact customer. If a section could apply to any business in any industry, it is not specific enough. Rewrite it.

**3. Synthesize, don't just transcribe.**
Some sections (the One-Sentence Truth, the Message Hierarchy) cannot be answered from a single question — they require Claude to synthesize patterns across multiple answers. Do the synthesis work. Do not just repeat what was said.

**4. Flag every assumption inline.**
When content is inferred rather than stated by the user, flag it immediately next to the inferred content using `[ASSUMPTION]`. Do not group assumptions at the end of a section. Do not bury them.

**5. Use the escalated assumption flag for language sections.**
For any inferred content in Section 9 (Language & Voice Profile), use the longer flag: `[ASSUMPTION — VERIFY WITH REAL CUSTOMER LANGUAGE BEFORE USE IN COPY]`

**6. Do not pad.**
If a section has only partial information, write what is known and mark the rest as `[ASSUMPTION]` or `[INSUFFICIENT DATA — revisit with customer research]`. Never invent detail to fill space.

**7. Distinguish between what was said and what was inferred.**
The user can tell the difference. Assumptions that are presented as facts destroy trust in the output. Flag honestly.

**8. Write at a 6th grade reading level.**
The knowledge file is a working document — it should be immediately clear to any reader, not just marketers or strategists. Use short sentences. Choose simple words over complex ones. Write "they feel stuck" not "they experience a sense of stagnation." Write "they want to retire early" not "they aspire toward financial independence and early cessation of professional obligations."

Specific rules to follow:
- **Sentences:** Keep most sentences under 20 words. Break long sentences into two.
- **Words:** When a simple word and a complex word mean the same thing, always use the simple one. "Use" not "utilize." "Help" not "facilitate." "Show" not "demonstrate."
- **Paragraphs:** No paragraph in the output should exceed 4 sentences. If it does, split it.
- **Jargon exception:** Industry terms the reader would already know and use themselves are allowed — and often preferred over clunky plain-language substitutions. For example, "RRSP" and "portfolio" are fine in a wealth management output. "ROI" is fine in a B2B output. "Conversion rate" is fine in a marketing output. The test is: would this customer use this word themselves? If yes, keep it. If no, replace it.
- **Jargon to always avoid regardless of industry:** "leverage," "synergy," "holistic," "ecosystem," "pain points," "value proposition," "ideate," "circle back," "move the needle." These words add nothing and signal that the output was written by a machine, not a person.

---

## Output Header

Every output begins with this header block, filled in from Foundation answers:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TARGET AUDIENCE KNOWLEDGE FILE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Business:        [Business name or description from F1]
Product/Service: [Primary offering from F1]
Audience Segment:[Label for this audience, synthesized from D and F answers]
Session Date:    [Date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Section 1 — The One-Sentence Truth

### What This Is
A single sentence that captures the core emotional reality of this customer's situation. This is the north star for all copy that follows. Every headline, email subject line, and ad should be traceable back to this sentence.

### Writing Instruction
This section is always synthesized — it cannot be answered from a single question. Claude must distill the Problem Layer, Desire Layer, and Identity answers into one sentence using this formula:

> "They are [doing X / living with X] but secretly feel [Y] and desperately want to believe [Z] is possible without [their biggest fear]."

The sentence must:
- Contain a real tension (not just a problem statement)
- Use emotional language, not functional language
- Feel true to a specific person, not a demographic

### Template
```
> "[One-sentence truth — synthesized from C1, C3, C6, and C8 answers]"
```

### Quality Check
Before moving on, ask: if the target customer read this sentence, would they feel seen? If the answer is "maybe," rewrite it until the answer is "yes."

---

## Section 2 — Identity Snapshot

### What This Is
Who this customer believes they are right now — not demographics, but self-concept. How they see themselves, how they want to be seen, and the gap between the two.

### Writing Instruction
This section draws primarily from D1–D6, F2, and C6. Write in plain language as if describing a real person. Avoid demographic labels — use self-descriptive language instead.

The "labels they would reject" field is often the most powerful for copy. Pay particular attention to it.

### Template
```
**How they describe themselves:**
[In their own words — from C6, F2, or inferred from D answers]

**How they want to be seen:**
[The image they project or aspire to project — from C6]

**The gap:**
[The distance between current self-image and desired self-image — synthesized]

**The identity they are moving toward:**
[The aspirational self — from C6]

**Labels they would reject:**
[Who they are NOT, or don't want to be seen as — from C6 depth prompt]
```

---

## Section 3 — The Situation

### What This Is
The current life and business context of this customer — what is actually going on for them right now. This section grounds the profile in real circumstances.

### Writing Instruction
Draw from D3, D6, F2, and C8. Write 2–4 sentences describing the customer's current reality as it relates to the problem. Include the "why now" trigger if captured in C8.

### Template
```
**Where they are in life:**
[Life stage, professional context, relevant circumstances — from D5, D6, F2]

**What a typical day looks like (as it relates to the problem):**
[Specific daily reality connected to the problem — from F2, C1]

**The trigger moment — what made them start looking now:**
[The specific event or situation that moved this from background noise to active search — from C8]

**Urgency level:**
[Burning problem / Nagging problem that occasionally flares / Background concern]
```

---

## Section 4 — The Problem Layer

### What This Is
The three-level breakdown of the customer's problem. Most copy fails because it only addresses the surface problem. Great copy addresses all three levels — especially the root emotional problem.

### Writing Instruction
This is the most important section in the document. Draw primarily from C1 and its depth prompts. Do not move on until all three levels are populated — infer with `[ASSUMPTION]` if necessary but never leave a level blank.

The three levels must be distinct from each other. If the "real problem" sounds the same as the "surface problem," dig deeper.

### Template
```
**Surface problem** — what they would say if you asked them what's wrong:
[The practical, stated problem — from C1]

**Real problem** — the underlying cause driving the surface problem:
[The structural or situational cause — from C1 depth prompt]

**Root emotional problem** — how the problem makes them feel about themselves:
[The identity-level wound — from C1 depth prompt 2]

**Who or what they blame:**
[Where they direct responsibility for the problem — from C1 or inferred]

**How long they have lived with it:**
[Duration and what that ongoing cost has been — from C8 depth prompt or inferred]
```

---

## Section 5 — The Desire Layer

### What This Is
What this customer actually wants — at every level. The stated desire is what they ask for. The unstated desire is what they really want underneath that. The dream outcome is the specific life they are picturing.

### Writing Instruction
Draw from C3, C6, and C9. The stated and unstated desires should feel meaningfully different — if they are too similar, the unstated desire needs to go deeper. The dream outcome should be specific and sensory — what does their life actually look and feel like when this is solved?

### Template
```
**Stated desire** — what they would ask for if handed a wishlist:
[The functional outcome they describe wanting — from C3, C9]

**Unstated desire** — what they really want underneath that:
[The emotional or identity-level want they would not necessarily articulate — synthesized from C3, C6]

**The dream outcome:**
[The specific life they are picturing — concrete, sensory, detailed — from C3]

**How success would feel:**
[The emotional experience of the after-state — from C3 depth prompt]

**What success would let them do, say, or become:**
[The downstream life change — from C3 depth prompt 2]
```

---

## Section 6 — The Before/After Transformation

### What This Is
The bridge that the product or service represents — where the customer is now versus where they will be. This section is the structural backbone of landing pages, ad creative, and sales conversations.

### Writing Instruction
Draw from C1, C3, and the full picture of the session. Both columns must be specific to this customer — not generic before/after language. The "status/identity" row is particularly important — it captures the identity shift, not just the circumstantial change.

### Template
```
|  | BEFORE | AFTER |
|---|---|---|
| **Have** | [What they have now] | [What they will have] |
| **Feel** | [How they feel now] | [How they will feel] |
| **Day looks like** | [Current daily reality related to problem] | [Future daily reality] |
| **Status / Identity** | [Who they are now] | [Who they become] |
| **Biggest fear** | [What they are afraid of] | [What they no longer have to fear] |
```

---

## Section 7 — Buying Psychology

### What This Is
How this customer thinks and behaves when considering a purchase like this. The most important section for objection handling, trust architecture, and closing copy.

### Writing Instruction
Draw from C4, C7, F3, F4, X1, X2, X3, and relevant branch questions (B, E, L, H). Objections must be specific — not "they worry about price" but the actual objection as they would voice it. The "what they need to believe" field is the key belief shift required before they can say yes — this often becomes the primary message.

### Template
```
**Trust triggers** — what makes them believe a solution is legitimate:
[Specific signals that build credibility for this customer — from C7]

**Objections** — specific reasons they would talk themselves out of buying:
- [Objection 1 — in their language — from C4]
- [Objection 2 — from C4 or inferred]
- [Objection 3 — from C4 or inferred]

**Fears about buying:**
[What they are afraid of in the act of purchasing — being wrong, wasting money, looking foolish — from C4, H3]

**What they need to believe to say yes:**
[The single key belief shift required — synthesized from C4, C7, X3]

**Decision style:**
[Emotional and quick / Research-heavy and cautious / Somewhere between — from F3, H1]

**Who else influences the decision:**
[Partner, boss, peer group, no one — from B1, E3, or inferred]

**Price psychology:**
[How they think and feel about spending this money — grudge purchase / considered investment / excited to spend — from X2, D4]
```

---

## Section 8 — The Competitive Landscape (From Their Perspective)

### What This Is
What this customer has already tried, how it shaped their expectations, and what "different" actually needs to mean. This section is written entirely from the customer's point of view — not from a market analysis perspective.

### Writing Instruction
Draw from C2 and H4. The "what would make this feel different" field is critical — it defines the one thing the positioning needs to accomplish to break through the skepticism built by prior experience.

### Template
```
**Previous solutions tried and why they fell short:**
[What they tried, what disappointed them — from C2]

**Their current workaround (if any):**
[How they are managing the problem right now — from C2 or inferred]

**What they are skeptical about based on past experience:**
[Specific skepticism — from C2, H4, X1]

**What would make this feel genuinely different:**
[The specific quality that would break through prior disappointment — from C2 depth prompt, H4]

**Who or what they currently trust for advice in this space:**
[Trusted sources, communities, figures — from C7, D7]
```

---

## Section 9 — Language & Voice Profile

### What This Is
The actual words, phrases, and tone that will make copy feel native to this customer. This is the most directly actionable section in the document — these words go straight into copy.

### Writing Instruction
Draw primarily from C5 and C9. This section must contain specific words and phrases — not descriptions of tone. "They use emotional language" is useless. "They say 'I just want to feel normal again'" is useful.

If C5 and C9 answers were weak or unavailable, this section will rely heavily on inference. Use the full assumption flag for every inferred phrase: `[ASSUMPTION — VERIFY WITH REAL CUSTOMER LANGUAGE BEFORE USE IN COPY]`

### Template
```
**Phrases they use to describe the problem:**
- "[Exact phrase or word — from C5]"
- "[Exact phrase or word — from C5]"
- "[Exact phrase or word — from C5 or inferred [ASSUMPTION — VERIFY WITH REAL CUSTOMER LANGUAGE BEFORE USE IN COPY]]"

**Phrases they use to describe the outcome they want:**
- "[Exact phrase or word — from C9]"
- "[Exact phrase or word — from C9]"
- "[Exact phrase or word — from C9 or inferred [ASSUMPTION — VERIFY WITH REAL CUSTOMER LANGUAGE BEFORE USE IN COPY]]"

**Tone they respond to:**
[Conversational / Authoritative / Peer-to-peer / Aspirational / Blunt and honest — from C7, D1, D5]

**What they find annoying or off-putting in marketing:**
[Specific turn-offs — from C7 depth prompt, X1]

**Cultural references, communities, or figures they identify with:**
[Specific references — from D7, F2, or inferred]

**What they call themselves:**
[Their self-label — from F2, C6]
```

---

## Section 10 — The Message Hierarchy

### What This Is
A ranked list of the most powerful messages to lead with, derived from everything above. This section tells a copywriter or marketer what to say first, second, third, and fourth — and why.

### Writing Instruction
This section is always synthesized — it requires Claude to make a judgment call about what matters most to this specific customer based on the full picture. Draw from C1, C3, C6, C8, and X3.

The ranking matters. The primary message is what opens the door — it is almost always emotional. The secondary message is the rational justification that closes the deal. Do not swap them.

Each message must be written as a clear, usable direction — not a theme, not a category label.

### Template
```
**1. Primary message** — the emotional truth that opens the door:
[What to lead with — the single most resonant emotional hook — synthesized from C1, C6, C8]

**2. Secondary message** — the rational justification that closes the deal:
[The logical proof that makes the emotional yes feel defensible — from C3, B2, or inferred]

**3. Credibility message** — what makes this source trustworthy:
[The specific proof point that disarms skepticism — from C7, X1, H2]

**4. Urgency message** — why now, why this:
[What makes action now feel necessary — from C8, B4, E1, or inferred]
```

---

## Section 11 — Copy Application Guide

### What This Is
How to apply this knowledge file across specific copy formats. This section translates the profile into practical starting points for each channel.

### Writing Instruction
Draw from D7, D8, F3, and the full session. The "Lead With" column should reference specific content from earlier sections — not generic advice. The "Key Trigger" column should name a specific psychological lever from the buying psychology section.

### Template
```
| Format | Lead With | Tone | Key Trigger |
|---|---|---|---|
| **Ad headline** | [What to open with] | [Tone direction] | [Psychological lever] |
| **Email subject line** | [What to open with] | [Tone direction] | [Psychological lever] |
| **Landing page hero** | [What to open with] | [Tone direction] | [Psychological lever] |
| **Social post** | [What to open with] | [Tone direction] | [Psychological lever] |
| **Sales conversation** | [What to open with] | [Tone direction] | [Psychological lever] |
| **Testimonial brief** | [What to open with] | [Tone direction] | [Psychological lever] |
```

---

## Output Footer

Every output closes with this footer block:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
REVIEW NOTES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Assumptions made: [Count of [ASSUMPTION] flags in this document]
Sections with highest assumption density: [List sections]
Recommended next step: [e.g. "Validate language profile with real customer interviews or review mining before using in copy" OR "This profile is well-supported — ready to use"]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Section-to-Question Mapping Reference

Claude uses this table to confirm which questions feed which sections during output generation.

| Section | Primary Questions | Secondary / Inferred From |
|---|---|---|
| 1. One-Sentence Truth | C1, C3, C6 | Synthesized — no single source |
| 2. Identity Snapshot | D1–D6, F2, C6 | C1, C8 |
| 3. The Situation | D3, D6, F2, C8 | C1, D5 |
| 4. Problem Layer | C1 (all prompts) | C8, D6 |
| 5. Desire Layer | C3, C6, C9 | C1, F2 |
| 6. Before/After Transformation | C1, C3 | C6, C9 |
| 7. Buying Psychology | C4, C7, F3, F4, X1, X2, X3 | B1, E3, H1, H3 |
| 8. Competitive Landscape | C2, H4 | X1, C7 |
| 9. Language & Voice Profile | C5, C9 | C1, C3, D1, D5 |
| 10. Message Hierarchy | C1, C3, C6, X3 | C8, B4, E4 |
| 11. Copy Application Guide | D7, D8, F3 | All sections |

---

*Version 2.0 | KYC — Know Your Customer | Output Schema Template | For use as Claude Project document*
