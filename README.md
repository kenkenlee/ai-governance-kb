# AI & Data Governance Knowledgebase — Product Compliance Demo

HKPC × iProA demo system: a product inputs its AI/IoT specifications, a rule engine
matches them against a 42-entry compliance catalogue (EU / US / UK / Hong Kong /
Mainland China / Global) and produces module-level risk analysis, applicable
requirements, remediation plans, a 30/60/90-day roadmap and a consolidated
printable report. **Demo only — not legal advice.**

Built as zo.space page routes (React + Tailwind, single self-contained `.tsx` per
route). No backend; all data is embedded in the route source.

## Live demos

| Version | URL | Scope |
|---|---|---|
| v1 | https://kenkenlee.zo.space/ai-governance-kb | 產品合規清單產生器 — product-type scenario form, 29-entry catalogue, 3 preset scenarios, gap analysis vs 12 templates, JSON/CSV export |
| v2 | https://kenkenlee.zo.space/ai-governance-kb-v2 | Deep analysis: paste/import full product spec → up to 24 functional modules detected, 42-entry catalogue, per-requirement deep-dive drawers, 20-item remediation library, bilingual |
| v3 | https://kenkenlee.zo.space/ai-governance-kb-v3 | Same as v2 plus: scenario-form intake (6 preset product types), module→requirement→remediation 3-level drill-down, roadmap reference links, consolidated report with Save-PDF-with-links |

All three routes are bilingual (中文/EN, default Chinese).

## Repository layout

```
routes/
  ai-governance-kb-v1.tsx   # v1 scenario-list demo (canonical live source)
  ai-governance-kb-v2.tsx   # v2 deep-analysis demo (canonical live source)
  ai-governance-kb-v3.tsx   # v3 interactive drill-down demo (canonical live source)
docs/
  knowledgebase-specification.md  # design doc: intake → rule engine → catalogue → remediation
  Grok-Agent-Handoff.md           # self-contained brief for an external AI agent to continue development
assets/
  logo-hkpc.png  logo-ipra.png    # header logos (serve as /images/... on zo.space)
```

## Deploying to a zo.space

1. Create page routes `/ai-governance-kb-v2` and `/ai-governance-kb-v3` with the
   contents of the matching `routes/*.tsx` file (v1 deploys at `/` or any path).
2. Upload `assets/logo-hkpc.png` and `assets/logo-ipra.png` as space assets at
   `/images/logo-hkpc.png` and `/images/logo-ipra.png`.
3. Bilingual UI, print/PDF export and all data ship inside the route file — no
   other assets or packages are needed.

The full verification matrix, data model and editing invariants are in
`docs/Grok-Agent-Handoff.md`.

## Disclaimer

This demo system is provided by 香港生產力促進局（HKPC）× 互聯網專業人員協會（iProA）
for demonstration and capacity-building purposes only. Output is automated,
reference-level information and does not constitute legal or regulatory advice.
