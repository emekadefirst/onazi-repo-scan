# Onazi — Repo Security Scan

**Onazi Repo Sec** is a defensive, evidence-led security assessment skill for AI coding agents.

It first invokes the existing [Onazi Repo Analysis](https://github.com/emekadefirst/onzi-repo-analysis) skill to understand the target application's architecture, source execution paths, data model, APIs, authorization, infrastructure, integrations, and business logic. It then revisits security-critical source paths and performs a deeper security review.

## Install

Copy `.agents/skills/onazi-repo-sec/` into the corresponding skills directory supported by your coding agent, or install this repository as a skill source where your agent supports repository-based skills.

## Skill location

```text
.agents/
└── skills/
    └── onazi-repo-sec/
        └── SKILL.md
```

## What it assesses

- Authentication, authorization, object ownership, and tenant isolation.
- API input handling and common application security weaknesses.
- Business-logic abuse and integrity of payments, balances, subscriptions, bookings, approvals, and state transitions.
- Secrets, configuration, dependency and software-supply-chain risks.
- Suspicious code, unauthorized functionality, and malware indicators.
- Runtime correctness, resource leaks, concurrency, and denial-of-service risks.
- Infrastructure, containers, CI/CD, deployment, and operational controls.
- AI/LLM agent prompt injection, tool permissions, data boundaries, and unsafe autonomy.

Only applicable domains are assessed; findings must be grounded in the repository's actual implementation.

## Generated reports

The skill normally creates:

- `SECURITY_ASSESSMENT.md`
- `THREAT_MODEL.md`
- `SECURITY_FINDINGS.md`
- `BUSINESS_LOGIC_RISKS.md`
- `SECURITY_REMEDIATION.md`

## Assessment principles

- **Repo analysis first:** the existing `repo-analysis` skill is a mandatory prerequisite.
- **Source code is the evidence:** generated architecture documents help navigation but do not replace verification.
- **Read-only by default:** application source, configuration, dependencies, tests, and workflows are not modified.
- **Authorized scope only:** no unauthorized access, destructive testing, production exploitation, or third-party probing.
- **Secrets stay secret:** findings identify the location and type of exposed credential without reproducing its value.
- **No false assurance:** static checks cannot prove that an application is free of vulnerabilities or malicious code.

See [the skill instructions](.agents/skills/onazi-repo-sec/SKILL.md) for the complete workflow, review domains, evidence requirements, severity model, and report format.
