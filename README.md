# ポケカ Events

A two-tab board with a LINE alert behind each tab:

- **Tonamel** — event listings across 晴れる屋2 stores on
  [Tonamel](https://tonamel.com), with shared K/R marks you and a friend tick off.
- **X** — posts from watched X accounts (restock and lottery alerts), filtered
  the same way.

Both push a **LINE message only for genuinely new items matching your filters**,
and each tab has its own rules, colours and keywords.

## How it works

```
Cloudflare Cron (every 5 min)
  │
  ├─ at :10 and :40 ──▶ GitHub Actions             Cloudflare Worker            LINE
  │                     Playwright opens each ──▶  dedupe vs. seen     ──push──▶ group
  │                     store page, captures       filter by rules               ▲
  │                     its events                 store for the board           │
  │                                                     │                        │
  └─ every run: Worker calls the X API ──────────▶ dedupe vs. since_id ──push────┘
                                                        │
                                                   /events  ← board, both tabs
                                                   /line    ← paste a link in chat to pin
```

Tonamel needs a real browser (its API refuses non-browser callers), so that
half runs on GitHub Actions. X is a plain authenticated HTTPS call, so the
Worker does it itself on a **Cloudflare Cron Trigger**.

The same cron also **starts the Tonamel workflow** every 30 minutes, through
GitHub's API. GitHub's own `schedule:` can't be relied on here: on a free
public repo it runs scheduled jobs only when it has spare capacity, and in
practice managed about **3 runs a day of the 48 asked for**, 6–12 hours apart.
It also switches schedules off after 60 days without a commit. A run started
through the API is queued at once. The workflow keeps its schedule as a
fallback, so polling carries on (slowly) if the token is missing or expires.

Nothing runs on your machine and nothing needs a subscription: the Worker runs
on Cloudflare's free tier, and Actions is free and unmetered **for public
repos**. Keep this repo public — on a private repo Actions is metered (2,000
free minutes/month) and 30-minute polling burns that in about two weeks, after
which every run fails with no runner until the 1st of the next month.

## Files

| Path                     | What it is                                             |
| ------------------------ | ------------------------------------------------------ |
| `scripts/poll.mjs`       | The poller — opens each store, extracts events, posts   |
| `scripts/stores.json`    | Which stores to watch                                   |
| `.github/workflows/poll.yml` | The poll job — started by the Worker every 30 min, schedule as fallback |
| `src/index.js`           | The Worker — dedupe, filter, LINE push, both board tabs   |
| `config.json`            | Committed filter rules, both tabs (overridable in the UI) |
| `wrangler.toml`          | Worker config + KV binding                               |
| `apps-script/Code.gs`    | The original Apps Script relay (historical reference)    |

## Capture: three ways in, in order

Tonamel is a JS-rendered SPA whose GraphQL API returns **403 to non-browser
callers**, so `poll.mjs` drives a real Chromium and tries, in order:

1. **Intercept the page's own API response** — the SPA's request succeeds where
   ours is refused, and carries entry deadlines and entrant counts.
2. **Issue the GraphQL request from inside the page** — same data if allowed.
3. **Scrape the rendered DOM** — titles, links and dates only.

Each run logs which path it used, plus how many events had dates and deadlines.

Each store gets **one retry** before it counts as failed — these are usually a
slow page or a dropped response, and a second attempt costs nothing since we
drive our own browser. The run then exits on what it actually achieved: green
if any store captured, **red only if every store failed**. A partial capture
raises a GitHub warning naming the stores (so does a store that returns zero
events), because one flaky store failing the whole run just teaches you to
ignore red runs.

## Adding a store

Add an entry to `scripts/stores.json` and push:

```json
{ "name": "晴れる屋2 events @ 大宮", "org": "QB6TF", "game": "pokemon_card" }
```

`org` is the id in `tonamel.com/organization/<org>?game=<game>`. The `name` is
the key for the board and stored state — **don't rename an existing store**, or
it re-baselines and shows up twice.

## The X tab

Watches up to five X accounts and lists their posts newest-first, tinted by
whichever rule they match — the same mechanism as the event rules, with its own
separate keyword set. Click **⚙ Filters** while the X tab is open to edit the
handles and rules; the drawer follows whichever tab you are on.

**Must also contain** is a narrowing gate across the whole tab: when set, a
post has to contain one of its keywords *and* match a rule. Use it to pin the
feed to your area — `秋葉原` keeps the 抽選/先着 rules but drops every other
branch. Comma-separate to allow several (`秋葉原, 池袋`); any one satisfies it.
Leave it empty and nothing is restricted. Ignore keywords still win over
everything.

```
           require            rules              result
   秋葉原ヨドバシ 抽選販売      ✓  秋葉原          ✓  抽選     →  alert
   千葉ヨドバシ 抽選販売        ✗                ✓  抽選     →  no alert
   秋葉原ヨドバシ 通常入荷      ✓  秋葉原          ✗          →  no alert
```

**Only matching posts are pushed to LINE.** That is the point of the filter
here: a busy restock account can out-post the free LINE quota on its own (200
pushes/month, shared with the event alerts), so keep the rules tight. Everything
captured still reaches the tab whether or not it matched — untick *matches only*
to see the rest.

Costs: X bills **$0.005 per post read**, with no subscription or minimum. Polling
uses `since_id`, so a quiet account returns no posts and costs nothing; a busy
one at ~15 posts/day is roughly **$2/month**. Retweets and replies are excluded
at the API so you are never billed for them.

Each alert leads with the **post's own time in JST**, so a queued or delayed
push can't be mistaken for a fresh drop — if it says 20:07 and it's 20:40, the
box is long gone.

One-time setup: create an X developer app, then add its bearer token as the
`X_BEARER_TOKEN` secret in Cloudflare. Until that exists the tab says so and the
cron does nothing. The first poll is a **baseline** — it records where the
timeline is without alerting, so you don't get a wall of history.

## The event board (`/events`)

One chronological list: upcoming events plus today, with older ones folded into
a **Past events** section. Columns are sortable (click a header) and there's a
search box and a store/category picker. On a narrow screen the table scrolls
sideways rather than dropping columns — drag to reach Store, Spots and Entry 〆.

- **K / R marks** are saved about half a second after you stop clicking, not on
  every click — all marks share one KV key and KV accepts one write per second
  per key, so cycling a cell five times would otherwise be rejected. A
  collision retries itself once; only a second failure says anything.
- **K / R marks** cycle through six states: empty (undecided) → pink ✓
  (entered) → blue ● (waiting list) → green ★ (won) → dark red ✕ (lost) → grey
  − (not entering). Stored server-side, so both of you see the same state from
  any device. Each header sorts by that person's state in that order, undecided
  first and passed-over events last.
- **Entry 〆** shows when registration closes — pink within 3 days, **red once
  it has passed**.
- **Spots** shows entrants/capacity, refreshed at most hourly per store (see
  [the KV write budget](#the-kv-write-budget)). New events, dates and
  deadlines update on the next poll.
- **📌 Pinned** rows come from the LINE chat (below).
- **Colour swatches** at the top are one per filter rule, all on by default —
  click one to hide that rule's events. The choice is remembered per browser.

## Changing filters

Click **⚙ Filters** at the bottom of the board. Filters are a list of **rules**,
each with its own highlight colour:

| Field | Meaning |
| ----- | ------- |
| keywords | comma-separated; a title containing any of them matches this rule |
| colour | row tint + left border for events matching this rule |
| Must also contain | global AND gate (X tab) — a post needs one of these *as well as* a rule |
| Ignore if title contains | global — always wins over every rule |

An event alerts if it matches **any** rule and no ignore keyword. Saving writes
an override into KV that takes precedence over `config.json` and applies
immediately — the board re-colours on save, and alerts use the new rules on the
next capture.

> Matching is literal substring. `学生以下限定` covers 小学生以下限定 and
> 中学生以下限定 but **not** 高校生以下限定 (that word is 高+校生+以下限定) —
> use `以下限定` to catch every age-restricted variant.

Committed defaults live in `config.json`:

```json
{
  "rules": [
    { "label": "スタートデッキ", "include": ["スタートデッキ"], "color": "#3b82f6" },
    { "label": "開封", "include": ["開封"], "color": "#FF4D9D" }
  ],
  "exclude": ["学生以下限定"],
  "minChars": 1,
  "x": {
    "accounts": ["BEEEEF999"],
    "rules": [
      { "label": "抽選", "include": ["抽選"], "color": "#1D9BF0" },
      { "label": "先着", "include": ["先着"], "color": "#FF4D9D" }
    ],
    "require": ["秋葉原"],
    "exclude": ["抽選結果", "当選発表"]
  }
}
```

The `x` block seeds the X tab and follows the same rules; it is stored
separately (`config::x`) so saving one tab's filters never touches the other's.

## Pinning links from the LINE chat

Paste any link into the group — optionally with a note and a date — and the bot
pins it to the board and replies to confirm:

```
シティリーグ抽選 締切7/26 https://example.com/raffle
```

The note becomes the title and the date becomes its deadline (`7/26`, `締切8/2`,
`8月2日`, `2026/8/2` all parse; the year is inferred). **Replies are free** — they
don't consume the monthly push quota, so this works even when alerts are capped.

One-time setup: add the `LINE_CHANNEL_SECRET` secret in Cloudflare, then in the
LINE Developers Console set the webhook URL to `https://<your-worker>/line` and
enable **Use webhook**.

## Alerts and the LINE quota

The free LINE Messaging API plan allows **200 pushes/month**. When it runs out
the Worker logs `LINE FAILED (429)` and **leaves those events unseen so they
retry on the next capture** — nothing is lost, it just waits for the reset.
Everything still reaches the board meanwhile.

## How much history is kept

Each store keeps up to **1500 events**. That is not a storage limit — a 25 MiB
KV value would hold ~90,000 — it is CPU: the Worker re-parses the whole blob on
every poll, and free-tier Workers get 10ms CPU per request (1500 records is
~4ms). Raise `EVENT_CAP` if you move to a paid plan.

When a store is over the cap, eviction protects what you would actually miss:
anything either of you has marked, and anything still upcoming. Only unmarked
past events are dropped, oldest **event date** first — ranking by event date
rather than capture time keeps the choice stable, since a dropped event that
reappears in a later capture would otherwise look new and churn the list.

## The KV write budget

The free plan allows **1,000 KV writes a day** for the whole Cloudflare
account (every namespace shares it), reset at 00:00 UTC, and that is the
scarcest resource here — scarcer than storage, CPU or the X API. Exhausting
it makes every write fail at once: checkmarks return 503, and the capture
webhook answers non-200 so the Actions run goes red. If several things break
together late in the UTC day, check this first. Cloudflare emails a warning at
50%.

The rule that keeps it affordable at 48 polls a day: **a poll that finds
nothing new writes nothing.** An idle day costs about **30 writes**, and
anything above that is something real happening:

| Source | Writes/day | Note |
| ------ | ---------- | ---- |
| Tonamel diag (idle) | ~28 | 7 stores × ~4 — an identical "No new" is rewritten at most every 6 h |
| X cron + Tonamel trigger (idle) | ~4 each | the same 6-hour collapse |
| A store's event list | 0 idle | written only when the board would show something different |
| …entrant counts moving | ≤ 24 per store | spots-only changes written at most hourly |
| …a new event, date or deadline | 1 each | written on the next poll |
| A LINE alert | ~2 | the seen-set and its diag entry |
| A checkmark | 1 | coalesced, so cycling a cell is one write, not five |

Rules that keep it there, all of which matter:

- `upsertStoreEvents` compares the capture with what is stored and skips the
  write when nothing the board shows has changed. It used to rewrite every
  store on every poll to bump a `lastSeen` nothing read.
- Entrant counts move all day on an open event, so a spots-only change is
  written at most once an hour per store (tracked in the value's KV metadata).
  The latest count is never lost — the next capture carries it.
- `logDecision` does not rewrite an identical message for the same source
  within 6 hours, so an idle source's time on `/health` can be up to 6 hours
  old. Anything different is written at once.
- The X cron does not rewrite `x::since::<handle>` when it hasn't moved.
- There is no capture lock. Distill needed one; the poller posts one store at
  a time and the workflow never overlaps itself.

Before these, an idle day at a 30-minute cadence would have cost about
**900 writes** from Tonamel alone (7 stores × 3 writes × 48 runs, less a few
collapsed diag lines) — over the limit once the rest of the account is added.

## Diagnostics (`/health`)

`GET /health` returns the last 50 decisions, newest first — `Baseline`,
`No new`, `Sent 3: …`, or `LINE FAILED (429): …`. This is the first place to
look when an alert didn't arrive. X decisions appear there too, under
`@handle`. Two endpoints help when something looks wrong (both PIN-gated when
`BOARD_PIN` is set):

- `GET /x/poll` runs the X watch immediately instead of waiting for the cron.
- `GET /tonamel/poll` starts the Tonamel workflow now and returns GitHub's
  answer — `{"ok":true}` means the token works. Its outcome also appears on
  `/health` as `Tonamel trigger`.
- `GET /line/test` pushes a test message, to separate "LINE is broken" from
  "nothing matched yet". It spends real quota — and a group push costs one
  message per member — so it is capped at 8/day with a 60-second cooldown.

## Custom domain

Add it as a **Custom Domain** on the Worker (Settings → Domains & Routes →
Add → Custom Domain), not as a hand-written DNS record: Cloudflare creates the
record and cert itself, and a manual CNAME to `*.workers.dev` is refused
(Error 1014). The domain must be in your Cloudflare account.

A custom domain maps the whole hostname to the Worker, so a bare visit to the
root redirects to `/events`; captures (POSTs, or GETs carrying `text`) are
unaffected. Afterwards repoint the `WEBHOOK_URL` repo secret and, if chat
pinning is set up, the LINE webhook URL.

## Deploying

The Worker auto-deploys from this repo (Cloudflare → Workers → connected to
Git). Secrets live in **Worker → Settings → Variables and Secrets**:

| Secret | Purpose |
| ------ | ------- |
| `LINE_TOKEN` | LINE Messaging API channel access token |
| `GROUP_ID` | LINE group/user id to push to |
| `LINE_CHANNEL_SECRET` | verifies `/line` webhook signatures (chat pinning) |
| `X_BEARER_TOKEN` | X API v2 bearer token — powers the X tab; unset = tab idle |
| `GH_DISPATCH_TOKEN` | starts the Tonamel poll every 30 min; unset = GitHub's own (sparse) schedule |
| `BOARD_PIN` | *optional* — required to change marks, filters or pins |

The poller needs one repo secret, `WEBHOOK_URL`, pointing at the Worker.

### Setting up `GH_DISPATCH_TOKEN`

1. GitHub → your avatar → Settings → Developer settings → Personal access
   tokens → **Fine-grained tokens** → Generate new token.
2. Repository access: **Only select repositories** → this repo.
3. Permissions → Repository permissions → **Actions: Read and write**.
   Nothing else; Metadata (read) is added automatically.
4. Pick the longest expiry you're comfortable with. When it lapses, polling
   falls back to GitHub's schedule and `/health` shows `Start failed (401)`.
5. Save it as the `GH_DISPATCH_TOKEN` secret on the Worker, then open
   `/tonamel/poll` to check — `{"ok":true}` and a new run in the Actions tab.

When `BOARD_PIN` is set, the first save of a session returns 401 and the board
reveals a **PIN field above the filter drawer**; enter it once and it is
remembered in that browser. Reads are never gated, so the board still loads
for anyone. `GET /events/pin?pin=…` is the check behind that field — it
validates and changes nothing.

**`BOARD_PIN` matters on a public repo.** The Worker URL appears in the commit
history, so anyone who finds it could otherwise edit your filters (which drive
the LINE alerts) or delete pinned links. With the secret set, reads stay open
and writes need the PIN — the board asks once per browser and remembers it.
Leave it unset and the board behaves exactly as before. The capture webhook is
never gated, so the poller keeps working either way.

From a checkout you can also run `npm run deploy`, `npm run dev`, or
`npm run tail` (live Worker logs).

## Resetting state

State lives in KV (Cloudflare → Storage → KV → `mew-state`):

| Key | Holds |
| --- | ----- |
| `linked::<store>` | URLs already alerted on — delete to re-baseline that store |
| `events::store::<store>` | The board's event records (capped at 1500 each) |
| `events::custom` | Chat-pinned links |
| `events::marks` | K/R checkmarks |
| `config::override` | Event filters saved from the board (delete to fall back to `config.json`) |
| `config::x` | X filters and watched handles (same fallback) |
| `posts::x::<handle>` | Captured posts for the X tab (newest 600 each) |
| `x::since::<handle>` | Newest post id already pulled — delete to re-baseline |
| `x::pending::<handle>` | Matched posts whose LINE push failed, awaiting retry |
| `x::uid::<handle>` | Cached handle → numeric id, so we look it up once |
