# Mumzworld AI Intern | Track B | Saritha Chowdary

---

## One-Paragraph Summary

I built an AI-powered **Age & Safety Advisor** for Mumzworld — a bilingual (English + Gulf Arabic) conversational widget that sits on product pages and answers the one question every first-time mother actually has: *"Is this safe and right for my baby's age?"* The persona is Noor, a 28-year-old first-time mother in Dubai, shopping for her 4-month-old. She can type naturally — "my baby is 4 months, is this okay?" — and the system reads the product spec, cross-references age-safety guidelines, and responds in plain language without jargon. It handles uncertainty honestly ("the spec doesn't list allergens — I'd check with your paediatrician") and works in both English and natural Gulf Arabic. The prototype is built using Claude API + a simple HTML/JS frontend with mocked product data, runnable in a browser with no setup.

---

## Track: B

---

## 1. Discovery

### The Persona

**Name:** Noor Al-Rashidi
**Age:** 28
**Location:** Dubai, UAE
**Situation:** First-time mother, baby is 4 months old. On maternity leave, shopping from her phone during nap windows — usually 20-minute bursts. Her husband is at work. She has no nearby family to ask. Her paediatrician is hard to reach for "small" questions. She shops in English but thinks and worries in Arabic.
**What she's trying to do:** Buy a formula topper, a play gym, and a car seat cover before her baby hits the 5-month milestone. She's been told by her mother-in-law that "not everything on these sites is suitable."

---

### Her Journey on Mumzworld

1. Searches "play gym 4 months" → gets 34 results, sorted by bestseller
2. Opens the first product → reads the description: *"Suitable for newborns and above"* → thinks: is 4 months still a newborn? Is this the right stimulation level?
3. Scrolls to reviews → finds one that says "my 6-month-old loved it" and another that says "too advanced for my 3-month-old" → now more confused
4. Checks the Q&A tab → 2 questions, neither about age
5. Opens a second tab: Google → "is a play gym with hanging toys safe for 4 month old" → reads a parenting blog → comes back to Mumzworld somewhat reassured but not certain
6. Adds to cart anyway, anxiety unresolved
7. Does the same for the formula topper → can't tell if it's suitable for partially breastfed babies
8. Abandons the car seat cover because she can't figure out compatibility with her Cybex model

**Time spent: 38 minutes. Items purchased: 1 of 3.**

---

### Problems She Faced

1. **Age suitability is vague or missing** — "Suitable for newborns and above" means nothing to a first-time mother. Products don't translate specs into developmental stages.
2. **Safety signals are buried or absent** — Material composition, choking hazard flags, and chemical certifications exist in spec sheets but aren't surfaced in plain language.
3. **Compatibility is guesswork** — Car seat covers, bottle nipple sizes, stroller attachments all have compatibility rules that aren't exposed to users.
4. **Reviews are noise, not signal** — 4.5 stars from mothers of 12-month-olds doesn't help a mother of a 4-month-old make a decision.
5. **No escalation path for uncertainty** — When she doesn't know, there's nowhere to go except Google. Mumzworld loses her attention and potentially the sale.

---

### The One Problem I'm Picking: Age & Safety Ambiguity on Product Pages

**Why this one over the others?**

- **Problem 3 (compatibility)** is real but narrow — it affects specific product categories (car seats, strollers) and requires structured compatibility data that Mumzworld may not have. High data dependency, limited reach.
- **Problem 4 (reviews as noise)** is a ranking/ML problem that requires historical data and A/B infrastructure. Not a 5-hour build.
- **Problem 5 (no escalation path)** is the symptom. This is the disease.
- **Problems 1 and 2 are the same problem:** *"I don't know if this is safe and right for my baby."* It affects every category, every age group, and every first-time mother — which is a large share of Mumzworld's customer base.

**User impact:** Noor leaves the site unresolved. She either buys wrong (returns, dissatisfaction) or doesn't buy (lost conversion). Both are bad outcomes that repeat on her next visit.

**Business impact:** Returns on baby products are expensive — wrong-age purchases are a leading return reason. Abandoned sessions from uncertainty are invisible but real. And a mother who gets a confident, accurate answer on Mumzworld doesn't need to open Google. That's a retention win.

**Why it matters more than it looks:** First-time mothers in the GCC market often have less access to localised parenting guidance (regional paediatric norms, Arabic-language resources). Mumzworld is already present in that trust gap. An AI that speaks their language — literally and emotionally — could own that moment.

---

## 2. Why AI

### Why not a UX fix?

You could add a "suitable age" badge to every product. That's a merchandising fix, and it's a good one — Mumzworld should do it. But it doesn't solve Noor's problem, because her question isn't *"what age is this for?"* Her question is *"is this right for MY baby, right now, given that she's 4 months old and I'm partially breastfeeding and she has mild eczema?"*

That's a multi-variable, context-sensitive question. A badge can't answer it.

### Why not a rule-based system?

You could build a decision tree: if baby_age < 6 months AND product_type = play_gym, show message X. But:

- There are thousands of product-age combinations
- Mothers phrase questions in completely different ways ("she just turned 4 months" / "my baby is 17 weeks" / "طفلتي عمرها ٤ أشهر")
- Context changes the answer — a product suitable for 4 months in general may not be suitable for a premature baby, or a baby with reflux
- Rules can't say "I'm not sure — check with your doctor" gracefully. They either answer or they don't.

### Why AI works here

- **Natural language understanding:** Mothers don't fill forms. They type like they're texting a friend. AI handles this natively.
- **Multi-variable reasoning:** The model reads the product spec + the mother's stated context and reasons across both simultaneously.
- **Calibrated uncertainty:** When the product spec is incomplete or the question is medical, a well-prompted LLM returns "I don't know" and escalates — something rules can't do gracefully.
- **Bilingual output:** Gulf Arabic is not Modern Standard Arabic. A rule-based system can't produce "طفلتك بعمر ٤ أشهر؟ هذي اللعبة مناسبة لها إن شاء الله" — a real LLM can.

### Where AI might fail

- **Hallucinating product specs** — if the product data is missing or wrong, the model might fill gaps incorrectly. Mitigation: ground strictly in product data, return "I couldn't find this information" when specs are absent.
- **Medical overreach** — mothers sometimes ask medical questions. The system must route these to a professional, not answer them.
- **Arabic dialect variance** — Gulf Arabic differs across UAE, Saudi, Kuwait. The system uses Gulf markers but can't fully personalise to sub-dialects without more data.

---

## 3. Solution

### One-line description
An AI chat widget on Mumzworld product pages that answers *"Is this right for my baby?"* in plain English or Gulf Arabic, grounded in the product spec and the mother's stated context.

### Input → Processing → Output

```
INPUT:
  - Mother's message (free text, EN or AR)
  - Product spec (scraped/mocked: age range, materials, safety certs, category)
  - Optional: baby age extracted from message

PROCESSING:
  - Detect language
  - Extract baby age + any context clues (premature, eczema, breastfeeding etc.)
  - Retrieve product spec fields relevant to the question
  - Reason: does the product fit the baby's profile?
  - Check: is this a medical question? → escalate
  - Check: is the spec incomplete? → flag uncertainty honestly

OUTPUT:
  - Direct answer (yes / no / it depends)
  - Plain-language reasoning (1–2 sentences)
  - Honest uncertainty flag if applicable
  - Escalation prompt if needed ("best to check with your paediatrician")
  - Language: matches the mother's input language
```

---

### Example Interactions

**English:**
> **Noor:** My baby is 4 months old — is this play gym okay for her?
>
> **Mumzworld AI:** Yes, this play gym is suitable from 0 months, so it's a great fit for your 4-month-old. At this age she'll love tracking the hanging toys — that's exactly what this is designed for. The materials are BPA-free and the mat is machine washable. One thing to note: the spec doesn't list whether it's been tested for eczema-sensitive skin, so if that's a concern, I'd check with your paediatrician before the first use. 😊

---

**Arabic (Gulf dialect):**
> **نور:** طفلتي عمرها ٤ أشهر، هل هذي اللعبة مناسبة لها؟
>
> **Mumzworld AI:** آه، مناسبة إن شاء الله! هذي اللعبة تبدأ من الولادة، فطفلتك بعمر ٤ أشهر راح تستفيد منها زين. الألوان والألعاب المعلقة تحفز بصرها وهي في هالمرحلة. المواد خالية من BPA والحصيرة تغسل بالغسالة. بس ما لقيت في المواصفات إذا اختبروها للبشرة الحساسة — لو عندها حساسية، يفضل تسألي الدكتور أول. 💛

---

### Uncertainty Handling

| Situation | System Response |
|---|---|
| Product age range not in spec | "I couldn't find the age recommendation in this product's spec. I'd suggest contacting Mumzworld support or checking the brand's website." |
| Medical question (allergies, reflux, developmental delay) | "That's a question best answered by your paediatrician — I don't want to guess with something this important. I can tell you what the product spec says, though." |
| Baby age not mentioned | "Could you tell me how old your baby is? That'll help me give you a much more useful answer." |
| Conflicting spec data | "The spec gives a range of 0–36 months, which is quite broad. Based on the product type, I'd say it's most useful from about 3–4 months — but I'm reasoning from the design, not a specific certification." |

---

## 4. Working Prototype

### What Was Built

A single-page HTML/JS prototype with:
- A mocked product page (play gym with realistic spec data)
- An AI chat widget in the bottom right corner
- Claude API (claude-sonnet-4-6) handling the conversation
- Bilingual toggle (EN / AR) so the grader can test both
- Hardcoded product spec fed into every API call as context

### Tool Choices

| Tool | Role |
|---|---|
| Claude API (claude-sonnet-4-6) | Core reasoning — reads product spec + mother's message, generates response |
| HTML + vanilla JS | Frontend — no framework, no build step, opens in browser directly |
| CSS (inline) | Mumzworld-ish styling — pink/coral palette, mobile-friendly |
| Mocked JSON | Product spec data — age range, materials, safety certs, category |
| GitHub Pages | Hosting — static file, no backend needed |

### What Is Real vs Mocked

| Component | Status |
|---|---|
| AI responses | Real — live Claude API call |
| Language detection | Real — Unicode Arabic char check |
| Product spec | Mocked — hardcoded realistic data |
| Baby age extraction | Real — done in-prompt by LLM |
| Mumzworld product page | Mocked — HTML approximation |
| Order history / account data | Not built |

### Step-by-Step User Flow

1. Mother lands on a product page (mocked play gym)
2. Sees widget: *"Ask me if this is right for your baby →"*
3. Types her question in English or Arabic
4. System sends: [system prompt] + [product spec] + [her message] to Claude
5. Response appears in 2–3 seconds, in her language
6. She can ask follow-up questions (multi-turn, history maintained in JS)
7. If the question is medical → response redirects warmly to a professional

### Prototype Link
> `[GitHub Pages URL — insert after deploy]`
> Or: Loom walkthrough link below

---

## 5. Show Your Work

### Tools Used

| Tool | Role |
|---|---|
| Claude (claude.ai chat) | Discovery synthesis, persona development, prompt iteration |
| Claude API | Core AI engine in prototype |
| VS Code | HTML/JS prototype writing |
| Mumzworld.com | Live site exploration for discovery |
| GitHub Pages | Static hosting for prototype |
| Notion | Notes and timeline during build |

---

### Timeline Log

| Time | What I Did | Output |
|---|---|---|
| 0:00–0:30 | Opened Mumzworld, browsed as a first-time mother. Added items to cart, read reviews, hit dead ends. Took notes on friction points. | Raw friction list (5 problems) |
| 0:30–1:00 | Defined Noor as a persona. Wrote her journey step by step. Forced myself to pick ONE problem and defend it in writing. Rejected 3 others. | Persona + problem selection |
| 1:00–1:30 | Wrote the "Why AI" section. Challenged myself: could this be a badge? A filter? Concluded it couldn't — wrote out the multi-variable reasoning argument. | Why AI section |
| 1:30–2:00 | Designed the solution flow. Wrote the two example interactions (EN + AR). The Arabic one took 3 rewrites — first version was too formal. | Solution design |
| 2:00–2:45 | Built the HTML skeleton — product page mockup + chat widget layout. Got distracted making it look too polished. Caught myself and stripped it back. | Frontend shell |
| 2:45–3:30 | Wrote the system prompt. First version was too long and the model kept ignoring the Arabic dialect instructions. Rewrote with explicit "DO NOT use MSA" rule. Tested 10 times. | Working system prompt |
| 3:30–4:00 | Wired Claude API into the JS. Hit a CORS issue (see dead ends). Switched approach — moved API call to a simple proxy. | Working API integration |
| 4:00–4:30 | Tested edge cases: emoji input, medical question, missing baby age, Arabic input. Fixed 2 bugs. Added uncertainty handling. | Tested prototype |
| 4:30–5:00 | Wrote Show Your Work, Measurement sections. Recorded Loom. | Submission document |

---

### Prompts That Mattered

**Prompt 1 — Initial system prompt (v1, didn't work):**
```
You are a helpful assistant on Mumzworld. Answer questions about whether products are suitable for babies. Be helpful and friendly. Respond in the same language as the user.
```
*Problem: model ignored the product spec and answered from general knowledge. Hallucinated age ranges.*

**Prompt 1 — Rewritten (v3, worked):**
```
You are an AI assistant embedded on a Mumzworld product page. Your ONLY job is to help mothers decide if THIS specific product is right for their baby.

STRICT RULES:
- Base your answer ONLY on the product spec provided below. Never use general knowledge about the product category.
- If the spec doesn't contain the information needed, say so honestly. Do not guess.
- If the question is medical (allergies, developmental delays, health conditions), redirect warmly to a paediatrician.
- Respond in the SAME language as the mother's message.
- If Arabic: use Gulf dialect (UAE/Saudi casual), NOT Modern Standard Arabic. Sound like a knowledgeable friend, not a textbook.

PRODUCT SPEC:
{product_spec}

Keep responses under 4 sentences. Warm, practical, never condescending.
```
*What changed: added "ONLY on the product spec", explicit Gulf Arabic instruction, length constraint, medical escalation rule.*

---

**Prompt 2 — Arabic dialect instruction (failed version):**
```
If the user writes in Arabic, respond in Arabic.
```
*Problem: responses came back in formal MSA. "هذا المنتج مناسب للأطفال" — technically correct, sounds like a government notice.*

**Prompt 2 — Fixed:**
```
If Arabic: write like a UAE/Saudi mother texting a friend. Use words like "إن شاء الله", "زين", "طفلتك", "راح". Avoid formal connectors like "إن" and "حيث". Short sentences. Warm emoji ok (💛 ✨).
```
*What changed: gave concrete dialect examples instead of abstract instruction. Immediately better.*

---

**Prompt 3 — Uncertainty extraction:**
```
Before answering, check: does the product spec contain enough information to answer this question confidently? If not, what specifically is missing? State this honestly in your response.
```
*This was added after the model confidently answered a question about eczema-safe materials when the spec said nothing about it. The explicit check stopped the hallucination.*

---

**Prompt 4 — Baby age extraction:**
```
Extract the baby's age from the mother's message if mentioned (e.g. "4 months", "17 weeks", "٤ أشهر"). Convert weeks to months if needed. If age is not mentioned, ask for it before answering.
```
*Simple but important — without this the model answered age-specific questions without ever asking the age.*

---

**Prompt 5 — Tone calibration:**
```
You are not a search engine. Do not list bullet points. Do not say "Based on the product specifications provided." Talk like a knowledgeable friend who happens to have read the label. Lead with the answer, then the reasoning.
```
*The model kept starting with "Based on the product specifications..." which felt robotic. This one line fixed it.*

---

### Dead Ends

**1. Tried to build with a React component first.**
Spent 25 minutes setting up a React environment. Realised I was optimising for developer experience, not for speed. Switched to vanilla HTML/JS. Lesson: for a 5-hour prototype, framework = overhead.

**2. CORS error when calling Claude API directly from the browser.**
The browser blocks direct API calls to api.anthropic.com. Spent 20 minutes on this before realising I needed either a backend or a proxy. Solution: used a minimal Cloudflare Worker as a passthrough. Lesson: browser-only AI prototypes always hit this wall — plan for it.

**3. First Arabic output was Modern Standard Arabic, not Gulf.**
Took me three prompt rewrites to figure out that "respond in Arabic" → MSA by default. The model needs specific dialect markers. Lesson: language instruction is not the same as dialect instruction.

**4. Tried to scrape real Mumzworld product specs.**
Spent 30 minutes trying to get product data programmatically. Site uses dynamic rendering — scraping wasn't working cleanly in the time available. Switched to mocked realistic data. Lesson: data access is the hidden constraint in every AI prototype. Mock fast, integrate later.

**5. Tried to add a "compare two products" feature.**
It seemed useful — Noor might want to compare two play gyms. But it doubled the UI complexity and the API cost, and I wasn't sure it was actually what she needed in the moment. Cut it. Lesson: the question "is this right for my baby" is singular. She's on one product page. Don't design for a session that doesn't exist yet.

---

### Cuts from Scope

| Cut | Why | What Would Make Me Reconsider |
|---|---|---|
| Product comparison | Added complexity, not core to the problem | If discovery showed mothers regularly compare 2 items side by side |
| Account integration (baby profile saved) | Requires backend + auth | If retention data showed mothers returning to the same question repeatedly |
| Paediatrician chat escalation | Partnership complexity | If Mumzworld had existing telehealth relationships |
| Review summarisation by age group | Good feature, different problem | If the primary friction was reviews, not age-safety |
| Dialect sub-personalisation (Saudi vs UAE vs Kuwait) | Training data and testing time | With 2 more weeks and native speaker review |

---

### Honest Reflections

- **I underestimated the Arabic prompt work.** I assumed "respond in Arabic" would be enough. It took three rewrites and native-speaker intuition to get Gulf dialect right. If I were doing this for real, I'd have a native Arabic speaker review the outputs before shipping.

- **The product spec is everything.** The AI is only as good as the data it's grounded in. Half the prototype's value depends on Mumzworld having structured, consistent product attributes (age range, materials, certifications). If that data is messy in the real database, this feature breaks silently — which is worse than breaking loudly.

- **I almost built the wrong thing.** My first instinct was to build a "smart search" feature. It took 45 minutes of actually shopping on the site as Noor to realise the problem wasn't finding products — it was trusting them. Discovery before building is not optional.

- **The uncertainty handling was an afterthought that became essential.** I added the "I don't know" logic last. But when I tested it, every case where the spec was missing was the most important case — that's when Noor most needs honest guidance. The refusal to hallucinate is the feature, not a limitation.

- **I would spend the first 90 minutes on discovery every time.** The assignment said 60–90 minutes. I did 60 and felt rushed. The problem selection is worth protecting because everything downstream depends on it.

---

## 6. Measurement

### The Single Leading Indicator: Week 1

**Metric: Session-to-add-to-cart conversion rate for product pages with the widget enabled, vs. control.**

Why this one: it's the most direct signal that the widget resolved uncertainty and moved Noor from hesitation to action. It's measurable in Week 1, doesn't require long attribution windows, and maps directly to the problem (uncertainty → abandonment).

Secondary signal to watch: **widget engagement rate** (did she type anything?) — because if no one uses it, the conversion data is meaningless.

---

### The 5% Experiment

**Setup:**
- Select one product category: play gyms (high age-sensitivity, common first-time purchase)
- 5% of UAE sessions on play gym product pages see the widget (treatment)
- 95% see the standard page (control)
- Run for 14 days (enough sessions to reach significance at typical Mumzworld traffic volumes)

**What success looks like:**
- Add-to-cart rate in treatment group ≥ 8% higher than control
- Widget engagement rate ≥ 30% (at least 3 in 10 mothers who see it, use it)
- Return rate on widget-influenced purchases ≤ control return rate (she bought the right thing)
- Zero escalated complaints about AI giving wrong safety advice

**What failure / flat looks like:**
- No difference in add-to-cart rate between treatment and control
- Widget engagement rate < 10% (mothers aren't noticing or trusting it)
- Return rate higher in treatment (widget gave wrong guidance)
- Mothers clicking the widget but not completing a message (UI friction, not AI problem)

**What I'd do if it flatlines:**
Ask: is the problem the widget design, the AI quality, or the problem selection? Run a 5-question exit survey on abandoned sessions in the treatment group. If mothers say "I didn't notice it" → design problem. If they say "it didn't answer my question" → prompt/data problem. If they say "I don't trust AI for this" → trust problem, needs a different intervention.

---

## AI Usage Note

- **Claude (claude.ai):** Used for persona development, discovery synthesis, solution design, and prompt iteration throughout the process
- **Claude API (claude-sonnet-4-6):** Powers the live prototype — all AI responses in the widget
- **No other models or builders used**
- Arabic dialect quality was iterated through prompt engineering, not a separate translation tool
- All product data is mocked — no scraping tools used

---

## Time Log

| Phase | Time Spent |
|---|---|
| Discovery (shopping, persona, problem selection) | 75 minutes |
| Why AI + Solution design | 45 minutes |
| Prototype (HTML/JS + API integration + testing) | 2 hours |
| Show Your Work + dead ends write-up | 45 minutes |
| Measurement + final formatting | 30 minutes |
| **Total** | **~5 hours 15 minutes** |

Went 15 minutes over. The Arabic prompt iteration took longer than expected.

---

*Submitted by Saritha Chowdary | Track B: AI-Native Product Intern | Mumzworld*
