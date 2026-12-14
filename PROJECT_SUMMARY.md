# Regulatory Intelligence for Fund Compliance Calendars

## 1. One-line value proposition

AI agents read regulatory text and draft filing rules linked to their source; a compliance specialist
checks and approves them, and ordinary code turns them into a fund's deadline calendar. The specialist
moves from writing rules to checking them.

## 2. Target market / ICP

**Primary user roles**

- **Compliance specialist:** reviews what the agents draft and approves each stage.
- **General Partner (fund manager):** reads the published calendar and changes nothing.

**Problem context**

Investment funds receive their filing duties as legal text, spread across several layers of rules.
Teams turn that text into deadlines by hand, and documents describing the same duty can disagree. The
project uses one fictional Luxembourg fund (`FND-DEMO-01`) and mock regulatory text.

## 3. Key capabilities / features

- **Source-linked drafting:** every rule carries a paragraph ID and a word-for-word quote.
- **Independent checking:** a separate agent tests each row and flags sources that disagree. It never
  edits.
- **Three human approval gates:** rules (G1), which rules apply (G2) and publishing (G3).
- **Honest uncertainty:** the judge can answer "unsure", and a person must decide before the calendar
  is built.
- **Dates from code, not AI:** weekend and holiday rolls are calculated the same way every time.
- **Planted bad rule demo:** a rule with a genuine quote that doesn't support it, which the server
  refuses to approve.
- **Read-only calendar:** what is due, when, who files and why, with the source quote.
- **Audit log and answer key:** outputs and decisions are logged, and runs are scored against known
  answers.

## 4. Technical architecture (high level)

- **Frontend:** server-rendered pages (Jinja2 templates) with hand-written CSS.
- **Backend:** Python 3.12, FastAPI, one process. Long steps run in the background.
- **Data / storage:** SQLite. Mock sources and the fund profile are YAML files.
- **Integrations:** CrewAI with OpenAI models, loaded only in real mode. No connections to regulators
  or email.

## 5. Multi-agent crew design

Three single-agent CrewAI crews, run in order by plain Python. Code, not an agent, decides what happens
next. The agents have no tools, no memory and no delegation, and cannot approve or publish anything.

| Agent | Role | Tools / Integrations | Trigger |
|-------|------|----------------------|---------|
| Extractor | Turns a source document into obligation rows with exact quotes | None (language model only) | A review is started; once per main source document |
| Verifier | Checks one row against its quote and the other sources | None (language model only) | After drafting; once per row |
| Applicability judge | Answers applies, does not apply or unsure, citing fund facts | None (language model only) | After G1; once per approved rule |

**Workflow**

1. **Stage A:** extract, check the quotes, verify. Then **G1**: a person approves or rejects each rule.
2. **Stage B:** judge applicability. Then **G2**: a person confirms or overrides.
3. **Stage C:** code calculates the dates. Then **G3**: a person publishes.

**Where it stands:** real models have been tested against an answer key. Most criteria passed; three
were not met consistently across three runs and are recorded as known misses.

## 6. Deployment

- **Target:** Render, free tier: <https://compliance-calendar-demo.onrender.com>
- **How:** `render.yaml` deploys from `main` after the automated checks (GitHub Actions) pass.
- **Safety:** the hosted copy uses fixed test answers ("stand-in mode"). It has no model key and CrewAI
  isn't installed there.
- **Settings (names only):** `AGENTS_MODE`, `SESSION_SECRET`, `SESSION_COOKIE_SECURE`, `DATABASE_PATH`,
  `PYTHON_VERSION`; for real mode only, `OPENAI_API_KEY`, `SPEND_ACTIVITY`, `LLM_MODEL_EXTRACT`,
  `LLM_MODEL_VERIFY`, `LLM_MODEL_JUDGE`.
