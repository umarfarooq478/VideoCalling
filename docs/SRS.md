# Software Requirements Specification: Poppin (working name), Social Video Calling App

Version 0.4 (draft) · 2026-12-19 · Status: for review. v0.2 recorded the decisions in section 1.5. v0.3 added credit-based calling (3.12.4). v0.4 adds the profitability changes from the cost model v0.3 (`COST_MODEL.md`): audio-first matching, creator calls, spender tiers, cosmetics, web checkout and tiered AI moderation.

---

## 1. Introduction

### 1.1 Purpose
This document specifies the requirements for a mobile social video-calling app. Users make private and public video calls, chat, follow each other, join live streams, and meet new people through random matching. The app is built on third-party providers (video, chat) and Firebase.

### 1.2 Scope
In scope for v1:
- Flutter app for iOS and Android.
- Firebase backend (Auth, Firestore, Storage, Cloud Functions, FCM).
- Agora for audio/video calls and live streaming.
- Stream Chat for messaging.
- Social graph (follow plus mutual friends), presence, search.
- Private 1:1 calls, private group calls, public rooms, random matching, live streaming.
- Virtual coins, gifts, creator earnings and cash-out, and a premium subscription.
- Report/block, 18+ age gate, and a web admin dashboard for moderators.

Out of scope for v1 (candidates for later):
- Web or desktop client for end users.
- Activity feed, posts, stories.
- Screen sharing.
- Ads.
- ID/selfie age verification (planned follow-up).
- Native call UI (CallKit, full-screen call alerts). v1 uses high-priority push with ringtone (see CALL-9).
- Multi-language UI.

### 1.3 Definitions
| Term | Meaning |
|---|---|
| Follow | One-way relationship. A follows B. |
| Friend | Mutual follow. Unlocks private calls and DMs. |
| Private call | 1:1 or group call that needs an invite. |
| Public room | Discoverable room anyone can join. Speakers on stage, audience watching. |
| Random match | Pairing of two strangers into a 1:1 call. |
| Live stream | One host broadcasting to many viewers. |
| Coins | Currency users buy and spend on gifts. |
| Diamonds | Currency creators earn from gifts. Convertible to cash. |

### 1.4 Product decisions captured from stakeholder input
| Area | Decision |
|---|---|
| Platforms | Flutter, iOS and Android |
| Video provider | Agora |
| Messaging provider | Stream Chat |
| Backend | Firebase only, with Cloud Functions as the logic layer |
| Auth | Phone OTP, Google Sign-In, email and password |
| Social graph | Follow plus mutual friends |
| Call types | Private 1:1, private group, public rooms, random matching |
| Group / public limits | Group up to 8 participants, public up to 50 on stage, audience beyond that |
| Extras | Live streaming, online presence |
| In-call | Mute, camera, flip, speaker, in-call chat and reactions, video filters, beauty and virtual backgrounds |
| Safety | Report/block, 18+ self-declared DOB gate, admin dashboard |
| Monetization | Premium subscription, coins and gifts, creator cash-out |
| Matching | Filters by gender, country and interests; gender filter is premium |
| Ringing | High-priority push with ringtone when backgrounded, in-app ring when open. No native call UI in v1 |
| Audience | Youth/Gen-Z focused, English at launch (see launch region) |

---

## 2. Overall Description

### 2.1 Product perspective
A client-server mobile app. The client talks directly to Firebase, Agora and Stream SDKs. Anything that needs trust (token minting, coins, matching, payouts, moderation actions) runs in Cloud Functions.

```
Flutter app ──► Firebase Auth / Firestore / Storage / FCM
     │                    │
     │                    ▼
     │            Cloud Functions ──► Agora token service
     │                    │      ──► Stream Chat server API
     │                    │      ──► Payment / payout provider
     ├──► Agora RTC/RTM SDK (media)
     └──► Stream Chat SDK (messaging)
Admin web dashboard ──► Firebase (admin role) / Cloud Functions
```

### 1.5 Decisions recorded in v0.2
| Topic | Decision |
|---|---|
| App name | **Poppin** (working name). Trademark and store-name availability to be verified before store setup |
| Launch region | Phased: US, UK, Canada, Australia first. Purchases and creator payouts only in these countries at launch. Expansion later, country by country |
| Payout provider | Stripe Connect (expected; confirm it supports payouts to creators in all four countries before build) |
| Sign in with Apple | Included on iOS (AUTH-9 is Must) |
| Age and safety | Self-declared DOB (18+) plus automated AI moderation of video and chat for random matching and public video from day one. Selfie age checks deferred |
| Human moderation | Small in-house team plus outsourced after-hours coverage. Targets: urgent reports reviewed within 1 hour, others within 24 hours |
| Premium pricing (US) | $9.99 per month, $59.99 per year |
| Coin economy | 100 coins = $1.00 in packs of 500, 1,200, 3,000, 6,500 and 14,000 coins. 1 gifted coin = 1 diamond. Cash-out at $0.005 per diamond (50% platform share). Minimum cash-out $50. All values configurable by admin |
| Free match limit | Replaced in v0.3 by credit-based calling: free daily minute allowances, then coins per minute (section 3.12.4) |
| Ringing | High-priority push with ringtone, no native call UI in v1 |

### 2.2 User classes
1. **Regular user.** Calls, chats, follows, joins rooms.
2. **Creator/host.** Hosts public rooms or streams, receives gifts, cashes out.
3. **Premium subscriber.** Gets premium features.
4. **Moderator.** Uses the admin dashboard to handle reports.
5. **Admin.** Everything a moderator can do, plus configuration, coin catalog, payouts and user roles.

### 2.3 Operating environment
- iOS 15+ and Android 8+ (API 26+). Final minimums to be confirmed against Agora and Stream SDK requirements.
- Admin dashboard in a modern desktop browser.

### 2.4 Constraints
- Must use Agora, Stream Chat and Firebase as the primary providers.
- Apple and Google store policies apply: in-app purchase for digital goods, user-generated content rules (report, block, filter), account deletion in-app, and age rating.
- Stranger video chat and live streaming carry high abuse risk, so moderation is part of the core scope.

### 2.5 Assumptions and dependencies
- Agora, Stream and Firebase pricing and free tiers remain as at the time of writing. A cost model is needed before launch.
- A payment/payout provider is needed for creator cash-out (for example Stripe Connect or a regional equivalent). It is to be selected.
- Users have a stable network of 1 Mbps or better for video.

---

## 3. Functional Requirements

Priority: **M** = must (v1), **S** = should (v1 if time), **C** = could (later).

### 3.1 Authentication and onboarding
| ID | Requirement | Pri |
|---|---|---|
| AUTH-1 | Sign up and sign in with phone number via SMS OTP. | M |
| AUTH-2 | Sign up and sign in with Google. | M |
| AUTH-3 | Sign up and sign in with email and password, with email verification and password reset. | M |
| AUTH-4 | On first sign-in the user enters a date of birth. Users under 18 are blocked from using the app. DOB is stored and not editable without support. | M |
| AUTH-5 | The user picks a unique username and sets a display name, avatar and short bio. | M |
| AUTH-6 | The user may link additional sign-in methods to the same account. | S |
| AUTH-7 | The user can log out and delete their account in-app. Deletion removes or anonymizes personal data per the privacy policy. | M |
| AUTH-8 | The user must accept Terms of Service and Privacy Policy and Community Guidelines before use. | M |
| AUTH-9 | Sign in with Apple on iOS, as required by Apple when Google sign-in is offered. | M |

### 3.2 Profiles
| ID | Requirement | Pri |
|---|---|---|
| PROF-1 | Profile shows avatar, display name, username, bio, follower and following counts, and badges (premium, creator). | M |
| PROF-2 | Users edit their profile and choose interests (tags) used for matching and discovery. | M |
| PROF-3 | Optional fields: gender and country. Gender and country are used by matching filters. | M |
| PROF-4 | Privacy settings: who can message me, who can call me, who can see my online status (everyone, friends, nobody). | M |
| PROF-5 | Profile photo upload to Firebase Storage with client-side resize and server-side validation. | M |

### 3.3 Social graph
| ID | Requirement | Pri |
|---|---|---|
| SOC-1 | A user can follow and unfollow any non-blocked user. | M |
| SOC-2 | Two users who follow each other are friends. The system derives friendship from mutual follows. | M |
| SOC-3 | Follower, following and friends lists with pagination. | M |
| SOC-4 | Private-account option: follows need approval. | S |
| SOC-5 | Search users by username or display name. | M |
| SOC-6 | Suggested people based on shared interests, mutual friends and past calls. | S |
| SOC-7 | After a random-match or public-room call, either side can follow the other from the post-call screen. | M |
| SOC-8 | Block a user. A blocked user cannot find, follow, message, call or see the blocker. Blocking removes existing follow links. | M |
| SOC-9 | Contact-based discovery (find friends from phone contacts). | C |
| SOC-10 | In-app notifications for new follower, new friend, call missed, and gift received. | M |

### 3.4 Calls: general
| ID | Requirement | Pri |
|---|---|---|
| CALL-1 | All call media runs through Agora. The client gets a short-lived Agora token from a Cloud Function that checks the caller's permission to join that channel. | M |
| CALL-2 | Audio-only and video calls. Users can switch camera on and off during a call. | M |
| CALL-3 | In-call controls: mute mic, camera on/off, flip camera, speaker/earpiece, end call. | M |
| CALL-4 | In-call chat and emoji reactions, implemented on a Stream Chat channel scoped to the call. | M |
| CALL-5 | Video filters, beauty effects and virtual backgrounds using Agora extensions or a third-party effects SDK (to be selected). Performance degrades gracefully on low-end devices. | M |
| CALL-6 | Network quality indicator and automatic reconnect for short drops. Calls end after a timeout of 30 seconds without a connection. | M |
| CALL-7 | Call history: type, participants, duration, time. Missed and declined calls are shown. | M |
| CALL-8 | Do Not Disturb mode makes the user appear busy and declines calls. | S |
| CALL-9 | **Ringing.** Incoming calls ring in-app while the app is in the foreground. If the app is in the background or closed, the user receives a high-priority push (FCM high priority on Android, time-sensitive notification on iOS) with a ringtone that opens the incoming-call screen. There is no native call UI (CallKit or full-screen intent) in v1. The signaling layer must allow adding it later. A missed call is recorded if not answered within 30 seconds. | M |
| CALL-10 | Calls can be rejected by a user who is on another call (busy status). | M |
| CALL-11 | The client stops receiving remote video that is not visible (app in background, screen off, tile off-screen, minimized room) and resumes it when visible again. | M |

### 3.5 Private 1:1 calls
| ID | Requirement | Pri |
|---|---|---|
| P1-1 | A user can start a 1:1 video or audio call with a friend, subject to the callee's privacy settings. | M |
| P1-2 | The callee gets an incoming call screen with accept and decline. | M |
| P1-3 | Calls may be started from a profile, chat screen or friends list. | M |
| P1-4 | A caller cannot call someone who blocked them. The UI shows the user as unavailable, with no hint of the block. | M |

### 3.6 Private group calls
| ID | Requirement | Pri |
|---|---|---|
| GRP-1 | A user creates a private group call by selecting friends to invite. Maximum 8 participants. | M |
| GRP-2 | The host can invite, remove and mute participants, and end the call for everyone. | M |
| GRP-3 | Invitees get an in-app invite and a push notification. They can join while the call is active. | M |
| GRP-4 | Group layouts: grid view and active-speaker focus. | M |
| GRP-5 | Groups can be linked to a Stream group chat so the same people can message before and after calls. | S |

### 3.7 Public rooms
| ID | Requirement | Pri |
|---|---|---|
| PUB-1 | Any user can create a public room with a title, topic tags and optional cover image. | M |
| PUB-2 | A room feed lists active public rooms, sortable by popularity, newest and interests. | M |
| PUB-3 | Up to 50 participants on stage (camera/mic). More users can join as audience (view only). The audience can request to join the stage and the host approves. | M |
| PUB-4 | Roles: host, co-host (moderation powers), speaker, audience. | M |
| PUB-5 | Host and co-hosts can mute, remove and ban users from the room. | M |
| PUB-6 | Users can report a room or a participant at any time. | M |
| PUB-7 | Room chat and reactions for everyone in the room (Stream). | M |
| PUB-8 | Gifts can be sent to hosts and speakers in public rooms (see 3.10). | M |
| PUB-9 | Rooms can be set to follower-only or invite-only after creation. | S |

### 3.8 Random matching
| ID | Requirement | Pri |
|---|---|---|
| MATCH-1 | A user taps "Start matching" to enter a queue. The system pairs them with another waiting user and opens a 1:1 Agora call. | M |
| MATCH-2 | Free filters: country and interests. Premium-only filter: gender. | M |
| MATCH-3 | Matching respects blocks, previous reports and age gate. Two users who blocked or reported each other are never paired. | M |
| MATCH-4 | Users can skip to the next person at any time. A short cooldown prevents abusive rapid skipping. | M |
| MATCH-5 | If no match is found within 30 seconds the user sees an option to keep waiting or change filters. | M |
| MATCH-6 | Post-call screen: follow, report, block, or continue to next. | M |
| MATCH-7 | Matching logic runs in a Cloud Function and Firestore queue. Matches are created atomically so a user is never paired twice. | M |
| MATCH-8 | A visible "Report" button is always present during a match call. Reports capture a short evidence record (call ID, timestamps, participants). | M |
| MATCH-10 | Matches start audio-only. Either person can offer video, and video starts only when both accept. Users can switch back to audio at any time. Remote video stays blurred until the first AI moderation check passes. | M |
| MATCH-9 | Random matching is metered in minutes with a free daily allowance, then coins per minute (see CRED-1 to CRED-12). The old limit of 20 matches per day is removed. | M |

### 3.9 Live streaming
| ID | Requirement | Pri |
|---|---|---|
| LIVE-1 | A user can go live with a title and cover. Agora streaming mode carries one host to many viewers. | M |
| LIVE-2 | Viewers can watch, chat, react and send gifts. | M |
| LIVE-3 | Viewer count and a live feed of active streams. | M |
| LIVE-4 | A host can invite one viewer to co-host on camera (guest). | S |
| LIVE-5 | Hosts can mute and ban viewers from chat. | M |
| LIVE-6 | Creators must meet requirements before going live (for example minimum account age or followers). Thresholds to be defined. | S |
| LIVE-7 | Stream recording and replays. | C |

### 3.10 Messaging
| ID | Requirement | Pri |
|---|---|---|
| MSG-1 | One-to-one chat between friends. | M |
| MSG-2 | Group chats for friends. | M |
| MSG-3 | Text, emoji, images, short video clips and voice notes. Files are uploaded through Stream's CDN or Firebase Storage (decision pending). | M |
| MSG-4 | Typing indicators, read receipts and message delivery state. | M |
| MSG-5 | Reactions and replies to specific messages. | S |
| MSG-6 | Unread counts and push notification of new messages through FCM. | M |
| MSG-7 | Message requests: non-friends can send a single request that the recipient accepts or declines (depends on privacy settings). | S |
| MSG-8 | Users can delete their own messages and leave or mute chats. | M |
| MSG-9 | Chat users and channels are provisioned by Cloud Functions, which mint Stream user tokens after Firebase Auth. | M |
| MSG-10 | Report a message and block from chat. | M |

### 3.11 Presence
| ID | Requirement | Pri |
|---|---|---|
| PRES-1 | Show online, offline, busy (in a call) and last seen, honoring privacy settings. | M |
| PRES-2 | Presence is driven by Stream presence and/or Firebase Realtime Database `onDisconnect`. One source of truth to be chosen at design time. | M |
| PRES-3 | Friends list shows who is online and can be called. | M |

### 3.12 Monetization

#### 3.12.1 Coins and gifts
| ID | Requirement | Pri |
|---|---|---|
| COIN-1 | Users buy coin packs via App Store / Google Play in-app purchase. Default packs: 500, 1,200, 3,000, 6,500, 14,000 coins (100 coins = $1.00 list value). Admin-configurable. | M |
| COIN-2 | Server-side receipt validation in Cloud Functions credits coins only after verification. | M |
| COIN-3 | Gift catalog (static and animated). Admin can add, price and retire gifts. | M |
| COIN-4 | Sending a gift deducts coins from the sender and credits diamonds to the receiver in one atomic transaction. The server holds the authoritative balance. | M |
| COIN-5 | Gift animation shows in public rooms and streams. | M |
| COIN-6 | Wallet screen with balance and transaction history. | M |
| COIN-7 | Gifts in private calls and DMs. | S |

#### 3.12.2 Creator earnings and cash-out
| ID | Requirement | Pri |
|---|---|---|
| PAY-1 | Creators see diamond balance and earnings history. | M |
| PAY-2 | Creators can apply to cash out above a minimum threshold of $50. Defaults: 1 diamond = $0.005 (50% of gift value, since 1 coin = $0.01). Rate, fee and minimum are configurable by admin. Payouts available only in launch countries (US, UK, Canada, Australia). | M |
| PAY-3 | Creators complete identity and tax verification (KYC) through the payout provider before the first payout. | M |
| PAY-4 | Cash-out requests are reviewed by an admin before payout, with an audit log. | M |
| PAY-5 | Fraud controls: velocity limits, flags on suspicious gifting patterns, refund and chargeback handling. | M |

#### 3.12.4 Credit-based calling
| ID | Requirement | Pri |
|---|---|---|
| CRED-1 | Call time is metered per participant minute. Each person is billed for their own time in a call. | M |
| CRED-2 | Free daily allowances per user (reset at local midnight): random matching 5 min, private friend calls 60 min, public rooms and live 60 min. Values are admin-configurable. | M |
| CRED-3 | Premium allowances: random matching 30 min, private calls 180 min, public rooms 120 min. Premium is not unlimited. | M |
| CRED-4 | After the allowance, minutes cost coins. Default rates: random matching 3 coins per minute for free users and 2 for premium; private calls and public rooms 1 coin per minute. All rates are admin-configurable. | M |
| CRED-5 | Metering is enforced on the server. Agora tokens are short-lived (60 seconds) and are renewed only after the coins for the next minute are deducted. A call ends when the allowance and balance are used up. | M |
| CRED-6 | Before the allowance runs out, the user sees a warning with remaining minutes and a top-up option. When it ends, the user sees a coin purchase screen. The user can continue with a bought pack without restarting the call where possible. | M |
| CRED-7 | The first 10 seconds of a random match are free. Remote video stays blurred until the first AI moderation check passes. | M |
| CRED-8 | Minutes lost to a platform fault or a failed connection are refunded automatically. | M |
| CRED-9 | The allowance is used before coins. The wallet shows allowance left today, coin balance and a history of minutes charged. | M |
| CRED-10 | The gender filter is included in premium. For free users it costs extra coins per minute (rate admin-configurable, default off). | S |
| CRED-11 | Coin packs give bonus coins on larger packs. Prices and coin amounts are admin-configurable. Default 100 coins = $1.00 on the smallest pack. | M |
| CRED-12 | Paid calls with creators. A creator sets a per-minute coin rate (suggested range 20 to 200 coins). The caller is charged per minute from the coin balance with the same token-renewal metering as CRED-5. The creator receives diamonds at the standard payout rate. Either side can end the call, and a call ends with no charge if the creator ends it in the first 10 seconds. Creators opt in. | M |

#### 3.12.3 Premium subscription
| ID | Requirement | Pri |
|---|---|---|
| SUB-1 | Auto-renewing subscription through store billing. US price: $9.99 per month, $59.99 per year. Regional pricing through store price tiers. | M |
| SUB-2 | Premium benefits for v1: gender filter in matching, larger daily free allowances (CRED-3), lower coin rates after the allowance, premium badge. Further benefits (extra effects, profile boosts) to be decided. | M |
| SUB-3 | Subscription status verified server-side and synced from store notifications. | M |
| SUB-4 | Restore purchases and manage subscription link. | M |

#### 3.12.5 Spender engagement, cosmetics and web checkout
| ID | Requirement | Pri |
|---|---|---|
| ENG-1 | Cosmetics and boosts shop paid with coins: profile frames, entrance effects, room themes, chat bubbles, and room boosts that raise a room's position in the feed for a set time. Items are catalog-managed in the admin dashboard. | M |
| ENG-2 | First-purchase offer: a one-time discounted coin pack for new buyers. | M |
| ENG-3 | VIP levels based on lifetime coin spend, giving cosmetic recognition (badges, entrance effects, profile flair). VIP levels give no safety or call advantages over other users. | S |
| ENG-4 | Gift effects: larger gifts show full-screen animations and appear on a room's gift leaderboard. | M |
| ENG-5 | Web checkout for coin packs with a bonus of extra coins, where store rules in the launch country allow it. Coins are credited to the same wallet after verified payment. Subject to legal review (task A-8). | S |
| ENG-6 | Creator onboarding: application, identity verification through the payout provider, creator profile and rate setting, and an optional agency or referral program. | M |
| ENG-7 | No user is charged for anything that was free before. Allowances and rates only change with advance notice in the app. | M |

### 3.13 Safety and moderation
| ID | Requirement | Pri |
|---|---|---|
| SAFE-1 | Report a user, room, stream or message with a reason category and optional note. | M |
| SAFE-2 | Block and unblock users. A blocked list is available in settings. | M |
| SAFE-3 | 18+ age gate at signup (see AUTH-4). | M |
| SAFE-4 | Admin dashboard shows a queue of reports with context, user history and evidence, with priority levels. Urgent reports (minors, nudity, violence) are targeted for review within 1 hour, others within 24 hours. Moderators can warn, suspend, ban, remove content, or dismiss. Staffing: small in-house team plus outsourced after-hours coverage. | M |
| SAFE-5 | Banned users are blocked across all sign-in methods (account, phone number and device identifier where permitted). | M |
| SAFE-6 | Rate limits and anti-spam on follows, messages, calls and match skips. | M |
| SAFE-7 | Community Guidelines accessible in-app. | M |
| SAFE-8 | Banned-word filter in chat, usernames and room titles. | S |
| SAFE-9 | Automated AI moderation (vendor to be selected, for example Hive or Sightengine) samples video frames and scans text in random matches, public rooms and live streams. Sampling is tiered to control cost: an on-device pre-filter on the phone, dense sampling in the first 30 seconds, sparse sampling afterward, less sampling for accounts with a clean history, and extra checks after a report. Audio is checked at a lower rate. High-confidence violations (for example nudity) end the call automatically and create a high-priority report. Borderline results create a report for human review. | M |
| SAFE-10 | Selfie age estimation or ID verification. Deferred; triggered if age-gate abuse is observed. | C |

### 3.14 Notifications
| ID | Requirement | Pri |
|---|---|---|
| NOTIF-1 | Push notifications via FCM for: new message, group invite, missed call, new follower, gift received, followed user went live. | M |
| NOTIF-2 | Per-category toggles in settings. | M |
| NOTIF-3 | In-app notification center. | M |

### 3.15 Admin dashboard (web)
| ID | Requirement | Pri |
|---|---|---|
| ADM-1 | Secure sign-in for staff with roles (moderator, admin) enforced through Firebase custom claims. | M |
| ADM-2 | User search and detail: profile, reports, calls, balances, ban status. | M |
| ADM-3 | Reports queue and moderation actions with an audit trail. | M |
| ADM-4 | Live rooms and streams list. Staff can end any room or stream. | M |
| ADM-5 | Gift catalog, coin pack and premium config management. | M |
| ADM-6 | Payout request review and approval. | M |
| ADM-7 | Basic analytics: DAU, calls, minutes, coin sales, gifts, reports. | S |

### 3.16 Settings
| ID | Requirement | Pri |
|---|---|---|
| SET-1 | Account: edit profile, change password, linked sign-ins, delete account. | M |
| SET-2 | Privacy: who can call, message, see status. | M |
| SET-3 | Notification toggles. | M |
| SET-4 | Blocked users. | M |
| SET-5 | Help, support contact, legal links. | M |

---

## 4. Non-Functional Requirements

### 4.1 Performance
- NFR-P1: Call setup (tap to media connected) under 3 seconds on a typical 4G connection (p50).
- NFR-P2: End-to-end audio/video latency under 400 ms for 1:1 calls in the same region.
- NFR-P3: Match found within 10 seconds when at least 20 matching users are waiting.
- NFR-P4: Cold start to home screen under 3 seconds on a mid-range device.
- NFR-P5: Feed and list screens load first page in under 2 seconds.

### 4.2 Scalability
- NFR-S1: Design target for launch is 10,000 concurrent users and 1,000 concurrent calls, with a path to 10x through configuration rather than redesign.
- NFR-S2: Cloud Functions are stateless. Matching queue and counters use patterns that avoid Firestore hot documents (sharded counters, queued writes).

### 4.3 Security
- NFR-SEC1: All traffic over TLS. Agora media is encrypted in transit. End-to-end encryption is not provided in v1.
- NFR-SEC2: Agora and Stream tokens are minted server-side, are short-lived, and are scoped to a single channel or user.
- NFR-SEC3: Firestore and Storage security rules enforce ownership and role-based access. Rules are tested with the emulator in CI.
- NFR-SEC4: Coin balances, gifts, purchases and payouts are only written by Cloud Functions, never directly by the client.
- NFR-SEC5: Secrets live in Secret Manager. No provider keys ship in the app.
- NFR-SEC6: Firebase App Check enabled to reduce abuse from non-genuine clients.
- NFR-SEC7: Admin actions are audit-logged.

### 4.4 Privacy and compliance
- NFR-PR1: Privacy Policy and Terms provided. Data collected is minimal and disclosed (App Store privacy labels, Google Play data safety).
- NFR-PR2: Compliance with GDPR and CCPA: data export, deletion on request, consent for notifications and analytics.
- NFR-PR3: The app is 18+ only. COPPA scope is avoided by blocking under-18 sign-ups. The audience is Gen-Z adults (18 to 29). Self-declared age has known limits, so v1 pairs it with AI moderation (SAFE-9), and selfie age checks are a planned follow-up (SAFE-10).
- NFR-PR4: Calls are not recorded by default. Any recording or evidence capture for moderation requires a disclosed policy and legal review.
- NFR-PR5: Payments and payouts comply with store rules, tax and KYC and AML requirements of the payout provider.

### 4.5 Reliability and availability
- NFR-R1: Backend availability target 99.9% (depends on provider SLAs).
- NFR-R2: Graceful degradation when chat or video provider is down: clear error states, no data loss in wallet or relations.
- NFR-R3: Automatic reconnect for dropped calls and chat connections.

### 4.6 Usability
- NFR-U1: First call reachable within 3 taps from home for a friend.
- NFR-U2: Support for dark and light themes, and system text scaling.
- NFR-U3: Accessibility basics: labels for screen readers, sufficient contrast, captions are out of scope for v1.
- NFR-U4: English at launch (US, UK, Canada, Australia), with all strings externalized for later localization.

### 4.7 Maintainability and quality
- NFR-M1: Clean architecture in Flutter (presentation, domain, data), with a state management library chosen at design time.
- NFR-M2: Provider SDKs are wrapped behind interfaces so a provider can be swapped.
- NFR-M3: CI runs lint, unit tests, widget tests, Firestore rules tests and Cloud Function tests.
- NFR-M4: Crash reporting (Crashlytics) and analytics (Firebase Analytics) enabled.
- NFR-M5: Separate Firebase projects for dev, staging and production.

### 4.8 Cost
- NFR-C1: A cost model for Agora minutes, Stream MAU and Firebase usage is produced before launch. Alerts and budgets set on all providers.
- NFR-C2: Video resolution and bitrate defaults are tuned to control cost (for example 480p default in public rooms).

---

## 5. Data Model (high level)

Firestore collections (draft):

| Collection | Key fields |
|---|---|
| `users/{uid}` | username, displayName, avatarUrl, bio, dob, gender, country, interests[], isPremium, roles, privacy{}, createdAt, status |
| `users/{uid}/following/{uid}` and `followers/{uid}` | createdAt (friend status derived from mutual) |
| `blocks/{uid}/blocked/{uid}` | createdAt |
| `calls/{callId}` | type (p1, group, public, match, live), hostUid, participants[], channelName, state, startedAt, endedAt |
| `rooms/{roomId}` | title, tags[], hostUid, coHosts[], stageCount, audienceCount, privacy, state |
| `matchQueue/{uid}` | filters, enqueuedAt, state |
| `wallets/{uid}` | coins, diamonds (server-written only) |
| `transactions/{txId}` | uid, type (purchase, gift, cashout), amount, refs, createdAt |
| `gifts/{giftId}` | name, price, assetUrl, active |
| `payouts/{id}` | uid, amount, status, reviewedBy |
| `reports/{id}` | reporterUid, targetType, targetId, reason, evidence, status |
| `notifications/{uid}/items/{id}` | type, payload, read |
| `subscriptions/{uid}` | store, productId, expiresAt, status |

Chat data lives in Stream. Media (avatars, covers, gift assets) lives in Firebase Storage.

---

## 6. External Interfaces

### 6.1 Third-party services
| Service | Use |
|---|---|
| Agora RTC (and RTM or signaling if needed) | Audio/video calls, streaming |
| Stream Chat | DMs, groups, in-call and room chat, presence (optional) |
| Firebase Auth | Identity, phone OTP, Google, email |
| Firestore / Realtime DB | App data and presence |
| Cloud Storage for Firebase | Media |
| Cloud Functions | Backend logic |
| FCM | Push |
| App Check, Crashlytics, Analytics, Remote Config | Hardening, quality, flags |
| Apple IAP / Google Play Billing | Coins and subscriptions (use RevenueCat optionally) |
| Payout provider (TBD) | Creator cash-out and KYC |
| Effects SDK (TBD) | Beauty filters and virtual backgrounds if Agora extensions are not enough |

### 6.2 Key Cloud Function endpoints (draft)
- `getAgoraToken(channel, role)`
- `getStreamToken()`
- `joinMatchQueue(filters)`, `leaveMatchQueue()`, internal matcher trigger
- `sendGift(targetUid, giftId, context)`
- `verifyPurchase(receipt)`
- `requestPayout(amount)`
- `reportContent(...)`, `blockUser(uid)`
- Admin-only: `banUser`, `endRoom`, `approvePayout`, `setRole`

---

## 7. Release Plan (suggested)

| Milestone | Scope |
|---|---|
| M0 Foundations | Flutter project, Firebase envs, CI, design system, auth, profile, age gate |
| M1 Social | Follow/friends, search, presence, block/report, notifications |
| M2 Chat | Stream integration, DMs, group chats, push |
| M3 Calls | Agora, 1:1 and group calls, in-app ringing, history, in-call chat, filters |
| M4 Public | Public rooms, live streaming, host tools |
| M5 Matching | Queue, filters, post-call flow |
| M6 Money | Coins, gifts, premium, wallet, receipt validation |
| M7 Creators and Admin | Payouts, KYC, admin dashboard, moderation tooling |
| M8 Hardening | Load tests, security review, store review prep, beta |

Matching (M5) should not ship publicly before the moderation tooling in M7 is ready. Plan the order so the admin dashboard basics land earlier, or gate matching behind a limited beta.

---

## 8. Risks and Open Issues

| # | Item | Impact | Suggested handling |
|---|---|---|---|
| R1 | **No native call UI in v1.** High-priority push with ringtone is less reliable than CallKit or full-screen intents. iOS may delay or suppress notifications under Focus modes, and Android battery savers can delay push. Users may miss calls. | Medium | Decided: ship with high-priority push and ringtone. Signaling is designed so native ringing can be added in v1.1. Track missed-call and answer rates to decide when. |
| R2 | **Random stranger video + Gen-Z audience + self-declared age gate.** Self-declared DOB is easy to bypass. Highest-risk combination (child safety, store rejection, legal exposure). | High | Decided: AI moderation from day one (SAFE-9) plus in-house and outsourced human moderation with 1-hour urgent SLA. Selfie age checks kept as a trigger-based follow-up. Get legal advice for US, UK, Canada and Australia (for example UK Online Safety Act). Matching stays behind a feature flag until moderation is ready. |
| R3 | ~~Apple Sign-In missing~~ Resolved: Sign in with Apple included (AUTH-9). | Closed | None. |
| R4 | **App Store UGC rules** (1.2) need filtering, reporting, blocking, and published contact info. Random video chat apps get extra scrutiny. | High | Covered by SAFE requirements. Prepare review notes and demo accounts. |
| R5 | **Cash-out compliance** (KYC, tax, AML, fraud and chargebacks). | High | Payouts restricted to US, UK, Canada and Australia with Stripe Connect (to be confirmed). Start provider onboarding early. Get legal and tax advice on virtual-gift payouts. |
| R6 | **Cost.** Agora minutes, effects, and streaming can be expensive at scale, especially with free random matching. | High | Cost model and per-user limits (MATCH-9). Cap bitrate and resolution. |
| R11 | **AI moderation vendor** adds per-minute cost and latency, and false positives can end legitimate calls. | Medium | Spike early, tune thresholds, allow user appeal, add the cost to the cost model. |
| R7 | **Beauty filters and virtual backgrounds** may need a separate vendor, hurt performance and increase app size. | Medium | Spike early in M3. |
| R8 | **Firestore matching at scale** can hit contention. | Medium | Prototype and load-test the matcher. Consider Realtime DB or a small dedicated service if needed. |
| R9 | **Presence source of truth** split between Stream and Firebase can cause inconsistency. | Low | Decide in design. |
| R10 | **Storage of media:** Stream CDN vs Firebase Storage for chat attachments. | Low | Decide in design. |

Open questions remaining:
1. Confirm the name "Poppin": trademark and App Store / Play Store availability check.
2. Confirm Stripe Connect supports creator payouts in all four launch countries and its fees.
3. Select the AI moderation vendor and the outsourced moderation vendor.
4. Legal review of virtual-gift cash-out and of video chat rules in the launch countries.
5. Whether premium gets further benefits beyond the gender filter and unlimited matches.

Resolved in v0.2: launch region, Apple Sign-In, age and AI moderation, moderation staffing, premium price, coin economy, daily match limit, ringing, name.

---

## 9. Acceptance Criteria (summary)

v1 is accepted when:
1. A new user can sign up, pass the age gate, set a profile, follow another user, become friends, chat and place a private 1:1 call, all on iOS and Android.
2. A host can run a group call (8), a public room (50 on stage plus audience) and a live stream with gifts.
3. Random matching pairs two users by filters, supports skip, report, block and follow.
4. Coins can be bought, gifts sent, diamonds earned, and a cash-out approved in the admin dashboard.
5. Premium subscription unlocks the gender filter and higher match limit.
6. A moderator can act on a report and ban a user, and the ban takes effect immediately.
7. All Must requirements pass tests, security rules tests pass, and a load test meets NFR-S1.
