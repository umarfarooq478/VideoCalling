# Cost Model: Poppin (working name)

Version 0.2 (draft) · Companion to `SRS.md` and `PROJECT_PLAN.md` (task A-4) · Spreadsheet: `cost_model.xlsx`

v0.2 replaces the flat daily match limit of v0.1 with a **credit-based calling system**: free daily minute allowances, then coins per minute. The spreadsheet holds every assumption in blue on the `Assumptions` sheet. Change a value and the `Usage` and `Model` sheets recalculate. All figures are USD per month.

**This is a planning estimate, not a forecast.** Prices marked verified were read from vendor pages on 2026-12-19. Everything else is an assumption.

---

## 1. Short answer

- Your idea (coins pay for minutes, $1 = 100 coins, 2 coins per minute) is the right base. The problem is that **2 coins per minute only covers its cost if AI moderation costs under about $0.013 per minute**. At 3 coins it covers up to about $0.020. I recommend **3 coins per minute for random matching** and cheaper rates for the rest.
- Charging for minutes cut the loss at 50K users from about $49.6K a month (v0.1) to about **$23.6K** (v0.2), using the same unverified moderation cost. It does not reach break-even by itself.
- **Break-even needs three things together:** moderation at about $0.003 to $0.006 per minute, at least half of the people who hit their free limit buying coins, and somewhat stronger gift and premium sales than assumed.

---

## 2. The recommended credit design

The idea: **free where it is cheap and good for growth, paid where it is expensive and risky.** Friend calls and watching cost little and make the network grow. Talking to strangers costs the most, because it needs AI moderation on every minute, so it is the thing to charge for.

| Activity | Free users | Premium users | After the free allowance |
|---|---|---|---|
| Random matching (strangers, AI-moderated) | 5 min per day | 30 min per day | Free: 3 coins per min. Premium: 2 coins per min |
| Private friend calls (1:1 and group) | 60 min per day | 180 min per day | 1 coin per min |
| Public rooms and live streams (watching or on stage) | 60 min per day | 120 min per day | 1 coin per min |
| Gifts | Coins | Coins | Unchanged: 1 coin gifted = 1 diamond, creators cash out at $0.005 per diamond |

Rules that make it work:

1. **Billing per participant minute.** Agora charges per participant, so each person pays for their own time. A random match costs both people coins, not one.
2. **Metering by token.** Agora tokens last 60 seconds. The server renews a token only after deducting that minute's coins. If the balance is empty the token is not renewed, the call ends, and the user sees a top-up prompt. This cannot be bypassed from the phone.
3. **Free skips.** The first 10 seconds of a match are free so users can skip. Video stays blurred until the first AI-moderation check passes (also a safety gain).
4. **Refunds.** Minutes lost to a platform fault or a failed connection are refunded automatically.
5. **Premium is capped, not unlimited.** v0.1 gave premium unlimited matches. That loses money on heavy users, who would cost about $19 a month against $8.50 of net subscription revenue. Premium now buys a bigger allowance, a cheaper rate, and the gender filter.
6. **Gender filter** is included in premium. Free users could pay an extra coin per minute (not modeled).
7. **Bonus coin packs.** Larger packs give more coins per dollar (about 100 on the smallest pack, 140 on the largest). The model uses a blended 105 coins per dollar, which slightly lowers revenue per coin.
8. **Coins are not refunded for cash.** Premium and coin sales follow store rules; spent coins are non-refundable except under rule 4.

Later options (not modeled): paid private calls with creators at a creator-set rate with a platform share, daily streak bonuses, and earning free minutes by receiving gifts.

---

## 3. Results

Base case: recommended design, AI moderation at $0.012 per minute (unverified), 30% of people over their free allowance buy coins.

| | 10K MAU | 50K MAU | 250K MAU |
|---|---|---|---|
| Agora video | 4,081 | 20,407 | 102,033 |
| Stream Chat | 399 | 3,999 | 21,999 |
| AI moderation | 3,095 | 15,473 | 77,366 |
| Firebase, SMS, other | 518 | 1,396 | 5,789 |
| Human moderation (input) | 9,000 | 20,000 | 60,000 |
| **Total cost** | **17,093** | **61,275** | **267,188** |
| Coins bought for call minutes | 2,525 | 12,627 | 63,134 |
| Coins bought for gifts | 6,000 | 30,000 | 150,000 |
| Premium subscriptions | 2,997 | 14,985 | 74,925 |
| Less store fees, creator payouts, payout fees | -3,977 | -19,887 | -99,436 |
| **Net revenue** | **7,545** | **37,725** | **188,623** |
| **Monthly margin** | **-9,548** | **-23,551** | **-78,565** |

Compare with v0.1 (flat limits, no paid minutes): -14,750, -49,562 and -208,621. The design change is worth about $26K a month at 50K users, because paid minutes now cover part of their own cost and premium no longer includes unlimited matching.

Unit economics for one minute of random matching at 3 coins:

| | Per minute |
|---|---|
| Revenue after 15% store fee | $0.0243 |
| Agora plus moderation at $0.012 | $0.0160 |
| **Margin** | **$0.0083** |
| Break-even moderation cost | $0.0203 |

The same minute at your suggested 2 coins: revenue $0.0162, break-even moderation only $0.0122, which leaves almost no room.

---

## 4. Sensitivity (monthly margin)

| Scenario | 10K MAU | 50K MAU | 250K MAU |
|---|---|---|---|
| Base: recommended design, moderation $0.012 | -9,548 | -23,551 | -78,565 |
| Same, but 2 coins per min (your original rate) | -10,266 | -27,144 | -96,529 |
| Moderation $0.006 | -8,001 | -15,814 | -39,882 |
| Moderation $0.003 | -7,227 | -11,946 | -20,540 |
| Moderation $0.003 and 50% buy through | -6,210 | -6,859 | +4,895 |
| Moderation $0.006 and 50% buy through | -7,161 | -11,615 | -18,885 |
| Moderation $0.003, 50% buy through, stronger sales (5% premium, 6% gift buyers, $20 spend) | -1,660 | +15,887 | +118,625 |
| Same, with 30% store fees | -4,841 | -16 | +39,110 |
| Moderation $0.05 (low end of vendor list prices) | -19,348 | -72,549 | -323,558 |

Reading the table:
- **Moderation cost is the biggest swing.** At list prices of $0.05 or more the app cannot be run with this design. A negotiated or sampled rate is a precondition.
- **The share of people who buy minutes** (the "buy through" rate) is the next biggest lever and the least known. It must be measured in the beta.
- The fixed costs (human moderation, Stream's base plan) mean **10K users does not break even in any scenario**. Plan to fund the first months.
- **Worst-case free user:** someone who uses every free allowance every day costs about $17 a month (Agora plus moderation) and brings in nothing, before their gift or premium spend. Hitting all three caps every day is rare. Cost bounds are now fixed per user, which they were not in v0.1.

---

## 5. Key assumptions

| Item | Value | Status |
|---|---|---|
| Agora video HD | $3.99 per 1,000 participant-minutes | Verified ([Agora pricing](https://docs.agora.io/en/video-calling/overview/pricing)). Free 10,000 minutes not counted because sources conflict |
| Stream Chat | $399 per month for 10K MAU, $0.09 per extra MAU | Verified ([Stream pricing](https://getstream.io/pricing/)). Enterprise quote likely at scale |
| AI moderation | $0.012 per moderated minute | **Assumption.** Quotes found are $0.05 to $0.13 per video minute ([Hive](https://thehive.ai/pricing), [Sightengine](https://sightengine.com/pricing)). $0.012 needs frame sampling about every 10 seconds |
| Cloud Functions | $0.40 per million after 2M free | Verified ([Firebase pricing](https://firebase.google.com/pricing)) |
| Firestore, storage, SMS prices | See spreadsheet | From memory, verify |
| Usage per active user per day | Matching: 20% use 8 min, 10% use 40 min. Friend calls: 30% use 6, 10% use 30. Public: 25% use 8, 10% use 40 | Assumption |
| Active users | 25% of MAU. 5% of them are premium | Assumption |
| Buy-through | 30% of demand above the free allowance is bought, the rest stops | Assumption, unknown |
| Premium | 3% of MAU at $9.99 | Assumption |
| Gift buyers | 4% of MAU at $15 per month | Assumption |
| Store fee | 15% | Assumption |
| Coins per dollar | 105 blended | Assumption |

## 6. Recommendations

1. **Adopt the credit design in section 2** and add it to the SRS (done in SRS v0.3).
2. **Use 3 coins per minute for random matching**, not 2, unless the moderation vendor quotes below about $0.01 per minute.
3. **Get moderation quotes first.** Ask for per-frame pricing and a tiered scheme: dense sampling for the first 30 seconds, then about one frame per 30 seconds, plus extra checks when a user is reported.
4. **Measure buy-through in the closed beta** with a 5 to 10 minute free allowance, and tune the free allowance, the rates and the coin packs from real data.
5. **Check the Agora bill drivers.** Watching public rooms is billed like a video call. Ask Agora about cheaper audience delivery for large rooms, and whether lowering resolution lowers the price (HD covers up to 720p, so probably not).
6. **Size human moderation to volume**, not a fixed team, and outsource the after-hours part.
7. **Keep matching behind a feature flag** until the margin per minute is confirmed with real vendor prices.
8. **Re-run this model** after vendor quotes and after the beta.

## 7. Limits of this model

- Excluded: salaries other than moderation, legal costs, marketing, app store developer fees, taxes, support, refunds, chargebacks, Stripe Connect account fees, audio-only discounts (all minutes priced as video), and Agora volume discounts.
- Usage, buy-through and spend rates are guesses. Heavy users dominate cost.
- Demand above the free allowance that is not bought is assumed to disappear, with no churn effect. If it causes churn, revenue falls further.
- Unspent coins are not counted as revenue.

---

Sources: [Agora video pricing](https://docs.agora.io/en/video-calling/overview/pricing), [Agora free minutes FAQ](https://docs.agora.io/en/api-reference/faq/account/billing_free), [Stream pricing](https://getstream.io/pricing/), [Firebase pricing](https://firebase.google.com/pricing), [Hive pricing](https://thehive.ai/pricing), [Sightengine pricing](https://sightengine.com/pricing)
