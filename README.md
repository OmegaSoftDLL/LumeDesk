<p align="center">
  <img src="assets/lumedesk-256.png" alt="LumeDesk" width="128"><br>
  <b>LumeDesk</b><br>
  Remote access, mesh VPN and RMM in one self-hosted app, written 100% in Lume<br><br>
  <a href="#features">Features</a> •
  <a href="#building">Build</a> •
  <a href="#self-hosting">Self-hosting</a> •
  <a href="#file-structure">Structure</a> •
  <a href="SECURITY.md">Security</a><br>
  [<a href="README-PTBR.md">Português (Brasil)</a>]
</p>

> [!CAUTION]
> **Misuse disclaimer:** the developers of LumeDesk do not condone or support any unethical or illegal use of this software. Misuse, such as unauthorized access, control or invasion of privacy, is strictly against our guidelines. The authors are not responsible for any misuse of the application.

LumeDesk replaces three kinds of tools with a single program: remote desktop (like TeamViewer, AnyDesk or RustDesk), a zero-trust mesh VPN (like Tailscale or Headscale) and remote monitoring and management (like MeshCentral or Tactical RMM). You run your own server, so your data and your keys stay with you.

The same `lumedesk` executable is installed on every computer. With no command it becomes a node of your network; with a command it opens a session, offers quick support, or runs the coordinator or the relay.

Everything is written in the [Lume](#why-lume) programming language: cryptography, TLS 1.3, QUIC, Noise, protobuf, JSON, H.264, the VPN and the GUI, with no third-party libraries.

> [!NOTE]
> The current version is **0.4.11** ([download and release notes](../../releases/latest)). LumeDesk is young: expect rough edges, and please report them. The same app runs on Windows and on Linux x86_64 with an X11 desktop; Wayland and macOS are not supported yet.

## Features

**Remote access**
- Low-latency screen sharing with H.264 (GPU encoding when available), several monitors, 4:4:4 color, clipboard (text, images and files), drag and drop, file transfer that resumes and never overwrites.
- Quick support with a fixed 9-digit ID; access by password, by one-time code, or by asking the person at the computer.
- Remote terminal (only as the logged-in user, never SYSTEM), audio, chat, session recording (`.ldrec`) and a player.
- Tabs and previews for many sessions, an address book, Wake-on-LAN, and a live session that you can share with a colleague (view only or with control).
- Password exchange with SRP-6a, so the password never travels; TOTP, Windows Hello and passkeys.

**Mesh VPN**
- Direct peer-to-peer connections with NAT traversal, falling back to a relay (also over TLS on port 443 for networks that only allow HTTPS).
- Each computer gets a virtual address and a `*.lume` name served to the operating system; subnet routes and exit nodes.
- HuJSON access policies, access requests with one or two approvers, and a post-quantum hybrid key exchange (X25519 + ML-KEM-768).
- Join a network with a single invite code (`lumedesk --join ldi_...`).

**Management (RMM)**
- Inventory, scripts and tasks, notices to every machine, signed automatic updates with rollback.
- Web panel over HTTPS for the operator, with OIDC single sign-on and SCIM.
- An MCP server so AI agents can work with your machines under the same policies.

## Why Lume

Lume is a programming language with built-in formal verification: functions carry `requires`/`ensures` contracts and each module has `law`s that the compiler proves. LumeDesk uses this for the parts where a bug becomes a security hole: sizes read from the network are checked before any allocation, nonces and replay windows are proven, and secrets are compared in constant time.

The only code that is not Lume is what the operating system already provides (system DLLs on Windows) and the Wintun driver from WireGuard LLC, shipped unmodified in `assets/wintun/` under its own license.

## Download

Get the [latest release](../../releases/latest) (0.4.11). Windows and Linux are the same app, built from the same commit:

| System | File | Install |
| --- | --- | --- |
| Windows 10/11, x86_64 | `lumedesk-setup-0.4.11.exe` (signed) | double-click it: Program Files, a Windows service, starts with Windows |
| Linux x86_64, X11 desktop | `lumedesk-0.4.11-linux-x86_64.tar.gz` (one static binary) | `sudo ./lumedesk install`: the service, the VPN, the menu entry and the tray icon |
| Linux server | the same `.tar.gz` | `lumedesk coordinator` and `lumedesk relay` (see [Self-hosting](#self-hosting)) |

Check the files with `sha256sum -c SHA256SUMS`. Computers already in your network update themselves when your coordinator offers the new version; the update is signed with your own release key.

## Building

You need the Lume toolchain 1.3.0 or later (edition 2026), from its [releases](https://github.com/OmegaSoftDLL/Lume/releases/latest): on Linux or macOS `curl -fsSL https://github.com/OmegaSoftDLL/Lume/releases/latest/download/install.sh | sh`, on Windows in PowerShell `irm https://github.com/OmegaSoftDLL/Lume/releases/latest/download/install.ps1 | iex` (both check the SHA-256 of the package). Run `lume` from PowerShell or cmd on Windows, or from a Linux shell. The CI builds every pull request with the public Lume 1.3.0, pinned by its SHA-256. The 0.4.11 packages were built with Lume 2026.51.33 (before 1.3.0), profile `release`.

Check, test, prove and format every module:

```sh
lume run scripts/verify.src             # check + test + prove + fmt --check over src/
lume run scripts/verify.src --certify   # also certify the cryptography and protocol modules
lume verify --jobs=2 src/bin/lumedesk.src
```

Build the Windows app:

```powershell
lume build --profile release --subsystem windows --manifest assets/lumedesk.manifest --icon assets/lumedesk.ico --version-info "file=0.4.11.0,product=LumeDesk" src/bin/lumedesk.src -o lumedesk.exe
```

Build the app for Linux x86_64 (one static binary, no dependencies), or only the server and the relay:

```sh
lume build --profile release src/bin/lumedesk.src -o lumedesk
lume build src/bin/lumedesk-server.src -o lumedesk-server
lume build src/bin/lumedesk-relay.src -o lumedesk-relay
```

The whole app is large: give the compiler enough memory (for example `LUME_HEAP_CAP=8GB`) and a long timeout (`--build-timeout-ms 1800000`).

## Self-hosting

One computer of the network runs the coordinator, and at least one runs a relay. On Windows, `lumedesk network setup` does it for you (domain, panel, certificate and the first administrator). On a Linux server, the same binary of the Linux package runs both:

```sh
./lumedesk coordinator --help
./lumedesk relay --help
```

| Port | Protocol | What for |
| --- | --- | --- |
| 443 | TCP | relay over TLS 1.3 and, by ALPN, the coordinator |
| 3478 | UDP | STUN, so each node finds its public address for direct connections |
| 8444 | TCP | operator web panel (optional, open it only to your operators) |

Direct connections between nodes need no server port. Then create an invite with `lumedesk invite` and join the other computers with `lumedesk --join ldi_...`.

## File structure

| Folder | What is inside |
| --- | --- |
| [`src/bin`](src/bin) | entry points: `lumedesk` (the single app) and the standalone roles (server, relay, agent, client, quick support, player, MCP) |
| [`src/app`](src/app) | each role as a library: node, client, GUI, installer, accounts |
| [`src/crypto`](src/crypto), [`src/noise`](src/noise), [`src/quic`](src/quic) | SHA-2, HMAC, ChaCha20-Poly1305, Ed25519, X25519, ML-KEM, Argon2id, SRP; Noise IK; TLS 1.3 and QUIC |
| [`src/codec`](src/codec) | protobuf, session framing, JSON and HuJSON, wire identifiers |
| [`src/identity`](src/identity), [`src/control`](src/control) | device keys and IDs; enrollment and the network map |
| [`src/mesh`](src/mesh), [`src/relay`](src/relay) | STUN, path discovery, tunnel, direct/relay switching; relay server and client |
| [`src/session`](src/session), [`src/media`](src/media) | session protocol and channels; capture, H.264, input and window |
| [`src/policy`](src/policy) | policies, MFA, posture, audit and recording |
| [`src/coordinator`](src/coordinator), [`src/panel`](src/panel), [`src/rmm`](src/rmm) | control plane, web panel and OIDC, remote management |
| [`src/vpn`](src/vpn), [`src/service`](src/service), [`src/gateway`](src/gateway) | VPN data plane, TUN and `*.lume` DNS; Windows service; web gateway |
| [`src/mcp`](src/mcp), [`src/fuzz`](src/fuzz) | MCP server for AI agents; mutation fuzzing of every network and disk parser |
| [`scripts`](scripts) | tools written in Lume (verification, icon, Windows tests) |
| [`vectors`](vectors) | official RFC test vectors |

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](.github/CONTRIBUTING.md) and the [Code of Conduct](.github/CODE_OF_CONDUCT.md) first. Report security problems privately, as described in [SECURITY.md](SECURITY.md), never in a public issue.

## License

LumeDesk is free software under the [GNU Affero General Public License v3.0](LICENSE). Wintun is distributed under its own license ([assets/wintun/LICENSE.txt](assets/wintun/LICENSE.txt)).
