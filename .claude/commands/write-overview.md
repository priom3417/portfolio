Write the product overview from my idea, one small part per session. $ARGUMENTS

`$ARGUMENTS` is the path of the markdown file where I wrote my idea. If it is empty, use `docs/00-product/idea.md`. If that file does not exist either, stop and ask me for the path. My idea can be rough notes, in any language.

This runs before `/start-project`. Its only output is `docs/00-product/overview.md`. The work is split into small parts. Do ONE part per run, then stop, so I can start the next part in a new session. All progress is saved in my idea file, so nothing is lost between sessions.

**Rules**
- Never invent a requirement, a business rule, a price, a limit or a technology choice. If my idea does not say it, ask me. You may recommend an option, but I decide.
- Do not put technology choices in the overview. If I mention one, keep it out and note it under "Technology notes" in the progress area, for stage S3 of `/start-project`.
- Never change or delete what I wrote in my idea file. Write only below the progress marker (see "Progress area").
- Ask in rounds, not one question at a time. Each round: at most 8 questions, the most important first, each one short and specific. Give your recommended answer next to a question when you have one, so I can reply "ok".
- Keep asking round after round until every section of this part is clear. "I don't know yet" is a valid answer: record it as `deferred`, and do not ask about it again.
- Write the agreed text in English. Reply to me in the chat language named in `CLAUDE_template.md` (`CLAUDE.md` if it exists).
- Never use anything in an `archive/` folder. Do NOT write any application code.
- Stay inside the current part. Do not ask about other parts. If I mention something for another part, save it under "Notes for later parts".

**Parts**

| Part | Sections | Notes |
|---|---|---|
| P1 | Product facts table, §1 core concept, the list of capabilities | The capability list is names only, one line each. It decides parts P5.x |
| P2 | §2 problem, §3 users and account rules | |
| P3 | §4 surfaces, platform, language, notifications | |
| P4.n | §5.n, one part per capability, and the last one is the Admin Portal | Created from the list made in P1 |
| P5 | §6 revenue model | |
| P6 | §7 boundaries, §8 success metrics | |
| P7 | §9 release scope, §10 deferred decisions, §11 vision | Every capability of §5 must be in MVP, Next or Later |
| P8 | Final: put the parts together into `overview.md` | No new questions, except for conflicts |

Order: P1, P2, P3, then each P4.n, then P5, P6, P7, P8. If P1 shows that a part does not apply (for example a product with no payments), mark it `n/a` after I agree.

**Progress area**

Add this to the end of my idea file in the first run, and keep it up to date. Everything above the marker is mine.

```
<!-- write-overview: progress. Written by Claude, keep this marker. -->
## Progress
| Part | Status | Date |
(one row per part: not started / in progress / done)

## Section status
| Section | Status | What is still needed |

## Agreed text
(one subsection per section, e.g. "### §1 Core concept". The final English text, ready to copy into overview.md, in the structure of overview_template.md)

## Deferred decisions
## Technology notes
## Notes for later parts
```

**Status of a section**

- `clear` — it meets its test below, and nothing in it conflicts with another section.
- `deferred` — I said "I don't know yet" or "later". It goes to §10. Never ask about it again.
- `unclear` — I said something, but it fails its test (vague, partial, or conflicting).
- `missing` — I said nothing about it.
- `n/a` — it does not apply to this product, and I agreed.

Tests for `clear`:
- Product facts: type, model, users, market, currency, and UI languages with the default are all named.
- §1: 5–8 points that say what the product is, what it is NOT, what the user always controls, and what must never happen.
- §2: the problem, who has it, and how people solve it today.
- §3: each user group with its key needs, and each account rule (sign-up, structure, roles, login, email verification, limits, deletion) answered or `deferred`.
- §4: every surface has an audience and a purpose; platform, language and notifications are named.
- §5.n: the capability has its steps, its rules (value, and who can change it), and its unusual cases (empty, expired, deleted, not allowed, failed). The Admin Portal says what the admin can and can never do.
- §6: plans, plan ↔ feature mapping, prices or limits, credits, gateways, renewal and refunds are each answered or `deferred`.
- §7: the things the product will not do that I named, each with its reason.
- §8: at least one measurable metric, and what it tells us.
- §9: the MVP is the smallest useful and sellable product, and every capability from §5 is in MVP, Next or Later.
- §10: every `deferred` point is listed.
- §11: the direction and priorities in a few years.

**Steps of one run**

1. Read my idea file, including the progress area if it exists, and `docs/00-product/overview_template.md`. If `docs/00-product/overview.md` already exists, stop and ask whether to replace it.
2. If there is no progress area yet, create it, with all parts "not started". Then start P1.
3. Otherwise take the first part that is not `done` (continue it if it is `in progress`). Tell me which part it is, in one line, and what was done before.
4. Read my idea and the "Agreed text" of earlier parts. Show a short summary of what you understood for this part (2–4 lines) and the status of its sections. Then ask round 1.
5. After each answer round, update the status of the sections, and save the agreed text and the status table into the progress area right away, so a closed session loses nothing. Ask the next round only about sections that are `missing` or `unclear`, and about points in conflict with another point (say which two points conflict). For a capability, dig into the unusual cases: empty, expired, deleted, not allowed, failed.
6. When no section of this part is `missing` or `unclear`, and no conflict is left, show me the agreed text of this part and ask me to confirm. After I confirm, mark the part `done` with today's date.
7. Stop. Do not start the next part. Tell me which part is next, and that I should open a NEW session and run `/write-overview` again.

**P1 extra:** after the capability list is agreed, add one part P4.n for every capability, plus P4.admin for the Admin Portal, to the Progress table.

**P8 (final run)**
1. Check all "Agreed text" together for conflicts between parts (say which two points conflict) and for capabilities missing from §9. Ask me only about those.
2. Copy `overview_template.md` to `docs/00-product/overview.md`. Replace `{{PROJECT_NAME}}`, put the agreed text into the structure (do not add, remove or soften a rule), keep the section numbers, delete the help comments and every row or section that does not apply, set `updated` to today's date. Put each deferred point in §10.
3. Stop and report: the file is ready, what I should check, the deferred points, and the "Technology notes". Do NOT commit. Tell me the next step is to review `overview.md`, then run `/start-project`.
