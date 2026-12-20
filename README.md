# X Ads - Automations.app

**If these skills were useful, please give this repo a star ⭐.**

![X Ads skills cover](assets/cover.svg)

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

12 read-only X Ads (Twitter Ads) skills for campaign planning, delivery, creative, audiences, conversion tracking, attribution, and optimization.

Works from sanitized Ads Manager exports, account summaries, or planning briefs. The skills do not access X on their own, publish ads, change spend, or write to an account.

## Install

```bash
unzip x-ads-skills.zip
claude --plugin-dir ./x-ads-skills
```

Or clone the repository:

```bash
git clone https://github.com/email-marketing-skills-hub/x-ads-skills.git
claude --plugin-dir ./x-ads-skills
```

Try `/x-ads-skills:x-ads-optimization-review` in Claude Code. Other [Agent Skills](https://agentskills.io/specification) hosts can install folders from `skills/`.

## Try it

> Compare two weeks of X Ads performance. Tell me whether higher CPA came from higher click costs or weaker post-click conversion, then propose one next test and a guardrail.

See the [worked optimization example](examples/cpa-review.md).

## Skills

| Skill | Best for |
| --- | --- |
| [Campaign planning](skills/x-ads-campaign-plan/SKILL.md) | Map the business outcome to a measurable result. For awareness use CPM with reach/frequency where available; for traffic use link clicks and downstream sessions; for sales name the validated conversion event and CPA/ROAS target. Confirm objective and formats in the account rather than assuming an option exists. Draft an objective-to-KPI table, audience/creative hypotheses, stop conditions, and launch prerequisites. |
| [Delivery diagnosis](skills/x-ads-delivery-diagnosis/SKILL.md) | Check mature daily data first, then campaign/ad group/ad status, disapprovals, dates and time zone, remaining budget and bid, overlapping or narrow audiences, and creative eligibility. Separate zero impressions (delivery) from impressions with zero conversions (measurement or funnel). Recommend one reversible change at a time and a check after the next comparable reporting window. |
| [Budget pacing](skills/x-ads-budget-pacing/SKILL.md) | Use actual spend and elapsed eligible days; project base-case end spend as average daily spend × remaining eligible days + to-date spend. Compare required daily spend with recent delivery and scenario bands. Confirm currency, schedule, paused days and spending caps; do not scale solely from immature conversions. Provide keep/slow/reallocate scenarios with constraints and manual approval points. |
| [Audience review](skills/x-ads-audience-review/SKILL.md) | Define a baseline and test one targeting lever at a time. Use X keywords as signals, not Google Search query match types. Treat follower look-alikes as similar audiences, not guaranteed followers. Record overlap risk, exclusions, market, size estimate, and privacy limits; use aggregate audience sizes only and do not request list uploads. |
| [Creative brief](skills/x-ads-creative-brief/SKILL.md) | Extract a supported benefit, proof point, action and offer terms from provided sources. Draft three distinct hooks with one CTA each; include sound-off captions for video and ensure the opening frames explain the offer. Map creative to destination and objective, check applicable platform specs, and flag unsubstantiated, sensitive, or regulated claims rather than turning them into copy. |
| [Video review](skills/x-ads-video-review/SKILL.md) | Confirm exact view definition and denominator. Compare completion quartiles, cost per qualifying view, CPM and link CTR only within comparable formats and objectives. Separate organic and paid reporting. If early retention falls while later viewers complete, test opening frames or captions; if downstream quality falls, inspect the CTA and destination before scaling. |
| [Traffic quality](skills/x-ads-traffic-quality/SKILL.md) | Use link clicks, not all engagements. Match dates, time zones, filters and campaign URLs; check mobile loading and redirects, persistent UTMs and X Click ID where appropriate, consent and analytics coverage. Calculate click-to-session ratio as a diagnostic signal, not as a tracking-loss estimate. Isolate device or landing-page segments before proposing a change. |
| [Conversion QA](skills/x-ads-conversion-qa/SKILL.md) | Confirm the event name, account, intended trigger and first/last observed occurrence from sanitized summaries. Compare confirmed business events with platform events over matched dates; check browser/server handoff and the shared deduplication field against current official docs before concluding duplicates. Review consent and data minimization. Never transmit events or collect credentials, identifiers or customer data. |
| [Attribution reconciliation](skills/x-ads-attribution/SKILL.md) | Create a side-by-side ledger: dates, currency, event, date basis, click/view windows, models, coverage, deduplication, revenue and maturity. Show X attributed conversions and observed site/CRM results separately. Never sum channels as unique orders or call platform ROAS incremental. Prioritize one reconciliation with a testable data question. |
| [Performance reporting](skills/x-ads-reporting/SKILL.md) | Calculate link CTR=link clicks/impressions, CPC=spend/link clicks, CPA=spend/conversions, ROAS=attributed revenue/spend. Mark zero denominators unavailable; do not average row-level ratios. Compare comparable periods and separate volume changes from mix and rate changes; cite supporting rows and the attribution window. |
| [Experiment design](skills/x-ads-experiment-design/SKILL.md) | Specify objective, random split if an account-supported experiment exists, comparable audiences and windows, one varied lever, a primary metric and a minimum sample/evidence rule. If only sequential testing is feasible, document confounding and avoid causal claims. Report a winner only against predeclared criteria; include a rollback signal. |
| [Optimization review](skills/x-ads-optimization-review/SKILL.md) | Classify opportunities into measurement, delivery, creative, audience, and landing page. Prioritize by expected impact, confidence, downside and reversibility. Do not suggest pausing on one incomplete day or scaling small-sample attributed ROAS. Recommend the next action, hypothesis, metric, evidence and when to reassess; list decisions requiring explicit owner approval. |

Independent skills pack; not affiliated with or endorsed by X. Do not share API credentials, audience lists, or customer-level data with the skills.
