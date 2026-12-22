# Governance

## Ownership

The project founder is the product owner and retains final authority over project scope, security claims, architecture changes, releases and repository permissions.

## Roles

- **Owner:** project direction, final approval and GitHub organization administration.
- **Maintainer:** reviews code and documentation within assigned areas.
- **Security reviewer:** independently challenges threat assumptions and security-sensitive changes.
- **Contributor:** submits issues and pull requests.
- **AI agent:** produces proposed research or changes under a human-controlled task; never self-approves, merges or releases.

## Repository controls

- Protect the default branch.
- Require pull requests and CI checks.
- Use CODEOWNERS for security-sensitive areas.
- Require an independent reviewer for cryptography, authorization, process isolation and release tooling.
- Use least-privilege GitHub Actions permissions.
- Keep signing keys, OAuth tokens, API keys and grant application data out of the repository.
- Do not allow first-time contributors to access release secrets.

## Growth path

Each step is taken only by a written decision of the owner. Participation does not grant elevated access.

1. **Contributor:** opens issues and pull requests from a fork. No write access merely for participating.
2. **Maintainer:** appointed by a written owner decision; scoped to named paths in CODEOWNERS; review rights only in those areas; **no repository admin**.
3. **Co-owner:** appointed by a written owner decision. Admin or ownership permissions, if granted at this step, are recorded in that decision.

A security reviewer, when appointed, is a separate written owner decision and is not implied by maintainer or co-owner status.

## Decision process

Architecture changes require an ADR. The owner accepts or rejects the ADR after review. Security-sensitive changes require tests and independent review. An AI agent cannot be the sole author and approver of a security-sensitive change.

## Community

Invite experts through concrete, bounded research issues. Do not grant administrative access as a condition of participation. Publish known limitations and the security review status honestly.
