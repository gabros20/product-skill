# Opportunity

Purpose: Diverge before judging — play the whole idea back to its owner, find the atomic need beneath it, and generate ≥3 product shapes from expansion lenses, rival capability gaps and people's own words before anything converges.

Read when:
- A raw idea, side project, or "is this worth building / should I sell this?" arrives — before any market search or verdict.
- The ask is to brainstorm features or what else a product could do, explore an idea, find gaps in a market, find who else could use it, or pivot or reshape a product.
- A judging pass (fact-check, red-team, competitor scan) found a rival or refuted a claim, and a verdict on the idea is about to be drawn from it.

Skip when:
- The owner has already chosen a shape and the problem needs validating → `discovery.md`.
- The ask is sizing a defined market or profiling named rivals → `market.md`; picking a beachhead among known segments → `positioning.md`.
- The ask is positioning copy or launch messaging → recommend `marketing`; an experiment on a live funnel → recommend `growth`.

Inputs: the owner's own words about the idea (verbatim), any prototype, the LEDGER Context, known rivals and evidence.

Produces: an owner-confirmed Vision playback, an atomic-need statement, a capability matrix with uncovered combinations, a tagged public-need log, and an **Opportunity map** with ≥3 product shapes plus a **Shapes considered** log — every claim tagged Fact / Inference / Assumption.

## Contents
- Rules of this job
- 1. Vision playback gate
- 2. First principles: the atomic need
- 3. Expansion lenses
- 4. Capability matrix and combination search
- 5. Public-need mining
- 6. Exploration interview
- 7. Output: the Opportunity map
- Validation
- Failure modes and handoff

## Rules of this job

- **No verdict before divergence.** "Don't build", "keep it personal" or "kill" is not allowed until this job has produced ≥3 shapes and the **strongest reshape** has been shown to fail too.
- **A refuted claim is not a refuted idea.** A fact-check that kills a claim removes that claim; then ask what the corrected evidence opens.
- **A rival found is a data point, not a verdict.** The follow-up is always: what does it not do, and whom does it fail? Then choose: compete, integrate, or own where it fails.
- **Judge the combination, never the nearest commodity.**
- **Diverge, then converge** (Design Council, *Double Diamond*, 2005): this job diverges, `discovery.md` converges. Realism stays: evidence tags, ranges, the evidence ladder and kill criteria attach to the best shape, not to the first framing.

## 1. Vision playback gate

Before any market search, restate the idea to its owner:

| Part | What to write |
|---|---|
| Capabilities | Everything it does, one verb phrase each — including "later" and "maybe" items |
| Users | Everyone the owner mentioned, including non-obvious and accessibility users |
| Moments | When and where it is used |
| The combination | One sentence: what is different about having these together |

Ask: "Is this the whole thing? What did I leave out or shrink?" Proceed once the owner confirms; with no way to ask, mark it unconfirmed and keep every capability in scope. Store the owner's text **verbatim** in the LEDGER Context block (**Vision (verbatim)**) beside the playback. Every research brief carries the verbatim text, never a paraphrase: a brief that drops a capability researches a smaller product.

## 2. First principles: the atomic need

Reduce the feature to what is known to be true, then build up (first-principles reasoning, Aristotle, *Physics* I.1): ask "why does anyone want this?" until the answer names progress a person makes, not a mechanism. "Read the recipe aloud" → "cook from instructions while hands and eyes are busy, whatever your ability to read." Write it as a job (Christensen, `discovery.md`) and as 3–6 desired outcomes — direction + metric + object + context, e.g. "minimize the time it takes to find my place after looking away" (Ulwick, *What Customers Want*, 2005). Mark each outcome **underserved** (important, poorly satisfied today) or **overserved** (satisfaction already beyond importance — a candidate to Reduce in §4). List what else the need requires; the gaps feed §3.

## 3. Expansion lenses

Each lens yields candidates, never judgements; score nothing until all are listed.

| Lens | Prompt | Grounding |
|---|---|---|
| Adjacent users | Who else has this job, including people excluded today? Walk the persona spectrum: permanent, temporary, situational. | Microsoft *Inclusive Design Toolkit*: solve for one, extend to many |
| Adjacent jobs | What sits before, after or beside the core job — prepare, rehearse, learn, share, deliver accessibly? | Job map (Bettencourt & Ulwick, "The Customer-Centered Innovation Map", HBR, 2008) |
| Second-order effects | What just shifted (a platform, a cost curve, AI now writing the artifacts) — and then what? Who is newly underserved? | Second-level thinking (Howard Marks, *The Most Important Thing*, 2011) |
| Constraint inversion | Invert each assumed constraint (needs a laptop, speech, internet, a paid seat). Invert the goal too: what would guarantee failure, and which shape avoids it? | Inversion (Charlie Munger, *Poor Charlie's Almanack*) |
| Reshape | Same need, other form: product, open format, plug-in to the tool already in use, done-for-you service, protocol others build on. | Six Paths — complementary offerings, strategic groups, chain of buyers (Kim & Mauborgne, *Blue Ocean Strategy*, 2005) |
| 10× for one segment | For which single segment could this be ten times better than today's way, not 10% better? | Peter Thiel, *Zero to One* (2014) |
| Nonconsumption | Who goes without today — can't afford, can't access, lacks the skill, doesn't know it's possible? Check the three tiers of noncustomers: soon-to-be, refusing, unexplored. | Christensen & Raynor, *The Innovator's Solution* (2003); Kim & Mauborgne |

## 4. Capability matrix and combination search

1. **Rows** — playback capabilities plus the underserved outcomes. **Columns** — every rival, the "do nothing" / manual workaround, and tools people repurpose for the job.
2. **Score each cell** ● does it well · ◐ partly or by workaround · ○ not at all · ? unknown (research it; never guess). Cite a source and date per cell.
3. **Combination search** — for the 2–3 capabilities a named segment needs together, does any single column score ● on all? An uncovered combination for a named segment is a candidate gap (Fritz Zwicky's morphological analysis: lay out the dimensions, enumerate combinations, examine the empty cells). An empty cell can be empty because nobody wants it — tag it Inference until §5 or a probe supports it.
4. **Strategy canvas + ERRC grid** for each shape against the 2–3 closest rivals (Kim & Mauborgne): plot competing factors against offering level, then decide which factors to **Eliminate**, **Reduce**, **Raise** and **Create**.
5. **Every rival found** gets a row: what it misses · whom it fails · stance (compete / integrate / own where it fails).

| Capability / outcome | Rival A | Rival B | Workaround | Uncovered for |
|---|---|---|---|---|
| … | ● (src, date) | ○ | ◐ | segment X, with capability Y |

## 5. Public-need mining

Find what people **ask for, in their own words**, and what they already pay for or work around:
- Forums, Reddit and communities of the §3 adjacent users.
- Rivals' 1–3★ reviews — unmet needs live there; 5★ praise what exists.
- Rivals' issue trackers and feature-request boards.
- Accommodation and accessibility requests.
- Marketplaces where people pay for a workaround (gigs, templates, scripts).
- **Lead users** who built their own fix — they show where the market is heading; interview them first (Eric von Hippel, *Democratizing Innovation*, 2005).

Log each finding: verbatim quote · source link · date · who (segment) · job/outcome it maps to · evidence tier. A pattern needs ≥3 independent sources. Everything stays **Inference** until a Mom Test interview or Proof-of-Life probe confirms it (`discovery.md`); the `risk-register.md` evidence ladder still grades it (repeated unsolicited requests and paid workarounds are Medium, never Strong). Brief it to find unmet needs, not to prove the idea; log requests that point away from it too.

## 6. Exploration interview

The owner steers, in waves: **research → show findings and gaps (a few lines) → ask 2–4 steering questions → research deeper → repeat.** Each question is built from a finding, offers shapes or segments as options, and carries a recommended answer with its reason. Divergent prompts:
- "Who else, beyond the first user you pictured, would want this — and what would they need it to do?"
- "What would make <segment> say 'finally'?"
- "Which of these shapes excites you, and which would you never build?"
- "<Rival> does X well but fails <segment> on Y — compete, integrate, or own where it fails?"

Not capped at two rounds: facts are asked once, but a steering question about a new finding is not a re-ask. **Stop** when the owner picks a shape, or when a wave stops changing the map (no new shape, same top three). No way to ask → run one wave on the recommended answers; open the map with the questions you would have asked.

## 7. Output: the Opportunity map

Write `digital-product/product/opportunity-map.md` (the LEDGER's **Opportunity map** and **Shapes considered** sections point to it). Open with: Vision (verbatim) · Vision playback (confirmed / unconfirmed) · Atomic need. Then **≥3 shapes** differing in segment or form, not three feature lists for one user:

| Field | Content |
|---|---|
| Shape | Name, and what the product becomes (product / format / plug-in / service / protocol) |
| Segment | One named segment |
| Job | Job statement and its top underserved outcomes |
| Gap evidence | Quotes, matrix cells, reviews — each tagged Fact / Inference / Assumption with its evidence tier |
| Uncovered combination | The capabilities together that no rival delivers for this segment |
| Rivals and stance | Closest rivals; compete / integrate / own where it fails |
| Cheapest probe | The `discovery.md` Proof-of-Life probe that would produce a real commitment |
| Realistic upside | A range with confidence tier and basis (`market.md` rules; TAM is never revenue) |
| Kill criterion | The observable result that drops **this** shape, decided now |

Close with:
- **Ranking** — which shape to probe first: outcome headroom (`discovery.md` Opportunity Score), combination strength, probe cost.
- **Shapes considered** — shape · chosen / parked / dropped · why · what would reopen it.
- **Next move** — "Probe <shape> first", or "Don't build yet" only when the strongest reshape has failed too, with that evidence stated.

## Validation

- The Vision playback is owner-confirmed (or flagged unconfirmed); the verbatim text is stored and carried in every brief.
- ≥3 shapes differing in segment or form, each with gap evidence, a probe, ranged upside and its own kill criterion.
- The capability matrix covers every playback capability; every rival has "misses / fails whom / stance."
- Need-mining quotes carry source and date; nothing is promoted to Fact without an interview or probe.
- No verdict on the idea rests on one refuted claim or one rival.

## Failure modes and handoff

- **Flattening** — a brief from a paraphrase researches a smaller product → re-brief with the verbatim text.
- **Commodity anchoring** — scored against the nearest single-feature tool → rebuild the matrix around the combination.
- **Cheerleading** — shapes without gap evidence or ranged upside → tags, evidence ladder, a kill criterion per shape.
- **Endless divergence** — waves stop changing the map → apply the stop rule and pick.

Hand the chosen shape to `discovery.md` (Mom Test, Proof-of-Life probe); choosing among shapes' segments to `positioning.md` §5 beachhead; sizing a shape to `market.md`; pricing to `business-model.md`; every assumption and each shape's kill criterion to `risk-register.md`. Positioning copy is `marketing`'s; experiments on a live funnel are `growth`'s.
