# Project Plan and Task Breakdown: Poppin (working name)

Version 0.2 (draft) · Companion to `docs/SRS.md` · Requirement IDs (AUTH-1, CALL-9 and so on) refer to the SRS.

Estimates are rough, in ideal person-days (pd), for planning only. They assume a small team (see section 2) and should be re-estimated after the architecture phase.

---

## 1. Phases at a glance

| Phase | Name | Goal | Output | Est. duration |
|---|---|---|---|---|
| 0 | Discovery and decisions | Close open SRS questions, pick vendors | Signed-off SRS v1.0, vendor decisions, cost model | 1 week |
| 1 | Architecture design | Decide how it is built | Architecture doc, data model, security rules design, API contracts | 1.5 weeks |
| 1b | UI/UX design (parallel to 1) | Decide how it looks and flows | User flows, wireframes, design system, hi-fi screens, prototype | 3 weeks |
| 2 | Foundations | Project skeleton ready to build features on | Repos, CI/CD, Firebase envs, app shell, design system in code | 1.5 weeks |
| 3 | Core product build | Features in milestones M0 to M8 (see section 4) | Working app | 16 to 20 weeks |
| 4 | QA, hardening, compliance | Make it safe to launch | Test reports, security review, store submissions | 3 weeks |
| 5 | Beta and launch | Controlled release | Beta, public launch, monitoring | 3 weeks |
| 6 | Post-launch | Iterate | Native ringing, AI moderation, feed, and so on | ongoing |

Critical path: Phase 0, then 1 (architecture), then 2, then M0 to M3, then M6 and M7, then 4 and 5. UI design must finish each screen group before its milestone starts.

---

## 2. Team and roles (suggested minimum)

| Role | Count | Responsibility |
|---|---|---|
| Product owner / BA | 1 | SRS, priorities, acceptance |
| UI/UX designer | 1 | Phase 1b, design system, assets |
| Solution architect / tech lead | 1 | Phase 1, reviews, hard problems |
| Flutter developers | 2 | Mobile app |
| Backend developer (Firebase and Functions) | 1 | Functions, rules, payments, matching |
| Web developer (admin dashboard) | 0.5 | Admin panel |
| QA engineer | 1 | Test plans, automation, device testing |
| Moderation / trust and safety lead | 0.5 | Policies, queue, SLAs (needed before matching launches) |
| DevOps | 0.25 | CI/CD, monitoring, cost alerts |

---

## 3. Modules and task breakdown

Task IDs: `<module>-<n>`. Dependencies are in brackets. Priority follows the SRS (M, S, C).

### Module A: Product and discovery (Phase 0)
Status after SRS v0.2: product decisions are made (region, Apple Sign-In, AI moderation, staffing, pricing, coin economy, match limit, ringing, name). Remaining work is verification and paperwork.

| ID | Task | Est. | Output |
|---|---|---|---|
| A-1 | Review SRS v0.2 and close the remaining open questions (SRS section 8) | 1 pd | SRS v1.0 |
| A-2 | Confirm Stripe Connect covers creator payouts in US, UK, Canada, Australia; confirm fees and KYC flow. Launch countries decided. (R5) | 1 pd | Decision record |
| A-3 | Get moderation quotes for a tiered-sampling design (the single biggest cost swing, see COST_MODEL.md). Select AI moderation vendor and outsourced human-moderation vendor. Scope decided: Apple Sign-In in, AI moderation at launch, selfie age check deferred (R2, R11) | 3 pd | Vendor decision |
| A-4 | Cost model v0.2 done (`COST_MODEL.md`, `cost_model.xlsx`). Remaining: replace assumptions with vendor quotes and re-run | 1 pd | Updated spreadsheet |
| A-5 | Write legal documents: Terms, Privacy Policy, Community Guidelines, creator terms | 4 pd | Drafts for legal review |
| A-6 | Trust and safety policy: report categories, actions, escalation. SLAs: urgent reports 1 hour, others 24 hours. Hire or contract in-house moderators and the after-hours vendor | 4 pd | Policy doc and staffing plan |
| A-7 | Verify the name Poppin (trademark, domain, App Store and Play availability), brand, store accounts (Apple, Google, Agora, Stream, Firebase billing) | 3 pd | Accounts ready |
| A-8 | Legal advice on virtual-gift cash-out and video chat rules in US, UK, Canada, Australia (for example UK Online Safety Act) | 3 pd | Legal memo |

### Module B: Architecture design (Phase 1)
| ID | Task | Est. | Output |
|---|---|---|---|
| B-1 | System context and component diagram (app, Firebase, Agora, Stream, payout, admin) | 1 pd | Diagrams |
| B-2 | Flutter app architecture: layering, state management choice, navigation, DI, folder structure, SDK wrappers (NFR-M1, M2) | 2 pd | ADR and template |
| B-3 | Firestore data model and indexes, sharded counters, denormalization strategy | 3 pd | Schema doc |
| B-4 | Security design: Firestore/Storage rules, roles through custom claims, App Check, token scoping (NFR-SEC) | 2 pd | Security doc and rules skeleton |
| B-5 | Auth and identity design: account linking, phone OTP, ban enforcement by identifier | 1 pd | Flow doc |
| B-6 | Call signaling design: invite/ring/accept/decline/timeout state machine, busy status, reconnect, high-priority push ringing on iOS and Android (CALL-9, 10); leave a hook for native ringing later | 2 pd | State machine and sequence diagrams |
| B-7 | Matching design: queue, atomic pairing, filters, anti-repeat, cooldowns, load-test approach (MATCH-7, R8) | 2 pd | Design and prototype plan |
| B-8 | Rooms and live design: roles, stage/audience, Agora channel profiles, host controls | 1.5 pd | Design doc |
| B-9 | Wallet and ledger design: double-entry ledger, idempotency, receipt validation, gift transaction atomicity, payout flow (COIN, PAY) | 3 pd | Design doc |
| B-10 | Presence design: single source of truth (R9) and chat media storage decision (R10) | 1 pd | ADR |
| B-11 | Notification design: FCM topics, categories, in-app center | 1 pd | Design doc |
| B-12 | Cloud Functions API contracts (SRS 6.2) with request/response schemas, errors, rate limits | 2 pd | OpenAPI-style spec |
| B-13 | Moderation and admin architecture: reports pipeline, priority queue, AI moderation integration (frame sampling, thresholds, auto-end), evidence capture, audit log, admin roles | 2.5 pd | Design doc |
| B-14 | Observability and cost design: Crashlytics, analytics event taxonomy, logging, alerts, budgets | 1 pd | Doc |
| B-15 | Environments and release design: dev/staging/prod, flavors, Remote Config, feature flags, versioning, CI/CD | 1 pd | Doc |
| B-16 | Technical spikes: (a) Agora plus effects SDK on a low-end phone, (b) Firestore matcher under load, (c) Stream and Firebase auth bridge, (d) AI moderation vendor on live video | 6 pd | Spike reports, go/no-go |

### Module C: UI/UX design (Phase 1b)
| ID | Task | Est. | Output |
|---|---|---|---|
| C-1 | Research and references: competitor teardown, Gen-Z patterns, store UGC requirements | 2 pd | Brief |
| C-2 | Information architecture and navigation map (tabs, flows) | 1 pd | Sitemap |
| C-3 | User flows: onboarding, first call, matching, join room, go live, gift, buy coins, premium, cash-out, report/block | 3 pd | Flow diagrams |
| C-4 | Wireframes for all screens (about 70 screens, grouped below) | 6 pd | Low-fi wireframes |
| C-5 | Design system: color, type, spacing, iconography, motion, light/dark, components | 4 pd | Figma library |
| C-6 | Hi-fi screens, group 1: onboarding, auth, age gate, profile, settings | 4 pd | Screens |
| C-7 | Hi-fi screens, group 2: home, friends, search, followers, notifications, presence | 3 pd | Screens |
| C-8 | Hi-fi screens, group 3: chat list, chat, group chat, media, reactions | 3 pd | Screens |
| C-9 | Hi-fi screens, group 4: calls (incoming, outgoing, 1:1, group, in-call chat, filters, call history, post-call) | 4 pd | Screens |
| C-10 | Hi-fi screens, group 5: public rooms feed, room view, stage/audience, live stream, host tools | 4 pd | Screens |
| C-11 | Hi-fi screens, group 6: random match (filters, searching, skip, report) | 2 pd | Screens |
| C-12 | Hi-fi screens, group 7: wallet, coin store, gifts and animations, premium paywall, creator earnings and cash-out | 4 pd | Screens |
| C-13 | Empty, error, loading and permission states (camera, mic, notifications) | 2 pd | Screens |
| C-14 | Admin dashboard UI | 3 pd | Screens |
| C-15 | Interactive prototype of key flows and usability test with 5 users | 3 pd | Findings and fixes |
| C-16 | Asset production: icons, gift art and animations (Lottie), store screenshots | 5 pd | Assets |
| C-17 | Developer handoff: specs, tokens, redlines, accessibility notes (NFR-U) | 2 pd | Handoff |

### Module D: Foundations (Phase 2)
| ID | Task | Est. | Output |
|---|---|---|---|
| D-1 | Repos, branching strategy, code style, PR templates | 1 pd | Repos |
| D-2 | Flutter project with flavors (dev/staging/prod), app shell, navigation, theming from design system | 3 pd | App shell |
| D-3 | Firebase projects x3, Auth providers, Firestore, Storage, Functions, FCM, App Check, Remote Config | 3 pd | Environments |
| D-4 | CI/CD: lint, tests, build, distribution (Firebase App Distribution/TestFlight), Functions deploy | 3 pd | Pipelines |
| D-5 | Core packages: error handling, logging, networking, localization scaffolding, analytics wrapper, Crashlytics | 3 pd | Core |
| D-6 | Emulator suite and rules test harness | 2 pd | Test setup |
| D-7 | Provider SDK wrappers (Agora, Stream) behind interfaces with fakes (NFR-M2) | 3 pd | Wrappers |
| D-8 | Budget and usage alerts on all providers (NFR-C1) | 1 pd | Alerts |

### Module E: Core product milestones (Phase 3)

#### M0 Auth, profile and age gate (SRS 3.1, 3.2) ~ 15 pd
| ID | Task | Est. |
|---|---|---|
| E0-1 | Phone OTP, Google and email sign-in, account linking (AUTH-1 to 3, 6) | 4 |
| E0-2 | DOB age gate and blocking of under-18 (AUTH-4) | 1.5 |
| E0-3 | Username uniqueness (transactional claim), profile setup, avatar upload (AUTH-5, PROF-1, 2, 5) | 3 |
| E0-4 | Terms/Privacy acceptance, account deletion flow with data cleanup (AUTH-7, 8) | 3 |
| E0-5 | Interests, gender, country fields (PROF-2, 3) | 1 |
| E0-6 | Privacy settings and settings screens (PROF-4, SET-1 to 5) | 2.5 |
| E0-7 | Sign in with Apple (AUTH-9, required) | 1 |

#### M1 Social graph, presence, safety basics, notifications (SRS 3.3, 3.11, 3.13, 3.14) ~ 20 pd
| ID | Task | Est. |
|---|---|---|
| E1-1 | Follow/unfollow, derived friendship via Function, counters (SOC-1 to 3) | 4 |
| E1-2 | User search, with an index/search approach chosen in B (SOC-5) | 3 |
| E1-3 | Block/unblock with relationship cleanup (SOC-8, SAFE-2) | 2 |
| E1-4 | Report flow and reports collection (SAFE-1) | 2 |
| E1-5 | Presence: online, offline, busy, last seen with privacy (PRES-1 to 3) | 3 |
| E1-6 | FCM, notification center, per-category settings (NOTIF-1 to 3, SOC-10) | 4 |
| E1-7 | Private accounts and follow approval (SOC-4) | 2 |
| E1-8 | Rate limits and anti-spam foundation (SAFE-6) | 2 |

#### M2 Messaging (SRS 3.10) ~ 14 pd
| ID | Task | Est. |
|---|---|---|
| E2-1 | Stream token function, user sync, channel provisioning (MSG-9) | 3 |
| E2-2 | Chat list, 1:1 chat UI, typing, read receipts, delivery (MSG-1, 4) | 3 |
| E2-3 | Group chats (MSG-2) | 2 |
| E2-4 | Media: images, video clips, voice notes (MSG-3) | 3 |
| E2-5 | Reactions, replies, delete, leave, mute (MSG-5, 8) | 2 |
| E2-6 | Message push notifications and unread counts (MSG-6) | 1 |
| E2-7 | Message requests and report message (MSG-7, 10) | 2 |

#### M3 Calls: 1:1 and group (SRS 3.4 to 3.6) ~ 25 pd
| ID | Task | Est. |
|---|---|---|
| E3-1 | Agora token function with permission checks (CALL-1) | 2 |
| E3-2 | Call signaling and state machine: ring, accept, decline, timeout, busy, high-priority push with ringtone when backgrounded (CALL-9, 10, P1-1 to 4) | 6 |
| E3-3 | 1:1 call screen and controls: mute, camera, flip, speaker (CALL-2, 3) | 4 |
| E3-4 | Network quality indicator, reconnect, error handling (CALL-6) | 3 |
| E3-5 | Group calls: create, invite, host controls, grid and active speaker (GRP-1 to 4) | 6 |
| E3-6 | In-call chat and reactions (CALL-4) | 2 |
| E3-7 | Video filters, beauty and virtual backgrounds with device-capability fallback (CALL-5) | 4 |
| E3-8 | Call history, DND (CALL-7, 8) | 2 |
| E3-10 | Pause unseen video: stop receiving hidden or backgrounded streams (CALL-11) | 2 |
| E3-9 | Group-linked chat (GRP-5) | 1 |

#### M4 Public rooms and live streaming (SRS 3.7, 3.9) ~ 24 pd
| ID | Task | Est. |
|---|---|---|
| E4-1 | Room create/list/feed with ranking (PUB-1, 2) | 4 |
| E4-2 | Roles and stage/audience model, request-to-speak, Agora role switching (PUB-3, 4) | 6 |
| E4-3 | Host tools: mute, remove, ban, room privacy (PUB-5, 9) | 3 |
| E4-4 | Room chat and reactions (PUB-7) | 2 |
| E4-5 | Live streaming: go live, viewer experience, viewer count, feed (LIVE-1 to 3) | 5 |
| E4-6 | Stream chat moderation and guest co-host (LIVE-4, 5) | 3 |
| E4-7 | Go-live eligibility rules (LIVE-6) | 1 |

#### M5 Random matching (SRS 3.8) ~ 14 pd
| ID | Task | Est. |
|---|---|---|
| E5-1 | Queue and atomic matcher function, based on spike result B-16b (MATCH-1, 7) | 5 |
| E5-2 | Filters: country, interests, gender (premium-gated) (MATCH-2) | 2 |
| E5-3 | Block/report-aware pairing (MATCH-3) | 2 |
| E5-4 | Skip, cooldown, timeout UX (MATCH-4, 5) | 2 |
| E5-5 | Post-call screen: follow, report, block, next (MATCH-6, 8, SOC-7) | 2 |
| E5-6 | Credit-metered matching: free minute allowance, coin rate, free first 10 s, blur until first moderation check (MATCH-9, CRED-7) | 3 |
| E5-7 | AI moderation hookup for match calls: on-device pre-filter, tiered frame sampling, trust-score sampling, auto-end, report creation (SAFE-9) | 7 |
| E5-8 | Audio-first matching with mutual video upgrade and blur until first check (MATCH-10) | 4 |

Gate: public matching launches only after M7 moderation tooling and staffing are live (see section 5).

#### M6 Monetization (SRS 3.12) ~ 28 pd
| ID | Task | Est. |
|---|---|---|
| E6-1 | Wallet and ledger functions with idempotency (COIN-4, 6) | 5 |
| E6-8 | Credit metering engine: daily allowances, per-minute coin deduction, token renewal gate, refunds, low-balance flow (CRED-1 to 9) | 8 |
| E6-9 | Admin-configurable rates, allowances and coin packs with bonus tiers (CRED-2, 4, 11) | 3 |
| E6-10 | Paid creator calls: rate setting, metered billing, payout accrual, no-charge early end (CRED-12) | 6 |
| E6-11 | Cosmetics and boosts shop, first-purchase offer, VIP levels, gift leaderboard and full-screen gift effects (ENG-1 to 4) | 8 |
| E6-12 | Web checkout with bonus coins, subject to legal review (ENG-5) | 4 |
| E6-2 | Coin packs through IAP, server receipt validation, restore (COIN-1, 2) | 5 |
| E6-3 | Gift catalog, sending gifts, animations in rooms and streams (COIN-3, 5) | 5 |
| E6-4 | Gifts in private calls and DMs (COIN-7) | 2 |
| E6-5 | Premium subscription, entitlements, store notifications (SUB-1 to 4) | 6 |
| E6-6 | Creator earnings screen and diamond accrual (PAY-1) | 2 |
| E6-7 | Fraud and abuse controls: velocity limits, chargeback and refund handling (PAY-5) | 3 |

#### M7 Creator payouts, admin dashboard, moderation (SRS 3.13, 3.15, PAY) ~ 28 pd
| ID | Task | Est. |
|---|---|---|
| E7-1 | Admin web app shell, staff sign-in and roles (ADM-1) | 3 |
| E7-2 | User search/detail and ban/suspend enforcement incl. device and phone (ADM-2, SAFE-5) | 4 |
| E7-3 | Reports queue, actions, audit log (ADM-3, SAFE-4) | 5 |
| E7-4 | Live rooms/streams monitor, end room (ADM-4) | 2 |
| E7-5 | Catalog and config management (ADM-5) | 3 |
| E7-6 | Payout provider integration, KYC, request and approval flow (PAY-2 to 4, ADM-6) | 8 |
| E7-7 | Banned-word filter (SAFE-8) | 1 |
| E7-10 | Creator onboarding and optional agency or referral program (ENG-6) | 5 |
| E7-9 | AI moderation for public rooms and streams, priority-based report queue, appeals (SAFE-9, SAFE-4) | 5 |
| E7-8 | Basic analytics dashboards (ADM-7) | 2 |

#### M8 Hardening (feeds Phase 4)
Performance tuning, accessibility pass, localization readiness, crash and ANR fixes, battery and data usage tuning. About 10 pd.

### Module F: QA and testing (runs through Phase 3, peaks in Phase 4)
| ID | Task | Est. |
|---|---|---|
| F-1 | Test strategy and plan, traceability to SRS IDs | 3 pd |
| F-2 | Unit and widget test standards, coverage targets | 2 pd |
| F-3 | Firestore and Storage rules tests (NFR-M3) | ongoing |
| F-4 | Cloud Function tests with emulator | ongoing |
| F-5 | Integration tests for key flows (call, match, gift, purchase) | 8 pd |
| F-6 | Device matrix testing: low, mid and high-end iOS and Android, poor networks | 8 pd |
| F-7 | Load test: 10,000 concurrent users, 1,000 concurrent calls, matcher (NFR-S1) | 5 pd |
| F-8 | Security review and penetration test (rules, token abuse, wallet manipulation) | 6 pd |
| F-9 | Accessibility and UX review | 3 pd |
| F-10 | Regression suite and release checklist | 3 pd |

### Module G: Compliance and release (Phase 4 and 5)
| ID | Task | Est. |
|---|---|---|
| G-1 | App Store and Play listings, privacy labels, data safety forms, age rating | 3 pd |
| G-2 | UGC compliance review (Apple 1.2): report, block, filter, contact info | 2 pd |
| G-3 | GDPR/CCPA: data export and deletion verification, consent screens | 3 pd |
| G-4 | Store review notes, demo accounts, submission and rework buffer | 4 pd |
| G-5 | Closed beta (about 200 users), feedback loop, bug triage | 2 weeks |
| G-6 | Staged rollout, monitoring dashboards, on-call and incident process | 1 week |
| G-7 | Moderation team onboarding and runbooks | 3 pd |

### Module H: Post-launch backlog (Could)
Native call ringing (CallKit and Android full-screen intents), selfie or ID age verification, feed/posts/stories, screen sharing, contact discovery, replays, localization, web client, ads.

---

## 4. Rough timeline

Assuming the team in section 2, working in parallel.

| Weeks | Activity |
|---|---|
| 1 | Phase 0 |
| 2 to 3.5 | Architecture (B) and UI design (C) in parallel. Spikes B-16 here. |
| 3.5 to 5 | Foundations (D). UI design continues for later milestones. |
| 5 to 7 | M0, then M1 starts |
| 7 to 9 | M1 and M2 |
| 9 to 14 | M3 calls (start credit metering design early) |
| 14 to 18 | M4 rooms and live, and start M6 |
| 18 to 21 | M6 monetization and M5 matching |
| 21 to 24 | M7 admin and payouts, M8 hardening |
| 24 to 27 | Phase 4 QA, security, store submission |
| 27 to 30 | Beta and staged launch |

About 34 weeks (8 months) with the suggested team, including about 2 weeks for AI moderation and push-based ringing, about 1 week for the credit metering engine, and about 2 weeks for creator calls, the cosmetics shop and web checkout. A smaller team or a later start on payouts changes this. Re-baseline after Phase 1.

---

## 5. Key dependencies and gates

1. Architecture spikes (B-16) must pass before M3 starts. If effects SDK or matcher spikes fail, the design changes.
2. UI hi-fi screens for a milestone must be done before that milestone starts.
3. Stripe Connect coverage for the four launch countries (A-2) must be confirmed before M7. KYC onboarding can take weeks, so start vendor onboarding during M3.
4. **Matching launch gate:** M5 stays behind a feature flag until M7 moderation tooling, AI moderation (E5-7, E7-9), a staffed moderation process with the 1-hour urgent SLA (A-6, G-7) and legal sign-off (A-8) are all complete.
5. Store review: submit a first build by week 24 to leave time for rework.

---

## 6. Deliverables by phase

| Phase | Documents and artifacts |
|---|---|
| 0 | SRS v1.0, decision records, cost model, legal drafts |
| 1 | Architecture document, ADRs, data model, API spec, security design, spike reports |
| 1b | Figma file with flows, wireframes, design system, hi-fi screens, prototype, asset pack |
| 2 | Repos, CI/CD, three environments, app shell |
| 3 | Working builds per milestone, release notes, test results |
| 4 | Test reports, security report, load test report, store submissions |
| 5 | Beta report, launch checklist, runbooks |

---

## 7. Recommended next step

Start Phase 1: write the architecture document (Module B), beginning with B-1 to B-4 and the three spikes in B-16, because those decisions affect every milestone. At the same time, start the UI design brief (C-1 to C-3) so design work does not wait on architecture.
