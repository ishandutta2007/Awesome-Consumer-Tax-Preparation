# Awesome-Consumer-Tax-Preparation

## Top Consumer Tax Preparation Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on DIY Filing, Document Parsing & Self-Hosted Tax Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Consumer Tax Preparation**. These tools help individuals prepare and file personal tax returns—covering everything from commercial DIY filing platforms with guided interviews to open-source engines that calculate tax deterministically and keep your financial data on your own device.

**Examples** include Intuit TurboTax, H&R Block, FreeTaxUSA, Cash App Taxes, SelfTax, and itr-agent (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted tax calculation, open-source document parsing, and community-driven filing assistance—ideal for taxpayers seeking privacy, avoiding per-return fees, and understanding the math behind their return. The open-source landscape has matured significantly: **SelfTax** provides a free AI-powered tax engine with deterministic math and local-only processing , **itr-agent** offers a local-first ITR filing agent for Indian taxpayers , and **OpenTaxSolver** remains a long-standing GPL-licensed federal/state calculator .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Intuit TurboTax](https://turbotax.intuit.com/)** | Dominant commercial US DIY tax platform with guided interviews and prior-return/financial-institution imports. | Starts at **$0** (Free Edition); Deluxe **~$49–$79** federal; Premier **~$99–$139** federal; **+$59–$69/state**. | **Free forever** for simple Form 1040 returns only (W-2, limited 1099-INT/DIV without Schedule B, standard deduction, EITC, CTC, student loan interest). Excludes itemized deductions (Schedule A), unemployment (1099-G), stocks/crypto, rentals, and self-employment (1099-NEC). | **Intuit Inc.**: ~$73B–$75B market cap; $21.45B annual revenue (FY 2026). |
| **[Cash App Taxes](https://cash.app/taxes)** | Mobile-first US federal and state DIY tax filing platform from Block (Square) with audit defense included. | **$0** for both federal and state returns (no paid tiers or add-on fees). | **Free forever** for all supported forms (including W-2, 1099-NEC/Schedule C, Schedule E, stocks, and crypto). Excludes multiple-state/part-year/non-resident state returns, foreign earned income (1040-NR), corporate/partnership/trust returns, and prior-year returns; requires a Cash App account. | **Block, Inc.**: ~$45B–$47B market cap; $24.19B annual revenue (FY 2025). |
| **[H&R Block](https://www.hrblock.com/)** | Major US DIY and assisted tax brand offering online filing and in-person offices with a real-time price preview. | Starts at **$0** (Free Online); Deluxe **$35–$55** federal; Premium **$70–$85+** federal; Self-Employed **$85–$115+** federal; **+$37–$40/state**. | **Free forever** for simple returns (W-2, unemployment 1099-G, retirement 1099-R, student loan interest/tuition, EITC, CTC, plus 1 free state return). Excludes itemized deductions (Schedule A), HSA (Form 8889), investments, rentals, and self-employment. | **H&R Block, Inc.**: ~$5.5B–$6.04B market cap; $3.95B annual revenue (FY 2026). |
| **[FreeTaxUSA](https://www.freetaxusa.com/)** | Budget-friendly US federal filing platform for simple to complex returns without aggressive upsells. | **$0** federal for all supported forms; **$15.99/state**; optional Deluxe Support **$7.99**, Pro Support **$44.99**. | **Free forever** for all federal forms (including itemized deductions, investments, rental property, and Schedule C self-employment). State e-filing is not free ($15.99/state) unless qualifying via IRS Free File income limits. | **TaxHawk, Inc.** (private): ~$35M–$100M est. annual revenue. |
| **[April](https://april.tax/)** | Embedded, white-label AI-powered tax API and filing backend for fintechs, neobanks, and wealth platforms. | **B2B enterprise contracts** (no direct-to-consumer retail tiers; white-label API pricing negotiated per partner based on filing volume and integration depth). | **No self-serve consumer free tier**; B2B partner sandbox/evaluation access is provided during enterprise onboarding. | **April** (private): ~$1M–$10M est. annual revenue; ~$100M–$250M est. valuation ($78M raised). |

## Open-Source GitHub Projects

- **[SelfTax](https://github.com/selftax/selftax)**  
  **The most complete open-source US consumer tax engine with AI-assisted document parsing.** **AGPL-3.0 licensed** . **Deterministic tax math**—"All tax math is deterministic code — pure functions you can read and audit. No LLM touches your tax calculation. Ever." . **AI is used only as a document parser** for unstructured files (rental statements, property management reports) that don't follow standard IRS formats. **Simple returns (W-2, 1099, 1098) require no AI at all**—everything runs locally in the browser . **Privacy architecture**: SSN, name, and address are stripped locally before anything leaves your device; structured forms are processed entirely in-browser; unstructured documents have PII replaced with placeholders before AI interpretation . **Supported forms**: W-2, Schedule E rental with passive loss (Form 8582), Schedule D capital loss carryover, Schedule A itemized (SALT, mortgage interest), Child Tax Credit (Schedule 8812), dependent care credit (Form 2441), QBI deduction (Form 8995) . **Auto-fills supported free IRS filing sites** directly in the browser . **Best for US taxpayers wanting a free, auditable, privacy-preserving alternative to TurboTax** for simple-to-moderate returns.

- **[itr-agent](https://www.npmjs.com/package/itr-agent)**  
  **The most sophisticated open-source Indian ITR filing agent.** **MIT licensed** . **Local-first**: no accounts, no uploads, no cloud; your PAN never leaves the process (masked in output) . **Claude interviews you one question at a time**, picks your ITR form (ITR-1/2/3/4), computes tax deterministically on your machine, reconciles documents, and walks you to the portal's submit button . **Deterministic computation**: FY 2025-26 (AY 2026-27) slabs, standard deduction, 87A rebate with marginal relief, 111A/112A capital gains, surcharge with 15% gains cap, 4% cess . **Document parsing**: Form 16, AIS (decrypted on-device with AES-256-CBC/PBKDF2), Form 26AS, broker P&L . **Reconciliation**: Form 16 vs AIS vs 26AS mismatch report to pre-empt 143(1)(a) and 139(9) notices . **MCP server** for Claude Desktop/Code and any MCP client . **Best for Indian taxpayers** wanting a local-first, agent-guided ITR workflow with deterministic math and document reconciliation.

- **[itr-tool](https://pypi.org/project/itr-tool/2.0.1/)**  
  **Offline Indian income tax computation tool for salaried individuals with ESOP/ESPP/RSU.** **Python 3.11+** . **Parses Form 16, AIS, 26AS, E-Trade exports, broker P&L, and mutual fund reports** . **Computes tax under both old and new regimes**, generates ITR-1/ITR-2 JSON, Statement of Total Income (STI), and PDF computation sheets . **CA-ready report** with 11 sections including salary, capital gains detail, wash sale G&L, MF, collation log, and exchange rates . **Folder-per-assessment-year structure** with config.yaml for personal details and deductions . **Best for Indian salaried taxpayers with equity compensation** wanting offline computation and CA-ready output.

- **[OpenTaxSolver](https://opentaxsolver.sourceforge.net/index.html)**  
  **The long-standing GPL-licensed US federal and state tax calculator.** **GPLv2**, C. **Free, safe, and secure program for calculating Tax Form entries for Federal and State personal income taxes** . **Automatically fills out and prints your forms** . Positioned as a no-cost alternative to TurboTax for basic federal/state computation . **Best for US filers wanting a simple, established open-source calculator** without guided interview features.

- **[taxbrainai-mcp](https://pypi.org/project/taxbrainai-mcp/)**  
  **Standalone MCP server exposing deterministic Indian income-tax tools.** **MIT licensed** . **Runs fully offline with no API keys**—no LLM call anywhere in the package . **Tools**: `compute_tax` (Decimal compute, Hypothesis-verified, cross-checked against official ITR utilities), `regime_compare` (old vs new with statutory citations), `simulate_scenario` (what-if analysis) . **Deterministic statute graph** vendored inside the package . Covers AY 2026-27 / FY 2025-26 for resident individuals/HUF (ITR-1/2/3/4) . **Best for developers** wanting a testable, offline Indian tax computation library or MCP tool for AI agents.

### Additional Strong Open-Source Options

- **Telos Tax** — **Experimental prototype built by a journalist with no coding or tax experience using Claude AI** (234,000 lines of code). **⚠️ Not for actual filing**—the creator explicitly warns "It's possible Claude got everything wrong" and released it for stress-testing by tax professionals . **Best as a proof-of-concept** for AI-generated tax software, not production use.
- **Simplify Tax** — **AI-powered Indian tax summary and optimization tool** using CrewAI agents and Google Gemini. **MIT licensed** . Analyzes bank statements, classifies income, calculates tax under both regimes, and recommends the best regime . **Best for Indian taxpayers wanting AI-assisted tax optimization** with a local-first approach.
- **IRS Direct File (source code)** — **The IRS released the majority of Direct File's source code to GitHub** in 2025, establishing trust with taxpayers and protecting the work regardless of future program status . **Best for transparency**—not a self-hosted tool, but the government's own filing software source.

**Frameworks for building custom systems**: Choose **SelfTax** for a US-focused engine with deterministic math and AI-assisted parsing , **itr-agent** for an Indian local-first agent-guided workflow , or **OpenTaxSolver** for a simple GPL-licensed calculator. For developers building custom tools, **taxbrainai-mcp** provides a testable, offline computation library.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Tax preparation software handles extremely sensitive PII including SSNs, income details, and bank information. **Only use tools that can demonstrate local-first processing or strong encryption**—review each project's privacy architecture before entering real data.
- **Open-source tax software is a young and risky category.** **SelfTax explicitly warns it is built but "not yet fully tested"** for many forms (1099 dividends, capital gains, Schedule C, K-1, etc.) . **Telos Tax's creator explicitly warns not to file with it**—it is an experimental prototype built without tax expertise . **OpenTaxSolver is a simple calculator**, not a guided filing platform. **itr-agent and itr-tool assume resident status**—NRI/RNOR computation differs . **Commercial platforms (TurboTax, H&R Block) have decades of validation and IRS e-file certification**, but charge per-return and upsell aggressively. **Validate whether you need a production filing tool (commercial) or an auditable calculator (SelfTax, itr-tool)** and always cross-check outputs against official IRS/IT department guidance before filing.

---

**Made for taxpayers, tax technologists, and developers building transparent filing infrastructure.**  
Let's make consumer tax preparation more open, auditable, and privacy-preserving.
