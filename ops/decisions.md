# Decision log

What was decided and why, so settled strategy is not relitigated. Newest at the top. Seeded from the gtm-builder Run 2 (2026-10-19). "Founder" means the founder fixed it in the second briefing; "Run 2" means the go-to-market analysis settled it from evidence or compliance; OPEN means a recommendation waits for the founder.

---

## 2026-12-18 Pricing: the VSL's prices are decided, and they are the ones that stay (DECIDED, founder)
Done For You (the Review Engine), the one plan: $149 a month for each location on Google, or $1,490 for the year paid up front (10 months' price for 12). The one-time $297 setup fee is waived for everyone who signs up on the page. The one-time option to see the work first, the Google Profile Jumpstart: $197 once, two weeks on the Google Business Profile (replies to past reviews that never got one, a review request to past customers), sold on the call. No long contract: the plan renews each month until it is cancelled, online or by email, and the service runs to the end of the month paid for. Three or more locations book a 15-minute call. Engine software (a run-it-yourself plan) is dropped. The old pricing page (Starter $197 plus $299 setup, Growth $297 plus $499, Pro, the 15-Day Free Trial) and Run 2's recommended $197 plus $299 setup are retired.

The founder states these prices in the VSL ("What does it cost?", 7:39 to 8:35), and asked for a rule that they are the ones that stay. They win over every other price in this brain, its sources included, and in the go-to-market build. A new price needs the founder's word first, then the amendment procedure, here and in the landing page (`CLAUDE.md`, the checkout's `PRICING`) and the go-to-market build (`CLAUDE.md`, the pricing model, README item 8) together.

**What this does not change:** the 7-day process guarantee stays PLANNED (its remedy, the setup fee back, no longer fits a waived fee); the add-on prices (GBP Tune-Up, GBP Upkeep, website, AI voice receptionist) stay PLANNED; Local Authority, for three or more locations, is quoted on a call. The claim rules hold: say "no long contract", never "month to month"; the setup fee is "waived", never "free".
**Downstream:** the landing page and the Meta ads pages (both FAQs now answer "What does it cost?" with these prices; the checkout charges only them and never charges the setup fee online; owner: founder, done 2026-12-18); the go-to-market build and its walkthrough (rebuilt; done 2026-12-18); Stripe (the prices with the checkout's lookup keys must be these amounts, or the checkout leaves them out; owner: founder); any page still showing the old Starter/Growth/Pro prices (owner: founder).

## 2026-10 Channels for the first 90 days (DECIDED, Run 2)
Meta ads (primary), Google Search ads (secondary), and nurture plus retargeting (the middle of the funnel). Cold email, LinkedIn outreach, and LinkedIn Ads are out.

The skill's default channels do not reach an owner-led home-service shop. Owners are mostly not searching for review help, the request is a picture, and a feed is where a picture works. Search captures the owners who are searching and teaches the buyer's words.

**What this does not change:** marketplaces, SEO ranking pages, and partnerships stay on the "later" list; they are not banned.
**Downstream:** `reference/marketing-campaigns.md`, `rules/writing-rules.md` channel discipline.

## 2026-10 Split the GBP manager; drop geotagging; reframe autoposting and the auto-FAQ (DECIDED, Run 2)
The one-time optimization becomes the GBP Tune-Up (order bump). The recurring posting becomes GBP Upkeep, sold as staying current. Geotagging is removed from every asset. The auto-FAQ becomes answers on service pages inside the website.

Evidence sits in the one-time work (primary category, predefined services, completeness). A controlled test found no ranking movement from weekly posts; Google strips location data from uploaded photos; FAQ rich results are limited to government and health sites since 2023-08-08; Business Profile Q&A was removed (API closed 2025-11-03).

**What this does not change:** posting is still sold, as activity. The Review Engine is untouched.
**Downstream:** live page "Google Search Boost" rename (founder); `rules/feature-status.md`.

## 2026-10 The personalized request is the picture, not the claim (DECIDED, Run 2)
Show it in the VSL and ads as what the customer receives. Claim no lift until Rempo's own comparison inside consenting accounts produces one.

No study of personalized images in review requests is on file; survey research shows modest, inconsistent lifts; buyers do not ask for it.

**What this does not change:** it stays a core feature and the strongest creative asset.
**Downstream:** `ops/copy-bank.md` hooks; the request-style test in `reference/experiment-90-day.md`.

## 2026-10 Lead with done for you; core claim set (DECIDED, Run 2)
"Rempo runs your Google reviews for you. Every job asked, every review answered." Done for you is the lead; every job asked, every review answered is its proof; the frictionless purchase is the motion; compliance is a reason to believe; ranking is never a lead.

Done-for-you implementation is the Phase 1 hero (demand 9.4, competitiveness 7.1). Buyers read recency and replies: 74% look for reviews from the last three months, 80% prefer a business that replies to all reviews, 50% are put off by templated replies (BrightLocal 2026).

**What this does not change:** status flags. "Done for you" stays conditional on the software connection.
**Downstream:** `reference/positioning.md`, `ops/copy-bank.md`.

## 2026-10 Claim the process, never a result (DECIDED, standing)
Rempo promises what it controls: asking every customer, following up, replying to every review, reporting. Never review counts, ratings, rankings, calls, or jobs.

Google's review policy, its April 2026 clauses (no staff quotas, no soliciting content naming staff, no supplied wording), and the FTC Consumer Review Rule, with warning letters from 2025-12-22 that reach vendors acting for a business.

**What this does not change:** client numbers are still reported, against a baseline.
**Downstream:** `rules/do-not-say.md`, `reference/review-compliance.md`.

## 2026-10 Self-serve purchase with two sales bumpers (DECIDED, founder)
A VSL at the front, FAQs, a purchase flow, and calls to action: buy (primary), book a 15-minute call, and take the scorecard (opt-in, then nurture). Three or more locations route to a call inside the same funnel.

The founder's preferred path: "Ad, Landing page, Subscribe, Book onboarding, Setup & Activation". The bumpers catch buyers who need a person or are not ready, without a second lane.

**What this does not change:** the funnel is specified, not built (founder, F6).
**Downstream:** `reference/customer-journey.md`, `reference/vsl-funnel-engine.md`.

## 2026-10 One ICP, one funnel, one message (DECIDED, founder plus Run 2)
Owner-led home-service shops in repair and maintenance trades, HVAC and plumbing first, one or two locations, already running jobs in job software. Two maturity stages share the funnel and the message.

The founder fixed one ICP. Run 2 chose it: jobs close daily, the owner decides alone, the website upsell only applies to home services, and the founder's own note makes a CRM a requirement ("They must have existing CRM where they collect client's data").

**What this does not change:** electrical, garage door, and appliance repair follow once proof exists, with the same message.
**Downstream:** `reference/icp-personas.md`, checkout qualifier.

## 2026-10 Service in front, product behind, one funnel (DECIDED, founder)
Rempo is a service-dominated hybrid. The done-for-you service is the front-end offer; product add-ons are sold later to service clients only, never lead an ad, and leave "Hold" only under the release rule (asked for by two clients unprompted, visible in their data, delivered done-for-you, a support playbook with a time cap, priced as an add-on).

The service is what the evidence supports, what competitors leave open, and what can be sold now at a price that pays for advertising. The founder wants to limit support load.

**What this does not change:** the AI voice receptionist is the first add-on, offered when call data shows missed calls.
**Downstream:** `reference/offer-architecture.md`, `rules/feature-status.md` HELD items.

## 2026-10 Recommended offer and pricing (CLOSED 2026-12-18: the founder decided the VSL's prices, above; the add-on prices stay recommendations)
Recommendation: one plan card, the Review Engine at $197 per location per month plus $299 setup; GBP Tune-Up $197 order bump; GBP Upkeep $97/month one-click upsell; website $1,497 plus $49/month on a call; AI voice receptionist $97/month; annual $1,970 per location at month 3; three or more locations quoted on a call; "24/7 Support" removed.

Per location scored 8.9 of 10 as the value metric. $97 to $149 rejected for the done-for-you offer: payback at a $350 CAC is 3.6 months at $97 against 1.8 at $197.

**What this does not change:** until DECIDED, the live page's prices are the only prices a buyer may be shown.
**Downstream once DECIDED:** the live pricing page, every buy button, `rules/feature-status.md`.

## 2026-10 Paid start with a 7-day process guarantee, replacing the free trial (paid start DECIDED 2026-12-18 with the prices, above; the guarantee OPEN, awaiting the founder and counsel)
Recommendation: "First requests out within 7 days of your software connection, or your setup fee back. Month to month." The trial returns only if checkout conversion is the measured bottleneck.

A trial means setup labor before payment, a "free" claim that needs the fee beside it (16 CFR Part 251), and texting registration that can use half the trial.

**What this does not change:** the live trial stays live until the page changes, with the fee disclosed.
**Downstream once DECIDED:** offer line in `ops/copy-bank.md`, checkout, FAQ.

## 2026-10 The hire and the $15,000 split (OPEN, awaiting the founder)
Recommendation: media buyer plus research strategist at $900/month, not the creative agency at $2,400/month. Meta $6,000, Search $2,400, people $2,700, creative $1,800, tools $600, reserve $1,500. Gates at days 30, 60, 90.

**What this does not change:** the channel decision above.
**Downstream once DECIDED:** `reference/experiment-90-day.md`, the first snapshot.

---

## Downstream debt (live surfaces carrying claims the brain forbids)
- Live pricing page: "24/7 Support"; "Start Free" beside a setup fee; "Google Search Boost"; HELD product items listed under Growth and Pro. Owner: founder. Opened 2026-10-19.

## Open, owned elsewhere
- **Geography.** Default United States, English. Owner: founder.
- **Which job software connects at launch,** and the fallback for shops without one. Owner: product (`reference/product-requirements.md`, item 1).
- **Guarantee terms and consent wording for texts.** Owner: counsel.
- **Approval mode or automatic posting for replies.** Owner: product.
- **Support hours.** Owner: founder.
- **Fair-use limit per location.** Owner: founder.
- **Cost to serve per account and gross margin.** Owner: founder, from the time log.
- **Founder's weekly call capacity, month-2 retention floor, self-serve share floor.** Set before day 1 of the experiment. Owner: founder.
- **Founding cohort terms** (founding price or waived setup). Owner: founder.
- **The second ratings block in the founder's matrices** (headed "Ali", no service names). Refill with names before the next review. Owner: founder.
