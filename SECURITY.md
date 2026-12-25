# Security Policy

LumeDesk gives remote control over computers and runs as SYSTEM, so security reports have the highest priority.

## Reporting a vulnerability

**Do not open a public issue, discussion or pull request for a security problem.** Report it privately through GitHub: go to the **Security** tab of this repository and choose **Report a vulnerability**.

Please include:

- the affected component (node/agent, client, coordinator, relay, quick support, web panel, wire protocol, VPN, RMM, automatic update) and the version or commit;
- steps to reproduce, or a proof of concept;
- the expected impact (for example: screen access without authentication, input injection, code execution, escaping the VPN isolation, a forged release signature).

## What to expect

- Acknowledgement within **3 business days**.
- A first assessment within **10 business days**.
- A fix with a regression test (every finding becomes a test) and an agreed disclosure date. The public advisory is published with the fix and credits the reporter, unless you prefer to stay anonymous.

There is no bug bounty program at this time.

## Supported versions

LumeDesk has no stable 1.0 release yet. Only the [latest release](../../releases/latest) (today 0.4.11) and the default branch get security fixes; computers update themselves from your coordinator, so keep them on the latest version.

## Scope

In scope: everything in this repository, including the wire protocol, the cryptography (written in Lume), the VPN, the coordinator, the web panel, automatic updates, and the build and release tools.

Out of scope: attacks that require prior administrator access to the node's machine, and vulnerabilities already public in the Lume language itself (please report those to the Lume project).
