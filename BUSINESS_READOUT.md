# Business Readout — Swiggy Digital Marketing & CRO Audit

## Project framing

An independent Growth / Product Analytics portfolio case study reviewing a hypothetical mobile-web food-ordering journey from campaign entry through payment. The analysis is designed to demonstrate funnel thinking, heuristic diagnosis, prioritisation, scenario modelling and experiment planning.

**Data status:** All traffic, funnel, bounce, abandonment, competitor leakage, performance and conversion figures are illustrative assumptions. They are not verified Swiggy data, measured product analytics or outcomes from experiments. The project is not affiliated with or commissioned by Swiggy.

## Executive readout

The case study uses an assumed 11.24 million monthly mobile-web sessions and a baseline conversion rate of 2.10%. A target scenario of 2.90% CVR implies:

- A +0.80 percentage-point absolute conversion change.
- A +38.1% relative conversion lift.
- Approximately 89,920 additional paid orders per month.
- At the dashboard's assumed ₹340 AOV, approximately ₹3.06 crore incremental monthly GMV.

These are arithmetic scenario outputs. They should not be described as actual traffic, actual conversion, realised revenue or a forecast.

## Funnel diagnosis hypotheses

| Journey stage | Potential friction hypothesis | Proposed response | Primary metric |
|---|---|---|---|
| Entry | App prompts or location friction may interrupt first-time mobile-web visitors | Make app prompt dismissible; simplify location discovery | Landing-to-menu rate |
| Campaign landing | Ad promise and landing-page content may not match | Preserve campaign/UTM context and show relevant offer | Campaign landing engagement |
| Menu / item | Price and delivery information may be unclear | Show item details, delivery estimate and charges clearly | Menu-to-cart rate |
| Cart | Coupon discovery and late fee visibility may create uncertainty | Preview eligible offers and show payable total early | Cart-to-checkout rate |
| Checkout | Address entry and payment handoff may add effort | Simplify address entry and test native UPI handoff | Checkout completion |

These are testable UX hypotheses, not confirmed diagnoses of Swiggy's live product.

## Prioritisation

1. **P0 — Price transparency:** show item subtotal, fees, discounts and final payable amount before the payment decision.
2. **P0 — Checkout friction:** test coupon visibility and guest progression without forcing unnecessary steps.
3. **P1 — Campaign continuity:** ensure landing content matches the ad or campaign that brought the user in.
4. **P1 — Entry performance:** measure Core Web Vitals and simplify non-essential entry UI.
5. **P2 — Menu clarity:** test delivery ETA, item information and relevant discovery filters.

Priorities are based on potential user impact and implementation logic, not measured impact.

## Experiment plan

| Experiment | Hypothesis | Primary metric | Guardrails |
|---|---|---|---|
| Campaign-matched entry | Relevant landing content improves menu discovery | Landing-to-menu rate | Bounce, web-to-app migration |
| Upfront payable total | Earlier fee/discount transparency improves cart progression | Cart-to-checkout rate | Average order value, contribution/order |
| Guest offer preview | Showing eligible offers earlier increases checkout starts | Checkout-start rate | Promo cost, abuse, margin |
| Faster payment handoff | Lower payment effort improves successful orders | Payment success / checkout completion | Payment failures, refunds |

Run one clearly scoped test at a time or use a properly designed factorial design. Randomise at user level, prevent overlapping treatment exposure, predefine the primary metric and guardrails, and evaluate confidence intervals as well as practical impact.

## Scenario calculator logic

- Monthly sessions: 11,240,000 (assumption)
- Baseline CVR: 2.10% (assumption)
- Target CVR: 2.90% (scenario input)
- Incremental orders = sessions × (target CVR − baseline CVR) = 89,920
- Assumed AOV: ₹340
- Incremental GMV = incremental orders × AOV = ₹3.057 crore

GMV is not profit. A business case would also need discounts, delivery and fulfilment costs, payment costs, refunds, cancellations, taxes, cannibalisation and contribution margin.

## Measurement plan

Before implementation, validate baseline definitions and instrumentation for sessions, unique users, menu views, add-to-cart, checkout starts, payment attempts, successful paid orders and cancellations. Use consistent attribution windows and deduplicate events. Segment results by new/returning users, acquisition channel, device and geography where sample sizes allow.

## Limitations

- The funnel is a constructed scenario, not a dataset extracted from Swiggy.
- The friction matrix is a heuristic review, not a usability study or verified production teardown.
- The dashboard's chart inputs and scenario targets are illustrative.
- The model estimates incremental GMV, not contribution profit or causal lift.
- Proposed experiment sample sizes and timelines require power calculations using actual baselines and a pre-agreed minimum detectable effect.

## Interview-ready explanation

"I created an independent mobile-web CRO case study. I mapped the ordering journey from campaign entry to payment, identified potential friction points, prioritised UX hypotheses, and built a small scenario calculator to show how a conversion-rate change could translate into order and GMV scenarios. I also outlined A/B tests with primary metrics and guardrails. The numbers are explicitly illustrative rather than Swiggy internal data; the next step in a real project would be to validate the funnel with first-party analytics and run controlled experiments."
