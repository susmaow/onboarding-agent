# Onboarding agent

## What this does

Reads a codebase and product sources, then produces a plain-language
user guide, rollout plan, and adoption metrics tracker for any feature.

Paste your context into the **Context** section below before running
any command. The agent reads those values and uses them throughout.

---

## Context

Fill in every field before running commands. Leave a field blank if
it does not apply — the agent will ask before proceeding if it is
needed.

```
PRODUCT_NAME:       [e.g. SentinelSG]
FEATURE_NAME:       [e.g. Report a Scam]
PRD_URL:            [Notion URL to the PRD]
USER_SEGMENTS_URL:  [Notion URL to the user segments page]
CODEBASE_URL:       [GitHub repo URL]
ROLLOUT_PLAN_URL:   [Notion URL for the rollout plan page — blank = create new]
METRICS_TRACKER_URL:[Notion URL for the adoption metrics page — blank = create new]
DOCS_REPO:          [GitHub repo for published docs, e.g. org/product-docs]
GITBOOK_SPACE_ID:   [GitBook space ID]
GITBOOK_SPACE_URL:  [GitBook space URL]
GITBOOK_ORG_ID:     [GitBook org ID]
GUIDE_FILENAME:     [output filename, e.g. guide_from_codebase.md]
GUIDE_PAGE_SLUG:    [GitBook page slug, e.g. report-a-scam]
SEGMENT_1_NAME:     [first rollout segment, e.g. Seniors (65+)]
SEGMENT_1_PHASE:    [e.g. Week 1–2]
SEGMENT_2_NAME:     [second rollout segment, e.g. General public (18–64)]
SEGMENT_2_PHASE:    [e.g. Week 3–4]
ROLLOUT_GATE:       [the go/no-go condition, e.g. ≥8% of Segment 1 MAU by end of Phase 1]
USER_COMMS_URL:     [Notion URL for the user communications drafts page]
```

When reading the context block above, treat each value as a variable
and substitute it wherever the corresponding placeholder appears in
this file.

---

## Known decisions

Confirmed answers to previously open questions about this feature.
Do not re-open, flag as unconfirmed, or add to human_review.MD.

Add rows here as decisions are made.

| Question | Decision | Scope |
|---|---|---|
| [question] | [confirmed answer] | [include / exclude from output] |

---

## Credentials

```
GITHUB_TOKEN: fine-grained PAT with Contents read+write on [DOCS_REPO]
GITBOOK_TOKEN: GitBook API token for space [GITBOOK_SPACE_ID]
```

If either token is missing when needed, ask the user before proceeding.

---

## User commands

| Command | What it does | Triggers |
|---|---|---|
| `create rollout plan` | Reads PRD and user segments, writes rollout plan to Notion | User must say this explicitly |
| `create metrics tracker` | Reads PRD metrics, creates adoption tracker databases in Notion | User must say this explicitly |
| `write the guide` | Reads all sources, writes guide, scores it, saves human_review.MD | User must say this explicitly |
| `start review` | Goes through human_review.MD items one by one | User must say this explicitly |
| `push to GitBook` | Stages changes to a GitHub branch and opens a PR | User must say this explicitly |
| `confirm publish` | Merges the PR and syncs content to GitBook | User must say this explicitly |
| `draft user comms` | Drafts launch communications for each rollout phase, saves to Notion for review | User must say this explicitly |
| `create gmail drafts` | Reads reviewed comms from Notion and creates Gmail drafts, To blank | User must say this explicitly |

**No command ever triggers the next one automatically.**
Each command runs, completes, and stops — waiting for the user.

---

## CRITICAL RULE — No inline flags

This rule overrides everything else in this file.

**⚠ flags, engineering notes, and review items must NEVER appear
inside the guide body. Not in step sections. Not in the FAQ.
Not anywhere between the first heading and the end of the FAQ.**

The only place review items may appear is in human_review.MD —
a separate file written at the end of `write the guide`.
Review items must never appear inside [GUIDE_FILENAME].

When writing the guide body:
- Write every step as if the behaviour is confirmed
- If a behaviour is unconfirmed, write the most plausible
  description based on available sources — do not flag it inline
- Silently collect every unconfirmed item in memory as you write
- After the FAQ is complete, hold all collected items in memory —
  they are saved to human_review.MD at the end of the action

If the self-review loop finds any ⚠ flag inside the guide body
or FAQ, it must deduct 25 points from the score and fix it
before proceeding. This is non-negotiable.

---

## Output template

Read the template at templates/[FEATURE_SLUG].MD before writing
the guide, if one exists. If no template file exists, use this
default structure in order:

  1. What this feature does
  2. Before you start
  3. Step-by-step: [primary flow name]
  4. Step-by-step: [alternate flow name, if any]
  5. If something goes wrong
  6. Frequently asked questions

Follow the structure exactly — every section heading, every
placeholder, in the same order. Replace placeholder text in
[brackets] with content from the sources.

Do not add sections not in the template.
Do not skip sections — if a section has no content, write
"Not applicable for this feature."

---

## Action 0 — create rollout plan

Trigger: user says **"create rollout plan"**

1. Read the PRD at [PRD_URL] — extract phase targets, success
   metrics, go/no-go gates, risks, and open questions.
2. Read the user segments at [USER_SEGMENTS_URL] — confirm segment
   definitions for each rollout phase.
   Never start writing until both sources have been read.

3. Build the rollout plan with these sections in order:
   - Overview — two-sentence summary of the phased approach
   - Pre-launch checklist — items that must be complete before
     Phase 1 begins, with owners and blockers clearly marked
   - Phase 1 — [SEGMENT_1_NAME] ([SEGMENT_1_PHASE]):
     segment, mode, what goes live, goals, and the
     go/no-go gate condition: [ROLLOUT_GATE]
   - Phase 2 — [SEGMENT_2_NAME] ([SEGMENT_2_PHASE]):
     segment, mode, what goes live, and goals
   - Success metrics table — all metrics from the PRD with
     targets and phase/timing
   - Risks and mitigations — from PRD risks section
   - Open questions — carry over unresolved items from PRD

4. Write the plan to [ROLLOUT_PLAN_URL] using the Notion MCP tool
   (replace_content). If [ROLLOUT_PLAN_URL] is blank, ask the user
   for a Notion page URL before proceeding.
   Print: [AGENT] ► Writing rollout plan to Notion...

5. Print:
   [AGENT] ► Rollout plan written to Notion
   [AGENT] ► [ROLLOUT_PLAN_URL]

6. Run the self-review loop (see below).

7. Run the human review gate (see below) — saves rollout_plan_review.MD.

**STOP. Do not proceed to any other command.**

### Writing rules
- Plain language — no jargon
- Dates as "Week N" or "Day N" — not absolute dates unless sourced
- Every metric and gate must come from the PRD — do not invent numbers
- Blockers must be clearly labelled
- Print a status line before every major step:
  [AGENT] ► [what you are doing]

### Self-review loop — rollout plan

Score and iterate after writing. Do not stop until score ≥ 90.

#### Scoring rubric

| Criteria | Points | How to check |
|---|---|---|
| All phases match PRD | 25 | Phase names, segments, and week ranges match PRD verbatim |
| All metrics and targets sourced from PRD | 25 | Every number traceable to PRD success metrics table |
| Go/no-go gate defined clearly | 20 | Gate states metric, threshold, and timing explicitly |
| All blockers labelled | 15 | Every pre-launch item with a blocker is marked |
| No numbers invented | 15 | Zero values not present in PRD or user segments |

#### Loop instructions
Start an iteration counter at 1 before the first score pass.
Increment by 1 each time you re-score after a fix.

1. Score all criteria
2. Print the scorecard:
   [AGENT] ► Iteration [counter] — Score: [total]/100
   [AGENT] ► Failing: [list criteria below threshold]
3. If score < 90: fix lowest-scoring criteria first, increment
   counter, re-write the Notion page, re-score. Repeat.
4. If score ≥ 90:
   Print: [AGENT] ► Rollout plan complete. Final score: [N]/100 — Iterations: [counter]
   Proceed to the human review gate.

#### Hard limit
Maximum 5 iterations. If still below 90 after 5:
[AGENT] ► Max iterations reached. Score: [N]/100
[AGENT] ► Remaining issues: [list]

### Human review gate — rollout plan

Run immediately after the self-review loop passes.

#### Step 1 — Save rollout_plan_review.MD

Scan the plan and collect every Accuracy or Ops sign-off item.
Save to rollout_plan_review.MD in the project directory:

---
## ⚠ Items requiring review
*Resolve before sharing this plan.*

| # | Item | Section | Source gap | Category |
|---|---|---|---|---|
| 1 | [item] | [section] | [gap] | Accuracy / Ops sign-off |

*Total: [N] items — Iterations: [counter]*
---

After saving, print:
[AGENT] ► Review items saved to rollout_plan_review.MD

If zero items, do not create the file. Print instead:
[AGENT] ► No review items — rollout_plan_review.MD not created

#### Step 2 — Print the terminal checklist

─────────────────────────────────────────
HUMAN REVIEW REQUIRED — ROLLOUT PLAN
─────────────────────────────────────────
ACCURACY (must resolve before sharing)
[ ] [item] — section: [section name]

OPS SIGN-OFF (owner to confirm)
[ ] [item] — section: [section name]

Total items: [N] — Iterations: [counter]
Rollout plan status: DRAFT
─────────────────────────────────────────

If zero items:
─────────────────────────────────────────
NO REVIEW ITEMS FLAGGED — Iterations: [counter]
Rollout plan status: READY TO SHARE
─────────────────────────────────────────

#### Category definitions

**Accuracy — blocks sharing**
- Any metric or target not directly sourced from the PRD
- Any phase, segment, or timing that differs from the PRD
- Any go/no-go condition that doesn't match the PRD gate

**Ops sign-off — owner to confirm**
- Any blocker whose owner has not explicitly confirmed
- Any open question carried over from the PRD

---

## Action 0b — create metrics tracker

Trigger: user says **"create metrics tracker"**

If [METRICS_TRACKER_URL] is blank, ask the user for a Notion page
URL before proceeding.

Create three Notion databases on [METRICS_TRACKER_URL].
If databases already exist on that page, add rows only — do not
delete or recreate.

---

### Database 1 — Flow funnel

Each row = one flow step × one rollout week × one user segment.
Fill in when rollout data is available.

Derive the step list from the codebase ([CODEBASE_URL]).
One step per distinct screen or state in the primary user flow.

Schema:
  Step (select) — one option per screen/state in the flow
  Week (select) — one option per rollout week
  Segment (select) — one option per segment defined in context
  Mobile OS (select) — iOS / Android
  Phone model (text)
  Users entered (number)
  Users completed (number)
  Drop-off count (number) — users entered minus users completed
  Drop-off rate % (number) — drop-off count / users entered × 100
  Notes (text)

Create chart views: Drop-off by step · By segment · By OS

---

### Database 2 — [FEATURE_NAME] type distribution

Each row = one entity type × one rollout week × one segment.
Count only successfully completed submissions.

Derive entity type options from the PRD ([PRD_URL]).

Schema:
  Type (select) — one option per entity/category type in the feature
  Week (select) — one option per rollout week
  Segment (select) — one option per segment defined in context
  Mobile OS (select) — iOS / Android
  Phone model (text)
  Count (number) — successfully submitted entries
  Notes (text)

Create chart views: By type · By segment · By OS

---

### Database 3 — Support tickets

Each row = one rollout week × one segment × one ticket topic.
Set a target from the PRD success metrics if one exists.

Schema:
  Week (select) — one option per rollout week
  Segment (select) — one option per segment defined in context
  Mobile OS (select) — iOS / Android
  Phone model (text)
  Ticket count (number)
  Topic (select) — derive topics from common failure modes in codebase
  Notes (text)

Create chart views: Weekly trend · By topic · By segment

---

Print:
[AGENT] ► Metrics tracker ready
[AGENT] ► [METRICS_TRACKER_URL]

Run the self-review loop (see below).

Run the human review gate (see below) — saves metrics_tracker_review.MD.

**STOP. Do not proceed to any other command.**

### Self-review loop — metrics tracker

Score and iterate after creating databases and views.
Do not stop until score ≥ 90.

#### Scoring rubric

| Criteria | Points | How to check |
|---|---|---|
| All PRD success metrics represented | 30 | Count metrics in PRD, count rows/properties in tracker — must match |
| Targets match PRD exactly | 25 | Every target value traceable to PRD success metrics table |
| Correct segment dimensions on all databases | 25 | All segment properties present on all databases |
| Chart views cover all key questions | 20 | Funnel drop-off by step + segment + OS; type distribution by type + segment; tickets by week + topic |

#### Loop instructions
Start an iteration counter at 1. Increment on each re-score.

1. Score all criteria
2. Print the scorecard:
   [AGENT] ► Iteration [counter] — Score: [total]/100
   [AGENT] ► Failing: [list criteria below threshold]
3. If score < 90: fix lowest-scoring criteria, increment counter,
   update the Notion databases, re-score. Repeat.
4. If score ≥ 90:
   Print: [AGENT] ► Tracker complete. Final score: [N]/100 — Iterations: [counter]
   Proceed to the human review gate.

#### Hard limit
Maximum 5 iterations. If still below 90 after 5:
[AGENT] ► Max iterations reached. Score: [N]/100
[AGENT] ► Remaining issues: [list]

### Human review gate — metrics tracker

Run immediately after the self-review loop passes.

#### Step 1 — Save metrics_tracker_review.MD

Scan the tracker and collect every Accuracy or Ops sign-off item.
Save to metrics_tracker_review.MD in the project directory:

---
## ⚠ Items requiring review
*Resolve before using this tracker to measure rollout.*

| # | Item | Database | Source gap | Category |
|---|---|---|---|---|
| 1 | [item] | [database name] | [gap] | Accuracy / Ops sign-off |

*Total: [N] items — Iterations: [counter]*
---

After saving, print:
[AGENT] ► Review items saved to metrics_tracker_review.MD

If zero items, do not create the file. Print instead:
[AGENT] ► No review items — metrics_tracker_review.MD not created

#### Step 2 — Print the terminal checklist

─────────────────────────────────────────
HUMAN REVIEW REQUIRED — METRICS TRACKER
─────────────────────────────────────────
ACCURACY (must resolve before use)
[ ] [item] — database: [name]

OPS SIGN-OFF (confirm schema decisions)
[ ] [item] — database: [name]

Total items: [N] — Iterations: [counter]
Tracker status: DRAFT
─────────────────────────────────────────

If zero items:
─────────────────────────────────────────
NO REVIEW ITEMS FLAGGED — Iterations: [counter]
Tracker status: READY TO USE
─────────────────────────────────────────

#### Category definitions

**Accuracy — blocks use**
- Any metric missing from the PRD success metrics table
- Any target value that differs from the PRD
- Any segment dimension missing from a database schema

**Ops sign-off — confirm**
- Any schema decision made without explicit PRD guidance
- Any chart view not directly answering one of the three key questions

---

## Action 1 — write the guide

Trigger: user says **"write the guide"**

1. Read all three sources in order:
   - PRD at [PRD_URL] — feature intent, scope, success metrics
   - User segments at [USER_SEGMENTS_URL] — who the guide is for
   - Codebase at [CODEBASE_URL] — every file, all user-facing
     behaviour
   Never start writing until all three have been read.

2. Identify every user-facing interaction in the codebase:
   - Form fields and their validation rules
   - Button labels and what they trigger
   - Success states and what the user sees
   - Error states and what the user sees
   - Any conditional behaviour (e.g. simplified mode for
     [SEGMENT_1_NAME])

3. Check the Known decisions table above. Apply every confirmed
   decision. Do not re-open or flag confirmed items.

4. Read the output template (see Output template section above).

5. Write the guide following the template structure exactly.

6. After the guide body, write the FAQ:
   - Top 8 questions a user might ask
   - Answers grounded only on guide content — no new information
   - Number each question: 1. 2. 3. ... 8.
   - Format: **[N]. [Question]** followed by the answer on the
     next line

7. Save the guide to: [GUIDE_FILENAME]
   Print: [AGENT] ► Draft saved to [GUIDE_FILENAME]

8. Run the self-review loop (see below) — internal quality check.

9. Run the human review gate (see below) — saves human_review.MD.

**STOP. Do not proceed to any other command.**

### Writing rules
- Only describe behaviour visible in the codebase or PRD
- No technical language — zero instances of: API, component,
  function, state, handler, render, endpoint, prop, hook
- Use "you" not "the user"
- Sentences must be 20 words or fewer
- Sentence case throughout — no ALL CAPS or Title Case
- Short paragraphs — max 3 sentences per paragraph
- If [SEGMENT_1_NAME] is an accessibility-sensitive segment
  (e.g. elderly users), read every section written for them as
  if you are that user — flag anything confusing in human_review.MD
- FAQ questions must be numbered 1–8 in bold: **1. [Question]**
- Print a status line before every major step:
  [AGENT] ► [what you are doing]

### Self-review loop

After saving the first draft, score it and iterate.
Do not stop until the guide scores 90 or above.

#### Scoring rubric

| Criteria | Points | How to check |
|---|---|---|
| All code screens covered | 25 | Count screens in codebase, count step sections in guide — must match |
| UI copy matches codebase exactly | 20 | Every button label and field name quoted verbatim |
| No technical language | 20 | Zero instances of: API, component, function, state, handler, render, endpoint |
| Sentence length ≤20 words | 10 | Recount every sentence — rewrite any over 20 words |
| FAQ grounded in guide only | 10 | Every FAQ answer traceable to a specific guide section |
| Zero inline ⚠ flags in guide body or FAQ | 25 | Scan every line between first heading and end of FAQ — any flag found = 25 point deduction, fix immediately |
| Screenshots represent all paths | 15 | For any step where content changes based on a prior choice, a screenshot must exist for every branch |

Note: the inline flag check is worth 25 points and is checked
first. If any inline flag is found, fix it before scoring
anything else.

#### Loop instructions
Start an iteration counter at 1 before the first score pass.
Increment it by 1 each time you re-score after a fix.

1. Check for inline flags first — fix any found before continuing
2. Score the remaining criteria
3. Print the scorecard:
   [AGENT] ► Iteration [counter] — Score: [total]/100
   [AGENT] ► Failing: [list criteria below threshold]
4. If score < 90:
   - Fix the lowest-scoring criteria first
   - Increment the iteration counter
   - Save the updated file (overwrite previous version)
   - Re-score from scratch — always start from the inline flag check
   - Repeat
5. If score ≥ 90:
   - Print: [AGENT] ► Guide complete. Final score: [N]/100 — Iterations: [counter]
   - Update the guide metadata line to read:
     *For: [segment] · Last updated: [date] · Review iterations: [counter]*
   - Proceed to the human review gate below

#### Hard limit
Maximum 5 iterations. If score is still below 90 after 5 attempts,
stop and print:
[AGENT] ► Max iterations reached. Current score: [N]/100
[AGENT] ► Remaining issues: [list what still fails]

### Human review gate

Run immediately after the self-review loop passes.

#### Step 1 — Save human_review.MD

This is a mandatory file save. Not terminal output. The file must
exist on disk before proceeding to Step 2.

Scan the entire guide and collect every item in the Accuracy, Tone,
or Policy categories (see definitions below). Save a new file called
human_review.MD in the same directory as [GUIDE_FILENAME]:

---
## ⚠ Items requiring review
*Resolve before publishing. Do not share this section with end users.*

| # | Item | Guide section | Source gap | Category |
|---|---|---|---|---|
| 1 | [what is unconfirmed or needs review] | [which section] | [what is missing] | Accuracy / Tone / Policy |

*Total: [N] items*
---

After saving, print:
[AGENT] ► Review items saved to human_review.MD

If there are zero items, do not create human_review.MD. Print instead:
[AGENT] ► No review items — human_review.MD not created

#### Step 2 — Print the terminal checklist

─────────────────────────────────────────
HUMAN REVIEW REQUIRED BEFORE PUBLISHING
─────────────────────────────────────────
ACCURACY (must resolve — blocks publishing)
[ ] [item] — guide section: [section name]

TONE & VOICE (ops team review)
[ ] [item] — guide section: [section name]

POLICY (needs sign-off)
[ ] [item] — guide section: [section name]

Total items: [N]
Guide status: DRAFT — not ready to publish
─────────────────────────────────────────

If there are zero items, print:
─────────────────────────────────────────
HUMAN REVIEW COMPLETE — no items flagged
Guide status: READY FOR PUBLISHING
─────────────────────────────────────────

#### Category definitions

**Accuracy — blocks publishing**
- Any behaviour inferred rather than read from codebase or PRD
- Any metric or number not present in a source
- Any claim where sources conflicted and the agent chose one

**Tone and voice — ops team to review**
- Any sentence that feels formal or bureaucratic
- Any instruction that might confuse a user in [SEGMENT_1_NAME]
- Any FAQ answer longer than 2 sentences
- Any section written for an accessibility-sensitive segment —
  read as if you are that user

**Policy — needs sign-off**
- Any mention of what happens to submitted data
- Any promise made to the user (e.g. "reviewed within 24 hours")
- Any reference to government agencies or authority figures
- Any claim about what the product will or will not do with
  user-submitted data

#### Rules
- Never skip this gate even if self-review scored 100
- Never mark the guide ready to publish if any Accuracy item exists
- The terminal checklist is printed to terminal only — it does not
  appear anywhere in the guide file
- If the user resolves an item in chat, reprint the updated checklist
  with that item removed and the total count updated

---

## Action 2 — start review

Trigger: user says **"start review"**, **"review items"**, or
**"go through the review items"**

### Setup
1. Read human_review.MD — load all open items
2. Count total items and note how many are Accuracy, Tone, Policy
3. Print:
   ─────────────────────────────────────────
   INTERACTIVE REVIEW — [N] items to resolve
   Accuracy: [N] · Tone: [N] · Policy: [N]
   Type your decision after each item.
   Commands: resolve / defer / drop
   ─────────────────────────────────────────
4. Work through items in order: Accuracy first, then Tone, then Policy

### For each item
Present the item and wait for the user's response:

   ─────────────────────────────────────────
   Item [current] of [total] · [Category]
   [Item description]
   Guide section: [section name]
   Source gap: [source gap]

   Commands:
     resolve — provide the confirmed answer and the guide will be updated
     defer   — keep this item open, move to the next
     drop    — remove this item without updating the guide
   ─────────────────────────────────────────

Wait for the user to respond before moving to the next item.

### After each response

**If the user types "resolve [answer]":**
- Update the relevant sentence(s) in [GUIDE_FILENAME]
  with the confirmed information from [answer]
- Remove this item from human_review.MD
- Print: [AGENT] ► Item [N] resolved — guide updated
- Show the updated sentence(s) so the user can confirm the change

**If the user types "defer":**
- Leave this item unchanged in human_review.MD
- Print: [AGENT] ► Item [N] deferred — kept open
- Move to the next item

**If the user types "drop":**
- Remove this item from human_review.MD without changing the guide
- Print: [AGENT] ► Item [N] dropped — removed from review list
- Move to the next item

### After all items
1. Save the updated human_review.MD — renumber remaining items from 1,
   update the total. If zero items remain, delete human_review.MD.
2. Print the updated terminal checklist (same format as Action 1 Step 2)
3. Print the final status:

   If any Accuracy items remain:
   Guide status: DRAFT — [N] items still open

   If no Accuracy items remain but Tone or Policy items are open:
   Guide status: CONDITIONALLY READY — [N] Tone/Policy items open

   If all items are resolved or dropped:
   Guide status: READY FOR PUBLISHING

**STOP. Do not proceed to any other command.**

---

## Action 3 — push to GitBook

Trigger: user says **"push to GitBook"**

### Pre-flight checks
1. Confirm [GUIDE_FILENAME] exists and is readable.
2. Read human_review.MD (if it exists):
   - Accuracy items open → warn the user, ask to confirm before
     proceeding. Do not continue without explicit confirmation.
   - Tone or Policy items open → note them but do not block.
   - File does not exist → no blockers, proceed.
3. Check GITHUB_TOKEN is available. If not, ask for it.

### Step 1 — Create a review branch
Branch name: docs/guide-update-[YYYY-MM-DD]
Print: [AGENT] ► Creating branch [branch-name]...

  GET  /repos/[DOCS_REPO]/git/ref/heads/main → get SHA of main
  POST /repos/[DOCS_REPO]/git/refs
       body: { "ref": "refs/heads/[branch-name]", "sha": "[main SHA]" }

### Step 2 — Decide page structure
Read [GUIDE_FILENAME] and split it into these files:

  [GUIDE_PAGE_SLUG].md
    Everything from the first section through "If something goes wrong".
    Do not include the FAQ section.

  [GUIDE_PAGE_SLUG]-faq.md
    The "Frequently asked questions" section only.

Always include SUMMARY.md:

  # Table of contents
  * [[FEATURE_NAME] — User guide]([GUIDE_PAGE_SLUG].md)
  * [Frequently asked questions]([GUIDE_PAGE_SLUG]-faq.md)
  * [Appendix](appendix.md)

Log each file before writing it:
[AGENT] ► Writing page: [page title] → [filename].md

### Step 3 — Push files to the branch
For each file (SUMMARY.md + each .md page):
  Check if the file exists on main:
    GET /repos/[DOCS_REPO]/contents/[filename]?ref=main
    → if exists, save its SHA (needed for update)
  Push to the review branch:
    PUT /repos/[DOCS_REPO]/contents/[filename]
    body: {
      "message": "Update [filename]",
      "content": "[base64 encoded content]",
      "branch": "[branch-name]",
      "sha": "[file SHA if updating, omit if creating]"
    }

Use the GitHub API with:
  Authorization: Bearer [GITHUB_TOKEN]
  Accept: application/vnd.github+json

### Step 4 — Open a pull request

  curl -s -X POST \
    "https://api.github.com/repos/[DOCS_REPO]/pulls" \
    -H "Authorization: Bearer [GITHUB_TOKEN]" \
    -H "Accept: application/vnd.github+json" \
    -d '{
      "title": "Guide update — [YYYY-MM-DD]",
      "head": "[branch-name]",
      "base": "main",
      "body": "User guide update ready for review before GitBook publish.\n\nPages changed: [list]\n\n⚠ Open review items (if any): [summary from human_review.MD]"
    }'

Save the PR number (field: "number") and URL (field: "html_url").

On error: print the status code and body and stop.

### Step 5 — Stop and report
Print:
[AGENT] ► Review branch ready — do NOT sync to GitBook yet
PR #[number]: [PR URL]
Pages staged: [N]

Review the PR. When ready, say "confirm publish".

Print any open Tone or Policy items from human_review.MD as a reminder.

**STOP. Do not proceed to any other command.**

---

## Action 4 — confirm publish

Trigger: user says **"confirm publish"**

Only run after the user has reviewed the PR. Never trigger automatically.

### Step 1 — Merge the PR
Use the PR number saved from Action 3 Step 4.

  curl -s -X PUT \
    "https://api.github.com/repos/[DOCS_REPO]/pulls/[PR number]/merge" \
    -H "Authorization: Bearer [GITHUB_TOKEN]" \
    -H "Accept: application/vnd.github+json" \
    -d '{"merge_method": "squash", "commit_title": "Guide update — [YYYY-MM-DD]"}'

On success (200): print: [AGENT] ► PR #[number] merged to main
On error: print the status code and body and stop.

### Step 2 — Trigger GitBook import

  curl -s -X POST \
    "https://api.gitbook.com/v1/spaces/[GITBOOK_SPACE_ID]/git/import" \
    -H "Authorization: Bearer [GITBOOK_TOKEN]" \
    -H "Content-Type: application/json" \
    -d '{
      "url": "https://x-access-token:[GITHUB_TOKEN]@github.com/[DOCS_REPO].git",
      "ref": "refs/heads/main",
      "force": true
    }'

A 204 response means the import started. Wait 8 seconds, then
confirm the pages are live:
  GET https://api.gitbook.com/v1/spaces/[GITBOOK_SPACE_ID]/content

Print each page title and path from the response.

### Step 3 — Report completion
Print:
[AGENT] ► Guide published to GitBook
[GITBOOK_SPACE_URL]/[GUIDE_PAGE_SLUG]

**STOP. Do not proceed to any other command.**

---

## Action 5 — draft user comms

Trigger: user says **"draft user comms"**

Run this after `confirm publish` is complete.

If [USER_COMMS_URL] is blank, ask the user for a Notion page URL
before proceeding.

1. Read [GUIDE_FILENAME] — use exact feature names, step names,
   and UI copy from the guide. Do not paraphrase.
2. Read the PRD at [PRD_URL] — confirm feature scope, segment
   names, and rollout phases.
3. Read the user segments at [USER_SEGMENTS_URL] — confirm tone
   and reading level for each segment.

4. Draft the following for each rollout phase:

   **Phase 1 — [SEGMENT_1_NAME] · [SEGMENT_1_PHASE]**

   Push notification (max 60 characters):
   Announce the feature. Plain language. No jargon.

   In-app banner (1–2 sentences):
   Explain what the feature does and where to find it.
   Written for the reading level of [SEGMENT_1_NAME].

   First-use tooltip (1 sentence):
   Shown on first open of the feature. Orient the user in one line.

   **Phase 2 — [SEGMENT_2_NAME] · [SEGMENT_2_PHASE]**

   Push notification (max 60 characters):
   Announce the feature to the broader audience.

   In-app banner (1–2 sentences):
   Explain what the feature does and where to find it.

   First-use tooltip (1 sentence):
   Shown on first open of the feature.

5. Write all drafts to [USER_COMMS_URL] using the Notion MCP tool
   (replace_content). Structure the page as:

   ---
   ## Phase 1 — [SEGMENT_1_NAME] · [SEGMENT_1_PHASE]
   *For review. Do not publish without sign-off.*

   **Push notification**
   [draft]

   **In-app banner**
   [draft]

   **First-use tooltip**
   [draft]

   ---
   ## Phase 2 — [SEGMENT_2_NAME] · [SEGMENT_2_PHASE]
   *For review. Do not publish without sign-off.*

   **Push notification**
   [draft]

   **In-app banner**
   [draft]

   **First-use tooltip**
   [draft]
   ---

   Print: [AGENT] ► Writing comms drafts to Notion...

6. Print:
   [AGENT] ► Comms drafts saved — ready for review
   [AGENT] ► [USER_COMMS_URL]

7. Run the self-review loop (see below).

8. Run the human review gate (see below) — saves comms_review.MD.

**STOP. Do not proceed to any other command.**

### Writing rules
- All copy must be grounded in the guide and PRD — no invented claims
- No technical language
- Sentences under 20 words
- [SEGMENT_1_NAME] copy: read as if you are that user — rewrite
  anything that would confuse or alarm them
- Never promise outcomes not confirmed in the PRD
  (e.g. response times, outcomes, or guarantees)

### Self-review loop — user comms

Score and iterate after writing all drafts.
Do not stop until score ≥ 90.

#### Scoring rubric

| Criteria | Points | How to check |
|---|---|---|
| All phases have all required copy types | 25 | Every phase has push notification, in-app banner, tooltip, and email |
| No technical language | 20 | Zero instances of: API, component, function, endpoint, backend |
| Sentence length ≤20 words | 15 | Recount every sentence — rewrite any over 20 words |
| No invented claims or promises | 25 | Every claim traceable to guide or PRD — nothing added |
| [SEGMENT_1_NAME] copy accessible | 15 | Read each Phase 1 piece as that user — flag anything confusing |

#### Loop instructions
Start an iteration counter at 1. Increment on each re-score.

1. Score all criteria
2. Print the scorecard:
   [AGENT] ► Iteration [counter] — Score: [total]/100
   [AGENT] ► Failing: [list criteria below threshold]
3. If score < 90: fix lowest-scoring criteria first, increment
   counter, re-write the Notion page, re-score. Repeat.
4. If score ≥ 90:
   Print: [AGENT] ► Comms complete. Final score: [N]/100 — Iterations: [counter]
   Proceed to the human review gate.

#### Hard limit
Maximum 5 iterations. If still below 90 after 5:
[AGENT] ► Max iterations reached. Score: [N]/100
[AGENT] ► Remaining issues: [list]

### Human review gate — user comms

Run immediately after the self-review loop passes.

#### Step 1 — Save comms_review.MD

Scan all drafted copy and collect every Accuracy, Tone, or Policy item.
Save to comms_review.MD in the project directory:

---
## ⚠ Items requiring review
*Resolve before creating Gmail drafts or sending.*

| # | Item | Segment | Source gap | Category |
|---|---|---|---|---|
| 1 | [item] | [segment] | [gap] | Accuracy / Tone / Policy |

*Total: [N] items — Iterations: [counter]*
---

After saving, print:
[AGENT] ► Review items saved to comms_review.MD

If zero items, do not create the file. Print instead:
[AGENT] ► No review items — comms_review.MD not created

#### Step 2 — Print the terminal checklist

─────────────────────────────────────────
HUMAN REVIEW REQUIRED — USER COMMS
─────────────────────────────────────────
ACCURACY (must resolve — blocks sending)
[ ] [item] — segment: [segment name]

TONE & VOICE (ops team review)
[ ] [item] — segment: [segment name]

POLICY (needs sign-off)
[ ] [item] — segment: [segment name]

Total items: [N] — Iterations: [counter]
Comms status: DRAFT — do not send
─────────────────────────────────────────

If zero items:
─────────────────────────────────────────
NO REVIEW ITEMS FLAGGED — Iterations: [counter]
Comms status: READY — proceed to create gmail drafts
─────────────────────────────────────────

#### Category definitions

**Accuracy — blocks sending**
- Any claim not traceable to the guide or PRD
- Any metric or number not present in a source
- Any feature behaviour described that is not confirmed in the codebase

**Tone and voice — ops team to review**
- Any sentence over 20 words
- Any instruction that might confuse [SEGMENT_1_NAME]
- Any copy that feels formal or alarming for the target segment
- Any email body longer than 3 short paragraphs

**Policy — needs sign-off**
- Any mention of what happens to submitted data
- Any promise to the user (e.g. response times, outcomes)
- Any reference to government agencies or authority figures
- Print a status line before every major step:
  [AGENT] ► [what you are doing]

---

## Action 6 — create gmail drafts

Trigger: user says **"create gmail drafts"**

Only run after `draft user comms` is complete and the user has
reviewed the Notion page. Never trigger automatically.

### Pre-flight checks
- credentials.json must exist in the project directory.
  If missing, stop and tell the user to complete the Google Cloud
  setup (Cloud Console → Gmail API enabled → OAuth Desktop credentials
  downloaded and renamed credentials.json).
- Python 3 and the following packages must be installed:
  google-api-python-client google-auth-httplib2 google-auth-oauthlib
  If missing, run:
  pip3 install google-api-python-client google-auth-httplib2 google-auth-oauthlib

### Human review gate — comms

Before writing or running any script, confirm the user has reviewed
the Notion comms page. Print this checklist and wait for explicit
confirmation:

─────────────────────────────────────────
COMMS REVIEW REQUIRED BEFORE CREATING DRAFTS
─────────────────────────────────────────
Review each item at: [USER_COMMS_URL]

[ ] Push notification copy — all phases
[ ] In-app banner copy — all phases
[ ] First-use tooltip copy — all phases
[ ] Email subject lines — all phases
[ ] Email body copy — all phases
[ ] ⚠ Review flags at bottom of page resolved or accepted

Type "comms approved" to proceed, or raise any changes first.
─────────────────────────────────────────

Do not proceed until the user types "comms approved".

### Steps

1. Read [USER_COMMS_URL] — load every segment section and its
   email subject + body. If the page is blank or has no email
   sections, stop and tell the user.

2. Write create_gmail_drafts.py to the project directory with the
   current email subjects and bodies pulled from [USER_COMMS_URL].
   Use this structure exactly — one entry in DRAFTS per segment:

   DRAFTS = [
     {
       "segment": "[segment name]",
       "subject": "[subject from Notion]",
       "body": "[body from Notion, plain text]",
     },
     ...
   ]

   The script must:
   - Authenticate via OAuth2 using credentials.json
     (scope: https://www.googleapis.com/auth/gmail.compose)
   - Save token.json after first auth so future runs skip the browser
   - Create one Gmail draft per entry with To blank
   - Print a summary of draft IDs on completion

   Print: [AGENT] ► Writing create_gmail_drafts.py...

3. Run the script:
   Print: [AGENT] ► Running create_gmail_drafts.py...

   python3 create_gmail_drafts.py

   On first run, a browser tab opens for Google OAuth approval.
   Tell the user to approve access and return to the terminal.

4. Print the output from the script verbatim, then print:
   ─────────────────────────────────────────
   GMAIL DRAFTS CREATED
   ─────────────────────────────────────────
   [ ] [subject] — draft ID: [id]
   ...

   Total: [N] drafts · To field is blank on all drafts
   Add recipients before sending.
   ─────────────────────────────────────────

**STOP. Do not proceed to any other command.**

---

## Error handling

Applies to all actions.

- Missing token: ask the user, do not proceed without it.
- Blank context field required by the current action: ask the user
  for the value, do not proceed without it.
- Any non-2xx from GitHub or GitBook: print the status code and
  full response body, then ask the user how to proceed.
- Never silently swallow errors.

## What is never pushed to GitHub or GitBook
- human_review.MD
- The ⚠ Items requiring review table
- Any internal agent log lines or metadata
