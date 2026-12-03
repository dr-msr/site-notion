---
title: "Public advisory: Did AI just break internet encryption? What post-quantum encryption actually means for your daily life and your systems"
slug: "post-quantum-encryption-en"
date: "2026-12-03"
status: "Public"
type: "Post"
category: ["Advisory"]
tags: ["advisory", "security", "post-quantum", "encryption", "ai", "healthcare", "malaysia"]
summary: "On 2 December 2026, eight major tech and AI companies backed urgent US government guidance to accelerate post-quantum encryption. Neither SHA-256 nor RSA-2048 broke overnight. Here is what post-quantum encryption actually does, which everyday services are still behind, and what ordinary users and IT teams should do."
thumbnail: null
---

<div style="text-align:center"><a href="/advisory/post-quantum-encryption-bm">Baca dalam Bahasa Melayu</a></div>

## What actually happened (and what did not)

If your feed has been full of claims that AI just cracked internet encryption, banking, or SHA-256 overnight, take a breath. Here is what is verified, and what is social media noise.

**1. Eight major tech and AI companies issued a rare joint statement (2 December 2026).**
Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle published a coordinated statement backing new U.S. government guidance:

> "We strongly support the guidance issued by the U.S. government urging organizations to move to the algorithms in the National Institute of Standards and Technology (NIST) Post-Quantum Cryptography (PQC) standards and to accelerate the migration as soon as possible. We are working to support organizations and governments in implementing this change across the internet."

**2. U.S. cyber agencies issued an accelerated transition advisory the same day.**
The Office of the National Cyber Director (ONCD), the National Security Agency (NSA), and the Cybersecurity and Infrastructure Security Agency (CISA) confirmed that frontier AI developers responsibly disclosed new mathematical discoveries affecting some cryptography currently in use. Alongside that statement, the NSA published Cybersecurity Advisory **PP-26-4956** (*Immediate Actions to Push Toward Post-Quantum*).

Crucially, ONCD, NSA, and CISA stated directly: **"recent SI advances do not present an immediate and widespread threat to that cryptography."**

**3. Where Elon Musk's post and the panic came from.**
On 29 November 2026, viral posts on X claimed an unnamed AI lab had cracked **RSA-2048**, an older encryption standard widely used in web certificates and legacy systems. Elon Musk replied, *"I've heard this from a few people,"* without naming a lab or showing evidence. Social media then mixed up RSA-2048, SHA-256, and Bitcoin.

Here is where the actual cryptography stands today:

- **SHA-256 is not broken.** SHA-256 is a hashing function (used for data integrity and in Bitcoin). No AI has breached it, and even future quantum computers would leave it practically secure. (Musk himself later reposted an assessment stating *"Your Bitcoin is safe (for now)."*)
- **RSA-2048 is not proven broken.** No AI lab or researcher has published a factored RSA-2048 key or practical attack. However, classical RSA and elliptic-curve encryption (ECC) are the older locks that future quantum computers will break, which is why governments and tech companies want everyone off them early.
- **What Anthropic actually published (30 November 2026).** Anthropic released four theoretical math papers (developed with unreleased Claude research models and verified in Lean 4) studying quantum attacks on structured lattices, the math behind NIST's new post-quantum standards (ML-KEM and ML-DSA). Both an independent panel of 21 cryptographers (the Cryptography Incident Review Group) and Cloudflare confirmed the result is **purely theoretical**: it is a "galactic algorithm" that would require a nonexistent quantum computer with billions of logical qubits and more resources than exist in our galaxy to touch real-world systems.

::: tab Public

![Public advisory infographic for the public: Did AI break internet encryption, how post-quantum locks work, daily-life examples and five things to do now](https://drmsr.dev/images/advisory/post-quantum-encryption-public-en.png?v=1)

[Share the public infographic](#share-image:/images/advisory/post-quantum-encryption-public-en.png)

## How post-quantum encryption works (in plain English)

Think of encryption as a lock on an envelope you send across the internet.

**Why the old lock has an expiry date:**
Most of the internet was built on older locks (**RSA** and **elliptic-curve encryption**). They work because they rely on one specific type of maths puzzle, like multiplying two gigantic prime numbers together. Today's computers take thousands of years to reverse that puzzle. The catch is that mathematicians already know a shortcut (Shor's algorithm) that a future quantum computer can use to pick that exact lock cleanly, and faster AI-assisted maths research makes waiting riskier.

**What makes post-quantum cryptography (PQC) special:**
Post-quantum encryption does not just make the old padlock bigger. It switches to a **completely different kind of maths puzzle**, such as finding a hidden shortest point inside a giant multi-dimensional grid (called a *lattice*). Even a future quantum computer has no fast shortcut for it.

**Why upgrading today stops "Harvest Now, Decrypt Later":**
An attacker does not need to crack your data today to hurt you later. They can quietly record encrypted internet traffic now, store it on a hard drive, and wait years for better computers to unlock it.
- If your data travels today under the **old lock**, a copy saved today can be opened in the future.
- If your data travels today under the **post-quantum lock**, a copy saved today stays sealed in the future too.

Upgrading the lock next year cannot re-seal a letter that was already copied yesterday. That is why tech companies are pushing the switch now.

## If 73% of Cloudflare traffic is already upgraded, what is in the other ~27%?

On 1 December 2026, Cloudflare reported that **73% of human web traffic** passing through its network is already protected by post-quantum encryption. That covers most modern browsing when you use an updated Chrome, Safari, or Edge browser on big cloud platforms.

The remaining **~27% (roughly a quarter to a third of traffic)** is the slower, older tail of the internet. It is not broken today, but it is still using the old lock:

- **Older phones, browsers, and un-updated apps.** Post-quantum encryption only turns on when *both* the website and your device speak it. An older phone or a browser that has not been updated in months falls back to the old lock.
- **Older local portals and small-business servers.** Many clinic systems, SME websites, older email servers, corporate VPNs, and vendor portals run older server software that has not been upgraded yet.
- **Home and office hardware.** Wi-Fi routers, CCTV cameras, and smart devices that rarely receive firmware updates.

## How this connects to your daily life

Not everything you do online needs to stay secret for twenty years. A simple way to judge your own risk is to ask: **"Would I still care if someone read this five or ten years from now?"**

- **Your supermarket receipt from 3 months ago or your fridge warranty:** Almost zero real-world risk. Nobody is spending future supercomputing power to read what groceries you bought or when your appliance warranty expires.
- **Your bank account:** Your bank did not get cracked last night, and login sessions expire in minutes. The part that matters over years is your **long-lived financial identity** (IC copies, loan documents, tax filings, statements) and making sure your banking app and phone stay updated so older connections are retired.
- **What actually matters most (long-shelf-life secrets):** **Medical records and lab results**, IC and passport scans, legal agreements, private family messages, and business files. You can cancel a stolen credit card in five minutes; you cannot cancel a medical diagnosis or your IC number.

## What to do now

1. **Update your phone, browser, and apps today.** Chrome, Safari, Firefox, iOS, Android, WhatsApp, and banking apps turn on post-quantum protection automatically through regular updates. Staying updated moves you out of the outdated ~27%.
2. **Do not panic-move money or crypto because of a viral post.** Neither banks nor SHA-256 collapsed overnight.
3. **Ignore any message telling you to "upgrade your encryption" or "re-verify your account".** Scammers love headlines like this. No bank or government agency sends links to upgrade encryption; always open the official app yourself.
4. **Keep two-step verification and unique passwords on.** Phishing and reused passwords are still thousands of times more likely to get your account hacked today than quantum maths.
5. **If you get caught by a scam riding this news, call 997 at once.** The National Scam Response Centre operates 24 hours a day.

:::

::: tab IT and developers

![Public advisory infographic for IT and developers: post-quantum encryption migration, six immediate steps aligned with NSA PP-26-4956, and healthcare guidance](https://drmsr.dev/images/advisory/post-quantum-encryption-it-en.png?v=1)

[Share the IT infographic](#share-image:/images/advisory/post-quantum-encryption-it-en.png)

## What this means if you build or run a system

The takeaway from 2 December is not "burn down your stack tonight". It is **stop treating post-quantum migration as a 2035 problem, and build crypto-agility now.**

As Cloudflare CEO Matthew Prince put it this week, the real shift is as much **"post-AI"** as **"post-quantum"**. AI-assisted maths research is compressing timelines. Even when a specific theoretical paper has no practical impact today, systems that hardcode legacy RSA or cannot swap cryptographic algorithms without a full rewrite are carrying serious technical debt.

Malaysia is ahead at the policy level: under the *ASEAN Post-Quantum Cryptography Readiness 2026* report, Malaysia was recognised as the only ASEAN country at Tier 1 readiness alongside the National Cryptography Policy (*MyKriptografi*) and the Cyber Security Act 2024 (Act 854). Policy readiness does not automatically patch individual SME servers, clinic apps, or custom APIs.

## Six practical steps (aligned with NSA PP-26-4956)

1. **Inventory where your system uses cryptography.** List every place you use TLS certificates, SSH keys, API signing, JWTs, database encryption, VPNs, and firmware or code signing. You cannot migrate what you have not mapped.
2. **Enforce TLS 1.3 and enable hybrid post-quantum key exchange at your edge.** If your site or API sits behind Cloudflare, AWS, Google Cloud, or modern Nginx/OpenSSL builds, verify that TLS 1.3 with hybrid PQC key exchange (such as X25519MLKEM768) is active rather than falling back to legacy TLS 1.2 RSA defaults.
3. **Stop shipping hardcoded cryptographic algorithms (build crypto-agility).** Keep cipher suites, key-exchange methods, and signing algorithms configurable via libraries and environment config. Avoid pinning custom or legacy RSA-1024/2048 choices directly in application logic.
4. **Prioritise by data shelf-life ("Harvest Now, Decrypt Later").** Start with systems that transmit or store data which must stay confidential 5 to 20 years from now: medical records, identity documents, legal contracts, and financial histories.
5. **Audit vendor roadmaps and firmware/hardware roots of trust.** Software can be patched in an afternoon; embedded hardware, medical devices, routers, and HSMs often cannot. Ask vendors for their NIST PQC (ML-KEM / ML-DSA / SLH-DSA) roadmap before renewing or buying new gear.
6. **Isolate and monitor legacy systems you cannot upgrade yet.** If an older server or device cannot support TLS 1.3 or PQC updates, keep it off the public internet, segment it behind a modern TLS-terminating proxy, and log all legacy cipher connections so nothing sits forgotten.

## If you work in healthcare, read this twice

Medical records are the textbook target for **Harvest Now, Decrypt Later**. A stolen credit card number can be cancelled in five minutes. A patient's diagnosis, mental health history, genetic record, or IC-linked lab results stay sensitive for life.

Under Malaysia's Personal Data Protection Act (PDPA), health information is sensitive personal data, and healthcare is one of the eleven critical sectors under the Cyber Security Act 2024 (Act 854). If you run a clinic management system, telemedicine app, lab portal, or health-AI tool, make sure traffic between clinic, cloud, and patient uses modern TLS 1.3 with PQC-capable edge providers today, and never leave legacy unencrypted or weak-TLS endpoints exposed.

:::

## References

- Anthropic, 2 December 2026, [Joint statement on transition to post-quantum cryptography](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) (jointly issued by Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, and Oracle)
- OpenAI, 2 December 2026, [Joint statement on transition to post-quantum cryptography](https://openai.com/index/joint-statement-post-quantum-cryptography/)
- CISA, NSA & ONCD, 2 December 2026, [Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)
- NSA, December 2026, [Cybersecurity Advisory PP-26-4956: Immediate Actions to Push Toward Post-Quantum (PDF)](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)
- Cloudflare Blog, 1 December 2026, [Post-quantum cryptography is still safe](https://blog.cloudflare.com/pq-is-still-safe/)
- The Star, 3 December 2026, [Anthropic, others support US post-quantum encryption guidance](https://www.thestar.com.my/tech/tech-news/2026/12/03/anthropic-others-support-us-post-quantum-encryption-guidance)
- The Edge Malaysia, [AI encryption scare coverage](https://theedgemalaysia.com/node/828008)
