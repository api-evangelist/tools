---
title: Gitleaks
slug: gitleaks
description: A fast scanner that finds hardcoded secrets, API keys and tokens in git history, files and stdin,
  using regex and entropy rules, for pre-commit hooks and CI.
website: https://gitleaks.io
repository: https://github.com/gitleaks/gitleaks
license: MIT
licenseSource: github-api
openSource: true
licenseVerified: '2026-12-10'
stars: 31712
lastCommit: '2026-12-09'
archived: false
agent:
  interfaces:
  - cli
  consumes:
  - git
  emits:
  - json
  - sarif
tags:
- Security
- Secrets
- Secret Scanning
---

Gitleaks scans repositories, directories and piped input for secrets such as API keys, tokens, private keys and passwords, using a configurable set of regex and entropy rules. It runs as a pre-commit hook, in CI, or across a repository's full history. It is the most widely used open source secret scanner, and it is the first line of key management. A key that never reaches a repository doesn't need an emergency rotation.
