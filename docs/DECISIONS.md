# Decisions

Short records. Newest at the bottom. A decision that changes the original build spec says so.

### D-001 Monorepo: pnpm workspaces, TypeScript, Node 22
One language across api, worker and rules; rules shared without publishing. Node 22 LTS.

### D-002 Fastify over Hono
Fastify gives raw request bytes for HMAC verification without workarounds, a mature rate-limit plugin, JSON-schema validation, and pino with path redaction. Hono would also work; this is about fewer custom parts on the webhook path.

### D-003 Money as `bigint` minor units with a currency — *renames spec columns*
Spec says `*_kobo`. We use `*_minor` plus `markets.currency` so the same schema serves GHS, KES and ZAR (all two-decimal). Arithmetic never mixes currencies: a site has one market.

### D-004 One open order per site — *adds to spec*
The spec debits the ledger at partner acceptance and sets `last_buy_at` at settlement. Between "vend call sent" and "accepted", neither has moved, so a LOW could pass both the balance and min-gap checks and buy a second time. `decideSchedule` now takes `hasOpenOrder` and returns `in_flight`; Postgres backs it with a partial unique index on open orders and a `FOR UPDATE` lock on the site row.

### D-005 `next_run_at` advances when the order is created — *clarifies spec*
Spec: "after each settled buy it sets next_run_at". If we waited for settlement, a slow vend leaves the site due and the scan re-evaluates it every minute. Advancing in the same transaction that inserts the order means the slot is consumed exactly once. A definitive vend failure tells the owner; they can send LOW.

### D-006 Stale runs: same local day or not at all — *makes "no catch-up" precise*
A due run is bought if the scan reaches it on the same local calendar day in the site's zone. If the worker was down all Monday, Monday is skipped and the owner is told once ("Monday's ₦15,000 did not run"). Otherwise an outage becomes a surprise late-night purchase.

### D-007 The next run after any buy respects the minimum gap — *adds to spec*
`nextRunAfterBuy` picks the next chosen morning after the buy's local day and, if that is inside `min_hours`, the one after. Otherwise a LOW on Sunday at 15:00 turns Monday 07:00 into `too_soon`, and Monday is silently lost.

### D-008 Extra do-not-buy reasons
Spec reasons plus `not_due`, `stale`, `skipped`, `in_flight`, `misconfigured`. The SQL scan already filters most of these; checking them again in the pure function is defence in depth and keeps the rules testable without a database.

### D-009 Commands forgive whitespace and one trailing "." or "!"
Still exact words and case-insensitive. Phones auto-punctuate; "Stop." must freeze.

### D-010 Unit readings reject more than six integer digits
Superset of the spec's 11–13 digit rule. Also rejects tokens and phone numbers of any length.

### D-011 Soroban mandate is not scheduled — *changes build order*
It adds cost, regulatory surface and a second source of truth, and no customer asked for it. The `Attestor` interface stays so it can be added if a partner or auditor needs independent proof of caps. Invariant 15 stays in the list, marked not applicable.

### D-012 `meter_hmac`, not `meter_hash` — *renames spec column*
A plain SHA-256 of an 11–13 digit meter number is reversible by enumeration. HMAC under `METER_HMAC_KEY`, separate from the encryption key.

### D-013 Markets from day one, one market enabled
`markets` table holds currency, zone, locale, enabled rails. All rule functions take the zone as input. Only `NG` is enabled. No second DisCo until IKEDC has settled real sandbox tokens for a week (spec).

### D-014 Funding is a rail, not always a virtual account
The Funding interface returns what to show the owner (`FundingDisplay`): a bank + account number in Nigeria, a paybill + account number in Kenya, a MoMo reference in Ghana. The rule does not change: one funding identity per site, never pooled.

### D-015 A vend may return more than one token
After tariff or key changes (e.g. the STS key-revision rollover), a vend can return key-change tokens that must be entered before the credit token. `order_tokens` stores an ordered list; the SMS lists them in order ("Key in 1 of 3 …").

### D-016 The owner hears about every site-phone LOW and SKIP
The site phone can spend (LOW) and cancel (SKIP). The owner gets one line each time. `site_phone_can_low` lets the owner switch LOW off for the premises.

### D-017 pg-boss for scheduling and jobs
The scan is a pg-boss schedule with singleton semantics. Order insert and job enqueue share one transaction.

### D-018 Reconciliation kill switch is a database flag
`system_flags.vending_enabled`, read inside every decide transaction and passed to `decideSchedule`. Clearing it is a logged human action.

### D-019 SMS uses GSM-7 text; "₦" only on WhatsApp and the receipt page
"₦" is not in the GSM-7 alphabet. One such character switches an SMS to UCS-2, which cuts a segment from 160 to 70 characters and can triple the cost of every token message. SMS copy writes `N15,000`; WhatsApp and the web write `₦15,000`. Test: every SMS template renders to one GSM-7 segment.

---

## Stage decisions (pre-pilot, made 2026-09-29)

These answer the open questions in `PLAN.md`. They are chosen for the stage we are in: no customers yet, one founder, prove the loop and the price with the least to build. Each says what would make us revisit it.

### D-020 Pricing: a flat fee per successful buy, taken from the site balance
**₦100 per token delivered**, shown before the owner funds ("I will buy ₦15,000 each time, plus ₦100 Constant fee"). Stored as `markets.fee_per_buy_minor`, not hard-coded, so it can change per market and during the pilot.
- Why not a monthly subscription: it needs billing, dunning and a second payment each month, which the spec rules out for v1, and a subscription is a harder first "yes" than a small fee people already see on every token app.
- Why per buy: revenue only when we deliver, which is the promise. Nothing to invoice; one extra ledger line written with the vend.
- Rules: the balance must cover amount + fee; the weekly cap is in token money only, so the default cap still allows every chosen day (`decideSchedule`, INV-25). No fee on a rejected vend. A refund after acceptance refunds the fee too.
- Alert mode stays free. It is the on-ramp to schedule mode.
- **Revisit** when an owner has more than 5 sites (landlords, employers): a per-site monthly plan may suit them better. Also revisit if pilot unit economics (PLAN B2) show ₦100 does not cover SMS, WhatsApp, funding-inflow fees and support.

### D-021 First customer: Nigerians abroad paying for a family house in Lagos
The diaspora owner is the purest version of "a meter you are not standing next to".
- **Highest pain.** Parents or relatives call when the light goes. The owner cannot buy a token and walk it over.
- **Money that goes to light.** Cash sent home can be spent on something else. Constant spends only on the fixed meter, which is part of what they pay for.
- **Funding works without cards.** Remittance apps can pay out to a Nigerian bank account number, so a per-site virtual account is a destination they already know how to send to. We add no card or FX rail. We never show a foreign currency; the owner's app does the conversion before it reaches us.
- **Easy to reach.** Diaspora associations, alumni groups, church and hometown WhatsApp groups. They are used to paying for services for family back home.
- **Site phone = parent.** LOW from a parent is the product, which settles D-023.
- Constraint: IKEDC only at first, so the pilot recruits families whose house is on IKEDC. EKEDC (the rest of Lagos) is the second adapter, after IKEDC has settled real tokens for a week.
- UX consequence: owners abroad see times as "7:00am Lagos time" (UX.md).
- **Revisit** if B1 shows that diaspora owners don't fund a second time, or if Lagos landlords convert much faster in the pilot.

### D-022 Funding partner: Paystack Dedicated Virtual Accounts; Monnify is the fallback — *amended by D-040 (one account per user, pots inside)*
One dedicated account number per site, issued by a partner bank under a CBN-licensed processor. Paystack has signed webhooks, a test mode, well-documented APIs, and a name owners recognise.
- **Condition before any real money:** written confirmation from Paystack that prefunded balances held for scheduled bill payment are an accepted use of dedicated virtual accounts on our account type (PLAN B3). If they say no, switch to Monnify reserved accounts (Moniepoint). Only the adapter changes.
- **Pilot exposure limit:** ops policy of at most ₦200,000 balance per site and ₦5,000,000 total float until the licence position is confirmed by a lawyer. An excess transfer is credited, and the owner is told the limit.
- **Revisit** at ~₦50m monthly volume: move to a banking-as-a-service provider where each site balance is held in a custodial structure at a licensed bank, or apply for our own licence.

### D-023 The site phone may send LOW by default
Yes, on by default. For the first segment (D-021) a parent sending LOW is the main use. The exposure is bounded by the weekly cap, the minimum gap and one open order. The owner gets one line each time ("Mum's phone asked for light. Paid ₦15,000 for meter ending 6781."). The owner can turn it off per site.

### D-024 Vend partner: VTpass for the IKEDC sandbox and pilot; BuyPower as the second adapter
VTpass has a public sandbox, electricity for all DisCos behind one API, and a transaction requery endpoint, which is our `fetch(partnerRef)`. It is quick to integrate for a single developer.
- If its callbacks are not signed, we do not trust them: settlement comes only from requery (INV-13 allows that).
- BuyPower is electricity-first and is the adapter we add for failover once volume justifies a second.
- Before signing: commission per DisCo, requery reliability, how multi-token (KCT) vends are returned, and settlement terms. These go in PLAN B2.
- **Revisit** if pending vends older than 60 minutes exceed 1% in the sandbox week.

### D-025 SMS: Termii first, Africa's Talking second
Termii for Nigeria: transactional (DND) route and sender ID registration for "Constant". Africa's Talking is the failover and becomes primary in Kenya and Ghana (EXPANSION.md). Both sit behind `Messaging`.

### D-026 Hosting: one managed platform in Europe for the pilot
A managed PaaS (Render, Frankfurt region) running `api`, `worker` and managed Postgres 16 with point-in-time recovery. One founder should not run infrastructure.
- NDPA: the privacy notice states the cross-border transfer and its basis (consent and contract). Data held: phone, meter (encrypted), transactions.
- **Revisit** before 1,000 paying sites, or earlier if a funding or vend partner requires in-country or in-Africa hosting. The next step then is AWS af-south-1 or a Nigerian data centre.

### D-027 No mobile app — *superseded by D-029*
Not in v1, and not as the next thing after v1. See PLAN "Why no app". The first owner-facing screen, when evidence asks for one, is a read-only web page reached by a one-time WhatsApp link, not a store app.

---

## Scope change: from "electricity calendar" to "prepaid autopilot" (2026-10-06)

The founder's real problem is running out without knowing: data mid-call, the meter at night. The calendar product only treated the symptom. These decisions follow from that. Details in `docs/PRODUCT.md`, `docs/SENSING.md`, `docs/ROADMAP.md`.

### D-028 Constant is a prepaid autopilot: data, airtime and electricity first
*Supersedes the "electricity only" line of the spec.* Data and airtime come first because they are fully automatable today: the phone measures usage and the network credits the bundle directly. Electricity follows on the same wallet, ledger and rules. TV, subscriptions and hardware are later phases.

### D-029 An Android app is required — *supersedes D-027*
D-027 said no app because WhatsApp could do everything the calendar product needed. Measuring data cannot be done from WhatsApp: only an app on the phone can read the phone's data usage and run a USSD balance check. Android first (most Nigerian phones). iPhone later, with fewer automatic features, because iOS allows neither. WhatsApp and SMS stay for receipts, commands and people without the app.
- Permissions: usage access (total mobile bytes only) and phone (USSD). Never SMS, contacts or per-app usage. Each permission is explained in one sentence before it is asked for.
- Native Kotlin for the sensor parts (usage stats, USSD, background work), because cross-platform frameworks wrap these poorly. The screens can be native too; one platform at a time.

### D-030 First users: people like the founder — *supersedes D-021 as first segment*
Urban Android users in Lagos with a data plan and a prepaid meter at home. They have both problems every week, and their own phone is the sensor. Diaspora owners and landlords stay as the Phase 3 "remote lines" segment.

### D-031 Pricing by product — *amends D-020*
- **Data and airtime:** sold at face value. Constant earns the partner's discount. A ₦100 fee on a ₦1,000 bundle would be 10%, which nobody accepts.
- **Electricity:** ₦100 per token delivered stays (D-020).
- **Later, Constant Plus (monthly):** family lines, spare-token float, Constant Eye rental, subscriptions. Not before Phase 3.
- Confirm partner discounts per network in PLAN B2 before launch; if the discount on data is too thin, revisit.

### D-032 What can trigger an automatic buy
A buy is triggered by a reading at or below the owner's line, from a source listed in `docs/SENSING.md` "How readings feed the rules":
- Data is only bought on a measured balance: USSD, or the usage counter with a USSD calibration under 24 hours old. Never on a forecast, because bundles expire.
- Electricity may also buy on the pessimistic forecast, only if the owner opts in, because units don't expire and early costs little while late means darkness.
- Silence never buys. Invariant 3 now reads: silence alone never creates a buy.
- All caps, the minimum gap, freeze, balance and one-open-order checks apply to every trigger.

### D-033 "Always one token ahead" for electricity
An optional mode that keeps one unkeyed token on the household's phone. When it is marked used, or a reading shows it was keyed, the next spare is bought. It covers forecast error without any hardware. It ties up one token's worth of the customer's money, and the app says so.

### D-034 Forecasts are plain statistics, not an LLM
Usage rates come from purchases and readings, with a confidence range. They decide when to ask for a reading, and (opt-in, electricity only) when to buy early. They live in `packages/rules` as pure functions with tests. Invariant: a forecast never raises a cap or an amount.

### D-035 Subscriptions, including AI tools, are Phase 4 and conditional — *amended by D-039*
Naira-funded virtual cards, one per subscription, locked to one merchant and capped at its price. They need a stable licensed issuer, FX disclosure, chargeback handling, and confirmation from the issuer and each merchant's terms. This is the only product where a dollar price is shown, next to the naira charged. Until then, AI-tool renewals are out of scope.

### D-036 Hardware (Constant Eye) is Phase 4, after a software retention signal
Pulse reader, clamp, or beep detector, rented monthly, never wired into DisCo equipment. Built only once the software-only light product shows that homes keep using it.

### D-037 "Site" becomes "line" in the data model
A line is one thing that can run out: a SIM's data, a SIM's airtime, a meter, a TV decoder. Each line has an owner, an optional person at the other end, a product, a threshold, an amount, caps, a status, and readings. The electricity rules written in Phase 1 (`decideSchedule`) become one strategy among several; caps, gap, freeze and the ledger are shared.

### D-038 Electricity is nationwide; DisCos are data, enabled one by one — *corrects the IKEDC-only assumption*
IKEDC serves only part of Lagos. EKEDC serves the rest of Lagos, EEDC serves Enugu and the South-East, and every other region has its own DisCo. Data and airtime work nationwide from day one, so electricity has to as well, or most users can only use half the product.
- DisCos are rows in a `utilities` table (code, name, states served, vend product id, enabled), never constants in code. Names and boundaries change: since the Electricity Act 2023, some states are setting up their own regulators and distribution arrangements.
- The vend partner (VTpass) sells for all DisCos through one API, so adding a DisCo is configuration plus testing, not a new adapter.
- **Gate per DisCo** before it is enabled for customers:
  - meter lookup returns a name;
  - a sandbox or live test vend settles;
  - units are returned with the token;
  - multi-token (key change) handling is seen or documented;
  - requery works.
  Then 50 real vends with clean reconciliation before it is advertised.
- First wave: IKEDC and EKEDC (Lagos), EEDC (Enugu and the South-East), AEDC (Abuja). Then IBEDC, PHED, BEDC, KEDCO, KAEDCO, JED, YEDC and Aba Power, in order of where users sign up.
- Users on a DisCo that isn't enabled yet still get data, airtime and alert-only for light, and join a waitlist for that DisCo.

### D-039 Subscriptions, including AI tools, move up to Phase 3 — *amends D-035*
The trigger is easy: a subscription renews on a known date every month, so this is date-based, like TV, with no sensing at all. Constant tops up the subscription's card a day before renewal; the merchant charges it; Constant confirms and sends a receipt. If the wallet is short, the owner is told three days ahead, not on the day.

The hard part is the payment rail, not the automation. Paying ChatGPT, Claude or Gemini needs a card that works with foreign merchants, funded from naira. Design:
- one virtual card per subscription, locked to that merchant and capped at that month's price plus a small FX margin;
- the card is funded only for the renewal, and holds zero otherwise;
- the naira amount and the dollar price are both shown, with the rate used.

Moved to Phase 3, alongside TV, **only if** a licensed card-issuing partner is signed by then (PLAN B9). Without one it stays in Phase 4. Also check each merchant's terms, chargeback handling and the issuer's FX rules.

## The product is "set it once, never think about it again" (2026-10-06)

### D-040 Money set aside in pots; cancel, reschedule, pause or withdraw at any time — *amends D-022*
One Constant account per user, funded by bank transfer into the user's own account number, instead of one virtual account per site. Inside it, a **pot** per line (DSTV, Light, Data, ChatGPT…).
- A pot pays only its own line. Moving money between pots needs the user's explicit permission, every time.
- Cancel returns the pot to the main balance. Pause and reschedule move or stop the next payment.
- Withdraw to a bank account in the user's own verified name at any time. Money committed to an open order is the only part that can't be withdrawn (`decideWithdrawal`, INV-36). Payouts stop with the same kill switch as vending.
- Consequence: Constant now holds money people can withdraw. That is stored value, which is regulated. The funding partner's licence must cover deposits, pots and withdrawals; identity checks (BVN/NIN tiers) apply as balances grow; the money is never in an account owned by the company or its staff (PLAN B4).

### D-041 Cable TV is a Phase 1 product
DSTV, GOtv and StarTimes renew on a known date, are sold through the same vend partner, and are credited directly to the decoder. Nothing to sense, no token to key in: the simplest fully automatic product, and a strong first proof of the pots and the money path.
- Decoder lookup shows the name, plan and expiry; nothing is paid before the user confirms.
- Renew the same plan the day before expiry. Plan changes apply from the next renewal.
- A provider price rise above the user's cap is asked about once, never paid silently.
- Showmax and other streaming are subscriptions (D-039), not cable.

### D-042 Running-low probability reminders
For every line, `packages/rules/src/forecast.ts` computes the probability of running out within the next 48 hours from the line's daily usage (mean and spread), plus a cautious date (20%) and a likely date (50%).
- Remind at 60% or more, at most once per line per 24 hours, never between 22:00 and 07:00 local time. All of these are settings with those defaults.
- If autopilot and the pot cover it, the reminder is a heads-up; otherwise it asks the user to act.
- Fewer than 3 days of history: "still learning", never a made-up number.
- Statistics only (D-034). A reminder never moves money.

### D-043 Wallet runway: warn before a renewal fails for lack of money
`walletRunway` walks all upcoming renewals (scheduled) and refills (estimated) in date order against the money set aside. It names the first one that would fail and by how much. Sent with the payday reminder and at least 3 days before a shortfall.

### D-044 Ideas backlog lives in `docs/IDEAS.md`
Ideas are scored by effort, risk and phase. They enter PLAN only when their phase arrives and their evidence exists. This stops scope creep while keeping good ideas visible.

## Field realities and money rails (2026-10-06, after review in `docs/REVIEW-2026-10-06.md`)

### D-045 Data: unknown is never low — *amends D-032 and INV-27*
USSD often answers with a menu or "you will receive an SMS". Android's `sendUssdRequest` gets one reply only. So:
- A failed, menu or SMS-deferred reply never updates the balance and never triggers a buy.
- Network parsers extract the **main** data balance only. Night, social and app-only bundles are excluded.
- The user picks the SIM on dual-SIM phones.
- Auto-buy only plans known to add to an active bundle (stacking map, PLAN B7). Otherwise ask.
- Buy automatically on a network reading under 24 hours old. On the phone's count alone, buy only if the owner opted in, and label it estimated. Otherwise ask with one tap. (`decideDataRefill`)

### D-046 Data calibration without reading SMS
When a network won't return the balance in one USSD reply: the user can **share** the network's balance SMS to Constant from their SMS app (Android share sheet; no SMS permission), share a **screenshot** of the network's own app (read on the phone), or **type** it. Each counts as a calibration with its source recorded.

### D-047 Light: read the indoor keypad (CIU)
Most prepaid meters in Nigerian homes are split: the measuring unit is outside, the keypad with the balance is inside. Onboarding asks for the meter brand. The app shows that brand's balance code from a guide kept as data. Codes are added only after they are seen working in the pilot, never guessed. A photo whose number looks like a meter number (11–13 digits) is rejected.

### D-048 Light forecasts count grid hours, and say how sure they are
- Usage is measured per hour of grid supply, from units on vend receipts (after any debt deduction) and readings.
- Expected supply starts from the meter's NERC band minimum (A 20h, B 16h, C 12h, D 8h, E 4h). It is replaced by the household's one-tap answer: "Was there light yesterday: morning, afternoon, night?"
- Confidence: under 2 readings say "still learning"; under 4 readings or 7 days say "about Thursday, from 3 readings" with no percentage; after that, the probability may be shown. (`lightForecastMode`, `unitsPerSupplyHour`, `expectedSupplyHoursPerDay`, `daysOfLightLeft`)

### D-049 Spare token timing
Buy the spare when the cautious run-out is 3 days or less away. Only one at a time. No buy-early while a spare waits. Remind the household to key it in after 14 days, because old tokens can be rejected after key changes and meters can refuse credit above their maximum. (`decideSpareToken`)

### D-050 Pilot homes and a marketing gate (from review)
- The light concierge homes are chosen where the founder can visit them, on whichever DisCo that is. The DisCo plan (D-038) is unchanged.
- "Withdraw any time" is not advertised until the funding partner's written confirmation (B4) is signed. The feature itself is unchanged (D-040).

### D-051 Money rails: Base for users, Arc for treasury, Stellar later — *amends D-011*
Full design and sources in `docs/RAILS.md`.
- **Accounts:** phone/email OTP via CDP Embedded Wallets, an ERC-4337 smart account on Base, gas sponsored.
- **Dollar deposits:** USDC or USDT on Base only.
- **Automatic charging:** a spend permission per line, at most a stated dollar amount per period. Charge on chain first, vend from a prefunded naira float, off-ramp via Paycrest on Base to replenish.
- **Arc:** treasury and settlement. USDC-only deposits for Arc holders, bridged with CCTP.
- **Stellar (Phase 3):** an optional Soroban cap and audit trail per line, plus Stellar USDC deposits via CCTP, fully sponsored.
- **The naira path is unchanged.**

### D-052 No Circle Agent Stack, no x402
Those are for AI agents paying for services. Constant is a person approving a capped bill, and no model is on the money path.

### D-053 Chain words appear only where the user is handling dollars — *amends CLAUDE.md rule 10*
"USDC", "USDT", "Base" and an address appear only on the Add dollars and Withdraw dollars screens, and in dollar receipts for that user. Never in SMS, never to the person at the premises, never to naira-only users.

### D-054 Deliver tokens and messages on the user's chosen channel: WhatsApp, Telegram, SMS or email
Each person picks and orders their channels.
- A token is sent on the first linked channel. If it fails, or isn't confirmed within 5 minutes, the next one is tried. SMS is always the last resort for a token.
- Every attempt resends the same stored token. Delivery never buys again.
- Telegram is linked only by a one-time code from the app, because Telegram doesn't share phone numbers.
- Email never carries the token in its subject.
- Rule: `nextDeliveryStep` in `packages/rules/src/delivery.ts`. Details: `docs/DELIVERY.md`.

### D-055 A developer platform is on the roadmap (Phase 6)
Constant's rails (bill payments, autopay, forecasts, delivery, stablecoin autopay on Base and Arc) will be opened to other developers through a versioned API, webhooks and SDKs once our own app is stable. Every call goes through the same `packages/rules`, ledger and caps; no API bypasses them. Gate and order in `docs/ROADMAP.md` Phase 6. This expands IDEAS F5.

### D-056 Privy for sign-in and embedded wallets — *amends D-051 (account layer)*
The app uses Privy: Google, email, SMS, passkey and wallet sign-in, and a self-custodial embedded Ethereum wallet created for anyone who doesn't sign in with a wallet (`createOnLogin: users-without-wallets`).
- Supported chains: Base and Arc mainnet (chain 5042, `rpc.mainnet.arc.io`).
- Accepted stables match INV-46: USDC and USDT on Base, USDC on Arc.
- Replaces CDP Embedded Wallets as the account layer. Spend permissions for scheduled charges (RAILS) are still planned on a smart account. Before the dollar path goes live, confirm Privy's smart-wallet support for ERC-4337 spend permissions on Base (PLAN B11).
- `/app` is a working preview:
  - Real sign-in and real on-chain balances.
  - Bills, readings, forecasts and reminders computed by `packages/rules`.
  - The plan is stored on the user's device until the backend (PLAN steps 3–4) exists.
  - Bills are not paid until the licensed partner is live.

### D-057 The first real bill is cable TV — *from the 2026-10-10 review*
One bill, stored on a server, that spends money and delivers a result, before any new screen. Cable TV (DSTV, GOtv, StarTimes) goes first because it needs no sensor and no token (D-041).
- **Rule:** `decideRenewal` in `packages/rules/src/renewal.ts`. The amount is always the provider's fresh lookup price, never the client's. A price above the user's limit is asked about once (INV-39), never paid.
- **Timing:** renew at 07:00 Lagos the day before the plan ends. If the lookup shows the plan already runs more than 3 days, someone renewed it elsewhere: move the run, pay nothing (INV-51).
- **Retries:** short money or a price above the limit is told once per cycle and rechecked hourly, so money added later the same day still renews. A failed payment is retried after 2 hours; 3 failures in a cycle pause the line and page a person.
- **Fee:** none. Cable is sold at face value like data and airtime (D-031); Constant earns the partner's commission. The fee table is data (`fees`), so this can change.

### D-058 Orders are the queue; money is held, not debited, while a renewal is in flight — *amends ARCHITECTURE (pg-boss)*
- The `orders` and `notices` tables are the work queues. The worker claims rows with row locks. Creating an order and queueing it is one insert in one transaction, which is what pg-boss was chosen for, without a second schema to run.
- The vend and fee ledger entries are still written once, at delivery (INV-13). Until then the order's amount is **held**: available = ledger sum − open orders without a vend entry (`availableBalance`, INV-52). A user with two bills due the same morning can't spend the same naira twice.
- VTpass's request id is the partner reference. It is saved on the order before the call, so a crash can always be asked about (INV-8). VTpass webhooks are unsigned, so they only trigger an immediate recheck; settlement comes from the requery (rule 6).

### D-059 Hosting: Render, Frankfurt — *implements D-026*
API (web service), worker (background worker) and Postgres 16 on Render in Frankfurt, from `render.yaml`. The web app stays on Vercel and calls the API with the user's Privy access token. Steps: `docs/GO-LIVE.md`.

### D-060 Base and Arc: users' own addresses, watched server-side — *implements D-051, D-056 (first step)*
- The server learns each user's EVM addresses from Privy's API (embedded and linked wallets), never from the browser. An address belongs to one user only.
- The worker reads USDC and USDT transfers into those addresses on Base (12 confirmations) and USDC on Arc (final in under a second), records each once (`chain_deposits`), and tells the user. The money stays in the user's own account: nothing is credited to the naira ledger, nothing is moved.
- By default only the accepted token contracts are queried, which works on public RPCs. With a paid RPC, `DEPOSITS_ALL_TOKENS=true` also records anything else as quarantined and warns the user once a day (INV-46).
- Next: per-line spend permissions on Base so a due bill can be charged from the user's dollars (RAILS "How an automatic payment works"), then the Paycrest off-ramp and an Arc treasury with CCTP (Base domain 6, Arc 26).

### D-061 Chain facts live in one file
`packages/chains/src/config.ts` holds every address, chain id, CCTP domain and confirmation depth, with where each was checked. Checked 2026-10-10: Arc chain 5042, USDC at 0x3600…0000 (6 decimals), CCTP domain 26; CCTP domains Base 6, Stellar 27; CCTP V2 TokenMessenger 0x28b5…cf5d and MessageTransmitter 0x81D4…4B64.

### D-062 Stellar: a public, tamper-evident record of every payment — *brings forward part of D-011 and D-051's Stellar role*
- Hourly, the worker puts every newly settled renewal into a Merkle tree and writes the root as the memo of a Stellar transaction from Constant's own account (a no-op operation; fee 0.00001 XLM paid by Constant).
- Each receipt page shows the payment and a "Public record" check that runs in the reader's browser: it recomputes the receipt's fingerprint, walks the proof to the root, and links to the transaction.
- A receipt commits to its random 128-bit id, amount, currency, provider, last 4 digits and time. No name, phone or full number. Customers never see the word Stellar (rule 10); the page says "public record".
- Batches are saved before they are sent, so an outage only delays the record. Tested live on Stellar testnet on 2026-10-10.
- The Soroban mandate (an on-chain cap per line) and Stellar USDC deposits via CCTP stay in Phase 3.

### D-063 Paying naira bills from USDC on Base, with spend permissions — *implements RAILS "How an automatic payment works"*
- **Account:** the user's Privy smart wallet, a Coinbase Smart Wallet on Base, with the embedded wallet as its signer. Stablecoins are deposited there.
- **Permission:** per bill, the user signs one EIP-712 SpendPermission for Coinbase's Spend Permission Manager (0xf852…67Ad, checked against `getHash` on Base mainnet 2026-10-10): USDC only, at most the bill's naira limit at today's Paycrest rate plus 8%, every 30 days, for a year. The app first adds the manager as an owner of the smart wallet (once, gas sponsored), and refuses any manager or token other than the pinned ones, whatever the server says.
- **Checks:** the API re-derives every field (account is the user's own smart wallet from Privy, spender, token, period, dates, allowance ≤ 125% of a fresh proposal) and verifies the signature (ERC-1271 / ERC-6492). The API knows only the spender's address; the worker alone holds its key.
- **When a bill is due:** `decideDollarRenewal` applies every naira rule, then: an approved permission, a rate under 10 minutes old, room in this period, money in the wallet. The worker re-checks on chain, signs the spend transaction, saves its hash and bytes, then sends it; after 5 confirmations it credits exactly the order's naira to the user's balance, and only then does the normal vend run (INV-15, INV-45). A failed vend leaves that naira in the user's balance.
- **Unclear:** a charge not mined is re-sent byte-for-byte after 10 minutes, never re-signed; after 60 minutes a person decides and the line is frozen. Nothing is vended meanwhile.
- **Stop:** effective immediately in Constant; the on-chain revoke is sent by Constant's spender (`revokeAsSpender`), so the user pays no gas. Cancelling a bill revokes too.
- **Next:** sweep the spender's USDC to the Arc treasury (CCTP) and off-ramp through Paycrest to refill the naira float; reconciliation of charges ↔ vends ↔ off-ramps. USDT later (spend permissions take any ERC-20).

### D-064 Guards on the dollar path — *from the external review, 2026-10-10*
Adopted. The review's point: the remaining risk isn't another network, it's a server key that can pull every permission, and a naira float that must exist before any USDC is taken.
- **Pinned spender:** the app only signs permissions whose spender equals `NEXT_PUBLIC_SPENDER_ADDRESS`, fixed at build time. A compromised API can't redirect users' permissions. (The manager and USDC addresses were already pinned.)
- **Limited blast radius:** charged USDC is swept from the hot spender to `TREASURY_ADDRESS` (required in production). All dollar charges together are capped per 24 hours (`DOLLAR_DAILY_LIMIT_USD`, default $500); passing it switches dollar charging off (`system_flags.dollar_charges_enabled`) and pages a person. Each user's own cap is still enforced on chain.
- **Float first:** no USDC is taken unless the VTpass balance covers the order plus a margin. Otherwise the charge waits and a person is paged (once an hour).
- **Screening:** the user's smart account and every address that sent it accepted tokens are screened with Circle's Compliance Engine before that money is used. A match freezes the user and pages a person; the user sees only a generic failure. An outage leaves money unused, never cleared. Required in production. Circle lists no Base or Arc network, so EVM addresses are screened as `ETH` (configurable).
- **Gas sponsorship:** the user's one transaction (adding the manager as an owner) is sponsored with a narrow paymaster policy (GO-LIVE). Constant's spender pays for approve and revoke itself.
- **Not adopted, as the review also said:** MoneyGram ramps, a Stellar wallet at sign-up, Agent Stack/x402, a third deposit network. Circle Gateway/CCTP stays for Constant's own treasury, later.

### D-065 An operator API, with an audit trail
Everything the system refuses to guess ends with a person: an order in `needs_human`, a frozen line or user, a tripped switch. `/ops` (bearer `OPS_TOKEN`, operator named in `x-ops-actor` on every write, a note on every action, all in `ops_actions`) lets them settle it without SQL. Alerts are emailed to `OPS_EMAIL` once. Unfreezing someone frozen by sanctions screening needs an explicit compliance confirmation. A second-operator approval is planned once there are two people (ARCHITECTURE "Security").

### D-066 Nightly reconciliation — *implements PLAN step 9*
`checkBooks` compares, for the last 35 days: every paid order has exactly its vend and fee entries and nothing else does; every confirmed dollar charge credited exactly its naira; every credited funding event exactly its amount. It asks VTpass about paid orders from the last 7 days and Base about recent charges. Runs at 02:00 Lagos and on request. Any mismatch switches off vending, dollar charges and payouts, and pages a person (INV-12).

### D-067 Naira withdrawals to the user's own account — *implements D-040; marketing still gated by D-050*
Built and switched off (`payouts_enabled`) until Paystack confirms in writing. Only to an account whose bank name contains the account holder's first and last names (the name on their Constant account number); a new or changed account waits 24 hours. The amount is held in the ledger the moment it's requested; `decideWithdrawal` never releases money held by open orders. Paystack transfers are idempotent by our reference, saved with the request; unclear outcomes are verified, never resent with a new reference; money comes back only on a definite failure or reversal.

### D-068 Refilling the naira float from charged USDC
When the VTpass balance drops below `FLOAT_LOW_NGN`, charged USDC on the spender is sold through Paycrest on Base straight into the VTpass funding account, up to `FLOAT_TARGET_NGN`. One off-ramp at a time; the order is saved by reference before Paycrest is called and the transfer by hash before it's sent; room is left for Paycrest's fees. The sweep to treasury waits while the float is low or an off-ramp is in flight. Paycrest webhooks (HMAC-SHA256) only finalize a funded order; the worker polls otherwise.

### D-069 Paying bills from USDT on Base as well as USDC — *implements RAILS "How an automatic payment works" (USDT)*
- **Same mechanism, one permission per token:** Coinbase's Spend Permission Manager takes any ERC-20, so a bill may hold a USDC permission and a USDT permission, signed separately, each capped at the bill's naira limit at that token's own Paycrest rate plus 8%. The manager approves the exact amount and pulls it in the same call, so USDT's approve quirk (non-zero to non-zero) can't block a charge.
- **Which token pays:** `decideStablesRenewal` runs the dollar rules for each allowed token, USDC first, and the first token that can pay the **whole** bill pays it. A bill is never split. If none can, the user hears the most useful reason once (add funds, raise the limit, confirm again); a stale rate is retried quietly.
- **Pinned:** the app signs only for USDC (`0x8335…2913`) or USDT (`0xfde4…bb2`) on Base, the contracts Paycrest lists (checked live 2026-10-11, with `GET /v1/tokens?network=base`); the API refuses any other token even with a valid signature.
- **After the charge:** charges record their token; both tokens are swept to the treasury; the off-ramp sells whichever token the spender holds most of. Both count towards the daily dollar limit at $1 each.
- **Fork-tested** (`scripts/fork-base.mjs`, 2026-10-11): signing, approveWithSignature, USDT and USDC charges, the cap, a wrong spender, revokes and the sweep, on a copy of Base mainnet through Coinbase's live contracts. It found a bug that predates USDT: the manager keeps `isApproved` true after a revoke (it sets a separate revoked flag). Constant now asks `isValid`, and a permission the user revoked from their own wallet is recorded as revoked and the bill goes back to naira if no other token is on, instead of a charge that would fail every cycle.
- **Renamed:** funding `usdc_base` → `stables`; `charges.usdc_micro` → `amount_micro` (migration 0007). Routes `/v1/lines/:id/usdc…` → `/v1/lines/:id/stables…`.
- **Next:** USDC on Arc (task in PLAN): confirm Privy smart wallets on Arc, then deploy Coinbase's audited contracts unchanged on Arc testnet, prove one bill end to end, review, then mainnet.

### D-070 USDC on Arc pays bills too, without Constant ever holding users' money — *revises RAILS "Arc" (bridge through a Constant-managed address)*
- **Why not the RAILS route:** RAILS planned Arc deposits into a Constant-managed address, bridged to the user's Base account. That makes Constant hold user funds in transit, which can bring licensing (SEC/CBN VASP rules) and one more hot key. D-060 already keeps money in the user's own account; this keeps that promise on Arc too.
- **How:** the same mechanism as Base. Coinbase's Spend Permission Manager and its PublicERC6492Validator, deployed on Arc at **the same addresses as on Base, with the same code**: built from coinbase/spend-permissions v1.0.0 with solc 0.8.28 (`scripts/arc/rebuild-initcode.sh`), deployed through the standard CREATE2 deployer with salt 0 like Coinbase's own script (`scripts/arc/deploy-spend-permissions.mjs`). The address is a hash of the code, and the script also compares the deployed code with Base's (only the chain id and the EIP-712 domain built from it differ) and reads the domain back. No contract of Constant's own.
- **Checked 2026-10-11:** on Arc mainnet the Coinbase Smart Wallet factories (v1, v1.1) and their implementations, EntryPoint v0.6 and v0.7, and the CREATE2 deployer exist; the manager doesn't yet. Arc testnet lacks the wallet factory too (the proof copies mainnet's code). Arc's USDC ERC-20 interface supports approve/transferFrom (Arc docs), which the manager uses; a local fork can't run Arc's native USDC transfers, so only the real testnet proves that.
- **Order:** Base USDC, Base USDT, then Arc USDC; the first that can pay the whole bill pays (INV-78).
- **After the charge:** Paycrest doesn't list Arc, so Constant moves its own charged USDC from Arc to Base with CCTP V2 (`bridges` table: approve and burn signed and saved before sending, Circle's attestation, mint on Base saved before sending; one at a time; Circle's fee capped, 0 today; $1 kept on Arc for gas, which is paid in USDC). Then the Base sweep and off-ramp take over. Only the spender's own balance, minted to its own Base address.
- **Switch:** `ARC_AUTOPAY` (API and worker) and `NEXT_PUBLIC_ARC_AUTOPAY` (app), off by default. The worker refuses to start with it on if the manager isn't on Arc. Needs Privy smart wallets on Arc as a custom chain with Pimlico's bundler and paymaster.
- **Reconciliation** checks each charge on its own chain (it checked everything on Base before, which would have flagged every Arc charge).
- **Proof run:** `scripts/arc/proof-testnet.mjs` on Arc testnet and Base Sepolia. Run locally on 2026-10-11 against a chain with Arc testnet's id, a stand-in token and Coinbase's wallet code copied from Arc mainnet: every permission check passed. The real testnet run (Arc's native USDC, CCTP) waits for faucet funds.

### D-071 Choosing a provider: logos, the number first, a distributor grid
- **Mobile (airtime, data):** the phone number comes first; under it, the four networks are always shown as logo tiles. The one matching the number's prefix (NCC allocations) is selected as they type; one tap picks another, because ported numbers keep their old prefix. (A hidden dropdown on the number field was tried first; people didn't see it.) If they pick a network that disagrees with the prefix, the app offers the detected one once, without overriding them.
- **Electricity, TV, subscriptions:** a grid of provider tiles with search. Electricity has Prepaid/Postpaid tabs; a postpaid meter is a monthly bill paid on a day, not a top-up at a kWh level. DisCos not yet enabled show as "Soon" (D-038's waves).
- **Amounts:** a large amount field with quick picks (₦100–₦5,000 airtime, ₦500–₦10,000 data, ₦2,000–₦50,000 electricity).
- **Logos:** the providers' own, from VTpass's service catalogue (the partner that vends them), unaltered, on white tiles; current names (T2, formerly 9mobile; APL Electric for Aba). Bills show the provider's logo in lists and details.
- **Subscriptions:** logos taken from each service's own website, unaltered: ChatGPT from status.openai.com (chatgpt.com refuses automated requests), Claude from claude.ai, Gemini from gemini.google.com, Spotify from its web player's app manifest, Netflix's "N" vector from netflix.com set on black like its app icon. Re-check them when a brand changes.
- **Not copied from other apps:** cashback badges. Constant charges a flat fee and doesn't sell on discounts.

### D-072 QIE: a capped mandate contract, for the QIE Hackathon and beyond — *new funding rail; merges the Grok brief (2026-10-16) with our review*
- **Why:** the QIE Hackathon 3.0 (Mainnet Edition) rewards real products with traction, and pays half its prizes only on 90-day usage proofs; recurring bills fit. It requires a contract deployed on **QIE mainnet** (chain 1990). Plan, rules and metrics: HACKATHON.md.
- **What:** `ConstantMandate`, our first contract, written for this event: users deposit QIE's stablecoin, open a capped line per bill, and can withdraw or revoke at any time; only the line's spender can charge, within the period cap, once per order id; pause stops charges, never withdrawals; immutable token and treasury; no owner path to user money. Architecture: ARCHITECTURE "QIE".
- **Differs from Base/Arc on purpose:** QIE has no Coinbase Smart Wallet or spend-permission manager, and QIE Wallet is an injected EOA wallet, so the money sits in a contract the user controls rather than in their own account. Constant still can't take it except by a valid, capped charge.
- **Improvements on the Grok brief:** an `orderId` on every charge, refused if repeated (on-chain idempotency, matching persist-before-act); the user opens each line (spender pinned in the app); fixed period windows; measured deposits; immutable treasury; a vend failure keeps the user's credited naira refundable (D-063) instead of leaving a token "for a human".
- **Built (2026-10-16):** `contracts/qie` (Foundry, OpenZeppelin 5.4 pinned as submodules), 40 tests: 35 unit and fuzz, 5 invariants run through a handler that also tries owner and stranger attacks. Each rule was checked by breaking it on purpose (six mutations, all caught). Two changes found while writing it: order ids are scoped per spender (otherwise anyone could open a line on their own money and use ConstantUnits's future order ids first, blocking those orders), and `renounceOwnership` is disabled (an ownerless paused contract would stay paused; withdrawals would still work). On testnet the stablecoin is `TestStable` (tUSD, 6 decimals, open faucet), which refuses to deploy on chain 1990.
- **Not invented:** the stablecoin address. The explorer shows several look-alikes (QUSDC, QUSD, mocks); the official one comes from the QIE team, recorded with proof in `contracts/qie/addresses.json`; the deploy script refuses to run without it.
- **Open before deploy:** the stablecoin's backing and redemption, its route to naira (Paycrest doesn't list QIE; until then a low, separate daily limit and Constant pre-funds the naira float), and the organizers' answers on AI-assisted work and on projects started inside the build window.

### D-073 The landing page shows what Constant is built with, as logos
- **Two moving strips.** Under the hero, "Built with": the infrastructure the code actually integrates (Paystack, VTpass, Paycrest, Circle, Privy, Coinbase, Base, Arc, Stellar, Termii, Resend). In "You stay in control", the bills it pays, now as provider logos (the same files as the app, D-071).
- **Honest labels.** "Built with", never "partners" or "trusted by": none of these companies endorse Constant. A service appears only once the code uses it. QIE is listed (logo from qie.digital's own site icon) from 2026-10-16, the day before its integration (D-072) starts, at the founder's call. Remove a logo if a company asks.
- **Sources.** Each logo is the icon the company publishes on its own site, unaltered; Paystack's site blocks automated requests, so its mark is the image Paystack uses for its own social cards (its S3 asset bucket). Base and Arc reuse the marks already in `/tokens`.
- **People photos:** see D-074.

### D-074 The name is ConstantUnits; the landing page looks like a company, not a template
- **Name.** "Constant" is used by other companies, so the product is **ConstantUnits**: wordmark "Constant" in weight 600 followed by "Units" in weight 400. Code identifiers, packages and the repo keep `constant`. The SMS sender ID is limited to 11 characters, so it is `ConstUnits` (Termii registration). Before launch, check the name with CAC, the trademark registry and the domain.
- **Plain section labels.** Small uppercase labels with no pill border and no pulsing dot. Motion is reserved for things that move (the logo strips).
- **People.** "Made for everyday life" shows four photos of Nigerians taken in Lagos, Lekki and Ota, free under the Unsplash License: [@ninthgrid_](https://unsplash.com/photos/TRkyQgyb4c0), [@blakdave](https://unsplash.com/photos/wT-xJyLHcNA), [Oluwakemi Solaja](https://unsplash.com/photos/ZN52ZBFkw4Y), [Olumide Bamgbelu](https://unsplash.com/photos/Ciba8rvHYng). Unsplash+ photos (paid licence) are excluded. Each caption states what the product does. None is a quote or a testimonial, and nobody is named as a customer. Replace these with photos of real users, with their written consent, once we have them.

### D-075 Prices in one place; card, USSD and QR top-ups at cost — *from the BrewKeg review, 2026-10-16*
- **One source.** `packages/rules/src/pricing.ts` holds every price: the fee per bill kind (D-020, D-031), Paystack's local fee and the top-up limits. The pricing page (`/pricing`), `/llms.txt` (a plain summary for AI assistants), the home page's Pricing section and the FAQ are rendered from it, and a database test fails if the `fees` seed disagrees (INV-85). To change a price: migration and `pricing.ts` together.
- **Card, USSD, QR and pay-with-transfer** through Paystack Checkout, alongside the free transfer to the user's own account number. Paystack's fee (1.5% + ₦100, the ₦100 waived under ₦2,500, capped at ₦2,000) is added at cost and shown before paying, so the amount asked for lands in full; ConstantUnits adds nothing (INV-87). Saved before Paystack is called; credited once through `funding_events` by Paystack's transaction id, from the signed webhook or the verify call when the user comes back; a payment below the quote or not in naira is held for a person (INV-86). Off until `CARD_TOPUPS=true`, and under the same partner confirmation as the account numbers (D-040, PLAN B4).
- **Known cost:** a foreign card costs more than the local rate; the difference is absorbed (the actual fee is recorded per top-up to measure it).
- **Copy rules kept:** nothing promises withdrawals until D-050's gate lifts. "Unused money stays in its pot and doesn't expire" is true today (D-040).
- **Not copied from BrewKeg:** reselling AI model access below the vendors' list prices, or any pooled-capacity scheme. ConstantUnits renews the user's own subscriptions (D-039).

### D-076 The autopay fee: first bill free, then ₦50 per automatic payment — *superseded by D-077 the next day*
- **Why:** commissions on face-value bills (about ₦800 contribution per household a month) keep the lights on at scale but not early. The value is the automation, so that is what's charged for.
- **What:** ₦50 on every payment ConstantUnits makes automatically, on top of the bill's own fee (electricity keeps its ₦100 per token, D-020). The user's first bill on autopay, their oldest bill not removed, never pays it, so everyone can try autopay on the bill they forget most. Charged only with a delivered payment, written in the ledger with the vend like every fee; nothing on a failed or refunded payment. Stored per market (`markets.autopay_fee_minor`, `free_autopay_lines`) and published from `AUTOPAY` in `pricing.ts` (INV-88).
- **Shown:** on the pricing page, the home page, the FAQ, `/llms.txt`, and in the form when a bill is added, before anything is paid.
- **Later (not built):** Plus at about ₦1,500 a month waives the autopay fee for several homes and family lines; business pricing per line (REVENUE.md). Manual one-off buys, when they exist, carry no autopay fee.
- **Money in:** bank transfer to the user's own account number stays the main and free way to add money; card, USSD and QR sit behind "Other ways" (D-075).

### D-077 One fee per delivered bill — *supersedes D-076, amends D-020 and D-031; from the founder's pricing review with Grok, 2026-10-17*
- **Why:** commissions are too thin to be the business (VTpass's published rates: cable about 0.5–1.5%, electricity often under 1% and capped, data and airtime 2–3% on the API tier), and the "free" transfer in costs 1% up to ₦300. A ₦15,700 DStv renewal funded by a matching transfer can leave nothing. D-076 stacked ₦50 on electricity's ₦100 and made a whole bill free for good, so a person with only DStv would never pay.
- **What:** one fee per delivered bill, on top of its face value, nothing stacked: **data ₦50, airtime ₦30, cable TV ₦100, electricity ₦100.** Only when the bill is delivered (bundle lands, decoder renewed, token arrives); a failed or reversed payment costs nothing and a refund returns the fee (D-020). The **first delivered payment on a new account is free**, once per person: the user's first order that hasn't failed, decided with the user locked so two bills due together can't both be first (INV-88). Data and airtime autopay start at ₦500, so the fee stays a small share. No monthly plan.
- **Unchanged:** bank transfer to the user's own account number is free and shown first; card, USSD and QR behind "Other ways" at the processor's cost, shown before paying (D-075); stablecoins pay the same naira fee at the market rate. If Paycrest's off-ramp ever costs more than that, show it on the confirm screen like the card fee, never as a worse rate.
- **Shown:** four lines on the pricing page, the home page and /llms.txt, the FAQ, and in the form before a bill is added. No row for ChatGPT or Claude until ConstantUnits can pay one. Before freezing the numbers, replace the cautious commission rates in REVENUE.md with the ones in the VTpass agreement.

### D-078 Pxxl's free plan for testing the backend — *founder's request, 2026-10-19; implements D-059's "managed platform" for the test phase*
- **Why:** to run the API, worker and Postgres end to end with sandbox keys before paying for hosting. Pxxl's free plan (no card) gives 2 web service projects and 1 PostgreSQL database in Europe Central (Germany), the same region as the Render plan; paid plans are in naira.
- **How:** two projects from this repo, base directories `apps/api` and `apps/worker`, each with its own `pxxl.toml` (pnpm install and build from the root). Pxxl runs only services that answer on `$PORT`, so the worker now serves `GET /health` when `PORT` is set: 200 only while its order loop has finished a pass in the last two minutes, 503 otherwise. Render's worker has no `PORT`, so nothing changes there. Steps: docs/PXXL.md.
- **Limits:** no database backups on Free; memory, CPU and idling aren't published. Testing only: no real customers or mainnet until a paid plan with backups. Render (`render.yaml`, GO-LIVE.md) stays the production path.

### D-079 Every bill lives on the account, and the worker pays all four kinds — *founder's request, 2026-10-19*
- **Why:** data, airtime and electricity were kept in the browser's storage during the preview, so they were never paid automatically and were lost with the phone. A bill-payment product for mass use keeps everything on the account.
- **What:** `lines` holds every kind (data, airtime, electricity, cable, subscription). The phone number, meter or smartcard is encrypted and HMAC-indexed like the decoder (rule 5); the same number can have data and airtime. Each line has a schedule: **monthly** (07:00 Lagos on day 1–28, never twice within 20 days), **usage** (paid when the user reports it at or below their level, or taps "Top up now"; at most one top-up per 6 hours and never more than the line's weekly limit in any 7 days), **due_date** (cable, unchanged) or **none** (subscriptions: tracked only until a card issuer is in place, D-039). A website can't read a phone's data balance, so "monthly" is the fully automatic default and "when it runs low" depends on readings until the Android sensor ships.
- **Prices:** data is bought as the bundle the user chose, at the network's price that day; a bundle that now costs more than the limit is asked about, never bought; one the network stopped selling buys nothing. Airtime and electricity pay the amount set. Meters are looked up before saving and the name is shown.
- **Electricity tokens** are stored encrypted on the order, written into the message only when it is sent, shown only to the owner in the app, and never logged. A prepaid payment reported delivered without a token is asked about again through the usual rechecks before it settles.
- **Moving off the phone:** on the first app load with the API on, bills saved on the phone are created on the account and removed from the phone; one the account refuses (a meter that doesn't look up) stays, with the reason, until the person adds it again or drops it. A data bill without a bundle arrives paused for setup ("Choose a bundle").
- **Messages** use the user's own channel order, saved on the account, among the channels that work today (email, SMS).

### D-080 Sessions end after 7 days unused or 30 days in all — *founder's request, 2026-10-19*
- **Why:** a lost phone, a shared computer or a copied token shouldn't stay signed in to an account that moves money.
- **What:** the API records Privy's session id (`sid` in the access token) the first time it sees it. A session not used for `SESSION_IDLE_DAYS` (7) or older than `SESSION_MAX_DAYS` (30) is revoked: its tokens are refused (401 `session_expired`) even though Privy would still refresh them, and the app signs the person out with a short explanation. A new sign-in is a new session. "Sign out" ends the session on the server too; "Sign out of all devices" ends every session on the account. A session id can't be used by another account. The app also signs out after a week without a real tap or keypress, and doesn't poll while the tab is hidden, so an open tab doesn't keep a session alive by itself.
- **Not affected:** bills keep being paid while the person is signed out; the worker never needed a session.

### D-081 Privacy policy, terms, refund policy, and closing an account — *founder's request, 2026-10-20*
- **Why:** a payments product for the public needs these before launch: to keep partner accounts (Paystack), to meet the Nigeria Data Protection Act 2023, and so people know what happens to their money and data.
- **Policies:** `/privacy` (every service that receives personal data, from `lib/legal.ts`, with what it receives), `/terms` (liability limited to the payment in question plus 12 months of fees, Nigerian law), `/refunds` (undelivered bills cost nothing, fee included; delivered bills can't be reversed; unused money returned to a bank account in the user's name). The refund policy is linked beside each payment, not only in the footer.
- **No cookie banner:** the app stores only what it needs to work and has no analytics or advertising. Adding any would need a banner first.
- **Closing an account:** in the app, after typing DELETE. Refused while money is left or moving, and while stablecoins sit in the ConstantUnits wallet (closing deletes it with the sign-in). Erases identifying data, keeps the money record without it for five years, cuts the sign-in link, and detaches the account number so a later transfer is held for a person rather than credited to a closed account. Details: docs/LEGAL.md.
- **Business details:** shown from `NEXT_PUBLIC_LEGAL_NAME` and `NEXT_PUBLIC_LEGAL_ADDRESS` once the company is registered; until then the pages say they will be published before payments open.

### D-082 Telegram for tokens and receipts, STOP and START; SMS backs up tokens — *founder's request, 2026-10-20*
- **Why:** the website promises tokens "where you already are" and "send STOP". Telegram bots are free and need no business verification, so it is the first chat channel; WhatsApp follows Meta's business verification.
- **Linking:** Account → Connect makes a one-time code (15 minutes, single use) and opens `t.me/<bot>?start=<code>`. Only that code links a chat, so nobody can attach someone else's account; a chat belongs to one account at a time. Connecting puts Telegram first in the person's channel order; disconnecting removes it.
- **Webhook:** `/webhooks/telegram`, checked against `X-Telegram-Bot-Api-Secret-Token` in constant time and stored raw like every webhook. The API registers it at start when `API_PUBLIC_URL` is set.
- **STOP** pauses every active bill (marked `paused_by = 'stop'`); **START** resumes only those, monthly bills on their next day, never a missed one. Bills the person paused in the app stay paused. Telegram's automatic `/start` only greets.
- **Delivery:** the worker sends on the first channel in the person's order that works today (Telegram, email, SMS). An electricity token sent anywhere but SMS is also sent by SMS when a number and SMS are available.
- **Still to build for the website's promises:** WhatsApp (Meta verification), pots per bill, phone sign-in (Privy SMS for Nigeria, or our own OTP), reading the data balance and meter (the Android app).

### D-083 One pot per bill — *founder's request, 2026-10-20; the website's "One pot per bill. It can't be spent on anything else."*
- **What:** money can be set aside for one bill. That pot pays only its own bill; free money (in no pot) can pay any bill or fill a pot. A bill's payment takes from its pot first and the rest from free money. Another bill's pot is never counted as available (INV-94).
- **How:** in the append-only ledger. Each entry belongs to free money (`pot_line_id` NULL) or one bill's pot. A move is two entries summing to zero (`kind = 'pot'`), so a user's balance is still the sum of their entries and reconciliation is unchanged. A delivered payment writes its vend and fee from the pot first; the first entry keeps the original key, a second gets `:free`.
- **Rules:** `packages/rules/src/pots.ts` (`splitDraw`, `freeCommitted`, `availableForBill`, `decidePotMove`), property-tested. Moves need the user locked; a pot can't be emptied while its bill's payment is in progress; removing a bill returns its pot to free money; withdrawals use free money only. Bills paid from stablecoins don't touch the pot (their naira arrives for that payment).
- **App:** each bill shows what is set aside, how short it is of the next payment, a one-tap "Set aside ₦X for the next payment", and Add / Move back. Money shows how much is in pots and how much is free.
- **Later:** filling pots automatically when money arrives (a split chosen by the person), and a pot that renews by itself every month.

### D-084 Pots fill themselves when money arrives — *founder's request, 2026-10-20; follows D-083*
- **What:** each bill may have a level ("keep ₦X set aside"). When a bank transfer or card top-up is credited, the new money fills pots up to their levels, the bill due soonest first; whatever is left stays free. Money already free stays where the person left it, and stablecoin naira credited for a payment never fills pots.
- **How:** `planAutoFill` in `packages/rules/src/pots.ts` (never moves more than arrived, never fills a pot past its level; property-tested), applied in the same transaction that credits the money, keyed by the payment's id so a replayed webhook fills nothing twice. The "money added" message says how much was set aside.
- **App:** on each bill's pot, "Fill this pot automatically when money arrives" → a level, suggested from the next payment; Change or Turn off.

### D-085 Bills paid from USDC on Stellar, through our own Soroban mandate — *founder's request, 2026-10-23; brings forward D-051's Stellar phase and the mandate of D-011*
- **Why:** a Stellar grant needs a real Stellar payment path, not only the receipt record (GRANTS.md). Stellar USDC (Circle) is common with Nigerian and diaspora users, fees are tiny, and Soroban lets the cap live on chain instead of in our database.
- **The contract (`contracts/mandate`, Rust, soroban-sdk 29, protocol 29):** one mandate per bill: owner, cap per period, period, end. `create` is signed by the owner and, inside the same signature, approves the contract to spend at most what the mandate can take over its life (summed across the owner's mandates, never overwritten). `charge(id, charge_id, amount)` is the operator's only power: within this period's cap, never twice for the same `charge_id`, straight to the treasury. `revoke` by the owner (which also lowers the token allowance) or the operator. `remaining` is never more than the allowance left. Admin, treasury and code are upgradable only by the admin. 14 unit tests.
- **The user never holds XLM:** Constant sponsors the account and its USDC trustline (the user signs one transaction hash), and is the source and fee payer of every contract call; the user's only actions are signatures. A mandate lasts up to 115 days (the token allowance's life on the network); the app asks to renew it.
- **Deterministic signatures:** every argument of the inner token approve comes from the call's arguments and stored state, never the current ledger, so the user's signature still matches when the transaction lands a few ledgers after simulation (found on testnet: the first version used the ledger number and failed).
- **Backend:** one `ChargeRail` interface (apps/worker/src/rails.ts) for Base, Arc and Stellar, so renewals, charges, guards, notices and reconciliation are the same code. On Stellar: the charge id is sha256 of the order id; a transaction is saved before it is sent; one not on the ledger past its time limit is provably never going to be, so it is built again ("expired") instead of going to a person; a signature that lapsed before it was registered asks the user to sign again. The worker's key (`STELLAR_OPERATOR_SECRET`) is the contract's admin; the API holds only a sponsor key (`STELLAR_SPONSOR_SECRET`) that opens accounts and can't charge; anchoring keeps its own key.
- **API:** link a Stellar account by signing a message (SEP-53), sponsored onboarding, a proposal per bill, the signed authorization, stop. Signatures are accepted as hex or base64, or as the wallet's signed transaction, so a browser wallet (signMessage, signTransaction, signAuthEntry) or an embedded wallet's raw signing both work. Cable TV only, like the other stablecoins.
- **Proven on testnet (docs/proof):** `scripts/stellar/proof-testnet.mjs` (the contract's rules with Circle's testnet USDC) and `scripts/stellar/e2e-testnet.mjs` (the real API and worker take a bill from linking to paid and revoked).
- **Not yet:** mainnet (needs a funded operator and sponsor, an RPC provider, and Stellar sanctions screening: until it exists production holds every Stellar charge); the app's screens for it; turning treasury USDC on Stellar into naira (Paycrest doesn't list Stellar: CCTP to Base, domain 27, or a Stellar anchor).

### D-086 Identity tiers and limits (KYC) — *founder's request, 2026-10-23; investor and partner readiness*
- **Why:** Paystack issues account numbers to businesses in financial and general services only for customers whose identity it validated (BVN against a bank account in their name; docs-v2.paystack.com, "Validate Customer", checked 2026-10-23), so the old flow would fail on live keys. And anyone holding people's money is expected to scale what can move with what is known about them (the CBN's three-tier KYC framework).
- **Tiers (`packages/rules/src/kyc.ts`, one source, property-tested):** 0 Basic (signed in): card, USSD and QR top-ups up to ₦50,000 a day, balance up to ₦300,000, no account number, no withdrawals. 1 Verified (BVN checked by Paystack): the account number, ₦200,000 a day in and out, balance up to ₦500,000. 2 Reviewed (a person checked NIN and address, `POST /ops/users/:id/kyc-tier` with a note): ₦5,000,000 a day, no balance cap. The numbers follow the CBN tiers as reported in 2026 (sources disagree on Tier 1's daily figure; we use the stricter-for-balance, ₦50,000-a-day reading) and must be confirmed with Paystack and a compliance adviser before launch.
- **Flow:** the app sends name, BVN, bank and account number; the API creates the Paystack customer, saves the check (only the BVN's last 4 and a keyed hash), then asks Paystack; `customeridentification.success/failed` arrives on the signed Paystack webhook. Verified raises the tier and sets the legal name; failed says why in plain words. One BVN verifies one account (a unique index, re-checked when Paystack answers). The account number then takes one tap.
- **Enforcement:** account number and withdrawals need tier 1; top-ups and withdrawals stay within the tier's 24-hour limits and balance cap (checked with the user locked for withdrawals). A bank transfer can't be refused: past the limits it is credited and a person is alerted (`kyc_limit_exceeded`). Bills aren't limited here: they spend a balance these limits already bound.
- **Records:** checks are kept after an account closes (name, BVN's last 4, keyed hash): the anti-money-laundering law requires identification records for five years. The privacy policy says the BVN goes to Paystack and only its last 4 digits are kept.
- **Existing accounts:** users who already had an account number start at tier 1 (Paystack issued it); a person can lower that after review.

### D-087 Idempotency keys on requests that move money — *founder's request, 2026-10-23*
- Withdrawals, top-ups, account number, identity check, adding a bill, top-up now, pot moves, the payout account, and stablecoin and Stellar approvals honour an `Idempotency-Key` header (8–128 letters, digits, - or _). The same key and body get the first answer back (`idempotent-replayed: true`) and nothing happens twice; the same key with a different body is refused (422); while the first is still running, a retry gets 409. Server errors free the key; keys last 24 hours and belong to one user. The app sends a fresh key with every change (D-090: now one key per action, kept across retries). Internally, every effect was already idempotent (ledger keys, order keys, provider references); this makes the guarantee visible at the API edge, the way payment APIs are expected to behave.

### D-088 Card money waits before withdrawal; transfers from someone else are reviewed — *founder's request, 2026-10-23; from comparing Bamboo's deposit rules*
- **Card hold:** money added by card pays bills at once, but can be withdrawn only `CARD_HOLD_DAYS` (3) days after it arrived. A card payment can be disputed and reversed after the money has left; holding it stops a stolen card being turned into a bank transfer. Bank transfers, USSD and QR aren't held. The hold counts the whole card amount even if bills already used part of it (the safe side). `decideWithdrawal` says `card_hold`, with what can be withdrawn now.
- **Third-party transfers:** Paystack's transfer webhook carries the sender's account name (`authorization.sender_name`). A transfer into a verified account from a name that isn't the holder's is credited (family paying someone's bills is the point of the product) and a person is alerted (`third_party_deposit`) to watch for misuse. Bamboo rejects such transfers for brokerage; our vision is different, so we review rather than refuse.

### D-089 The app's Stellar screens: a Privy wallet, and decode before sign — *founder's request, 2026-10-24*
- **Wallet:** the user's Stellar account is a Privy embedded wallet (`useCreateWallet({ chainType: "stellar" })`, Privy's extended chains), made with their existing sign-in: no extension, no recovery words, no XLM. Signatures use Privy's `signRawHash` over the 32 bytes the API asks for, so the same API also serves any wallet that can sign a hash or a transaction.
- **Money screen:** "USDC on Stellar": one tap makes the address, proves it's the user's (signed message), and opens it for USDC with ConstantUnits sponsoring the reserves. Then the address, QR, balance, explorer link, and on testnet a link to Circle's faucet.
- **TV bill:** "Pay from USDC on Stellar": Turn on, a limit to approve, Stop. Shown only once the Stellar address is ready.
- **Decode before sign (`@constant/chains/verify`):** before any signature the app decodes the exact bytes and refuses unless they match the screen. The link message must name the account. The onboarding transaction may only sponsor, open (with 0 XLM) and add the Circle USDC trustline for this account, with someone else paying. The mandate must be this network, the contract pinned in the build (`NEXT_PUBLIC_STELLAR_MANDATE_CONTRACT`), `create` for this account, and inside it only USDC's `approve` to that contract. The limit the user sees is read from the signed bytes, not from the server's text. Tested on a request captured from testnet and on tampered copies, in Node and in a browser.
- **Hidden unless** the build pins a contract and the API names the same one.

### D-090 Audit fixes: Stellar screening on testnet, one key per action, withdrawals by verified name — *founder's request, 2026-10-24; from an independent review of the codebase*
- **Screening (amends D-064, D-085):** production refuses a dollar charge from an unscreened account. Stellar accounts have no screening provider yet, so in production every Stellar charge was refused, testnet included. Testnet USDC has no value and no sanctioned owner, so `screeningApplies` exempts Stellar *testnet* only. On the public network an unscreened Stellar account is still never charged, and the worker says so in its log at start. Tested both ways.
- **Idempotency keys (amends D-087):** the app used a fresh key per request, so a person retrying after "Can't reach ConstantUnits" sent a new key and could withdraw twice. A key now belongs to one intended action (method, path, body) and is kept while the outcome is unknown (no response, 409, 429, 5xx), for up to 30 minutes; any definite answer ends it, so the same action done deliberately later is judged afresh. Cleared on sign-out.
- **Payout account (amends D-067):** the bank account must be in the legal name the BVN check confirmed (D-086); only accounts verified before D-086 fall back to the name on their account number. Adding one needs tier 1. A verified person no longer has to get an account number first.
- **Withdrawable amount:** `GET /v1/withdrawals/available` gives what can go now by the same rules as a withdrawal (free balance, open orders, the card hold, today's limit), so the app shows the real figure before the person tries.
- **Limit messages:** a verified person at a limit is told to contact support for a review, not to verify again, and how much is still allowed today.
- **App:** a failed load (banks, identity status, withdrawal details) says so and offers a retry instead of loading forever or showing an empty form. The app now has unit tests and lint in CI (Next's rules; the frozen landing page's findings are warnings).

### D-091 Bills waiting on the person: paid as soon as money lands, and reminded before they lapse — *founder's request, 2026-10-25; from reviewing Bachs' "smart dunning"*
- **Why:** a bill that can't be paid (not enough money, or above its limit) was told about once, then re-checked hourly. Someone who topped up after the message could wait up to an hour while their TV went off, and heard nothing more before it did. Payment platforms recover failed payments with retries and a reminder series; this is the household version.
- **Held is recorded on the bill** (`lines.held_reason`, `held_since`, `held_notified_at`, migration 0020): why it waits, the run time it was first held at this cycle, and when the person was last told. Moving the bill's schedule (paid, rescheduled, paused and resumed, a new renewal day) clears it, so a resumed bill is never paid for a day it missed.
- **Money arriving wakes it:** every credit goes through `insertLedger`, which makes the person's bills held for money due again at `held_since` (this cycle's order and notice keys), so the next renewal scan, within minutes, pays them. Bills held above their limit aren't woken by money; one being worked on at that moment is skipped (`SKIP LOCKED`), since its own run is already deciding.
- **Reminders (`holdReminder`, `packages/rules`):** after the first message, "due soon" within a day of the end and a "last call" in the final 6 hours, or from 8 pm the evening before an early-morning end. Never 10 pm to 7 am, at least 3 hours after the previous message (1 hour for the last call), each once a cycle. Each says when the service ends and the one step that fixes it (add ₦X, or raise the limit). Property-tested: every bill held a day or more ahead with a known end gets a last call before it lapses. Usage-based data and power have no end date, so they keep the single message plus the low-balance forecasts.

### D-092 Running-low reminders sent to the person, and proper emails — *founder's request, 2026-10-31*
- **Why:** the "likely low within 48 hours" forecast only appeared on the app's home screen, so nobody heard it unless they opened the app, which is exactly when they don't think about data. And emails were the SMS text, sent as plain text.
- **Reminders (`decideRunningLow`, `packages/rules`):** for active data, airtime and power lines with a reading in the last 7 days, the worker checks every 15 minutes. What's left now is the last reading less the person's usual daily use since it (the same `dailyRates` maths as the app, now shared). Reminds when running low within 48 hours is at least 60% likely: once a day per line at most (`lines.low_reminded_at`, migration 0021), never 10 pm to 7 am, and never about a line already due or being topped up. It goes by the person's chosen channel (email, SMS, Telegram) and says when, and the two things that help: Top up now, or today's balance.
- **Honest limits:** nothing measures a phone or a meter. The forecast is the person's own readings: with none, or none for a week, there's no reminder (the app asks for a reading instead).
- **Emails (`emailFor`, `packages/copy`):** the same words as every channel, with a greeting by first name, an "Open ConstantUnits" button (`APP_URL`, default the live site), an electricity token in its own box, and a footer saying why it arrived and how to change channels. Plain text always goes with the HTML. Everything from a person (bill names, their name) is escaped.

### D-093 A welcome for every new account; a stablecoin payment says what left the account — *founder's request, 2026-10-31*
- **Welcome:** queued by the API the first time it sees a new account, keyed by the account (`notice:welcome:<id>`), so overlapping first requests can't send two. While bill payments are switched off it says they switch on soon, never that we'll pay. It goes by the person's channel like every message; the email adds the three steps to start (add a bill, set its limit, add money). Accounts made before this change aren't sent one.
- **Paid with:** when a bill is paid from the person's own stablecoins, the renewed, topped-up or paid message adds what left their account, from the confirmed charge: "Paid with 14.75 USDC on Stellar." A bill paid in naira says nothing more. Money in (naira, stablecoins on Base), withdrawals and bill payments already had messages.
- **Not yet:** a message when USDC arrives on Stellar, which waits for mainnet.

### D-094 Emails cleaned of AI-template habits — *founder's request, 2026-10-31*
- **Why:** reviewed against an "unslop" checklist before go-live. The welcome shouted ("welcome!"), its heading was a greeting, its first paragraph repeated the steps below it, and step 3 promised an account number that needs identity verification first. The template used three font weights, two border greys, off-grid spacing and no brand mark.
- **Words:** subject and heading "Your ConstantUnits account is ready". The email says what the product does in one sentence, then the three steps (no trailing full stops, money "by bank transfer, card or USSD"), then one button: "Add your first bill". While payments are off it says they switch on soon; nothing promises a payment. No message in any channel has an exclamation mark (tested).
- **Look, every email:** the site's mark (`/email/mark.png`, PNG because mail apps don't show SVG) and wordmark, weights 400 and 500 (600 only in the wordmark), spacing on a 4px grid, one hairline grey for the card, footer line and token box. The hidden inbox preview text was dropped: it repeated the token.
- **Amended the same day:** the welcome had left out subscriptions and paying for someone else. It now says bills can be for "you, a friend or family", that it reminds before ChatGPT, Claude, Gemini, Spotify and Netflix renew, and step 1 includes subscriptions. Subscriptions stay reminders, not payments (D-039). `CLAUDE.md` now makes this a standing rule for all copy.

### D-095 The website, cleaned of AI-template habits — *founder's request, 2026-10-31*
- **Why:** reviewed against the unslop checklist (Damir Sokolovsky, [heydamir/unslop](https://github.com/heydamir/unslop), CC BY 4.0) so the site reads as designed, not generated. Polish mode: the black and white brand, the sections and their order stay.
- **Type:** the "bold sans + italic serif" headline formula is gone; the second beat of a headline is the same face in a quieter colour. No tracked capitals anywhere (labels are sentence case), weights 400 to 600, headlines balanced across lines.
- **Copy:** slogans that would fit any product ("Less checking. More living.", "Your money. Your rules.", "Good questions.") replaced with what ConstantUnits does. No full stops on headlines or titles. The hero names airtime and subscriptions and says bills can be for a friend or family (the CLAUDE.md rule).
- **Hero:** no background grid, no tick row under the buttons, no floating cards (they looped and covered the ChatGPT row).
- **Motion:** nothing loops or waits on a script. Sections are visible from the start instead of blurring in on scroll; the spinning orbit became three real messages (Telegram, SMS, email); the scrambling headline, the decorative rings and the footer watermark are gone. "How it works" is five steps on screen at once instead of a scroll-pinned dial that left two screens empty.
- **Spacing:** paddings, margins and gaps on a 4px grid.
- **Amended the same day:** the logo and provider strips move again, at the founder's request. As a still, wrapping grid they took several rows on a phone; as a strip they take one line.

### D-096 Subscription renewal reminders are sent, not just shown — *founder's request, 2026-10-31*
- **Why:** the site, the FAQ and the welcome email said subscriptions get "a reminder before each renewal", but nothing was sent: the app only showed the next renewal date, and the worker skipped subscription bills. Paying them still needs a licensed card issuer (D-039); paying many accounts from one company card would get it blocked by the merchants' fraud checks, so that stays off the table.
- **What:** the worker checks every 15 minutes. A subscription with a renewal day gets "renews on Mon, 9 Nov for $20" when the renewal is two or three days away, and "renews tomorrow" the day before, by the person's channel, 9 am to 8 pm local. Each stage is keyed by the renewal date, so each is sent once a renewal, and the next month starts afresh. Nothing on the day itself (it may already be charged), nothing for a paused bill.
- **Words:** it's charged to the card on that account; the person checks the card can pay, or cancels before then. Never "we'll pay". The merchant's price shows in dollars from its own allow-listed copy file (`packages/copy/src/subscriptions.ts`, rule 10).
- **Rule:** `subscriptionReminder` (`packages/rules`), property-tested (INV-119).

### D-097 CarePurse becomes Constant's family product (Version 2) — *founder's request, 2026-12-05*
> Naming and tagline updated by D-098: R3taLabs is the parent; the pitch is now "Send care, not cash".
- **Why:** CarePurse, built separately for the EmpowerHer hackathon (Stellar, x402), won first place. It is exactly Constant's "family and remote lines" (PRODUCT.md, ROADMAP Phase 3) with a recipient experience Constant doesn't have: the parent asks in chat, in English or Pidgin, and the bill is paid within the child's limits. Two separate products would duplicate the ledger, vending, delivery and reconciliation.
- **What:** CarePurse is rebuilt on Constant's engine as **CarePurse by Constant**: one ledger, pots, `packages/rules`, VTpass, Paystack, delivery and forecasts. Pitch: "Send light, not cash." First users: diaspora children paying for parents' bills (D-021), then city children supporting parents in another state. The brief, the business model and the build order are in `docs/CAREPURSE.md`.
- **First engineering step:** upgrade Constant's Stellar rail to the standard the CarePurse prototype reached (PLAN.md, "Stellar upgrade").
- **Open, to decide before building:** licensing for diaspora funds; one Stellar contract model (CarePurse's purse vs the mandate; the mandate leans safer legally); how the parent's free text is handled under non-negotiable 4 (no LLM on the money path); chain words on screen under non-negotiable 10; fraud controls for card-funded airtime and data. Each becomes its own decision.

### D-098 R3taLabs is the parent; ConstantUnits and CarePurse are sister products — *founder's request, 2026-12-05*
- **Why:** "Constant" as a company name clashes with Constant Capital (a Lagos merchant bank) and Constant Ventures. A studio name avoids that and leaves room for more products, the way Blockfuse Labs makes 10kobo. R3taLabs is the founder's own brand; no company of that name was found.
- **What:** R3taLabs is the parent studio. **ConstantUnits** ("Set it once. Never run out."; "Constant" for short in code and docs) and **CarePurse** ("Send care, not cash.") are sister products on one engine. Customers see the product names; R3taLabs appears as "by R3taLabs" in footers, the about page, receipts' small print and pitches. SMS sender IDs are at most 11 characters: "CarePurse" fits; ConstantUnits' sender ID is chosen at go-live.
- **Tagline:** "Send care, not cash" replaces "Send light, not cash", because CarePurse covers airtime, data and cable as well as light. "Send light, not cash" stays as an electricity campaign line.
- **Cable for CarePurse:** DStv, GOtv and StarTimes are added to CarePurse's bills, asked for in the chat and renewed before expiry, using Constant's cable renewal (D-057 to D-059).
- **Watch:** always spell it **R3taLabs**; people will hear "Reta Labs", which a peptide seller uses, so also hold a plain-spelling domain that redirects. A licensed partner or regulator needs a registered company: the CAC name can be more formal (for example "R3ta Labs Ltd"), with R3taLabs as the brand.

## D-099: CarePurse Version 2 is built in its own repo; its agent is Zara AI (6 December 2026)

- **What:** CarePurse Version 2 is built in [Ritapossible/CarePurse-V2](https://github.com/Ritapossible/CarePurse-V2), a copy of the hackathon prototype, with its own deployments and keys. The judged prototype stays frozen at Ritapossible/CarePurse. This replaces D-097's "rebuilt on Constant's engine": ConstantUnits stays a sister product (D-098), and its engine (cable renewals, forecasts, delivery channels, Paystack) is a source of ideas and code to borrow, not CarePurse's base.
- **Wider users:** "Send care, not cash" is for anyone paying bills for people they look after (parents, siblings at university, grandparents, house help), not only a daughter abroad and her mother.
- **Agent name:** Zara AI replaces Mhasibu AI. Kora was dropped: Kora (formerly Korapay) is a Lagos payments company with its own AI payment assistant.
- **Still open:** D-097's questions (licensing, one contract model, free text and the no-LLM rule, words on screen, fraud) now apply to CarePurse-V2's plan. The Stellar upgrade for ConstantUnits stands on its own.

