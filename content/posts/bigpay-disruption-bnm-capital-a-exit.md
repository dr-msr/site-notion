---
title: "What is actually happening to BigPay? Trapped Stashes, Bank Negara's order, and Capital A's exit"
slug: "bigpay-disruption-bnm-capital-a-exit"
date: "2026-12-05"
status: "Public"
type: "Post"
category: ["Writing", "Digital"]
tags: ["report", "fintech", "bigpay", "bnm", "ewallet", "malaysia"]
summary: "A flag for BigPay users: since late November 2026, many have been unable to withdraw from Stashes or see balances properly, prompting a Bank Negara Malaysia directive. Cross-referencing Threads reports with court filings and Bursa announcements shows how an operational breakdown collided with executive departures, a Singapore share seizure, and Capital A's planned exit."
thumbnail: null
---

## The short version

This is a quick flag for **BigPay users**, not a broader banking alert. BigPay has **not** permanently shut down, and customer balances have **not** been legally seized to pay its parent company's debts.

At the same time, what BigPay users have been dealing with since late November is **not** a routine five-minute app glitch.

Over the past ten days, affected users have been locked out of wallet top-ups, incoming DuitNow transfers, and withdrawals from **Stashes** (BigPay's in-app savings envelopes). On **3 December 2026**, **Bank Negara Malaysia (BNM)** stepped in and directed BigPay to explain the root causes, expedite recovery, and communicate properly with affected customers, warning of supervisory and enforcement action if regulatory standards are breached.

Look past the app errors and a wider corporate picture comes into focus: over the past twelve months, BigPay lost much of its senior executive and engineering leadership, had its parent's 99.56% stake hit with a **Singapore High Court seizure notice**, and is now slated for **divestment under a Malaysian High Court restructuring** as Capital A moves to stop funding loss-making units.

Here is what BigPay users are reporting, what is verified on the public record, what is social media noise, and what to do if you still have a balance inside.

---

## 1. What users are reporting on the ground (Threads, 25 Nov – 5 Dec 2026)

Across Malaysian Threads under `#BigPayProblem` and `@bigpayme`'s own replies, complaints fall into five concrete failure patterns observed between **25 November and 5 December 2026**:

1. **Stashes trapped with zero automated exit.** Users who keep monthly bills, rent, petrol, medical funds, or family savings in Stashes report being unable to move money back into their main wallet for over a week.
   - One post with over **90,300 views** (4 Dec) showed an available balance of `RM0.00` with `RM1,132.00` stuck inside Stashes, despite repeated emails to support ahead of car bills, medical bills, and a 19 December family celebration.
   - Another user posted screenshots of Stashes labelled *Rent (RM292)*, *Petrol (RM100)*, and *Elektrik (RM200)*, warning they risked missing rent, utility payments, and a fine due to locked savings.
2. **Balances disappearing or showing dashes (`RM -`) with missing history.** On the morning of **5 December 2026**, fresh complaints spiked:
   - A post that crossed **109,000 views within two hours** showed side-by-side app screenshots where a total balance of `RM2,405.43` (`RM2,405.00` in Stashes) dropped to `RM5.43` (`RM5.40` in Stashes) with no corresponding withdrawal entry in the transaction log.
   - Another user attempting BigPay's "transfer out & close" Stash action reported their balance dropping to `RM0.00` without crediting the main account or leaving a transaction record, prompting them to warn other users to **screen-record their Stashes before touching anything**.
   - Other users shared screenshots of the home screen displaying `Stashes RM -` and `Total balance RM -` alongside *"Something went wrong, please try again later."*
3. **Unanswered support and shifting timelines.** BigPay instructed affected Stash users to email `support.my@bigpayme.com` with confirmed local bank details for manual refunds. Users replying under BigPay's own 2 December Threads update reported submitting details as early as **26 November**, being told to wait two working days, and then being pushed back another four working days. Others reported phone lines going unanswered and users without a second local bank account left without a clear payout path.
4. **Partial workarounds and slow manual payouts.** Not every user is completely frozen. Several users confirmed on 4–5 December that manual Stash refunds arrived in their local bank accounts after roughly three working days and multiple follow-ups. Others drained remaining main-wallet balances by topping up Touch 'n Go eWallet using their BigPay card details or completing outgoing bank transfers.
5. **The "permanently closed" viral panic.** On 4 December, a Threads post claiming a web search showed BigPay as *"permanently closed"* crossed **399,000 views and 1,200 shares**, triggering a rush to empty accounts. Meanwhile, checks on **5 December 2026** confirm `www.bigpayme.com` is live but serving a bare Vercel **"BigPay - Under Maintenance"** page whose HTTP `Last-Modified` header dates back to **22 November 2026 (23:07 GMT / 23 Nov, 7:07 am MYT)** - meaning the public website has been parked on a static placeholder for nearly two weeks.

Screenshots below are public Threads posts. Usernames, avatars and names inside the app screens are blurred.

```gallery
[
 {
  "src": "https://drmsr.dev/images/portfolio/bigpay-threads-1.png?v=1",
  "alt": "Threads post, 5 Dec 2026",
  "caption": "Threads post, 5 Dec 2026: balance shown dropping from RM2,405.43 to RM5.43, with no matching withdrawal in the history."
 },
 {
  "src": "https://drmsr.dev/images/portfolio/bigpay-threads-2.png?v=1",
  "alt": "Threads post, 4 Dec 2026",
  "caption": "Threads post, 4 Dec 2026: RM1,132 sitting in Stashes, RM0.00 available."
 },
 {
  "src": "https://drmsr.dev/images/portfolio/bigpay-threads-3.png?v=1",
  "alt": "Threads post",
  "caption": "Threads post: rent, petrol and electricity Stashes that the user could not withdraw."
 },
 {
  "src": "https://drmsr.dev/images/portfolio/bigpay-threads-4.png?v=1",
  "alt": "Threads post",
  "caption": "Threads post: Total balance showing \"RM -\" and \"Something went wrong\", plus unanswered support emails."
 },
 {
  "src": "https://drmsr.dev/images/portfolio/bigpay-threads-5.png?v=1",
  "alt": "Threads post, 4 Dec 2026",
  "caption": "Threads post, 4 Dec 2026: the \"permanently closed\" claim that reached 399K views."
 },
 {
  "src": "https://drmsr.dev/images/portfolio/bigpay-threads-6.png?v=1",
  "alt": "Threads post",
  "caption": "Threads post: Stash \"transfer out & close\" left the balance at RM0.00 with no credit in the main account."
 },
 {
  "src": "https://drmsr.dev/images/portfolio/bigpay-threads-7-official.png?v=1",
  "alt": "BigPay's own 2 Dec 2026 update on Threads",
  "caption": "BigPay's own 2 Dec 2026 update on Threads: funds \"remain secured and safeguarded\"; Stash withdrawals by email."
 }
]
```

---

## 2. What BigPay said, and what Bank Negara Malaysia ordered

BigPay first acknowledged issues publicly on **27 November** and **1–2 December 2026**, confirming it had temporarily restricted **wallet top-ups and incoming DuitNow transfers**. In its **2 December** official graphic on `@bigpayme`, the company stated:

- Existing funds in BigPay accounts, including Stashes, *"remain secured and safeguarded at all times."*
- DuitNow QR payments, cross-border QR/Alipay+, international transfers, bill payments, physical/virtual card spending, and MovePay on the AirAsia MOVE app remain usable.
- Users needing Stashes withdrawals should email `support.my@bigpayme.com` for manual assistance.
- **No restoration date or root cause was given.**

On **3 December 2026**, **Bank Negara Malaysia (BNM)** confirmed to *New Straits Times / Business Times* that it had formally intervened:

> "Bank Negara has also directed the financial institution to provide a full explanation of the root causes of the incidents, as well as the corrective and preventive measures undertaken to prevent a recurrence of similar issues."

BNM also instructed BigPay to **expedite resolution** and **ensure appropriate communication with affected customers**, reiterating that regulated institutions must maintain high availability of critical systems and robust safeguards for customer funds:

> "BNM will take relevant supervisory and enforcement actions where financial institutions fall short of regulatory and supervisory requirements."

---

## 3. Why BigPay looks fragile: the corporate trail behind the outage

Technical outages happen at banks and e-wallets alike. What makes BigPay's disruption unusually alarming to Malaysians is **when** it happened, at the tail end of a year-long corporate, legal, and staffing unraveling at its parent group.

### A. Main shareholder pulling out: Capital A and Move Digital

BigPay Pte Ltd is **99.56% owned** by **Move Digital Sdn Bhd** (formerly AirAsia Digital), a wholly owned intermediate holding subsidiary of **Capital A Berhad** (led by Group CEO Tan Sri Tony Fernandes). BigPay once raised a headline **US$100 million** financing round led by South Korea's **SK Group** in 2021 to chase regional digital-banking ambitions, but it never reached profitability.

According to Capital A's Bursa Malaysia filings and reporting by *The Edge Malaysia*, *New Straits Times*, *Free Malaysia Today*, and *Fintech News Malaysia*:

- **Heavy losses and RM292 million in liabilities:** BigPay recorded significant EBITDA and net losses in FY2025. Capital A had to keep advancing short-term cash to keep it running (including RM7.69 million in Q4 2025 and RM24.13 million disclosed in May 2026). By end-December 2025, holding unit **Move Digital** carried roughly **RM292 million** in net liabilities (mostly intragroup debt owed to Capital A and related entities, plus legal awards).
- **18 September 2026 - Capital A moves to exit:** Capital A announced a court-supervised restructuring under Sections 366, 368, and 369 of the Companies Act 2016 to **divest most or all of Move Digital's 99.56% stake in BigPay** (alongside an orderly disposal of its 13.6% stake in Tune Protect Group Bhd and recovery of ~RM32.2 million in receivables). Capital A stated plainly it was *"taking decisive steps to eliminate funding for loss-making units like BigPay"* so it could deconsolidate BigPay's historical losses. Tony Fernandes framed it as *"cleaning up our legacy assets and focusing 100% of our energy and capital on our high-growth businesses."*
- **18 November 2026 - Kuala Lumpur High Court protection:** The High Court of Malaya granted Move Digital a **three-month restraining order** shielding it from legal proceedings and gave it three months to convene a creditors' meeting (and 14 days to nominate an insolvency practitioner).
- **Wider group strain:** The exit push comes as Capital A's Q3 2026 profit dropped 97% and its share price fell 48% year-to-date, while affiliate AirAsia Group Bhd - down more than 74% YTD amid unhedged fuel spikes linked to the Iran war - delayed staff salary schedules to manage cash flow.

### B. The Singapore High Court share seizure

Capital A's exit is further tangled in a bitter five-year dispute with BigPay's original co-founders, **Christopher Davison** and **Navin Rajagopalan**:

- **2021:** After AirAsia Digital (now Move Digital) terminated the 2017 shareholders' and investment agreements, Davison and Rajagopalan launched arbitration under SIAC rules in Singapore, initially claiming US$140 million to US$183 million for a buyout.
- **December 2024:** A SIAC tribunal issued a partial award ordering Move Digital to buy out their minority shares for **US$14.736 million (~RM59.85 million)**, later followed by roughly **US$4.13 million** in legal cost orders and interest.
- **9 June 2026:** With payments contested and unpaid, the **Sheriff of the Supreme Court of Singapore** issued a **notice of seizure** over Move Digital's **99.56% stake in BigPay Pte Ltd** (204,809,509 shares) and its **11.45% stake in Teleport Everywhere Pte Ltd** (481,730 shares).
- **4 December 2026:** Move Digital had a scheduled hearing before the **Singapore High Court** seeking cross-border recognition of its Malaysian restructuring so it can keep Singapore enforcement and share-seizure actions stayed. *(As of 5 December 2026 midday, the outcome of that hearing has not yet been publicly disclosed.)*

### C. The 2026 leadership and engineering hollow-out

Perhaps the clearest operational warning sign came **months before** the November outage, documented by *Fintech News Malaysia*:

- **January 2026:** Senior executives exited, including CEO **Zubin Rada Krishnan**, COO **Mitherpal Sidhu**, Chief Growth & Commercial Officer **Chris Manguera**, Chief of Staff **Meirisha Berisdha**, and CTO **Siddharth Ravichandran**. (Muhammad Hazwan Muhammad Hatta currently serves as Group CEO of BigPay (M) Sdn Bhd.)
- **30 March 2026:** Capital A named its five post-aviation core businesses - Asia Digital Engineering, Teleport, AirAsia MOVE, AirAsia Next, and Santan. **BigPay was left off the list.**
- **April 2026:** Internal restructuring hit staff across Malaysia, Singapore, and Thailand, impacting core product, platform, and security leaders - including **Chief Information Security Officer (CISO) Angus Thorn**, **Head of Backend Architecture & Platform CoE Richard C. Davis**, **Head of Mobile Engineering Chong Lee Kee**, and **Malaysia Chief Product Officer Monica Millares**.

When a financial platform serving roughly **1.7 million active users** (as of Q2 2026) loses its CTO, CISO, backend architecture lead, mobile engineering lead, and parent-company funding lifeline in the same year, its operational margin for error shrinks dramatically.

---

## 4. Cross-referenced timeline

| Date | Verified event |
|---|---|
| **2021** | Co-founders Davison & Rajagopalan start SIAC arbitration against AirAsia Digital (now Move Digital). SK Group leads a US$100M financing round in BigPay. |
| **Dec 2024** | SIAC tribunal orders Move Digital to buy out co-founders' shares for US$14.736M (~RM59.85M), plus later cost orders (~US$4.13M) and interest. |
| **Dec 2025** | FY2025 closes with significant BigPay losses and ~RM292M in net liabilities at Move Digital. |
| **Jan – Apr 2026** | Two waves of leadership and engineering departures hit BigPay (CEO, COO, CTO, CISO, Head of Backend Architecture, Head of Mobile Engineering, CPO). On 30 Mar, Capital A omits BigPay from its 5 core businesses. |
| **9 Jun 2026** | Singapore High Court sheriff issues notice of seizure over Move Digital's 99.56% BigPay stake and 11.45% Teleport stake. |
| **Q2 2026** | BigPay reports ~1.7 million active users (+4% YoY). |
| **18 Sep 2026** | Capital A files court-supervised restructuring for Move Digital to divest BigPay and Tune Protect and stop funding loss-making units. |
| **18 Nov 2026** | Kuala Lumpur High Court grants Move Digital a 3-month restraining order and leave to hold a creditors' meeting. |
| **23 Nov 2026 (07:07 MYT)** | `www.bigpayme.com` shifts to a static Vercel "Under Maintenance" page (verified via live HTTP `Last-Modified` header on 5 Dec). |
| **25 – 27 Nov 2026** | Users on Threads report frozen Stashes, failing top-ups, and silent support. BigPay posts its first update on 27 Nov. |
| **1 – 2 Dec 2026** | BigPay formally restricts wallet top-ups and incoming DuitNow transfers; asks Stash users to email `support.my@bigpayme.com` for manual payouts. No restoration ETA. |
| **3 Dec 2026** | **Bank Negara Malaysia** directs BigPay to explain root causes, expedite resolution, communicate clearly, and warns of supervisory/enforcement action. |
| **4 Dec 2026** | Scheduled Singapore High Court hearing on recognising Move Digital's Malaysian restructuring *(outcome not yet publicly reported as of 5 Dec midday)*. Viral Threads posts on trapped Stashes and "permanently closed" listings surge past 400K views. |
| **5 Dec 2026** | Users report Stash balances vanishing to `RM0.00` or displaying `RM -` without transaction history; others confirm manual payouts taking ~3 working days. |

---

## 5. Fact-check: Will your BigPay balance be taken to pay Capital A's debts?

A widely shared reply on Threads warned users that if BigPay folds, users become "unsecured creditors" and their wallet balances will be used to pay BigPay's or Capital A's corporate debts. **That claim mixes one real truth with one legal error.**

- **What is TRUE (no direct PIDM deposit insurance):** BigPay Malaysia Sdn Bhd is a licensed **non-bank e-money issuer**, not a licensed commercial or digital bank. Your individual BigPay balance is **not** a PIDM-insured bank deposit.
- **What is FALSE (corporate creditors cannot raid your wallet balance):** Under Bank Negara Malaysia's **Policy Document on Electronic Money** (under the Financial Services Act 2013), licensed non-bank e-money issuers are legally required to hold customer e-money funds in a **segregated trust account** at a licensed banking institution, completely separate from corporate working capital. Funds in that trust account may only be used for customer refunds and merchant settlements - not to pay Move Digital's RM292 million corporate liabilities.
- **What the REAL risk is:** Legal ring-fencing protects *ownership* of your money, **not instant liquidity during an operational breakdown**. When a platform's backend, Stashes ledger, or customer support breaks down while its parent company is heading for the exit, you can still be locked out of rent, medical bills, or daily cash for days or weeks - and if an issuer ever enters wind-down, trustee reconciliation takes time.

**The practical takeaway:** E-wallets (BigPay, Touch 'n Go eWallet, GrabPay, Boost, ShopeePay) are built for **spending**, not **saving**. Keep emergency funds, rent, and monthly commitments in a **licensed PIDM-member bank** (conventional, Islamic, or licensed digital bank), and only keep short-term spending money in an e-wallet.

---

## 6. If you are a BigPay user with money still inside

1. **Screen-record BEFORE you tap anything.** Before trying to withdraw or close a Stash, start a screen recording showing your total balance, each Stash balance, and your recent transaction history. Multiple users reported balances dropping to `RM0.00` without a history entry during Stash transfers.
2. **Do not top up or send new funds into BigPay** until BNM and BigPay confirm normal operations have been restored.
3. **Move available main-wallet balances out first.** If your main wallet still has spendable funds, test a standard DuitNow transfer out or spend/move it cleanly rather than letting it sit idle.
4. **For trapped Stashes, send one clear, documented email to `support.my@bigpayme.com`** with:
   - Your registered full name, phone number, and email
   - Exact Stash name(s) and amount(s) (attach your screenshots)
   - Your confirmed local bank name and bank account number (under your own name)
   - Keep every ticket number and reply timestamp.
5. **Escalate to Bank Negara Malaysia (BNMLINK) if ignored or unresolved.** BNM's formal complaint channel is **eLINK** (`https://bnmlink.bnm.gov.my`) or **BNMTELELINK** at **1-300-88-5465** (overseas: `+603-2174-1711`). Attach your screenshots and your BigPay support email/ticket trail. (Standard BNM escalation expects you to have logged the complaint with the issuer first; keep proof of the date you contacted BigPay.)
6. **Watch for "instant BigPay refund" scams.** Whenever an outage trends on Threads, impersonators message panicked users offering "fast manual recovery" via WhatsApp or phishing links. Never share your BigPay PIN, OTP, card CVV, or bank login with anyone. If you get scammed, call **997** (National Scam Response Centre, 24 hours) immediately.

---

## Sources & References

1. New Straits Times / Business Times (3 Dec 2026): *Bank Negara orders BigPay to explain service disruptions, expedite resolution* - https://www.nst.com.my/business/corporate/2026/12/1591421/bank-negara-orders-bigpay-explain-service-disruptions-expedite
2. Fintech News Malaysia (4 Dec 2026): *BigPay Faces BNM Scrutiny Over Prolonged Disruption* - https://fintechnews.my/62814/payments-remittance-malaysia/bigpay-disruption-bnm/
3. Fintech News Malaysia (3 Dec 2026): *Capital A’s BigPay Faces Top-Up Disruption, Stash Withdrawal Delays* - https://fintechnews.my/62773/e-wallets-malaysia/bigpay-disruption/
4. The Edge Malaysia (2 Dec 2026): *Fernandes faces fresh trouble at Capital A's fintech arm* - https://theedgemalaysia.com/node/828215
5. The Edge Malaysia (19 Nov 2026): *Capital A's Move Digital gets court approval to convene creditors’ meeting for restructuring* - https://theedgemalaysia.com/node/826464
6. The Edge Malaysia (18 Nov 2026): *Capital A’s Move Digital gets three-month reprieve to restructure RM292 mil liabilities* - https://theedgemalaysia.com/node/826309
7. Free Malaysia Today (18 Sep 2026): *Capital A moves to exit from 99% owned BigPay, Tune Protect* - https://www.freemalaysiatoday.com/category/highlight/2026/09/18/capital-a-moves-to-exit-from-99-owned-bigpay-tune-protect
8. Fintech News Malaysia (21 Sep 2026): *Capital A Weighs BigPay Exit Under Proposed Restructuring* - https://fintechnews.my/60950/various/capital-a-restructuring-bigpay-tune-protect/
9. The Edge Malaysia (9 Jun 2026): *Singapore court moves to seize Capital A’s shares in BigPay and Teleport* - https://theedgemalaysia.com/node/806429
10. Fintech News Malaysia (1 Apr 2026): *BigPay Restructuring Impacts Senior Leaders Across Three Markets* - https://fintechnews.my/57603/payments-remittance-malaysia/bigpay-restructuring-2026/
11. Live verification (5 Dec 2026): `https://www.bigpayme.com` returned HTTP `Last-Modified: Sun, 22 Nov 2026 23:07:44 GMT` (page title "BigPay - Under Maintenance"). Public Threads posts shown above were captured on 5 Dec 2026, with personal details blurred.


---

*What I could not verify as of 5 December 2026: the outcome of Move Digital's 4 December Singapore High Court hearing (nothing public yet), and BigPay's own audited FY2025 loss figure. This is a reading of public filings and public posts, not legal or financial advice.*
