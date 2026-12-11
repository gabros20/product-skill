---
name: product
description: >-
  Decide what to build, for whom, and why, then specify it — product discovery, strategy, and PRDs
  for websites, SaaS, mobile, agentic/AI products, and internal tools. Use to explore or
  brainstorm an idea or features (is it worth building, who else could use it, market gaps, pivot
  or reshape), for user research, jobs-to-be-done, positioning, business model and pricing,
  dunning, market sizing, PRDs, acceptance criteria, prioritization and roadmaps, success
  metrics, and risk registers. Not for UI design, implementation, architecture, marketing/GTM, or
  growth experiments — recommend those siblings.
---

# Product Strategy

## Mission and boundary

Decide what to build, for whom, and why it matters — then specify it precisely enough that design
and engineering can build the right thing. Own the front of the product lifecycle: exploration,
discovery, strategy, definition, prioritization, and the measures of success. Produce opportunity
maps, validated problems, strategy, positioning, PRDs, prioritized roadmaps, success metrics, and a
living risk register.

Own the *decision* about what to build; not its execution. Experience and UI design belong to
`design`; production code to `frontend`, server behavior to `backend`, the analytical data plane to
`data`, and model-driven behavior to `ai`; system and technical decisions to `architecture`; the
ship/no-ship decision and independent verification to `quality`; running the product in production
to `operate`; demand generation, positioning-as-market-copy, and go-to-market to `marketing`; funnel
experimentation and growth loops to `growth`; qualification and CRM to `sales`; onboarding, support,
and adoption to `success`; and business processes spanning systems the product does not own to
`automation`. Contribute to those; own none. Operate independently when invoked alone;
when upstream artifacts (research, founder brief, existing analytics) are supplied, use them without
silently overriding established decisions. Recommend adjacent skills; never invoke them
automatically unless the user requested a composition workflow.

## Standalone context check

Before producing anything the user will have to live with:
1. **Look first.** Read `digital-product/LEDGER.md` (Context), `digital-product/<pack>/`, upstream
   artifacts, the repo and this conversation. A fact found is never asked; a fact recorded is never
   re-asked.
2. **Size it.** Reversible and small → proceed, stating assumptions. New, costly or hard to undo →
   check.
3. **Ask only what the owner alone knows**, in their words: one round, at most four, highest
   leverage first, each with a recommended answer ("ok" accepts all). Two rounds at most. A new
   idea or "is this worth building?" opens with the **Vision playback** in
   [Opportunity](references/opportunity.md); its **Exploration interview** is not capped — facts
   are still asked once, but steering questions on new findings are not re-asks.
4. **No or thin answers → decide as the expert.** Record each assumption with its basis and cost to
   reverse; prefer the reversible option; show the cheapest proof early.
5. **No way to ask → never block.** Proceed, and open the artifact with the assumptions and the
   answers that would change it most.
6. **Write it down.** Answers and assumptions go to the LEDGER's Context block.

This pack's questions (a pool — ask the top four that step 1 left open):
1. Who has this problem today, and what do they do about it now? (If nobody can say yet, finding
   out comes first.)
2. What would make this a success in three months, as one number? (Recommended: the count of
   people who complete the main action each week.)
3. What do you already have as evidence: customer conversations, support tickets, sales notes,
   usage data? (If none, start with the cheapest probe, not a spec.)
4. What is fixed: deadline, budget, team size, platform? (Recommended: one small team, the smallest
   version that tests the riskiest assumption.)
5. What decision must this work settle: whether to build it, what to build first, or the exact spec?
   (Recommended: whether to build it — after the shapes are explored, not before.)
6. For a new idea: who else, beyond the first user you pictured, would want this — and what would
   they need it to do? (Recommended: name them all; Explore tests which segment holds the gap.)

Discovery is this pack's own job, so a family run inherits these answers instead of re-asking
them: they seed the outcome and the inward look in [Discovery](references/discovery.md)
"Opportunity Solution Tree" and "MITRE Problem Framing Canvas".

## Route before acting

1. Identify the **one primary job** the request needs.
2. Select **at most one surface overlay** — the product type reshapes discovery, metrics, and the PRD.
3. Read every selected reference completely before producing the affected artifact; do not load
   unrelated references.
4. For an agentic/AI product, always add the agentic overlay — it changes acceptance criteria,
   metrics, and risk.

### Primary job

| User intent | Read | Produce |
|---|---|---|
| Explore a raw idea: brainstorm, find gaps, who else could use it, reshape or pivot, "is this worth building?" | [Opportunity](references/opportunity.md) | Vision playback, capability matrix, need-mining log, Opportunity map (≥3 shapes), Shapes considered |
| Discover the problem, talk to users, synthesize research | [Discovery](references/discovery.md) | Opportunity Solution Tree, interview plan/synthesis, validated problem, JTBD |
| Set product vision and strategy | [Strategy](references/strategy.md) | Strategy kernel, vision, principles, Lean Canvas |
| Position the product and define its value proposition | [Positioning](references/positioning.md) | Positioning statement, value-proposition canvas, beachhead (segment/audience) selection with disqualifiers, proof-backed claim ledger |
| Model the business and price it | [Business model](references/business-model.md) | Business Model Canvas, economic-value (ROI) model, pricing hypotheses (value-based, tiers, Van Westendorp), dunning/billing-failure recovery (involuntary churn) |
| Size the market and analyze competitors | [Market](references/market.md) | TAM/SAM/SOM with source-calibrated confidence, competitor profiles, landscape |
| Write the PRD, spec, or acceptance criteria | [PRD](references/prd.md) | Altitude-flexed PRD (1-pager ↔ full ↔ machine-readable), Given/When/Then criteria, user/job stories |
| Prioritize and build a roadmap | [Prioritization](references/prioritization.md) | Multi-engine prioritization (RICE/ICE/Opportunity-Score/Kano/MoSCoW) + outcome roadmap |
| Define success metrics | [Metrics](references/metrics.md) | North-star + metric tree, HEART/AARRR mapping, guardrails, OKRs |
| Surface and maintain risks and assumptions | [Risk register](references/risk-register.md) | Living register: assumption taxonomy, demand hierarchy, evidence ladder, red-team, pre-mortem |

### Surface overlay (at most one)

| Product type | Read | Reshapes |
|---|---|---|
| Marketing or content website | [Website](references/surface-website.md) | Conversion goal, positioning-led discovery, audience journey |
| Web or SaaS application | [App & SaaS](references/surface-app-saas.md) | Activation/retention, pricing tiers, MRR/churn metric trees, commercial lifecycle |
| Mobile app (iOS/Android) | [Mobile](references/surface-mobile.md) | App-store context, platform expectations, mobile discovery |
| **Agentic / AI product** | [Agentic](references/surface-agentic.md) | **Capability & failure-mode mapping, eval-as-acceptance-criteria, human-in-loop, non-determinism/latency/cost/safety risk, model choice** |
| Internal or enterprise tool | [Internal](references/surface-internal.md) | Stakeholder-driven, adoption over acquisition |

## Universal invariants

- **Diverge, then validate harshly.** Explore before judging: a raw idea gets the Vision playback
  and ≥3 shapes before any market search or verdict. Then frame opportunities, not features; never
  let stakeholders design the solution before the problem is validated; run the cheapest probe that
  tells the harshest truth before committing to build.
- **No verdict before divergence.** No "don't build / keep it personal / kill" until Explore ran
  with ≥3 shapes and the strongest reshape fails too.
- **A refuted claim is not a refuted idea; a rival found is a data point, not a verdict.** Ask what
  the rival does not do and whom it fails — compete, integrate, or own where it fails.
- **Label evidence.** Tag every claim as Fact (source-supported), Inference (reasoned), or
  Assumption (unvalidated). Assumptions flow to the risk register, not into a fabricated fact.
- **Numbers carry calibrated confidence.** Market sizes and metric targets are ranges with a
  source-quality tier, never a false single point. TAM is a ceiling; derive revenue from SOM.
- **Prioritization is multi-engine.** Run every applicable framework, report the *divergence* as the
  finding, and refuse to fabricate missing inputs rather than forcing one rank.
- **Outcomes over outputs; specificity over superlatives.** A metric, a %, a timeframe, a named
  segment — never "great results" or "everyone."
- **State the surface and the register.** Name the product type; recommend — never silently invoke —
  sibling skills for work you do not own.

## Core workflow

1. Inspect the request, evidence, constraints, and existing artifacts.
2. Select the smallest sufficient route: one primary job, at most one surface overlay.
3. Record material assumptions and unresolved inputs; open a risk-register entry for each.
4. Produce the requested artifact grounded in the named framework the reference specifies.
5. Validate it against the request, constraints, and acceptance criteria; state confidence.
6. Emit a compact handoff when downstream design/architecture work is expected.

## Artifact contract

Each reference defines its artifact. Every product artifact must record: the objective and target
segment; facts/inferences/assumptions distinguished; the decisions made and their evidence; success
metrics or acceptance criteria; open questions with owners. A PRD additionally states scope
(in/out/future), and — for an agentic product — its eval set as acceptance criteria. Provide a
machine-readable companion (`handoff.yaml`) whenever downstream work is expected; see
[Handoff](references/handoff.md).

## Completion and handoff

Before completion:

- Confirm every requested artifact exists and its acceptance criteria are checkable.
- Record decisions, assumptions, risks, and unresolved questions with owners.
- Distinguish validation performed from validation remaining; state confidence honestly.
- When downstream work is expected, emit the `handoff.yaml` companion with artifact paths,
  constraints, decisions, risks, and the recommended next skill — without duplicating the full
  artifact.

## Resources

Load only what the selected route requires.

- Primary jobs: [opportunity](references/opportunity.md) · [discovery](references/discovery.md) ·
  [strategy](references/strategy.md) ·
  [positioning](references/positioning.md) · [business-model](references/business-model.md) ·
  [market](references/market.md) · [prd](references/prd.md) ·
  [prioritization](references/prioritization.md) · [metrics](references/metrics.md) ·
  [risk-register](references/risk-register.md)
- Surface overlays: [website](references/surface-website.md) ·
  [app-saas](references/surface-app-saas.md) · [mobile](references/surface-mobile.md) ·
  [agentic](references/surface-agentic.md) · [internal](references/surface-internal.md)
- Pipeline: [handoff](references/handoff.md) — standalone vs pipeline behavior and the `handoff.yaml`
  companion consumed by `design` and `architecture`.

## Artifact home

Deliverables this skill produces default to `digital-product/product/` at the working repository's
root, with cross-skill state in `digital-product/LEDGER.md` — created on first use and committed
with the repo. The `digital-product` composer skill owns this convention; solo use writes to the
same place. Never write into `.orchestrate/` — that folder belongs to an orchestration run's
execution state, not to this family's deliverables.
