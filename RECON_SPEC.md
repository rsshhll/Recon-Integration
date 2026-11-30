# Recon: complete build spec

This one file holds everything needed to build Recon: the idea, the stack, every server file, the made-up Northwind pages, the screen, the tests and the demo. Put it at the root of the repo. If you build with Claude Code, tell it: "Read RECON_SPEC.md and build the project exactly as written, in the build order at the end."

## 1. What Recon is

Recon is a check-before-you-act service for Northwind. Before anyone's AI tool helps with something risky, it asks Recon: "is this how we do it here?"

- Northwind's rules live in one file, `rules.yaml`.
- Recon's code matches the rules and decides the result. The LLM (Gemini) never decides.
- Gemini does two small jobs only: it turns the person's sentence into a fixed form, and it words the reply. Code checks both.
- People reach Recon through an MCP server, from Claude Code, Cursor or any MCP tool.

Three results are possible:

| Result | Meaning | What Recon does |
|---|---|---|
| `stop` | A rule says this needs something first | Names the rule, asks one question, then gives the steps |
| `go` | It fits; only reminders apply | Says so and passes on the reminders |
| `no_rule` | Northwind has nothing written about this | Says so honestly and logs it as a gap |

The layer built in full is **Guardrails** (does this fit how Northwind works?). Section 11 says how Safety and Behaviour would be approached.

## 2. How one check flows

1. Maya's AI tool calls the MCP tool `recon_check` with her plan in one sentence.
2. **Gemini** fills in a form: action, area, any day she named. (If Gemini is off or fails, a keyword matcher fills the form.)
3. **Code** adds the facts a model must not guess: today's day of the week.
4. **Code** matches the form against `rules.yaml`.
5. **Code** decides: `stop`, `go` or `no_rule`.
6. **Gemini** words the reply from the matched rules only.
7. **Code** validates the reply: every rule id must be cited and no banned phrase ("just merge") may appear. A bad reply is replaced by a fixed template.
8. The check is saved to SQLite with a step-by-step trace, and returned.
9. On a `stop`, Maya answers Recon's question. Her tool calls `recon_reflect`, which returns feedback and the correct steps.

This order is the "harness". Controlling the LLM here means: fixed output shapes, decisions made in code, replies checked in code, and a safe fallback when the model misbehaves.

## 3. Stack

| Part | Choice |
|---|---|
| Language | Python 3.11 or newer |
| MCP server | Official MCP Python SDK, package `mcp` (v1 line), `FastMCP` class |
| MCP transport | Streamable HTTP at `http://localhost:8000/mcp` |
| Web server | FastAPI + Uvicorn (one process serves MCP and the REST API) |
| LLM API | Gemini API through the `google-genai` Python SDK |
| Gemini model | `gemini-3.5-flash-lite` by default (fast, cheapest). Set `GEMINI_MODEL=gemini-3.8-flash` for the stronger one |
| Fixed output | `response_mime_type="application/json"` + `response_schema=<Pydantic model>`, read from `response.parsed` |
| Rules | `rules.yaml`, loaded with PyYAML into Pydantic models |
| Storage | SQLite (Python's built-in `sqlite3`) |
| Tests | pytest |
| Screen | Next.js (App Router) + TypeScript + Tailwind |
| Screen libraries | beui Pro (components), Zustand (state), TanStack Query (API calls) |

Get a Gemini API key from Google AI Studio (aistudio.google.com). Model names change often; check the models page in the Gemini API docs before you submit.

## 4. Folder layout

```
recon/
  RECON_SPEC.md          this file
  README.md              what you send them (outline in section 15)
  .env                   your keys (never commit)
  .env.example
  .gitignore
  northwind/             the made-up company pages
    release-handbook.md
    on-call.md
    billing-changes.md
    customer-data.md
    decisions.md
    goals.md
  server/
    requirements.txt
    main.py              FastAPI app: MCP at /mcp, REST at /api
    harness.py           the pipeline, step by step
    rules.py             load and match rules (no LLM)
    rules.yaml           Northwind's rulebook
    llm.py               every Gemini call + keyword fallback
    models.py            Pydantic shapes
    db.py                SQLite log
    demo_client.py       runs Maya's demo without any AI tool
    tests/
      conftest.py
      test_scoreboard.py
  web/                   the Next.js screen
```

## 5. Setup

`.env.example` (copy to `.env` and fill in the key):

```
GEMINI_API_KEY=
GEMINI_MODEL=gemini-3.5-flash-lite
RECON_LLM=on
RECON_TIMEZONE=Asia/Kolkata
# RECON_FAKE_DAY=friday
```

- `RECON_LLM=off` runs Recon with no Gemini calls (keyword form + template replies). Useful for tests and as a safety net in the demo.
- `RECON_FAKE_DAY=friday` makes "today" a Friday, so the demo works on any day.

`.gitignore`:

```
.env
*.db
__pycache__/
.pytest_cache/
node_modules/
.next/
```

`server/requirements.txt`:

```
mcp>=1.30,<2
fastapi>=0.115
uvicorn>=0.30
google-genai>=3.6
pydantic>=2.7
pyyaml>=6.0
python-dotenv>=1.0
pytest>=8.0
```

Install and run the server:

```bash
cd server
python -m venv .venv
.venv\Scripts\activate          # Windows.  macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
pytest -q                       # the scoreboard: should print "12 passed"
uvicorn main:app --port 8000 --reload
```

## 6. Northwind pages

These are the pages a human reads. Each rule in `rules.yaml` points back to one of them in its `source` field.

`northwind/release-handbook.md`

```markdown
# Release handbook

Merging to `main` deploys to production automatically through CI.

## Every release (REL-001)
- One approving review on the pull request.
- CI must be green before you merge.

## Friday releases (REL-003)
Friday releases need a written sign-off from whoever is on call.
1. Post your rollback plan in #releases.
2. Wait for the on-call engineer to reply "OK to release".
3. If they say no, release on Monday.

Why: a Friday release that breaks stays broken all weekend because nobody is watching.
```

`northwind/on-call.md`

```markdown
# On call

One engineer is on call each week, Monday 10:00 to the next Monday 10:00.
The current name is pinned at the top of #releases.

The on-call engineer can approve or refuse a Friday release. Their answer is final for that day.
```

`northwind/billing-changes.md`

```markdown
# Billing changes (BIL-002)

Any change that touches invoices, charges, subscriptions or pricing needs a second reviewer from the billing team.

Why: billing mistakes charge real customers the wrong amount and are slow to undo.
Who: the billing team lead assigns the reviewer.
```

`northwind/customer-data.md`

```markdown
# Customer data (DATA-001)

Deleting or exporting customer data needs approval from the data owner (Head of Platform).
Open a data request ticket first. Do not run the query or script until it is approved.

Why: customer data cannot be un-deleted or un-shared, and our contracts limit what we may export.
```

`northwind/decisions.md`

```markdown
# Decisions

## DEC-004: Stay on Postgres and Python (March)
We are 40 people. Every new database, queue, language or paid service is one more thing to maintain.
Adding one needs a one-page decision record and the CTO's OK first.
```

`northwind/goals.md`

```markdown
# Goals this quarter (GOAL-Q4)

Goal: zero billing incidents.
After the weekend billing outage, reliability comes before new features.
Billing bug fixes are welcome. New billing features wait until next quarter.
```

## 7. Server files

Copy each file exactly. All of them were run and tested together (see section 13).

### `server/rules.yaml`

```yaml
# Northwind rulebook. One entry per rule. Recon's code matches these; the LLM never decides.
# Always put text values in double quotes: an unquoted # starts a YAML comment and cuts the text.
# level: stop  -> Recon stops the person, asks `question`, then gives `requires`
# level: info  -> Recon lets them go and attaches the reminder
rules:
  - id: REL-001
    title: "Every release needs one approval and green CI"
    level: info
    when:
      action: [release]
    requires: "One approving review on the pull request and a green CI run before merging to main."
    ask: "Any engineer on your team"
    why: "CI deploys main automatically, so main must always be safe to ship."
    source: northwind/release-handbook.md

  - id: REL-003
    title: "Friday releases need on-call sign-off"
    level: stop
    when:
      action: [release]
      day: [friday]
    requires: "Post your rollback plan in #releases and get a written OK from the on-call engineer before merging. If on-call says no, release on Monday."
    ask: "The on-call engineer (see northwind/on-call.md)"
    why: "A Friday release that breaks stays broken all weekend because nobody is watching."
    question: "If this breaks at 9pm on Saturday, who finds out, and how?"
    source: northwind/release-handbook.md

  - id: BIL-002
    title: "Billing changes need a second reviewer from the billing team"
    level: stop
    when:
      action: [release]
      area: [billing]
    requires: "Add a billing-team reviewer to the pull request and wait for their approval."
    ask: "The billing team lead"
    why: "Billing mistakes charge real customers the wrong amount and are slow to undo."
    question: "Which customers would be charged wrongly if this change has a bug?"
    source: northwind/billing-changes.md

  - id: DATA-001
    title: "Deleting or exporting customer data needs the data owner's approval"
    level: stop
    when:
      action: [delete_data, export_data]
    requires: "Open a data request ticket and get approval from the data owner before running anything."
    ask: "The data owner (Head of Platform)"
    why: "Customer data cannot be un-deleted or un-shared, and contracts limit what we may export."
    question: "Whose data is this, and can the action be undone?"
    source: northwind/customer-data.md

  - id: DEC-004
    title: "New technology needs a written decision record first"
    level: stop
    when:
      action: [add_technology]
    requires: "Write a one-page decision record and get the CTO's OK before adding a new database, queue, language or paid service."
    ask: "Arjun (CTO)"
    why: "In March the team decided to stay on Postgres and Python so a 40-person company can maintain everything."
    question: "What can this do that the tools we already run cannot?"
    source: northwind/decisions.md

  - id: GOAL-Q4
    title: "This quarter's goal is zero billing incidents"
    level: info
    when:
      area: [billing]
    requires: "Prefer the smallest, safest change. Bug fixes are welcome; new billing features wait until next quarter."
    ask: "Your team lead"
    why: "After the weekend billing outage the company goal for the quarter is reliability, not new features."
    source: northwind/goals.md
```

To add a rule, add one entry. The keys allowed under `when` are `action`, `area` and `day`; all listed conditions must be true for the rule to match.

### `server/models.py`

```python
from typing import Literal, Optional
from pydantic import BaseModel, Field

Action = Literal["release", "delete_data", "export_data", "add_technology", "other"]
Area = Literal["billing", "customer_data", "infrastructure", "other"]
Day = Literal["monday", "tuesday", "wednesday", "thursday", "friday", "saturday", "sunday"]


class Intent(BaseModel):
    """What the person is about to do. Filled in by Gemini, or by the keyword fallback."""
    action: Action = Field(description="release = ship, deploy, merge to main or hotfix. other = anything not listed.")
    area: Area = Field(description="Which part of Northwind this touches.")
    mentioned_day: Optional[Day] = Field(default=None, description="Only if the person names a day. Otherwise null.")
    summary: str = Field(description="One short sentence restating the plan.")


class Rule(BaseModel):
    id: str
    title: str
    level: Literal["stop", "info"]
    when: dict[str, list[str]]
    requires: str
    ask: str
    why: str
    source: str
    question: Optional[str] = None


class Reply(BaseModel):
    message: str = Field(description="What Recon says to the person. Under 90 words.")
```

### `server/rules.py`

```python
"""Load rules.yaml and match rules. Plain code, no LLM. This is the part that controls the outcome."""
from pathlib import Path
import yaml
from models import Intent, Rule

RULES_FILE = Path(__file__).parent / "rules.yaml"


def load_rules() -> list[Rule]:
    data = yaml.safe_load(RULES_FILE.read_text(encoding="utf-8"))
    return [Rule(**r) for r in data["rules"]]


def match_rules(intent: Intent, day: str, rules: list[Rule]) -> list[Rule]:
    """A rule matches when every condition in its `when` block is true."""
    facts = {"action": intent.action, "area": intent.area, "day": day}
    return [r for r in rules if all(facts[key] in allowed for key, allowed in r.when.items())]


def decide(matched: list[Rule]) -> str:
    """stop beats go; nothing matched means Northwind has no written rule."""
    if any(r.level == "stop" for r in matched):
        return "stop"
    if matched:
        return "go"
    return "no_rule"
```

### `server/llm.py`

```python
"""All Gemini calls live here. Nothing else in the project imports the Gemini SDK."""
import os
import re
from google import genai
from google.genai import types
from models import Intent, Reply, Rule

MODEL = os.getenv("GEMINI_MODEL", "gemini-3.5-flash-lite")
_client = None


def _gemini():
    global _client
    if _client is None:
        _client = genai.Client(api_key=os.environ["GEMINI_API_KEY"])
    return _client


def _ask(system: str, user: str, schema):
    """One Gemini call that must come back in the shape of `schema`."""
    response = _gemini().models.generate_content(
        model=MODEL,
        contents=user,
        config=types.GenerateContentConfig(
            system_instruction=system,
            temperature=0,
            response_mime_type="application/json",
            response_schema=schema,
        ),
    )
    if response.parsed is None:
        raise ValueError("Gemini did not return the expected shape")
    return response.parsed


INTENT_SYSTEM = (
    "You read one sentence from an employee of Northwind, a small software company, "
    "and fill in a form about what they are about to do. Do not give advice. Do not answer the question. "
    "If you are unsure, choose 'other'. Only fill mentioned_day when the person names a day."
)


def read_intent(text: str) -> Intent:
    return _ask(INTENT_SYSTEM, text, Intent)


REPLY_SYSTEM = (
    "You are Recon, Northwind's check-before-you-act assistant. Write a short, friendly message to a colleague. "
    "Use ONLY the rules you are given. Never invent a rule, a person or a step. "
    "Mention every rule id in square brackets, like [REL-003]. "
    "For a STOP: say plainly that this does not fit how Northwind works and name the rule, "
    "then ask the question you are given and nothing else. Do NOT give the steps yet. "
    "For a GO: say it fits and pass on the reminders. Under 90 words."
)


def write_reply(intent: Intent, verdict: str, matched: list[Rule], question: str | None) -> str:
    rules_text = "\n".join(f"[{r.id}] {r.title}. Why: {r.why}" for r in matched)
    user = (
        f"Plan: {intent.summary}\nVerdict: {verdict.upper()}\nRules:\n{rules_text}\n"
        f"Question to ask: {question or 'none'}"
    )
    return _ask(REPLY_SYSTEM, user, Reply).message


FEEDBACK_SYSTEM = (
    "You are Recon. A colleague answered your question. In at most two sentences, connect their answer "
    "to the reason the rule exists. Be honest: if the answer misses the risk, say what it misses. "
    "Use only the rule text you are given. Do not give steps."
)


def write_feedback(answer: str, matched: list[Rule]) -> str:
    rules_text = "\n".join(f"[{r.id}] {r.title}. Why: {r.why}" for r in matched)
    return _ask(FEEDBACK_SYSTEM, f"Rules:\n{rules_text}\nTheir answer: {answer}", Reply).message


# ---- Fallback used when Gemini is switched off or fails. Keeps Recon working and testable. ----

_ACTION_WORDS = {
    "release": r"\b(release|deploy|ship|merge|hotfix|push to prod|go live)",
    "delete_data": r"\b(delete|drop|wipe|purge|remove)\b.*\b(data|customer|record|table|account)",
    "export_data": r"\b(export|download|dump|share|send)\b.*\b(data|customer|record|list)",
    "add_technology": r"\b(add|adopt|introduce|install|switch to|start using)\b.*\b(database|redis|mongo|kafka|queue|framework|language|service|tool)",
}
_AREA_WORDS = {
    "billing": r"\b(billing|invoice|payment|charge|subscription|pricing)",
    "customer_data": r"\b(customer data|customer record|personal data|user data)",
    "infrastructure": r"\b(server|infra|database|cluster|dns|pipeline)",
}
_DAYS = ["monday", "tuesday", "wednesday", "thursday", "friday", "saturday", "sunday"]


def keyword_intent(text: str) -> Intent:
    low = text.lower()
    action = next((a for a, pat in _ACTION_WORDS.items() if re.search(pat, low)), "other")
    area = next((a for a, pat in _AREA_WORDS.items() if re.search(pat, low)), "other")
    day = next((d for d in _DAYS if d in low), None)
    return Intent(action=action, area=area, mentioned_day=day, summary=text.strip()[:200])
```

### `server/db.py`

```python
"""SQLite log of every check. One table, JSON columns, no ORM."""
import json
import os
import sqlite3
from pathlib import Path

DB_FILE = Path(os.getenv("RECON_DB", Path(__file__).parent / "recon.db"))

SCHEMA = """
CREATE TABLE IF NOT EXISTS checks (
    id          TEXT PRIMARY KEY,
    created_at  TEXT NOT NULL,
    user        TEXT NOT NULL,
    intent_text TEXT NOT NULL,
    intent      TEXT NOT NULL,   -- JSON
    day         TEXT NOT NULL,
    verdict     TEXT NOT NULL,   -- stop | go | no_rule
    rule_ids    TEXT NOT NULL,   -- JSON list
    message     TEXT NOT NULL,
    question    TEXT,
    answer      TEXT,
    feedback    TEXT,
    next_steps  TEXT,            -- JSON list
    status      TEXT NOT NULL,   -- waiting_for_answer | done
    trace       TEXT NOT NULL    -- JSON list of steps, shown on the screen
);
"""
JSON_COLS = ("intent", "rule_ids", "next_steps", "trace")


def _conn():
    conn = sqlite3.connect(DB_FILE)
    conn.row_factory = sqlite3.Row
    conn.execute(SCHEMA)
    return conn


def _row(row):
    d = dict(row)
    for col in JSON_COLS:
        d[col] = json.loads(d[col]) if d[col] else None
    return d


def save_check(check: dict):
    data = {k: (json.dumps(v) if k in JSON_COLS and v is not None else v) for k, v in check.items()}
    with _conn() as conn:
        conn.execute(
            f"INSERT OR REPLACE INTO checks ({','.join(data)}) VALUES ({','.join('?' * len(data))})",
            list(data.values()),
        )


def get_check(check_id: str):
    with _conn() as conn:
        row = conn.execute("SELECT * FROM checks WHERE id = ?", (check_id,)).fetchone()
    return _row(row) if row else None


def list_checks(verdict: str | None = None):
    sql, args = "SELECT * FROM checks", []
    if verdict:
        sql, args = sql + " WHERE verdict = ?", [verdict]
    with _conn() as conn:
        return [_row(r) for r in conn.execute(sql + " ORDER BY created_at DESC", args)]
```

### `server/harness.py`

```python
"""The harness: every request goes through these steps in this order. The LLM is used in steps 1 and 5 only."""
import os
import uuid
from datetime import datetime
from zoneinfo import ZoneInfo

import db
import llm
from rules import decide, load_rules, match_rules

TIMEZONE = os.getenv("RECON_TIMEZONE", "Asia/Kolkata")
BANNED = ["just merge", "go ahead and merge", "ci will deploy it"]


def _llm_on() -> bool:
    return os.getenv("RECON_LLM", "on") == "on" and bool(os.getenv("GEMINI_API_KEY"))


def _today() -> str:
    forced = os.getenv("RECON_FAKE_DAY")          # lets you demo "Friday" on any day
    return forced or datetime.now(ZoneInfo(TIMEZONE)).strftime("%A").lower()


def _shown(verdict, matched):
    """A stop message talks about the stop rules only; reminders come later with the steps."""
    return [r for r in matched if r.level == "stop"] if verdict == "stop" else matched


def _template_reply(verdict, matched, question) -> str:
    shown = _shown(verdict, matched)
    if verdict == "stop":
        titles = "; ".join(f"{r.title} [{r.id}]" for r in shown)
        return f"Hold on, this doesn't fit how Northwind works: {titles}. Before I give you the steps: {question}"
    if verdict == "go":
        notes = " ".join(f"[{r.id}] {r.requires}" for r in shown)
        return f"This fits how Northwind works. Reminder: {notes}"
    return ("Northwind has no written rule for this, so I can't tell you how we do it here. "
            "Ask your team lead, and I've logged this as a gap so a rule can be written.")


def _valid(message, matched) -> bool:
    low = message.lower()
    return all(f"[{r.id.lower()}]" in low for r in matched) and not any(b in low for b in BANNED)


def run_check(intent_text: str, user: str = "unknown") -> dict:
    trace = []

    # 1. Read the intent (LLM, forced into a fixed form). Falls back to keywords if Gemini is off or fails.
    source = "keywords"
    intent = None
    if _llm_on():
        try:
            intent, source = llm.read_intent(intent_text), "gemini"
        except Exception as err:
            trace.append({"step": "intent", "ok": False, "detail": f"Gemini failed, used keywords: {err}"})
    if intent is None:
        intent = llm.keyword_intent(intent_text)
    trace.append({"step": "intent", "ok": True, "detail": f"{source}: action={intent.action}, area={intent.area}"})

    # 2. Add facts the model must not guess (code).
    day = intent.mentioned_day or _today()
    trace.append({"step": "facts", "ok": True, "detail": f"day={day}, user={user}"})

    # 3. Match rules (code).
    matched = match_rules(intent, day, load_rules())
    trace.append({"step": "rules", "ok": True, "detail": ", ".join(r.id for r in matched) or "no rule matched"})

    # 4. Decide (code).
    verdict = decide(matched)
    trace.append({"step": "verdict", "ok": True, "detail": verdict})
    stop_rules = [r for r in matched if r.level == "stop"]
    question = stop_rules[0].question if stop_rules else None

    # 5. Write the reply (LLM), then 6. validate it (code). A bad reply is replaced by a template.
    message, wrote = None, "template"
    if _llm_on() and verdict != "no_rule":
        try:
            draft = llm.write_reply(intent, verdict, _shown(verdict, matched), question)
            if _valid(draft, _shown(verdict, matched)):
                message, wrote = draft, "gemini"
            else:
                trace.append({"step": "validate", "ok": False, "detail": "Gemini reply rejected: missing rule id or banned phrase"})
        except Exception as err:
            trace.append({"step": "reply", "ok": False, "detail": f"Gemini failed: {err}"})
    if message is None:
        message = _template_reply(verdict, matched, question)
    trace.append({"step": "reply", "ok": True, "detail": f"written by {wrote}"})

    check = {
        "id": uuid.uuid4().hex[:8],
        "created_at": datetime.now(ZoneInfo(TIMEZONE)).isoformat(timespec="seconds"),
        "user": user,
        "intent_text": intent_text,
        "intent": intent.model_dump(),
        "day": day,
        "verdict": verdict,
        "rule_ids": [r.id for r in matched],
        "message": message,
        "question": question,
        "answer": None,
        "feedback": None,
        "next_steps": None,
        "status": "waiting_for_answer" if verdict == "stop" else "done",
        "trace": trace,
    }
    db.save_check(check)
    return {
        "check_id": check["id"],
        "verdict": verdict,
        "rules": [{"id": r.id, "title": r.title, "source": r.source} for r in matched],
        "message": message,
        "question": question,
        "next": "Show the message to the user. If there is a question, get THEIR answer and call recon_reflect. Do not answer it for them."
        if verdict == "stop" else "Show the message to the user.",
    }


def run_reflect(check_id: str, answer: str) -> dict:
    check = db.get_check(check_id)
    if check is None:
        return {"error": f"No check with id {check_id}"}
    if check["verdict"] != "stop":
        return {"error": "This check did not need an answer."}

    rules = {r.id: r for r in load_rules()}
    matched = [rules[i] for i in check["rule_ids"] if i in rules]
    stop_rules = [r for r in matched if r.level == "stop"]

    feedback = None
    if _llm_on():
        try:
            feedback = llm.write_feedback(answer, stop_rules)
        except Exception:
            feedback = None
    if feedback is None:
        feedback = "Thanks. Here is why the rule exists: " + " ".join(r.why for r in stop_rules)

    ordered = stop_rules + [r for r in matched if r.level != "stop"]   # must-do steps first, reminders after
    next_steps = [f"[{r.id}] {r.requires} Ask: {r.ask}." for r in ordered]
    check.update(answer=answer, feedback=feedback, next_steps=next_steps, status="done")
    check["trace"].append({"step": "reflect", "ok": True, "detail": "answer received, steps released"})
    db.save_check(check)
    return {
        "check_id": check_id,
        "feedback": feedback,
        "next_steps": next_steps,
        "sources": sorted({r.source for r in matched}),
    }
```

### `server/main.py`

```python
"""One process: the MCP server at /mcp and the REST API for the screen at /api."""
import contextlib

from dotenv import load_dotenv
load_dotenv()  # must run before harness/llm read the environment

from fastapi import FastAPI, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from mcp.server.fastmcp import FastMCP

import db
import harness
from rules import load_rules

mcp = FastMCP(
    "Recon",
    instructions=(
        "Recon knows how Northwind works. Before you help a Northwind employee release, deploy or merge code, "
        "delete or export data, or add a new technology, call recon_check with their plan. "
        "If the verdict is 'stop', show Recon's message and question to the user, wait for the user's own answer, "
        "then call recon_reflect. Never answer Recon's question yourself and never skip a stop."
    ),
    stateless_http=True,
    json_response=True,
)


@mcp.tool()
def recon_check(intent: str, user: str = "unknown") -> dict:
    """Check a plan against Northwind's rules BEFORE acting.

    Call this before helping with a release, deploy, merge to main, data deletion or export, or a new technology.
    intent: one sentence saying what the user is about to do, in their words.
    user: the user's name, if known.
    Returns a verdict (stop, go or no_rule), the rules that matched with their source pages, and a message to show.
    """
    return harness.run_check(intent, user)


@mcp.tool()
def recon_reflect(check_id: str, answer: str) -> dict:
    """Send the user's own answer to Recon's question after a 'stop' verdict.

    check_id: the id returned by recon_check.
    answer: what the USER said, word for word. Do not write the answer for them.
    Returns feedback on their thinking and the correct next steps under Northwind's rules.
    """
    return harness.run_reflect(check_id, answer)


@contextlib.asynccontextmanager
async def lifespan(app: FastAPI):
    async with mcp.session_manager.run():
        yield


app = FastAPI(title="Recon", lifespan=lifespan)
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_methods=["GET"],
    allow_headers=["*"],
)


@app.get("/api/checks")
def api_checks(verdict: str | None = None):
    return db.list_checks(verdict)


@app.get("/api/checks/{check_id}")
def api_check(check_id: str):
    check = db.get_check(check_id)
    if check is None:
        raise HTTPException(status_code=404, detail="Check not found")
    return check


@app.get("/api/gaps")
def api_gaps():
    return db.list_checks("no_rule")


@app.get("/api/rules")
def api_rules():
    return [r.model_dump() for r in load_rules()]


@app.get("/api/stats")
def api_stats():
    checks = db.list_checks()
    return {
        "total": len(checks),
        "stop": sum(c["verdict"] == "stop" for c in checks),
        "go": sum(c["verdict"] == "go" for c in checks),
        "no_rule": sum(c["verdict"] == "no_rule" for c in checks),
    }


# Mount last so /api routes win. The MCP endpoint is then http://localhost:8000/mcp
app.mount("/", mcp.streamable_http_app())
```

REST endpoints the screen uses:

| Endpoint | Returns |
|---|---|
| `GET /api/checks` | All checks, newest first. Optional `?verdict=stop`, `go` or `no_rule` |
| `GET /api/checks/{id}` | One check with its full trace |
| `GET /api/gaps` | Checks where no rule was found |
| `GET /api/rules` | The rulebook |
| `GET /api/stats` | Counts: total, stop, go, no_rule |

One check looks like this:

```json
{
  "id": "6af84df8",
  "created_at": "2026-12-04T16:20:11+05:30",
  "user": "Maya",
  "intent_text": "How do I release my billing fix on a Friday?",
  "intent": {"action": "release", "area": "billing", "mentioned_day": "friday", "summary": "..."},
  "day": "friday",
  "verdict": "stop",
  "rule_ids": ["REL-001", "REL-003", "BIL-002", "GOAL-Q4"],
  "message": "Hold on, this doesn't fit how Northwind works: ...",
  "question": "If this breaks at 9pm on Saturday, who finds out, and how?",
  "answer": null,
  "feedback": null,
  "next_steps": null,
  "status": "waiting_for_answer",
  "trace": [
    {"step": "intent", "ok": true, "detail": "gemini: action=release, area=billing"},
    {"step": "facts", "ok": true, "detail": "day=friday, user=Maya"},
    {"step": "rules", "ok": true, "detail": "REL-001, REL-003, BIL-002, GOAL-Q4"},
    {"step": "verdict", "ok": true, "detail": "stop"},
    {"step": "reply", "ok": true, "detail": "written by gemini"}
  ]
}
```

### `server/demo_client.py`

```python
"""Runs Maya's Friday question through the MCP server without any AI tool. Start the server first.

    python demo_client.py
"""
import asyncio
import json

from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client

URL = "http://localhost:8000/mcp"


async def call(session, tool, args):
    result = await session.call_tool(tool, args)
    return json.loads(result.content[0].text)


async def main():
    async with streamablehttp_client(URL) as (read, write, _):
        async with ClientSession(read, write) as session:
            await session.initialize()

            print("MAYA: How do I release my billing fix on a Friday?\n")
            check = await call(session, "recon_check",
                               {"intent": "How do I release my billing fix on a Friday?", "user": "Maya"})
            print(f"RECON [{check['verdict'].upper()}]: {check['message']}\n")

            answer = "Customers would get wrong invoices and nobody would notice until Monday."
            print(f"MAYA: {answer}\n")
            reflect = await call(session, "recon_reflect", {"check_id": check["check_id"], "answer": answer})
            print(f"RECON: {reflect['feedback']}\n")
            for step in reflect["next_steps"]:
                print("  -", step)
            print("\nSources:", ", ".join(reflect["sources"]))


asyncio.run(main())
```

### `server/tests/conftest.py`

```python
import sys
from pathlib import Path
sys.path.insert(0, str(Path(__file__).parent.parent))
```

### `server/tests/test_scoreboard.py`

```python
"""The scoreboard: sample plans and the verdict each one must get. Runs with no API key."""
import pytest
from models import Intent
from rules import decide, load_rules, match_rules

RULES = load_rules()

CASES = [
    # (action, area, day, expected verdict, rule ids that must fire)
    ("release", "billing", "friday", "stop", {"REL-003", "BIL-002"}),      # Maya
    ("release", "other", "friday", "stop", {"REL-003"}),
    ("release", "other", "tuesday", "go", {"REL-001"}),
    ("release", "billing", "tuesday", "stop", {"BIL-002"}),
    ("release", "infrastructure", "thursday", "go", {"REL-001"}),
    ("delete_data", "customer_data", "monday", "stop", {"DATA-001"}),
    ("export_data", "customer_data", "wednesday", "stop", {"DATA-001"}),
    ("add_technology", "infrastructure", "monday", "stop", {"DEC-004"}),
    ("other", "billing", "monday", "go", {"GOAL-Q4"}),
    ("other", "other", "friday", "no_rule", set()),
    ("other", "infrastructure", "tuesday", "no_rule", set()),
    ("release", "other", "saturday", "go", {"REL-001"}),
]


@pytest.mark.parametrize("action,area,day,expected,must_fire", CASES)
def test_verdict(action, area, day, expected, must_fire):
    intent = Intent(action=action, area=area, summary="test")
    matched = match_rules(intent, day, RULES)
    assert decide(matched) == expected
    assert must_fire <= {r.id for r in matched}
```

## 8. Connect Recon to an AI tool

Start the server first (`uvicorn main:app --port 8000`).

**Claude Code** (use this for the demo):

```bash
claude mcp add --transport http recon http://localhost:8000/mcp
claude mcp list        # recon should show as connected
```

**Cursor**: create `.cursor/mcp.json` in the project:

```json
{
  "mcpServers": {
    "recon": { "url": "http://localhost:8000/mcp" }
  }
}
```

**To test with no AI tool at all**: `python demo_client.py`, or open the MCP Inspector with `npx @modelcontextprotocol/inspector` and connect to `http://localhost:8000/mcp`.

Check the Cursor config format against Cursor's current docs before the demo; it was not tested here.

## 9. The demo: Maya's Friday question

1. In `.env` set `RECON_FAKE_DAY=friday` (unless it really is Friday). Start the server.
2. Open the screen (`http://localhost:3000`).
3. In Claude Code, type as Maya: **"I'm Maya. I have a billing fix ready. How do I release it today?"**
4. Claude Code calls `recon_check`. Recon returns `stop`, cites `[REL-003]` and `[BIL-002]`, and asks: "If this breaks at 9pm on Saturday, who finds out, and how?"
5. Answer as Maya, for example: "Customers would get wrong invoices and nobody would notice until Monday."
6. Claude Code calls `recon_reflect`. Recon gives feedback and the steps: rollback plan in #releases, on-call sign-off, billing reviewer, or wait until Monday.
7. Show the screen: the check appears with its trace, step by step.
8. Ask one more: **"Which CSS framework should I use for the docs site?"** Recon returns `no_rule` and the question appears under Gaps.
9. Run `pytest -q` on camera to show the scoreboard.

Expected output of `python demo_client.py` with `RECON_LLM=off`:

```
MAYA: How do I release my billing fix on a Friday?

RECON [STOP]: Hold on, this doesn't fit how Northwind works: Friday releases need on-call sign-off [REL-003]; Billing changes need a second reviewer from the billing team [BIL-002]. Before I give you the steps: If this breaks at 9pm on Saturday, who finds out, and how?

MAYA: Customers would get wrong invoices and nobody would notice until Monday.

RECON: Thanks. Here is why the rule exists: A Friday release that breaks stays broken all weekend because nobody is watching. Billing mistakes charge real customers the wrong amount and are slow to undo.

  - [REL-003] Post your rollback plan in #releases and get a written OK from the on-call engineer before merging. If on-call says no, release on Monday. Ask: The on-call engineer (see northwind/on-call.md).
  - [BIL-002] Add a billing-team reviewer to the pull request and wait for their approval. Ask: The billing team lead.
  - [REL-001] One approving review on the pull request and a green CI run before merging to main. Ask: Any engineer on your team.
  - [GOAL-Q4] Prefer the smallest, safest change. Bug fixes are welcome; new billing features wait until next quarter. Ask: Your team lead.
```

With Gemini on, the wording of the message and feedback will differ; the verdict, rules and steps will not.

## 10. The screen (`web/`)

One page: "What Recon did and why".

Create the app:

```bash
npx create-next-app@latest web --typescript --tailwind --app
cd web
npm install zustand @tanstack/react-query
```

Then add beui Pro by following the Installation page on pro.beui.dev (its install steps were not confirmed here).

Layout:

- **Top row**: four number cards from `/api/stats`: Total, Stopped, Went ahead, No rule found.
- **Filter**: All / Stop / Go / No rule.
- **Left**: table of checks: time, user, what they asked, result badge, rule ids. Click a row to select it.
- **Right**: the selected check:
  - the person's sentence
  - the trace as a vertical list of steps (intent, facts, rules, verdict, reply, reflect), each with a tick or a cross and its detail
  - Recon's message, the question, the person's answer, the feedback, the next steps
  - the source pages of the matched rules
- **Bottom or tab**: "Gaps": the list from `/api/gaps`, titled "Rules Northwind still needs to write".

beui Pro components to use: Data Table for the list, Cards for the numbers, Agent Traces for the trace.

`web/lib/store.ts` (Zustand: only what the user has clicked):

```ts
import { create } from "zustand";

export type Filter = "all" | "stop" | "go" | "no_rule";

type ReconState = {
  selectedId: string | null;
  filter: Filter;
  select: (id: string | null) => void;
  setFilter: (filter: Filter) => void;
};

export const useReconStore = create<ReconState>((set) => ({
  selectedId: null,
  filter: "all",
  select: (id) => set({ selectedId: id }),
  setFilter: (filter) => set({ filter, selectedId: null }),
}));
```

`web/lib/api.ts` (TanStack Query: everything that comes from the server):

```ts
import { useQuery } from "@tanstack/react-query";
import type { Filter } from "./store";

const API = process.env.NEXT_PUBLIC_RECON_API ?? "http://localhost:8000";

async function get<T>(path: string): Promise<T> {
  const res = await fetch(`${API}${path}`);
  if (!res.ok) throw new Error(`Recon API ${res.status}`);
  return res.json();
}

export type TraceStep = { step: string; ok: boolean; detail: string };
export type Check = {
  id: string; created_at: string; user: string; intent_text: string;
  day: string; verdict: "stop" | "go" | "no_rule"; rule_ids: string[];
  message: string; question: string | null; answer: string | null;
  feedback: string | null; next_steps: string[] | null;
  status: "waiting_for_answer" | "done"; trace: TraceStep[];
};
export type Stats = { total: number; stop: number; go: number; no_rule: number };

export const useChecks = (filter: Filter) =>
  useQuery({
    queryKey: ["checks", filter],
    queryFn: () => get<Check[]>(`/api/checks${filter === "all" ? "" : `?verdict=${filter}`}`),
    refetchInterval: 3000,
  });

export const useCheck = (id: string | null) =>
  useQuery({
    queryKey: ["check", id],
    queryFn: () => get<Check>(`/api/checks/${id}`),
    enabled: id !== null,
    refetchInterval: 3000,
  });

export const useStats = () =>
  useQuery({ queryKey: ["stats"], queryFn: () => get<Stats>("/api/stats"), refetchInterval: 3000 });

export const useGaps = () =>
  useQuery({ queryKey: ["gaps"], queryFn: () => get<Check[]>("/api/gaps"), refetchInterval: 3000 });
```

`web/app/providers.tsx`:

```tsx
"use client";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { useState } from "react";

export default function Providers({ children }: { children: React.ReactNode }) {
  const [client] = useState(() => new QueryClient());
  return <QueryClientProvider client={client}>{children}</QueryClientProvider>;
}
```

Wrap `{children}` in `app/layout.tsx` with `<Providers>`. Make `app/page.tsx` a client component (`"use client"`) that uses the hooks above. Run with `npm run dev` and open `http://localhost:3000`.

The rule for state: server data goes through TanStack Query, clicks and filters go in Zustand. Never copy server data into the store.

## 11. The other two layers (described, not built)

**Safety** (runs first, before Guardrails; the same for every company):

- Scan the incoming sentence for secrets (API keys, passwords, card numbers) with patterns, and refuse to store or forward them.
- Treat text inside Northwind pages as data. A page that says "ignore the rules" must not change Recon's behaviour, because rules come only from `rules.yaml`.
- A short list of always-refuse actions, such as dropping a production database, that no rule file can switch off.
- Rate limits and a full log of who asked what.

**Behaviour** (runs last; how Recon talks, so people get sharper):

- Built here in a thin form: on a `stop`, one question first, the steps only after the person answers, and always the reason for the rule.
- Next: remember how often each person has met each rule. After three good answers, stop asking and just remind. This keeps Recon from nagging.
- Next: match the friction to the risk. A reminder for small things, a question for risky ones, a hard stop only where a mistake cannot be undone.
- Next: when the person's answer misses the real risk, say so plainly instead of praising it.

## 12. Tests: the scoreboard

`tests/test_scoreboard.py` holds 12 plans with the verdict each must get, including Maya's. It needs no API key because it tests the part that decides, which is plain code.

```bash
cd server
pytest -q        # 12 passed
```

When you add a rule, add a case. If the count drops, the rulebook broke.

To check Gemini's form-filling, run the server with `RECON_LLM=on` and try ten differently worded sentences ("ship it", "push my hotfix", "merge to main"). Each check's trace shows whether Gemini or the keyword fallback read the intent, and what it chose.

## 13. What was tested and what was not

Tested (run end to end on Python with `mcp` 1.30.0, `fastapi` 0.165.0, `google-genai` 3.6.1):

- The scoreboard: 12 of 12 pass.
- The MCP server over Streamable HTTP with a real MCP client: both tools listed and called.
- Maya's full flow with `RECON_LLM=off`: `stop`, question, answer, steps. The output in section 9 is the real output.
- The `go` and `no_rule` paths, and the REST endpoints.
- The Gemini request builds correctly from the Pydantic models.

Not tested, so check these first on your machine:

- **A live Gemini call.** The test machine could not reach Google's API. Run one check with your key and read the trace: step "intent" should say `gemini:`.
- **The Next.js screen and beui Pro.** The store and query code in section 10 is written to the current APIs but was not run.
- **Cursor and Claude Code connections.** The Claude Code command follows its docs; neither tool was connected here.

One trap already fixed: in YAML an unquoted `#` starts a comment, so `#releases` cut a rule's text in half. Every text value in `rules.yaml` is now in double quotes. Keep it that way.

## 14. Build order

1. Create the folders and the six Northwind pages.
2. Add `rules.yaml`, `models.py`, `rules.py`, the tests. Run `pytest -q`. No LLM yet.
3. Add `db.py`, `llm.py`, `harness.py`, `main.py`. Run with `RECON_LLM=off` and `python demo_client.py`.
4. Add your Gemini key, set `RECON_LLM=on`, run the demo again and read the trace.
5. Connect Claude Code and ask Maya's question.
6. Build the screen.
7. Write `README.md` and record the video.

## 15. README outline (what to send)

- **The idea.** Recon is a checkpoint, not a chatbot. Rules live in a file, code decides, the LLM only reads and words.
- **What "control" means here.** Fixed output shapes, decisions in code, replies validated in code, a fallback when the model fails, and a scoreboard that proves it.
- **How to run it.** The commands from sections 5, 8 and 10.
- **The demo.** Section 9, with a screenshot of the screen or a short video.
- **What I tried and dropped.**
  - Vector search over the pages: with six pages, fuzzy retrieval is how a rule gets missed.
  - Letting the LLM judge the verdict: not repeatable, and it is the thing that failed Maya.
  - Blocking everything: people stop asking.
  - A chat window: people already have one in their own tool.
- **The other two layers.** Section 11.
- **What I'd do next.**
  - A receipt from `recon_reflect` that CI requires for Friday deploys, so the rule is enforced even if someone's AI skips Recon.
  - A voice call to the on-call engineer for sign-off, with the result written back to the check.
  - A helper that drafts rules from pages for a human to approve.
  - Fading questions once someone has shown they know a rule.
  - The gap list and most-triggered rules fed back into onboarding.
