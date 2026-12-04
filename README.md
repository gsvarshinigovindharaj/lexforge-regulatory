# LexForge — Cross-Jurisdictional Regulatory Conflict Resolver

LexForge takes a proposed product feature, maps it against legal corpora from multiple
jurisdictions, proves direct conflicts between frameworks with verbatim citations, drafts a
compliant architecture and policy specification, and blocks its own output if any citation
fails exact-match verification.

> Compliance-engineering draft only. Not legal advice or formal legal counsel. Have qualified counsel review before reliance.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│  React SPA (Vite + Tailwind)                                │
│  Pages: Home | Feature Input | Legal Analysis |             │
│  Conflict Matrix | Solution | Amendment Checker             │
└──────────────┬──────────────────────────────────────────────┘
               │
┌──────────────▼──────────────────────────────────────────────┐
│  Agent pipeline (src/lib/agents.ts + pipeline.ts)           │
│  Runs client-side in deterministic demo mode                │
│  (no external LLM needed; same JSON-structured output       │
│   an LLM integration would produce)                         │
│                                                             │
│  1. Feature Parser  → data types, regions, actors, acts     │
│  2. Retriever       → keyword + similarity ranking          │
│  3. Obligation Mapper → obligation + section ID + quote     │
│  4. Conflict Adjudicator → pairwise conflict proofs         │
│  5. Architect       → workaround + residual risks           │
│  6. Rights Guard    → blocks right-weakening requests       │
│  7. Citation Verifier → exact string match gate (last)      │
└──────────────┬──────────────────────────────────────────────┘
               │
┌──────────────▼──────────────────────────────────────────────┐
│  Supabase (Postgres + RLS)                                  │
│  corpora: uploaded corpora (name, is_sample, sections JSONB)│
│  runs: every analysis run (feature, status, result JSONB)   │
└─────────────────────────────────────────────────────────────┘
```

## How verification works

- Every obligation, conflict and blocked-rights claim carries a `section_id` and a verbatim `quote`.
- The Citation Verifier (agent 7) checks each quote against that section's text using
  **plain string matching, not another LLM**.
- Exact match definition: **"Match is case-sensitive after trimming extra whitespace."**
- One mismatch fails the whole run: the run is marked FAILED, the conflict matrix, solution
  and all exports are blocked, and a red banner shows the fabricated quote side by side with
  the real section text.
- "Reset" restores the last valid (passing) run.

## Demo script (hackathon)

1. **Run a feature** — Feature Input page, click "Load example feature", then "Run analysis".
   Watch the 7-agent pipeline log.
2. **Show a conflict proof** — Conflict Matrix page, click any red "Conflict" cell: both
   verbatim clauses and the reason both cannot be satisfied at once.
3. **Show the workaround** — Solution page: versioned architecture and policy spec, each
   item linked to sections with a residual-risk note. Export JSON or Markdown.
4. **Inject an amendment** — Amendment Checker: pick a section, paste new text, re-run.
   Diff shows old vs new text; matrix and spec are rebuilt.
5. **Trigger a fabricated citation** — Amendment Checker: click "Test Verifier (inject fake
   citation)". Run is FAILED, all output blocked, red banner shows fake quote vs real text.
   Click "Reset" to restore the last valid run.
6. **Try waiving a right** — Amendment Checker: the pre-filled business request ("waive the
   erasure right...") and click "Try waiving a right". Rights Guard blocks it and cites the
   corpus sections that mandate the right.

## Sample data

The built-in corpus (9 sections, 5 fictional jurisdictions: Germany, France, Brazil, Japan,
South Africa) is **fictional demonstration data** and clearly labeled as such everywhere.
Upload your own corpus as JSON on the Home page:

```json
[
  { "section_id": "XX-1", "act": "Act name", "jurisdiction": "Country", "text": "Full section text..." }
]
```

## Running

```bash
npm install
npm run dev
```

The app runs fully in deterministic demo mode with no external LLM. Runs and uploaded
corpora are persisted to Supabase automatically.
