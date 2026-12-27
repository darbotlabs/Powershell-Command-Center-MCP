# PowerShell Command Center MCP Documentation

> **Markdown preview fallback:** This repository has no native documentation framework or renderer. This page is maintained as plain Markdown for GitHub and local Markdown previews.

## Repository status

This repository is in a planning/specification phase. The retained root [README.md](../README.md) describes the proposed MCP connector and includes legacy PSCC reference material. It does not describe an implementation that is already present.

**Evidence:** Revision `d6f58b750ddebf327aaa6fafaa57d853772123be` contains only `.github/copilot-instructions.md`, `LICENSE`, `NOTICE.md`, and `README.md`. No source code, package manifest, executable entry point, configuration template, tests, or build/lint configuration is present. The planning status is also stated in `.github/copilot-instructions.md`.

## Setup

### Repository checkout

```powershell
git clone https://github.com/darbotlabs/Powershell-Command-Center-MCP.git
Set-Location Powershell-Command-Center-MCP
git status --short --branch
```

These commands verify and enter a repository checkout. The repository does not currently provide a connector installer or package.

### Contributor prerequisites

The project documentation identifies PowerShell 5.1+ as the intended implementation baseline and Pester/PSScriptAnalyzer as the intended testing/linting tools. They are not installed or configured as repository dependencies today.

**Extracted facts:** `.github/copilot-instructions.md` documents PowerShell 5.1+, Pester, and PSScriptAnalyzer in the contributor guidance.

## Quick start

No runtime quick start is available yet because no executable MCP connector is implemented. To inspect the repository documentation:

```powershell
Set-Location /home/runner/work/Powershell-Command-Center-MCP/Powershell-Command-Center-MCP
Get-Content ./README.md
Get-Content ./docs/index.md
```

On GitHub, open [README.md](../README.md) or this page. In a local editor, use a Markdown preview.

## Architecture

The following architecture is **inferred from the specification** and is not extracted as existing source code:

- Package PSCC capabilities as a local MCP connector.
- Invoke PSCC through PowerShell SDK or subprocesses.
- Map PSCC Execution Methods to MCP commands.
- Manage thread accounts, concurrency, progress, logs, and consolidated output.
- Securely store credentials and expose only MCP-facing operations.

**Source evidence:** [README.md](../README.md) sections 1-7 describe these proposed connector goals and implementation constraints.

The legacy PSCC execution model is **extracted as reference information**:

1. The user selects an Execution Method.
2. PSCC creates separate PowerShell sessions called Threads.
3. Each thread can use a dedicated account and output.
4. Completed thread output is consolidated into a report.

**Source evidence:** `README.md` lines 99-103 describe this legacy workflow.

## Configuration

No repository-owned configuration file or schema exists. The README proposes, but does not implement, the following configuration areas:

- PSCC root directory and script locations
- Thread account configuration files or automated provisioning
- Target cloud environment
- Secure authentication credentials
- Thread count and service-specific concurrency limits

**Source evidence:** [README.md](../README.md) sections 2 and 4.

Do not assume that an account configuration format, environment variable, or credential store is implemented. No code or template is available to verify it.

## Main APIs and workflows

No main APIs or MCP commands are implemented or callable in this revision.

The README specifies these as **planned workflows**, not verified commands:

- Install and configure the connector
- Run a built-in PSCC Execution Method
- Provision thread accounts manually or automatically
- Run a custom `.ps1` script with input files
- Retrieve and consolidate thread output

**Source evidence:** [README.md](../README.md) section 5.

The README also describes legacy custom-script use: enable the Settings tab's Override Method option, select a `.ps1` script, and modify only the `CUSTOM SCRIPT SECTION` block. Those steps refer to the legacy PSCC UI and are not MCP connector commands.

**Source evidence:** `README.md` around the custom-script and template sections.

## Troubleshooting

Troubleshooting guidance below is recorded only where the repository identifies risks. It is not evidence that a current implementation contains fixes or diagnostics.

| Symptom or concern | Repository guidance | Evidence |
| --- | --- | --- |
| Authentication failure | Use supported interactive or configuration-based authentication; never log credentials in plaintext. | [README.md](../README.md), security and authentication sections |
| Missing module | Install only the modules required by the target PSCC workflow. | `.github/copilot-instructions.md`, Quick Start and module dependency guidance |
| Throttling or concurrency failure | Respect service-specific limits and account for per-user throttling. | [README.md](../README.md), concurrency section |
| PowerShell script blocked | Unblock `.ps1` files before execution. | [README.md](../README.md), technical implementation section |
| No MCP command works | No connector source or manifest is present in this revision. | Revision evidence above |

## Source and revision evidence

Substantive repository claims use the following sources:

| Claim | Source |
| --- | --- |
| Repository objective and proposed connector scope | [README.md](../README.md), lines 1-91 |
| Legacy PSCC architecture and workflow | [README.md](../README.md), lines 95-103 |
| Contributor setup conventions and intended tools | [.github/copilot-instructions.md](../.github/copilot-instructions.md) |
| MIT license | [LICENSE](../LICENSE) |
| Independent research/learning status and product-support disclaimer | [NOTICE.md](../NOTICE.md) |

Use the Git revision captured above to distinguish extracted repository facts from inferred design. Re-run `git rev-parse HEAD` after future implementation changes and update this page whenever source evidence changes.
