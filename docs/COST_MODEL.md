# Cost Model and Unit Economics: Poppin (working name)

Version 0.3 (draft) · Companion to `SRS.md` and `PROJECT_PLAN.md` (task A-4) · Spreadsheet: `cost_model.xlsx`

v0.3 turns the model from a loss into a profit, using only changes that give users more or are opt-in. The spreadsheet has four sheets: `Assumptions` (blue cells are editable), `Usage`, `Model` (monthly P&L at three scales) and `UnitEconomics` (margin per minute and per dollar). All figures are USD per month.

**This is a planning estimate, not a forecast.** Vendor prices marked verified were read from vendor pages on 2026-12-19. Revenue assumptions are guesses informed by how similar apps work and must be tested in a closed beta.

---

## 1. Short answer

| Monthly margin | 10K MAU | 50K MAU | 250K MAU |
|---|---|---|---|
| v0.2 (loss) | -9,548 | -23,551 | -78,565 |
| **v0.3 base case** | **-400** | **+14,535** | **+106,692** |
| v0.3 margin as share of net revenue | -4% | 26% | 38% |
| Pessimistic v0.3 (see section 6) | -4,625 | -6,589 | +1,063 |

- The app **breaks even at about 10K active users and earns about $0.29 per user per month at 50K**, if the base assumptions hold.
- The result depends most on **AI moderation cost** and **how much a small group of big spenders pays**. Both are unproven. The pessimistic case, with both going wrong, is roughly break-even only at 250K users.
- None of the changes charge users more for what they already get. Prices and free allowances stay as decided in v0.2.

---

## 2. How apps like Sugo actually make money

What I could confirm, and what I could not. Most Sugo material comes from reseller and guide websites, not from the company, so treat the figures as indicative.

| Pattern | Evidence |
|---|---|
| **Free to use, paid by a minority through virtual gifts.** Users buy coins, send gifts in live rooms, and the host's share becomes cash. | Sugo works this way ([Lootbar guide](https://www.lootbar.com/blog/en/how-to-earn-money-as-a-sugo-host.html), [App Store listing](https://apps.apple.com/us/app/id1574436604)). Bigo Live "makes the majority of its revenue" from in-app purchases ([AdExchanger](https://www.adexchanger.com/on-tv-and-video/for-livestreaming-app-bigo-live-the-road-to-revenue-is-paved-with-in-app-purchases/)) |
| **Creators receive a share, the platform keeps the rest.** | A Chamet guide says hosts keep 60% of gift value and 70% of party-room ticket fees ([OyeLabs](https://oyelabs.com/chamet-business-model/)). Bigo's rate is 210 beans per US dollar (JOYY reporting via secondary sources). I could not find a verified Sugo payout percentage: guides say it varies by level, activity and agency |
| **Paid private calls with creators.** Chamet monetizes through coin-priced video calls, gifts and subscriptions. | [OyeLabs on Chamet](https://oyelabs.com/chamet-business-model/). I found no verified per-minute call prices |
| **Agencies find, train and manage creators**, which solves content supply cheaply. | Sugo guides describe agency training, targets and payouts ([EnjoyGM guide](https://www.enjoygm.com/blog/sugo/how-to-earn-money-on-sugo)) |
| **A small paying minority.** | One analytics site cites about 1.67M paying users of 38M for Bigo (Q4 2023, low-authority source), about 4%. JOYY reports revenue per paying user in the hundreds of dollars for its group (period and mix unclear) |
| **Subscriptions, filters and ads on the side.** | Azar sells premium through gems. Bigo reports about $113M of ads in Q3 2025 against $368M of live streaming (secondary source) |
| **Big store dependence is a risk.** | One secondary blog says about 76% of Azar's revenue came through Apple and that Apple removed it from the App Store in February 2026. I could not verify this against primary sources, so check before relying on it |

What this means for Poppin:
1. **Money comes from gifts and paid creator interactions, not from charging everyone for time.** Free users are the audience that makes gifting worth it.
2. **Spending is highly concentrated.** A few big spenders matter more than the average user. v0.2 assumed everyone who pays spends about $15 a month. Real apps look more like a ladder of spenders.
3. **Cost control is part of the model.** These apps spend heavily on revenue sharing and content costs, and they run cheap, large audiences.
4. **Store fees and bans matter.** Direct web checkout and several payment channels lower both the fee and the risk.

---

## 3. What changed in v0.3 (and why customers are not hurt)

| # | Change | Customer impact | Category |
|---|---|---|---|
| 1 | **Smarter AI moderation**: an on-device pre-filter, dense frame sampling in the first 30 seconds, sparse sampling after, and less sampling for users with a clean history | None. Same safety, lower bill | Cost |
| 2 | **Audio-first matching**: matches start audio-only and either person can offer a video upgrade, which both must accept | Users gain control, and strangers cannot show video by surprise. Saves Agora and moderation cost on about 30% of minutes. Also a safety gain | Cost |
| 3 | **Pause unseen video**: stop receiving video when a room is in the background, the screen is off or a tile is off-screen | None. Users do not see the difference | Cost |
| 4 | **Vendor deals and a leaner moderation team**: Agora volume discount (7% to 12%), a Stream Enterprise quote at scale, and AI triage so humans review less | None | Cost |
| 5 | **Web checkout with bonus coins** (for example 10% extra): about 15% of coin purchases bypass store fees. Needs a legal check on store rules in each country | Buyers get more coins | Revenue |
| 6 | **Spender tiers**: first-purchase offer, VIP levels and gift effects aimed at the few big spenders (0.3% of users spending $150, 1.2% spending $30, 3% spending $6) | Opt-in. Nothing becomes paid that was free | Revenue |
| 7 | **Paid calls with creators**: creators set a per-minute coin rate (about 60 coins) and keep 50% of the value. This is CRED-12, now a v1 requirement | Opt-in. Creators earn, callers choose | Revenue |
| 8 | **Cosmetics and boosts**: frames, entrance effects, room themes and room boosts bought with coins | Optional and cosmetic | Revenue |

Deliberately **not** done: raising coin rates, shrinking free allowances, adding forced ads, locking safety features, or hiding the free tier.

### Bridge from v0.2 to v0.3 (monthly margin at 50K MAU)

| Step | Margin | Change |
|---|---|---|
| v0.2 starting point | -23,551 | |
| 1 Smarter AI moderation | -15,814 | +7,737 |
| 2 Audio-first matching | -13,323 | +2,491 |
| 3 Pause unseen video | -11,774 | +1,549 |
| 4 Vendor deals, leaner moderation team | -3,164 | +8,610 |
| 5 Web checkout | -2,397 | +767 |
| 6 Spender tiers | +7,220 | +9,617 |
| 7 Paid creator calls | +11,063 | +3,843 |
| 8 Cosmetics and boosts | **+14,535** | +3,472 |

About 54% of the improvement is cost reduction (steps 1 to 4, $20.4K) and about 44% is new opt-in revenue (steps 6 to 8, $16.9K). Web checkout adds the last 2%. The model reproduces the v0.2 result exactly when the v0.3 changes are switched off, as a check.

---

## 4. Unit economics

Margin per unit, after payment fees, creator payouts, Agora and AI moderation (Agora volume discount not applied here). From the `UnitEconomics` sheet.

| Product | Revenue | Costs and payouts | **Margin** |
|---|---|---|---|
| Random match minute, paid with coins (3 coins) | $0.0286 | $0.0138 | **+$0.0148 per minute** |
| Random match minute, audio-only, paid | $0.0286 | $0.0060 | **+$0.0226 per minute** |
| Random match minute, free allowance | $0 | $0.0100 | -$0.0100 per minute |
| Friend call minute beyond allowance (1 coin) | $0.0095 | $0.0053 | +$0.0043 per minute |
| Friend call minute, free | $0 | $0.0040 | -$0.0040 per minute |
| Public room minute watched, free | $0 | $0.0040 | -$0.0040 per minute |
| Creator call minute, caller pays (about 60 coins) | $0.571 | $0.396 | **+$0.176 per minute** |
| One gifted coin sold (70% spent on gifts) | $0.0095 | $0.0048 | +$0.0048 per coin (about 50%) |
| One dollar of cosmetics | $1.00 | $0.13 | +$0.87 |

Reading it:
- **Paid matching pays for itself.** Each paid minute covers about 1.5 free minutes of matching.
- **Free minutes are an acquisition cost, not a loss to remove.** A free user costs $0.004 to $0.01 per minute and feeds the audience that gifts and creator calls depend on. The cost is capped by the daily allowances.
- **Gifts, creator calls and cosmetics carry the profit.** Together they are about 63% of gross revenue per user.
- Creator payouts are the largest cost on gifts, because creators receive 50% of face value. The bonus coin packs lower the margin further, so keep bonuses modest on large packs.

Gross revenue mix at base: gifts 47%, premium 16%, creator calls 14%, call minutes 13%, cosmetics 4%. Fees and creator payouts are then taken out.

---

## 5. Results by scale (base case)

| | 10K MAU | 50K MAU | 250K MAU |
|---|---|---|---|
| Agora (after discount) | 3,400 | 16,453 | 80,439 |
| Stream Chat | 399 | 3,199 | 9,999 |
| AI moderation | 1,254 | 6,271 | 31,357 |
| Firebase, SMS, other | 518 | 1,396 | 5,789 |
| Human moderation | 6,000 | 14,000 | 45,000 |
| **Total cost** | **11,571** | **41,320** | **172,584** |
| Gifts | 9,900 | 49,500 | 247,500 |
| Creator calls | 2,571 | 12,857 | 64,286 |
| Call minutes | 2,525 | 12,627 | 63,134 |
| Premium | 2,997 | 14,985 | 74,925 |
| Cosmetics | 800 | 4,000 | 20,000 |
| Less payment fees, creator payouts, payout fees | -7,623 | -38,114 | -190,568 |
| **Net revenue** | **11,171** | **55,855** | **279,276** |
| **Monthly margin** | **-400** | **+14,535** | **+106,692** |
| Cost per user | 1.16 | 0.83 | 0.69 |
| Net revenue per user | 1.12 | 1.12 | 1.12 |

---

## 6. Stress tests (monthly margin)

| Scenario | 10K MAU | 50K MAU | 250K MAU |
|---|---|---|---|
| Base v0.3 (moderation $0.006 per minute) | -400 | +14,535 | +106,692 |
| Moderation $0.012 | -1,655 | +8,264 | +75,336 |
| Moderation $0.02 | -3,327 | -98 | +33,527 |
| Moderation $0.05 (vendor list price) | -9,598 | -31,455 | -123,257 |
| Big and regular spenders halved | -2,398 | +4,549 | +56,761 |
| All gift spenders halved | -2,842 | +2,330 | +45,665 |
| No paid creator calls | -1,168 | +10,692 | +87,457 |
| No web checkout, 30% store fee | -3,504 | -982 | +29,107 |
| Only 15% buy minutes (buy-through) | -1,167 | +10,684 | +87,369 |
| No audio-first matching | -885 | +12,140 | +94,813 |
| **Pessimistic**: moderation $0.012, gifts halved, creator calls halved, no web checkout | -4,625 | -6,589 | +1,063 |
| **Optimistic**: moderation $0.003, 30% web checkout, 4% premium | +1,360 | +23,338 | +150,708 |

The model is robust to most single misses, but two things break it:
1. **AI moderation above about $0.02 per minute.** At vendor list prices ($0.05 to $0.13) the app loses money at every scale. Moderation quotes are the first thing to secure.
2. **Weak spender revenue plus expensive moderation together.**

---

## 7. Key assumptions

| Item | Value | Status |
|---|---|---|
| Agora video HD | $3.99 per 1,000 participant-minutes | Verified ([Agora pricing](https://docs.agora.io/en/video-calling/overview/pricing)) |
| Agora volume discount | 7% / 10% / 12% | Tiers of 5% to 10% found on Agora pages. Higher figures need negotiation |
| Agora audio | $0.99 per 1,000 minutes | From memory, verify |
| Stream Chat | $399 for 10K MAU, $0.09 per extra MAU, Enterprise lower | Verified list ([Stream pricing](https://getstream.io/pricing/)) |
| AI moderation | $0.006 per video minute | **Assumption**, depends on the tiered sampling design. Vendor lists: [Hive](https://thehive.ai/pricing), [Sightengine](https://sightengine.com/pricing) |
| Spender tiers | 0.3% at $150, 1.2% at $30, 3% at $6 per month | Assumption (industry pattern, not verified for Poppin) |
| Creator calls | 1.5% of users, 30 min a month, 60 coins a minute | Assumption |
| Buy-through (over the allowance) | 30% | Assumption |
| Web checkout | 15% of coin purchases, 3% fee | Assumption, legal check needed |
| Store fee | 15% | Assumption |
| Creator payout | $0.005 per coin (50% of face value) | Decided |
| Human moderation | $6K / $14K / $45K | Placeholder |
| Firestore, storage, SMS | See spreadsheet | From memory, verify |

## 8. What to do next

1. **Moderation quotes with a tiered-sampling design** (task A-3). This is the single biggest swing factor.
2. **Run the closed beta (about 200 users) as a pricing test.** Measure buy-through, share of spenders, creator call usage and minutes per user, then update the blue cells.
3. **Recruit creators early** and consider an agency program, as Sugo and Chamet do. Without creators, gifts and paid calls do not start.
4. **Legal check** on web checkout, virtual gift cash-out and creator payouts in the four launch countries.
5. **Ask Agora** for a committed-use discount and a price for audience delivery in large rooms.
6. **Do not rely on one store.** Plan Android, web checkout and a second payment route.
7. **Re-run this model** after quotes and after the beta.

## 9. Limits of this model

- Excluded: salaries other than moderation, legal costs, marketing and user acquisition (a large real cost), developer fees, taxes, support, refunds and chargebacks, Stripe Connect account fees, and agency commissions if agencies are used.
- Usage, spending and conversion are guesses. Early cohorts spend less.
- Unspent coins are not counted as revenue. Free-to-paid effects on churn are not modeled.
- The Sugo payout percentage was not verified.

---

Sources: [Agora video pricing](https://docs.agora.io/en/video-calling/overview/pricing), [Stream pricing](https://getstream.io/pricing/), [Firebase pricing](https://firebase.google.com/pricing), [Hive](https://thehive.ai/pricing), [Sightengine](https://sightengine.com/pricing), [Sugo guide (Lootbar)](https://www.lootbar.com/blog/en/how-to-earn-money-as-a-sugo-host.html), [Sugo guide (EnjoyGM)](https://www.enjoygm.com/blog/sugo/how-to-earn-money-on-sugo), [Sugo App Store listing](https://apps.apple.com/us/app/id1574436604), [Chamet business model (OyeLabs)](https://oyelabs.com/chamet-business-model/), [Azar App Store listing](https://apps.apple.com/az/app/azar-video-chat/id972558973), [Bigo Live (AdExchanger)](https://www.adexchanger.com/on-tv-and-video/for-livestreaming-app-bigo-live-the-road-to-revenue-is-paved-with-in-app-purchases/), [JOYY Q2 2025 results](https://www.nasdaq.com/press-release/joyy-reports-second-quarter-2025-unaudited-financial-results-2025-08-26)
