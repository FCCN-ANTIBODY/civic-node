# Open questions (the constellation)

Deliberately-deferred design problems for the whole `*.anecdote.channel` constellation —
Atlas, Tell, and the data-pile — gathered here, on the workspace that operates them. Set
aside, not forgotten. Each notes what it **blocks** so we don't mistake "not yet decided" for
"covered," and carries a **Tier** tag (atlas / tell / pile / node) so you can see where it
lands even though the per-repo lists are gone.

This is the *only* open-questions list. `VISION.md` and each repo's `CONSTITUTION` / `CONTRACT`
state the design as intent; the deferred half lives here, so a solved item drops away from this
file alone without an agent rewriting vision prose around it. Items are grouped by the
dependency they share, not by repo — several are one question seen from different tiers, and
they are collapsed accordingly. The judge (**A**) is load-bearing; much of the rest waits on it.

Sections **A–I** are protocol-level deferrals from shaking each service out in isolation; **J–K** were
surfaced by running the **end-to-end poll use case** across all three at once, where the *product
surface* (authoring, answering, the batch rhythm) lags the cryptographic spine that is otherwise built
and tested. Some of the latter were left open on purpose; with the whole flow in view they are now
worth closing rather than deferring. **T** is the newest and sits apart from both: it came from
following the *publishing* use case down instead of the poll, and it is the first section whose
blocker is a service not doing its job yet (Atlas ingestion) rather than a decision nobody has taken.

---

## A. The summonable judge

**Tier: atlas (gating) · tell (pile junction) · pile (elective).** The single largest deferral;
**B**, **C**, **D**, and **F** all touch it.

A signed registration proves **ownership** (*who* is registering) but never **fitness** (*what* the
registrant's constitution commits to, and whether it coheres with what the parent attests). An
ownership signature vouches for identity; it cannot vouch for content. That gap is invisible while
`register` is narrow — it can only append a node's own self-description — but a **registry-agnostic
`register`** (**B**) would let a node make a parent commit arbitrary buckets backed by arbitrary
logic on the strength of an ownership signature alone. The widening is safe **only when a judgement
is rendered**; unattended, it steals base on consent.

So a registration has **three consent intakes**, and an operator chooses among them *per action*:

- **PR** — a human attests by merging. Registration already leans on this: the human in the merge
  loop *is* a judgement, by design.
- **judge** — an agent reads the registrant's live constitution and renders a fitness verdict. The
  pattern already exists as `bin/match`'s `ATLAS_MATCH_CMD` seam — the first summonable judge, today
  only in the matchmaker, not the registration path. (The workspace exposes it as
  `vars.ATLAS_MATCH_CMD`; unset, the honest default accepts nothing.)
- **unattended** — a parent auto-signs all buckets with no per-item judgement. Cheapest to operate,
  and the **largest runtime judgement burden to make safe**.

**The judge is a junction, not a hard gate.** It has an *available* state and a *not-available* state
(too busy, rate-limited, budget spent, a manual switch, or the judge's own uncertainty). The
not-available state is exactly where a human steps in — the PR's human-merge intake. So the
registration judge is naturally **a PR hook that can stop _async_, awaiting a human**:
judge-when-it-can, human-when-it-can't — the two intakes unified rather than competing. The same
judge, used in `composite`, is reusable for any constitution-comparison work elsewhere.

- **Blocks:** safely generalizing `register` (**B** needs this gate); a listing that isn't purely
  "a human merged it"; reusing one judge idiom everywhere constitutions are compared; weighing each
  bill line's constitutional fit (**D**).
- **Constraint (load-bearing):** binding a registration *parent* to a **scaling** judgement workload
  is risky even batched — a large backlog grinds the parent to a halt, and *to users that is
  indistinguishable from being down entirely*. Actions must keep operating on **fixed buckets with
  narrow workload assurances**: run the judge always on some workloads, route others to human mode,
  but never hand the judge an unbounded queue.
- **Open (the judge action's I/O + authorization):**
  - how a judge action *receives* {the registrant's live constitution, the registry/parent context}
    and *emits* a verdict that gates a merge — including the async "awaiting a human" verdict — and
    how that verdict is recorded (a committed verdict, a transparency report, a PR label?);
  - if a parent calls a shared `FCCN-ANTIBODY/judge` action, how the calling node **identifies
    itself** and **proves the request is authorized**. Atlas's handle for "this is a legitimate
    request" is its `needs/` board — but that is Atlas-specific and does not generalize down a tier:
    a **Tell has no `needs/` board**, so the pile→Tell junction's authorization is its own unsettled
    question. The authorization model for a shared judge is unsettled.
- **The same junction, one tier down (Tier: tell).** A pile registers with a Tell by a signed-PR
  handshake (`handshake.yml` → `_data/piles.yml`), accepted by a human merge; the Tell — the parent
  at this tier — renders no *fitness* judgement on a registering pile's constitution before fronting
  it. The live trigger one tier down is gating `bin/govern`'s delegated judging behind the same
  available/not-available junction rather than assuming the judge is always there.
- **Elective (opt-in) judgement, and who pays for it (Tier: pile).** Beyond *gating* registration,
  the same judge can be **summoned electively** by a node that wants its own boundary governed —
  judgement as a service it opts into, not a checkpoint imposed on it. The pile is the spender most
  likely to opt in: it may want to **re-judge by hand** after `bin/decrypt` (every record already
  arrives carrying its `governed` verdict and `constitution_sha`, but there is no pile-side tool for
  systematic override). The pile-side governor in **closed
  [data-pile #6](https://github.com/FCCN-ANTIBODY/data-pile/pull/6)** — `bin/accept` + `questions/`
  guidance + a signed acceptance ledger — is the historical record of wanting exactly this; it was set
  aside as unsafe **by default** (it re-relocates judging to the pile and re-severs the pile↔Atlas
  path), so it can only ever return as an *optional* action. Open: whether cost/authority is sourced
  from the requester's **own** judge credentials (bring your own budget) or a **timeshare** on the
  Tell's/Atlas's capacity (the parent lends cycles under its own quota, against the fixed-bucket
  constraint above). Same authorization gap, seen from the spender's side.
- **The judge's likely form is a Cloudflare worker, and its debut job is the constituency solve.** The
  judge is the one piece that genuinely wants to be a live **moving part** (most of the constellation
  deliberately is not) — a request-time gate, not a static artifact. The first thing it most needs to
  decide is **constituency membership at the moment of a request**: is this requester inside the bounds
  right now? — proof-of-access in the spirit of "go to your email to prove you hold it." That is the
  natural **debut workload of a future `FCCN-ANTIBODY/judge` repo** (the constituency solve, now grouped
  where it belongs rather than smeared across Tell/Atlas). **Open (scaling):** what a judge **worker**'s
  capacity/cost envelope is under real poll traffic — it inherits the fixed-bucket / available-vs-not
  junction above, but as a hot path (gating token *use*), not a PR hook. It is explicitly **not** an edge
  (a Cloudflare cache rule) *deciding* anything — the worker is a summoned judgement, the edge stays dumb.

---

## B. Registration validation and idiom unification

**Tier: atlas (validation) · tell (canonical idiom) · pile (descendent forms).** Coupled to **A** —
do not ship the generalized seam without the judge.

The constellation registers by **PR-as-consent** at three tiers: a pile registers with a Tell
(`handshake.yml` → `_data/piles.yml`); a need registers with an Atlas (`bin/need` + `need.yml` →
`_data/needs.yml`); and **a Tell registers with an Atlas** (`bin/register` + `register-atlas.yml` →
`_data/tells.yml`). The last is the **cleanest** version and the canonical home of the paradigm — it
also **signs the registrant's ownership** (`tell/<scope>/<id>` branch, signed commit, `signer`
anchor) and ships as the `register` composite action.

Two things are still open:

- **Validation of the consent PR (Tier: atlas).** Acceptance is **entirely manual** — a human merges.
  Nothing checks that the branch name matches the entry's `id`/`scope`, or that the commit's signature
  matches the `signer` fingerprint the entry claims.
  - **Blocks:** trustless listing; catching a registration whose branch/signature doesn't back its
    ownership claim before merge.
  - **Sketch (unbuilt):** a PR check that (a) parses the appended entry, (b) confirms the head branch
    is `tell/<scope>/<id>` for that entry, and (c) verifies the head commit is signed by the key whose
    fingerprint equals `signer`. Deferred with the Phase-B tooling; needs `bin/register` landed first
    to produce PRs in the exact shape the check enforces. This validates *ownership* (who registered),
    **not** *fitness* (whether the registrant coheres with the parent's attestations) — fitness is the
    judge, **A**. The same check must later also cover `atlas/<scope>/<id>` peer PRs and
    `request/<scope>/<id>` bill branches (**D**).
- **Idiom unification (Tier: tell / pile).** The data-pile's two descendent forms (`handshake.yml`;
  `bin/need` + `need.yml`) still re-implement the PR-append gesture inline instead of calling a shared
  `register`.
  - **Blocks:** nothing functional — all three flows work; this is idiom debt.
  - **Deferred because:** the descendents register *differently-shaped* entries into *different*
    registries (`piles.yml`: `id`/`scope`/`feed`/`age_recipient`; `needs.yml`:
    `id`/`asker_repo`/`scope`/`topic`/`terms`). Folding them onto `register` needs a
    **registry-agnostic entry seam** (caller supplies target registry + branch + a pre-built entry;
    `register` owns only the signed-PR mechanics) — a real refactor of working PR-opening code that
    needs `gh` + live repos to exercise. `bin/register`'s `{entry|branch|pr}` split is the shape they
    would adopt. **Coupled to the judge (A) — do not ship the seam without it:** a registry-agnostic
    `register` widens what one signed PR can carry from "list *me*" (identity) to "commit *this bucket,
    backed by this logic*" (content). The generalization and the judge are one decision, not two.

**The family, inventoried** (consolidation debt made checkable — this is documentation of the
descendants as they stand, not a new plan):

| Form | Branch | Registry | Notes |
| --- | --- | --- | --- |
| tell `bin/register` | `tell/<scope>/<id>` | atlas `_data/tells.yml` | **canonical**: `{entry\|branch\|pr}` split, signed commit, `signer` anchor; ships as the `register` composite action |
| atlas `bin/register-atlas` | `atlas/<scope>/<id>` | peer `_data/atlases.yml` | deliberate one-tier-up clone — self-declared (`register-atlas` header, atlas `AGENTS.md`, atlas `CONTRACT.md`) |
| atlas `bin/bill` (emit deferred, **D**) | `request/<scope>/<id>` | peer `_data/requests.yml` | mirrors `register-atlas`'s branch/PR gesture; the near-parallel third path |
| data-pile `handshake.yml` | `handshake/<repo>` | tell `_data/piles.yml` | inline re-implementation; no ownership signature |
| `bin/need` + `need.yml` | — | atlas `_data/needs.yml` | inline re-implementation |

The duplication reaches the code level: the flat-YAML scalar reader `ty()` is copied verbatim between
`bin/register-atlas` and `bin/bill` (the latter's comment says so). This family is also the surface the
**offline representation of PR-consent** (**P**) must cover, member by member — the QR-scan exchange
re-represents exactly these gestures.

---

## C. Aggregation, reporting-law, and standing

**Tier: antidote (aggregator + standing) · atlas (the live coarse gauge + intake) · tell (the report
surface) · node (where rollups publish).** Re-tiered — **aggregation moved off Atlas to the Antidote
cascade (#94).** The old "atlas is the aggregator" deadlock is gone: Atlas keeps only the live
coarse gauge of its own scope; the cross-scope rollup was always a different tier.

> **Repositioning note (#94).** Aggregation is **Antidote's, by shape containment** — because *only an
> Antidote server can determine a COMMON CONSTITUTION* (what a combined dataset is allowed to be), and
> because Atlas is single-scope by construction (a Fort Collins atlas can't roll up Larimer's other
> cities) and can't bound what it registers (why the containment sort got messy when we imagined
> aggregating Atlases). **Atlas is now described as the socialization + discovery layer + ballot
> intake** (#95, "Atlas, crystallized"): public, forkable, signed, inert — the anti-algorithm public
> square. Everything below re-homes its "aggregator" to the Antidote cascade.

- **The aggregator is the Antidote cascade (Tier: antidote), not built here.** Reports and ballots
  roll up **by shape containment** (city → county → state → …) across Antidote servers, each governed
  by a declared COMMON CONSTITUTION. Atlas's `CONSTITUTION` **affirmative escalation** becomes an
  *intake + forward* promise (accept lost mail, forward it to a registered Antidote), not a rollup the
  Atlas performs.
  - **Blocks:** constituency/jurisdiction reports; the standing tally below — now downstream of the
    cascade, not the directory.
  - **Sketch (unbuilt, antidote side):** the placement ledger + spatial join of `docs/cascade.md`
    (`antidote` repo) — records placed at their best-known-finest shape, rolled up the tree, each vat a
    reconstructable view over a versioned shape catalog. The Atlas-side job shrinks to intake/forward
    (the drop door, #86) plus the live coarse gauge below.
- **The field-level report contract is open (Tier: tell).** The **registration** half is written: a
  Tell lists itself by signed PR, its entry carries a `reports` pointer, and Atlas attests it requires
  that description. Still open is the **field-level** report contract — the exact `reports/govern-…`
  fields and cadence an Atlas validates — and the aggregator that consumes it (same item, atlas side).
  The Tell-side declaration (`CONSTITUTION` → "I describe the transparency reports I publish") is the
  surface that contract validates.
  - **Specified direction:** [`tell.anecdote.channel/docs/reporting.md`](https://github.com/FCCN-ANTIBODY/tell.anecdote.channel/blob/957d9e93d2fd4968785d28bea4dfad4ef959c264/docs/reporting.md)
    (after the reporting-locus rethink, `tell.anecdote.channel#27`). A standalone Tell publishes
    nothing; *only on joining an Atlas* does it become discoverable and deliver de-identified,
    membership-tagged summaries (`tell.poll.summary/v1`: per-poll `count`, coarse option tallies,
    verdict counts, topic; never answer text or `asker`) **promoted into the signed manifest head**
    like the existing `tell.voucher.summary/v1`. The **live coarse gauge** (this poll's standing, right
    now, this scope) is what the Atlas shows and all a single scope can honestly provide;
    cross-scope/cross-Tell rollup is the **Antidote cascade's** job downstream (#94). **Small-N
    suppression must happen where N is large** — across the pool for the gauge, and again at each
    Antidote vat for the rollup; at a 2-person Tell it either blanks or re-identifies. Consequences for
    this §: "compulsory" means *compulsory-on-joining*, so this tier's
    deadlock eases (the Tell-side input is concrete the moment a Tell lists); the field-level contract is
    that delivery; the figures are **manifest-committed + provable** (recomputable from public manifests,
    backed by the pile's `bin/prove`). The per-answer govern log is **re-homed** (sealed evidence locker,
    single-record justified-query disclosure, Issue-author identity), not a public surface. **Forward
    seeds** (not specified here): the device-side vouch (signed district membership computed against
    Atlas-published boundary polygons, geography never leaving the device); Atlas as a **registry of
    bounded concepts** (label + boundary polygon + authority attestation); and the suspicion that
    **label-authority and report-credibility are one attestation mechanism** — the same "open line, weight
    accumulates" problem the standing item below raises.
- **The standing mechanism is unwritten (Tier: antidote, surfaced by atlas).** The **open line** — a
  report gains weight and credibility as it accumulates — is real, but "weight" now materializes
  **downstream of the cascade**, not in the directory.
  - **Blocks:** any UI or signal showing a constituency's standing rising over time; a machine-readable
    "credibility" signal.
  - **Sketch (unbuilt):** a per-constituency tally derived from the **cascade's vats** (how long a line
    has stood, how much it has gathered), carried *without* raw per-respondent counts ("coarse
    standing"). The Atlas may *surface* a coarse gauge for its own scope; the accumulated,
    cross-scope standing is the cascade's. The **label-authority = report-credibility** suspicion
    (above) is the constitution-comparison substrate #94 leans on (#80/#79).
- **Where this node publishes its rollups (Tier: node/antidote).** This workspace's `atlas.yml` names a
  `reports: reports/aggregate-*` pointer — the surface a peer would consume — but the producer is now
  the node's **`.antidote-engine`** (the intake/heartbeat actions; the cascade), not an Atlas rollup.
  The pointer is ready; the producer is the Antidote cascade whose first tier is wired (#93), whose
  containment distillation is #94.

---

## D. Cross-Atlas peering: the bill

**Tier: atlas (the protocol) · node (the cadence).** The handshake is built; the live half is
deferred. Coupled to **A** (the judge weighs each bill line) and **B** (validation must cover peer +
bill branches).

`CONTRACT` → "Peering with another Atlas" carries the full design, and the **scaffold** is landed: the
need shape gains a `constitution:` pointer; `_data/requests.yml` is the empty-on-`main` inbound queue;
`bin/bill` assembles a bounded, needs-shaped bill (offline, pure); and `request-search` / `answer-bills`
are composite actions whose **offline halves run** (assemble the bill; run `bin/match` with
`ATLAS_NEEDS=<bill>` + `ATLAS_MATCH_CMD` over this Atlas's own candidates — internal search and a peer's
bill are one matcher, two triggers, honest default accepts nothing). The workspace drives both as
**dispatch-only** workflows (`bill.yml`, `answer-bills.yml`) on a cadence it sets.

- **The live cross-Atlas half is unbuilt:** (a) `request-search` actually pushing the
  `request/<scope>/<id>` bill branch to the peer and opening the examine-not-merge PR (mirroring
  `bin/register-atlas`), **signed** and **gated** to a peer whose `signer` is already in
  `_data/atlases.yml`; (b) `answer-bills` reading those inbound `request/**` branches (not just an
  explicit `bill` input) and (c) delivering the accepted matches as **one bulk signed PR back** to the
  asking peer, modifying the line for the address it knows (invitation not delivery — one hop, never
  routing into the ultimate asker).
- **Blocks:** cross-Atlas discovery in practice — a friend's bill actually reaching a peer and an
  answer coming back; the half of the peering deal that makes a peer entry worth more than a link.
- **Deferred because:** there is **no second live Atlas** to handshake with yet, so the path can't be
  exercised end to end; and it is coupled to the registration-validation check (**B**, which must also
  cover `atlas/<scope>/<id>` peer PRs and `request/<scope>/<id>` bill branches) and the summonable
  judge (**A**, the `ATLAS_MATCH_CMD` seam that weighs each bill line's constitutional fit — nearly
  necessary once a bill drags in a constitution per line). Wire it when a real peer exists and A/B land.
- **No eviction, by construction:** the bill lives only on a replace-each-cycle branch over an
  empty-on-`main` queue, so the receiver never tracks or evicts a peer's asks — an ask persists only by
  the asker **re-including** it (eviction-by-re-inclusion), spending part of its bounded block size.
- **Bounded to the first hop:** no transitive federation — a peer's peers are not yours.
- **Asker-side bill governance (Tier: atlas).** Eviction-by-re-inclusion makes the **asker side** the
  real point of inspection: *which* needs go into a bill, in what priority, and how the block is sized
  against a peer's capacity to weigh it. `bin/bill` today does the floor — first `--max` needs in file
  order.
  - **Blocks:** a bill that reflects intent rather than file order; fairness across an asker's own needs
    over successive cycles; sizing the block to the friend's judge budget rather than a fixed cap.
  - **Sketch (unbuilt):** a selection/priority seam in `bin/bill` (recency, an explicit `priority:`/
    `offer:` field, round-robin across cycles) and a negotiated block size per peer. Deferred until the
    live emit/answer gives real signal about what a good bill looks like — curation is premature before
    a bill is actually carried and weighed.

---

## E. Matcher addressing

**Tier: atlas.**

`_data/piles.yml` records the `tell:` each pile groups behind. `bin/match` still resolves a candidate's
`tell_url` **scope-first** (`_data/tells.yml` first entry in the need's scope), not by the pile's own
`tell:`. With one Tell per scope these agree; with several they could diverge.

- **Blocks:** correct addressing when a scope holds more than one Tell.
- **Sketch (unbuilt):** in `bin/match`, look up `tells[piles[i].tell].url` instead of scope-first. Small
  change; deferred to the Phase-B code pass that builds the Tell↔Atlas registration tooling, so the
  registry shape and the matcher move together and are exercised against a real second Tell.

---

## F. Tell: public mailbox to pre-public pickup

**Tier: tell.** The Phase-0 → Phase-1 transition (`tell/ROADMAP.md`). The exposure-window principle
ties these together; the geo-gate (below) is the lever that unlocks the rest.

- **Geolocation adherence in the judge, before public exposure.** `bin/govern` runs today *after* a
  reply is already a public Issue. Phase 1 requires authorization/judging to enforce **geolocation
  adherence** — a reply counts only within its constituency's bounds — **before** anything is public.
  This is the gate that lets a non-operator run a Tell without spilling unvetted plaintext.
  - **Blocks:** distributed collection (others running their own Tell); pre-public sealing; retiring the
    public-Issue mailbox.
  - **Sketch (unbuilt):** the `bin/authz` "type/asker-aware rules (rate, dedup, geo, …)" seam is the
    home; needs a source of constituency bounds and a trusted-enough location signal that does not drag
    respondent identity into the core.
- **Direct-transfer collector (phone tool + daily-cron agent).** The Phase-1 ingress: a tool on the
  operator's phone browser **buffers collected responses locally** until the known window opens, and a
  **daily-cron agent** submits the legitimate batch directly — instead of one GitHub Action per Issue.
  - **Blocks:** ingestion that scales with *legitimate* answers rather than traffic/spam; windowed
    pickup; the move off public Issues.
  - **Sketch (unbuilt):** local storage in the browser tool; a batch-submission format the ingress can
    authorize as a unit; the agent's cron *is* the legitimate-only pickup. Ties to QR expiry and
    pre-public judging below.
- **One-Issue-many-comments ingress.** Today each reply opens its *own* Issue (`index.md`'s prefilled
  `issues/new` link; `bin/collect-submissions` sweeps open Issues), so at poll scale the mailbox grows
  one Issue per respondent — with traffic, not with *legitimate* answers. The alternative shape the use
  case floats: a single standing Issue per poll, replies arriving as **comments**, collected and
  finalized as a thread.
  - **Blocks:** ingestion that scales with poll size without a per-reply Issue; a single lock/close
    gesture to retire a round; lower API and notification load than Issue-per-reply.
  - **Built (tell #31/#32).** `bin/open-poll` opens the canonical issue (anchor block, labelled
    `tell-canonical`); `bin/qr --mode comment --canonical <n>` points replies at it;
    `bin/collect-submissions` sweeps that issue's **comments** (beside whole Issues) and reads the new
    `nonce`/`run`/`anecdote` fields; `bin/rollup` seals them; `bin/finalize-submissions` signals a comment
    by a 👍/👎 **reaction** (comments can't be labelled). The comment's ordinal in the one thread is free,
    verifiable, contemporaneous cohort metadata. Still a per-deployment choice vs. the direct-transfer
    collector above — not both.
- **QR token expiry vs. round-bumping.** A QR token is
  `HMAC(k_pile, "tok:"||pile||":"||poll||":"||round)` — a bearer capability with **no intrinsic
  expiry**. The only way to retire an outstanding QR is to bump `round` (or pin `TELL_ALLOWED_ROUND`),
  which is coarse and global.
  - **Blocks:** posters/printed QR with a defined lifetime; per-poll close dates; "this poll closed on
    DATE" UX.
  - **Sketch (unbuilt):** carry an `exp` inside the signed token preimage and check it in `bin/authz`;
    needs a per-poll registry to hold the schedule. Left out while we settle how much state Tell should
    keep about polls at all.
- **One reply per respondent — dedup, not just expiry.** The token is a *bearer* capability bound to
  `pile+poll+round` and nothing about *who* presents it, so the same QR replays without limit: one
  screenshot answers a poll a thousand times, and nothing distinguishes the first respondent from the
  second. `bin/authz` names the seam — its comment lists "richer, type/asker-aware rules (rate, dedup,
  geo, …)" behind `TELL_AUTHZ_CMD` — but the default enforces none. Expiry (above) retires a token
  *globally*; this is the orthogonal axis, retiring it *per respondent*.
  - **Blocks:** any poll whose result counts *people* rather than *clicks*; ballot-box integrity;
    telling Person from Person B (the use case leans on exactly that distinction).
  - **Sketch (unbuilt):** a dedup key in `bin/authz` — but the bearer token carries no stable
    respondent handle, so this couples to the identity question below (whoever authenticates the POST is
    also whoever you dedup on). Honest interim: accept the replay, dedup *downstream* in `govern` on a
    respondent-supplied nonce, knowing it is advisory until identity lands.
- **Identity model when the page POSTs to the GitHub API directly.** Today the landing page only
  **builds a prefilled `issues/new` link**; the respondent's own account posts the Issue (the spam/cost
  shield). A future direction is the page **POSTing to the GitHub API** using the QR's contents — which
  reopens *who authenticates the POST* (the respondent's token, a service token on a static page — no,
  or a short-lived capability minted into the QR, tying back to expiry above).
  - **Blocks:** any move away from the click-through model; one-tap replies; kiosk / no-account flows.
  - **Status (homebrew interim, anecdote #18 + tell #32).** Chosen for the first live attempt: a
    **semi-public POST credential** minted Tell-side — a repo-scoped, Issues:write, short-expiry
    fine-grained PAT carried in the QR (`TELL_POST_TOKEN`) — so the runtime (`anecdote.channel`) POSTs
    the comment with **no respondent account**, kiosk-style. The credential rides outside the provenance
    signature and is never bound under the user's signature; `tok` still gates *acceptance*. The graduation
    is a **scan-time, worker-minted short-lived token** (no durable credential in the QR) — minted under
    **per-node custody**: a GitHub App was considered and **rejected** (one App key re-centralizes exactly
    the custody being declined — `tell …/docs/submission-credential.md` → "Rejected"), so the minting
    worker is the Tell's own. The custody model it graduates *into* is **P**.
- **The public-issue side-channel's two abuse problems (homebrew running cost).** We open this access
  model on purpose — it's a side-channel `anecdote.channel` sites expect, and it must NOT be the operator's
  Cloudflare edge *deciding* anything. Two distinct risks while we sit on the public GitHub issue layer:
  - **(1) Spammable, and it draws GitHub's abuse scrutiny.** A semi-public write token (and even the
    click-through model) lets anyone post; nothing yet gates *use of the token* by whether the requester is
    **inside the constituency at the moment of request** (the email-style proof-of-access). That gate is
    the **judge's** job (geo/constituency awareness) — see **A** (judge as a request-time worker, debut =
    the constituency solve). Until it exists, abuse is bounded only by short token expiry + round-bumping +
    downstream dedup, and excessive traffic risks the host flagging us.
  - **(2) Everything on GitHub is public, skimmable, subscribable, and under no purported license at the
    moment of encounter.** The plaintext window (and the whole issue/comment surface) is world-readable
    before sealing, and a third party can harvest it off GitHub outside any terms we attach downstream.
    This is **infrastructural**, not a bug of one deployment: it is the price of using the public layer as
    the expected side-channel. Mitigations are the Phase-1 pre-public pickup (above) and moving the
    judgement to a summoned worker (**A**), not the edge. **Open:** how much of this is acceptable for the
    pilot, and exactly which parts the judge-worker must gate before distributed/at-scale operation.
- **Ingress loop cross-repo adoption.** The ingress (collect → govern → deliver → finalize) is a
  composite action, but referenced cross-repo its bundled scripts resolve `_data/piles.yml` relative to
  their own checkout — so a third repo would read *this* Tell's registry, not its own.
  - **Blocks:** adopting ingress cross-repo while keeping your own piles/constitutions.
  - **Sketch (unbuilt):** thread the consumer data paths (registry, constitutions, stage, reports)
    through env so the bundled scripts read the *workspace* — the same code-vs-data split the `deliver`
    and `register` actions already make. For now, adopt the whole tree (fork/submodule).

---

## G. Tell-less pile ingest

**Tier: pile.**

`keys/pile.age.pub` is public and encrypt-only, so anyone *could* `age`-encrypt a payload to a pile
without any Tell in the loop. What is missing is a path to **ingest** such a drop: the live feed is a
one-way ratchet whose seed only Tell holds, so an out-of-band contribution cannot extend that chain.

- **Blocks:** accepting data when no Tell fronts the pile; archival imports; a contributor handing the
  owner sealed data directly; **relocating a whole pile between origins** and **clearing a space** to
  receive one.
- **Specified (unbuilt):** [`data-pile/docs/transfer.md`](https://github.com/FCCN-ANTIBODY/data-pile/blob/7baa619a1d6658f85cd6054bfa2240573c5f7a04/docs/transfer.md).
  A separate `feed/drop` channel — `age`-to-recipient blocks (each under a random per-block key, itself
  `age`-wrapped) under their own signed, hash-linked manifest (no ratchet, since there is no shared
  seed), verified by a `bin/verify` variant in a distinct `data-pile-drop` signing namespace against a
  local `keys/drop.signers` accepted-signers set. On top of it: the **sendable whole-pile bundle**
  (`manifest.json` + blocks travel as one self-verifying artifact — a pile is portable because its
  signed manifest is the sole, transport-agnostic anchor) and the **clear-space ingress**
  (archive `feed/<source>` → `archive/feed/<source>@<stamp>`, reset the live ref, re-import — never
  rewriting a signature, per § N's legacy-vs-pointer split). Storage *and* encryption solved out of
  band, **not** by borrowing Tell's key. The build surface (`bin/send`, the drop verifier, the
  `file://` ingest path, a clear-space workflow) is named in that doc.

---

## H. Hub geo-fill, widget mounting, portability

**Tier: atlas (the scanner) · node (the mount).**

The **baked-QR identity** layer is landed: `bin/widget` (+ the `widget` action) bakes a node's
**geo-less locator stem** into a QR that opens the hub as
`atlas.anecdote.channel/?node=<atlas>&home=<scope>`, and `assets/scan.js` is the scanner side, which
fills the scanner's US state and redirects, or shows the **missing-in-state** page (never a geo-block).
The routing logic is built and tested; the seams below remain.

- **The geo source — proof-grade, not deployed (Tier: atlas).** `workers/scan-router/` is a Cloudflare
  Worker that reads `request.cf.regionCode`, maps it to a slug, and 302s **before the request reaches
  Pages** — no SDK, no third party, the scanner's IP never leaves the edge. Proof-grade fallback: an
  unresolved region falls back to `colorado` so a scan always lands somewhere live.
  - **Still needs (not repo code):** the Atlas record flipped to **Proxied** (orange-cloud) so the route
    can intercept (see `atlas/DNS.md`), and `wrangler deploy`. Until deployed, `scan.js` + the marketing
    page stand.
- **Portability beyond the home state (Tier: atlas).** A scan resolves only when the scanner's state
  matches the node's home `scope`. A directory that genuinely stands in more than one state needs a way
  for `scan.js` (or the Worker) to know **which** states a node resolves in — a small per-node
  portability manifest, or letting the target's own 404 be the missing-in-state page. Deferred until a
  node registers in a second state.
- **Mounting the Atlas widget in this workspace (Tier: node).** The build (`antibody.yml`) already
  renders the **tell** and **journal** widgets with a best-effort probe. The Atlas widget is the same
  shape — add a *"Render this node's Atlas widget"* step `uses: ./atlas/.github/actions/widget` with
  `out: widget/atlas.html`, then bump the `atlas/` submodule pin. **Deliberately not mounted yet:** the
  fragment may change as these nodes blossom into full static site branches under `publish/`, so the
  producer (atlas) lands first and the consumer (this workspace) waits. The probe pattern means a node
  whose `atlas/` pin predates the action still builds.

---

## I. Operator placeholders

**Tier: node.** Not design gaps — the seed values an operator must replace to go live. Listed here so
they're not mistaken for "wired."

- **`keys/atlas.fpr`** ships as a **placeholder** — the peer handshake won't verify until an operator
  provisions a real signer (see `keys/README.md`).
- **`_data/tells.yml` → `signer`** carries a `SHA256:PLACEHOLDER-…` fingerprint for the reference Tell;
  replace with the real Tell's delivery-signer fingerprint.
- **`_data/piles.yml` → `age_recipient`** carries an `age1PLACEHOLDER…` recipient; each fronted pile
  must supply its real `age` recipient for encrypted delivery.
- **`vars.ATLAS_MATCH_CMD`** is unset by default, so `match.yml` keeps `matches.json` empty (the honest
  default accepts nothing). Set it to a judge — an agent or a human seam — to accept matches (**A**).
- **The submit-gateway is undeployed** — rework slice 1 shipped the worker
  (`tell …/workers/submit-gateway/`), but until an operator runs `wrangler deploy` +
  `wrangler secret put TELL_POST_TOKEN` on the orange-clouded Tell domain (and mints with
  `bin/qr --submit-url`), QRs still use the prefilled-link / QR-embed paths.
- **`PILE_NEW_TOKEN` is unset** — rework slice 3 shipped rented provisioning
  (`data-pile provision.yml`), but no provisioner can run until an operator installs a
  repo-create-capable credential as that secret wherever the canonical provisioner should live.

---

## J. The poll product surface: authoring and answering

**Tier: tell.** Surfaced by the end-to-end use case. The product surface — *authoring* a poll and
*answering* it — runs behind the cryptographic spine that feeds it. The poll itself is deliberately
**unbacked**: a respondent answers from the QR alone, never a registry, so a QR can travel peer-to-peer
and air-gapped with no Tell on the far side (see the Tell's `docs/per-poll-registry.md`).

- **No authoring path from "make a question" to a live poll.** Going live today is three hand-done acts
  in three places: write `_data/constitutions/<pile>/<poll>.json`, register the pile in `_data/piles.yml`,
  and mint+bake the QR (`bin/qr` + `bin/widget`). Nothing composes them, so "User makes a question"
  (step 1) is an operator chore, not a gesture.
  - **Blocks:** an operator — or the next operator — standing up a poll without assembling it by hand;
    the use case's step 1 as a single action.
  - **Sketch (unbuilt):** a `bin/poll` (or a guided action) that takes a question + options + guidance,
    writes the constitution, appends the pile entry, and emits the *signed* QR — one input, three artifacts.
- **The poll is unbacked by design — provenance is the open question.** The QR carries the poll
  (`q`, `opts`, `guidance`) plus a *symmetric HMAC* token that only the minting Tell can verify
  (`bin/authz`). Keeping the poll self-contained is deliberate — these QRs are meant to travel
  peer-to-peer, air-gapped, with custom payloads and no registry on the far side; a registry-backed poll
  cannot survive that trip. What is missing is a way to prove *where a QR came from* to a registry-less
  recipient: the HMAC authorizes a reply into the minter's own mailbox but is meaningless off-node, so a
  shared or foreign QR's origin can't be checked. (Binding the shown fields to a Tell-side constitution —
  the earlier idea here — is the wrong fix and is retired.)
  - **Blocks:** trusting a shared/foreign QR's origin; the matrix-of-QRs / air-gapped future where the QR
    is the floppy disk; reading heavier signed payloads off a grid of them.
  - **Sketch (unbuilt):** sign the QR payload with the Tell's delivery signer (the asymmetric model
    `bin/deliver` already uses, verified against `keys/tell.signers`). Authorization (HMAC,
    mailbox-scoped) and provenance (signature, anyone-verifiable) are **separable roles** a QR may carry
    one or both of. Tracked as its own thread, **L** — the open design questions (size budget vs. QR
    capacity and the matrix, trust roots without a registry) live there and in the Tell's
    `docs/qr-provenance.md`.

---

## K. The batch rhythm: mutual cron windows

**Tier: tell (deliver cadence) · pile (ingest cadence) · node (the shared window).** The use case turns
on "cron jobs waking up to see the other left something" — deliberate batching scaled by size and
frequency. The two crons exist, but neither the coordination nor, on the producing side, the live
schedule does.

- **The producing cron is off; the consuming cron runs into a void.** The pile's ingest schedule is live
  (`data-pile/.github/workflows/ingest.yml`, `cron: "23 * * * *"`), so it wakes hourly and looks — but
  the Tell's crunch is `workflow_dispatch`-only, its `schedule:`/`issues:` triggers commented out
  (`tell.anecdote.channel/.github/workflows/ingest-submissions.yml`), so nothing is ever produced for
  the pile to find. The consumer's frequency lever works; the producer's is disabled.
  - **Blocks:** the unattended loop (steps 4–6) running without a human dispatching the Tell each cycle.
  - **Note:** the disable is intentional template safety (see the workflow header); the unspecified
    thing is the *coordinated, on* state, not merely the unset switch.
- **There is no shared notion of a window.** The two crons are independent offsets (`:23` ingest, `:31`
  deliver-if-enabled) with no handshake: no signal that "this round is sealed, go look," no per-poll
  open/close, no agreement on size. A fresh batch can wait most of an hour for the next poll, and the
  cadence is two unrelated numbers rather than one window both sides honor.
  - **Blocks:** tuning batch size/frequency as one knob; "this poll closed on DATE" semantics (ties to
    QR expiry, **F**); a pile that polls *because* a delivery happened rather than on a blind timer.
  - **Sketch (unbuilt):** a cheap delivery marker the pile can check (a feed-head timestamp / round
    counter) so ingest is delivery-driven, and a per-poll schedule that both the Tell's deliver and the
    QR's `exp` read from — the per-poll registry **F** keeps deferring is the shared home for it.

---

## L. Signed self-contained QR provenance

**Tier: tell.** Promoted from **J**. The QR carries **two separable credentials**; the signing and
verifying halves are built (slices 1–2), the trust and tiling halves are not.

The **token** — `tok = HMAC(k_pile, …)` — is *symmetric*, verifiable only by the minting Tell, and
authorizes a reply into the mailbox this Tell tracks: a GitHub Issue, or a comment on the poll's
**canonical Issue** (the scalable shape, **F**), ingested by `bin/collect-submissions`. It keeps its
job. What it cannot do is prove *where a QR came from* to anyone else — and that is the whole premise of
the share/air-gap future: a QR travels peer-to-peer with custom payloads and no registry on the far
side, so a recipient must decide whether it is **worth processing at all** before spending anything.
That gate is a **signature over the exact payload** — *this version of the question, this share link* —
giving origin (who) and integrity (this exact content). The asymmetric model `bin/deliver` already uses
(`ssh-keygen -Y sign`, verified against `keys/tell.signers`) is the reuse seam.

The two ride together at different points: the **token** gates *acceptance of a submission* into the
tracked mailbox; the **signature** gates *whether a poll/share is processed at all*. A submission also
carries the poll's signature, so the Tell confirms the reply is to a version of the question a trusted
signer actually issued — which is how **J**'s old "what the respondent was shown is unverifiable" gap is
closed: by signature, not by binding to a registry.

- **Blocks:** trusting a shared or foreign QR's origin; the matrix-of-QRs / air-gapped future (QR as the
  floppy disk); a cheap pre-filter before processing heavier signed payloads off a grid of them; closing
  **J**'s shown-vs-authentic gap.
- **Open (the design):**
  - **What is signed** — a canonical preimage over the payload fields (not the raw URL: param order and
    re-encoding are not stable), covering `tok` too, under a distinct namespace (e.g. `tell-poll`) so a
    delivery signature can never be replayed as a QR one.
  - **Signature format vs. size** — the armored SSH blob is large for a QR; a raw Ed25519 signature
    (64 bytes) over the *same* key is compact. Same key, choosable encoding.
  - **Trust roots, and who is authoritative** *(slice 3).* The signature proves *who*; a recipient
    still needs a **local friend list** to decide *whether to act* — there is no global registry, only a
    per-node accepted set built out of band by signed handshake (the `keys/tell.signers` idiom; the peer
    tier's `_data/atlases.yml` is the same shape one level up — a listed peer "may truthfully trigger
    this node's matcher"). The load-bearing rule, now stated in `VISION.md`: **a verified friend's
    payload is a _trigger_, never imported truth** — the node runs *its own* search over *its own* data
    and answers from what it authoritatively holds, exactly the "one matcher, two triggers" shape **D**
    specs for a peer's bill. Cross-node **discovery** (how friend lists get seeded / advertised — the
    `/polls.json` seam) is the genuinely open part, but it only ever *proposes* friends; the local merge
    disposes, and authority never leaves the node. The friend set is **one list** (a neighbor is a single
    node-to-node relationship, not separate QR-signer and peer-Atlas lists) — see **M**, where the
    discovery model now lives.
  - **Size budget / the matrix** — one signed poll fits a single QR; heavier payloads tile into many, so
    the packet format must be chunk-aware (payload id, index/total, a *whole-payload* signature over the
    reassembled bytes). The full tiling format is a later thread.
- **Status:** slices 1–2 **built** — `bin/qr --signkey` signs a canonical preimage and carries
  `sig`+`kid` beside `tok` (namespace `tell-poll`); `bin/authz` verifies it against the accepted-signers
  set and binds it to the submission by token, as the worth-processing gate (`TELL_REQUIRE_SIG` to
  require it). **Unbuilt:** the friend-list/authority generalization (slice 3, above) and the matrix
  tiling (slice 4). See the Tell's `docs/qr-provenance.md`.

---

## M. Cross-node discovery: neighbors, not a graph

**Tier: atlas (the membrane) · node (the connection).** The open mechanism behind **L**'s trust roots
and **D**'s peering: *how* a node finds and accepts the neighbors whose payloads it will act on. The
**model** is settled (and stated in `VISION.md`); the wire-level mechanism is not.

- **One list.** A neighbor is a single node-to-node relationship — it grants both "may trigger my
  matcher" (**D**) and "I will process your signed polls" (**L**). This closes **L**'s parked
  one-list-or-two question: one list.
- **Connection is privileged because connection means searching.** Accepting a neighbor grants a
  *standing capability* to trigger your matcher, so every edge is deliberate and consented (the
  signed-PR handshake, merged by hand). There is no "friend everyone" gesture — auto-connect-all would
  hand out search wholesale.
- **No transitive, no compulsion.** A neighbor's neighbors are not yours (reaffirms **D**'s first-hop
  bound). A node does not accumulate everyone; it **joins another Atlas** instead. An Atlas is a
  purposeful, overlapping slice — a jurisdiction with a logical membership, or an opinion — so a node
  belongs to many at once and geography stops limiting how many communities it can join.
- **Rivals can be neighbors — safely.** Because authority is local (the slice-3 rule in `VISION.md`), a
  neighbor only ever triggers *your* search over *your* data; connecting is the right to ask, never to
  take. So a node may connect to a rival as a public news-drop — see what's public — which can shift the
  tone of public discourse. That is culture applied by humans, captured as the neighbor list.
- **Recommendations are advisory, never connective.** An Atlas may publish *who it rates* ("cream of the
  crop", or simply who its neighbors are) as a **go-look-yourself** pointer: reading it forms no
  relationship and grants no search. Adjacent to **C**'s standing (a constituency's own accumulated
  weight) but distinct — this points at *others*. It only ever *proposes*; the local merge disposes.
- **Recommendations may point at opposition, not only praise.** The same advisory pointer can surface
  *adjacent or opposing* communities — "others in your universe who differ" — so positions don't hide
  from each other. But the vector that makes someone "like you" is **human-named** ("our rivals",
  "adjacent groups"), never a computed similarity score (that would rebuild the bubble-maker), and
  *when* such exposure appears is a human publishing decision — an **explicit non-goal for the machine**:
  the system never judges that you would "be healthier" for seeing your rivals and pushes them at you.
- **Membership is opt-in; visibility within it is mandatory — and that is the offer.** You choose
  whether to join an Atlas; not wanting a public presence means simply not joining. Once in, being found
  *is* the value (the platform's free advertising), and there are **no secret members and no private
  lists** — an operator cannot quietly carry a movement off the public listing. The listing mechanism is
  neutral infrastructure; culture rides on top (who you call a neighbor, what your tags mean), never
  inside how the listing works.
- **You author your presentation, not your visibility.** A node controls its *framing* — its name and
  tags ("so-and-so presents"), indie-bookstore style where the listing entity owns its own tag
  vocabulary — not whether it appears. The Atlas is then a thin navigation over its rendered files
  (browse by tag, or read the files raw). Agency is in how you show up, not in hiding.
- **No one-way mirrors — disclosure travels with the data via the license.** Reading what is public is
  free (that is the point of socializing it); to *operate* on it — relist, aggregate at scale, connect
  as a node — you must take on the license, which makes you an Atlas bound by these same consent-ful
  rules. So a private actor cannot harvest-and-hide: anyone *acting* on the network is visible on it too.
  Provenance (the signatures) proves origin; the license governs reuse; they bite together. (Legal /
  normative enforcement beside the technical one — honestly a posture, not DRM.)
- **Evolution is speciation, not amendment.** Governance, unlike data, is never aggregated — it is
  *authored*. An Atlas effectively *is* its constitution, so the constellation changes by proliferation:
  rather than fight to mutate a shared instrument or drift it toward a median, you copy it and stand up
  the variant you want next door. It is an **exit system, not a voice system** — exit is cheap here
  (constitutions copy; you belong to many Atlases), so the internal-reform machinery that would only be a
  capture surface is deliberately absent. An operator still edits their own constitution in the open,
  sha-stamped (a live patch, per `_data/constitutions/README.md`), but that is authorship maintaining a
  house, binding on no one who can leave. So a poll that *passed but offends you* has a boring answer —
  tighten your own rule forward, or don't; the offended member talks, leaves, or forks. **No reform
  institution and no complaint pipeline, by design.**
- **The directory tier is itself an Atlas.** "What exists" is catalogued by a *directory of Atlases* —
  the same "directory" Atlas always was (it began as a directory of Tells), one tier up: holds no keys,
  reached through, privileged by nothing. Directories speciate too, so there is no canonical master list;
  the same super-opinion spawns several, each a curation. Hence **even the state is just an Atlas** — no
  node, however official, monopolises "what exists", conscripts the unwilling, or quietly drops the
  inconvenient, and any directory can be rivalled by another of the same scope. Discovery thus has
  exactly two modes: the **neighbor** (a consented, mutual, search-granting *relationship*) and the
  **directory** (an advisory *pointer* at Atlases that already chose to be public) — a handshake and a
  map, with self-authored tags as the map's ink.
- **Open (the mechanism):**
  - the **carrier**: a recommendation / bill is a *self-signed YAML doc* (the **D** bill shape,
    block-size bounded), transport-agnostic — it can arrive on a per-neighbor branch, as a file, or via
    QR — with trust in the doc's own signature (never in Git itself), and the kept list a rendered
    `_data` registry partitioned by source. Block size is a per-neighbor setting, possibly reputation- /
    constitution-informed (cf. **D**'s asker-side bill governance). *(Discussed; leading candidate.)*
  - the structure of a published recommendation / self-advertisement — a made-public list (the
    `/polls.json` transparency seam generalized) a recipient can read and pin out of band;
  - how a discovered candidate becomes a *consented* neighbor (the existing signed-PR + out-of-band
    fingerprint handshake is the likely shape);
  - whether an Atlas's published "cream of the crop" is the same artifact as **C**'s standing signal, or
    a separate one.
- **Blocks:** discovery in practice (finding neighbors beyond manual introduction); belonging to many
  Atlases without a central directory; a recommendation surface that lets culture travel *without*
  auto-forming relationships.

---

## N. Liveness, decay, and a derelict node's legacy

**Tier: node · atlas.** What it looks like when a node goes derelict — powered down, nobody merging its
PRs — and how the nodes that registered it elsewhere experience the loss. The position: **dereliction is
decay, not detachment.** Nothing in the constellation is live-coupled, so a node that goes quiet breaks
nothing; it stops contributing freshness, and the system was already built to let that fade gracefully.

- **Legacy is permanent; pointers are disposable — different layers.** A node's own signed, public record
  (its rendered files, its signed artifacts) is a **forever-trustworthy legacy**: permanent because it is
  signed and public, so anyone may mirror it and it still verifies against the node's key — it outlives
  the original host. The **pointers** to it (others' `_data/atlases.yml` entries, directory listings) are
  each holder's own data, freely pruned. Dropping a pointer never destroys the legacy; it only stops
  *you* vouching for it. (This permanence is for the **public-actor layer** — Atlases, Tells, listings,
  things that chose daylight — never the private replies, which stay sealed to the pile.)
- **Powered down is a monument, not a 404.** Static hosting serves the last build for free, so "powered
  down" means *no new merges / no Actions*, not *dark*. The record keeps serving and keeps verifying
  offline. You lose a node's future, never its past.
- **Liveness is an observed claim, never a self-report** (the dead cannot announce death). Two flavors of
  "inactive": a **graceful self-retirement** — a signed final claim while still alive ("retired as of …"),
  optionally **forwarding to a successor** (the speciation variant next door), a tombstone that is also a
  signpost; and **observed staleness** — holders annotating their own entry ("inactive, last seen …"),
  soft and per-holder, with **no central death-flag**. The self-made kind is cleaner when you can get it;
  the observed kind exists because usually you can't.
- **De-registration is local, guided, and transparent.** The active layer self-de-registers via
  eviction-by-re-inclusion (**D**) — a derelict node's asks age out when it stops re-including, no action
  needed. A persistent entry is *guided, not automated*: a signed retirement is the clean trigger,
  accumulated observed-staleness the soft one, your own space/relevance a fair reason. It is a local
  editorial call (local authority), and because lists are public (no private lists, **M**), the drop is
  itself visible — rendered list plus git history — never a silent memory-hole. De-registering a pointer
  never touches the legacy.
- **No single source of truth on "dead".** Liveness is a claim — self-made or observed — weighed by who
  says it, exactly like everything else.
- **Claims-about-a-subject need no new primitive.** Liveness, reputation, recommendations, even a tag are
  one thing: a first-party, signed, attributed claim that *points at a subject* (a node, a topic), read by
  provenance and trust. A subject is whatever the trust-weighted cloud of claims about it says — never a
  canonical record. This is the project's first-party-claims thesis turned on subjects, and it is the
  foundation the rest of this (liveness marks, tombstones, directories, recommendations) is built from.
- **Open (the mechanism):** the concrete shape of a signed retirement / forward notice; an optional
  `last-seen` / freshness convention holders may render (vs. letting absence-of-refresh speak for
  itself); how a tombstone's forward pointer is expressed and followed.

---

## O. Anecdote: the first-contact appliance

**Tier: anecdote (above the node).** The on-ramp to everything — how any utterance becomes something the
network can carry. Stated as intent in `VISION.md`; the *supply mechanism* is the open part. This is the
load-bearing linchpin: it is what offers *anything at all* into these networks, under one promise — that
it will not bother you with it.

- **Job: first contact, reduced to atoms.** A small on-device model meets any input — a poll, or
  unsolicited testimony no one could pre-structure (*there is shade at this park*; *these are the Dewey
  numbers on this shelf this week*) — and helps the speaker say it in fewest-verbs, simplest-noun-phrase
  form. That atomic form is **a vector without the compute**: constrain the surface language until its
  shape approximates the meaning — the primitive label (**C**/**N**) every Atlas stands ready to answer
  in.
- **Constitutionless by necessity.** Unsolicited input has no governing constitution, and you cannot stop
  the speaker to demand one; nor will the system enshrine the social-media correction loop (edits,
  follow-ups, clarifying threads). So the way to "take it seriously" without a constitution is
  **blind-justice reduction**: moderate away to the sayable atomic core and get it as close to the shared
  labels as possible. With a constitution (posting on an Atlas/Tell you have chosen) you can do far
  better; unsolicited, the labels are all you have — and they suffice because they are the lingua franca.
- **The singular neutral instrument (the trust model).** You cannot trust an LLM unless you know it
  loaded **cold** and was **never tampered with**. Per-workspace anecdotes reintroduce exactly the
  ambiguity that destroys that trust ("what can *this* workspace's anecdote do?"). So unlike the engines
  (vendored, forked) and the constitutions (copied, speciated — plural so governance cannot be captured),
  anecdote must **not** fork: one uniform, verifiable instrument everyone runs identically. The rules are
  many so no one seizes them; the tool is one so everyone trusts it. This is the complement of speciation,
  not a contradiction of it — culture is plural, the instrument is singular.
- **Privacy by incapability.** It is chosen *because* it is too small and slow to spy or carry a second
  agenda — the near-zero exposure is obvious from the appliance itself — and it runs **locally, before
  submission**, so only the speaker's approved result ever leaves. Approval is **nudge, not write-in**:
  you redirect its interpretation among paths it can validate, never free-text an answer (which would
  break the atomic form and is the self-reported resolve the system distrusts).
- **Strong lean (supply):** supplied **authoritatively from `anecdote.channel`** — the top-level concept
  that initiates the domain — **not** a civic-node submodule each workspace tweaks. The cold-load /
  no-ambiguity trust argument points hard this way; the wire-level supply is the open piece below.
- **Open (the mechanism):** who serves the model, and how a client verifies it loaded **cold and
  untampered** (pinned hash / signed weights?); how the reducer converges reliably on small hardware —
  the **merge-only ratchet** / noisy-proposer-plus-simple-acceptor design that makes monotone progress
  and forecloses reversal traps; **label versioning** (a label is tied to a reducer version, like a
  `constitution_sha`); and whether a workspace may ever supply a *fallback* without reintroducing the
  ambiguity that voids trust.
- **Blocks:** ingress of anything at all (it is first contact); trustworthy local reduction without
  surveillance; and the whole label/collision economy (**C**) and claims-about-subjects (**N**), which
  all assume utterances arrive already atomised.

---

## P. The hosted collapse: multi-tenant custody and phone-native provisioning

**Tier: node (workspace) · tell · pile · atlas.** The shaped direction is
[`docs/TENANCY.md`](docs/TENANCY.md); this section tracks only what is unbuilt. The premise it
follows from: every workflow env secret is parallel development that never runs for a phone
operator, so the Computer pipeline collapses into a **multi-tenant hosted concept** rather than
remaining the default, and the offline origin (**O**, the runtime) drives signing as the default
case.

- **Multi-tenant secret custody.** How a GitHub repo holds multi-tenant secrets *when it must* — a
  declared, bounded custody posture. The shakeout that forced it: a Tell nearly shipped as a global
  registry for all polls ever made, and was taken down a notch to **per-node credentials** (a Tell
  holds credentials for itself, used to service its multi-tenant piles; ownership of the Tell never
  reaches into a pile).
  - **Blocks:** the canonical site as an honest multi-tenant host; plural operators adding someone
    else to a Tell they made; anything token-per-poll shaped (non-viable on the first go without it).
  - **Built (rework slice 5, #61 — the declaration and its enforcement):** every secret-bearing repo
    carries **`keys/custody.yml`** (per-secret: kind, minter, holder per posture) and
    **`bin/check-custody`** fails CI on any workflow reading an undeclared secret; this workspace's
    manifest is checked by the tell engine's checker through its code-vs-data seams
    (`antibody.yml`). The bootstraps' never-echo promise is now *tested*, not asserted (tell test
    [15]: gh stubbed, the exact installed bytes proven absent from the console).
  - **Open remainder:** the *hosted* half — custody of tenant secrets a host holds on behalf of
    others (per-tenant namespacing in a worker/KV store) — lands with the host-minted item below.
- **Host-minted credentials.** Credentials the host generates that **obviate host-level secrets for
  storing client secrets** — mint on demand instead of warehousing. Subsumes the `TELL_POST_TOKEN`
  graduation (**F**): the scan-time worker-minted short-lived token, under per-node custody (a
  GitHub App is rejected — `tell …/docs/submission-credential.md`).
  - **Blocks:** retiring durable semi-public credentials from QRs; kiosk flows at scale.
  - **Sketch (unbuilt):** the Tell's own worker mints; expiry rides in the mint; the repo secret
    shrinks to the minting seed.
- **Safe key reuse.** When a node needfully reuses a key across gestures (signing, registration,
  vouching), the rule that makes reuse safe rather than habitual.
  - **Blocks:** small operators who will reuse keys regardless; auditability of what a signature
    *means* when one key serves several namespaces.
  - **Built (rework slice 5, #61 — the declaration and its guard):** each repo's
    **`keys/custody.yml` `namespaces:`** section states which key serves which namespace
    (`TELL_SIGNER_KEY` → `data-pile` + `tell-poll`; data-pile verifies only; atlas declares none —
    explicitly), and `bin/check-custody` fails CI when a **new namespace appears undeclared**.
  - **Open remainder:** per-posture reuse rules beyond namespaces (the Mobile device identity
    serving QR provenance *and* gesture-gated attestations is one key by design — state when that
    is the rule and when it must split).
- **Rented data-pile provisioning — the gate.** Provisioning *piles* in a rented interaction model
  is what makes any GitHub-side bootstrap/maintenance work of effect; the Tell doesn't need to do
  it, the **workspace running it** does.
  - **Blocks:** everything hosted; the market below; the Computer track earning its keep.
  - **Built (rework slice 3, data-pile #59 companion PR):** `data-pile bin/pile-new {plan|fill|create}`
    — the one-gesture stand-up (template-generate, fill, handshake entry), two postures
    (`--recipient`, device-minted via slice 2's `age-mint.mjs`, no identity host-side; `--keygen`,
    Computer) — and `provision.yml`, the rented flow: recipient-only inputs, `PILE_NEW_TOKEN` as the
    provisioner-held create credential, and the **custody rule enforced in code** (`--provisioner`
    with `--keygen` hard-fails — a provisioner never touches an identity). The pile is stamped
    `provisioner:` (the attestation below, minimal form).
  - **Open remainder:** the workspace-side wiring (a civic-node running the provision flow for the
    piles it fronts, at registration time); merge-consent coupling (**B**); the richer rented
    lifecycle (renewal, transfer — couples **G**).
- **Spec-or-attestation for third-party pile-managers.** A market that manages piles for people is
  still solving multi-tenant, and it must not be *possible* to solve it wrong.
  - **Blocks:** delegating pile management without laundering custody.
  - **Built (rework slice 6, data-pile #62 companion PR — the grammar and its travel):**
    `pile.yml` carries `provisioner:` (who) + `provisioner_spec:` (what they speak —
    `data-pile/pile-new/v1`, or `homebrew:<id>`; data-pile `CONTRACT.md` → "The provisioner
    attestation"). Our tooling always stamps both; the attestation **travels** — the handshake
    entry and the offline exchange (`register-exchange.mjs`) carry it into the Tell registry, so
    anything consulting `_data/piles.yml` sees which piles are managed and by what. `bin/ingest`
    notices (never fails) a `provisioner` without a spec.
  - **Open remainder:** the richer grammar — manager identity as a *claim about a subject* that
    others can endorse or contest (**N**), and any market-side verification beyond the notice —
    waits on real rented use, as planned.
- **Offline representation of PR-consent.** The propose/merge consent gesture, represented between
  offline origins as an **exchange of QR scans — id and receipt data** (open and merge without
  GitHub in the loop). Couples to **B**: the registration-idiom family inventoried there is the
  surface to cover, member by member.
  - **Blocks:** consent between phone operators; Tells provisioned like group chats
    (`anecdote …/docs/system-viewer.md` has the many-Tells-one-origin model).
  - **Built (rework slice 4, anecdote #60 companion PR):** `anecdote …/composer/register-exchange.mjs`
    — `openRegistration` packs a §B-family entry (all four registries, strict shapes) into the
    transfer envelope; `mergeRegistration` signs a **consent receipt** binding that exact envelope,
    proposer, and verdict (`merged`|`declined`); `verifyConsent` re-checks the pair from anyone, zero
    secrets; the pair **replays onto the mirror** as the ordinary idiom (`registryYaml`/`branchFor`
    emit the family's own entry + branch forms). Travels over the existing carrier (chunk/reassemble).
  - **Open remainder:** the chamber UI (scan → confirm → counter-scan); wiring a receipt-replay into
    the registries' PR flows (couples **B**'s validation — a replayed pair is exactly what the
    branch/signature check should recognize); gesture-gating the merge as a standing policy.
- **`age-keygen` without a VPS.** The one bootstrap secret that could not be generated in CI *or* on
  a phone; iPad operators fell back to free cloud terminals and key exfiltration.
  - **Blocks:** phone-native pile bootstrap; the premise above, applied to the pile's own identity.
  - **Built (rework slice 2, anecdote #58 companion PR):** `anecdote …/composer/age-mint.mjs` — the
    recipient keypair mints in the browser on **platform WebCrypto X25519** (Baseline since 2025; no
    vendored curve — only bech32, a wire format, is implemented), the identity stays on the device
    (gesture-gated export provenance via `attestRecipient`), and `age` remains an export format:
    verified **byte-interoperable** with the real tool (`age-keygen -y` agrees; `age` encrypt →
    identity decrypt round-trips). data-pile `keys/README.md` → "Minting without a VPS" is the
    operator path; `setup.yml` stays as the Computer-posture fallback.
  - **Open remainder:** the wider `seal-enough` boundary (anecdote `docs/git-enough.md`) — sealing,
    not keygen — and **O** (supply/verification of the instrument that does the minting).

---

## Q. Pinned live filters and the labeling commons

**Tier: tell (the filters) · atlas (the range) · anecdote (the instrument).** Surfaced while shaping
Dark Mode (#76); the labeling half should be solved **before the offline origin steals the show**
(#80 is the design round).

Joining an Atlas puts a lot in reach — connected directly, and secondhand where the Atlas has
friends. Filtering it must not fall on every member: **search stays the archives posture** — fully
capable, never hard, but it feels like going to the archives, looking for what you want. What *comes
to you* instead is the Tell's **last-mile benefit**: the Tell pins live filters and publishes
**dynamic lists of what's out there** for its community to fetch — and, probably, discuss locally.
Not push: "the RSS of it" is setting your dynamic searches and seeing them populate.

- **Pinned live filters (the feature).** A Tell designates keyword/label groups (config — maybe per
  category of information); its job is to read the Atlas(es) it is registered to — there may be
  several — and examine what fits each filter. Population is pull all the way down: every Atlas
  already pulls in what's public about its friends, so the Tell inherits the whole **one-hop
  discovery range** without any new reach.
  - **Blocks:** the benefit of being on a *specific* Tell (being on one that tracks the right
    subjects for you is just fine); the **inoffensiveness of starting your own** — a fork here is a
    new light in the constellation that might *connect* with you (a little atlas between yourselves;
    mailboxes kept on each other), never the GitHub fork-vs-star anxiety. This is a gesture the
    design wants to be true.
  - **Sketch (unbuilt):** filter groups as Tell config (the per-poll-constitution pattern —
    reviewable data, not code); the dynamic lists published like `/polls.json` / `matches.json`
    (build-free, fetchable, honest about freshness per the snapshot discipline); the Tell reads its
    Atlases on its own cadence.
- **The labeling commons (how labels get made at the public layer).** Filters presuppose labels, and
  tags are a miserable way to perform search. The labeler has run **local-side only** (§O). Three
  candidate mechanisms, deliberately undecided:
  1. **The Tell's own labeler as a service** — the same singular pinned instrument (§O: one
     reducer, cold-loaded, never a fork) run Tell-side over what its filters sweep.
  2. **The cooperative public queue** — merely accessing it once makes you perform a label it needs
     done (a poll's, or public information generally). Unsupervised by design: a **proof-of-
     cooperation handshake**; probably more than one label per access.
  3. **Jury by gesture** — label tasks riding user-authentication gestures, so an attestation
     carries **the signature of the crowdsourced person who labeled it**: identity never revealed,
     but the assignment known — *we know exactly who we gave it to* — a random jury, so to speak.
  - **Blocks:** any filter better than raw keywords; #76's lists; local discussion over them.
  - **Consent is the membership contract, not a per-act beg.** Cranking the gears is **what you
    take on when you join a Tell** — named plainly in the joining contract, which asks a little
    more than before. If you do not want to be generating the public labeling of the people you're
    around on that Tell, that is natural pressure to **leave** — and refusal-as-exit is the point,
    not a failure mode: it is the exit system (`VISION.md`) doing its work. The lesson lands early
    in someone's exploration of the tool — **leaving is always an option** — and subliminally
    highlights that you do not have that option in the real world; make that culturally implicit.
  - **The per-act surface is an at-a-glance approval** — you're shown the label reduction and wave
    it through *as long as it's not obviously wrong*. That glance is the **accountability** the
    headless server runs never had: it should feel automatic, but a person did it, and the jury
    assignment records that — **accountability metadata, not identity leakage** (the
    revocable-nonce discipline applies).
  - **The crank is also the room's light.** With the Tell pinning the filters, *lighting up the
    room slightly* falls to the members: making random contact with the polls on your own Tell —
    approving their reductions at a glance — is also how members see **who their neighbors are**.
    A Tell is not just a cloak of secrecy held close; the crank work is the neighbor-visibility
    surface.
  - **Self-regulation falls out of the economics.** If we all turn a crank to make the stateless
    thing go, then when **more is being posted than there are people frequenting it**, the backlog
    is the visible, honest signal — no moderator needed. Giving members more reasons to leave is a
    *good* thing: people organically do the work of segmenting the ideas and what they stand for
    personally. **Rejection becomes a powerful growth signal** (speciation, not amendment — the
    same law `VISION.md` states for constitutions, now operating at the membership grain).
  - **Constraints (non-negotiable):** the instrument stays singular and pinned (§O) wherever it
    runs; the crank duty is disclosed **at joining**, never discovered mid-gesture.
- **A board's categorization is not the author's own tags, and must not be.** The tags a piece
  declares about itself and the labels that place it on a subject board (*"this is local
  journalism"*) are **different objects with different authors**. Self-declared tags are a claim;
  board placement is a finding, and it is the labeling commons above that produces it. Collapsing
  them turns a board into a self-promotion surface where the loudest self-description wins, which is
  the exact failure the commons exists to avoid. **A piece never places itself.** (The derelict case
  below is the one deliberate exception, and it is named as a degradation.)
- **Everything above is blocked on a reducer that does not work yet.** All three candidate
  mechanisms presuppose an instrument that can produce a label; the honest status is not "local-side
  only" but **not yet arrived at** — it has been attempted and has not landed. Until it does there is
  **no work to hand anyone at contact**, which means §R's crank has nothing to turn and the labeling
  commons cannot start. This is the dependency to state plainly rather than discover: **the crank is
  the mechanism, labeling is the work, and the reducer is what makes the work performable at all.**
- **The subsidy stopgap — and the reason it must be marked.** While the mesh is small, a node may
  **float the labeling itself** — an operator covering a large share of traffic, plausibly with an
  agent API standing in for the reducer. That is a legitimate thing for a better-resourced node to do
  and it is not cheating; it is the node-tier form of §R's standing crank-commitment (*"I'll float
  it for a while"*), and it is what lets a board exist before anyone else has arrived.
  - **But a subsidized label is a different claim from an instrument label, and the difference has
    to be recorded.** §R's authenticity detector reads **label-convergence between two peers running
    the verifiably same pinned instrument** — a cracked agent diverges. A label produced by a cloud
    API did not come from that instrument, so it carries none of that signal; if subsidized and
    instrument labels are stored indistinguishably, **the detector silently starts reading noise as
    agreement** and the Sybil resistance §R claims for free is quietly gone.
  - **So: provenance on every label — which labeler, of what kind.** Cheap to record now, and
    unrecoverable later, because a corpus of unmarked labels cannot be sorted out after the fact.
  - **Open:** whether a subsidized label is provisional (re-labeled by the instrument when one
    exists) or permanent-but-flagged; and whether an operator subsidizing most of a board should be
    visible to readers as such.
- **Filter semantics over labels.** How search actually works over label hierarchies — couples the
  progressive document labels (#79) and the label/collision economy (**C**). Unknown on purpose;
  the honest starting point is "keyword groups," upgraded as the label economy matures.
- **The derelict case — report, don't moderate.** The terminal state of "more posted than there
  are people frequenting it": the pool thins until an author must approve **their own** content's
  label reduction (self-assignment). **Moderation is the wrong tool** — the server withholding or
  judging content is the machinery this constellation exists against. The Tell's *whole* response is
  to **publish a graded figure of its own self-signed traffic**: a coarse tier (the vouch-gradient /
  Atlas "coarse standing, never raw counts" discipline — a band, so the figure itself can't be
  micro-gamed), attested by the Tell about **itself**, beside the govern transparency it already
  publishes. Self-attestation, not enforcement; a **line, not a gate** (Atlas `CONSTITUTION.md`).
  Nobody's post is withheld on this basis. Readers, would-be members, and a joined Atlas's rollup
  read the grade and judge — a Tell running mostly on self-signed traffic is *visibly* talking to
  itself, and **the exit system does the rest** (a derelict Tell is exit firing at the room grain:
  rejection as a growth signal, at room-death).
  - **Measure the room, not the author.** The grade is computable *because* the jury draw already
    assigns each label to *someone else*; a self-draw is a reading of the **room's** health taken
    for free at post-time — so you never detect retries or hold per-author rate state (the state
    token-is-authority refuses; **F** deferred exactly this for raw submissions, but the labeling
    layer *has* the signed member identity submissions lacked). Self-signed = one fingerprint as
    author **and** juror; the Tell counts it into the grade (it holds the assignment map —
    accountability metadata, never identity leakage).
  - **Not moderation levers.** Govern's **`held`** stays what it always was — the honest "unjudged"
    verdict, never wielded as a throttle. The crank-debt cost-to-post (discharging labels on others'
    backlog) is the **membership contract**, not a derelict penalty — posting slows as the pool thins
    because cooperation genuinely costs more, not because anyone is being rate-limited.
  - **Open (→ #80):** the grade's tiers + window; whether/how it rolls into the Atlas Tell-summary
    (health per Tell the directory can surface — the who-are-my-neighbors figure at room grain);
    who owes whom (crank-debt per-member across all posting, discharged against anyone's backlog —
    probably).

---

## R. Promiscuous exchange — socializing the offline origin at contact

**Tier: anecdote (the contact layer) · atlas (the ambassadorship) · tell (the same crank).** The
push cascade (§Q, #72) seen from the ground: not just carrying stacks and dropping them off, but
**promiscuously soliciting what we have for what others have** as we bounce near all kinds of
people. That is how the offline origin *socializes* its stuff — and where shared Atlases or
friends-of make two origins **ambassadors** who can *prove* it (they joined; the membership is
signed).

- **The reciprocal crank — the rider on every contact.** What "turning the wheel" (§Q) looks like
  between two phones: a **stack of bills to label as a batch**, or the minimum — you each turn **one
  unlabeled item from the other**. You do the work for them *and learn about it*, so the exchange is
  growth, not a chore; taking a copy never deletes their copy — **you just saw it, so you can
  remember it**. Same singular labeler as everywhere (§O); this is the offline-origin face of §Q's
  commons / #80.
- **Not homework — the tick-tock of the clock.** Headless by default: the labeler runs as fast as it
  can on your own unlabeled inventory, and **unlabeled things around are not a problem if you have
  friends** — your phone gets help at every contact. The goal is *automatic*, not a task queue at
  every turn; the operator supplies a **standing commitment of their own** (a crank budget / policy)
  so consent is given once, not begged each time.
- **The supervision ladder is the consent ladder we already have.** "We were prepared to trust the
  headless version; what we want is the **option** of supervision." That option is exactly the
  probe-line ladder (`anecdote docs/probe-line-consent.md`, `grants-panel.mjs`: ambient / confirmed /
  standing): **hidden/headless** = a standing grant; **soft miniaturized notice** ("here's the label
  I made — tap to see") = ambient disclosure, itself optional so it never turns spammy;
  **show-and-approve** = confirmed, solved in front of you. Same three rungs, applied to labeling.
- **The mutual scan is the consent.** Two phones scanning each other **writes on the real-world
  consent layer** — the same physical layer a poll request writes on. The face-to-face scan *is* the
  contact-layer consent gesture, distinct from §Q's membership-contract consent: that is what you
  take on to *belong*; this is what you agree to at *contact*.
- **The cracked-agent detector — the border.** Once your things are labeled, you can **feed a
  stranger a pre-labeled item and see what they say.** The QR is a **border**: we do not control what
  we are scanning, or who made it — a faker can match the wire format. What they *cannot* cheaply
  match is the **behavior of the singular pinned instrument** (§O): two genuine peers running the
  verifiable same reducer **converge** on a label; a cracked agent that only mimicked the frames
  **diverges**. So label-convergence is a **behavioral authenticity signal** — soft, not
  cryptographic (frames are copyable; instrument behavior is hard to fake) — that feeds friend
  judgment (verify-from-anyone, act-on-friend-list; `anecdote composer/transfer.mjs`), never an
  auto-gate. Sybil / bot resistance at the physical border, for free, out of the crank you were
  already turning.
- **Why it hangs together:** the singular instrument (§O) is what makes *both* the reciprocal crank
  trustworthy *and* the detector possible — a fork would break the convergence the detector reads and
  the commons trusts, in one stroke. Consent is doubled and both halves ride the existing ladder (the
  mutual scan; the standing supervision grant) — nothing snuck in undisclosed.
- **Open (→ #72, #74, #80):** how the client *chooses which item to socialize/offer*; the batch
  ("stack of bills") vs single-item protocol; dedup across the promiscuous mesh when everyone keeps
  copies (couples the newer-than-yours snapshot discipline, #71/#72); the detector's exact
  challenge-response and its false-positive posture; the concrete shape of the operator's standing
  crank-commitment (budget? rate? "up to N per contact"?).
- **The crank runs at the cloud layer too, and DNS is what makes it possible — for now.** The
  reciprocal crank above is written phone-to-phone, but the same exchange should ride **every
  privileged gesture**, including the ones made against a hosted node. Posting to a Tell is a
  proof-of-identity gesture; the position is that it should also **process some of the server's
  outstanding work** — equivalent exchange, not a favor. *"I'm not only giving something to the
  server, I'm processing some of its needs along the way."* Ideally **tunable**: an operator sets
  how much a gesture costs, and a participant who posts more carries more.
  - **What DNS buys while we have it:** the cloud can reach down and hand a browser work as though it
    were *another phone held out to you* — the same privileged gesture, no second device present.
    That is a **temporary affordance, not the destination**: on the gravel path it is phones and QRs
    again, and the crank has to already mean the same thing in both places or the hosted case will
    have quietly grown a different protocol.
  - **Joining is how you get the work.** People admitted to a Tell help process its traffic by using
    it. That is the honest version of "membership has obligations" — the obligation is the thing you
    were doing anyway.
- **Coverage, not just contribution — the first-ten-percent failure.** Work handed out at contact
  has to be *distributed*, or every carrier verifies the same easy front of the queue and the tail is
  never touched. **Repeat verification is wanted** — several independent records that a thing was
  seen is the point, not waste — so the goal is not deduplication but **spread**: a distribution that
  **heals into something coherent after chaos**, rather than one that assumes an orderly mesh. It has
  to survive carriers who never meet, go offline for months, and arrive all at once.
  - **Witnesses, not carriers, are what must be legible.** When the work comes back as a pull request
    on the node, it does not have to reconstruct who ferried what. **Knowing who *saw* a thing is
    sufficient and is the durable claim**; the carriage path is incidental and may stay disparate.
    Recording witnesses also keeps the carrier from accruing an authority it was never given — the
    D10 §3 distinction (an author is not a distributor) applied to verification.
  - **Open:** how a client decides *which slice* is its share without a coordinator; whether the
    slice is self-assigned (hash of your identity over the queue?) or offered by whoever you meet;
    what "healed" means concretely when N witnesses of the same item arrive by different routes; and
    whether a node can see its own coverage well enough to ask for the parts nobody has taken.

---

## S. Survival: origin seizure, binding the queen, and relocation

**Tier: anecdote (the origin) · node (the home).** The premise Dark Mode and CONSTITUTION both
rest on, stated plainly for agents: **assume the online origin can become unresolvable for long
periods, or be seized** — with whoever holds it trying to serve a **new worker that does other
things**. This is what makes the promiscuous layer (§Q, §R) a *remedy* rather than a nicety — a fix
for the lack of socialization in a world commercialized to list nothing it cannot make money from.
**DNS is not our lease on life; it is a callsign** (`anecdote.channel` happened to be where you got
the tool), and we socialize precisely so we do not *need* it. Securing **CONSTITUTION** means having
answered what happens when the origin is gone or taken.

- **Bind the queen.** The service worker must do **only what we want** — its powers cuffed to our
  intent, its side-channels in the elevated environment closed (CSP is the current imagining, not the
  whole list). The pin (anecdote `docs/origin.md` — firmware pin + SW enforcement; `gesture.mjs`
  names the swapped-SW **"queen"**) is the start; the seized-origin case origin.md called
  *unpreventable* is what this must actually answer. **Software updates are unavailable except by the
  direct socialization CONSTITUTION requires** — which is *why* the milestone needs the side-channel
  exchange to constitute the user into a document at all.
  - **If the origin is GONE:** a lease-on-life problem — no updates, no re-serve.
  - **If the origin is SEIZED:** handcuff the captor to our work immediately — even having them
    **sign our clearly-poisoned artifacts**, which doubles as a **call for aid**: a
    restoration-by-update signal that something is wrong.
  - **A candidate for "the concrete queen-binding beyond CSP":** anecdote
    [`docs/atlas-index.md`](https://github.com/FCCN-ANTIBODY/anecdote.channel/blob/63e4d74a35f9985758bdf0fdb250d0c95f973355/docs/atlas-index.md)-adjacent
    work (anecdote#92) is shaping a dumb-shell-iframes-control-center split for its wildcard-served
    "bottle" origins — the storage-bearing page stays deliberately minimal, and any privileged logic
    lives in a separate control-center origin, invited in only as a guest iframe on the same
    probe-line/consent-ladder terms as everything else. If the queen (the SW / privileged control
    surface) can *only* ever act by being iframed in, she cannot reach out on her own initiative — a
    page that never invites her in is permanently unreachable by her, no CSP required to enforce it.
    This sharpens `docs/single-attention.md`'s existing "no *initiating*" line (today a temporary,
    user-held pause via the stick) into something structural and permanent. Not yet resolved: what a
    seized origin's own served shell would need as its *unprompted* minimum job (it still has to boot
    and serve *something* without a visit) — tracked on the anecdote side as an open audit of `sw.js`'s
    minimum responsibilities under this constraint.
- **Relocation — the stargate.** Survive a collapsing universe by moving out: **Castling** (git-
  enough's Castle — swap the online repo for the local one) generalized to **egress across mediums or
  to a new domain**. Doomed to cat-and-mouse, we must be able to **evict our storage from this origin
  and take it elsewhere** — the worker, the troves, the maintenance tasks, all of it. Knowing *how*
  is what lets us call CONSTITUTION **secured**: a **stargate ready before we know what to connect it
  to.**
  - **Trusting a new home.** The test for a would-be home must be written *before* the options
    appear, so we can apply it as they come. (A home you launch yourself is up exactly as long as the
    callsign is, anyway.)
  - **The HOME document.** Knowing our offline origin is the ability to make a meaningful **manifest
    for shipping out** — made passively, the way the constitution is, about **what home looks like.**
    Extract the home-shaped concerns out of your constitution into a **HOME document**, unused until
    it is ready to be sent — **signed by itself, through the stargate.** Relocation is first contact
    in reverse: **verifiable self-dehydration to a QR that matches the first-contact you got it
    from**, showing every intent — **our lessons themselves the proof of what a better home would
    have to mean.**
- **Open (→ CONSTITUTION milestone):** the concrete queen-binding beyond CSP; the poisoned-sign /
  call-for-aid protocol; the stargate's egress adapters (medium, domain); the trust test for a new
  home; the HOME document schema and its self-signed ship-out.

---

## T. The research tier: the private notebook, and who is allowed to find any of it

**Tier: anecdote (the origin) · node (the journal) · atlas (discovery).** An **edit mask** — a signed
diff stencilled over a *content-addressed version* of a target, proposed as D13 in
anecdote.channel#214 — is publishable by anyone and owed acceptance by no one. Subscribing to
someone's is subscribing to a bottle. Publishing them habitually is not a new role: a stream of
signed bottles from one identity on a cadence **is a journal**, whose citations happen to be masks
rather than pieces, which also makes "the mask grew until it was the work" a change of proportion
rather than of format. None of that is what is open. What is open is the tier *underneath* a piece —
the private, unredacted material a piece is built **from** — and whether any of it can be found by
someone who was not already following the author.

- **~~The unredacted input has no home, and it cannot be a directory.~~** *Answered by E3
  (`notes/civic-node/study/proto-issues/exhibits/E3-sealed-prose.md`), and better than the answer here was.* This item
  argued the input/output split had to be a **repository/bottle boundary rather than a path**,
  because a journal repo is public and path separation leaks through stray adds, retained history
  and over-eager ejection. E3 removes the need for a boundary at all: **the draft lives in the pile
  encrypted and publishing is key release**, so an *ejected piece is a disclosure state, not a
  structural difference*. There is no plaintext in the public repo to leak, and no second "public
  version" to keep in step. Retained here rather than deleted because the reasoning that made the
  weaker answer look right — public repo, therefore separate location — is the reasoning someone
  will re-derive.

- **The two disclosure geometries have never been composed, and the seam is the unfixable kind.**
  E3 seals prose with **HKDF fan-out**: one root per piece, per-span keys derived from it, so
  releasing span 5 says nothing about span 6 and selective redaction works. A data-pile seals with a
  **forward hash ratchet**: `K_{seq+1} = sha256("ratchet:" || K_seq)`, and per its CONTRACT
  "revealing `K_n` discloses blocks `seq ≥ n` and **never** the blocks before it" — a suffix, never
  a selection. Both are right for their own job. They compose badly, and nothing states how they
  nest.
  - The question that decides it: **is a piece's E3 root ever delivered as a pile block?** If it is,
    the ratchet subsumes the fan-out — revealing that block's `K_n` yields the root, the root
    derives every span key, and per-span redaction silently stops working while still appearing to.
    It would also disclose every *later* pile block, so publishing one early piece would pre-open
    everything filed after it.
  - E3 already leans the other way — "D8's posture applies unchanged: the keeper vends the
    capability, never the root" — which puts the root with the keeper and outside the ratchet. That
    is probably the answer, but it is currently an implication rather than a statement, and E3's own
    warning is that **granularity cannot be re-chosen once plaintext is out**.
  **Blocks:** sealing any real corpus. This is cheap now and unfixable later, which is the specific
  shape of thing this file exists to catch.

- **Append-only and retention policy want opposite things.** D13 records that a mask's cache vault
  may be squashed, force-pushed or purged on a cadence — per top-level domain, so an untrusted TLD
  keeps only the latest copy. That holds while a pile stores **digests** of what it witnessed. It
  stops holding if piles move to ingesting the **payload diff** (the fast-forward-bottles direction,
  civic-node#105), because an append-only tank that carries content cannot discard it: the only
  deletion primitive is D7's enumerate-and-destroy on the whole origin. Either hearsay snapshots do
  not belong in a pile, or "retention" means *destroy the pile*, not *trim it*.
  - **Answered: both, because they are two different piles.** A **published research pile** wants
    append-only — the witnessed history *is* the value, and nothing should be trimmable. A
    **private browsing cache** wants limits, and append-only is the defect. Same machinery, opposite
    requirements, so a retention setting belongs only to the second and must never be offered on the
    first.

- **The private tier is a GIT REPOSITORY behind a mask, and that settles the shape if not the name.**
  A profile mask is now explicitly backed by a repository: one mask applied across many sites, notes
  kept per site, the whole thing compressing into the one piece eventually written. That makes the
  tier an ordinary repo with ordinary history — not a bottle, since *a bottle is the QR distribution
  form of a space whose root happened to be git*, and the git history is already tracking itself
  inside it. Bottling is a thing you may later do **to** it.

  The name is still open. *Desk* remains the candidate: newsroom-native, pre-publication, personal,
  carries the many-subjects-one-person sense, collides with nothing taken. **Blocks:** nothing
  mechanical; blocks writing about it consistently, which is how two homes for one fact start.

- **The three tiers, and where encryption actually enters.** Settled shape for the input/output
  problem, and it is not the same answer as E3's:
  1. **The dossier** — original writings, clippings, private sources. A plain repository. **Not
     encrypted, and does not need to be**: it is private by not being published, not by being sealed.
  2. **The pile** — what you *selected* out of the dossier while preparing an exhibit. A deliberate
     act, never a compelled dump of everything upstream. **Encryption enters here, and its job is
     proving you had it, not hiding it.**
  3. **The journal output** — manifested from the pile, redacted or not, into the piece's own folder.
  So the pile expecting that folder to be an output was right all along; what was wrong was asking
  the same location to hold tier 1.

- **"It predates the pile" is a claim, not a proof, until something witnessed it.** The dossier
  existing before anything was sealed is worth being able to show — but git authorship dates are
  author-controlled, so a private repo can assert any history it likes. If that property is meant to
  carry weight, the dossier needs its own witness: its own pile, a published bottle, or a
  content-id fixed at a known time by someone else (D13's split — the date is testimony, the
  content-id is identity). **Blocks:** any claim of the form "I had this before I sealed it."

- **`you` is not mounted. Nothing exists but the decisions.** Checked against `origin/main`: `you`
  appears nowhere in `config/san-list.txt` or `config/sites.txt`, and the only file in
  anecdote.channel mentioning `you.anecdote.channel` at all is `docs/decisions.md` — that is, D9 and
  D12 describing it. No cert coverage, no listing, no keeper, no code.
  - **The price is one line.** `you.anecdote.channel` is already covered by the existing
    `*.anecdote.channel`. Masks at `<mask>.you.anecdote.channel` are one label deeper and need
    `*.you.anecdote.channel` — a single legal single-label wildcard, in a pack currently holding
    **12 of its 50** entries. Mounting is cheap; it simply has not been done.
  - **D12's keeper relocation is decided and unperformed.** Nothing has moved to `you.<apex>`, and
    PRF remains a note in `composer/gesture.mjs`. A session reading D12 could reasonably assume
    otherwise.

- **What the folders inside it are named is open.** Encoding the target URL as the folder name was
  considered and deliberately walked back: researching one piece touches many links, so the tier is
  a *stream* rather than a folder per target, and a piece is assembled from it afterwards. A piece
  has no name when the research starts. **Blocks:** the manifestation output layout, above.

- **~~Whether the notebook is itself followable.~~** *Answered: yes, and publishing is what makes it
  so.* Either shape works — a research bundle about a single piece, or one long comprehensive
  notebook that pieces are cut from over time. Making it public makes it followable, and the
  mechanism is already there: as the notebook changes the pile writes **diffs**, so it witnesses the
  repository's own history *even when that repository rewrites its own*. A squash or a force-push
  does not vanish; it appears as a rewrite.
  - **The bound, which belongs next to the claim:** the witness is **sampled, not continuous** — it
    only sees what a snapshot catches. A rewrite that happens entirely between two snapshots is
    invisible. "Witnessed history" must not be read as "complete history."

- **Whether an ejected piece carries its own research. Deferred on purpose.** Research could hang off
  the root journal, or off each ejected piece — the latter would make an ejected piece standalone and
  oblige it to support its own exhibit reveal. **Not that way yet**; the root journal case is the one
  being built. Recorded so it is not re-litigated as though undecided.

- **Atlas has no ingestion, and that is the actual blocker for all of it.** Tell manifests anecdotes
  out of a data pile and posts them in the clear; Atlas has to ingest those and bake them into its
  directory view before anything published here — mask, notebook or piece — is findable by a
  stranger. Until then discovery is entirely word-of-mouth and every tier above is invisible.
  **Blocks:** §M cross-node discovery, and the whole point of publishing a mask.
  - **A door to leave shut while building it.** Masks are discoverable **by author, only** —
    you followed a person and their masks arrive. "Show me every mask on this URL" is the obvious
    next feature and must not be built: it is a registry (rejected in D4/D7 for the name-is-a-key
    property) *and* it is the failure mode that turned every previous web-annotation layer into a
    harassment surface. The absence of discovery-by-target is load-bearing for safety, not an
    artifact of the no-registry rule, and that is not obvious from outside.

---

## U. The directory is Atlas's work, and it is being done in the wrong repository

**Tier: atlas (whose office this is) · anecdote (where it currently runs).** `anecdote.channel`
publishes a directory of the constellation: `scripts/sync-sites.mjs` probes every host in
`config/sites.txt`, resolves `repo:` entries through the GitHub API, checks each name against the
TLS coverage in `config/san-list.txt`, and writes `sites.json` — which `index.html` fetches at
runtime and renders, falling back to a bare standing-by message when it is absent.

**That is a directory of sites, and a directory is Atlas's office** (`AGENTS.md`: *"a directory of
Tells + reflecting gateway"*). It lives in anecdote for an accidental reason — that is where the
deploy hook happened to be. The intended shape is Atlas building and serving it, and anecdote
**embedding** it rather than generating it.

- **It is the only reason anecdote needs a build at all.** Everything else in that repository is
  served exactly as committed — the design it states about itself, and the property that makes it
  publishable anywhere with no toolchain. Move the directory out and anecdote becomes static files
  and nothing else: no build command, no API token, no generated artifact, no build-time failure
  mode. That simplification is the point, not a side effect.
  **Blocks:** nothing today; it is the difference between a host that must run a build and a host
  that must only serve.

- **Three things must travel with it, and each fails quietly if it does not.**
  - **The TLS guard.** `sync-sites.mjs` *fails* when a listed host has no certificate coverage.
    That failure is what stops a name being published before its certificate exists. It has to keep
    failing something on the Atlas side, or it silently stops guarding.
  - **The token.** `repo:` entries are resolved through the GitHub API; unauthenticated that is 60
    requests an hour, and **a rate-limited lookup reads exactly like a site that is not there** — the
    entry vanishes from the directory rather than erroring.
  - **The empty-directory failure mode.** A missing `sites.json` does not error, it renders the
    standing-by fallback. `scripts/page.test.mjs` exists because that already happened once in
    production. Whatever serves the directory next inherits that obligation.

- **Embedding it re-opens a settled question.** If anecdote iframes a directory Atlas serves, that is
  a cross-origin embed, and D9's 2026-09-01 amendment records that `'self'`-based CSP refuses
  subdomains **in both directions**. The server needs `frame-ancestors` naming anecdote; anecdote
  needs `frame-src` naming it. This is the same trap as the journal engine's `frame-src` gap, which
  presented as an empty rectangle with no error a reader could see.
  **Blocks:** the embed working at all, and it will look like a rendering bug rather than a policy one.

- **Open: does the directory stay a build artifact, or become a live surface?** Generating
  `sites.json` at publish keeps the probe results honest as of a moment and requires a build.
  Serving it from Atlas as a live fetch removes the build entirely but makes the reader's view depend
  on Atlas being up. The first is what exists; the second is what "Atlas provides discovery" usually
  means. Choosing decides whether anecdote is ever built again.

---

## V. Red light, green light — cache policy is a derived state, not a preference

**Tier: anecdote (the origin) · node (every holder).** Whether a device may take new bytes from the
origin is already decided, and nothing acts on the decision. `composer/firmware.mjs`'s `pinDecision`
returns exactly this verdict — accept on first contact or a same-key roll-forward, refuse on a
different signer, a non-forward version, or failed file integrity — and `sw.js` records a refusal at
`pinSet("rejected", …)` and then carries on serving. The light exists; nothing is wired to it.

- **The two postures are in genuine tension, and the intuition about which is "safe" is backwards.**
  **Red** — hold, do not take new bytes — is the SECURITY posture: it is what stops a possessed
  origin swapping the shell under a holder (§S). **Green** — take the current bytes — is the SAFETY
  posture: it is what stops a holder being stranded on broken code with no reachable path to fix
  them. A frozen device cannot be rescued, and that failure has already been lived here: a demo page
  cached once was unreachable by any redeploy, purge, or change of host, because the request never
  left the browser again. Neither posture is simply safer; they protect against opposite disasters.

- **It must not be a user setting.** A holder cannot be asked to choose between those two without
  being handed the whole threat model, and the wrong choice is unrecoverable in one direction. The
  verdict is already computed from the pin; the platform's job is to act on it and to SHOW it, not
  to delegate it. **Blocks:** nothing today, because nothing acts on it either way.

- **What acting on it would mean.** Green: network-first for everything, shell rolls forward when a
  signature checks out. Red: shell frozen at the last verified version, non-shell still fetched, and
  **the reason surfaced** — today a refusal lands in IndexedDB where no holder will ever see it.
  A red light nobody can see is indistinguishable from a site that has stopped being updated.

- **Only one of the three caches is governed, and that is the part most likely to mislead.** A
  holder's bytes pass through the browser's own HTTP cache, the service worker's Cache API, and the
  edge. This verdict governs the **middle one only**. `precache` already bypasses the first with
  `cache: "reload"`; the third is now the origin itself rather than a cache in front of one. Anyone
  reasoning about "the cache policy" as a single switch will be wrong about two layers out of three.
  **Blocks:** any honest claim about what a holder is running.

- **THE CANARY DOES NOT DROP WHEN THE SIGNATURE DISAPPEARS, ONLY WHEN IT CHANGES.** This is the
  hole, and it is the cheapest move available to whoever takes the origin. `sw.js`'s
  `checkFirmware()` opens with:

      if (!signed) return { mode: "unpinned" };   // no manifest: pinning dormant

  — and it returns that **whether or not a pin already exists**. So a holder who pinned signer X
  meets a captor who simply does not serve `/firmware.json`: the fetch 404s, `signed` is null, and
  the function reports *dormant*. No refusal, no `rejected` written, nothing surfaced. The pin is
  only ever tested against a manifest that shows up, so silence passes.

  A captor does not have to defeat the signature. They have to omit it.

  **Never-pinned plus no manifest is genuinely dormant. Pinned plus no manifest is a REGRESSION**,
  and it is the one a canary exists to catch — an origin that was signing and stopped has changed in
  the way that matters, whether by capture, by rollback, or by someone quietly turning it off.
  Distinguishing the two is a missing case rather than a judgement call; what to *do* about it is
  the judgement call.
  **Blocks:** the canary meaning anything against the threat it was built for.

- **A canary only its own device can see is a weak one.** The verdict is derived locally, which is
  right — it must not depend on the origin to report its own capture. But a drop that lands in
  IndexedDB is witnessed by nobody. §S already reaches for the shape of an answer in the
  poisoned-sign / call-for-aid protocol; the holder-side half is that a drop should be **visible on
  the surface the holder already looks at**, and ideally carryable to a peer, so that two devices
  disagreeing about an origin is itself evidence.

- **Open: what a red light should do about a demo.** The shell is the thing worth freezing — it is
  pinned, versioned and load-bearing. A demo is a moving surface whose whole value is being current.
  Freezing everything on a refusal is simple and wrong; freezing only the shell is right and means a
  refused origin still serves fresh non-shell bytes, which needs an argument nobody has made yet.

---

## W. Anecdotes in a forward ratchet — the disclosure model is built for polls

**Tier: tell (the producer) · pile (the tank) · node (both, here).** Traced through the built
machinery rather than the intent, this is how a node stores an anecdote on its Tell:

1. `bin/collect-submissions` stages authorized submissions as plaintext JSON under
   `.submissions/<id>/` — a staging area, not storage.
2. `bin/rollup <id>` folds everything staged for that pile into **one plaintext digest block** on
   stdout. Empty stdout means nothing new and the pile is skipped.
3. `bin/deliver --block` encrypts that block under its own ratchet key `K_seq`, writes the
   ciphertext as `<seq>.enc`, and appends a **clear** manifest entry — `{seq, created_at, source,
   block, this_hash, prev_hash, ratchet_pub}` — a signed hash chain. A coarse voucher summary is
   promoted into the clear entry; the records themselves never are.
4. It lands at **`piles/<id>/feed/*` in the Tell's own served tree** — disk path == URL path — and is
   served as plain static, CORS-open, for the pile to fetch and verify.

So a node running a Tell publishes **ciphertext from its own site**, and the plaintext exists only
in staging, before the seal. There is no `piles/` directory in this repo yet: the storage is
designed and has never been exercised.

- **THE RATCHET IS THE WRONG SHAPE FOR ANECDOTES, AND RIGHT FOR POLLS.** `K_{seq+1} =
  sha256("ratchet:" || K_seq)`, so revealing `K_n` discloses **every block from `n` onward, forever**.
  For a poll that is exactly right: disclosure is one act at the end, and forward-only reveal is the
  feature. An anecdote stream is the opposite — items are made discoverable **selectively and
  continuously**, and publishing the key for anecdote #3 opens #4, #5, and everything the node ever
  seals afterwards. The mechanism cannot express "this one is public and the next is not."
  - This is the same collision recorded in §T for E3's prose: HKDF fan-out gives per-item keys that
    reveal nothing about their neighbours, while the pile's ratchet gives a suffix. Anecdotes need
    the fan-out shape. **Blocks:** any anecdote being made public without opening its successors.

- **The Tell is not blind, and the design says so.** `deliver` writes `inbox/seed.age` for the pile
  owner *and* `inbox/seed.tell.age` wrapped to the Tell, and the rollup handles plaintext before
  sealing. So the node operator can read submissions pre-seal — CONTRACT already names the exposure
  ("a raw answer is world-readable in its Issue between posting and sealing"). Fine while the
  operator and the author are the same person. **The moment members post, the operator is reading
  other people's unsealed words**, and that is a disclosure to state plainly rather than discover.

- **Open: does one block hold one anecdote, or a window of them?** `rollup` folds *everything staged*
  into a single block per window, which is right for poll answers and wrong for selectively-published
  anecdotes: a window is the smallest thing a key can open, so batching decides disclosure
  granularity. One anecdote per block makes per-item disclosure possible and makes the block count
  the anecdote count, which leaks cadence. Neither is obviously correct; the choice is currently
  being made by a batching convenience rather than by an argument.

---

## X. Two things are called a data-pile, and nothing bridges them

**Tier: tell (the floor) · pile (the repo) · anecdote (the keeper between them).** This is the one
that keeps swallowing every other thread, so it is stated as a fact about the code rather than a
worry.

**The FLOOR's pile.** `floor/floor.mjs`: *"The name is a KEY, not an address. Every
`<name>.tell.anecdote.channel` serves this same page… typing a made-up name MINTS one… a data-pile
is a PRIVATE repo, never deployed, never addressable — its questions arrive in the vault only by the
owner's own gesture (pasted in from cold storage, **or created right here**)."* It exists the moment
someone types a name, lives in that hostname's same-origin vault, fetches nothing, and holds no
credential. It is fabricated by *use*.

**The REPO pile.** A fork of the `data-pile` template with `pile.yml`, an age recipient, a
`PILE_AGE_IDENTITY`, a forward ratchet, and blocks a Tell seals to `piles/<id>/feed/*`. It exists
when `bin/pile-new` makes it, and it is provisioned, addressable and CI-bearing.

**They share a slug convention and nothing else.** `pile-new` knows the id "doubles as the pile's
Floor hostname" — that is the entire coupling: a naming rule, in a comment. There is no export from
the vault to a repo, no import from a repo into the vault, and neither side can produce the other.

- **The floor fabricates a pile and cannot authorize one.** Which is correct by D8 — the room is
  "the least-trusted code in the system, a wildcard-served dumb shell" and must hold no credential.
  But it means the surface where a person actually *meets* their pile is structurally incapable of
  granting them anything, and the surface that can grant (the keeper) has no pile-shaped thing to
  grant against. **Blocks:** every route attempted so far. Authorizing the journal's pile, giving a
  contributor access without GitHub, arming an unarmed role — each ends at this seam.

- **The question is which one is the pile.** If the vault pile is the real one, the repo is a
  durability mirror and the ratchet is the wrong disclosure model (§W). If the repo pile is the real
  one, the floor is a viewer and "typing a name mints one" is a fiction the vault maintains. Both
  readings are supported by something already written down, which is how it stayed unresolved.

- **THE FLOOR IS ALREADY A BOTTLE, IN THE CODE, TODAY.** `composer/bottle-uri.mjs` treats `tell` as a
  `<storage>` value exactly like `bottles`: *"the subdomain — `tell` for data-piles, `bottles` for
  arbitrary cubbies"*, one grammar `<label>.<storage>.<apex>`, one wildcard on the sub-sub-domain,
  the same `/storage/.<adapter>` facet. D4 lists them as two bullets of one decision. So a floor is
  not a different kind of thing from a bottle — it is a bottle under Tell's storage subdomain, and
  the addressing layer has never believed otherwise. "The floor is not real, provisioning it is
  real" is a correct reading of the code as it stands.
  - Which makes the ephemerality complaint answerable with what exists: **loading an existing pile
    is loading a bottle, and persisting one is evicting to a bottle** — D7's book remembers it,
    D11's capsule distributes it. The floor needed a saveability story; the bottle already is one.

- **So what does `*.tell` actually encode? Vouching, and only vouching.** D4's sole distinction
  between the two is whose office it is — *"Tell's subdomain; Tell's office is collection"* against
  *"Not Tell's to vouch for."* That is a real claim, not a naming preference. But D7 then introduced
  a **signed** `kind` at inception, carried in `bottle-attest`, precisely so a picker can trust what
  a bottle is *before connecting* — vouching by signature rather than by hostname. **A wildcard
  subdomain and a signed attestation are two mechanisms for one claim**, and D7 already chose the
  signed one everywhere else.
  **Blocks:** deciding whether `*.tell.<apex>` is load-bearing or is DNS doing a job a signature
  does better. Not urgent, and cheaper to answer before more names exist than after.

- **The iframe direction is a constraint, not a preference — and inverting it fights D8.** Today
  `floor/floor.mjs` says its one outward surface *"points at vanilla Tell"*: the dumb, wildcard-served
  room embeds the capable thing. That is D8's posture exactly — the room is "the least-trusted code
  in the system" and the keeper is "the capable child" it invites in. **Tell iframing a bottle
  inverts that**: the capable, vouching service would embed content it does not control, taking on
  exactly the exposure the shell pattern exists to keep out of it. If the inversion is wanted, it
  needs an argument against D8's direction rather than alongside it.

- **"There is only one clean room" is already true, and it is not a wildcard.** It is the
  **`data:` chamber** — `docs/origin.md`'s "offline-first shipyard of data:chambers": a
  `data:text/html` tab whose origin is **null**, which never uses a service worker, retains nothing,
  and is trusted purely by a transferred MessagePort over the probe line. So the three isolation
  mechanisms in this system are doing three different jobs and have been read as competing:

  | mechanism | what it grants | what it cannot do |
  | --- | --- | --- |
  | wildcard sub-sub-domain (floor / bottle) | a **persistent hermetic origin** — storage that survives | be cheap; each storage subdomain is a real cert and a real name |
  | `data:` chamber | **powerlessness** — null origin, nothing retained, capability only | hold anything, or act without a capable parent |
  | iframe + probe line | **capability transfer** without trusting code | exist without something capable on the other end |

  A bottle is where you **keep**; the chamber is where you **work**. They are complementary, and
  both are built. "You cannot load a bottle without the clean room" is a coherent rule and costs
  nothing new.

- **The polling spec and the floors are not two designs for one thing. They are ephemeral relay and
  durable room, and the difference is WHO KEEPS SOMETHING.** The QR-to-Tell path makes Tell a
  springboard: parameters carry the destination, the answer submits, and the respondent leaves
  **nothing behind** — which for a stranger answering one poll is the correct and kind outcome.
  A floor does the opposite on purpose: the label is a key into a vault that persists forever.
  - So the sorting question is not floor-versus-bottle, it is **does this participant keep
    anything?** A poll respondent: no — springboard plus chamber, no origin minted in their browser.
    A pile owner: yes — a bottle to keep in, a chamber to work in.
  - Read that way §X's "which one is the pile" softens: the vault is the **owner's** view, the
    springboard is the **respondent's** path, and the repo is the **durability and publication**
    form. Three roles of one thing rather than three competing claims — which still leaves the
    ownership act unanswered, but stops it being a contradiction.

- **Worth a research turn, and worth scoping first.** The subject is not "how do piles work" but the
  narrower: *what act makes a person the owner of a pile, and which artifact records it?* Everything
  else here — the control node, the passkey, the age recipient minted on the device, the keeper's
  origin-bound vend — are candidate answers to that one question, and none of them is currently
  connected to the others.

---

## Y. The springboard inside the carrier — where the DNS pointer rides in a QR that is not for cameras

**Tier: anecdote (gravel) · tell (the poll QR) · research.**

The poll QR carried a plain URL because that is the one thing a vanilla camera does: it opens
links. A gravel frame (`AC1|d|…`, `composer/carrier.mjs`) is not a URL, so a phone that does not
already have the app gets nothing from it — and after D14/D15 the frame is the thing being shown.
Onboarding therefore needs a **springboard code** somewhere in the picture: the smallest possible
pointer, DNS-routable, that a camera notices first — ideally large enough to be *the* thing it sees
even with a video running behind it. DNS is the one pointer the world's cameras already unpack;
what the others would be is unknown.

- **The instinct: eat into the QR's redundancy.** A QR survives up to ~7/15/25/30% module loss at
  L/M/Q/H, and the usual logo-in-the-middle trick spends that budget on artwork. The idea is to
  spend it on a *second, tiny QR* — the springboard — stamped over every frame of the video. Cap:
  at H the stamp can cover no more than ~30% of the outer code *minus whatever the camera is already
  costing*, and every frame pays it. Whether a phone camera, shown a big code with a small code
  inside it, reliably reports the small one is not known and would have to be measured per OS.
- **The fountain makes the cost different from what it looks like.** The rateless stream is the
  redundancy; per-frame error correction is only dent detection. A frame that fails to decode is
  one more droplet the camera has to catch, not a lost byte — so "eating into" the outer code is
  cheap on the gravel side and expensive only for the vanilla camera that needs the outer code to
  be *ignored*. That is the opposite of what the overlay wants.
- **A cheaper shape to test first: the frame *is* a URL.** Prefix every frame with the springboard —
  `https://<bottle host>/#AC1|d|…` — so any single frame a vanilla camera reads opens the bottle's
  host with a droplet already in the fragment, and our own decoder just strips the prefix. Cost is
  ~30 bytes per frame against a 256-byte block. Nothing is overlaid, nothing is stylised, every
  frame is a springboard, and the fragment never leaves the device (it is not sent to the server), so
  the first-contact page receives the pointer without the network learning anything about the
  payload. The layout tile prefixed the same way carries the signed manifest to the landing page on
  the first scan. This is a proposal to measure, not a decision: it needs a camera test on iOS and
  Android for (a) a bare host vs a scheme-prefixed URL, (b) fragment length tolerance, and (c) how
  the OS treats a code that changes 10× a second.
- **Where it points is now well-defined.** A poll's springboard points at the Tell; anything else
  is a bottle and points at the bottle's own host (D15: the bottle subdomain is an onboarding
  surface). There is no third destination.
- **What the pointer is *for* also moved.** The public QR was a pointer to the transit of a pile's
  data — the collection — not to the thing itself. A springboard on a bottle points at the thing.
  The two should not share a vocabulary by accident.

---

## Z. The bottle lands — what the catcher accepts, streams in one pile, and the reply that is not yet a reply

**Tier: anecdote (the catcher and the shell) · pile (streams and attachments) · tell (the online case).**

D15 says only bottles are caught and D16 says the hand-off buys an address. This is what those two
leave open, kept in one place so the reconciliation does not scatter again.

- **The gravel-catcher is the onboarding surface.** `docs/gravel-whale.md` names it as unbuilt. It
  is not needed for a consumer you already know will eat the payload; it is the entry point for
  *anyone who finds a bottle and can read it*. Scope: catch droplets, reassemble, verify the
  capsule's signature and kind, open in the chamber, keep the seed, offer persist. Every side of it
  exists (`fountain`, `carrier`, `transfer`, the chamber, `bottle-book`); the catcher is the
  composition.
- **Two roll calls.** The service worker's `FALLBACK_SHELL` is a hand-kept list of what the app
  needs offline; `composer/install.mjs` is a signed manifest of pinned blobs with one entry. "Call
  one thing up and provision yourself" is the install manifest's job — the firmware is an HTML file
  that lights everything up, and it is testable once we serve our own views. Either the shell list is
  derived from the manifest or it is retired into it; two lists will drift.
- **Every repository gives its own UI.** When a bottle opens, something must be seen, and the
  bottle's own filesystem supplies it (a UI on a separate branch is one option, so it never competes
  with root-level files). XSL over an XML feed is attractive because it keeps the machine-readable
  form as the backbone — but Chromium announced its intent to remove XSLT from the browser (2025,
  with WebKit and Gecko signalling the same), so a UI that *depends* on it is building on a
  deprecated floor. Take the principle (the feed is canonical, the view is a stylesheet over it) and
  pick a rendering path that will still exist. Also: the chamber has no WebCrypto — a bottle's UI
  cannot verify anything for itself, by design; verification happened before it was opened.
- **Two bottles in one pile.** A pile holding two pieces of journalism holds two bottles, and their
  diffs may arrive in alternation. The feed today is one ratchet, one block per window, with no
  notion of *which attached bottle* a block extends. Either a block names its bottle, or the feed is
  per-attachment (`feed/<bottle>/<seq>`), or the stream is interleaved and the reader demultiplexes
  by content-id (invariant #7). The wrong answer is the one that lets two streams compute into each
  other. Related: §W's disclosure granularity — a per-bottle stream changes what "reveal from N"
  discloses.
- **The most minified bottle as the pile's native artifact.** The aside worth keeping: if the pile
  kept the smallest serialization of each attached bottle (the zero-time animated track, or whatever
  is smallest), the artifact stored and the artifact shown would be the same bytes. It is opaque from
  the pile's side — bytes changing — and that is fine. The confusion to avoid is D15's "diff of the
  QR": frames are derived, diffs are of bytes.
- **The diff-type bottle needs a base rule.** A patch applies to something. A diff bottle must name
  the content-id of its base, and a catcher that does not hold the base must say so rather than
  produce a corrupt fast-forward. Whether an attached bottle on a pile admits *only* diffs to itself
  (D15 §7) is the same rule seen from the pile.
- **Replies are hydratable, not native.** `composer/answered.mjs` keeps the exact submission block
  per (pile, poll, round) — the principal data Antidote aggregates. A reply anecdote must be
  constructible from it (D15 proposes a `ref` part naming the poll's content-id; no schema change),
  but the bottled per-anecdote form (`<bottle>-1`, `-2`, …) is a distribution serialization and a
  poor receipt. Keep what is needed to reconstitute; do not keep every box.
- **"What if I share this QR online?"** D16 covers the in-person hand-off, where the back-broadcast
  buys an address. A QR posted to the internet reaches people who were never met, will never
  broadcast back, and have no registration. That is the old external channel, and it is still worth
  having; it needs its own answer that is neither the retired springboard nor a worker with a
  credential (D14). Candidate: the unregistered reply lands in the Tell's mailbox under the poll's
  own token (the built half of `tell docs/qr-provenance.md`), publicly, as it always did — with the
  privacy caveat stated rather than papered over.
- **The constitution as the anti-spam line.** A registered respondent may follow up on the Tell;
  the per-Tell constitution is what keeps a polling-respondent Tell from becoming a spam channel,
  and what would let a strong answer be offered onward with consent already in hand (Antidote's
  recontacting power, the polling group they were in). Not designed; the judging engine is the
  dependency.
- **An onboarding message does not exist.** Every path above lands a person somewhere and shows
  them something; none of them says *what this is*. The message is a product deliverable, not a
  doc.

---

## AA. The goblin in the data bottle — what makes a change to a released bottle *valid*

D17 (anecdote.channel) rules that a **data bottle** — a bottle holding a data pile — is writable, and
that **nobody may authoritatively fast-forward one without being its owner.** That settles who. It
does not settle *how a bottle enforces that from inside itself*, which is the harder half, and the
one deliberately left open.

**The shape of the idea.** A bottle arrives as a specific set of bytes, signed. Inside it is a git
repository, and a git repository can be **configured to behave** — hooks, and whatever else the
starting state chose to cook in. Call that the goblin: not a daemon and not a server, just the
repository's own arrangement, arriving with it. The claim is not that the goblin cannot be removed.
Obviously it can; you hold the bytes. The claim is narrower and stranger:

> The starting state was distributed and signed. However esoteric its rule — a signer check, a
> CODEOWNERS-shaped range, even a literal riddle it prompts for and only the owner knows the answer
> to — **you can prove that your result was reached from that state by that rule.** If the execution
> can be attested as having run in a clean room, the proof survives without anyone trusting the
> carrier.

The clean room already exists (`composer/probe-line.mjs`'s `data:` chamber). The attestation
machinery already exists (D10, `bottle-attest.mjs`). What is missing is the notion of *an execution
observed and attested from a signed starting state* — which is a substantially different claim than
"this artifact is signed," and should not be conflated with it.

**Why this is not just an access-control question.** The interesting case is collaboration, and
collaboration is where "valid" stops being obvious:

- There is **no reason a commit in a released bottle cannot be attributed to someone else** — git has
  always allowed that. There is simply **no policy** saying when that attribution should be believed.
- A two-party bottle ("you and I may both write here") is expressible today with nothing new, and
  becomes meaningful the moment "applies cleanly from the attested starting state, under the rule the
  starting state declared" is checkable.
- Setting a repository loose **on the merits of its hooks alone** is the interesting and slightly
  alarming end of this. Worth reaching deliberately rather than by accident.

**The open questions, in the order they block each other.**

1. **What does an attested execution assert, exactly?** Not "this is signed" — something like *these
   inputs, this declared rule, this clean room, this output.* Until that sentence is written, none of
   the rest can be specified.
2. **Where does the rule live so it travels with the bottle?** Hooks are the obvious answer and the
   suspicious one: they are code, and D2/D3's whole posture is that code arrives as signed glove,
   never as ambient repository contents. A rule that is *data interpreted by the runtime* is a
   different and probably better answer than a rule that is *a script the runtime runs*.
3. **What happens on a refusal?** Per `notes/civic-node/study/proto-issues/fast-forward-bottles.md`, a bottle that does
   not apply must be **ordinary, not an error** — most bottles a person catches will not apply to
   them. A bottle that refuses an *unauthorized* advance is a different refusal from one that simply
   does not fast-forward, and a person should be able to tell them apart.
4. **Does the owner's rule bind a fork?** Almost certainly not — you hold the bytes, you may do
   anything, and the design must not pretend otherwise. What the rule buys is that a **divergent copy
   is legible as divergent**, which is D10 §3's distributor-versus-author distinction one layer down.
5. **Does any of this need new cryptography?** It must not (invariant #8). Attested execution is the
   place where that constraint is most likely to be quietly violated, so it is worth checking
   deliberately rather than assuming.

**Not this.** Not a permissions system, not a server, not a consensus mechanism. Nothing here should
require a party to be online, and nothing should require agreement between the parties beyond what
the starting state already said.

### The two layers of hooks — and the one that was being missed

The framing above assumed one set of rules, inside the project bottle: *who may write this project.*
There are **two**, and conflating them is why authorization kept looking harder than it is.

| layer | governs | held by |
| --- | --- | --- |
| hooks **inside the project bottle** | who may advance the project's own history | the project's owner |
| hooks **on the data-pile that holds it** | who may deliver a diff *into the pile* | whoever operates the pile |

A courier bringing an update **does not crack the project bottle open.** That bottle was received; it
is immutable in their hands. They come to write into the **pile**, and the pile's own hooks decide
whether their signature is allowed to. So "can I contribute" is answered one level out from where it
was being asked, and the inner bottle never needs to be modified to accept a contribution.

This also defuses the concern that holding the pile is master control over its contents. It is —
unless the outer layer carries the same kind of guarantee, at which point "only the owner may write"
is enforced at both depths for two different meanings of owner.

### Loaning — a checkout is a grant of WRITE, not of read

The library case makes this concrete, and it is the cleanest statement of the whole idea:

> You do not take the slip out of the front and write your name on it. **The library writes the
> commit hooks into the data-pile inside the bottle**, and what it writes is: *this signature may
> write here.*

Several things follow, and they are the argument that this shape is right:

- **Nothing secret is being protected.** A borrower is not checking the bottle out for read access —
  the contents were never hidden. They are checking out **the right to have their changes count.**
  That is why the goblin does not need to keep a secret, and why "you could just edit it" was never
  the objection it looked like.
- **No tokens travel.** Permission is written *on the artifact*, in the artifact's own terms.
  "Obeying the signs" rather than presenting a credential — which is what makes it work with no
  network, no issuer to call, and no revocation endpoint.
- **A grant can expire, and the bottle can carry its own checkout history** — loans, returns,
  renewals — because the pile is already an append-only log of what it witnessed.
- **Returning is re-serialising.** The bytes changed, so the QR video changed; the borrower signs the
  new capsule as its packager. Their signature on the outside and the owner's grant on the inside are
  both true and say different things — which is D10 §3's distributor-versus-author distinction
  arriving exactly where it is needed. **Repackaging with no changes is pointless and nobody should
  do it**; repackaging *because you changed something* is the entire gesture.
- **Two borrowers at once is a feature.** Hand it to two people, ask for different work, take both
  back as **branches** — a pull-request gesture the constellation already has. They conflict, and
  the conflict is information.
- **The owner's remedy is a later version, not a revocation.** Issue a new one that sidelines the
  rogue work; wherever the mesh carries it, a newer owner-signed state beats an older borrower-signed
  one. Nothing is revoked, because nothing can be; something better simply arrives. Whether that is
  sufficient depends on the caching behaviour of the mesh, which is its own question.
- **Not returning is allowed.** A student who checks something out to study, or to exercise it as a
  sandbox, owes nothing back. The worst outcome is a wasted loan, which costs the lender nothing.

**What this adds to the open list above:** authorization to the *pile* (as distinct from the project)
is now the load-bearing unknown. The likely shape is D8's — the keeper **vends the capability, never
the secret**, origin-scoped the way a passkey is scoped by DNS name — but a loaned bottle has no DNS
name to scope against while it is in transit, and that gap is exactly the interesting part.

**Where it came from.** Ideated 2026-09-03 in the session that produced D17, from the observation
that "writable bottle" had been said many times without anyone asking what *valid* meant. The name is
the ideator's own Freudian shorthand — *a goblin in the data bottle* — and it stays because it names
a thing nothing else in the vocabulary names: a small resident arrangement that came with the
container.

---

## BB. "Search this journal" reaches the wrong repositories, and cannot reach the right ones

**Tier: node.** Small, visible, and unsolved in a way that gets worse with every author.

The journal footer's **Search** is a GitHub code search scoped with `repo:`. It named this node's
own repository, because when it was written the journal *was* this repository — prose and machinery
in one tree. The prose has since left for a citation journal of its own
(`journal/autumn-ryan` → `tiliv/cite-autumn-ryan`), and the link went on pointing at what stayed
behind: a reader searching "this journal" was searching the engine mount, the workflows and the
constitution, and not one line of the writing.

The scope is now a list a site keeps in `_config.yml` (`search_repos`), OR'd into one query, and it
names the citation journal. That is the whole fix, and it is deliberately the cheap one. Three
things it does not answer:

1. **Who keeps the list?** It is typed by hand one tier above the thing it describes, so it is
   correct until an author is added. The mounting site already declares its citation journals in
   `.gitmodules` under `journal/`, which is the same list derived rather than repeated — at the
   cost of the engine reading git plumbing to render a footer link, which is a bigger thing to
   hand an engine than it first sounds.
2. **`repo:` does not follow submodules.** A citation journal that ejects pieces into
   repositories of their own is covered only down to its own top level. `cite-autumn-ryan` has
   not done this yet — no branch of it carries a gitlink as of 2026-09-21 — but roughly ten of
   its pieces are headed there, and they are the pieces most likely to be worth finding, so the
   scope this section fixes is scoped to shrink. OR-ing the ejected repositories in as well is
   unbounded: that list is per-piece, changes without the node hearing about it, and would put
   dozens of `repo:` terms in a footer link.
3. **So the citation journal has to own an intermediate concept.** The honest shape is that a
   journal publishes, about itself, *where its pieces currently live* — one fetchable statement
   the way `journal.yml` states what a site is — and a search of that journal consults it instead
   of a list maintained one tier up. Nothing links that today, so anything findable across the
   ejection boundary is findable by happenstance.

**The term is hostage to the same problem.** The query carries `hippocratic`, which reads like a
stray filter and is a deliberate one: an empty code search is not a valid starting state, so the
link hands the reader an *example* term and lands them in a working search they can retype rather
than on an error. It works as an example only because it is the one word every repository in the
constellation shares, by carrying the license reference — which makes the rule for `search_repos`
stricter than the list looks: **a repository appears in this search when it carries a license
reference, and not otherwise.** That is a strange thing for findability to rest on, and it is
load-bearing today — `cite-autumn-ryan` contained the word zero times until it was given a README
carrying the badge and the authors' clause (tiliv/cite-autumn-ryan#7), which is also the
convention an ejected piece should take with it: `README.md` as the common landing, because every
client renders it on a phone without a build, a directory listing, or an `index.html`. A better
way to reference licenses is wanted and is not ready; when it arrives it decides, as a side
effect, whether "search this journal" has a term at all.

And the instrument itself is a question. `repo:` is the only handle GitHub gives a static site with
no index of its own; the query syntax is web-UI-only (the legacy REST search engine rejects the
grouped `(repo:a OR repo:b)` form outright), so nothing we can run verifies the link a reader
clicks. The node already walks every piece at build time to generate per-paragraph git history into
`_data/` — a journal that indexed its own prose there would owe GitHub nothing, which is where the
offline origin is going regardless.

- **Blocks:** a journal citing more than one author (the hand-kept query is unusable the moment
  several are mounted); any claim that the footer's "Search" means the writing rather than the
  repository; a citation journal's ejected pieces being findable at all from the journal that
  publishes them.
- **Not this:** a third-party search vendor, or a crawler. Zero vendors is the standing constraint,
  and the index we would need is a by-product of a build we already run.

**Where it came from.** 2026-09-21, from noticing the footer was an anachronism of the era when the
journal and the node were one repository — and that fixing it by hand only holds while there is one
author to name.

### The goblin is clubhouse rules, not a background check

`Ruled 2026-09-21 by the operator.` Everything above makes the rules **machine**-legible — hooks,
written on the artifact, obeyed rather than presented. None of it required them to be legible to a
**person**, and that is now a requirement:

> *"We want to see evidence. We don't want it to be invisible. We're not trying to hide what these
> rules are. It's supposed to be right in your face… in backwards crappy letters, carved into a big
> tree somewhere, what the rules of the clubhouse are. This is not like a background check."*

So a bottle carrying a goblin carries a **CONSTITUTION** — plain shouty prose saying what the goblin
will refuse — beside the hook implementations, which sit in front of the holder rather than behind
anything. Installing them is an honest step somebody takes and can see. The constitution is the
canonical statement, the hooks are its implementation, and both sides read the same copy.

**THE ARGUMENT THAT SETTLES IT IS TRANSITIVITY**, and it is the operator's, the same day:

> *"It's literally the only way for someone to give the repository to someone else too, and for the
> same things to hold true."*

Every other arrangement degrades on the second hop — a server the third party cannot reach, a token
that cannot be handed on without leaking, a secret that must be shared to be useful, or a rule nobody
wrote down that the second holder has to take on faith from the first. A constitution in the tree is
the only form a party who was **never in the original conversation** can check unaided. The "no
issuer to call" bullet above justified obeying-the-signs by *offline operation*; transitivity is the
stronger reason, because it survives not only the network being gone but **the original parties**
being gone.

**The same act turns out to appear at two layers.** Publishing the rules removes the author from the
*interpretation*. Signing the root commit and then removing one's own key removes the author from the
*authority* — and that move is self-authenticating, because a divestment commit must be signed by the
very key it removes, so only the holder can perform it; because later work must fast-forward, it
becomes a mandatory ancestor of everything the holder ever does. It proves declaration, never
destruction: a retained copy could still sign, and the record would convict rather than prevent,
which is `composer/gesture.mjs`'s "imperfect intrusion leaves a smudge" arriving here. **A bottle you
can hand on is a bottle that does not need you**, for either meaning of need.

### What travels — and why the simple case is simpler than the table above

`Scoped 2026-09-21 by the operator`, because the two-layer table has been read as the general shape
when it is not:

> *"The two hooks thing comes from when we're talking about a data pile in particular, which is the
> age key stuff. Technically, if we're just giving around clones of the only branch that matters,
> nobody is specifically under pressure to prove where it came from. So the data pile layer is about
> making sure that it's rewritable in a vacuum."*

| case | what the goblin is for | what it does not need |
| --- | --- | --- |
| a clone of the one branch that matters | stating what counts as a valid change, so both sides agree | provenance proof at every hop; attested execution |
| a data pile inside a bottle | being rewritable **in a vacuum** — a courier delivers a diff with no issuer to call | (this is where the age keys and the outer hook layer live) |

So the open questions about attested execution belong to the **data-pile** half. A control branch
handed to a client needs the constitution and the signature rules and nothing else, and can ship long
before §AA's harder half is answered.

**AND HOOKS CANNOT TRAVEL, which is tested rather than assumed.** "The shape of the idea" above says a
repository *"can be configured to behave — hooks, and whatever else the starting state chose to cook
in."* Hooks specifically cannot arrive that way: `.git/hooks` is not in the object graph. Measured
2026-09-21 — a tracked `.githooks/pre-commit` survived a bundle-and-clone, a `.git/hooks/pre-receive`
did not, and a submodule's **contents** did not either, though `.gitmodules` did.

The goblin is therefore **tree-resident or it does not travel at all** — which is what the
constitution requirement wanted anyway:

- Tree-resident rules are **inside the signed bytes**, covered by the very signature the derivation
  proof depends on. A `.git/hooks` goblin would have sat outside the thing being attested.
- Activation is `core.hooksPath` pointed at those tracked files, so **the file a holder reads is the
  file that runs.** Copying into `.git/hooks` makes a second copy that can drift from the one the
  constitution describes, which is the failure this whole document is arranged against.
- Activation is a **declared step in the constitution**, never an assumption. station-node has
  already paid for the alternative — `guidance/FORGOT.log`, 2026-09-21: *"the hook script was carried
  and its activation was not."*
- A wizard shipped as a submodule needs **its own bundle**; one bundle per repository. The upside is
  that the submodule boundary is then the *update* boundary, so a wizard fast-forwards independently
  of the project that links it.

## CC. The build function — two local deploys look alike, and two is not enough to say why

**Tier: node.** Named here so that it is not written early.

Publishing that needs private reach has moved off the cloud and onto the station, and two scripts
now do it: FC-Public-Media `contact-sheets/deploy.sh`, and NCCV-OPINION/platform `bin/deploy`
(2026-10-17). They have the same skeleton: resolve a credential the station already holds, fetch
with the operator's own access, gate on tests, build, upload to Cloudflare Pages. In code they
share exactly one thing, the Keychain entry `cloudflare-api-token` that FCPM's `cf-auth.sh` keeps.
The temptation is to lift the skeleton into a function every site calls. Not yet, because the
three things that would decide its shape are open:

1. **What a build produces.** Today, a Pages upload. Also wanted: a composite site lodged in a
   library as an item carrying its signatures, landed rather than sideloaded, so it does not matter
   where it came from; and an artifact published anywhere at all, so long as we can fetch it. Those
   may be one function with three sinks or three functions, and a Pages upload cannot tell you which.
2. **Whose access it runs on.** Both scripts reach private repositories on the operator's personal
   GitHub credential and one personal Cloudflare login, on two stations sharing that credential for
   now. Account provisioning for an organisation is being worked out at FCPM first. What "the
   credential the station holds" means waits on what that settles to.
3. **What is a fault and what is a withdrawal.** NCCV answers this for itself: an area it cannot
   fetch stops the deploy, and withdrawal is `enabled: false`. That answer belongs to NCCV. A site
   that cites nothing has no such distinction, and one with contributor pieces may need it twice.

- **Blocks:** nothing today. Each site that needs private reach writes its own deploy, and that is
  the intended cost until the shape shows.
- **Not this:** a cloud runner holding a token. That is what these replaced. NCCV's
  `SUBMODULE_TOKENS` expired on 2026-09-21, thirty days after it was set, and the site deployed an
  empty Fort Collins, green, every week for four weeks. A cloud publisher comes back deliberately
  or not at all.
- **Closes when:** a third site, or the first library landing, makes it plain which half of these
  scripts is the function and which half is the site.

**Where it came from.** 2026-10-17, moving NCCV's build off GitHub Actions and onto the station
(NCCV-OPINION/platform#26, NCCV-OPINION/cite-fort-collins#23), and noticing that the result had
the shape of FCPM's deploy without either knowing about the other. *"There might be some sort of
build function that we're imagining here, but I don't think we know enough about it to write one
yet."*
