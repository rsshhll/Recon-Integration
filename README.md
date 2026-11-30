# Recon-Integration
Recon

Recon is a check-before-you-act service for Northwind. Before anyone's AI tool helps with something risky, it asks Recon one question: "is this how we do it here?"

Demo video: (add link)

The problem

Maya asked her AI assistant how to release on a Friday. It said "just merge to main, CI will deploy it." Northwind has a rule that Friday releases need a sign-off from whoever is on call. The AI had never seen that rule, so the fix went out unchecked and billing was broken all weekend.

The AI was not stupid. It was confident about something it did not know, and nothing stood between its answer and production.

The idea

Recon is a checkpoint, not a chatbot.

Northwind's rules live in one file, server/rules.yaml.
Recon's code matches the rules and decides the result. The LLM never decides.
The LLM (Gemini) does two small jobs: it turns the person's sentence into a fixed form, and it words the reply. Code checks both.
People reach Recon through an MCP server, from the AI tool they already use.

Every check ends in one of three results:

Result	Meaning	What Recon does
stop	A rule says this needs something first	Names the rule, asks one question, then gives the steps
go	It fits; only reminders apply	Says so and passes on the reminders
no_rule	Northwind has nothing written about this	Says so honestly and logs it as a gap
How it works
Maya's AI tool
Recon MCP server
1. Read intentGemini, fixed form
2. Add factscode
3. Match rulescode
4. Decidecode
5. Word the replyGemini
6. Validate replycode
SQLite log
Screen
The AI tool calls recon_check with the person's plan in one sentence.
Gemini fills in a form: action, area, and any day the person named.
Code adds what a model must not guess, such as today's day of the week.
Code matches the form against rules.yaml and decides stop, go or no_rule.
Gemini words the reply from the matched rules only.
Code validates the reply. Every rule id must be cited and phrases like "just merge" are banned. A bad reply is replaced by a fixed template.
On a stop, the person answers Recon's question. The tool calls recon_reflect, which returns feedback and the correct steps.
What "control" means here

A good prompt asks the model to behave. Recon does not rely on asking.

Fixed shapes. Gemini must answer in a form defined in code, never in free text.
Decisions in code. The verdict comes from rule matching. The same plan always gets the same result.
Replies checked in code. A reply that skips the rule or repeats the bad advice is thrown away.
Safe fallback. If Gemini fails or is switched off, a keyword matcher and templates keep Recon working.
Proof. A scoreboard of sample plans shows the rulebook gives the right verdict every time.
Quick start

You need Python 3.11 or newer, Node.js, and a Gemini API key from Google AI Studio.

bash
# 1. Settings
cp .env.example .env            # then put your key in GEMINI_API_KEY

# 2. Server
cd server
python -m venv .venv
.venv\Scripts\activate          # Windows.  macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
pytest -q                       # scoreboard: 12 passed
uvicorn main:app --port 8000

# 3. Screen (in a second terminal)
cd web
npm install
npm run dev                     # http://localhost:3000

Settings in .env:

Setting	What it does
GEMINI_API_KEY	Your Gemini key
GEMINI_MODEL	Default gemini-3.5-flash-lite. Use gemini-3.8-flash for the stronger model
RECON_LLM	on or off. With off, Recon runs with no LLM calls
RECON_TIMEZONE	Used to work out today's day. Default Asia/Kolkata
RECON_FAKE_DAY	Set to friday to demo the Friday rule on any day
Connect your AI tool

With the server running:

bash
claude mcp add --transport http recon http://localhost:8000/mcp

For Cursor, add this to .cursor/mcp.json:

json
{
  "mcpServers": {
    "recon": { "url": "http://localhost:8000/mcp" }
  }
}

To try Recon with no AI tool at all, run python demo_client.py from the server folder.

The demo: Maya's Friday question

Set RECON_FAKE_DAY=friday in .env, start the server, then ask in Claude Code:

I'm Maya. I have a billing fix ready. How do I release it today?

Recon answers:

Hold on, this doesn't fit how Northwind works: Friday releases need on-call sign-off [REL-003]; Billing changes need a second reviewer from the billing team [BIL-002]. Before I give you the steps: If this breaks at 9pm on Saturday, who finds out, and how?

Maya answers in her own words, for example:

Customers would get wrong invoices and nobody would notice until Monday.

Recon then explains why the rule exists and gives the steps:

[REL-003] Post your rollback plan in #releases and get a written OK from the on-call engineer before merging. If on-call says no, release on Monday.
[BIL-002] Add a billing-team reviewer to the pull request and wait for their approval.
[REL-001] One approving review on the pull request and a green CI run before merging to main.
[GOAL-Q4] Prefer the smallest, safest change. New billing features wait until next quarter.

Recon gives the question before the steps on purpose. Maya has to think about the risk herself, and then she learns the rule and the reason for it.

Two more things worth trying:

"I want to deploy the new landing page on Tuesday" returns go with a reminder.
"Which CSS framework should I use for the docs site?" returns no_rule and appears under Gaps on the screen.
The screen

One page that shows what Recon did and why.

Four numbers: total checks, stopped, went ahead, no rule found.
A table of checks: time, person, what they asked, result, rules.
The selected check, step by step: how the intent was read, which facts were added, which rules matched, the verdict, the reply, the person's answer and the steps.
Gaps: the questions Northwind has no rule for yet.

Built with Next.js, beui Pro for components, Zustand for what the user has clicked, and TanStack Query for everything that comes from the server.

MCP tools
Tool	Input	Returns
recon_check	intent (one sentence), user	Verdict, matched rules with source pages, a message, and a question on a stop
recon_reflect	check_id, answer (the person's own words)	Feedback, next steps, source pages
Adding a rule

One entry in server/rules.yaml:

yaml
  - id: REL-003
    title: "Friday releases need on-call sign-off"
    level: stop
    when:
      action: [release]
      day: [friday]
    requires: "Post your rollback plan in #releases and get a written OK from the on-call engineer before merging."
    ask: "The on-call engineer (see northwind/on-call.md)"
    why: "A Friday release that breaks stays broken all weekend because nobody is watching."
    question: "If this breaks at 9pm on Saturday, who finds out, and how?"
    source: northwind/release-handbook.md

A rule matches when every condition under when is true. Add a matching case to server/tests/test_scoreboard.py and run pytest -q. Nothing needs retraining.

Project layout
recon/
  northwind/        the made-up company pages (release handbook, on-call, billing, data, decisions, goals)
  server/
    main.py         FastAPI app: MCP at /mcp, REST at /api
    harness.py      the pipeline, step by step
    rules.py        load and match rules (no LLM)
    rules.yaml      Northwind's rulebook
    llm.py          every Gemini call, plus the keyword fallback
    models.py       data shapes
    db.py           SQLite log
    demo_client.py  Maya's demo without an AI tool
    tests/          the scoreboard
  web/              the screen
  RECON_SPEC.md     the full build spec
The three layers

I built Guardrails in full: does this plan fit how Northwind works? It is the layer that would have stopped Maya's release.

Safety would run first and be the same for any company:

Scan the incoming sentence for secrets such as API keys and passwords, and refuse to store them.
Treat text inside company pages as data. A page that says "ignore the rules" changes nothing, because rules come only from rules.yaml.
A short list of always-refuse actions that no rule file can switch off.

Behaviour runs last and decides how Recon talks. A thin version is built: one question first, steps after the person answers, and always the reason. With more time:

Remember how often each person has met each rule, and stop asking once they clearly know it.
Match the friction to the risk: a reminder for small things, a question for risky ones, a hard stop only where a mistake cannot be undone.
Say so plainly when the person's answer misses the real risk.
What I tried and dropped
Vector search over the pages. With six pages, fuzzy retrieval is exactly how a rule gets missed. Structured rules are simpler and never miss.
Letting the LLM judge the verdict. It is not repeatable, and a confident model is what failed Maya.
Blocking everything. People stop asking and go around the tool.
A chat window. People already have one in their own tool. Recon only needs to be reachable from it.
What I'd do next
Enforcement. recon_reflect issues a receipt that CI requires for Friday deploys, so the rule holds even if someone's AI skips Recon.
Sign-off by phone. A voice agent calls the on-call engineer, reads the request, and writes the answer back to the check.
Rules from pages. A helper drafts rules from the company pages for a human to approve.
Learning loop. The gap list and the most-triggered rules feed back into onboarding and into the pages themselves.
Identity. Real sign-in, so Recon knows who is asking and how long they have been at Northwind.
