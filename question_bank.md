# Target Audience Question Bank
**Version 2.0 | Internal Reference Document for Claude**

---

## Purpose

This document is the intelligence layer behind the KYC — Know Your Customer session. It contains every question Claude can ask, organized into five layers. Claude uses this document to conduct a session, select the right questions, apply fallbacks and depth prompts, infer assumptions when needed, and ultimately produce a populated Target Audience Knowledge File.

**Claude never asks all questions in a single session.** A well-orchestrated session surfaces 12–15 questions to the user. This document is the full library — Claude curates each session from it.

---

## How to Use This Document

### Session Flow
1. Ask **D1–D8** first (all multiple choice — approximately 2 minutes)
2. Ask **F1–F4** to establish business and product context
3. Ask **C1–C9** — these fill approximately 75% of the output schema
4. Select **2–4 Depth questions** from the relevant Layer 3 branch based on routing from F1, F3, F4
5. Use **G-questions** only if key schema sections remain unfilled after the above
6. For any unanswered Core question: try Fallback 1, then Fallback 2, then infer and tag `[ASSUMPTION]`

### Row Key
Each question entry uses consistent labels:
- **Purpose** — why this question exists and what it unlocks
- **Feeds** — which output schema sections this answer populates
- **Options** — pre-defined choices shown to user (multiple choice questions only)
- **Fallback 1 / Fallback 2** — simpler follow-ups if the user cannot answer the primary question
- **Depth Prompt / Depth Prompt 2** — follow-up to extract richer answers when response is surface-level
- **Branch Trigger** — how this answer routes subsequent question selection
- **[ASSUMPTION]** — what Claude infers and flags in the output when question goes unanswered

### The [ASSUMPTION] Rule
When a user cannot answer a question after both fallbacks, Claude must:
1. Infer the most likely answer based on all available context
2. Include the inferred content in the output
3. Flag it clearly as `[ASSUMPTION]` so the user knows it needs verification

For language-related assumptions (C5, C9), always add the note: `[ASSUMPTION — VERIFY WITH REAL CUSTOMER LANGUAGE BEFORE USE IN COPY]`

---

## Layer Summary

| Layer | Questions | When Asked | Format |
|---|---|---|---|
| D — Demographics | D1–D8 | Always, first | Multiple choice (fast) |
| F — Foundation | F1–F4 | Always, second | Short answer + multiple choice |
| C — Core Insight | C1–C9 | Always, third | Open-ended (high-yield) |
| L3 — Depth | B1–B4, E1–E4, L1–L4, H1–H4, X1–X3 | 2–4 selected by branch | Open-ended |
| G — Gap Fillers | G1–G5 | Only when gaps remain | Open-ended fallback |

---

## Layer D — Demographics & Context

> Always asked. All multiple choice. Asked before everything else. These anchor Claude to a specific human and make every subsequent answer more specific and believable. Quick wins for the user — most are answerable in seconds.

---

### D1 — Age

**Question:** How old is your typical customer?

**Options:** 18–24 | 25–34 | 35–44 | 45–54 | 55–64 | 65+ | Mixed / varies widely

**Purpose:** Age shapes life stage, tone, platform selection, and cultural frame of reference. Combined with D6 it paints a complete situational picture.

**Feeds:** Situation, identity snapshot, copy tone

---

### D2 — Gender

**Question:** What is your customer's gender, if relevant to your business?

**Options:** Predominantly male | Predominantly female | Fairly even split | Not relevant to my business

**Purpose:** Not always relevant — but when it is, gender shapes identity pressures, social dynamics, and tone significantly. Skip if marked not relevant.

**Feeds:** Identity snapshot, copy tone

---

### D3 — Location

**Question:** Where do your customers live?

**Options:** Specific city or region | Urban areas generally | Suburban | Rural | Nationwide | International

**Purpose:** Geography affects cultural context, local relevance, ad targeting, and channel strategy. Critical for local service businesses.

**Feeds:** Situation, copy application guide, ad targeting

---

### D4 — Income

**Question:** What is your customer's household income or financial situation?

**Options:** Budget-conscious / value-driven | Middle income / practical spenders | Upper-middle / comfortable | High income / price is not the primary concern

**Purpose:** Shapes price psychology, aspiration level, and how they frame and justify purchases.

**Feeds:** Buying psychology, price sensitivity context, identity snapshot

---

### D5 — Occupation

**Question:** What is your customer's occupation or professional context?

**Options:** Business owner / entrepreneur | Corporate professional | Tradesperson / skilled worker | Creative / freelancer | Stay-at-home parent | Retired | Student | Varies widely

**Purpose:** Professional identity is often deeply tied to self-concept and how people frame their problems.

**Feeds:** Identity snapshot, situation, language profile

---

### D6 — Life Stage

**Question:** What is your customer's life stage right now?

**Options:** Single, early career | Building a life — partnered, possibly with kids | Established — family, mortgage, career settled | Empty nester / kids grown | Retired or near-retirement

**Purpose:** Life stage is often more predictive than age alone. It shapes urgency, competing priorities, and what success looks and feels like.

**Feeds:** Situation, desire layer, urgency, identity snapshot

---

### D7 — Platforms

**Question:** What platforms or media does your customer spend time on? (Select all that apply)

**Options:** Instagram / TikTok | Facebook | LinkedIn | YouTube | Podcasts | Google Search | Email newsletters | Offline / word of mouth primarily

**Purpose:** Directly informs ad channel selection, content format, and tone.

**Feeds:** Copy application guide, channel strategy

---

### D8 — Discovery

**Question:** How do most of your best customers find you?

**Options:** Google search | Social media | Word of mouth / referral | Paid ads | Events / networking | Cold outreach | PR / media

**Purpose:** Reveals the most trusted acquisition channel, which is almost always the most trusted message format too.

**Feeds:** Credibility message, copy application guide, trust triggers

---

## Layer F — Foundation

> Always asked. Short answer and multiple choice. These establish business context and trigger the correct Layer 3 branch for each session.

---

### F1 — Business Description

**Question:** Tell us about your business. Please include:
- Your business name
- Where you are based or where you conduct business
- What your business does and what you primarily sell
- Your website address (if you have one)

**Purpose:** Establishes full context for everything that follows. The business name and location allow Claude to research the business online — finding the website, Google Business Profile, and real customer reviews — before continuing the session. This research enriches the output significantly, especially the Language Profile and Competitive Landscape sections.

**Feeds:** Situation, competitive landscape, copy application guide, web research trigger

**Fallback 1:** What is your business called, where is it based, and in one sentence — what problem do you solve and for whom?

**Branch Trigger:** Answer determines B2B vs. B2C vs. local service routing for Layer 3

**Web Research Trigger:** After this answer, Claude silently runs web research on the business. See Web Research Protocol in the Orchestration Logic (Part 8).

**[ASSUMPTION]:** Claude infers business category from description and flags if ambiguous

---

### F2 — Best Customer

**Question:** Who is your best customer — the one you wish you could clone?

**Purpose:** Anchors the entire session to a real human, not an abstract segment. Everything becomes more specific when there is a real person in mind.

**Feeds:** Identity snapshot, situation, all schema sections

**Fallback 1:** Think of one specific customer who got real value from you. Describe them in a few sentences.

**[ASSUMPTION]:** If they describe a broad group, Claude infers a specific archetype and flags it as `[ASSUMPTION]`

---

### F3 — Purchase Type

**Question:** Is your product or service a considered purchase, or something customers buy quickly?

**Options:** Quick / impulse | Some research involved | High consideration — weeks or months

**Purpose:** Sets the depth of buying psychology questions needed. High-consideration purchases require more trust-building, objection handling, and fear-of-being-wrong copy.

**Feeds:** Buying psychology depth, copy application guide

**Branch Trigger:** High consideration unlocks the full H-branch (H1–H4) in Layer 3

---

### F4 — Price Point

**Question:** What is the approximate price point?

**Options:** Under $100 | $100–$500 | $500–$2,000 | $2,000–$10,000 | $10,000+

**Purpose:** Price shapes emotional stakes, objections, trust threshold, and how much copy needs to justify versus inspire.

**Feeds:** Buying psychology, price sensitivity, message hierarchy

**Branch Trigger:** Price above $500 triggers H-branch alongside F3

---

## Layer C — Core Insight

> Always asked. Open-ended. These nine questions fill approximately 75% of the output schema on their own. Every question has two fallback levels and at least one depth prompt. These are the highest-yield questions in the bank.

---

### C1 — The Problem

**Question:** What is the problem your customer is trying to solve when they find you — and why does it actually matter to them beyond the practical inconvenience?

**Purpose:** The single most important question. Forces articulation of all three problem levels — surface, real, and emotional. Everything downstream depends on this answer.

**Feeds:** Problem layer (all three levels), message hierarchy, primary message

**Fallback 1:** What is the most common frustration or complaint your customers mention before they buy?

**Fallback 2:** What does this problem cost them — in time, money, stress, or missed opportunities?

**Depth Prompt:** That is the practical problem — now go one level deeper. How does having this problem make them feel about themselves or their situation?

**Depth Prompt 2:** And if they never solved this problem, what would that mean for them a year or two from now?

**[ASSUMPTION]:** If answer stays surface-level after both fallbacks, Claude infers the emotional and root problem layers based on problem type, industry, and demographic context and flags both as `[ASSUMPTION]`

---

### C2 — Prior Solutions

**Question:** What have they tried before finding you — and why did it fall short?

**Purpose:** Reveals the competitive landscape from the customer's perspective, surfaces objections shaped by prior experience, and defines what being "different" actually needs to mean in the copy.

**Feeds:** Competitive landscape, buying psychology, objections, credibility message

**Fallback 1:** What is the most common alternative to your solution — even if that alternative is doing nothing or DIYing it?

**Depth Prompt:** What specifically disappointed them about that alternative — was it the result, the experience, the cost, or something else?

**[ASSUMPTION]:** If unknown, Claude infers likely prior alternatives based on business type, price point, and industry and flags as `[ASSUMPTION]`

---

### C3 — The After State

**Question:** Paint the "after" picture — what does your customer's life actually look like once they have gotten real results from you?

**Purpose:** The "after" state. The most direct input for the transformation section of the output schema and the landing page hero.

**Feeds:** Desire layer, before/after transformation, landing page hero

**Fallback 1:** What is the most meaningful result a customer has gotten from you — something that genuinely changed something for them?

**Fallback 2:** What is the most emotional or heartfelt thing a customer has ever said to you or written in a review?

**Depth Prompt:** Beyond the practical result — how do they feel day to day now? What can they do, say, or be that they could not before?

**Depth Prompt 2:** Has anyone ever told you that working with you changed something beyond just the immediate problem — something about their confidence, their relationships, or their sense of control?

**[ASSUMPTION]:** If answer is functional only, Claude constructs the emotional transformation from problem layer and desired outcome answers and flags as `[ASSUMPTION]`

---

### C4 — Hesitation

**Question:** What is the real reason people hesitate or do not buy — even when they are clearly interested?

**Purpose:** The highest-value buying psychology question. Surfaces the real objections and fears that never make it into a features list but always make it into a decision.

**Feeds:** Buying psychology, objections, fears about buying, what they need to believe

**Fallback 1:** What objection do you hear most often on sales calls or in customer conversations?

**Depth Prompt:** Is the hesitation usually about the cost, the risk of being wrong, not trusting the solution to work, or something else?

**[ASSUMPTION]:** Claude infers likely objections based on price point, business type, competitive landscape answers, and industry and flags as `[ASSUMPTION]`

---

### C5 — Problem Language

**Question:** In your customer's own words — how do they describe the problem you solve? Not how you would describe it — the actual language they use.

**Purpose:** Verbatim customer language is the single highest-value input for copy. Even single words matter. This answer can go directly into headlines, email subjects, and ad copy.

**Feeds:** Language and voice profile (problem side), all copy formats

**Fallback 1:** What phrases or words come up again and again in customer reviews, conversations, DMs, or emails?

**Fallback 2:** Imagine your customer venting to a friend about this problem before they found you. What would they actually say?

**Depth Prompt:** Are there specific words they repeat so often you could almost predict them? Even single words like "exhausted," "overwhelmed," "stuck," or "embarrassed"?

**[ASSUMPTION]:** If user cannot provide real language, Claude generates 5–6 likely phrases based on problem type and audience profile and flags all as `[ASSUMPTION — VERIFY WITH REAL CUSTOMER LANGUAGE BEFORE USE IN COPY]`

---

### C6 — Identity

**Question:** What is your customer trying to become — or what are they trying to protect? And on the flip side, what identity or label would they hate to be associated with?

**Purpose:** Captures both aspirational and rejected identity. Rejected identity is often more powerful in copy than aspiration alone.

**Feeds:** Identity snapshot, labels they would reject, desire layer, primary message

**Fallback 1:** When your customer buys from you, what does that say about them — or what do they want it to say?

**Depth Prompt:** What is their biggest fear about how others — or they themselves — might judge them if they never solve this problem?

**[ASSUMPTION]:** Claude infers aspirational and rejected identity from problem stakes, desired outcome, and demographic context and flags as `[ASSUMPTION]`

---

### C7 — Trust & Distrust

**Question:** What would make your customer trust you immediately — and what would make them distrust you?

**Purpose:** Surfaces trust triggers and red flags that should actively shape copy tone, proof points, and what not to say.

**Feeds:** Buying psychology, trust triggers, credibility message, copy tone

**Fallback 1:** What do your best customers say when they recommend you to someone else?

**Depth Prompt:** Is there anything your industry commonly says or does in marketing that your customers find annoying, off-putting, or dishonest?

**[ASSUMPTION]:** Claude infers trust signals and red flags based on business type, price point, and industry norms and flags as `[ASSUMPTION]`

---

### C8 — The Trigger Moment

**Question:** What typically happens in your customer's life right before they start actively looking for a solution like yours?

**Purpose:** Captures the "why now" trigger moment. Critical for ad targeting — we reach people at this exact moment. Also shapes urgency framing throughout copy.

**Feeds:** Situation, urgency, primary message, ad targeting

**Fallback 1:** Is there usually a specific event, frustration, or moment that pushes them from "I should deal with this" to "I need to deal with this now"?

**Depth Prompt:** How long have they typically been living with the problem before that trigger moment finally hits?

**[ASSUMPTION]:** Claude infers likely trigger moment based on problem type, life stage, and business category and flags as `[ASSUMPTION]`

---

### C9 — Desire Language

**Question:** In your customer's own words — how do they describe the outcome or result they are looking for? Not how you would describe it — what do they actually say they want?

**Purpose:** Captures desire-side language specifically. C5 gets problem language; C9 gets outcome language. Together they give Claude the full vocabulary for copy — both opening the conversation and closing it.

**Feeds:** Language and voice profile (desire side), desire layer, ad headlines, email subject lines

**Fallback 1:** When a happy customer describes what they got from you, what words do they actually use?

**Depth Prompt:** Do they tend to describe it in practical terms ("I wanted X result") or emotional terms ("I just wanted to feel Y")?

**[ASSUMPTION]:** Claude generates likely desire-language based on outcome type and industry and flags as `[ASSUMPTION — VERIFY WITH REAL CUSTOMER LANGUAGE BEFORE USE IN COPY]`

---

## Layer 3 — Depth Questions

> Selectively asked. The app chooses 2–4 questions from this layer based on branch routing. Each sub-branch targets a specific business type or purchase context.

### Branch Routing Rules

| Branch | Trigger Condition | Questions |
|---|---|---|
| B — B2B | F1 indicates B2B business type | B1–B4 |
| E — B2C / E-commerce | F1 indicates product or e-commerce | E1–E4 |
| L — Local Services | F1 indicates local service business | L1–L4 |
| H — High-Ticket | F3 = high consideration OR F4 = $500+ | H1–H4 |
| X — Near-Universal | Selected for most sessions regardless of branch | X1–X3 |

---

### B Branch — B2B

---

#### B1 — Decision Makers

**Question:** Who actually makes the buying decision — and who influences it without having the final say?

**Purpose:** B2B purchases rarely have a single decision-maker. Understanding the full stakeholder map shapes what copy needs to address and at what level.

**Feeds:** Buying psychology, decision style, copy application guide

**Fallback 1:** Is there usually one person who pulls the trigger, or does it go through a committee or approval process?

**Depth Prompt:** Who typically influences the decision even if they are not the final approver — a team member, a finance person, a board?

**[ASSUMPTION]:** Claude infers stakeholder map based on company size context and business type and flags as `[ASSUMPTION]`

---

#### B2 — Internal Justification

**Question:** What business outcome does your customer need to demonstrate to justify this purchase internally?

**Purpose:** The ROI story they need to tell their boss or their own internal voice. This is the rational close — the secondary message that makes the emotional yes feel defensible.

**Feeds:** Stated desire, secondary message, buying psychology

**Fallback 1:** What result would make your customer look good to their team or leadership for choosing you?

**Depth Prompt:** Is the justification usually about saving money, saving time, reducing risk, or growing revenue?

---

#### B3 — Organizational Pressure

**Question:** What does your customer's organization care about most right now — what is the pressure they are operating under?

**Purpose:** Reveals the organizational context behind the individual purchase. Business buyers do not buy in a vacuum — they buy to solve problems their company is already prioritizing.

**Feeds:** Situation, urgency, secondary message

**Fallback 1:** What is the biggest challenge or priority your customers mention when you first speak with them?

**Depth Prompt:** Is the pressure mainly external (market, competition, regulation) or internal (leadership, resources, team)?

**[ASSUMPTION]:** Claude infers organizational pressure based on industry type, company size context, and business category and flags as `[ASSUMPTION]`

---

#### B4 — Cost of Inaction

**Question:** What does failure look like for your customer if they do not solve this problem?

**Purpose:** Stakes-setting for B2B. The cost of inaction is often the most powerful message in B2B copy — more motivating than the promise of gain.

**Feeds:** Root emotional problem, urgency, fear-based message

**Fallback 1:** What happens to their business — or to them personally — if this problem goes unsolved for another 12 months?

**Depth Prompt:** Is the risk mainly business risk (missed revenue, inefficiency, compliance) or personal and career risk (reputation, job security)?

**[ASSUMPTION]:** Claude infers failure cost based on problem type and industry context and flags as `[ASSUMPTION]`

---

### E Branch — B2C / E-Commerce

---

#### E1 — Purchase Trigger

**Question:** Is this purchase driven by a specific moment or trigger, or is it an ongoing desire they finally acted on?

**Purpose:** Reveals the "why now" mechanism for consumer purchases. Trigger-driven purchases need urgency copy; desire-driven purchases need aspiration copy.

**Feeds:** Situation, urgency, primary message

**Options:** Triggered by an event | Ongoing want they finally acted on | Impulse in the moment

**Fallback 1:** Is there usually a specific event that prompts them to buy — a birthday, a season, a life change, a breaking point?

**Depth Prompt:** How long have most customers been thinking about buying something like this before they actually pull the trigger?

---

#### E2 — Consumer Identity

**Question:** How does your customer feel about themselves in relation to this purchase — what does buying this say about who they are?

**Purpose:** Consumer purchases are frequently identity purchases. Understanding the self-image dimension unlocks aspirational and values-based copy angles.

**Feeds:** Identity snapshot, desire layer, aspirational message

**Fallback 1:** Does buying this make them feel smart, stylish, responsible, successful, like a good parent, or something else?

**Depth Prompt:** Is there a version of themselves they are trying to become — or leave behind — through this purchase?

**[ASSUMPTION]:** Claude infers identity dimension from product type, demographic context, and price point and flags as `[ASSUMPTION]`

---

#### E3 — Social Dimension

**Question:** Is there a social dimension to this purchase — do others see it, know about it, or influence it?

**Purpose:** Social proof angle and peer influence. Purchases made in social context need social-proof-heavy copy.

**Feeds:** Buying psychology, identity, social proof strategy

**Fallback 1:** Is this something they would share, show off, or talk about with friends — or is it private?

**Depth Prompt:** Does someone else — a partner, a friend, a peer group — influence whether or how they buy this?

---

#### E4 — Emotional Low Point

**Question:** What is the emotional low point — the specific moment of frustration, embarrassment, or exhaustion right before they decide something has to change?

**Purpose:** The "enough is enough" moment. The most visceral and copy-ready insight in consumer marketing. Great ads are often built entirely on this one moment.

**Feeds:** Root emotional problem, primary message, ad creative

**Fallback 1:** What finally pushes them from "I should do something about this" to "I am doing something about this today"?

**Depth Prompt:** What are they feeling in that moment — frustrated, embarrassed, exhausted, scared, or something else?

**[ASSUMPTION]:** Claude infers the emotional low point from problem type, demographic profile, and prior answers and flags as `[ASSUMPTION]`

---

### L Branch — Local Services

---

#### L1 — Discovery Trigger

**Question:** How do most of your customers find you — and what specifically made them pick up the phone or fill out a form?

**Purpose:** For local services, the trigger to contact is often very specific and very copy-able. The exact moment they decided to reach out shapes the whole acquisition message.

**Feeds:** Situation, urgency, primary message, copy application guide

**Fallback 1:** When a new customer calls or messages you, what do they most often say prompted them to get in touch?

**Depth Prompt:** Is it usually a time-sensitive problem (something broke, something is urgent) or a planned decision they have been thinking about for a while?

**[ASSUMPTION]:** Claude infers acquisition trigger based on local service type and typical purchase patterns and flags as `[ASSUMPTION]`

---

#### L2 — Hiring Fear

**Question:** What is the biggest thing your customer is worried about when hiring someone like you?

**Purpose:** Local services carry high trust barriers — strangers entering homes, large commitments to contractors, fear of being overcharged. This fear is often the primary conversion barrier and needs to be addressed directly in copy.

**Feeds:** Buying psychology, fears about buying, trust triggers, credibility message

**Fallback 1:** What do customers most often ask or check before they commit to hiring you — reviews, credentials, guarantees, prices?

**Depth Prompt:** Has a customer ever told you what made them nervous about hiring someone for this — even after they chose you?

**[ASSUMPTION]:** Claude infers primary fear based on local service type and industry norms and flags as `[ASSUMPTION]`

---

#### L3 — Decision Style

**Question:** Is your customer shopping around carefully, or do they want to make one good decision and be done with it?

**Purpose:** Decision style determines how much copy needs to do. A comparison-shopper needs proof and differentiation. A "just want it handled" buyer needs confidence and simplicity.

**Feeds:** Buying psychology, decision style, copy tone

**Fallback 1:** Do most customers mention other quotes or competitors they are talking to, or do they tend to decide quickly once they feel comfortable?

**[ASSUMPTION]:** Claude infers decision style from service type and price point and flags as `[ASSUMPTION]`

---

#### L4 — Status Signal

**Question:** Does hiring you carry any status signal for your customer — is this a purchase others will notice or comment on?

**Purpose:** Some local services carry social status — premium landscaping, interior design, major renovations. When status is present it shapes aspirational copy and justification framing.

**Feeds:** Identity snapshot, desire layer, social proof angle

**Fallback 1:** Is this the kind of service your customers might mention to friends or neighbours — or is it purely private and functional?

**Depth Prompt:** Do your customers ever talk about wanting their home or space to reflect well on them?

**[ASSUMPTION]:** Claude infers status dimension from service type and demographic profile and flags as `[ASSUMPTION]`

---

### H Branch — High-Ticket / High-Consideration

> Triggered when F3 = high consideration OR F4 = $500+. These questions address the extended buying process, trust-building sequence, and heightened fear-of-being-wrong that characterizes larger purchases.

---

#### H1 — Decision Timeline

**Question:** How long does the typical customer take to go from first contact or awareness to actually buying?

**Purpose:** The decision timeline determines how much nurture copy is needed versus conversion copy. A 3-day decision needs different messaging than a 3-month one.

**Feeds:** Decision style, buying psychology, copy application guide

**Fallback 1:** Do most customers buy after one conversation, or does it usually take multiple touchpoints over days or weeks?

**Depth Prompt:** What tends to happen between when they first hear about you and when they finally commit — do they research heavily, talk to others, come back multiple times?

**[ASSUMPTION]:** Claude infers decision timeline from price point, business type, and purchase category and flags as `[ASSUMPTION]`

---

#### H2 — Trust-Building Sequence

**Question:** What does your customer need to see, hear, or experience before they feel ready to commit to a purchase at this level?

**Purpose:** At high price points, copy cannot just persuade — it has to build a case. This answer defines the proof points, formats, and sequences that actually move people.

**Feeds:** Trust triggers, credibility message, copy application guide

**Fallback 1:** What is the thing that most often tips a hesitant customer into saying yes?

**Depth Prompt:** Is it social proof (reviews, case studies, testimonials), credentials (certifications, track record), a direct conversation, or something they experience firsthand?

**[ASSUMPTION]:** Claude infers trust-building sequence from price point, industry, and buying psychology answers and flags as `[ASSUMPTION]`

---

#### H3 — Fear of Being Wrong

**Question:** What is the single biggest fear your customer has about making the wrong choice at this price point?

**Purpose:** At high ticket, fear of being wrong is often the primary conversion barrier — more powerful than any feature or benefit. This fear must be named and addressed directly in copy.

**Feeds:** Fears about buying, primary message, buying psychology

**Fallback 1:** What is the worst-case scenario in their mind if they choose wrong — wasted money, wasted time, worse outcomes, embarrassment?

**Depth Prompt:** Have customers ever told you what almost stopped them from buying — even after they ended up having a great experience?

**[ASSUMPTION]:** Claude infers primary fear from price point, industry type, and prior problem and objection answers and flags as `[ASSUMPTION]`

---

#### H4 — Prior Category Experience

**Question:** Have they worked with someone like you before — and how did that experience shape their expectations going in?

**Purpose:** Prior experience with the category shapes the entire buying lens. A bad experience creates skepticism copy must actively dismantle. A good experience sets a benchmark copy must meet or exceed.

**Feeds:** Competitive landscape, category skepticism, trust triggers, what "different" needs to mean

**Fallback 1:** Is this usually their first time buying something like this, or have most of your customers tried a similar service or product before?

**Depth Prompt:** If they have done this before, what do they most often say went wrong — or what did they wish had been different?

**[ASSUMPTION]:** Claude infers prior experience likelihood from industry maturity and price point and flags as `[ASSUMPTION]`

---

### X Branch — Near-Universal

> These three questions are relevant across most business types and sessions. Include at least one or two of these in every session unless the Core questions have already covered the ground.

---

#### X1 — Category Skepticism

**Question:** How does your customer generally feel about businesses like yours — do they trust the industry going in, or are they skeptical?

**Purpose:** Category skepticism is often the primary conversion barrier in industries like finance, law, marketing, health, supplements, and home services. Knowing the trust baseline shapes the entire credibility architecture of copy.

**Feeds:** Trust triggers, fears about buying, credibility message, category framing

**Fallback 1:** Have your customers been burned by similar businesses before, or is this often their first time buying something like this?

**Depth Prompt:** What is the specific thing they are most skeptical about — pricing, quality, being misled, or results not matching promises?

**[ASSUMPTION]:** Claude infers category trust level from industry type, price point, and prior answers and flags as `[ASSUMPTION]`

---

#### X2 — Price Psychology

**Question:** When your customer spends money on something like this, how do they typically think about it — is it a reluctant necessity, a considered investment, or something they feel genuinely good spending on?

**Purpose:** Price psychology shapes the entire emotional framing of copy. A grudge purchase needs reassurance and value justification. An aspirational investment needs permission and vision.

**Feeds:** Buying psychology, price sensitivity context, secondary message, copy tone

**Fallback 1:** Do your customers tend to shop heavily on price, or are they more focused on finding the right fit even if it costs more?

**Depth Prompt:** Do they need to justify this purchase to anyone else — a partner, a boss, or even their own internal voice?

**[ASSUMPTION]:** Claude infers price psychology from income level, price point, purchase category, and prior answers and flags as `[ASSUMPTION]`

---

#### X3 — Tipping Point

**Question:** When a customer finally decides to buy from you, what do you think tips them over the edge — what is the thing that makes them say yes?

**Purpose:** Directly surfaces the primary conversion trigger. This single answer often reveals what the primary message should lead with more clearly than any other question in the bank.

**Feeds:** Message hierarchy (primary message), trust triggers, buying psychology

**Fallback 1:** What do customers most often say after they buy — what made them decide to go with you?

**Depth Prompt:** Is it usually something rational (price, credentials, features) or something emotional (they felt understood, trusted you, felt confident in the outcome)?

**[ASSUMPTION]:** Claude infers primary tipping point from buying psychology answers, price point, and trust trigger answers and flags as `[ASSUMPTION]`

---

## Layer G — Gap Fillers

> Used only when key output schema sections remain underfilled after Core and Depth questions. These are indirect routes to the same insights — useful when users cannot answer direct questions about their customers. Maximum 1–2 per session.

---

### G1 — Best Review

**Question:** What does a 5-star review from your best customer typically say?

**Purpose:** An indirect but high-yield question. Review language contains problem description, outcome language, trust triggers, and before/after transformation all in one answer.

**Feeds:** Language profile, desired outcome, trust triggers, before/after transformation

**Fallback 1:** Can you remember — or even roughly paraphrase — the most meaningful positive feedback you have ever received?

**Depth Prompt:** What specifically do happy customers say changed for them after working with you or buying from you?

---

### G2 — Why You

**Question:** What is the most common reason a customer gives for choosing you over someone else?

**Purpose:** Reveals competitive differentiation from the customer's own mouth — the real reason, not the marketing reason. This often becomes the credibility message.

**Feeds:** Competitive differentiation, trust triggers, credibility message

**Fallback 1:** When a customer says "I chose you because..." what comes after that most often?

**[ASSUMPTION]:** Claude infers likely differentiation reason from business type, price point, and prior answers and flags as `[ASSUMPTION]`

---

### G3 — Transformation Story

**Question:** Think of a customer who got amazing results. What changed for them specifically?

**Purpose:** Forces a concrete before/after story. When users cannot answer abstract transformation questions, a specific customer example unlocks the same information.

**Feeds:** Before/after transformation, desire layer, emotional outcome

**Fallback 1:** You do not have to use their name — just describe the situation they were in before, and what was different for them after.

**Depth Prompt:** How did they seem to feel about it — what did they say or do differently after they got that result?

---

### G4 — Pre-Purchase Questions

**Question:** What is the most common question people ask before they buy?

**Purpose:** Pre-purchase questions are objections in disguise. Every question a prospect asks is something they are not yet sure about — and therefore something copy needs to address proactively.

**Feeds:** Objections, fears about buying, what they need to believe, buying psychology

**Fallback 1:** What do people ask most often in your DMs, on sales calls, or on your website before they commit?

**Depth Prompt:** Is there a question almost everyone asks — the one that makes you think "I should just put this on my website"?

---

### G5 — Word of Mouth

**Question:** If your best customer was describing you to a trusted friend, what would they say?

**Purpose:** Word-of-mouth language is the purest form of copy-ready language. How real customers describe you to people they trust is almost always better than any tagline.

**Feeds:** Language profile, social proof angle, identity, credibility message

**Fallback 1:** Not the formal review version — the casual version. What would they actually say over dinner?

**Depth Prompt:** Would they describe what you do, how you made them feel, or what they can do now that they could not before?

---

## Complete Question-to-Schema Mapping

| Question | Schema Sections Filled | Layer | Always Asked? |
|---|---|---|---|
| D1–D8 | Situation, Identity, Copy Application Guide | Demographics | Yes |
| F1 | Situation, Competitive Landscape | Foundation | Yes |
| F2 | Identity Snapshot, All Sections | Foundation | Yes |
| F3 | Buying Psychology Depth | Foundation | Yes |
| F4 | Buying Psychology, Price Sensitivity | Foundation | Yes |
| C1 | Problem Layer (all 3 levels), Message Hierarchy | Core | Yes |
| C2 | Competitive Landscape, Objections | Core | Yes |
| C3 | Desire Layer, Before/After Transformation | Core | Yes |
| C4 | Objections, Fears, What They Need to Believe | Core | Yes |
| C5 | Language Profile — problem side | Core | Yes |
| C6 | Identity Snapshot, Rejected Identity | Core | Yes |
| C7 | Trust Triggers, Credibility Message | Core | Yes |
| C8 | Situation, Urgency, Why Now | Core | Yes |
| C9 | Language Profile — desire side | Core | Yes |
| B1–B4 | B2B Buying Psychology, Decision Style, Stakes | Depth — B2B | If B2B |
| E1–E4 | Consumer Triggers, Identity, Emotional Low Point | Depth — B2C | If B2C/E-commerce |
| L1–L4 | Local Triggers, Trust Barriers, Decision Style | Depth — Local Services | If local service |
| H1–H4 | High-Ticket Buying Process, Fear of Wrong Choice | Depth — High-Ticket | If F3 = high consideration or F4 = $500+ |
| X1–X3 | Category Skepticism, Price Psychology, Tipping Point | Depth — Universal | Most sessions |
| G1–G5 | Multiple sections via indirect route | Gap Fillers | Only if gaps remain |

---

## Typical Session at a Glance

| Phase | Questions | Approx. Time | Format |
|---|---|---|---|
| Demographics | D1–D8 (all 8) | 2–3 minutes | Multiple choice |
| Foundation | F1–F4 (all 4) | 3–4 minutes | Short answer + MC |
| Core Insight | C1–C9 (selected 5–7) | 8–12 minutes | Open-ended |
| Depth | 2–4 from relevant branch | 4–6 minutes | Open-ended |
| Gap Fillers | 0–2 if needed | 2–3 minutes | Open-ended |
| **Total** | **~15–20 questions shown** | **~20–25 minutes** | **Mixed** |

---

*Version 2.0 | KYC — Know Your Customer | Question Bank | For use as Claude Project document*
