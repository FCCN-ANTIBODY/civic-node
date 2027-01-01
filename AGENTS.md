# Orientation

This repository is one **Civic Node**: a single installation meant to be copied — the workspace
that self-hosts all three roles (its own Atlas, its own Tell, publishing through Journal) and
fronts data-piles, coordinating the engines as hidden submodules (`.atlas-engine/`,
`.tell-engine/`, `.journal-engine/`, `.antidote-engine/`, `.library-engine/`), and pins targets it
promotes, like `.public-copy/`, only to commits that pass their own smoke test. It is also the
constellation's documentation home: the vision and the pipeline walk live here, the open questions in its notes.

## Where the truth is, in reading order

1. **Demos before docs.** The constellation's capability index is the demo shelf in
   [`anecdote.channel`](https://github.com/FCCN-ANTIBODY/anecdote.channel) (`composer/*-demo.html`,
   `viewer/`, `git-enough/`, `reducer/demo.mjs` — its `AGENTS.md` carries the table). The demos
   are the representative, technical reflection of what the project can already do. Before
   designing a capability anywhere in the constellation, look for its demo: if the need category
   is represented, the machinery exists — compose it, don't rebuild it.
2. **Open issues are urgent** — a live problem with the current implementation, ahead of the
   deferred backlog. Roadmapping does *not* live in issues; it lives in the documents
   ([`VISION.md`](VISION.md), each repo's `ROADMAP.md`). Drafted design work, studies and lab
   code go to `notes/` (below), and orientation content belongs in each repo's `AGENTS.md`, not in
   pinned issues.
3. **The deferred half lives in one place** — [`OPEN-QUESTIONS.md`](notes/civic-node/study/OPEN-QUESTIONS.md), the only
   open-questions list for the whole constellation. Record a deferral there so a solved item
   drops away from one file without rewriting vision prose.
4. **The whole picture, then the wire.** [`VISION.md`](VISION.md) is the constellation stated
   once; [`docs/PIPELINE.md`](docs/PIPELINE.md) walks the poll lifecycle literally, naming the
   file behind each step; `CONSTITUTION.md` is the binding law; `docs/TENANCY.md` is the hosted
   direction.

## Notes, at `notes/`

[DiscoveryWritten/notes](https://github.com/DiscoveryWritten/notes) (private), on its `civic-node`
branch, is where studies, drafted design work and lab code go; follow its `CONVENTIONS.md`. It never
checks out by itself (`update = none`, so public CI skips it): `git submodule update --init --checkout notes`.
The city's civic data starts at its front door, `notes/civic-node/README.md`, and `notes/civic-node/bin/ask`
says what we care about, where each stands and what is next.

Comments in code and config are one line. Anything longer goes in `notes/civic-node/comments/`, one note per source file at
the same path, which is where the long comments that used to be here went.

## The library, at `library/`

This node runs a **public** library — `.library-engine/` is the residency claim, `library/` is the
canonical prefix, and [`library/library.yml`](library/library.yml) is the one line that says
public. Its door is [`library/README.md`](library/README.md), which **is** the page served at
`/library/`: front matter with `permalink:`, no separate index, no redirect. That is the scheme in
[`.library-engine/EXHIBIT.md`](https://github.com/FCCN-ANTIBODY/library.anecdote.channel/blob/main/EXHIBIT.md),
and this node is its first live instance.

Three things not to get wrong inside it:

- **`share/` and `build/` are shelves, not categories.** A shelf is a library's own working prefix;
  a category is a reserved word with a constellation-wide meaning. Both are registered in the
  engine's `CATEGORIES.md` so they cannot be promoted by accident.
- **Moniker groups live under `share/`**, never at the library's top level. `share/FCCN-ANTIBODY/`
  is the org, and it **enumerates rather than holds** — no submodules under `library/` yet, which
  means no custody claim is being made. That is a decision, not an oversight.
- **`library/` is built by this node's Jekyll**, unlike `atlas/`, `tell/` and `antidote/`, which
  are pass-through prefixes produced by their own engines. The library engine ships no build.

## The offline origin is the destination

Capability is migrating off GitHub and down to the operator's device — the anecdote.channel PWA,
the **offline origin**. The device is the second factor: signing happens in the offline app, and
whether or not GitHub holds the secrets to run a workflow, the offline origin does. The workflows
and composite actions across this workspace and its engines are being **kept as a declarative
definition of the pipeline** — a configuration input an operator or the offline origin can read
and mirror — not as the presumed runtime. Support them; don't deepen reliance on them. A new
capability should land as offline-origin code first, with the workflow as its declarative mirror.

## Invariants — violate these and you're building the wrong system

1. **Neighbors, not a graph.** No central authority, ever; one hop, no transitive reach; even the
   state is just an Atlas. "Above" is a position an operator occupies, never an enforced apex.
2. **Verify-from-anyone; trust decides *action*, not *admission*.** Verify the bytes for anyone; a
   local friend/lineage list gates whether you act.
3. **Witness, not judge.** Arrival and signature are attested; fitness is judged downstream. Never
   block a submission — the submitter learns the outcome instead.
4. **Sign ≠ decrypt.** Vouching for bytes and being able to read them are different powers; keep
   them separate at every tier.
5. **Honest defaults fire nothing.** Judges, thresholds, automation ship *off* until an operator
   sets policy.
6. **Attest before you run.** New conduct goes into the relevant `CONSTITUTION.md` in plain words
   before it is coded.
7. **Content-id is the join key.** `defaultHash(canonicalize(signed))` everywhere; never a second
   hashing scheme.
8. **No new cryptography without cause.** WebCrypto Ed25519, `age`, `ssh-keygen -Y`, `sha256` —
   compose these.

## Where intuition goes wrong here

- **Engines are hidden; content is canonical.** Each service's machinery is a submodule under a
  dotted `.X-engine/` dir; the freed top-level names (`journal/`, `atlas/`, `tell/`) are each a
  service's canonical prefix. Site-specific assets are synced in from `.journal-engine` at build
  time — change the engine, never the synced copies.
- **The workspace root is the publish root.** Disk path == URL path; the non-journal prefixes are
  pass-through, excluded from this node's Jekyll build and produced by their own engines.
- **History is the data model.** Per-paragraph git blame/history is generated into `_data/` and
  bound at build time.
- **Zero third-party vendors, on purpose.** Prefer the idioms already here over a dependency;
  keep changes small and legible enough for the next operator.
- **A submodule pin can move by accident, and nothing will tell you.** A stale submodule checkout
  shows in `git status` as a modified path, so any broad `git add -A` or `git commit -a` sweeps the
  *checkout* into the commit as a new pin — in a commit about something else entirely. It has
  happened here: `803812b`, a proto-issue document, silently rolled `journal/autumn-ryan`
  **backwards** three commits and un-published a correction to a named third party's quote that had
  already been merged upstream. Nothing failed and no test caught it, because a moved pin is a valid
  commit.
  - **Read the pin from the tree, never from the checkout.** `git submodule status` prints the
    **checked-out** SHA; a leading `+` means it disagrees with the recorded pin. The pin itself is
    `git ls-tree origin/main <path>`, and `origin/main` matters — a local `HEAD` behind the remote
    answers a third way, which is how the regression stayed invisible.
  - **Stage submodule pointers by name or not at all.** Bumping a pin is its own commit, with the
    reason in the message (see the CI rollers named above).
- **Replication is the test.** Would the next operator be able to copy this and understand it?

## Built here — reuse, don't rebuild

The engine actions this workspace composes (`antibody.yml`): the journal build + widget bake, the
tell ingress/deliver, the atlas match/widget, the antidote intake/heartbeat, and the
`advance-engine`/`advance-submodules` pin-rollers. The two operator notes —
`NONPROFIT.draft-0.md` and `ANTIDOTE.draft-0.md`, in `notes/civic-node/study/` — are draft-zero on purpose.
