# J.P. Morgan Payments Developer Portal — Merchant Integrations Agent Skills

A set of [Agent Skills](https://agentskills.io/) that give GitHub Copilot, Claude Code, Cursor, and other Agent harnesses procedural knowledge of J.P. Morgan's Payments Developer Portal (PDP) APIs. They provide a conversational experience that walks you from getting started with J.P. Morgan Payments APIs to integrating with new ones and expanding your integration — without you having to re-read the docs.

## Disclaimer

> **Use at Your Own Risk.** The code and instructions provided in this repository are intended for reference purposes only. The maintainers of this repository do not assume any responsibility for any issues, damages, or losses that may arise from the use of this code or instructions.

These skills rely on AI agents to produce code, and **all generated code must be reviewed and verified by a qualified engineer before being deployed to production**. AI-generated code can contain subtle correctness, security, or compliance defects.

> **Early access.** Account Updater, Tokenization, 3-D Secure, Reporting, Consumer Profile Management, and `jpm-notifications` are early access — expect to do additional testing and validation before relying on them.

---

## What's Inside

This repository ships a set of Agent Skills. Some chain together to take you from onboarding through your first integration, while others stand on their own: **`jpm-csr`** is a standalone onboarding helper (generate a CSR), and **`jpm-notifications`** is a companion to `jpm-merchant-integrations` for receiving inbound webhook events.

| Skill | Path | Purpose |
| ----- | ---- | ------- |
| `jpm-integrations-get-started` | [`skills/jpm-integrations-get-started/`](skills/jpm-integrations-get-started/SKILL.md) | Get started with J.P. Morgan Payments — disclaimer acknowledgment, goal triage, credential check, and `.env` setup |
| `jpm-oauth` | [`skills/jpm-oauth/`](skills/jpm-oauth/SKILL.md) | Generates a working OAuth (JWT signing + IDAnywhere token exchange) module in your project, with token caching baked in |
| `jpm-merchant-integrations` | [`skills/jpm-merchant-integrations/`](skills/jpm-merchant-integrations/SKILL.md) | Walks you through one API integration at a time — Checkout, Online Payments, Tokenization, 3-D Secure, Account Updater, Reporting, or Consumer Profile Management — and helps you expand by adding new APIs over time |
| `jpm-csr` | [`skills/jpm-csr/`](skills/jpm-csr/SKILL.md) | **Standalone onboarding helper** (independent of the chain above) — generates a private key and Certificate Signing Request (CSR). Provide the CSR to your J.P. Morgan Relationship Manager for client ID provisioning. Run it before onboarding if you don't yet have credentials |
| `jpm-notifications` | [`skills/jpm-notifications/`](skills/jpm-notifications/SKILL.md) | **Companion** to `jpm-merchant-integrations` — receive and verify inbound JPM webhook events (signature verification, optional mTLS, de-duplication) instead of polling. Assumes auth is already set up via `jpm-oauth` |

Each skill folder is composed of three layers:

| Layer | Path | Purpose |
| ----- | ---- | ------- |
| **SKILL.md** | `SKILL.md` | Entry point — the playbook the agent follows |
| **References** | `references/` | Per-API deep dives with flow diagrams, endpoint tables, field constraints, and sample requests |
| **Templates / Scripts** | `templates/`, `scripts/` | Helpers the skill points to during execution |

### API Coverage

| API | Reference File | What It Covers |
| --- | -------------- | -------------- |
| **Checkout** | `skills/jpm-merchant-integrations/references/checkout.md` | Drop-in UI, Hosted Payments Page, checkout sessions, capture methods, field constraints |
| **Online Payments** | `skills/jpm-merchant-integrations/references/online-payments.md` | Full payment lifecycle (auth, capture, void, refund), card / wallet / APM methods, inline 3-D Secure |
| **Tokenization** | `skills/jpm-merchant-integrations/references/tokenization.md` | Swap a card PAN for a network or Safetech token to reduce PCI scope and store tokens instead of card data |
| **3-D Secure (Standalone)** | `skills/jpm-merchant-integrations/references/3d-secure.md` | Standalone 3DS authentication (use the inline `threeDS` field in Online Payments when bundling with an auth) |
| **Account Updater** | `skills/jpm-merchant-integrations/references/account-updater.md` | Keep stored cards current as issuers reissue them — inquiry mode (sync) or card-registration mode (async, via `jpm-notifications`) |
| **Reporting** | `skills/jpm-merchant-integrations/references/reporting.md` | Configure, schedule, and download reports across the payment lifecycle — preset reports (quick integration) or custom field/filter/schedule selection, plus report configs and reporting groups |
| **Consumer Profile Management** | `skills/jpm-merchant-integrations/references/consumer-profile-management.md` | Store a consumer's payment methods, addresses, and contact details with J.P. Morgan under one profile ID, then charge returning customers by profile through Online Payments — profile lifecycle, default payment methods, and `consumerProfileNotification` events via `jpm-notifications` |

More APIs are planned for future releases.

---

## Installation

The skills are written in the open [Agent Skills](https://agentskills.io/) format and load in any compatible Agent harness. Below are the install paths:

### Skills CLI

[`npx skills`](https://www.skills.sh/) detects your Agent harness and installs into the right directory automatically:

```bash
npx skills add jpmorgan-payments/ai
```

### Claude Code

The fastest path is the Claude Code plugin manager — this repository ships as a plugin with a marketplace manifest at the root.

#### Plugin install

Inside Claude Code, run:

```text
/plugin marketplace add https://github.com/jpmorgan-payments/ai
/plugin install jpm-payments-skills@jpm-payments-skills
```

After install, run `/plugin` to confirm it's listed and `/skills` to see the five `jpm-*` skills.

To update later:

```text
/plugin update jpm-payments-skills
```

#### Manual install

If you'd rather copy the skills directly into your project, Claude Code auto-discovers any skills under `.claude/skills/`:

```bash
git clone https://github.com/jpmorgan-payments/ai /tmp/jpm-skills
mkdir -p .claude/skills
cp -r /tmp/jpm-skills/skills/jpm-* .claude/skills/
```

For a user-level install (every Claude Code project sees the skills), copy into `~/.claude/skills/` instead.

### Codex

Add this repository as a plugin marketplace, then install the plugin:

```bash
codex plugin marketplace add jpmorgan-payments/ai
codex plugin add jpm-payments-skills@jpm-payments
```

`jpm-payments` is the marketplace name declared in `.codex-plugin/marketplace.json`; `jpm-payments-skills` is the plugin inside it. Confirm with `codex plugin list`.

To update later:

```bash
codex plugin marketplace upgrade jpm-payments
codex plugin add jpm-payments-skills@jpm-payments
```

### Cursor

In Cursor's Chat or Agent window, run:

```text
/add-plugin jpm-payments-skills
```

Cursor prompts for an install scope — **User** to sync it across your account, or **Project** to limit it to the current workspace. Requires Cursor 2.5 or later, and resolves against the marketplaces you have access to: Cursor's official marketplace (curated — repositories are submitted to and reviewed by the Cursor team) plus any team marketplace your organization has added.

Installed plugins are managed from **Customize** in the sidebar, where the five `jpm-*` skills appear under **Agent Decides** and can also be invoked directly as `/jpm-…`.

If the plugin isn't available to you from a marketplace yet, use one of the following.

**Team marketplace** (Teams and Enterprise plans) — in the Cursor dashboard, go to **Plugins & MCPs → Team Marketplaces → Add Marketplace** and use **Import from Repo** with this repository's URL. Teammates can then install it as above. Turning on **Auto Refresh** under Marketplace Settings picks up new pushes automatically — it needs the Cursor GitHub App on the repository and re-indexes at most once every 10 minutes.

**Local install** — copy the Cursor plugin into Cursor's local plugin folder:

```bash
git clone https://github.com/jpmorgan-payments/ai /tmp/jpm-ai
mkdir -p ~/.cursor/plugins/local/jpm-payments-skills
cp -R /tmp/jpm-ai/providers/cursor/plugin/. ~/.cursor/plugins/local/jpm-payments-skills/
```

Restart Cursor or run **Developer: Reload Window**, then open **Customize** to confirm the five `jpm-*` skills.

> Copy the files rather than symlinking — Cursor skips symlinks in `~/.cursor/plugins/local` whose target resolves outside that folder. On Teams and Enterprise, local plugins require **Allow Local Plugin Imports** (Dashboard → Settings → Security & Identity → Marketplace and Plugins), which is off by default on Enterprise.

### GitHub Copilot

GitHub Copilot automatically discovers skills placed in `.github/skills/` at the root of your repository. No extra configuration is needed.

```bash
git clone https://github.com/jpmorgan-payments/ai /tmp/jpm-skills
mkdir -p .github/skills
cp -r /tmp/jpm-skills/skills/jpm-* .github/skills/
```

Open your project in VS Code or a JetBrains IDE with GitHub Copilot Chat enabled, then start asking questions. Copilot loads the relevant skill automatically when your prompt matches the skill's `description` field.

> **Tip:** You can invoke a skill explicitly via its slash command (for example, `/jpm-integrations-get-started`, `/jpm-oauth`, or `/jpm-merchant-integrations`) — works the same in both Claude Code and GitHub Copilot. Otherwise, any prompt that matches the skill's `description` field triggers it automatically.

---

## Usage

### Full walkthrough (recommended)

Start with the first skill — it hands off automatically through the full sequence:

```text
/jpm-integrations-get-started
```

`jpm-integrations-get-started` → `jpm-oauth` → `jpm-merchant-integrations`

### Individual skills

| Goal | Slash command |
| ---- | ------------- |
| Generate a CSR + private key for onboarding | `/jpm-csr` |
| Onboarding & `.env` setup | `/jpm-integrations-get-started` |
| Generate OAuth module | `/jpm-oauth` |
| Integrate an API (Checkout, Online Payments, Tokenization, 3-D Secure, Account Updater, Reporting, Consumer Profile Management) | `/jpm-merchant-integrations` |
| Receive & verify webhook events | `/jpm-notifications` |

> Each skill checks its own prerequisites and will tell you what to run first if anything is missing.

---

## Repo Structure

```
.
├── .claude-plugin/                   # Claude Code plugin manifest + marketplace listing
│   ├── plugin.json
│   └── marketplace.json
├── .github/
│   └── workflows/                    # daily GitHub traffic-metrics collection
├── skills/                           
│   ├── jpm-integrations-get-started/
│   ├── jpm-oauth/
│   └── jpm-merchant-integrations/
├── LICENSE
└── README.md
```

---

## Contributing to JPMC Projects

Only valid contributors are able to provide contributions to this repository.

If this is your first time contributing to JPMC codebases you will need to fill out our Contribution Licence Agreement (CLA). More information can be found at: <https://github.com/jpmorganchase/.github/blob/main/CONTRIBUTING.md>

---

## License

This project is licensed under the Apache License 2.0 — see the [LICENSE](LICENSE) file for details.
