<!--
Read CONTRIBUTING.md before opening a pull request. It applies whether the code is written by hand or by an AI.
Feature pull requests need a maintainer's agreement in a discussion first.
Security fixes do not go through public pull requests: see SECURITY.md.
-->

## Type

- [ ] Bug fix
- [ ] Feature / enhancement
- [ ] Translation / documentation

## Linked issue or discussion

Fixes #

## What and why

<!-- The problem, the root cause (for bug fixes), and how this change solves it. Keep it short. -->

## Checks

<!-- Paste the end of the output. Every item must pass. -->

- [ ] `lume run scripts/verify.src <changed files>`: check, test, prove (all obligations proven) and fmt --check
- [ ] `lume run scripts/verify.src --certify <changed files>` (cryptography and protocol modules)
- [ ] A test covers the bug fixed or the feature added

## Test on real machines

<!--
Builds and unit tests do not replace this. Say what you could not test.
For each machine: OS and version, controlling or controlled side, direct / relay / local network.
-->

**Environment:**

**Steps and results:**

**Not tested:**

## Wire compatibility

- [ ] This change does not touch the wire format, or it adds a capability / protocol version so older nodes keep working.

## Checklist

- [ ] The code is 100% Lume, in English, with `#` comments and LF line endings.
- [ ] Sizes from the network are checked before allocating; secrets are compared in constant time; no nonce is reused.
- [ ] The diff contains only what this change needs.
- [ ] My commits are signed off (`git commit -s`).
