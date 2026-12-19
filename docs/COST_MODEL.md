# Cost Model: Poppin (working name)

Version 0.1 (draft) · Companion to `SRS.md` and `PROJECT_PLAN.md` (task A-4) · Spreadsheet: `cost_model.xlsx`

The spreadsheet holds every assumption in blue on the `Assumptions` sheet. Change a value and the `Model` sheet recalculates. All figures are USD per month.

**This is a planning estimate, not a forecast.** Vendor prices marked "verified" were read from vendor pages on 2026-12-19. Everything else is an assumption and needs a vendor quote or real usage data.

---

## 1. Headline result

With the current product decisions and the assumptions below, **the app loses money at every scale tested**. Two cost lines drive it: Agora video minutes and AI moderation. Chat, Firebase and SMS are small.

| | Launch (10K MAU) | Growth (50K MAU) | Scale (250K MAU) |
|---|---|---|---|
| Agora video | 4,489 | 22,444 | 112,219 |
| Stream Chat | 399 | 3,999 | 21,999 |
| AI moderation | 5,850 | 29,250 | 146,250 |
| Firebase, SMS, other | 517 | 1,396 | 5,790 |
| Human moderation (input) | 9,000 | 20,000 | 60,000 |
| **Total cost** | **20,256** | **77,089** | **346,257** |
| Net revenue (after store fees and creator payouts) | 5,505 | 27,527 | 137,636 |
| **Monthly margin** | **-14,750** | **-49,562** | **-208,621** |
| Cost per MAU | 2.03 | 1.54 | 1.39 |
| Net revenue per MAU | 0.55 | 0.55 | 0.55 |

Agora plus moderation alone costs about **$1.03 per MAU**, against about **$0.55 net revenue per MAU**. Losses grow with users, so growth alone does not fix this.

Human moderation figures are placeholders for a small in-house team plus an after-hours vendor. Replace them with real quotes.

---

## 2. Key assumptions

Usage per daily active user (DAU), per day: 6 minutes of random matching, 4 minutes of private calls, 5 minutes in public rooms or live streams. DAU is 25% of MAU. Agora bills **per participant**, so a 10-minute 1:1 call is 20 billed minutes.

| Item | Value | Status |
|---|---|---|
| Agora video HD | $3.99 per 1,000 participant-minutes | Verified ([Agora pricing](https://docs.agora.io/en/video-calling/overview/pricing)) |
| Agora free 10,000 minutes | Not counted | Sources conflict, treated as zero |
| Stream Chat Start plan | $399 per month for 10K MAU, $0.09 per extra MAU | Verified ([Stream pricing](https://getstream.io/pricing/)). Enterprise quote likely at scale |
| AI moderation | $0.012 per moderated minute | **Assumption.** Found quotes of about $0.05 to $0.13 per video minute ([Hive](https://thehive.ai/pricing), [Sightengine](https://sightengine.com/pricing)). $0.012 assumes frame sampling about every 10 seconds |
| Cloud Functions | 2M free invocations, then $0.40 per million | Verified ([Firebase pricing](https://firebase.google.com/pricing)) |
| Firestore, storage, SMS prices | See spreadsheet | From memory or assumed, verify |
| Premium | 3% of MAU at $9.99 | Assumption |
| Coin buyers | 4% of MAU spending $15 per month | Assumption |
| Store fee | 15% | Assumption (30% is the downside case) |
| Creator share | 50% of gift face value | Decided |

---

## 3. What this tells us

1. **AI moderation can cost more than the video itself.** At $0.012 per minute it already exceeds Agora. At vendor list prices of $0.05 to $0.13 per minute it would be 4 to 11 times larger, and the app could not be run. Frame sampling, an on-device pre-filter, and a negotiated rate are required, not optional.
2. **Random matching is the expensive feature.** It is the only part that is both fully billed (two participants) and fully moderated. Free users can use it up to 20 matches per day.
3. **Worst-case free user.** One free user who uses all 20 matches at 4 minutes each costs about **$38 per month** (Agora plus moderation) and earns nothing. A cap on matches alone does not bound cost, so a daily **minutes** cap is needed too.
4. **Lowering video resolution may not save money.** Agora's HD tier covers everything up to 1280x720, so a 480p default (NFR-C2) probably costs the same. Confirm with Agora before relying on it.
5. **Revenue per user is low.** Monetization assumptions of 3% premium and 4% coin buyers give about $0.55 net per MAU. Real conversion data will matter more than any cost optimization.
6. **Chat, Firebase and SMS are not the problem.** Together they are under 10% of cost at launch.
7. **Agora volume discounts** (5% to 10% in the tiers found) and enterprise terms improve things at scale, but nowhere near enough alone. Not included in the model.

---

## 4. What would make it work

Monthly margin when the levers are applied cumulatively. These are scenarios, not forecasts.

| Scenario | 10K MAU | 50K MAU | 250K MAU |
|---|---|---|---|
| Current assumptions | -14,750 | -49,562 | -208,621 |
| A. Moderation at $0.003 per minute (sample about 1 frame per 30 s, on-device pre-filter, negotiated rate) | -10,363 | -27,624 | -98,933 |
| B. A plus random-match time reduced from 6 to 4 minutes per DAU (stricter free minutes cap) | -9,314 | -22,382 | -72,721 |
| C. A plus stronger monetization (5% premium, 6% coin buyers, $20 spend) | -5,706 | -4,343 | +17,474 |
| D. B plus stronger monetization | -4,658 | +900 | +43,687 |
| Store fee 30% instead of 15% (current assumptions) | -16,100 | -56,310 | -242,360 |
| Moderation at $0.05 per minute (current assumptions) | -33,275 | -142,187 | -671,746 |

At launch scale the app loses money in every scenario, mainly because the human moderation team and Stream's base plan are fixed costs. Expect to fund the product for a period. Break-even needs **both** much cheaper moderation and better monetization than assumed.

---

## 5. Recommendations

1. **Get real moderation quotes first** (task A-3). This single number decides whether the model works. Ask for per-frame pricing, volume tiers, and whether video-level pricing can be avoided.
2. **Design moderation to be cheap:** sample frames rather than stream video, run an on-device pre-filter, and moderate the first minute of every match more heavily than later minutes. Add this to the architecture spike (B-16d).
3. **Add a daily minutes cap for free users** alongside the 20-match cap, for example 60 minutes per day of random matching. Premium stays unlimited, with a fair-use ceiling.
4. **Review the free tier size.** If cost per free user is high, make matching a smaller part of the free experience and push premium harder, or put random matching behind a lower-priced entry plan.
5. **Revisit monetization assumptions** with the first beta. Test price points, a weekly plan, and gift prices. Coin ARPPU is the biggest revenue lever.
6. **Negotiate with Agora** (committed-use discount) and with Stream (Enterprise quote) before launch. Verify whether lower resolution reduces price.
7. **Launch small.** Keep the first release to a closed beta (about 200 users) and a feature flag on matching so spend is capped while real usage replaces these assumptions.
8. **Set budget alerts** from day one on Agora, Stream, the moderation vendor and Firebase (task D-8).
9. **Re-run this model** after the vendor quotes and again after the beta. Update `cost_model.xlsx` and this document together.

---

## 6. Limits of this model

- Not included: salaries other than moderation, legal costs, marketing, app store developer fees, taxes, customer support, refunds and chargebacks, Stripe Connect monthly account fees, audio-only discounts (all minutes are priced as video), and Agora volume discounts.
- Usage per user is guessed and will vary widely. Heavy-use users dominate cost.
- Revenue assumes a mature funnel. Early cohorts convert lower.
- Coin purchases that are not spent are treated as the platform's balance and not recognized as extra revenue.

---

Sources: [Agora video pricing](https://docs.agora.io/en/video-calling/overview/pricing), [Agora free minutes FAQ](https://docs.agora.io/en/api-reference/faq/account/billing_free), [Stream pricing](https://getstream.io/pricing/), [Firebase pricing](https://firebase.google.com/pricing), [Hive pricing](https://thehive.ai/pricing), [Sightengine pricing](https://sightengine.com/pricing)
