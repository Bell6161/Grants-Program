# EIS Automated Smart Contract & AST Security Auditor (EIS-Auditor)

- **Team Name:** Ekhtizaly Systems / Bellal Tech
- **Payment Address:** 0xb6A9c8c8085dF59A3329AdE5dCC2fD4A9Ca5212d (USDC)
- **Level:** 1

## Project Overview :page_facing_up:

### Overview

EIS-Auditor is a zero-dependency, automated AST-level static security analyzer and continuous integration action designed to detect smart contract vulnerabilities, permission logic flaws, and secret leakages directly inside developer CI/CD workflows.

In the Polkadot ecosystem—where developers build across Substrate pallets, ink! contracts, and EVM parachains (e.g., Moonbeam, Astar)—security auditing is often conducted late in the development cycle through costly, time-consuming third-party reviews. EIS-Auditor solves this by providing developers with an immediate, automated pre-commit and CI verification gate that flags critical vulnerabilities (such as authorization bypasses, arbitrary delegatecalls, re-entrancy vectors, and unhandled return values) on every pull request before code reaches testnets or production.

Our team is dedicated to building developer-first tooling that strengthens the foundational security posture of decentralized applications.

### Project Details

- **Architecture:** Built with Python Abstract Syntax Tree (AST) visitors, deterministic pattern matchers, and SARIF (OASIS Standard Static Analysis Results Interchange Format) exporters.
- **Core Engine:**
  - AST Visitor for static control flow and function call validation.
  - Smart Contract Vulnerability Engine (tx.origin authentication bypasses, arbitrary delegatecall injections, dangerous selfdestruct patterns, timestamp manipulation).
  - Secret & Token Scanner (preventing hardcoded private keys, seed phrases, and API credentials from entering the codebase).
- **Target Stack:** Python 3.10+, Docker containerized execution, GitHub Actions runner native integration.
- **Limitations & Scope:** EIS-Auditor is designed specifically for automated static analysis (SAST) and pre-commit validation. It does not replace full formal verification or manual economic exploit auditing; instead, it catches structural code vulnerabilities automatically before manual audits begin.

### Ecosystem Fit

- **Placement:** Developer Tooling & Security Infrastructure for the Polkadot and Substrate ecosystem.
- **Target Audience:** Smart contract developers, parachain teams, dapp builders, and open-source contributors deploying to Polkadot AssetHub, Moonbeam, Astar, and EVM-compatible parachains.
- **Problem Solved:** Prevents common smart contract vulnerabilities and secret leaks from merging into main branches by making continuous security audits standard in GitHub CI/CD.
- **Distinct Value:** Unlike heavyweight enterprise SAST tools that require complex proprietary cloud setups or heavy Java/Node dependencies, EIS-Auditor is zero-dependency, runs directly inside a standard GitHub Action runner in under 5 seconds, and outputs standardized SARIF reports visible natively in the GitHub Security tab.

## Team :busts_in_silhouette:

### Team members

- Mohammad AbuGhaith (Lead Architect & Systems Engineer)

### Contact

- **Contact Name:** Mohammad AbuGhaith
- **Contact Email:** Ekhtizaly@hotmail.com
- **Website:** https://github.com/Bell6161

### Legal Structure

- **Registered Legal Entity:** Independent Software Engineer / Bellal Tech
- **Registered Address:** Dubai, United Arab Emirates

### Team's experience

Mohammad AbuGhaith is an experienced systems architect and automation engineer specializing in decentralized systems, code security auditing, and automated verification pipelines. The team maintains active Web3 security research, bug hunting tooling, and automated AST inspection repositories.

### Team Code Repos

- https://github.com/Bell6161/eis-security-auditor-action
- https://github.com/Bell6161

## Development Status :open_book:

An initial working MVP has been designed and tested locally, featuring the core AST scanner and CLI runner:
- Repository: https://github.com/Bell6161/eis-security-auditor-action
- Current MVP includes: `entrypoint.py`, `action.yml`, CLI arguments parser, secret scanner, and smart contract pattern validators.

## Development Roadmap :nut_and_bolt:

### Overview

- **Total Estimated Duration:** 2 months
- **Full-Time Equivalent (FTE):** 1 FTE
- **Total Costs:** 10,000 USD (100% in USDC)

---

### Milestone 1 — Core Static Analysis & Vulnerability Engine

- **Estimated duration:** 1 month
- **FTE:** 1 FTE
- **Costs:** 5,000 USD

In Milestone 1, we will implement the complete core static analysis engine, extending rules for smart contract security, AST control-flow verification, and automated test coverage.

| Number | Deliverable | Specification |
| -----: | ----------- | ------------- |
| **0a.** | License | Apache 2.0 |
| **0b.** | Documentation | Comprehensive inline code documentation, architecture guide, and setup instructions. |
| **0c.** | Testing Guide | Automated unit and integration test suite with >85% code coverage. A detailed testing guide explaining how to execute and verify tests locally. |
| **0d.** | Docker | Standalone Dockerfile allowing zero-install containerized execution of the security auditor. |
| **1.** | Smart Contract AST Rules | AST analysis rules detecting re-entrancy risks, unchecked low-level calls, and authorization bypasses. |
| **2.** | Secret & Credential Sniffer | High-entropy regex and token matching for private keys, mnemonics, and cloud credentials. |
| **3.** | Test Suite & Benchmarks | Suite of tests executed against curated vulnerable contract test cases demonstrating precision and recall. |

---

### Milestone 2 — GitHub Action & SARIF Ecosystem Integration

- **Estimated duration:** 1 month
- **FTE:** 1 FTE
- **Costs:** 5,000 USD

In Milestone 2, we will package the engine into a production-grade GitHub Action, generate SARIF-compliant output for GitHub Advanced Security, and provide a comprehensive developer guide.

| Number | Deliverable | Specification |
| -----: | ----------- | ------------- |
| **0a.** | License | Apache 2.0 |
| **0b.** | Documentation | Complete user guide detailing how to integrate the action into existing Polkadot/EVM CI/CD pipelines. |
| **0c.** | Testing Guide | End-to-end integration test demonstrating pull request verification and exit code enforcement. |
| **0d.** | Docker | Production GitHub Action Docker container published on GitHub Container Registry (GHCR). |
| **0e.** | Article / Tutorial | A detailed technical tutorial published explaining how to secure Polkadot smart contracts using automated CI/CD checks. |
| **1.** | GitHub Action Packaging | Full GitHub Marketplace release of `eis-security-auditor-action` with configurable severity thresholds. |
| **2.** | SARIF Standard Output | Export findings in standardized OASIS SARIF JSON format for direct display inside GitHub's Security code scanning tab. |
| **3.** | Demo Repository & Workflow | A public demo repository demonstrating the action catching vulnerabilities and posting PR comments. |

## Future Plans

- Continuously expand security rule sets for Substrate ink! contracts and Rust macro expansions.
- Provide open-source community support and maintain active security rule updates as new vulnerability patterns emerge.

## Additional Information :heavy_plus_sign:

- The initial prototype is already hosted at https://github.com/Bell6161/eis-security-auditor-action.
- No other funding or grants have been received for this project.
