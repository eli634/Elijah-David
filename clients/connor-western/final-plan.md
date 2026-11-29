# Connor Western × Next Wave Viral: Final Plan (v4)

**Internal, for Eli.** Not client-facing yet.
**Date:** November 29, 2026. v4 corrects the v2 diagnosis with real cross-platform data. Raw data: `research/connor_real_data_2026-11-28.csv` (every number below is a row there).

---

## v4 correction: proven footage, decaying page, no net

**History.** v2 diagnosed from YouTube only ("nobody's watching"). v3 swung to "reach is fine, capture is the leak", based on profile totals. v4 is built on the full Instagram Reels-tab pull. Every Reel on the grid (about 1,355) was captured logged-in from Eli's Chrome on 28 Nov. Data: `research/ig_reels_2026-11-28.csv` (top 40 plus 15 opened Reels), and the monthly rows in `research/connor_real_data_2026-11-28.csv`.

**Corrected diagnosis (5 bullets, sourced to the CSVs)**
1. **His footage has a proven ceiling.** 41 Reels have 1M+ views, 66 have 500K+ and 221 have 100K+. The two biggest are 38.4M and 34.2M (Jan 2025). The grid sums to about 237M views in 2025, which corroborates his self-reported "210M+ in 2025" on Instagram alone.
2. **His own page's reach has collapsed while volume rose.** The monthly median fell from 378K (Feb 2025) to 6.4K–6.6K (Oct–Nov 2026), which is −98%. Against the H2-2025 average (47.5K) it's −85%. He posted 114 Reels in the last 90 days: one reached 2.2M (Aug 31), the next best is 206K, and the typical Reel gets 4K–8K. Nothing posted since Sep 1 has passed 206K. More posts haven't bought more reach.
3. **Two formats win, and only one of them sells.**
   - **Reach engine: smoking + training, plus vice humour.** This covers the top 2 (72.6M combined, about 31% of 2025 views) and 4 of the 8 opened Reels over 4M. Tobacco is on screen in 38.4M, 34.2M, 5.8M and 4.7M.
   - **Sales engine: the CTA story Reel.** Lifestyle flex footage, a first-person "broke → learned to sell → freedom" caption, then "DM me CLOSER". It hit 9.0M, 3.9M and 2.2M with no tobacco.
   - **Shares travel.** Shares match or beat likes on several top Reels: 8.2M (57K likes / 168K shares), 5.8M (149K / 152K), 3.9M (100K / 128K). That's what clip pages need.
4. **The net is missing.**
   - His Instagram bio link sends 124K followers to youtube.connorwestern.com (1.93K subscribers).
   - His site has 0 email opt-ins across 6 pages.
   - Proof sits only in story highlights and on the post-booking page.
   - The brand account @cowboyclosers__ has 363 followers.
   - Every sale runs through "DM CLOSER" on his face account. The B2B side ("DM COACH", "hire closers for free") gets no distribution.
5. **Low-effort Reels are what he posts most now, and they don't work.** "Shampoo is a scam" got 123K views but 666 likes. "Boxer shorts" got 51.5K and 1.1K likes. His latest Reels get about 160–170 likes on 7.7K–10.4K views.

**New core pitch line:** "Your footage has proven it can do 38 million. Your own page now gives it 6 thousand. We put your proven moments on more surfaces, and every one of them points at a net."

**What this changes vs v3**
- **The reach story is back, but sharper.** It's not "nobody's watching"; it's "the ceiling is proven and the floor collapsed." The library is the asset: **221 Reels over 100K to re-cut before any new filming.**
- **The Archive Test source list is now real.** Re-cut from the top 40 (URLs in the CSV), led by the three CTA story Reels (9.0M, 3.9M, 2.2M) and the routine and lifestyle winners (8.2M, 7.2M).
- **The smoking rule is corrected.** v2 said "Meta won't run it, clippers earn zero". That's wrong for organic Instagram, where his smoking Reels did 38M. The correct rule:
  - **TikTok** restricts tobacco in For You, so tobacco-free cuts only.
  - **Paid ads:** never.
  - **IG clip pages:** may test the smoking originals in a **separate, labelled lane**, measured on its own.
  - **Default** cut is tobacco-free, using the training, travel and flex footage from the same shoots.
- **Two keywords, two lanes:** CLOSER (B2C) and COACH (B2B, closer placement for business owners). Track each network with its own keyword or link.
- **The guarantee is now in proportion.** 150K verified views in 14 days compares with roughly 4K–8K per Reel on his own page today. Keep it, and headline the capture readout alongside it.
- **Quick wins to hand him free on the call:**
  - Point the bio link at an opt-in or /sales with UTMs.
  - Pin one Student Win and one CTA story Reel.
  - Cut volume, since 3 a day isn't buying reach.
  - Bring back the story-CTA format.
- **Offer and pricing:** unchanged.

**Robustness of the Instagram pull (red team)**
- **Solid:**
  - It's a full-grid capture, logged in.
  - Every month's count × average matches its total within 5%, and the months add up to 275.7M.
  - Dates are decoded from shortcodes, with spot-checks against the on-page dates.
- **Weak:**
  1. View counts are IG's rounded grid values, so totals are approximate.
  2. Only 15 Reels were opened for likes, comments, shares and captions. "Smoking drives most 4M+ Reels" is really 4 of the 8 opened (the handoff said "most").
  3. **There's no Reel-by-Reel list of the last 30.** Only the monthly medians and a handful of opened Reels.
  4. About 1,355 Reels on the tab vs 494 posts in the header: probably trial Reels, unconfirmed.
  5. Audience demographics ("men 18–35, UK/EU/AU/US") are read from comments, not Insights. The age of 32 is unconfirmed.
  6. Comments are qualitative. The only count is 22K likes on "unemployed with a mysterious income".
- **Not proven:** the cause of the decline. Candidates are posting volume (55–103 a month), a mix shift to low-effort and CTA-heavy posts, tobacco limits on recommendations, and normal novelty decay. No test separates them.
- **Still missing:**
  - TikTok post-level data (Popular / Latest)
  - X and LinkedIn posts
  - Instagram Insights (reach split between followers and non-followers, countries)
  - the comps on the same last-30 basis
  - his revenue baseline
  - music rights on the licensed-audio winners (Lola Young, Bob Marley and others), which repost cuts must replace with original or licensed audio
  - whether raw files exist

**To make the pull stronger (next Chrome pass)**
1. Open the last 30 Reels one by one: views, likes, comments, shares, length, hook text, setting, tobacco, CTA.
2. Open the remaining 30 of the top 40: the same fields, plus a tobacco flag.
3. Export 50 comments from the top 5 Reels, tagged buyer, scam pushback or fan.
4. TikTok Popular and Latest: the same fields.
5. Comps: last-30 Reel views for Gordon, Miner, Gadzhi, Morgan and Platten.
6. Ask Connor for Instagram Insights screenshots: 90-day reach, followers vs non-followers, top countries.

## 0. Bottom line

1. **(v4) Proven ceiling, collapsed floor, no net.** 41 Instagram Reels over 1M (top 38.4M), about 237M views in 2025, but his own monthly median is now 6.4–6.6K, down from 378K at peak. The bio link points at YouTube and there's no opt-in. In his own words: "my account blew up — but I was making $0."
2. **Eli sells the distribution layer.** That means moving the content he already makes to the markets that buy, and tracking it against his own baseline. We don't rewrite his brand. He sells brand advice to founders, so we amplify it.
3. **First ask: about $4K.** That's a $2.5K Archive Test that starts in 72 hours on his existing footage, plus $1.5K of shoot direction while the videographer is in Bali. The full 90-day path is about $11–13K before ads.
4. **We guarantee only what we control:** clips posted and verified views. Upside comes from a kicker on showed calls above his baseline, a referral fee from the paid partner, and a referral or white-label deal for his founder clients.
5. **Open the call with three spec clips cut from his archive.** Show the work before asking for money.

---

## 1. What changed since v1 (and why)

| v1 said | v2 says | Why |
|---|---|---|
| Build the Cowboy Closers brand | **Build Connor Western the person.** "Cowboy Closer" is his descriptor; Cowboy Closers is just the program | Eli's brief. The press already calls him "the Cowboy Closer". |
| YouTube is thin; produce more | **He over-produces and under-distributes** (810 videos, 264 median) | Live YouTube data |
| He has no sales page | **He has a funnel:** connorwestern.com/sales (VSL → setter's 15-min Calendly → $4,700 Circle), /brand (founder "Brand Breakdown" call), and a Kit daily newsletter, *The Western Way* | Fetched his sites directly |
| Nervous-system angle is white space | **It's already his positioning.** Circle: "performance, identity, nervous system regulation, intentional lifestyle design" | His Circle page |
| Retire "Wolf"; it's a fraud reference | **Leave it on his own channels.** Keep it out of briefs and ads | NWV's flagship case is the Real Wolf of Wall Street campaign, so calling the Wolf a fraud reference undercuts our own proof |
| Sprint projects 25M+ views | **Sprint projects 0.75–1.5M (funded), with 5M as a stretch** | Our best real result is 3.03M views in 13 days, for a famous name |
| $22.6K first package with a $4K/mo social retainer | **$4K first ask.** Social is a light $1.25K/mo add-on | He already posts daily and has a videographer. Distribution is Eli's lane |
| Revenue tables | **No revenue promises.** We sell leading indicators and lift over his baseline | Economics red team: the 0.02% view-to-DM rate was invented |
| Heavy FTC, visa and UK-compliance sections | **One line** (§10) | Eli's call. He's established in Bali and staying there |
| Haycox return slot | **Dropped** | Haycox was declared bankrupt a second time (Feb 2025) and his assets were frozen (May 2025) |
| "No sales trainer runs clipping" | **"First in remote-closer coaching"** | Iman Gadzhi runs Whop Content Rewards, and our own Wolf campaign counts |

---

## 2. Diagnosis (v2 data; see the v3 correction at the top)

> v3 note: this section was built from YouTube only. Read it as "YouTube is his weakest channel", not as his overall reach.

**YouTube @connorwestern_**
- 1.93K subscribers, 810 videos, 485,709 lifetime views.
- Shorts have been dormant since Oct 2025.
- The "Founder Chat" interviews (#008–#024) get 56–546 views each.
- Bali vlogs beat interviews by about 4x. His top long form is the 46-minute Bali vlog at 1.4K.

**Winners vs. losers**
- His winners are character beats with 3–6 word captions: boats, horses, gym, "unbothered main character", and the smoking gag ("just finishing my cig, the ship can wait").
- Pure sales lessons flop at 178–730 views.

**TikTok (verified 28 Nov):** 20,442 followers, 1,819,695 likes, 888 videos. Bio: "Land a remote sales role & close your first deal in less than 49 days w/ Cowboy Closers / DM 'CLOSER' to become a remote closer."

**Instagram:** 124K followers, 494 posts (verified 29 Nov; v2's infludata 129.9K was high). The 0.67% engagement and +265/month figures are still infludata only. Bio link: youtube.connorwestern.com. Every bio and CTA says "DM CLOSER", so the feed reads like a funnel.

**Offers**
- Circle: $4,700 one-time, 118 members.
- Whop: "The Remote Closer Path" and "Get Hired". 43 joined, 0 reviews. Prices didn't render, so the £99/mo figure is unverified.
- connorwestern.com/brand: a founder content and brand offer.

**Proof:** none on the cold pages. (v3: 11 testimonials exist on /post-success, visible only after booking.) His best case study ("20M views and $0 to a $47K month", "12 clients in 72 hours") sits on Dan West's lead magnet, capturing emails for Dan.

**Likely revenue:** 3–8 sales a month at $4,700, or roughly $14–38K a month. This is the economics red team's estimate, unverified. **Get the real baseline first.**

---

## 3. Positioning: amplify, don't rewrite

> v4: the positioning still holds. The pitch frame is "proven ceiling, collapsed floor: more surfaces, and a net."

- **Connor Western, the Cowboy Closer.** A British closer who went bankrupt, burned out, rebuilt himself through sales, and lives it from Bali. Polarising by design; that's his own line.
- **Pillars (his own, from The Western Way):**
  - **Business:** closing, shown in scenes rather than lectures.
  - **Freedom:** the comeback, plus the nervous-system angle he already owns.
  - **Adventure:** the reach engine.
- **Audiences:**
  - **For 90 days, all clipper and paid spend goes to closers (/sales).**
  - Founders (/brand) are served by his LinkedIn, Founder Chat and podcasts.
  - Reason: clip viewers match the closer buyer, while /brand is unproven with cold traffic.
- **Founder Chat stays.** It's his sales tool. We only suggest story-led titles and Instagram Collab posts with guests.
- **Suggest, never require:** swapping the "49 days / quit your job" bio line for a character line. It's his call.

---

## 4. The offer (corrected and reconciled)

| Tier | What's in it | Price / term | NWV guarantees |
|---|---|---|---|
| **Spec clips** | 3 finished clips cut from his archive (never posted) + a 35-moment board | Free, before the call | n/a |
| **Archive Test** | 8–10 vetted editors; 60–80 clips from character beats and essays (no Founder Chats until guests sign releases; no smoking); 2 clips per moment max; day-15 baseline report | **$2,500 / 14 days** = $1,500 creator pool at cost + $1,000 fee | **60 clips on 8+ vetted pages and 150K verified views (≥50% Tier-1), or we keep running free until both are hit.** 24-hour veto on any clip |
| **Shoot Direction** (add-on, now) | Series bible, shot list at 3–4 setups a day, 50–60 hook bank, paid-day scripts, release forms | **$1,500 one-off** | Shot list within 48 hours; free rewrite of anything unshootable |
| **Launch Sprint** | 12–15 editors; 150–200 clips from the shoot, released weekly; CTA lane on; leaderboard; Monday feed to the paid partner; holdout week | **$6,000 / 30 days** = $3,000 pool + $3,000 fee. **$5,000 net after the Pilot credit** | **750K verified views (≥50% Tier-1)** and a feed every Monday, or the run extends free |
| **Always-On** (from month 3) | Rolling feed, podcast clips, Collab invites, monthly cohort read | **$7,500/mo** = $4,000 pool + $3,500 fee; 3-month minimum | 1M verified views a month, or the month extends free |
| **Packaging & Data** (light social) | Monthly calendar, YouTube titles and thumbnails, 30-minute weekly review. Voice and formats untouched | **$1,250/mo**, cancel anytime | Weekly delivery, or that month is free |

**Corrections I made to the final team's numbers**
- **Pilot floor lowered from 250K to 150K views.** The integrator's conservative low case is 0.15M, and a guarantee must sit at or below the low case.
- **Sprint floor lowered from 1M to 750K views.** A $3K pool at $10 base per clip plus $1.00 per 1K views funds at most about 1.5M views across 150 clips: 3,000 − (150 × 10) = 1,500 → 1.5M. At the top rates ($15 base, $1.25 per 1K), 1M views would cost $3,500 and blow the pool. **The pool is hard-capped.** Views beyond it either come at no extra cost (per-clip caps reached) or need a top-up Connor approves.
- **The Pilot pool checks out.** $1,500 − (70 clips × $12) ≈ $660, which funds about 0.6M views at $1.10 per 1K. That matches the 0.3–0.6M base case.

**Pricing mechanics**
- **Pass-through pools.** Creator payouts are billed at cost on a visible ledger: about $10–15 base per approved clip, plus $1.00–1.25 per 1K Tier-1-weighted views, capped per clip. Unused pool rolls forward or is refunded. Only the fee is NWV revenue.
- **Credits.**
  - The $1K Pilot fee is fully credited to the Sprint if signed within 7 days of the day-15 report.
  - $500 off the Sprint if we can publish the Pilot as a case study.
- **Performance kicker** (Sprint and Always-On):
  - $150 per setter-verified showed call above his trailing 8-week average.
  - Paid-tagged calls are excluded.
  - Capped at $2,500 a month.
  - Pauses if the holdout week shows the same lift without NWV.
- **Why a squad, not an open bounty.** At $0.40 per 1K for an unknown face, serious clippers don't show up, and offshore views don't buy. The market rate for creator payouts is about $0.50–1.50 per 1K. We stop quoting price per 1K and compare instead: "60 clips for $2.5K vs. two editors at $3K a month."

**Eli's economics** (assumes delivery costs about 35% of the fee)

| Item | Fee cash | Est. margin |
|---|---|---|
| Pilot | $1,000 | about $650 (deferred if credited) |
| Shoot Direction | $1,500 | about $1,300 |
| Sprint (net of credit) | $2,000 | about $950 + kicker |
| Always-On | $3,500/mo | about $2,300/mo + kicker |
| Packaging | $1,250/mo | about $850/mo |

- The first 6 weeks bring about $2.9K of margin. That's thin on purpose: the land is the goal.
- The upside is Always-On, PR, the paid referral, and the founder referral or white-label deal.
- **Affordability:**
  - Month 1 is $4K, about 11–29% of his estimated revenue.
  - One extra sale ($4,700) covers any tier.
  - If his baseline is under 4 sales a month, stretch the Sprint to 45 days at the same price, and hold Always-On until he's above $30K a month.

---

## 5. Distribution program

**Phase 0 (before the call): three spec clips**

> v4: pick from the top 40 in `research/ig_reels_2026-11-28.csv`. First choices: tobacco-free re-cuts of the CTA story Reels DNkrQ81hTHD (9.0M), DcNkuzcsuAb (3.9M) and DcsgGd4Pp6v (2.2M). Cut tobacco-free versions of any smoking winner. The three below are the v2 picks from YouTube and stay as fallbacks.

1. The 0% balance-transfer bankruptcy (Haycox podcast audio over his b-roll).
2. "Rich people buy certainty" (an essay voice-over on Bali vlog b-roll).
3. A "Ship can wait" character beat.

Show the moment board and ask "which one's most you?" His pick makes the brief his.

**Archive Test (weeks 1–2)**
- It's a hook test, not a revenue test. It passes if one moment clears 20K views and the leading indicators move.
- Launch gate, built by Eli's team: the ManyChat branch is live and proof page v1 is up. **(v3) Also: a Kit opt-in with one lead magnet, CLOSER → opt-in for non-bookers, and the /post-success testimonials moved onto /sales.**
- **(v3) Capture readout:** opt-ins and CLOSER DMs per 1K views, by clipper link. This is the headline of the day-15 report, not raw views.

**Rules that keep clips safe under the 2025–26 originality rules:**
1. Connor posts the canonical cut first. Clippers work from posted footage or unreleased b-roll, with their own hook and voice-over.
2. **Connor never reposts a clipper cut.** Winning clips become Instagram **Collab** posts.
3. Max 2 clips per moment per platform. No watermarks. No page over 30% Connor. Moments retire after 21 days.
4. Default format is an essay voice-over on b-roll, plus a music-free export for paid.

**Content mix**
- 40% character.
- 40% character doing the job: Close It Anyway, call reviews, "Scam or not?".
- 20% proof and story.

The original 70% character mix grows fans who never buy.

**Beyond clipping (still Eli's lane)**
- A podcast guest tour: 8–10 mid-size UK business and sales shows in 60 days.
- One collab with a 200K+ UK lad, finance or nomad creator.
- Instagram Collabs with Founder Chat guests.
- Revive YouTube Shorts with originals.

**Projections (views only)**

| | Low | Base | Stretch |
|---|---|---|---|
| Archive Test (14 days) | 0.15M | 0.3–0.6M | 1.0M |
| Sprint (30 days) | 0.7M | 0.75–1.5M (pool-funded) | 5M (needs a pool top-up) |

---

## 6. One attribution system

- **Keywords: one public keyword per lane.** CLOSER everywhere. BRAND only on his founder posts.
- **Clippers are tracked by vanity links,** e.g. connorwestern.com/c/{clipperID}, because custom keywords get forgotten and Shorts has no DMs. Paid uses ManyChat flows tagged by ad ID.
- **CTA rule:**
  - Job-related clips end with "DM CLOSER to @connorwestern_".
  - Lifestyle clips carry only his handle.
  - His own character posts carry no CTA and end "I pay for this by closing."
- **Fields (Eli's team builds these in week 0):**
  - ManyChat: `src_channel`, `src_detail`, `first_touch_date`, `lane`, `qualified`.
  - Calendly: hidden UTMs plus a required question, "Where did you first see me?"
  - CRM stages: DM → qualified → booked → showed → closed, with cash. The setter logs each stage.
- **Routing:**
  - Qualified closers go to /sales.
  - Founders go to /brand.
  - Everyone else goes to the Whop entry product and Kit, so the roughly 95% who can't pay $4,700 still pay something.
- **Baseline and holdout:**
  - Week 0: pull 90 days of DMs, bookings, shows and sales, then run one instrumented week with no NWV activity.
  - Week 6: the holdout, with no new NWV posts.
  - Cohort reads at day 60 and day 90.
- **What we report:**
  - Leading, weekly: verified views, Tier-1 share, 3-second hold, profile visits, follower change vs. +265, CLOSER DMs, Kit opt-ins, VSL plays by link, booked calls.
  - Lagging: showed calls, sales, cash, cost per booked call and per showed call, blended CAC.

---

## 7. Franchises and the Bali shoot

**Franchise slate**

> v4 (from the Reels pull): the slate now leads with the formats his data proves.
> - **A. The Story Reel (new lead series).** Flex or lifestyle footage, a first-person caption "stuck → learned to sell → freedom", then "DM me CLOSER". Proven at 9.0M, 3.9M and 2.2M. This is the format that sells.
> - **B. Hybrid Life (reach lane).** Training, adventure and routine. Proven at 38.4M and 34.2M (smoking versions) and 8.2M ("Remote closer morning routine"). Clips default to tobacco-free; an IG-only smoking test lane is measured separately.
> - **C. Vice humour without tobacco.** "Vacation darts don't count" did 5.8M with 152K shares. Swap the vice (builder's tea, sausage roll) to keep the joke shareable everywhere.
> - **Retire:** low-effort one-liners ("Shampoo is a scam": 123K views, 666 likes).
> - Student Wins, Scam or not? and Close It Anyway follow as proof and character series.

0. **Student Wins (new).** The proof he already has, moved to the front of the funnel. Each ends "DM CLOSER". No income figures on screen without a results disclaimer.
1. **Close It Anyway** (the lead series).
   - Objections handled on horseback, mid-sparring or wet from a dive.
   - Variants: "Deal or Dive" (close in 90 seconds or jump off the boat) and "Rate this close" stitches.
2. **Scam or not?** He stitches "pyramid" comments and answers with specifics: how commission works, the job board, honest dropout rates. The scam objection becomes reach.
3. **Can a Bali Barista Survive My Sales Floor?** The hero long-form, in 3 episodes. Failure is possible, which is the point.
4. **The Ship Can Wait.** "Bro, you good?" / "Just finishing this call. The ship can wait."
5. **The healthy-smoker reinvention.**
   - One tentpole: **"I quit smoking. I did not quit being a menace."**
   - Then the vice-swap lives on as a running gag: builder's tea with four sugars, a sausage roll on the jet-ski.
   - Tobacco never appears in distributed footage. His old smoking Shorts stay on his own page.

**Shoot brief (realistic for one videographer: 3–4 setups a day)**

Every setup: lav mic, a no-music take, 9:16-safe framing, zero tobacco or vapes, the moustache in hero frames, raw files and logs within 48 hours.

**Must-have, in priority order:**
1. The Barista series (3 episodes, ending on a real or mock call).
2. **Paid-ad day:**
   - 3–4 direct-response scripts with 10 hooks each, shot in 9:16 and 4:5.
   - Three 30–60 second selfie explainers.
   - A 3–8 minute VSL, "What remote closing actually is".
3. Close It Anyway ×10, batched by location: horse, boat, sparring, dive.
4. "Bankrupt to Bali" origin sit-down (45–60 minutes). It feeds PR, the VSL and the proof page.
5. A hook bank of 50–60 cold opens, shot in one session. Examples:
   - "I went bankrupt on a 0% balance transfer."
   - "AI can write the email. It can't close the deal."
   - "Is remote closing a scam? Let's look."
   - "Sales is full of cowboys. I'm the honest one."
   - "Tradies make better closers than MBAs."
6. The "I quit smoking" tentpole plus 6 Ship Can Wait beats.
7. Labelled b-roll: calls on the boat, the villa desk, the job board with screens blurred, gym, horses, scooter.

**Nice-to-have:** a "Sell It in 24 Hours" challenge, Mount Batur at sunrise, Western Way monologues, one founder session.

**Releases:** clip and paid-use releases from everyone on camera. Founder Chat guest releases within 48 hours. NWV clipper terms include a 12-month ad licence and raw-file delivery.

---

## 8. The flywheel: paid, PR and the founder partnership

| Stage | What | Owner |
|---|---|---|
| Reach | Squad clips, native posts, podcast tour, collabs | **Eli/NWV**, Connor |
| Capture | ManyChat CLOSER flow, vanity links, Kit, Whop route | Eli's team builds; Connor's team owns |
| Nurture | Daily newsletter, 5-email welcome sequence, proof page, retargeting | Connor's team; the partner runs retargeting |
| Convert | VSL → Calendly → setter → closer → Circle | Connor's setter and closer |
| Proof | Student wins, testimonials, press | Connor's team collects; **Eli places press** |
| Recycle | **Monday feed:** NWV's top 5 clips by hold and top 5 by attributed bookings, with raw files, ad codes and an "avoid" list | **NWV → paid partner** |

### Paid: a referral, built into the plan

- **Model:** the partner is the scale layer and only spends behind hooks NWV has already proven.
- **Start:** week 9, at $1.5–2K a month of ad spend. 70% goes to Partnership-Ad prospecting, 30% to proof retargeting.
- **Ceiling: about $140 per booked call.** Allowable CAC is $1,567 (a $4,700 sale at 3x return). At a 60% show rate and 15% close rate, $1,567 × 0.60 × 0.15 ≈ $141. Commission comes out of that.
- **Before launch, the partner must check Meta's Employment Special Ad Category.** "Land a remote sales role" plus a job board may fall under it, which restricts targeting.
- **Creative:** sell the skill, not a job. No money visuals, no "quit your 9-5". Use "Cowboy", never "Wolf".
- **What Eli earns:** 15% of the partner's management fee for 12 months, disclosed to Connor. Connor gets the creative feed free, which answers "you don't do paid."
- **Kill rule:** after $3–4K of spend, if cost per booked call is above $140, go retargeting-only. If it's at or below, raise spend 20–30% every fortnight.

### PR: phased, and triggered by proof

Wholesale figures come from Eli's Drive sheets. Ascend's portal may be cheaper; if it is, hold the client price.

| Phase | Trigger | Picks | Wholesale | Client price |
|---|---|---|---|---|
| Podcast tour (earned) | Now | 8–10 UK sales and men's shows | n/a | $250 per recorded booking |
| A. Proof base | Proof page live + one moment over 20K views | Digital Journal, Benzinga, Apple News via Grit Daily | $1,475 | **$1,950 bundle** |
| B. Credibility | Sprint shows lift over baseline | Entrepreneur UK, IBTimes | $3,600 | **$4,950 bundle** |
| C. Headline logos | Day-60/90 cohort shows show or close rates up | Entrepreneur.com + USA Today or Maxim | $4,800–5,300 | $6,700–7,300 |

- **Angles:** "Bankrupt to Bali" and "AI can write the email, it can't close the deal."
- US local TV is on hold.

### Founder partnership (connorwestern.com/brand)

Raise it on the call. Formalise it in weeks 6–8, using his Pilot as the case study.

- **Option A, referral:** Connor gets 15% of the NWV fee (not the pool) for 6 months, plus 10% of the PR client price out of Eli's markup.
- **Option B, white-label "Distribution & Press":** Connor buys at the NWV fee minus 20%, with the pool at cost and PR at wholesale plus 20%. He sets the retail price and keeps the client.
- **Both options:** a 12-month mutual non-solicit.

---

## 9. 90-day roadmap, KPIs and kill criteria

| Week | Phase | Actions |
|---|---|---|
| 0 | Phase 0 | Spec clips and the call. Baseline pull and instrumented week. Eli's team builds ManyChat, vanity links, Calendly fields and proof page v1. Recruit the squad. Shoot brief and releases |
| 1–2 | Archive Test | 60–80 clips. Daily leaderboard. Podcast pitching. Connor restarts YouTube Shorts |
| 3 | Readout | Hook and lift readout. Log shoot footage. Sprint brief. Paid-partner intro, Pixel + CAPI, Employment-category check |
| 4–5 | Sprint | Weekly release packs. Monday feed starts. Proof page v2 |
| 6 | Holdout | No new NWV posts. PR Phase A if 5+ student outcomes are live |
| 7–8 | Sprint | Re-brief the top 10 moments. "Scam or not?" weekly. Proof page v3 |
| 9 | Paid live | Ads behind proven hooks. **Day-60 cohort read** |
| 10–12 | Scale test | Creative refresh. PR Phase B if earned. Pitch the founder referral or white-label |
| 13 | Decide | **Day-90 cohort read.** Scale, pivot or stop |

| KPI | Baseline | Day-90 target |
|---|---|---|
| NWV verified views | 0 | Test 0.3–0.6M; Sprint 0.75–1.5M |
| Moments over 20K views | 0 | 5 or more |
| IG net followers per month | +265 (unverified) | +1–2K |
| CLOSER DMs per week | Week-0 pull | +50% |
| Kit opt-ins per week from social (v3) | ~0: no opt-in on site | Tracked by clipper link; target set after the day-15 capture readout |
| Booked calls per week | Week-0 pull | +25%, with a visible dip in the holdout week |
| Show / close rate | Week-0 pull | ≥60% / ≥15% |
| YouTube long-form median | 264 | 500, with one hero episode at 5K+ |
| Paid cost per booked call | n/a | ≤ $140 |

**Kill criteria**
- **Stop NWV and shift to podcasts and collabs** if either:
  - the Test produces no moment over 20K views and no leading-indicator lift, or
  - after the Sprint, the holdout shows no dip **and** lift-based cost per booked call is above $550.
- **Pivot depending on where it stalls:**
  - Views but no DMs: more Close It Anyway and "Scam or not?", and test the Whop CTA.
  - DMs but no bookings: fix setter capacity and proof before buying more reach.
  - Bookings but no closes: rework the proof page and VSL.
- **Scale** when day-90 cohorts beat the baseline run-rate **and** lift-based cost per showed call is at or under the paid ceiling.

---

## 10. The follow-up call

1. **Opener:** recap his goals (the shoot, paid, the founder lane). "I'm not here to touch your content. I'm here to move it."
2. **Insight (v4):** "Your footage has done 38 million. 41 Reels over a million. Your own page now gives a new Reel about 6 thousand, and your link sends 124K people to YouTube. The ceiling is proven; the floor collapsed. We put your proven moments on more surfaces, and every one points at a net."
3. **Demo:** screen-share the 3 spec clips and the moment board, and let him pick.
4. **Offer:** the Archive Test (starts in 72 hours, pool at cost, fee credited to the Sprint) plus Shoot Direction while the videographer is there. Paid is a warm intro, with our clips as the partner's creative.
5. **Risk reversal:** the clips-and-views guarantee, he owns all the data, a 24-hour veto, no contract beyond 14 days.
6. **Close:** "Which do the clips sell first, CLOSER or BRAND?" Then ask for the archive links and the 90-day baseline export today. Plant the referral: "If this works, your founders will want it, and you should get paid when they do."

**Objections**

| He says | Answer | Proof asset |
|---|---|---|
| "My content's bad?" | "No. Your content clearly travels. The gap is what happens after the view." | His own top posts, pulled from his Popular tab |
| "I did 210M views. Why pay for 150K?" | "You don't need us for raw views. You need views from buyers in tier-1 markets, each one tracked to an opt-in, plus tobacco-free cuts the algorithms will push. The views floor is the safety net, not the product." | Per-clipper tracking sheet, capture readout template |
| "I teach this." | "You teach content. We run a paid, vetted editor network. And you can resell it." | Ledger, white-label sheet |
| "Smoking is my brand." | "It's your reach engine: your top two did 72M. Keep it on your page. Clip pages get a tobacco-free default, plus a separate IG-only smoking lane we measure on its own. TikTok and paid ads stay tobacco-free." | Policy links, lane split |
| "I don't want to look like a clip-farm guru." | "Vetted editors, no CTA on lifestyle clips, no '49 days', no reposting clipper cuts, 24-hour veto." | Brief and kill list |
| "Prove it makes money." | "Nobody honest promises sales from strangers in 14 days. We guarantee clips and views, and earn more only above your baseline." | Wolf/Branca ledgers, kicker formula |
| "Whop's cheaper." | "Run it at cost if you like. Their views are mostly non-Tier-1. Compare 60 clips for $2.5K to two editors at $3K a month." | Cost side-by-side |
| "You don't do paid." | "On purpose. Your ads partner gets our top 5 clips every Monday." | Sample Monday feed |

**Don't say:**
- "nobody's watching", "nobody's walking in", or any YouTube-only number as the headline (v3)
- "flat", "stale", "time sink", or the 0.67% engagement figure
- "kill Founder Chat", "retire the Wolf", or "your bio should…"
- any view number above the base case
- "first sales trainer to run clipping"
- anything about Haycox, deportations, the FTC, or "cowboy means dodgy"
- "we manage social"
- anything critical of Dan West

**Compliance, in one line:** no income claims in clip or ad copy, no tobacco in distributed footage, and the paid partner checks Meta's Employment category.

---

## 11. Open questions

**For Eli**
1. Was the Real Wolf of Wall Street campaign Jordan Belfort's, and can we name him? If so, it's the strongest proof line we have: "we've already run clipping for the most famous sales trainer alive."
2. What are the current Ascend portal prices? They may be below the Drive sheet.
3. Can NWV staff an 8–15 person vetted editor squad at $1.00–1.25 per 1K plus a base fee? This replaces NWV's usual open network for this client.

**For Connor (v3 additions first)**
- Screen-share or export his TikTok Popular tab and IG Reels Insights: top 20 by views, plus the last 20 posts.
- Which is right: 20M views (Dan West) or 210M+ (LinkedIn)? Over what period?
- Kit list size and newsletter open rate.
- Is a Meta or TikTok pixel installed on connorwestern.com?

1. His real 90-day baseline: DMs, booked calls, shows, sales, cash.
2. Which offer should the clips sell first, closers or founders?
3. Current Whop prices.
4. Shoot dates.
5. Who edits his content, and does he have a second shooter?
6. Consent from students for outcome stories and call footage.
7. Founder Chat guest releases.
8. Whether he still uses "Wolf of South East Asia".
9. Is the $97 "Cowboy Closers Academy" on Whop (seller: Matthew Edland) his? It looks like a lookalike.
