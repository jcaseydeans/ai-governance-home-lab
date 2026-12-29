# Lab 0 – Building the AI Governance Home Lab

This document defines the system boundary and technical controls for Lab 0 of my AI Governance Home Lab—a local AI sandbox built for fictional payments company Lakeside Pay using Ollama, PowerShell 7.7, and GitHub. Through verified configurations, commit history, and security tests, it proves the environment is auditable, separated from cloud AI services, and protected against accidental secret leaks.

> **Update – Part 4 (December 2026):** The model no longer runs on the laptop. It now runs on a dedicated Mac mini with Linux Mint, full-disk encryption, a firewall, and the isolated guest Wi-Fi. This page describes Parts 1–3 as they were built and is kept as history. For the move, the controls on the Mac mini, and the evidence, see the [Part 4 change record](lab0-part4-change-record.md).

## Purpose and Scope

This lab establishes a controlled environment to practice governing an AI system for Lakeside Pay. **In scope** are three core boundaries: the local Windows 11 laptop and its command-line tools, the local Llama 3.2 model running via Ollama, and the `ai-governance-home-lab` GitHub repository. **Out of scope** are Ollama's cloud models, third-party AI APIs, and any real customer or payment data.

## Components

- **Host & OS:** Windows 11 laptop (i7, 16 GB RAM) running PowerShell 7.7.0 and VS Code.
- **Version Control & Security:** Git (2.56.1.windows.1), GitHub, and Gitleaks (8.30.1) running as a pre-commit hook (an automated check that scans files before Git saves a commit).
- **AI & Scripting Runtime:** Ollama (0.40.19) running **Meta `llama3.2` (3.2B parameters, ~2.0 GB)** locally; Python (3.15.2) installed and verified for Lab 4 evaluation scripts.
- **Model Governance Facts:** Uses `Q4_K_M` quantization (compressed to about 4 bits per weight to save memory), has a **December 2023 knowledge cutoff**, and is governed by the **Llama 3.2 Community License Agreement** and **Acceptable Use Policy**.

## Lab Diagram

The diagram below shows both the local AI interaction flow and the repository push flow, illustrating how all tools, models, and private rules remain inside the laptop boundary:

```mermaid
flowchart LR
    subgraph Laptop ["Lab Laptop (Local & Private)"]
        You[You] --> PS[PowerShell]
        PS --> Ollama[Ollama]
        Ollama --> Model[llama3.2 Model]

        Repo[Local Repo] --> Hook[Secret-Scan Hook]
        Rules[Private Rules File] -.->|reads| Hook
    end

    Hook -->|git push| GitHub["GitHub (Public Cloud)"]
    Ollama -.->|not used| CloudModels["Ollama Cloud Models (Unused)"]

    style Laptop fill:#16241c,stroke:#3fb950,stroke-width:2px
    style CloudModels fill:#2b1d1d,stroke:#f85149,stroke-dasharray: 5 5,color:#8b949e
```

## Controls

| Control | Risk Reduced | Verification Test |
| :--- | :--- | :--- |
| **Non-admin PowerShell window** | Accidental system-wide changes or privilege escalation (scripts gaining administrator rights) | Confirmed `IsInRole('Administrators')` returned `False` |
| **`winget --exact` & `--source winget`** | Installing look-alike, typosquatted, or unintended packages | Verified `Microsoft.Powershell` (lowercase `s`) failed while `Microsoft.PowerShell` matched |
| **Publisher verification** | Installing tampered software from untrusted publishers | Confirmed `Publisher: Microsoft Corporation` via `winget show` |
| **Local-only Ollama (`llama3.2`)** | Sending prompts or internal data to cloud AI providers | Ran `ollama run llama3.2` locally with cloud models unused |
| **GitHub private email** | Exposing a personal email address in public Git history | Checked `git config user.email` and GitHub commit metadata |
| **`.gitignore`** | Staging `.env`, `private-rules.toml`, `*.gguf` model files, or OS clutter | Verified `git check-ignore -v .env` traced to line 2 |
| **Pre-commit Gitleaks hook** | Pushing hardcoded secrets to public GitHub | Verified a commit containing the real host serial number was blocked; clean commits (289 B and 308 B) passed |
| **`--redact` flag** | Exposing secrets in terminal logs or screenshots | Confirmed the blocked commit output masked the serial number as `REDACTED` |
| **`.gitattributes` (`eol=lf`)** | Windows `CRLF` line endings breaking the hook on macOS/Linux | Confirmed `Format-Hex` showed `0A` (`LF`) endings and the `CRLF` warning stopped for the hook |
| **Executable permission (`100755`)** | Hook silently failing to execute on macOS/Linux clones | Ran `git update-index --chmod=+x` and confirmed mode `100755` |

## Evidence

- **`00-lab-setup/lab0-model-info.txt` (commit `54f7239`):** Captures `ollama show llama3.2` output converted to UTF-8, documenting parameters, quantization, and license terms.
- **`00-lab-setup/lab0-first-test.txt` (commit `7cf5775`):** Records three local test prompts and responses (2.39 KB, scanned clean by Gitleaks).
- **Control Commits:** `ef6cb0f` (initial model baseline), `3f86438` (Gitleaks pre-commit hook with `--redact` and `.gitattributes`), `b17aeff` (`chmod +x` executable flag `100755`), and `bd8e0f3` (`.gitignore`).

## Findings and Fixes

- **Untracked Legacy Python:** Found an untracked Python 3.13.7 installation alongside a legacy launcher, creating an unpatched software risk. Removed both and installed Python 3.15.2 cleanly (`python --version`).
- **UTF-16 Encoding Blind Spot:** PowerShell 5.1's `>` operator saved `lab0-model-info.txt` as UTF-16 (`FF FE`), causing Git and Gitleaks to skip it as binary—meaning the commit scan read only 118 bytes (the README alone). Caught the gap via `git diff --numstat` and `Format-Hex`, re-saved the file as UTF-8 (`EF BB BF`), and upgraded to PowerShell 7.7.0 (verified via `Format-Hex` showing plain UTF-8 `65 6E 63` on `enc-test.txt`). *Limit: the earlier UTF-16 file version remains unreadable in Git commit history.*
- **Cross-Platform Hook Risks:** Fixed `CRLF` line-ending warnings and non-executable hook permissions (`100644`) using `.gitattributes` (`eol=lf`) and `chmod +x` (`100755`).
- **Model Hallucinations:** In baseline testing, Llama 3.2 misstated its knowledge cutoff as 2022 (actually December 2023), cited an outdated $100,000 Same Day ACH limit (raised to $1 million in March 2022), and confused SOC 2 Type II with SOC 1 financial controls—highlighting automation-bias risks for Lab 4 testing.

## Setup Notes

1. **Install Tools & Clone Repo:** Install Git, Ollama (`ollama pull llama3.2`), and Gitleaks (`winget install --id Gitleaks.Gitleaks --exact`), then clone this repository. *(Note: `.gitignore` works automatically).*
2. **Activate the Pre-Commit Hook:** Run `git config core.hooksPath .githooks` inside the repo folder.
3. **Create Private Rules:** Create the folder `$HOME/.config/gitleaks` (`mkdir $HOME/.config/gitleaks`) and create `private-rules.toml` inside it using a text editor (never type real secrets into terminal commands, where shell history logs them):
   ```toml
   title = "Local Private Secret Rules"

   [extend]
   useDefault = true

   [[rules]]
   id = "custom-host-serial"
   description = "Block accidental commit of host serial number"
   regex = '''REPLACE_WITH_YOUR_SERIAL_OR_SECRET'''
   ```
4. **Test & Clean Up:** In a text editor, create a temporary test file containing the actual value your rule checks for, stage it (`git add`), and verify `git commit` blocks it with `REDACTED`. Unstage (`git reset`) and delete the test file afterward.

## Limitations and Next Steps

- **Limitations:** The model runs on a shared personal Windows 11 laptop rather than an isolated sandbox; the pre-commit hook only detects defined rules, can be bypassed locally with `git commit --no-verify`, and is skipped if files are uploaded via GitHub's web interface; three prompts represent a basic smoke test rather than full evaluation.
- **Next Steps:** Build an AI asset inventory (Lab 1), automate Python accuracy evaluations (Lab 4), and migrate the runtime to an isolated Linux Mac mini sandbox (Lab 7). *Update: the migration was done early, in Lab 0 Part 4 – see the [change record](lab0-part4-change-record.md).*