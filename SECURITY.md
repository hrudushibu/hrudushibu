# Security Policy

## Supported versions

Only the latest release and the `main` branch receive security fixes.

## Reporting a vulnerability

Do not open a public issue for security problems.

Report privately by email to **security@example.com** (replace with a real address), or use GitHub's "Report a vulnerability" feature under the repository's Security tab.

Include:

- A description of the issue and its impact
- Steps to reproduce, or a proof of concept
- Affected version or commit

## What to expect

- Acknowledgement within 3 business days
- An initial assessment within 7 days
- A fix or mitigation plan, and credit in the changelog if you want it

## Handling secrets

Never commit credentials. Use `.env.local` for local values and rotate any secret that was committed by mistake.
