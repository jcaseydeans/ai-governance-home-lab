![AI Governance Home Lab](assets/ai-governance-home-lab.png)

# AI Governance Home Lab

I'm learning AI governance by doing the work: governing a local AI model the way a real company would. The company is Lakeside Pay, a made-up payments processor. Each lab is a folder with its own README, evidence and findings.

All data here is made up. Nothing comes from a real employer.

## Labs

| Lab | What it covers | AIGP domains | Status |
|---|---|---|---|
| [00 – Lab setup](00-lab-setup/) | Local AI model, repo, and a tested pre-commit secret scan. Part 4 moved the model to an isolated Mac mini ([change record](00-lab-setup/lab0-part4-change-record.md)) | I | Parts 1–3 done; Part 4 in progress |
| 01 – AI inventory | Find and catalog every AI system at Lakeside Pay | I, IV | Next |
| 02 – Risk assessment | Rate each system's risk using the NIST AI RMF | II, III | Planned |
| 03 – Govern the local model | Model card, access rules, logging | III | Planned |
| 04 – Testing | Prompt injection, data leaks, bias and accuracy | III, IV | Planned |
| 05 – Control matrix | Map controls to NIST AI RMF, ISO/IEC 42001 and the EU AI Act | II | Planned |
| 06 – Vendor due diligence | Review a third-party AI tool before buying it | II, IV | Planned |
| 07 – Monitoring and incidents | Monitor the model on the Mac mini and run an incident tabletop | IV | Planned |
| 08 – Capstone | AI policy, governance charter and board briefing | I–IV | Planned |

AIGP domains come from the IAPP AIGP Body of Knowledge (v2.1): I foundations, II laws, standards and frameworks, III governing AI development, IV governing AI deployment and use.

## Ground rules

- The AI system being governed runs locally only. No cloud AI models are part of the lab system.
- Every commit is scanned for secrets before it's saved (see `.githooks`).
- Fictional company and made-up data only.

## Cloning this repo

See the setup notes in [00-lab-setup](00-lab-setup/) to turn on the secret scan.

## About me

10+ years in payments operations and compliance, now building AI governance skills. [LinkedIn](https://www.linkedin.com/in/caseydeans)
