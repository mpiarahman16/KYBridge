# KYBridge — an AI copilot for business onboarding (KYB)

**Live demo:** open `index.html` in a browser, or visit the GitHub Pages link: https://mpiarahman16.github.io/kybridge/

KYBridge is a product concept for banks and payment companies. An AI agent runs the Know Your Business (KYB) checklist on each new commercial applicant, explains every finding and cites its source, and gives the analyst a risk score and a recommendation. **A person makes the final call on every case.**

> Prototype by Pia Rahman. All businesses, people and results are fictional sample data. The agent's steps are scripted on the front end; the demo makes no real registry or watchlist calls.

## The problem
Commercial onboarding often takes days. Analysts re-key registry data, chase missing beneficial-ownership documents, and clear name-screening alerts that are mostly false positives. Good applicants drop off while they wait.

## What the demo shows
- **Applicant queue** with four sample cases: low risk, missing owner, possible watchlist match in a high-risk industry, and a DBA name mismatch
- **Agent trace**: registry, beneficial owners, sanctions/PEP screening, document extraction, and web/industry risk, each with a status and a source
- **Risk score and recommendation**: approve, request information, or escalate to enhanced due diligence
- **Drafted request-for-information email** to the customer
- **Human-in-the-loop decision**: overriding the agent requires a written reason
- **Audit trail** of every agent step and analyst action

## Product thinking
| | |
|---|---|
| **Users** | Onboarding/KYB analysts, compliance reviewers, business applicants |
| **Success metrics** | Time to decision · first-review clear rate for low-risk cases · analyst override rate (as a measure of trust and drift) · applicant drop-off |
| **Guardrails** | No automatic declines · screening hits and high-risk industries always go to a person · overrides need a reason · every finding is traceable for examiners |
| **Roadmap** | Periodic re-screening · beneficial-ownership change alerts · case-management and core-banking integration · analyst feedback loop for model tuning |

## Run it
No build step. Clone the repo and open `index.html`, or turn on GitHub Pages (Settings → Pages → Deploy from branch → `main` / root).

## About me
Pia Rahman is a product leader and two-time co-founder with 10+ years across fintech, accounting software and financial services, including regulatory reporting at JPMorgan Chase and Northern Trust. More projects: https://github.com/mpiarahman16
