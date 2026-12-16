# Contributing to LumeDesk

LumeDesk welcomes contributions from everyone. Here is how to help.

## Contributions

Contributions are made as GitHub pull requests. Each pull request is reviewed by a maintainer and either merged or given feedback with the changes it needs. All contributions follow this process, including the maintainers' own.

If you want to work on an issue, claim it first with a comment on the issue, so two people do not do the same work.

## Before starting a change

- **New feature or enhancement:** open a discussion first and wait for a maintainer to agree before you start. Approval of the idea does not guarantee that a given implementation will be accepted.
- **Bug fix:** reproduce the problem on the default branch, and confirm the fix on a real machine of every platform it touches. Compiling, unit tests and code reading do not replace this test.
- **Security problem:** do not open a pull request or issue. Follow [SECURITY.md](../SECURITY.md).

## Project rules

These rules are not negotiable; a pull request that breaks one will be asked to change.

1. **100% Lume.** No external libraries, no C FFI, no third-party DLLs or helper binaries. Tools and scripts are Lume too. The only allowed outside code is what the operating system already ships (system DLLs on Windows) and the Wintun driver in `assets/wintun/`.
2. **Security first.** LumeDesk runs as SYSTEM. Validate every size read from the network **before** allocating. Compare secrets in constant time. Never reuse a nonce. An unauthenticated connection must never block the process. No default secrets in the code.
3. **The wire is versioned.** A change to a message, constant, timeout or key derivation must keep older LumeDesk nodes working: add a capability or a new protocol version instead of breaking the format.
4. **Code in English.** Function, variable, field, module and folder names in `src/` are English. Comments use `#`, never `//`. Files use LF line endings, never CRLF.
5. **Contracts and laws.** Critical functions carry `requires`/`ensures`, and each module has at least one `law`: size limits before allocation, anti-replay windows, nonce counters and timers are the first targets.
6. **Use `+%`, `-%` and `*%`** where the protocol expects arithmetic modulo 2^64 (counters, nonces, packet numbers, hashes). Plain `+`, `-` and `*` stop the program on overflow, on purpose.
7. **Every fix becomes a test.** Tests are `fn test_<name>() = <boolean expression>` in the module they cover.
8. **Unique names.** Lume has a flat namespace: helpers are `priv`, and public functions start with the module's prefix (`oct_`, `pb_`, `ses_`, ...).

## Checks before opening a pull request

From the repository root:

```sh
lume run scripts/verify.src [src/changed_file.src ...]   # check, test, prove and fmt --check
lume run scripts/verify.src --certify                    # cryptography and protocol modules
```

All of them must pass: `check`, `test`, `prove` (every obligation proven), `fmt --check`, and `certify` for cryptography and protocol modules.

## Pull request checklist

- Branch from the default branch, and rebase on it if your branch no longer merges cleanly.
- Keep commits small, each one correct on its own (it checks and its tests pass).
- Sign off your commits with the [Developer Certificate of Origin](https://developercertificate.org): `git commit -s`. By signing off, you (and your employer, if applicable) agree that your contribution is licensed under the [project license](../LICENSE).
- Add tests for the bug you fixed or the feature you added.
- The diff contains only what the change needs: no unrelated refactoring, renames or reformatting.

## Conduct

Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).
