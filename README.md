<p align="center">
  <img src="assets/banner.svg" alt="Awesome Consumer Tax Preparation Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🧾 Awesome Consumer Tax Preparation

> **Curated List of Consumer Tax Preparation SaaS Platforms & Open-Source Tax Engines**  
> *Focused on DIY Income Tax Filing, Automated Document Parsing, Local-First AI Tax Agents & Self-Hosted Calculators*  
> **Last updated: December 2026**

This repository tracks notable **commercial SaaS tax platforms** and **open-source personal tax preparation projects**. These tools help individuals prepare, calculate, and file personal income tax returns—covering everything from guided DIY filing software (TurboTax, H&R Block, FreeTaxUSA, Cash App Taxes) to privacy-first, deterministic open-source tax engines (Tax-Calculator, SelfTax, itr-agent, OpenTaxSolver) that keep your sensitive financial data on your own device.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [💻 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [☕ Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global tax preparation software market is estimated at roughly **$10.1 billion in 2026** (within a broader $10B–$23B+ tax technology ecosystem), with the United States representing the largest consumer hub. The sector is **highly concentrated (an oligopoly)** dominated by Intuit TurboTax (~37% market share) and H&R Block, sustained by heavy seasonal marketing, financial-ecosystem lock-in, and high switching costs—though budget challengers (FreeTaxUSA, Cash App Taxes) and local-first open-source engines are steadily gaining traction.

## ☁️ SaaS / Hosted Platforms

| Platform | Description | Pricing | Free Tier Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Intuit TurboTax](https://turbotax.intuit.com/)** | Dominant commercial US DIY tax platform with guided interviews and prior-return/financial-institution imports. | Starts at **$0** (Free Edition); Deluxe **~$49–$79** federal; Premier **~$99–$139** federal; **+$59–$69/state**. | **Free forever** for simple Form 1040 returns only (W-2, limited 1099-INT/DIV without Schedule B, standard deduction, EITC, CTC, student loan interest). Excludes itemized deductions (Schedule A), unemployment (1099-G), stocks/crypto, rentals, and self-employment (1099-NEC). | **Intuit Inc.**: ~$73B–$75B market cap; $21.45B annual revenue (FY 2026). |
| **[Cash App Taxes](https://cash.app/taxes)** | Mobile-first US federal and state DIY tax filing platform from Block (Square) with audit defense included. | **$0** for both federal and state returns (no paid tiers or add-on fees). | **Free forever** for all supported forms (including W-2, 1099-NEC/Schedule C, Schedule E, stocks, and crypto). Excludes multiple-state/part-year/non-resident state returns, foreign earned income (1040-NR), corporate/partnership/trust returns, and prior-year returns; requires a Cash App account. | **Block, Inc.**: ~$45B–$47B market cap; $24.19B annual revenue (FY 2025). |
| **[H&R Block](https://www.hrblock.com/)** | Major US DIY and assisted tax brand offering online filing and in-person offices with a real-time price preview. | Starts at **$0** (Free Online); Deluxe **$35–$55** federal; Premium **$70–$85+** federal; Self-Employed **$85–$115+** federal; **+$37–$40/state**. | **Free forever** for simple returns (W-2, unemployment 1099-G, retirement 1099-R, student loan interest/tuition, EITC, CTC, plus 1 free state return). Excludes itemized deductions (Schedule A), HSA (Form 8889), investments, rentals, and self-employment. | **H&R Block, Inc.**: ~$5.5B–$6.04B market cap; $3.95B annual revenue (FY 2026). |
| **[FreeTaxUSA](https://www.freetaxusa.com/)** | Budget-friendly US federal filing platform for simple to complex returns without aggressive upsells. | **$0** federal for all supported forms; **$15.99/state**; optional Deluxe Support **$7.99**, Pro Support **$44.99**. | **Free forever** for all federal forms (including itemized deductions, investments, rental property, and Schedule C self-employment). State e-filing is not free ($15.99/state) unless qualifying via IRS Free File income limits. | **TaxHawk, Inc.** (private): ~$35M–$100M est. annual revenue. |
| **[April](https://april.tax/)** | Embedded, white-label AI-powered tax API and filing backend for fintechs, neobanks, and wealth platforms. | **B2B enterprise contracts** (no direct-to-consumer retail tiers; white-label API pricing negotiated per partner based on filing volume and integration depth). | **No self-serve consumer free tier**; B2B partner sandbox/evaluation access is provided during enterprise onboarding. | **April** (private): ~$1M–$10M est. annual revenue; ~$100M–$250M est. valuation ($78M raised). |

---

## 💻 Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[PSLmodels/Tax-Calculator](https://github.com/PSLmodels/Tax-Calculator)** [![GitHub_Stars](https://img.shields.io/github/stars/PSLmodels/Tax-Calculator?style=social&color=white)](https://github.com/PSLmodels/Tax-Calculator/stargazers)  
  **Open-source U.S. federal individual income and payroll tax microsimulation model (Python).** Widely used by policy analysts, researchers, and developers to compute deterministic U.S. federal tax liabilities programmatically.

- **[NidheeshJain/itr-prep-skill](https://github.com/NidheeshJain/itr-prep-skill)** [![GitHub_Stars](https://img.shields.io/github/stars/NidheeshJain/itr-prep-skill?style=social&color=white)](https://github.com/NidheeshJain/itr-prep-skill/stargazers)  
  **Indian Income Tax Return (ITR) preparation skill.** Parses financial documents (Form 16, AIS, Form 26AS) to reconcile taxes, compare Old vs. New tax regimes, and prepare portal-ready ITR data packs.

- **[karanb192/itr-wala](https://github.com/karanb192/itr-wala)** [![GitHub_Stars](https://img.shields.io/github/stars/karanb192/itr-wala?style=social&color=white)](https://github.com/karanb192/itr-wala/stargazers)  
  **Deterministic Indian income tax engine and AI-agent CLI skill (Python).** Designed for Claude Code, Codex, and Gemini to compute liabilities across regimes and format portal-ready data packs.

- **[selftax/selftax](https://github.com/selftax/selftax)** [![GitHub_Stars](https://img.shields.io/github/stars/selftax/selftax?style=social&color=white)](https://github.com/selftax/selftax/stargazers)  
  **AGPL-3.0 licensed U.S. consumer tax engine with AI-assisted document parsing.** Deterministic tax math runs locally in the browser for W-2, 1099, 1098, Schedule A/D/E, and auto-fills supported free IRS filing sites with PII stripped before any AI parsing.

- **[rohitthink/freefile](https://github.com/rohitthink/freefile)** [![GitHub_Stars](https://img.shields.io/github/stars/rohitthink/freefile?style=social&color=white)](https://github.com/rohitthink/freefile/stargazers)  
  **Privacy-first local application for Indian freelancers (Next.js / Python / Tauri).** Helps freelancers navigate and prepare Indian Income Tax Returns locally without cloud uploads.

- **[Sagargupta16/itr-agent](https://github.com/Sagargupta16/itr-agent)** [![GitHub_Stars](https://img.shields.io/github/stars/Sagargupta16/itr-agent?style=social&color=white)](https://github.com/Sagargupta16/itr-agent/stargazers)  
  **MIT-licensed local-first Indian ITR filing agent & MCP server.** Interviews you step-by-step, parses Form 16, AIS (decrypted on-device), Form 26AS, and broker P&L, reconciles mismatches, and computes deterministic tax.

- **[robertdigital/OpenTaxSolver](https://github.com/robertdigital/OpenTaxSolver)** [![GitHub_Stars](https://img.shields.io/github/stars/robertdigital/OpenTaxSolver?style=social&color=white)](https://github.com/robertdigital/OpenTaxSolver/stargazers)  
  **Long-standing GPLv2-licensed U.S. federal and state tax calculator (C).** Computes tax form entries and automatically fills out and prints PDF tax forms without cloud dependencies.

### 🧩 Additional Open-Source & Package Options

- **[itr-tool](https://pypi.org/project/itr-tool/2.0.1/)** — Offline Python 3.11+ Indian income tax computation tool for salaried individuals with ESOP/ESPP/RSU, generating ITR-1/ITR-2 JSON and CA-ready PDF reports.
- **[taxbrainai-mcp](https://pypi.org/project/taxbrainai-mcp/)** — MIT-licensed standalone offline MCP server exposing deterministic Indian income-tax tools (`compute_tax`, `regime_compare`, `simulate_scenario`).
- **Telos Tax** — Experimental AI-generated tax software prototype (not for production filing).
- **Simplify Tax** — MIT-licensed AI-powered Indian tax summary and regime optimization tool using CrewAI and Google Gemini.

---

## 🤝 How to Contribute

1. Fork this repository.
2. Add or update a SaaS platform or open-source project with accurate, verifiable details.
3. Open a Pull Request!

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Consumer-Tax-Preparation&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Consumer-Tax-Preparation&type=date&legend=top-left)

---

## ☕ Support

Thank you for exploring **Awesome Consumer Tax Preparation**! If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new tools
- 📢 **Share** it with friends, colleagues, or tax-prep communities
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and research!

---

## ⚠️ Disclaimer

This repository is for informational purposes only and does not constitute tax, legal, or financial advice. Always verify calculations and filing requirements with official tax authorities or a qualified tax professional.
