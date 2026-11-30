<div align="center">

<img src="assets/hero.svg" width="100%" alt="Zcode Gateway — your ZCode accounts, one local gateway. OpenAI and Anthropic compatible APIs, account pool, generator, HTML reports.">

# Zcode Gateway

**Your ZCode accounts. One local gateway.**

OpenAI + Anthropic compatible API over the ZCode coding-plan (GLM-5.4 / GLM-5.3-Flash),
with an account pool, optional generator, live web dashboard and printable HTML reports.

[![version](https://img.shields.io/badge/v-3.0.0-8b7cf7)](#-quick-start)
[![license](https://img.shields.io/badge/license-MIT-34d399)](LICENSE)
[![platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-8b7cf7)](#-quick-start)
[![tests](https://img.shields.io/badge/tests-63%20passed-34d399)](#)
[![API](https://img.shields.io/badge/API-OpenAI%20%2B%20Anthropic-22d3ee)](#-connect-a-client)
[![models](https://img.shields.io/badge/models-GLM--5.4%20·%205.3--Flash-5eead4)](#-connect-a-client)

[Download v3.0.0](https://github.com/Esmail-sarhadi/zcode-gateway/releases/download/v3.0.0-build/ZcodeGateway-Setup-3.0.0.exe) ·
[Website](https://esmail-sarhadi.github.io/zcode-gateway/) ·
[Release notes](https://github.com/Esmail-sarhadi/zcode-gateway/releases/tag/v3.0.0-build) ·
[Security](SECURITY.md)

*Unofficial, independent project — not affiliated with ZCode or z.ai.*

</div>

---

## What it does

Your coding client speaks to `127.0.0.1:8788` with one local key. The gateway
authenticates, routes across your ZCode accounts (quota-aware, with cooldowns
and model caps), talks to the z.ai coding-plan API, and streams the answer
back — OpenAI or Anthropic dialect, your choice. Everything is visible in the
web dashboard, and every run can be exported as a redacted HTML report.

<div align="center">
<img src="assets/architecture.svg" width="100%" alt="OpenAI and Anthropic clients connect to the local gateway, which routes across the account pool to z.ai.">
</div>

---

## Screenshots — from a running instance

<table>
<tr>
<td width="50%">
<div align="center">
<img src="docs/screenshots/dashboard-overview.png" width="100%" alt="Overview page"/>
<br><sub><b>Overview</b> — health ring · KPIs · quick actions · Safe Mode banner</sub>
</div>
</td>
<td width="50%">
<div align="center">
<img src="docs/screenshots/accounts.png" width="100%" alt="Accounts page"/>
<br><sub><b>Accounts</b> — pool table · quotas · per-account actions</sub>
</div>
</td>
</tr>
<tr>
<td width="50%">
<div align="center">
<img src="docs/screenshots/config-doctor.png" width="100%" alt="Config Doctor"/>
<br><sub><b>Config Doctor</b> — 11 checks · safe repairs · Safe Mode toggle</sub>
</div>
</td>
<td width="50%">
<div align="center">
<img src="docs/screenshots/auto-generate.png" width="100%" alt="Auto Generate"/>
<br><sub><b>Auto Generate</b> — batch workers · live log · reports</sub>
</div>
</td>
</tr>
</table>

<details>
<summary>🎨 <b>Ten colour themes</b> — click to expand</summary>
<br>

| Light | Ocean depth |
| :---: | :---: |
| ![Light](docs/screenshots/theme-light.png) | ![Ocean](docs/screenshots/theme-ocean.png) |

| Sunset neon | Cyber lime |
| :---: | :---: |
| ![Sunset](docs/screenshots/theme-sunset.png) | ![Cyber](docs/screenshots/theme-cyber.png) |

`Dark` · `Light` · `Midnight` · `Sepia` · `High contrast` · `Ocean` · `Forest` ·
`Sunset` · `Nord` · `Cyber` — cycled from the top bar, saved per device, and
motion design honours `prefers-reduced-motion`.

</details>

---

## ⚡ Quick start

### Windows (recommended)

<table>
<tr><th>📦 Installer</th><th>⚡ Portable</th></tr>
<tr><td>

```text
ZcodeGateway-Setup-3.0.0.exe
```

Full Setup wizard, Start-Menu shortcuts, optional
autostart. Data lives in `%LOCALAPPDATA%\ZcodeGateway`
and survives updates and uninstall.

</td><td>

```text
ZcodeGateway-portable.exe
```

Single exe, no install. Writes `config.yaml`,
`accounts/`, `logs/` beside itself — move the
folder anywhere.

</td></tr>
</table>

> [**Download both from Releases**](https://github.com/Esmail-sarhadi/zcode-gateway/releases/tag/v3.0.0-build) (99 MB + 98 MB)

### Linux (headless VPS)

```bash
curl -fsSL https://raw.githubusercontent.com/Esmail-sarhadi/zcode-gateway/main/install-linux.sh | bash
```

Requires x86_64, systemd, glibc 2.35+. Or run from source: Python 3.10+ (3.13 recommended) with `pip install -r requirements/server.txt`.

### Then open the dashboard

```text
http://127.0.0.1:8788/dash
```

The first run prints the **admin key** to the console (also in `config.yaml`).
Sign in with it, add an account, and you are live.

---

## 🔌 Connect a client

Any OpenAI- or Anthropic-speaking tool works. Use a **client key** (not the
admin key) from `config.yaml`:

| Setting | Value |
| :--- | :--- |
| Base URL (OpenAI) | `http://127.0.0.1:8788/v1` |
| Base URL (Anthropic) | `http://127.0.0.1:8788` |
| API key | `gw-client-…` from `config.yaml` |
| Models | `GLM-5.3-Flash` · `GLM-5.4` |

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://127.0.0.1:8788/v1",
    api_key="gw-client-…",
)
response = client.chat.completions.create(
    model="GLM-5.3-Flash",
    messages=[{"role": "user", "content": "Hello from my own gateway"}],
)
print(response.choices[0].message.content)
```

Streaming, tool calling, vision and reasoning efforts are supported on both
dialects. **WorkBuddy tip:** *Avatar → System Settings → Models → Add → Custom*,
paste the base URL above and the client key — the two GLM models appear in your
model picker.

---

## 🧩 Features

| | |
| :--- | :--- |
| 🔌 **Two API dialects** | OpenAI `chat/completions` and Anthropic `messages` — streaming, tools, vision, reasoning |
| ⚖️ **Account pool** | Round-robin or quota-aware routing, cooldowns, model caps, plan-expiry tracking, JWT refresh |
| 🧪 **Generator** (optional) | Playwright signups, captcha strategies (CV / AI / mint), Psiphon + Surfshark exits, Cloudflare mail worker |
| 🩺 **Config Doctor** | 11 secret-safe health checks, one-click safe repairs, manual Safe Mode toggle |
| 📄 **HTML reports** | Redacted, printable run reports opened straight in your default browser |
| 🎨 **10 themes + motion** | Dark → Cyber, card-rise and shine animations, `prefers-reduced-motion` aware |
| 🛡️ **Security posture** | CSRF/DNS-rebinding guard, admin vs client key split, loopback-first, redacted logs |

<details>
<summary><b>Adding accounts</b></summary>

Open **Accounts** in the dashboard, then either:

- **Login with Zcode** — interactive sign-in, the snapshot is captured for you;
- **Import account** — paste a JWT from another install;
- **Import folder** — point at a folder of `*.txt` snapshots (email, token, refresh token);
- or let **Auto Generate** create and qualify new ones (mail routing required — see *Settings → Email setup*).

Snapshots live in `%LOCALAPPDATA%\ZcodeGateway\accounts` (installer) or
`accounts/` beside the exe (portable). One file per account, plain text, easy
to back up.

</details>

<details>
<summary><b>Safe Mode & rate limits</b></summary>

When z.ai answers `SIGNUP_RATE_LIMITED` for your IP, the gateway enters
**Safe Mode** and blocks new signup attempts until the provider's
`retry_after` passes (the banner shows the exact unlock time). It is a local
guard, not evasion — you can switch it off in *Config Doctor → Safe Mode*,
but the provider's limit still applies, so waiting usually saves quota.

</details>

---

## 📖 Documentation

| Doc | What's inside |
| :--- | :--- |
| [SECURITY.md](SECURITY.md) | Admin vs client keys, TLS fronting, exposing beyond loopback |
| [Release notes 3.0.0](https://github.com/Esmail-sarhadi/zcode-gateway/releases/tag/v3.0.0-build) | Everything new in this build + screenshots |
| [config.example.yaml](config.example.yaml) | Every option, commented |
| [generator/](generator/) | Signup pipeline, captcha solvers, claim jobs |

---

## 🤝 Credits & context

- Upstream project: [B3hnamR/AutoZcoder](https://github.com/B3hnamR/AutoZcoder) — this repo carries that codebase forward with the 3.0.0 dashboard, doctor and report work; the open PR lives [there](https://github.com/B3hnamR/AutoZcoder/pull/7).
- Maintained by **Esmail Sarhadi** ([@Esmail-sarhadi](https://github.com/Esmail-sarhadi)) — hardware/embedded engineer, builder of [Sana Smart Life](https://esmailsarhadi.mycvresume.ir).

## 📜 License

[MIT](LICENSE) — use it, fork it, ship it. ZCode and z.ai are trademarks of
their owners; this project is independent and unofficial. Auto-creating
accounts or bypassing provider limits may violate the provider's terms — use
accounts you are entitled to.

<div align="center">
<br>
<img src="assets/badges.svg" width="100%" alt="version 3.0.0 · MIT · Windows and Linux · 63 tests passed · OpenAI + Anthropic · GLM models">
</div>
