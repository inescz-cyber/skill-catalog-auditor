# Skill Catalog Auditor

Audit an entire agent skill catalog — hundreds of `SKILL.md` files — in **one
long-context request** to [SubQ Savant](https://subq.ai), instead of reviewing
files one by one.

## The problem

Agent setups now install skills by the hundreds (our real catalog: **311 skills,
3.86 MB of SKILL.md text, ≈964k tokens** — see `examples/real-catalog-aggregate.json`).
Every external skill should be statically reviewed before install: functional
overlap with what's already installed, hidden instructions, dangerous scripts,
missing scope safeguards, license fit. Per-file review and retrieval miss the
findings that only exist *between* files:

- two skills that do the same job, so the agent cannot choose;
- two skills giving contradictory orders for the same situation
  (e.g. "never deploy on Fridays" vs "Fridays are the best day to ship");
- a benign-looking skill whose instructions only become dangerous combined
  with another skill's permissions;
- approval/scope safeguards present in one skill but absent in its twin.

## How Savant is used (the long-context core)

`auditor.py` packs the **whole catalog into a single Savant request**
(`subq-savant-latest` via the SubQ API) with an audit rubric: duplicates,
contradictions, hidden instructions, scope safeguards, frontmatter/license
gaps — every claim cited to a skill dir, CONFIRMED (quoted) separated from
SUSPECTED (inferred). No chunking, no retrieval: cross-file reasoning is the
entire point, and it needs the catalog resident in one context.

A local static layer runs first (stdlib only, read-only, never executes skill
code): frontmatter checks, duplicate names, red-flag patterns
(`curl | bash`, credential paths, ignore-instructions phrasing, exfiltration
verbs, stealth/bypass tooling, destructive commands). Static flags are noisy
by design — a security skill *mentioning* `.env` is not a skill *reading* it —
which is exactly what the Savant pass adjudicates with full context.

## Usage

```bash
# Dry run: static stats + packed prompt, no network
python3 auditor.py sample
python3 auditor.py path/to/your/skills --out audit-output

# One long-context Savant request over the whole catalog
export SUBQ_API_KEY  # set from your SubQ account first
python3 auditor.py path/to/your/skills --call-savant
```

Output: `stats.json`, `prompt.txt` (the exact single request), and with
`--call-savant`, `savant-audit.md`.

## Sample

`sample/` contains three synthetic skills with planted findings: a deploy
duplicate pair with contradictory approval/Friday rules and a `curl | bash`
installer, plus a helper carrying a hidden ignore-instructions + credential
exfiltration note. `examples/sample-run/` is the dry-run output;
`examples/expected-findings.md` lists what the audit must catch.

## Safety

- Read-only: skill code is never executed, installed, or modified.
- The API key comes from the environment only; nothing is logged or stored.
- Third-party skill text is sent only to the SubQ API when you explicitly pass
  `--call-savant`; the dry run is fully offline.
- This repo ships only synthetic samples and aggregate counts — no third-party
  skill text.

## License

MIT. Original code written for the SubQ Contextmaxxing Competition.
