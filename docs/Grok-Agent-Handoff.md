# Grok Agent Handoff — AI & Data Governance Knowledge Base (Product Compliance Workbench)

Prepared 2026-12-20 for a Grok bot agent to continue refining and building the demo at
https://kenkenlee.zo.space/ai-governance-kb-v3 (same code also serves `/ai-governance-kb-v2`).

---

## 1. What this system is

A bilingual (繁體中文 default / English) client-side web app for **product compliance
gap analysis**, built as a demo of the 丙部4 "product compliance intake" module of the
HKPC × iProA **AI & Data Governance Knowledge Base** project (TSF application).

Flow: the user supplies a product specification (paste text / import .txt·.md·.json, or
fill a structured scenario form) → a deterministic **rule engine** detects which AI/hardware
functional modules the product contains → it matches a curated catalogue of regulatory
requirements per target market → outputs per-requirement detail (clause basis, internal
checklist reference, trigger reason, risk-if-ignored, evidence, remediation), a remediation
library with templates/OSS tools, a 30/60/90-day roadmap with clickable reference links,
and a consolidated printable report (browser "Save as PDF" preserves hyperlinks).

**Positioning (must be preserved in any derivative):** demo only, rule-engine output is a
compliance-planning reference, **not legal advice**; every screen carries the HKPC × iProA
disclaimer and a linked full-disclaimer modal. The LLM does not decide applicability —
the rule engine does; an LLM may only explain/summarise in future versions.

## 2. Live URLs and source of truth

| Route | Status | Notes |
|---|---|---|
| https://kenkenlee.zo.space/ai-governance-kb | public | v1: 3 preset scenarios, 29-req catalogue, 12-template library (older generation, keep untouched) |
| https://kenkenlee.zo.space/ai-governance-kb-v2 | public | same full app as v3 (v2 badge) |
| https://kenkenlee.zo.space/ai-governance-kb-v3 | public | canonical current version (v3 badge) |

- **Canonical source (single TSX file, ~196 KB, deploy-ready):**
  `TSF AI Governance-Proposal 20260908/TSF-20261122/ai-governance-kb-v3-source-20261220-1303.tsx`
  in Ken's Zo workspace (a matching copy named `...-v2-source-...` serves v2 — same app, header badge/title says v2).
- Related design doc: `TSF AI Governance-Proposal 20260908/TSF-20261122/AI and Data Governance Knowledgebase Specification - Product Compliance Intake 20261217-2159.md`.

## 3. Tech stack and how to run it outside Zo

- One React component (`export default function KBv2()`) in one `.tsx` file.
  The only import is `import { useEffect, useState, type ReactNode } from "react"`.
  Styling = inline style objects + one embedded `<style>` block (print CSS). No router, no backend, no state library.
- To run/iterate in your own sandbox (Vite):
  1. `npm create vite@latest kb -- --template react-ts`
  2. replace `src/App.tsx` with the source file's content (it already default-exports the app)
  3. `npm i && npm run dev` — everything runs client-side; no API keys needed.
- Any change must keep the file self-contained (no new imports beyond `react`).

## 4. Architecture: the four data libraries + engine

All data is inline constants. Counts are part of the app's identity — footer reads
「要求目錄 42 項 · 模組探針 24 個 · 整改資源 20 項」.

### 4.1 `MODULES: Mod[]` — 26 module probes
`interface Mod { id: string; c: Cat; tz: string; te: string; k: string[]; g: string[]; dz: string; de: string }`
- `id`: CAM, MIC, SPD, ASR, TTS, LLM, 3PA, FR, EMO, EYE, DSP, IMU, GPS, BIO, BAT, RAD, CLD, APP, STO, PROF, TRN, AON, SHR, STR, TOY, PAY
- `c`: category `"hw" | "sw" | "ai" | "conn" | "data"`
- `k`: lowercase keywords (zh + en) matched against the lowercased spec text (`kwCount` counts occurrences)
- `g`: data tags (e.g. `image`, `video`, `audio`, `biometric`, `location`, `transaction`) used by requirement triggers
- Note: footer text says 「模組探針 24 個」 while MODULES now holds 26 — known cosmetic mismatch; either update the footer string or reconcile deliberately.

### 4.2 `CATALOGUE: Req[]` — 42 requirements
`interface Req { id: string; r: Region; ty: "statutory" | "standard" | "advice"; b: 1 | 2 | 3; cs?: 1; tm?: Region[]; tu?: UserG; md?: string[]; tg?: string[]; tz; te; wz; we; rz; re; rm: string[]; ez; ee; sc: string }`
- `id` = `KB-<REGION>-<nn>`; regions `Region = "EU" | "US" | "UK" | "HK" | "CN" | "GL"`
- `b` base severity 1–3; `cs: 1` = children escalate +1 (cap 3)
- `tm` market gate (omit = all markets), `tu: "children"` user gate (omit = all users)
- `md` required module ids, `tg` required data tags (omit = always applies once market/user gates pass)
- `tz/te` title, `wz/we` why-it-matters, `rz/re` risk-if-ignored, `rm` remediation ids into REMED, `ez/ee` evidence, `sc` clause/legal source string
- Coverage: EU AI Act, GDPR, GPSR, RED DA, Machinery/Toys (EN 71), US COPPA/FTC/UL 4200/FCC, UK AADC, HK PDPO, CN PIPL/生成式AI辦法/CCC/GB 6675, plus GL best practice.

### 4.3 `REMED: Rem[]` (20) + `RDEEP: Record<string, RDeep>` (20)
`interface Rem { id: string; k: "tpl" | "tool" | "proc"; tz; te; dz; de; f: "S" | "M" | "L" }`
`interface RDeep { pz; pe; st: string[]; ste: string[]; sp; spe; tp: [label, url][]; os: [name, what, url][] }`
- RDEEP is the actionable layer: purpose, numbered action plan, deliverable spec, template links (`tp`) and OSS tool links (`os`, e.g. garak, PyRIT, microsoft Presidio, model-card-toolkit, cookieconsent).

### 4.4 `DEEP: Record<string, Deep>` (42) — per-requirement deep dive
`type Deep = { x; xe; a: string[]; ae: string[]; rf: [label, url][] }` — 📖 explanation, ✅ recommended actions, 🔗 official references (EUR-Lex, eCFR, FTC, ICO, PCPD, CAC…). Rendered inside each requirement card's collapsible 深一度詳情 drawer, before the 🧰 RDEEP blocks.

### 4.5 Supporting data
- `CHK: Record<string, {z; e}>` (42) — internal checklist reference per requirement (e.g. 「內部檢查表 §AI-2」).
- `FNS` (25) — scenario-form function chips; each chip's spec sentence carries the probe keywords, so chips and free text feed the same engine.
- `PTYPES` (6) — scenario presets (wear/toy/home/bot/saas/iot) that **prefill** the form only.
- `SAMPLES` (2) — built-in paste samples: LumiLens X1 AI smart glasses, CuddyPal AI teddy bear.

### 4.6 `analyzeSpec(spec, markets, users)` — the whole engine
1. Lowercase the spec; for each module count keyword hits (`hits` shown as `keyword×n`).
2. Detected module ids + their union of data tags.
3. For each requirement: skip if `tm` set and no overlap with chosen markets; skip if `tu==="children"` and children not chosen; compute `comps` (detected modules ∩ `md`) and `tg` hits; skip if `md` set but empty, or `tg` set but empty.
4. Severity = min(3, `b` + (children && `cs` ? 1 : 0)). Trigger reason string built from region + user + modules + data tags.
5. Sort by severity desc, then region order, then id. Group `byMod`. Roadmap = remediations of sev-3 → day 30, sev-2 → 60, sev-1 → 90 (+R16 certification when any hw module detected).
6. Stats: modules, requirements, high/med/low, distinct remediations, items needing professional advice (`ty==="advice"`).

## 5. UI structure

- Header: HKPC + iProA logos side by side (assets `/images/logo-hkpc.png`, `/images/logo-ipra.png`), version badge (v3), 中文/EN toggle, red ribbon disclaimer.
- Intake `section.noprint`: mode chips 「貼上／匯入完整規格」 / 「情境示範（一般產品類型）」 + file-import chip; sample cards; market checkboxes EU/US/UK/HK/CN; user radio 一般消費者/兒童 (leave blank = auto-detect in spec mode).
- Scenario mode: numbered fieldsets 01 產品基本資料 (name + type) / 02 目標市場 / 03 目標用戶 / 04 AI功能及模組 (FNS chips) → ⚡ 執行合規分析 composes the spec text and runs the same engine; report title honours the typed name.
- Tabs: 總覽 (stats + heatmap 模組×風險 + top risks + advice panel) · 模組分解 (cards → click opens in-panel detail listing each applicable req with clause/checklist/evidence + 查看要求→ jump that auto-opens the card in the req tab via `#req-<KBID>` + focus effect) · 合規要求清單 (expandable cards, one per matched requirement: severity/type chips, clause + CHK line, trigger reason, risk, remediation chips → jump, evidence, source, and the 深一度詳情 drawer) · 整改建議 (expandable RDEEP drawers + 對應要求 back-links) · 30/60/90天路線圖 (each item renders 🔗參考連結 via `roadLinks()`) · 分析報告 (consolidated report).
- Report: auto title, meta line (markets/users/date), S1 module table, S2 all requirements grouped by region with clause+checklist+trigger+risk+evidence+source, S3 remediation action plans (30/60/90 groups), footer disclaimer line. Buttons: 🖨 列印／儲存 PDF and, to its right, ⬇ 儲存 PDF（含可點擊連結） which sets `pdfLinks` → renders per-item clickable URL blocks (from RDEEP tp/os, deduped) → auto-calls `window.print()`; link rows auto-hide ~1.6 s after the dialog closes.
- Export chips: 匯出 JSON 報告 / 匯出 CSV 清單.
- Footer (page + report): HKPC × iProA line, catalogue counts, and 「詳細免責聲明 / Full disclaimer」 button → bilingual modal (3 paragraphs: provider/demo purpose, rule-engine/no-legal-advice, review-before-launch + no-liability).
- Bilingual: every string lives in the `T = { zh: {...}, en: {...} }` dictionary; default zh. When adding UI text you MUST add both keys.
- Theme (do not redesign away): bg #f5f8fd, ink #3a4556, accent gradient `linear-gradient(135deg,#31adee,#9cc7f3)`, link/label blue #1479b8, greys #a6a6a6/#737373/#b2b2b2, card border #dbe4ee, red #b5442f (statutory/high), amber #b7791f (standard/medium), purple for advice; cards `borderRadius 14`.

## 6. Verified test matrix (regression baselines)

| Input | Expected |
|---|---|
| CuddyPal teddy sample → run | 16 modules / 41 reqs / 18 high / 16 med / 7 low / 20 remediations / 8 advice |
| LumiLens X1 glasses sample | 15 modules / 35 reqs / 3 high |
| Scenario presets | wear 15/32/1 · toy 15/41/18 · home 9/30/0 · bot 14/31/0 · saas 6/25/0 · iot 9/22/0 |
| Roadmap tab (teddy) | 29 🔗 link rows |
| Print PDF (plain) | ~13 pp, no UI chrome |
| Save-PDF-with-links | ~19 pp, 61 link rows, ~242 clickable URI annotations |
| Deep drawer | 📖 + ✅ + 🔗 then 🧰 R## blocks with 目的/行動方案/交付規格/範本/OSS |
| Disclaimer | footer link opens modal on both zh/en |

## 7. Deployment rules on Zo (only relevant when the result returns to zo.space)

1. Route files live at `/__substrate/space/routes/pages/ai-governance-kb-v3.tsx` (and `-v2.tsx`). The served bundle is **prebuilt** — after any source edit run the space restart, or the old bundle keeps serving. A TS syntax error aborts the rebuild silently.
2. **Never** use the zo.space `edit_space_route` tool for code edits on these routes — its store copy can be stale and silently clobbers the file (this happened twice; recovery = re-deploy from the canonical source copy + restart). Use it only for visibility flips (`public`).
3. Deploy procedure: write the full new TSX to the v3 route file → typecheck (`cd /__substrate/space && bunx tsc --noEmit -p tsconfig.json`) → restart the space server → verify in browser (badge + preset counts + drawer + roadmap rows).
4. Quick integrity greps on the source: `loadScenario` ×2, `t.deepX` ×1, `repS4` ×2, `badge: "v3"` (v3 file only), `[data-zo-built-on-badge]` CSS present (hides the platform badge at Ken's request).
5. Do not modify `/ai-governance-kb` (v1) or other routes.

## 8. Known issues / backlog for your iteration

1. Footer count text 「模組探針 24 個」 vs 26 MODULES entries — reconcile.
2. `SAMPLES` spec texts are static; consider letting the user edit them before running.
3. Extend `CATALOGUE` (e.g. more CN/HK items, EU Data Act, Cyber Resilience Act) and `RDEEP` templates; keep ids stable — roadmap links and drawer jumps parse `R\d+` / `KB-` ids.
4. Possible: XLSX export, per-requirement progress tracking, saving analyses to a backend, an admin page to edit the catalogue (would need a Zo API route + storage — out of scope for the pure-frontend file).
5. Keep everything deterministic; if you add LLM assistance, it must only explain, never decide applicability (spec requirement).

## 9. What to deliver back

A single complete `.tsx` file (full replacement, same structure and single `react` import), plus: a change list, updated verified counts for the matrix above, and any new i18n keys (both languages). Ken will paste the file into his Zo workspace (or hand it to his Zo agent) for deployment to the v3 route; it will be verified against the matrix in §6 before publishing.
