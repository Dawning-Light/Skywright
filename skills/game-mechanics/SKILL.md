---
name: game-mechanics
description: Use when a game project needs its mechanics, systems, or economy written down as structured design data. Not for setting pillars (see `game-pillars`) or rendering a GDD (see `game-gdd`).
---

# Game Mechanics

Conversationally elicits a game's mechanics, systems, and economy from the
owner and writes them as two structured-data shapes into the *consuming game
project's* `design/` directory — never into this repository. This skill is
the schema's root in MDA's sense: mechanics is the only layer a designer
directly authors (dynamics emerge from mechanics in play; aesthetics emerge
from dynamics in a player's experience), so no field anywhere in either shape
is named for a dynamic or an aesthetic — no `fun`, no `feel`, no
`engagement`. What a mechanic *does* is authorable and goes in the schema;
what playing it *feels like* is an emergent property this schema does not
try to capture.

## Standalone invocation

This skill runs against a project with **no pillars and no comp-analysis
present**. It does not read `design/pillars/*.md`, `design/concept.md`, or
`design/comp-analysis.md`, and does not wait for any of them to exist before
eliciting mechanics. A suggested authoring order exists across the wider
seven-skill set — `game-pillars` → `game-comp-analysis` → `game-mechanics` →
`game-tech` → `game-gdd` → `game-critique`, so `game-pillars` before this
skill, and this skill before `game-tech` and `game-gdd`, with `game-sync`
outside it, invoked whenever code changes — but it is suggested, not
enforced: nothing here refuses to run for their absence.
`game-tech` reads the mechanic entries and economy graph this skill writes
as trigger data for technical decisions; nothing in either shape changes
for that.

## Process

Before writing or revising any file this skill produces, invoke
`game-authoring` if it has not already run earlier in this conversation. Its
rules govern every body written below.

Elicit conversationally, in whatever order the owner naturally gives it:

1. **Mechanics.** For each mechanic the owner describes, ask enough to fill
   out one mechanic entry (below): what it is, where it sits relative to
   other mechanics already elicited (what it is a *kind of* and what it is a
   *part of*, if either; its children and its parts, if any), what committing
   to it costs or rules out elsewhere, one strong example of it working as
   intended, one weak example of it failing or being misused, and how much of
   it exists in code yet (`implementation`, below). Ask for its timing too,
   and write the answers into `## Description`: what triggers it, how long it
   takes or lasts, and what the player can and can't do while it runs. A rule
   that leaves timing out reads as instant, and a reader who assumes that will
   object to a cost the design already pays in time.
2. **Systems and economy.** Ask what resources exist, where they enter play,
   where they leave, and what moves or gates them. Map each answer onto a
   node or a connection in the economy graph
   (`references/economy.md`) as it's given, rather
   than collecting free-form notes first and translating them at the end —
   translating late is where a `pool` gets described as a `trader` because
   the distinction blurred in the gap between hearing it and writing it down.

Write each mechanic entry as it is settled, not in a final batch — a mechanic
described early in the conversation and never revisited should already be a
file by the time the conversation ends. Write `design/economy.md` once the
graph stabilizes. Once it exists, change its frontmatter — nodes,
connections, families, a fitted `value_progression` — through
`scripts/economy-tool` (see `references/economy.md`), one
command per change, rather than re-writing the file; its prose sections
stay yours to write.

## The mechanic entry

One file per mechanic, at `design/mechanics/<slug>.md` in the consuming
project. This is the Game Ontology Project's own entry shape: a mechanic
named, placed in a taxonomy, described, and illustrated by one example of it
working and one of it failing.

Frontmatter:

- `name` — the slug, matching the filename (without `.md`).
- `title` — the mechanic's Name, as a short phrase.
- `parent` — the `name` of another mechanic entry under `design/mechanics/`,
  or the literal `none`. This is a filename, not free text: a reader (or a
  future renderer) must be able to resolve `parent` by looking for
  `design/mechanics/<parent>.md`, not by matching a description.
- `children` — a list of `name`s of other mechanic entries under
  `design/mechanics/`, possibly empty. Same rule: each entry in the list is a
  filename to resolve, not a description of the child mechanic.
- `part_of` — the `name` of another mechanic entry under `design/mechanics/`,
  or the literal `none`. Same rule as `parent`: this is a filename to
  resolve by looking for `design/mechanics/<part_of>.md`, never prose
  describing a container.
- `parts` — a list of `name`s of other mechanic entries under
  `design/mechanics/`, possibly empty. Same rule as `children`: each entry in
  the list is a filename to resolve, not a description of the part.
- `implementation` — whether this mechanic exists in code: exactly one of
  `designed` (none of it does), `partial` (some of it does), or `built` (all
  of it does). **This set is closed**, and the field is required. Ask the
  owner for it on every write that sets it, and never guess it. A newly
  elicited mechanic is normally `designed`. `game-sync` proposes moving it
  forward as code lands, and writes the change through this skill.
- `updated` — the UTC time of the last write to this file, in the
  `YYYY-MM-DDTHH:MMZ` form `game-authoring` defines. Refreshed on every
  write.

Keeping all four relation fields as filenames rather than prose is what makes
the taxonomy walkable: a later skill (or a human) can traverse the whole
mechanics tree by following slugs from file to file, without re-parsing
prose to figure out what points at what.

`parent`/`children` and `part_of`/`parts` are different relations and neither
substitutes for the other. `parent` is **specialization**: a child is a *kind
of* its parent. `part_of` is **composition**: a part is a *piece of* its
container, not a kind of it. A mechanic may carry both — they answer
different questions, and neither constrains the other.

**Modulation gets no field.** A mechanic that changes another's rate, its
cost, or its availability is neither a kind of it nor a part of it, and
forcing that relation into either pair is exactly the error
`game-critique`'s `mechanics-literalist` lens exists to catch. Record it in
one of the two ways the schema already provides — and in both where the
modulation targets an economy node or connection: a `[[mechanic:<slug>]]`
wikilink in this entry's prose, or a `state` connection in
`design/economy.md` — subtype `node-modifier`, `label-modifier`, or
`activator` — targeting the node or connection it modulates.

Body, one heading per field so a reader and a renderer see the same
structure:

- `## Description` — what the mechanic is and how it operates, including
  what triggers it, how long it takes or lasts, and what the player can and
  can't do while it runs.
- `## Consequences` — optional. What committing to this mechanic forecloses,
  costs, or makes harder elsewhere in the design, citing the records it
  affects with typed wikilinks. `game-critique`'s `mechanics-literalist`
  reads it from this heading first, and suggests moving consequences stated
  elsewhere in the entry under it.
- `## Strong example` — one worked case of this mechanic doing what it's for.
- `## Weak example` — one worked case of this mechanic failing, being
  misused, or producing an outcome the design didn't want.
- `## Not yet built` — required when `implementation` is `partial`, and
  absent otherwise. Lists what the code does not yet do, in plain
  current-state prose ("Stack splitting across containers."), never as
  history or a plan. It sits after `## Weak example` and before
  `## Open Questions`.
- `## Open Questions` — optional. What about this mechanic is unsettled,
  stated plainly per `game-authoring`, never folded into the description or
  the examples as a hedge. Omit the heading when nothing is open.

A mechanic entry with no `## Weak example` is incomplete: the point of
naming a failure mode is that it's what a later critique pass (see
`game-critique`) checks a design against.

Where any of these sections refers to a fact another record owns — a pillar
it serves, a node or connection in the economy graph, a tech decision that
constrains it — it cites that record with one of the typed wikilinks
`game-authoring` defines (`[[pillar:<slug>]]`, `[[node:<id>]]`,
`[[connection:<id>]]`, `[[tech:<slug>]]`, and the rest) rather than
restating the fact. `parent`, `children`, `part_of`, and `parts` stay bare
slugs in the frontmatter; the wikilink forms are for body prose.

The same rule governs the prose notes in `design/economy.md`, whose shape
`references/economy.md` defines. A phrase like "see
`fame`" or "the `quests` mechanic entry" is not that citation — it's a
backtick-wrapped name, which `game-authoring`'s citation rule says
`game-gdd`'s render never parses as a reference, so it neither resolves nor
fails and the debt goes unnoticed until a dedicated sweep finds it. Reserve
backticks in a
prose note for a literal identifier that isn't standing in for a citation —
a node id, a connection id, a YAML field name — and write the citation
itself as `[[mechanic:<slug>]]`, `[[pillar:<slug>]]`, `[[node:<id>]]`, etc.

## The economy graph

Everything about `design/economy.md` lives in `references/economy.md`: the
node, connection, and family rules, family detection, `economy-tool`, and
fitting a `value_progression` with `curve-fit.sh`. **Read that file in full
before the first question about a resource, before checking or interpreting
an existing `design/economy.md`, and before any write to it**, a `state`
connection that records a modulation included. None of its rules are
restated here, and a graph read or written without it will be wrong. A
session that only writes mechanic entries doesn't need it: citing a node or
a connection with a wikilink, or looking up the id to cite, is no reason to
open it.
