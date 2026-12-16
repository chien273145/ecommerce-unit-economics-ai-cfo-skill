# E-Commerce Unit Economics & AI CFO Auditor Skill (Stick to the Math)

**Open-source deterministic AI CFO skill (`SKILL.md`) + verified unit-economics formulas for Shopify & DTC brands.**

Drop `SKILL.md` into **Claude, ChatGPT, Cursor, or Antigravity** (or run the 100% client-side browser tool with zero login and zero data upload) to audit real Break-Even ROAS, Return-Adjusted Contribution Margin, Discount Cliffs, and Paid Ads CPA ceilings without hallucinated math.

- **Free Browser AI Profit-Leak Auditor (100% Local CSV — Zero Upload):** https://tools.iamalexc.com/ai-cfo-audit/
- **6 Free Unit-Economics Calculators (Zero Login):** https://tools.iamalexc.com/
- **Free 30-Page Book Samples (5 Playbooks on Leanpub):** https://books.iamalexc.com/
- **Weekly Worked-Math Case Breakdowns (Substack):** https://iamalexc.substack.com/

---

## Why This Exists

Ad platforms celebrate gross revenue divided by ad spend. Your bank account only keeps what survives after **landed COGS, outbound shipping, 3PL pick/pack, payment processing (`2.9% + $0.30`), promo codes, and return-rate erosion**.

Most general AI prompts hallucinate margins or confuse **Markup %** with **Margin %**. This skill enforces deterministic unit-economics guardrails before giving any scaling, pricing, or discounting recommendation.

---

## Core Formulas Included in This System

### 1. Return-Adjusted Contribution Margin & True Break-Even ROAS
```text
Net_Revenue                 = Gross_Price * (1 - Discount_Pct) * (1 - Return_Rate)
Payment_Fee                 = Gross_Price * (1 - Discount_Pct) * 0.029 + 0.30
Variable_Cost               = Landed_COGS + Outbound_Shipping + Pick_Pack + Payment_Fee + (Return_Rate * Return_Handling_Cost)
Contribution_Margin_Dollars = Net_Revenue - Variable_Cost
Contribution_Margin_Pct     = Contribution_Margin_Dollars / Net_Revenue
Break_Even_ROAS             = 1 / Contribution_Margin_Pct
```

### 2. The 20% Discount Cliff (Break-Even Volume Lift)
```text
Extra_Volume_Needed = (Old_Margin_Pct / New_Margin_Pct) - 1
```
| Normal Contribution Margin | 10% Off | 15% Off | 20% Off | 25% Off |
|---|---:|---:|---:|---:|
| **40% Margin** | +33% orders | +60% orders | **+100% (2.0x)** | +167% (2.7x) |
| **50% Margin** | +25% orders | +43% orders | **+67% orders** | +100% (2.0x) |
| **60% Margin** | +20% orders | +33% orders | **+50% orders** | +71% orders |
| **70% Margin** | +17% orders | +27% orders | **+40% orders** | +56% orders |

### 3. Tolerable Volume Loss on a Price Increase
```text
Max_Tolerable_Volume_Drop = Price_Hike_Pct / (Contribution_Margin_Pct + Price_Hike_Pct)
```
> **Warning:** Always plug **Margin %** (`Profit / Net Price`), NEVER **Markup %** (`Profit / Cost`). On a 60% margin hero SKU, a `+5%` price increase can absorb up to a `-7.7%` drop in unit volume and still produce the exact same gross profit dollars while shipping fewer boxes.

### 4. 4-Layer Paid Ads Diagnostic (Before Killing a Creative)
1. **Layer 1 (Hook):** `Thumbstop Rate = 3s Views / Impressions` (Floor: `>= 25%`)
2. **Layer 2 (Body):** `15s Hold Rate = 15s ThruPlays / Impressions` (Floor: `>= 12%`)
3. **Layer 3 (Click):** `Outbound CTR = Outbound Clicks / Impressions` (Floor: `>= 1.5%`)
4. **Layer 4 (Lander):** `Implied CPA = Outbound CPC / Post-Click CVR <= Unit Contribution Margin ($)`

---

## Quick Start (30 Seconds)

1. **Use in Browser (Zero Setup):** Open https://tools.iamalexc.com/ai-cfo-audit/ and drop your Shopify Orders CSV (parsed locally in JavaScript — never leaves your computer) or enter 6 SKU numbers.
2. **Use in Claude / ChatGPT / Cursor / Antigravity:** Copy [`SKILL.md`](./SKILL.md) into your custom instructions, Claude Project, or agent skills folder, then paste your SKU numbers or Shopify CSV summary.

---

## Free Companion Calculators & Comparison Guides

- [AI Profit-Leak Auditor (Local Shopify CSV)](https://tools.iamalexc.com/ai-cfo-audit/)
- [Break-Even ROAS Calculator](https://tools.iamalexc.com/break-even-roas-calculator/)
- [20% Discount Profit Margin Calculator](https://tools.iamalexc.com/discount-profit-margin-calculator/)
- [Shopify Profit Calculator](https://tools.iamalexc.com/shopify-profit-calculator/)
- [Max CPA Calculator](https://tools.iamalexc.com/max-cpa-calculator/)
- [Contribution Margin Calculator](https://tools.iamalexc.com/contribution-margin-calculator/)
- [Return-Rate Profit Calculator](https://tools.iamalexc.com/return-rate-profit-calculator/)
- [Free Triple Whale Alternative](https://tools.iamalexc.com/triple-whale-free-alternative/) · [Free Lifetimely Alternative](https://tools.iamalexc.com/lifetimely-free-alternative/) · [Free BeProfit Alternative](https://tools.iamalexc.com/beprofit-free-alternative/)

---

## Author & Full Playbook Library

Built by **AlexC** (*Stick to the Math*). Adapted from the 5-book e-commerce unit-economics library (*Ad Spend You Can Explain*, *The Brand Builder's Playbook*, *The Full-Stack Marketing Playbook*, *The No-Hype Funnel*, and *Clicks You Can Afford*).

- Read free 30-page sample PDFs: https://books.iamalexc.com/
- Weekly worked-math breakdowns: https://iamalexc.substack.com/

## License

MIT License — free to use, fork, and adapt for your own store or agency team.
