![Awesome Global Payroll Aggregation Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌍 Awesome-Global-Payroll-Aggregation

## 🚀 Top Global Payroll Engine Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Embedded Payroll APIs, Multi-Country Calculation Engines & Self-Hosted Payroll Frameworks*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Global Payroll Engines**. These tools provide the calculation, tax logic, and processing layer that payroll products and platforms embed—turning raw employee and wage data into compliant gross-to-net results, payslips, and filing artifacts without building country-specific tax engines from scratch.

**Examples** include Deel Payroll Engine, Check, Zeal, Salsa, Rippling Payroll, Papaya Global, CloudPay, Gusto Embedded, ADP, Remote, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence at the framework layer**, led by **Payroll Engine**—an MIT-licensed framework where payroll logic is not hardcoded but defined in configurable regulation layers that stack (base → country → industry → company) and can be overridden per tenant [citation:3][citation:9]. **PayE** provides a Go-based multi-country PAYE calculator with recursive tax brackets and minimum wage protection [citation:10]. **MultiCountryPayroll** is a production-ready Elixir/Phoenix simulation with realistic tax rules for 10+ countries and full MFA [citation:4]. The gap versus SaaS is **managed filing, remittance, and compliance liability**—Check, Salsa, and Zeal provide embedded payroll APIs where the provider handles tax filing and money movement [citation:1][citation:2][citation:6]; open-source frameworks calculate payroll but leave filing to you.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global payroll software and HR compliance market is estimated at **$13B–$25.6B** (2025–2026), growing at roughly **8.8%–9.7% CAGR** driven by cross-border hiring and API-first embedded payroll. Structurally, the sector has a **dual market**: **moderately concentrated at the enterprise top tier** (led by incumbents like ADP, Workday, and SAP), while **highly fragmented across the mid-market, SMB, and multi-country layers**, where EOR/global payroll platforms (Deel, Rippling, Remote) and embedded APIs (Check, Gusto Embedded, Salsa) compete.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limit | Revenue / Valuation |
| --- | --- | --- | --- | --- |
| **[ADP](https://www.adp.com/)** | Global payroll infrastructure (GlobalView in 40+ countries, Celergo in 140+ countries). | Starts at ~$79/mo + $4/employee (ADP RUN); enterprise quote for GlobalView/Celergo. | 3-month free trial promo (ADP RUN) for new SMBs; no free-forever plan. | ~$120B–$125B market cap ($21.95B FY26 revenue) |
| **[Deel Payroll Engine](https://www.deel.com/)** | Native payroll engine in 53 countries with instant gross-to-net calculations and EOR. | $29/employee/mo (Deel Payroll: Global) + $1,000 one-time setup fee per entity. | Free contractor management for up to 5 contractors; 14-day guided demo. | $17.3B valuation (~$1.5B ARR) |
| **[Rippling Payroll](https://www.rippling.com/)** | Global payroll across 185+ countries and 50+ currencies with automated tax filing and unlimited off-cycle runs. | $8/employee/mo billed annually ($10/mo monthly) as an add-on to core HRIS. | Free 14-day demo/trial via sales; no free-forever plan. | $16.8B valuation ($1B+ ARR) |
| **[Gusto Embedded](https://gusto.com/)** | Embedded payroll API for platforms wanting to add US-centric payroll, tax filing, and compliance. | Starts at $49/mo base + $6/person (Gusto Simple); partner revenue-share for Embedded. | 30-day free trial on standard Gusto; developer sandbox for Embedded API. | $9.3B valuation ($1B+ ARR) |
| **[Papaya Global](https://www.papayaglobal.com/)** | Global payroll and EOR platform covering 180+ countries with AI-powered compliance tooling. | $29/employee/mo (Payroll Plus); flat-fee EOR per employee. | Free 14-day guided demo/trial; no free-forever plan. | $3.7B valuation (~$200M est. revenue) |
| **[Remote](https://remote.com/)** | Global payroll and EOR across 90+ countries with no setup or onboarding fees. | $19/employee/mo (Global Payroll); $599/employee/mo (EOR annual). | Free HRIS for unlimited employees; 30-day free trial on select plans. | $3.0B valuation ($300M+ ARR) |
| **[Check](https://www.checkhq.com/)** | Embedded payroll API with MCP Server (301 tools), approval workflows, and sandbox simulation endpoints. | $39/mo base + $5 PEPM. | Free forever: up to 10 employees (core payroll + tax calc). | $725M valuation (~$23M–$42M est. ARR) |
| **[CloudPay](https://www.cloudpay.com/)** | Global payroll and payments across 140+ countries with CloudPay Navigator and continuous AI-validated payroll. | Starts at ~$15–$25/employee/mo (enterprise quote). | Free guided demo only; no self-serve free trial or free tier. | $300M–$500M+ total funding (~$100M+ est. revenue) |
| **[Salsa](https://salsa.dev/)** | Embedded payroll API with Standard Webhooks (78 events) and webhook-driven payroll run flows. | Base platform fee + per-active-worker fee (partner quote). | Free Sandbox (`api.sandbox.salsa.dev`) for API & UI testing; no live free tier. | $30M total funding (valuation undisclosed) |
| **[Zeal](https://www.zeal.com/)** | Mobile-friendly embedded payroll API (Android, iOS, web) for vertical SaaS and labor marketplaces. | Per-active-worker fee + partner revenue share (partner quote). | Free tier available (open sandbox/entry); live payroll requires partner onboarding. | ~$29.1M total funding (~$6.5M est. revenue) |

## 🔓 Open-Source GitHub Projects

- **[Frappe HR / HRMS](https://github.com/frappe/hrms)** [![GitHub Repo stars](https://img.shields.io/github/stars/frappe/hrms?style=social&color=white)](https://github.com/frappe/hrms/stargazers)  
  **Open-source HR and payroll suite** built on the Frappe Framework (Python/JS)—covers full employee lifecycles, attendance, leave, expenses, and a localized payroll and taxation engine.

- **[Horilla](https://github.com/horilla-opensource/horilla)** [![GitHub Repo stars](https://img.shields.io/github/stars/horilla-opensource/horilla?style=social&color=white)](https://github.com/horilla-opensource/horilla/stargazers)  
  **Open-source HRMS** built with Python (Django), HTMX, and PostgreSQL—features automated payroll computations linked with attendance, leave management, and recruitment.

- **[Payroll Engine](https://github.com/Payroll-Engine/PayrollEngine)** [![GitHub Repo stars](https://img.shields.io/github/stars/Payroll-Engine/PayrollEngine?style=social&color=white)](https://github.com/Payroll-Engine/PayrollEngine/stargazers)  
  **MIT-licensed framework for building multi-country, multi-industry payroll applications**—the most complete open-source artifact for **global payroll engine** functionality [citation:3][citation:9]. **Core idea**: **payroll logic is not hardcoded**—business rules are defined in configurable **regulation layers** that stack (base → country → industry → company) and can be overridden per tenant [citation:3]. **Regulation layers** define what to calculate—cases, wage types, collectors, reports, and lookups [citation:3]. **Cases** capture all wage-relevant data as time-stamped events with validity periods—enabling **continuous payroll** (run at any time, not just month-end) with unlimited cancel/undo and automatic retrospective calculations [citation:3]. **Payrun** processes case data through wage types and collectors, producing payslips, reports, and data exports [citation:3]. **Key features**: multiple payruns per period, company divisions, forecasts, instant payrun preview without side effects, **no-code Case actions** for data-entry control, **low-code C# scripting** for custom business rules in an isolated sandboxed runtime [citation:3]. **Multi-tenant** with regulation sharing between companies [citation:3]. **Best for**: software companies, payroll service providers, and enterprises wanting to build custom multi-country payroll applications on an MIT-licensed engine—accepting that **regulation content must be authored per country** and that the engine **does not file returns or remit payments** [citation:1][citation:3].

- **[OCA Payroll](https://github.com/OCA/payroll)** [![GitHub Repo stars](https://img.shields.io/github/stars/OCA/payroll?style=social&color=white)](https://github.com/OCA/payroll/stargazers)  
  **Odoo Community Association (OCA) payroll modules** (Python/XML)—connects employee work entries, attendance, and timesheets directly into Odoo's accounting and general ledger system.

- **[PayE](https://github.com/gilbert-amo/PayE)** [![GitHub Repo stars](https://img.shields.io/github/stars/gilbert-amo/PayE?style=social&color=white)](https://github.com/gilbert-amo/PayE/stargazers)  
  **Open-source Go-based payroll and pension management system**—multi-country support with configurable tax brackets [citation:10]. **Recursive PAYE tax calculation**: tax is calculated as a percentage of chargeable income and subtracted from basic salary recursively until salary reaches zero [citation:10]. **Automatic minimum wage protection**: minimum wage is automatically taxed at 0% before any other calculations [citation:10]. **Dynamic pension tier management**: add, remove, and update pension tiers at runtime [citation:10]. **Flexible salary calculation**: supports basic salary and piece-rate work; configurable salary splitting between basic salary and allowances [citation:10]. **Detailed payroll reporting** with step-by-step tax calculation breakdown [citation:10]. **Best for**: developers building payroll features needing a multi-country calculation engine with progressive tax brackets and minimum wage protection—accepting that it is a calculation library, not a full payroll platform.

- **[MultiCountryPayroll](https://github.com/DarkShadow99875/multi-country-payroll)** [![GitHub Repo stars](https://img.shields.io/github/stars/DarkShadow99875/multi-country-payroll?style=social&color=white)](https://github.com/DarkShadow99875/multi-country-payroll/stargazers)  
  **Enterprise-grade international payroll management system** built with **Elixir + Phoenix + LiveView**—a production-ready simulation showcasing advanced features for global HR and payroll operations [citation:4]. **Multi-country payroll engine**: realistic tax and contribution calculations for **10+ countries** [citation:4]. **Enterprise features**: multi-factor authentication (Microsoft Authenticator TOTP + Email OTP with method selection), background jobs (Oban) for asynchronous payroll processing, audit logging, role-based access control, analytics dashboard [citation:4]. **Employee self-service portal**: employees can view and update personal information [citation:4]. **PDF payslip generation** with ChromicPDF [citation:4]. **Tech stack**: Elixir 1.18, Phoenix 1.7, LiveView, Ecto, PostgreSQL/SQLite, Tailwind CSS [citation:4]. **Best for**: teams wanting a complete, production-ready reference implementation of a multi-country payroll system—accepting that it is a **simulation** with realistic tax rules, not a live filing platform.

- **[DOBHRAP Business Suite](https://github.com/olamidebello/DOBHRAP)** [![GitHub Repo stars](https://img.shields.io/github/stars/olamidebello/DOBHRAP?style=social&color=white)](https://github.com/olamidebello/DOBHRAP/stargazers)  
  **Self-hosted accounting operations, people records, tax estimates, and provider-backed financial workflows**—Python 3.11+, SQLite, responsive web GUI, Ansible, systemd, nginx [citation:7]. **Payroll**: **Check payroll creation**, tax/net-pay preview, provider result review, separate release approval, and provider status refresh [citation:7]. **Critical design**: **"No local estimate is passed off as live payroll withholding"**—employer, worker, workplace, tax, and funding onboarding happen in Check [citation:7]. **Workflow**: onboard in Check → create draft in Payroll Processing → submit for approval (different administrator reviews exact payload) → worker creates provider payroll and obtains calculated preview → separate release request → another administrator approves → worker checks provider preview timestamp and sends approval [citation:7]. **Idempotency**: Check POST requests carry stable idempotency keys; network ambiguity leaves a job `uncertain`—the worker will not automatically retry financial mutations [citation:7]. **Security**: credentials in Vault, not Git or GUI fields; Ansible generates encryption key once and never rotates automatically [citation:7]. **Best for**: teams wanting a self-hosted business suite that integrates with Check for live payroll—accepting that **live operation requires provider credentials, onboarding, permissions, and sandbox acceptance testing** [citation:7].

### Additional Strong Open-Source Options

- **Payroll Engine Regulation Examples** — The Payroll Engine repository includes **DerivedPayroll** and **ExtendedPayroll** examples demonstrating regulation inheritance and layered calculation [citation:3][citation:9]. **Best for**: developers learning how to author regulation layers for custom countries.
- **PayE Package Structure** — PayE provides a clean Go package structure (`types`, `payroll`, `pension`) for integrating its calculation engine into custom applications [citation:10]. **Best for**: Go developers wanting to embed PAYE calculation in their own payroll products.

**Frameworks for building custom systems**: For **building a multi-country payroll application with configurable regulation layers**, **Payroll Engine** provides an MIT-licensed framework with continuous payroll, no-code Case actions, and C# scripting—accepting that regulation content must be authored per country [citation:3]. For **a Go-based PAYE calculation engine with recursive tax brackets**, **PayE** provides multi-country support with minimum wage protection [citation:10]. For **a production-ready reference implementation of a multi-country payroll system**, **MultiCountryPayroll** provides a complete Elixir/Phoenix simulation with 10+ countries and full MFA [citation:4]. For **a self-hosted business suite with Check payroll integration**, **DOBHRAP** demonstrates provider-backed payroll with approval workflows and idempotency [citation:7]. **No open-source project provides managed statutory filing and remittance**—Check, Salsa, and Zeal provide embedded APIs where the provider handles tax filing and money movement [citation:1][citation:2][citation:6]; open-source engines calculate payroll but leave filing to you [citation:1].

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Calculation engines vs. embedded payroll APIs are distinct**: **Payroll Engine**, **PayE**, and **MultiCountryPayroll** **calculate** payroll and generate payslips—but **do not file returns with tax authorities or remit payments** [citation:1][citation:3][citation:10]. **Check**, **Salsa**, and **Zeal** are **embedded payroll APIs**—the provider handles tax filing and money movement on your behalf [citation:1][citation:2][citation:6]. Open-source gives you the engine; commercial APIs give you the compliance liability.
- **Payroll Engine requires regulation authoring**: The framework provides the engine and regulation-layer architecture—**you must author the country-specific regulation content** (cases, wage types, collectors, reports) for each jurisdiction you operate in [citation:3]. It is a framework for building payroll applications, not a turnkey global payroll product.
- **MultiCountryPayroll is a simulation**: It showcases realistic tax and contribution calculations for 10+ countries with enterprise features—but it is a **production-ready simulation**, not a live filing platform [citation:4]. Do not adopt it as a replacement for a commercial payroll provider.
- **DOBHRAP does not pass off local estimates as live payroll withholding**: Its payroll workflow delegates to **Check** for live calculation, tax, and net-pay preview—employer, worker, workplace, tax, and funding onboarding must happen in Check [citation:7]. Live operation requires provider credentials and sandbox acceptance testing.
- **Check's MCP Server is Early Access Beta**: APIs, tools, and behavior may change without notice—available to select partners [citation:13]. The hosted server runs code mode; local installs serve dynamic mode. **301 tools** wrap the Check Payroll API.
- **Salsa's webhook secret rotation requires contacting support**: The secret is returned as `signatureSecret` in the Create Webhook Endpoint response—to rotate it, contact Salsa support [citation:2]. Handlers fail closed: with the variable unset they return 500 instead of accepting anything.
- **PayE's recursive tax calculation is specific to PAYE systems**: It implements progressive subtraction where threshold amounts are progressively subtracted from basic salary—suited to jurisdictions using PAYE-style tax brackets [citation:10]. Verify applicability to your target countries before adopting.

---

**Made for payroll engineers, platform architects, and developers evaluating global payroll calculation and embedded payroll infrastructure.**  
Let's be honest about the gap between open-source payroll engines and commercial embedded payroll APIs.

## ⭐ Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Global-Payroll-Aggregation&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Global-Payroll-Aggregation&type=date&legend=top-left)

## 💖 Support

Thank you for checking out **Awesome-Global-Payroll-Aggregation**! 🙏  
If you found this repository helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new payroll engines or SaaS platforms
- 📢 **Sharing** it with your team and community

☕ **Buy me a coffee:** [Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)
