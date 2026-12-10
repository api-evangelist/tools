---
title: TruffleHog
slug: trufflehog
description: Finds leaked credentials across git, cloud storage, chat and CI logs, and verifies each one against
  the issuing API to tell live secrets from dead ones.
website: https://trufflesecurity.com
repository: https://github.com/trufflesecurity/trufflehog
license: AGPL-3.0
licenseSource: github-api
openSource: true
licenseVerified: '2026-12-10'
stars: 29997
lastCommit: '2026-12-10'
archived: false
agent:
  interfaces:
  - cli
  consumes:
  - git
  emits:
  - json
tags:
- Security
- Secrets
- Secret Scanning
---

TruffleHog searches git history, filesystems, S3 buckets, Docker images, Slack, CI logs and more for credentials. It then **verifies** what it finds by calling the issuing provider's API to see whether the key still works. Verification is what separates it from a pattern matcher: it reports which leaked keys are live and need revoking now. Its library of detectors amounts to a map of every API whose keys show up in the wild, and of which of those providers make a key's status checkable by API.
