# The Tier 3 Fintech Gap
## A Data-Driven PM Case Study
### By Mrunal Ghode | Aspiring Product Manager

---

## The One-Line Problem Statement

UPI has 500 million users and processes 22 billion transactions 
a month — but Tier 3 city merchants are being left behind, 
with unreliable payments, zero cashflow visibility, and no 
access to credit.

---

## 1. Why This Problem Matters — The Data

| Metric | Value | Source |
|---|---|---|
| UPI monthly transactions | 22.64 billion (March 2026) | NPCI |
| UPI annual volume 2025 | 228.3 billion transactions | NPCI |
| Active UPI users | 500+ million | NPCI |
| Rural UPI adoption | 38% preference | CoinLaw 2026 |
| Villages lacking 4G | 45,000+ villages | NPCI/RBI |
| Rural transaction failure rate | 3–5% (vs 0.8% urban) | Whalesbook 2026 |
| UPI merchant coverage gap | 70% pincodes have under 
500 active UPI merchants | CoinLaw 2026 |
| Active UPI users in metros | 400 million concentrated 
in Tier 1 cities | Whalesbook 2026 |

### The Gap in One Sentence
UPI's 400 million active users are concentrated in metros. 
Reaching the RBI's target of 1 billion users means cracking 
Tier 3 cities — where failure rates are 4x higher and 
merchant infrastructure barely exists.

---

## 2. My Framework — CIRCLES Analysis

### C — Comprehend the Situation
**Goal:** Increase UPI merchant adoption and transaction 
reliability in Tier 3 cities

**Platform:** Mobile-first, Android, regional language support

**Business context:** The next 500 million UPI users will 
come from Tier 2 and Tier 3 cities. Whoever solves this 
market wins the next decade of fintech in India.

---

### I — Identify the User
**Primary user: The Tier 3 Merchant**

Meet Ramesh. He runs a general store in Latur, Maharashtra.

- Age: 35–55
- Smartphone: Android, 3–4 year old device
- Language: Marathi — limited English literacy
- Monthly revenue: ₹80,000–2,00,000
- Current payment mix: 60% cash, 40% UPI
- Internet: Patchy 4G, frequent drops
- Biggest fear: UPI failure during a transaction 
  embarrasses him in front of customers
- Biggest aspiration: Access to working capital loan 
  to stock up before Diwali season

**Why Ramesh, not urban merchants?**
Urban merchants already have PhonePe, Razorpay, and 
BharatPe fighting for them. Ramesh has nobody.

---

### R — Report the User's Needs

**Need 1 — Reliable payments even without internet**
Ramesh loses 3–5% of transactions to UPI failures during 
network drops. Each failure risks losing a customer to the 
cash-only shop next door.

**Need 2 — Cashflow visibility in his language**
Ramesh has no idea how much he made today, this week, 
or this month. His "dashboard" is a paper notebook. 
He cannot access credit because he has no digital 
financial history.

**Need 3 — Access to micro-credit at the right moment**
Ramesh needs ₹50,000 before Diwali to stock inventory. 
Banks reject him — no credit score, no formal income proof. 
His UPI transaction history exists but nobody is using it 
to assess his creditworthiness.

---

### C — Cut Through Prioritisation

**Prioritising Need 1 — Reliable payments**

Reasoning: Needs 2 and 3 are valuable but downstream. 
If Ramesh cannot reliably accept payments, he will never 
trust the system enough to use it for financial management 
or credit. Reliability is the foundation everything else 
is built on.

**Prioritisation framework used: Impact vs Effort matrix**

| Need | User Impact | Business Impact | Effort | Priority |
|---|---|---|---|---|
| Reliable payments | High | High | Medium | 🔴 P0 |
| Cashflow dashboard | High | Medium | Low | 🟡 P1 |
| Micro-credit access | High | High | High | 🟢 P2 |

---

### L — List Solutions for Need 1

**Option A — Offline UPI via sound-based technology**
Process payments using audio tones when internet is 
unavailable. Transaction queues locally and syncs when 
connectivity returns. NPCI is already building UPI Lite 
Offline — this feature accelerates it for merchants.

**Option B — SMS-based payment confirmation**
When internet drops, send an SMS confirmation to both 
merchant and customer. Zero internet required. Works on 
any phone including feature phones.

**Option C — Merchant confidence score + proactive alerts**
Don't fix failures after they happen. Predict them. 
Use network quality data to show Ramesh a real-time 
"payment reliability score" and warn him before a 
high-risk transaction window.

---

### E — Evaluate Tradeoffs

**My pick: Option B — SMS-based payment confirmation**

**Why:**
- Option A (offline UPI) requires significant infrastructure 
  and regulatory approval — 6–12 months minimum
- Option C (predictive alerts) is clever but doesn't 
  actually solve the failure — it just warns about it
- Option B ships in 4–6 weeks, works on every phone, 
  requires no internet, and immediately eliminates 
  Ramesh's biggest fear — the embarrassing failed 
  transaction in front of a customer

**Risk:** SMS has a small cost per transaction. 
Mitigation: Charge merchants ₹99/month for a 
"Merchant Reliability Pack" — positive unit economics 
from day one.

**Second ship: Option A** — once Option B validates 
the market and builds trust, invest in offline UPI 
infrastructure.

---

### S — Summarise

For the Tier 3 merchant who loses 3–5% of transactions 
to UPI failures, the immediate solution is SMS-based 
payment confirmation that works without internet. 

Ship it in 6 weeks. Validate with 1,000 merchants 
in Maharashtra. Measure success via transaction 
failure rate reduction and merchant retention at D30.

Then use that trust to introduce cashflow dashboards 
and micro-credit — turning a payment tool into a 
complete financial operating system for Tier 3 India.

---

## 3. Success Metrics — HEART Framework

| Framework | Metric | Target |
|---|---|---|
| Happiness | Merchant CSAT score | >4.2/5 within 60 days |
| Engagement | Daily active merchants | 70% DAU/MAU ratio |
| Adoption | New merchant onboarding | 10,000 merchants in 90 days |
| Retention | Merchant D30 retention | >65% |
| Task Success | Transaction success rate | >98% (vs current 95–97%) |

---

## 4. The Bigger Vision — 3 Phase Roadmap

**Phase 1 — Reliability (0–6 months)**
SMS payment confirmation. Offline queue. 
Target: 98%+ transaction success rate.

**Phase 2 — Visibility (6–12 months)**
Regional language cashflow dashboard. 
Daily/weekly/monthly revenue summary via WhatsApp. 
No app download required.
Target: 50% of merchants check dashboard weekly.

**Phase 3 — Credit (12–24 months)**
Use 12 months of UPI transaction history to build 
a merchant credit score. Offer micro-loans of 
₹25,000–2,00,000 at competitive rates.
Target: ₹500 crore loan book in 24 months.

---

## 5. Why This Matters to Me

I studied Business Analytics and understand how data 
can unlock opportunities invisible to the naked eye. 

The data is clear: 70% of India's pincodes have fewer 
than 500 active UPI merchants. That's not a small gap — 
that's 600 million people underserved by the fintech 
revolution happening around them.

Ramesh doesn't need a prettier app. He needs a reliable 
one. And reliability, built on trust, built on data, 
is exactly what this product delivers.

---

## 6. Target Companies Building in This Space

| Company | Why relevant |
|---|---|
| Razorpay | Merchant payments infrastructure |
| PhonePe | Largest UPI volume, Tier 3 expansion |
| BharatPe | Built specifically for small merchants |
| Juspay | Payment reliability and checkout |
| Setu (by Pine Labs) | API infrastructure for fintech |

---

## Data Sources

- NPCI Monthly UPI Data (March 2026)
- CoinLaw UPI Statistics 2026
- Whalesbook — India UPI Boom Report 2026
- IBEF UPI Transactions Report 2025
- RBI Digital Payments Mission 2025

---

*Case study by Mrunal Ghode — Aspiring Product Manager*

*This case study was built using real published data, 
the CIRCLES framework, and the HEART metrics framework.*

*📧 Connect: www.linkedin.com/in/mrunal-ghode*
