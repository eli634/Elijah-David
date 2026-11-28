# Red team: economics and business case (Connor Western)

Verdict: the creative thesis holds up. The money model doesn't. Every revenue number in the three strategies comes from one invented rate (0.02% of views become DMs), and no one checked it against Connor's own sales. Run his real numbers and the pilot predicts roughly zero sales inside its window. The Sprint lands **above** the paid ceiling, not "far under" it.

## 1. Projections

**1a. The 0.02% views-to-DM rate is invented. Severity: FATAL to the projections.**
- Claim: 1.2M views give 240 DMs and 4 sales ($18.8K) in a 14-day pilot (distribution §5); the flywheel reuses it.
- Why it's wrong: no views-to-DM benchmark exists ([Planoly](https://www.planoly.com/blog/do-automated-instagram-dms-work)). The nearest figure is a 0.5–2% comment rate on a creator's *own* reels, where the comment fires the bot ([CreatorFlow](https://creatorflow.so/blog/course-launch-dm-funnel-benchmarks/)). Clipper posts can't fire Connor's ManyChat, so viewers must leave the post, find @connorwestern_ (often on another app) and type a word.
- Sanity check (unverified): his warm base is 129.9K IG followers at about 870 interactions per post. Whop has 43 joins in 17 months. Circle has 118 members since Jan 2026, but only about 24 are active and 80–100 trained lifetime, so many didn't pay. A plausible run rate is 3–8 sales a month. The plan has strangers matching or beating that: 4 sales in 14 days, 8–15 in the Sprint.
- Fix: replace the table with the conservative model below. Get his last 90 days of DMs, booked calls, shows and Stripe sales before quoting any number.

**Conservative model** (my estimates; replace with week-1 data):

| Step | Pilot | Sprint |
|---|---|---|
| Verified views | 0.6–1.0M | 2–4M |
| DMs at 0.003–0.008% (0.005% midpoint) | 20–80 (~40) | 100–200 |
| Qualified 25%, booked 35% | ~4 | 9–18 |
| Show 65%, close 15% (cold traffic) | **0.3–0.5 sales in-window** | **1–2 in 30 days, 2–4 by day 90** |
| Cost per booked call | ~$600 | **$280–550** |

Show/close sit below vendor ranges of 70–85% and 15–35% ([SegMetrics](https://segmetrics.io/wp-content/uploads/Playbook-Sales-Call-Show-Rate.pdf), [Bullock](https://www.lilachbullock.com/good-conversion-rates-in-sales/)): $4,700 one-time, no guarantee, no proof wall, buyers who met him days ago.

**1b. "Low case pays for the pilot: say it plainly." Severity: MAJOR.** It sets Eli up to be judged on a 14-day sale that probably won't happen. Connor himself had 20M views and $0 until he fixed monetisation (Dan West case); clips mostly drive recall, not last click ([FindClout](https://findclout.com/blog/do-clipping-campaigns-convert)). Fix: sell the pilot on **leading indicators** (profile visits, follower delta vs +265/mo, all-keyword DMs, Kit opt-ins, VSL plays and bookings vs baseline, branded search) with a 60–90-day sales cohort read.

**1c. The Sprint view range doesn't agree across documents. Severity: MAJOR.**
Distribution says Sprint 3–5M, flywheel 5M, social 6–11M for Pilot plus Sprint (distribution's own base sums to 4–6.5M). NWV's record is two famous-IP campaigns; Connor's Shorts median about 1.2K. Social's KPIs (engagement to 1.5%, YouTube to 6K subs) have no basis either. Fix: one number, **Sprint 2–5M** (300 clips at a 7–15K median), and three KPIs Eli controls.

## 2. Attribution

**2a. Per-clipper keywords will badly undercount. Severity: MAJOR.**
Viewers land on a bio saying "DM CLOSER" and type that, forget the word, search him days later, or cross from TikTok to IG. ManyChat users report about 750 private replies an hour, so viral spikes drop DMs ([ManyChat community](https://community.manychat.com/general-q-a-43/how-does-manychat-handle-very-high-comment-volumes-15k-comments-in-3-hours-10345)). Expect codes to capture perhaps 20–50% of the effect (judgment), and DM-ranked bonuses to reward sticky captions, not buyers. Fix: measure **lift over a 4–8 week baseline** (all DMs, bookings, sales), with codes as a floor used only to rank clips against each other. Add a one-week NWV holdout mid-Sprint and a mandatory "how did you hear" on Calendly.

**2b. Three keyword schemes. Severity: MAJOR.**
RODEO word bank (distribution), CLOSER7/BRAND3 (social), CLOSER-NW/CLOSER-AD (flywheel). Fix: use the word bank; it doesn't collide with the bio's "CLOSER".

## 3. Paid

**3a. The $220 ceiling is overstated. Severity: MAJOR.**
It assumes 70% show and 20% close on cold paid traffic and ignores setter/closer commission (commonly 10–20% of cash; unverified for Connor). At 60%/15%: $1,567 × 0.6 × 0.15 = **about $140**, **about $120** after commission.

Fix: manage paid to **$120–140 per booked call**, and to cost per *showed* call.

**3b. Approval and category risk is understated. Severity: MAJOR.**
- Meta's Unrealistic Outcomes policy requires income-opportunity ads to fully describe the business model, and it bars "little work", "rich quickly" framing ([Meta](https://transparency.meta.com/policies/ad-standards/deceptive-content/unrealistic-outcomes)).
- The bigger miss: **"Land a remote sales role" plus a job board likely falls under Meta's Employment Special Ad Category.** That category covers job opportunities, job boards and certification programs, and restricts age, gender, ZIP and lookalike targeting ([Jon Loomer](https://www.jonloomer.com/special-ad-categories-meta-ads/), [Meta dev docs](https://developers.facebook.com/docs/marketing-api/audiences/special-ad-category)). Run without it and the account risks rejection; run with it and lookalikes are gone.

Fix: ads sell **the skill**, not a job; no job board in ads; the partner rules on the category before launch; lead with "AI can write the email, it can't close", not lifestyle.

**3c. $3–6K a month stacked on everything else. Severity: MAJOR.** By month 2 the proposed load is:
NWV $5K + ads $3–6K + partner est. $1.5–3K + PR Phase B $3.6K wholesale + packaging $1–1.5K, about **$14–19K a month**, against an estimated $14–38K in revenue (unverified). He'll churn by month 3. Fix: run it in sequence.
pilot, then funnel and a 30-day baseline, then paid at $1.5–2K a month judged on cost per qualified conversation, then scale after the cohort read.

**3d. There is no offer for the 95% who can't pay $4,700. Severity: MAJOR.** The clip audience is "lads who want the life" (distribution §8), and many are pre-income. The Whop subscription already exists (price unverified). Fix: ManyChat sends unqualified leads to Whop or a low-ticket entry product, not only the newsletter. It's the only way volume pays back inside 90 days.

## 4. Eli's pricing

**Right-size: a $7.5–10K first ask is correct** (audit_v1). The pilot plus shoot direction is about $4–5K, against plausible monthly revenue of $14–38K.

Where Eli leaves money on the table:
- **Clip lab for free (MAJOR).** NWV gives the partner tested hooks, raw files and ad codes weekly, and the partner bills Connor for it. Fix: a 10–20% referral share of the partner's fee, or $150–250 per licensed clip (the $50 fee goes to clippers).
- **Keyword-based performance fee (MAJOR).** Leakage underpays Eli. Fix: pay on **lift over baseline**, e.g. 5–8% of Circle cash above the trailing-90-day average (capped), or $150 per showed call above baseline.
- **Unused pool (MINOR).** At 1M views, $600 of the $1K pool is unspent. Define rollover or retention now.
- **Founder channel (MINOR).** Hold a white-label margin; pitch after proof (weeks 6–8).

## 5. Where the strategies contradict each other

| Topic | Distribution | Social | Flywheel |
|---|---|---|---|
| Founder lane | 25% of clips are BRAND | Equal second keyword; Brand Breakdown replaces Founder Chat | **No clipper spend on BRAND** in phase 1 |
| CTA density | Every clip carries a keyword; the 60% character clips end on it | ≤1 in 5 posts; character franchises **never** carry a CTA | Keyword on all |
| Cost per call | Not stated | Paid under $220 | NWV ~$50; gate under $150; kill rule NWV under $100 |
| Founder Chat | Priority clip source | Kill the name | Proof source |
| Franchise | "Healthy closer" | "Healthy Smoker (Retired)" (the word "smoker" invites classifier risk) | "Healthy ___" |
| Timing | Shoot outputs from week 3 | 12-day shoot plan | Same |

The videographer has already arrived, so confirm shoot dates. Resolution: no BRAND clip spend until CLOSER shows lift; clipper posts carry keywords, Connor's character posts don't; one cost-per-call target from the conservative model.

## Top 5 must-fix changes
1. **Delete the 0.02% revenue tables.** Present the conservative model (pilot ≈0 in-window sales; Sprint $280–550 per booked call) and sell the pilot on leading indicators, with a 60–90-day sales cohort.
2. **Get Connor's baseline before quoting anything:** 90 days of DMs, bookings, shows, Stripe sales, payment plans and commission rates.
3. **Attribution by lift, not keywords:** a pre-period baseline, a holdout week, mandatory "how did you hear", one keyword scheme. Eli's performance fee keys off lift.
4. **Fix paid:** a $120–140 ceiling, an Employment Special Ad Category ruling, skill-not-job creative, and a sequenced $1.5–2K start, not $3–6K stacked on top of NWV and PR.
5. **Monetise the volume and get Eli paid for it:** route unqualified DMs to a low-ticket Whop product, charge for the clip-lab creative feed or take a partner referral share, and define what happens to the unused creator pool.
