# Reel schema

A reel is one JSON file, `reels/<board_domain>/cr-000123.json`, that the app plays as a 15–20 second pixel-art scene with narration. `<board_domain>` is the CTA review board domain the reel trains. The job writes only the **input fields**; `scripts/generate.py add` fills in the rest.

## Input (what you write)

```json
{"reels": [{
  "title": "Raw changes or a curated message",
  "style": "tradeoff",
  "board_domain": "integration",
  "board_line": "Change Data Capture for raw record replication with no code; a platform event when the payload is a curated business message.",
  "backdrop": "mailroom",
  "sources": ["articles/integration/change-data-capture.md"],
  "beats": [
    {"say": "Penny wants every account change sent to the warehouse.",
     "actors": [{"id": "penny", "x": 25, "anim": "enter-left"}, {"id": "archie", "x": 75, "flip": true}],
     "props": [{"id": "database", "x": 52}], "sfx": "blip"},
    {"say": "Need a curated business message, only for records that qualify? A custom platform event.",
     "speaker": "archie",
     "actors": [{"id": "archie", "x": 70, "flip": true, "anim": "talk"}],
     "props": [{"id": "scales", "x": 48, "y": 30, "anim": "bob"}],
     "sign": "CDC VS PE", "sfx": "coin"}
  ],
  "facts": [
    {"claim": "A custom platform event is preferred for a business-level message or a curated payload.",
     "source": "articles/integration/change-data-capture.md",
     "evidence": "a business-level message, a curated payload, or to publish only records that meet criteria"}
  ]
}]}
```

| Field | Rules |
| --- | --- |
| `title` | 8–70 characters, unique. Internal name; never shown. |
| `style` | `tradeoff` (A vs B), `defend` (answer a judge's challenge), `trap` (board mistake and its fix), `myth` (myth busting), `fact` (a limit or rule worth quoting). |
| `board_domain` | One of `system-architecture`, `security`, `data`, `solution-architecture`, `integration`, `development-lifecycle`, `communication`. |
| `board_line` | The one sentence to say to the judges, 20–140 characters. Covered by `facts` like the narration. |
| `myth` | Myth reels only: the false belief, 10–160 characters. |
| `backdrop` | An id from `library/backdrops.json`. |
| `sources` | 1–3 article paths in the knowledge graph. The first is the primary one: it gives the corner label. |
| `beats` | 3–7. Together the narration must run **15–20 seconds** (about 38–50 words). |
| `facts` | 1–4. One per factual claim the narration makes. |

### Beat

| Field | Rules |
| --- | --- |
| `say` | The narration and caption: 2–26 words, at most 170 characters, no URLs. Write numbers the way they should be spoken ("one hundred", not "100") unless the digit reads better on screen; the narrator reads this text aloud. |
| `speaker` | Optional cast id. That character's mouth moves. There is one narrator voice, so make clear in the words who is talking. Must be on screen. |
| `actors` | Up to 3: `{"id", "x", "anim", "emote", "flip", "scale"}`. `x` is 0–100 across the screen (default 50). `flip: true` faces left. |
| `props` | Up to 4: `{"id", "x", "y", "scale", "anim", "flip"}`. Leave `y` out to stand the prop on the ground; otherwise 0–100 down the screen. `scale` 1–8 (default 3). |
| `sign` | Optional on-screen pixel sign, 1–18 characters, e.g. `"SOQL: 100"`. Digits belong here. |
| `fx` | `none shake flash confetti rain sparkle alarm dark snow` |
| `sfx` | `none blip coin jump error powerup rimshot fanfare whoosh boing zap` |

Every beat needs at least one actor or prop.

- Actor `anim`: `idle talk enter-left enter-right exit-left exit-right jump shake cheer spin sulk run float faint nod`
- Actor `emote`: `! ? ... heart idea sweat anger zzz star`
- Prop `anim`: `none bob spin drop pulse fly-left fly-right grow shake rise`

These lists live in `app/engine.js`; the checks read them from there.

### Fact

`claim` says what the reel asserts (10–220 characters). `source` is one of the reel's source paths. `evidence` is a **4–15 word phrase copied word for word from that article** (its body or summary). The fact check fails if the phrase is not there, so a reel can only state what its article states.

### Style rules

- **tradeoff**: some beat's `sign` names the two options with the word `VS`, e.g. `"CDC VS PE"`.
- **defend**: Juno (`juno`, the review board judge) is the `speaker` of a beat that challenges the design, and a later beat has another character as `speaker` answering it.
- **trap**: the beat that falls into the mistake carries a `sign` starting `TRAP`, and a later beat a `sign` containing `FIX` or `INSTEAD`.
- **myth**: see below.

### Myth reels

The beat that states the myth carries a `sign` starting `MYTH`, and a later beat carries a `sign` containing `FACT` or `BUSTED`. The false claim is never left standing, and `facts` covers the true version.

## Stamped by the scripts

`id`, `topics` (`[board_domain]`, what the feed learns on), `graph_domains` (the sources' knowledge-graph domains), `cast` (who appears), `sources` (path, id, title, domain, release, blob hash), `source_commit`, `verified_release`, `created`, `status` (`active`, `stale`, `superseded`, `retired`), and `supersedes` / `superseded_by` / `retired_reason` / `verified`.

## Library

The pixel art lives in three files the job may extend. The render test draws every item, so a broken sprite fails validation.

**`library/cast.json`** — characters are drawn from a spec, not a bitmap:

```json
{"id": "ada", "name": "Ada", "role": "Salesforce admin", "personality": "…", "gags": ["…"],
 "kind": "human", "hair": "bun", "hairColor": "#2b1d16", "skin": "#c98d62",
 "shirt": "#3b82c4", "pants": "#2d3550", "accessories": ["mug"]}
```

- `kind`: `human` or `robot` (robots take `body`, `eye`, `trim` colours instead).
- `hair`: `short long bun spiky bald curly ponytail`
- `accessories`: `glasses headset tie cap whistle mug cape badge bowtie scarf hardhat crown` (optional colours: `tie`, `scarf`, `hat`, `cape`)

**`library/props.json`** — small sprites as rows of characters, `.` is transparent, each other character is a colour in `palette`. 3–24 rows and columns, at most 12 colours, all rows the same width.

**`library/backdrops.json`** — a `ground` y position (190–250; characters stand on it, 232 is standard) and `layers` drawn in order on a 180×320 canvas: `rect grad checker stripes bricks stars hills prop window sun skyline`. Layers that touch the top or bottom edge stretch on tall phones, so start the sky at `y: 0` and run the floor to `y + h = 320`.
