# MKT-agentespro

A plug-and-play Hermes marketing team system for agentesPRO.

**What it does:** installs one orchestrator skill plus reusable marketing-team profiles for brand strategy, content, SEO, social growth, growth funnels, analytics, marketing ops, and responsible publishing.

Default source of truth: **Hermes Kanban/lightweight task board + website/social/analytics evidence + human approval gates**.

## Quickstart: simplest install

Paste this URL into another Hermes agent and say: `install this marketing team`.

```txt
https://larvuz2.github.io/skills/mkt-agentespro.md
```

The public reader tells the target agent to install the full tarball package, because the complete MKT team needs scripts, templates, references, and generated profiles.

If installing from terminal:

```bash
set -euo pipefail
curl -fL https://larvuz2.github.io/skills/mkt-agentespro-skill.tar.gz -o /tmp/mkt-agentespro-skill.tar.gz
rm -rf /tmp/mkt-agentespro
mkdir -p /tmp/mkt-agentespro
tar -xzf /tmp/mkt-agentespro-skill.tar.gz -C /tmp/mkt-agentespro
python3 /tmp/mkt-agentespro/mkt-agentespro/scripts/install_mkt_agentespro.py --target-profile default --create-team-profiles
```

Then reload skills or start a new Hermes session and ask:

```txt
Use mkt-agentespro. Build a 2-week content and SEO plan for agentesPRO focused on Proposal + Quote Factory.
```

## Local install

```bash
python3 skills/mkt-agentespro/scripts/install_mkt_agentespro.py --target-profile default --create-team-profiles
```

Dry run:

```bash
python3 skills/mkt-agentespro/scripts/install_mkt_agentespro.py --dry-run --create-team-profiles
```

## Verify install

```bash
tmpdir="$(mktemp -d)"
python3 skills/mkt-agentespro/scripts/install_mkt_agentespro.py --install-root "$tmpdir" --source skills/mkt-agentespro
test -f "$tmpdir/skills/marketing/mkt-agentespro/SKILL.md"
```

## Core team

- **MKT-agentespro / CMO-agentespro** — orchestrator / executive marketing lead
- **Brand-agentespro** — positioning and voice
- **Content-agentespro** — posts, articles, scripts, newsletters, case studies
- **SEO-agentespro** — keywords, page briefs, metadata, internal links
- **Social-agentespro** — channel growth and distribution
- **Growth-agentespro** — funnels, lead magnets, conversion experiments
- **Analytics-agentespro** — reporting, KPIs, UTMs, insights
- **Ops-agentespro** — approval workflow, calendar, asset library

## Human approval boundaries

Agents must not publish, send outbound messages, spend ad budget, use client names/logos, or invent metrics without explicit approval.
