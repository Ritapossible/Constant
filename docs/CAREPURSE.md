# CarePurse: the family product (Version 2), by R3taLabs

> **Update (D-099, 6 December 2026):** Version 2 is built in its own repo, [Ritapossible/CarePurse-V2](https://github.com/Ritapossible/CarePurse-V2), not on Constant's engine; the pitch covers anyone paying bills for people they look after; the agent is **Zara AI**. The brief below is kept for its reasoning and lessons.
>
> Status: direction agreed (D-097, D-098), not built. CarePurse won first place at the EmpowerHer hackathon (Stellar, x402) as a separate prototype: [github.com/Ritapossible/CarePurse](https://github.com/Ritapossible/CarePurse). Version 2 is that idea rebuilt on Constant's engine, as Constant's "family and remote lines" (PRODUCT.md, ROADMAP Phase 3). Constant and CarePurse are sister products by **R3taLabs** (D-098).

## The pitch

**Send care, not cash.**

Sub-line: *Light, data, airtime and TV for the people you love, paid from anywhere.*

The tagline names no single bill, so it stays true as bills are added (airtime and data today, cable next). "Send light, not cash" stays as a campaign line for electricity adverts, where light is the most emotional bill.

*"Nigerians abroad send money home every month to keep the basics running: light, data, TV. The money often doesn't become the light. CarePurse lets you fund your family's bills from anywhere. Mama asks on WhatsApp in her own words, we pay the bill within the limits you set, and you see every receipt."*

Before using a market size in any pitch, verify and cite it (for example the number of Nigerians abroad who support family at home). Never use an unchecked figure.

Other lines to test: *"Your family's bills, handled from anywhere."* · *"They ask. You approve. It's paid."*

## How it sits with ConstantUnits

**R3taLabs** is the studio behind both (D-098), credited as "by R3taLabs", the way Blockfuse Labs builds 10kobo.

- **ConstantUnits:** "Set it once. Never run out." For yourself.
- **CarePurse:** "Send care, not cash." For the people you look after.

One engine: the same ledger, pots, `packages/rules`, VTpass vending, Paystack, delivery channels, forecasts and reconciliation. CarePurse is the face and voice of Constant's family lines, plus the recipient's chat experience Constant doesn't have yet. It keeps the hackathon name because the award is part of the story.

## Who it is for, in order

1. **Diaspora children** (UK, US, Canada) supporting parents in Nigeria. They pay in pounds or dollars, have the money, and lack time and visibility. This is also Constant's original first customer (D-021).
2. **City children supporting parents in another state** (Lagos to Enugu). Naira-funded. A very large market.
3. **Later:** landlords (tenants' meters), employers (staff data), churches and NGOs (support for the elderly).

## Why it beats sending cash

- **For the sender:** cash gets diverted, borrowed or spent elsewhere. Here the money becomes the utility, and every purchase has a receipt.
- **For the parent:** no bank queue, no agent, no app. She asks, and it arrives.
- **Against remittance apps:** they move money; CarePurse finishes the job.

## Version 2, as a real product

### The parent's side
- **WhatsApp first.** Most parents won't open a web link and type a code. A WhatsApp number with button menus, in English and Pidgin; SMS for tokens (DELIVERY.md, D-054).
- **Proactive, not only on request.** Constant's forecasts warn before light runs out and can refill within limits; cable renews before it lapses.
- **Approval requests.** A request above the limit goes to the child: "Mama asks for ₦10,000 light. Approve?" One tap.

### The sender's side
- **Fund in your own currency:** card or bank in GBP, USD or CAD through a licensed partner. Most diaspora senders don't hold USDC; USDC on Stellar is the settlement rail underneath, or an option for those who want it.
- **A family pot:** several siblings contribute to one parent; each sees who paid what; a monthly statement.
- **Several people:** Mama, Papa, a grandparent, the family house, each with their own lines and limits.
- **One view** in the sender's currency and in naira: what each person used, what's coming, "covered until".

### Bills, in order
1. Electricity, data, airtime (built in the prototype; built in Constant).
2. Cable TV: DStv, GOtv and StarTimes, asked for in the chat ("renew my DStv") and renewed before expiry. Renewal is built in Constant; the parent's chat for it comes with Version 2, and the prototype adds it later too (CarePurse PLAN.md). The decoder (smartcard or IUC number) is fixed when the guardian adds the line, like the meter.
3. Later, with partners: medicine refills, school fees, cooking gas.

## Business model

- A small fee per top-up (the prototype used 3%), or a family plan (for example a monthly fee for unlimited top-ups to 3 people), plus the FX margin on pounds and dollars into naira. To be set against Constant's pricing (D-031) and REVENUE.md.
- VTpass commissions on airtime, data and cable, on top.
- **Developer line:** a public top-up API that other apps and agents can pay per call over x402 (remittance apps, banks, AI assistants). In the prototype, the agent paying its own gateway was an internal hop; selling the API to others is where it earns. Fits D-055 (developer platform).

## Going to market

- Nigerian WhatsApp groups abroad, churches, student and alumni associations (D-021).
- Before December, when families plan for home.
- Every parent who uses it tells their other children: each recipient is a referral to the rest of the family.

## Decisions to make before building (open)

1. **Licensing.** Holding diaspora money is regulated (remittance rules where the sender lives; CBN rules in Nigeria). Follow Constant's rule that partners hold the money: a licensed money-transfer partner, or non-custodial funds. Extends B4 and B12.
2. **One Stellar contract model.** CarePurse's purse contract holds the family's money; Constant's mandate contract leaves money in the sender's own wallet until a capped charge. For diaspora senders the mandate model is safer legally. Keep one.
3. **The LLM rule (non-negotiable 4).** CarePurse's agent used a private model to classify the parent's message; code chose every amount, payee and payment. Constant forbids an LLM even in parsing. Proposal: WhatsApp buttons are the path; free text, if understood at all, may only open the right menu, and every purchase needs a tap on an option the code made. Needs an explicit decision before any model is used.
4. **Words on screen (non-negotiable 10).** The prototype dashboard showed USDC and Stellar receipts. Version 2 shows the sender's currency and naira; chain words only on a dollars screen (D-053).
5. **Fraud.** Card-funded airtime and data are a known way to cash out stolen cards: velocity limits, holds on new cards, limits per recipient number. Extend Constant's holds and identity tiers to senders abroad.

## Lessons from other apps (December 2026)

Studied: **Seevcash** (seevcash.com), a Ghana and US app for getting paid from abroad, with USD, GBP and EUR receiving accounts and USDC deposits on Stellar, backed by the Stellar Community Fund; and **Sendzz** (sendzz.io), which sends dollars by email to Nigeria, Kenya and Ghana, mainly on Base, with Stellar wallets as an opt-in. Neither pays bills: they move money and the family still has to turn it into light. That gap is our pitch: "They move money; we finish the job."

### Worth copying
1. **One tap for the parent to join.** Sendzz sends "You've got $200 from Chidi. Tap to claim": one tap, nothing to type. The prototype already invites Mama by link, but she then types her phone number and a 6-digit code, because a forwarded link alone must not let a stranger in. On WhatsApp that step can go: the invite is sent to the number the guardian entered, and WhatsApp itself proves the reply comes from that number, so Mama taps once to say "Yes, this is me" and she is in. The phone-and-code check stays only for the web link. Joining only proves who she is; it never changes the payee, which is fixed when the guardian creates the line (non-negotiable 5).
2. **Both amounts before confirming.** Sendzz shows "$200.00 → ₦266,256" before sending. The sender sees their own currency next to naira, with the rate, on every top-up and approval. Fits non-negotiable 10 and the subscription exception (D-039).
3. **Light checks first, full checks later.** Sendzz lets people sign up and send with no ID; cashing out is capped at $100 until a two-minute identity check. For CarePurse: a new sender can fund and pay small bills straight away, under low limits per day and per recipient number; an identity check raises them. Extends Constant's holds and identity tiers and the fraud limits in decision 5 above.
4. **Receiving accounts in pounds and dollars through a partner bank.** Seevcash's answer to funding: a licensed partner issues GBP and USD account details in the sender's name, and USDC on Stellar settles underneath. This is the leading option for B15 and decision 1.
5. **Plain words.** "Forget wallet addresses", "digital dollars", "Gas is on us." Network fees are paid by us and never shown. Matches non-negotiable 10.
6. **The Stellar Community Fund.** It funded Seevcash. With the hackathon win, apply early (a task for the founder, alongside B15).

### Mistakes to avoid
- **Overclaiming regulation.** Seevcash says "FCA regulated" in one place and "licensed partners" (unnamed) in another; Sendzz names no licence. We name the actual licensed partner and say exactly what its licence covers.
- **Contradictory custody claims.** Seevcash says "non-custodial" and "offline vault" on the same page; Sendzz says "your money answers to you" but admits its Stellar wallets aren't non-custodial. We state plainly who holds the keys and the money.
- **Deposits that depend on a memo.** Seevcash asks for a Memo ID on every USDC deposit; forget it and the money can go missing. We give each sender or family its own address (the prototype already used one wallet per family) and never rely on a memo to credit an account.
- **Contradictory fee claims.** Sendzz shows "$0 fees" on its homepage but charges to cash out. We show one real fee before every payment, and the website says the same thing as the app.

### 10kobo (10kobo.xyz, studied December 2026)

A Nigerian build by Blockfuse Labs, on NEAR: naira and stablecoins both ways. Pay Nigerian bank accounts from USDC, receive naira as USDC, invoices and checkout, airtime and data for yourself or someone else, scheduled payments, "pay by chat" with approval ("Send ₦5,000 to Mum. Ready for your approval"), and an x402 endpoint that lets AI agents pay Nigerian bank accounts. Mainnet pilot since November 2026. Stellar is only a destination for sending USDC ("Stellar deposits are not yet supported").

**The closest competitor so far.** It overlaps with CarePurse on chat with approval, top-ups for someone else and agents paying over x402. What it doesn't do: electricity tokens, cable, limits a guardian sets for a parent, forecasts before things run out, or a parent's own channel. Our edge stays "keep Mama's lights on", not "move money".

Worth copying:
1. **A public proof page.** Every pilot payment on mainnet listed with its route, time taken, amounts, masked account and a link to the blockchain record ("Don't take our word. Follow the receipt."). For CarePurse and Constant: a proof page for testnet now and the mainnet pilot later, with meter and phone numbers masked (non-negotiable 9). It wins judges, partners and the Stellar Community Fund.
2. **An honest status line in the footer:** "Mainnet pilot · Limits apply · Not independently audited." Ours says the same kind of thing, and changes only when it becomes true.
3. **The name before the money.** Every quote shows the account holder's name before anything is paid, so a wrong or swapped account is caught. We already look up the meter or decoder owner when a line is created; keep showing that name on the approval screen and on every receipt.
4. **Limits checked under a lock.** "Two payments at once cannot both use the last of a limit." Our caps must hold the same way: one transaction or lock per line and pot when the limit is checked and the order is created. Check this in the Stellar upgrade audit and in `packages/rules` and `packages/db` tests.
5. **Limits in code, with published numbers for agents:** at most ₦50,000 a payment and ₦100,000 a day without an API key; higher limits only with a key. When we open the x402 partner API, publish the same kind of tiers.
6. **One-time deposit address and refund on failure.** The agent pays to a one-time address, and if delivery fails the money goes back to the agent. No memos (see above).
7. **Three ways in for developers:** x402 with no key, plain HTTP with a key, and an MCP server for Claude and other AI assistants. Our partner API should offer the same, for bills.

What this changes for us:
- **The x402 partner API should sell bills, not bank payouts.** 10kobo already sells "an agent pays a Nigerian bank account". We sell what they don't: meter tokens, cable renewals, data and airtime, with the token delivered and a receipt.
- **10kobo could be a rail, not only a rival.** Its USDC-to-naira bank payout is an off-ramp option alongside Paycrest (RAILS.md), to evaluate when we choose partners (B15).
- **Wording:** "Send crypto across 16 networks" suits their crypto audience. It is not for a parent or a diaspora sender (non-negotiable 10).

## Build order

1. Bring CarePurse's family and recipient flows onto Constant's engine (lines for another person, the recipient's channel), with one-tap joining on WhatsApp.
2. WhatsApp for the parent.
3. Approval requests and the family pot, showing both currencies before every confirm.
4. Funding in pounds and dollars through a licensed partner (receiving accounts in the sender's name), with light checks first and limits raised by an identity check.
5. Closed beta with 30 to 50 diaspora families.
6. Mainnet, then the x402 partner API.

The Stellar rail is upgraded first, to the standard the CarePurse prototype reached (PLAN.md, "Stellar upgrade").
