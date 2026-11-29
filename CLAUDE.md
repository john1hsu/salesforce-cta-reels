# Salesforce CTA Reels: daily run playbook

This repo holds short pixel-art reels that train John for the **Salesforce Certified Technical Architect (CTA) review board**, generated from [john1hsu/salesforce-knowledge-graph](https://github.com/john1hsu/salesforce-knowledge-graph). It is the board-prep sibling of [salesforce-reels](https://github.com/john1hsu/salesforce-reels) and uses the same engine, cast and checks. A daily scheduled run handles up to **20 reels**: it refreshes stale reels first, then spends the rest of the budget on new ones. Everything goes to `main` as **one combined commit** with one push, and only when every check passes. Read `SCHEMA.md` before writing.

The goal is **board readiness through fun**. The board does not ask for facts; it asks a candidate to choose, justify and defend a design under time pressure. So every reel teaches a decision: which option, why, what it costs, and what to say when a judge pushes back. A reel that only recites a feature has missed the point, and so has one that is funny but wrong.

## 1. Sync

```bash
git pull --rebase origin main
rm -rf .source && git clone --depth 1 https://github.com/john1hsu/salesforce-knowledge-graph .source/salesforce-knowledge-graph
pip install -r requirements.txt --break-system-packages -q
python3 scripts/validate.py          # the repo's own checks; must print OK; fix the repo first if not
```

## 2. Mark stale reels

```bash
python3 scripts/refresh.py mark-stale
python3 scripts/validate.py --source .source/salesforce-knowledge-graph    # must print OK
```

A reel goes stale when any of its source articles changed or was removed since the reel was verified. Always run `mark-stale` before validating against the source.

## 3. Pick this run's work

The budget is 20 reels per run (refreshed plus new). Repeat until it is used:

```bash
python3 scripts/generate.py pick --n 4
```

- `"mode": "refresh"` → do step 4a for every reel in `batch`, then pick again.
- `"mode": "generate"` → do step 4b for the `articles` listed, then pick again. Pick serves uncovered articles first, balances the seven board domains (`board_domains_so_far`), prefers patterns, anti-patterns, limits and concepts, and skips other certifications' pages.
- `"mode": "none"` → go to step 5.

Don't commit between picks.

## 4a. Refresh a stale reel

Read the reel file and the **current** version of each source article in full. Decide:

| Outcome | Command |
| --- | --- |
| Everything the reel says (narration and `board_line`) is still true per the article | `python3 scripts/refresh.py verify <id>` |
| A fact changed (new limit, renamed product, different recommendation) | Write one replacement reel to a JSON file (step 4b format), then `python3 scripts/refresh.py supersede <id> --input <file>` |
| The feature was retired, or the article is gone and nothing is left to say | `python3 scripts/refresh.py retire <id> --reason "<why>"` |

`verify` fails when a fact's evidence phrase is no longer in the article. If the fact still holds, supersede with a reel that quotes the new wording; otherwise supersede with the corrected fact.

## 4b. Write new reels

For each picked article, read the whole article (`.source/salesforce-knowledge-graph/<path>`), especially its "When to use it", "Limits and gotchas" and "Design guidance" sections: that is where the board material lives. You may **combine** it with up to two related articles from `can_combine_with` when a comparison makes a better reel (read those in full too, and list them in `sources`). Trade-off reels are often best as combinations. One reel per picked article is the norm; write a second only when the article holds two clearly different, equally good decisions.

Write the reels to a JSON file outside the repo (the scratchpad) in the `SCHEMA.md` input format, then:

```bash
python3 scripts/generate.py add --input <file>
```

`add` checks each reel and writes only the ones that pass. For a rejected reel, fix what the message says and add it again once; if it fails a second time, drop it and move on.

### Choosing the board domain

Every reel trains exactly one of the seven CTA review board domains, set in `board_domain`: `system-architecture`, `security`, `data`, `solution-architecture`, `integration`, `development-lifecycle`, `communication`. Pick gives a `suggested_board_domain` from the article's graph domain; override it when the decision clearly belongs elsewhere (an environment strategy or testing strategy is `development-lifecycle`; a data migration strategy is `data`; org strategy and large data volumes are `system-architecture` or `data`; presenting, governance, stakeholders and the board itself are `communication`).

### Choosing the style

| Style | What it trains | Rule the checks enforce |
| --- | --- | --- |
| `tradeoff` | When to pick A over B, and what each costs | A `sign` naming both options with `VS`, e.g. `CDC VS PE` |
| `defend` | Answering a judge's challenge with a justified choice | Juno (`juno`) speaks a challenge, then another character answers as speaker in a later beat |
| `trap` | A common board mistake or anti-pattern, and the fix | A `TRAP` sign on the mistake and a later sign containing `FIX` or `INSTEAD` |
| `myth` | A misconception the article corrects | A `MYTH` sign and a later `FACT` or `BUSTED` sign |
| `fact` | A limit, number or rule worth having ready at the board | none |

`styles_so_far` shows the mix. Lean on `tradeoff`, `defend` and `trap`, since that is what the board rewards; use `fact` for limits and numbers worth quoting.

### The board line

Every reel has a `board_line`: one sentence (20–140 characters) John could say aloud to the judges, in the first person where natural ("I'd use…, because…"). It is the reel's takeaway, and the last beat should land on the same idea. It is a factual claim like any other: everything it asserts must be covered by the reel's `facts`.

### Writing a good reel

- **Setup and punchline.** Open with a hook in the first beat (a requirement, a judge's question, a tempting shortcut), build for two or three, and land the last beat on the decision worth remembering.
- **One decision per reel.** 15–20 seconds is about 38–50 words. Cut everything that isn't the decision, its reason, or the joke.
- **Board-level depth.** Assume an experienced architect is watching. Name the deciding factor and the cost of the choice; skip beginner definitions.
- **Grounding.** Every factual claim, in the narration and the board line, comes from the source article and has a `facts` entry with a word-for-word evidence phrase. No facts from memory, even true ones. Scenarios, jokes and what characters do are invention and need no evidence, but they must never imply something false about the product or the exam.
- **Numbers.** State limits exactly as the article does. Spell a number out in `say` when that is how it should be heard, and put the digits on a `sign`.
- **Write for the ear.** The narrator is one synthetic voice reading `say` aloud. Short sentences. Avoid symbols, code and abbreviations it would mangle.
- **Show it.** Every beat stages something: who is on screen, what they do, a prop, an effect. The `review-board` backdrop, the `scales` prop (for trade-offs) and the `hourglass` (for the board clock) were made for this repo; use the other backdrops too so the feed doesn't feel like one room.
- **Use the cast.** `library/cast.json` gives each character a personality and running gags. Archie is usually the candidate, Juno the judge, Penny brings the requirement, Dex the over-engineered answer, Ada the simple one, Gus the limit, Bolt the literal-minded agent. Keep them in character and reuse the gags, but every reel must make sense on its own: the feed is shuffled, so no storylines or "last time".
- **Tone varies**: dry, silly, warm. Never mean, including to Juno: judges are fair and the board is passable. No jokes at the expense of any group of people, no real people, no real companies as villains, no exam case companies, no real or leaked board scenarios, and never Salesforce's own mascots or characters.
- **No copying.** Don't lift sentences from the article into `say`; tell it your own way. No song lyrics, film quotes or known characters.

### Growing the library

Add to the library when a reel needs something it lacks, in the same commit. Keep it purposeful: reuse before adding.

- **Prop** (`library/props.json`): a small sprite as character rows with a palette. Keep it readable at a glance: bold shapes, a dark outline colour, 2–5 colours.
- **Backdrop** (`library/backdrops.json`): layers on a 180×320 canvas with `ground` at 232. Start the sky at `y: 0` and run the floor to the bottom so it stretches on tall phones.
- **Cast member** (`library/cast.json`): only when a recurring role is missing and would be used again (at most one new character per run). Give them a name, role, personality and one or two gags, original and friendly. Add them to the cast table in `README.md`.

Run `python3 scripts/validate.py --no-render && node scripts/render_test.js` after any library change.

## 5. Validate, build, commit, push

```bash
python3 scripts/validate.py --source .source/salesforce-knowledge-graph    # fact, duplicate, length, board and render checks
python3 scripts/build_index.py
git add -A
git commit -m "<message>"
git pull --rebase origin main && git push origin main
```

- Make **one** commit for the whole run and push it once. Subject: `reels: refresh <r>, +<n> reels from <k> articles` (drop the part that is zero). In the body, one line per reel: `cr-000123: added (integration, tradeoff) <title>` / `verified` / `superseded by cr-000130` / `retired: <why>`, plus a line for each library addition.
- If validation fails on a new reel, fix it once; if it still fails, delete just that reel's file and carry on, so the final commit always validates. Report dropped reels in the run output.
- If the push is rejected, `git pull --rebase origin main`, re-run `build_index.py`, amend that same commit, and push once more.
- If nothing changed, stop without committing.

## Don'ts

- Don't handle more than 20 reels a run, or write more than 2 new reels from one article in a run.
- Don't delete reel files, reuse an id, or hand-edit `index/` or `coverage/`.
- Don't commit `.source/`, and never commit to, push to or open issues on the source repo.
- Don't commit if validation fails, and don't rewrite pushed history.
