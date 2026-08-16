---
feature: gloomish-v0
phase: product
status: draft
depth: full
updated: 2026-08-16
---

# gloomish — v0

Source vision: `gloomish-product-vision.md`.

**This document supersedes the vision's own `## v0` section.** Fourteen scoping
decisions taken during planning moved v0 substantially; where the two disagree,
this file wins. The vision remains the long-term thesis and is unchanged.

## What v0 is

A craft project. Not a product launch, not a market test, not a retention
experiment. The goal is to build one genuinely good thing and have it exist,
for Silvio and a handful of friends.

This was decided deliberately, and it is the decision the rest of the document
hangs off. The reasoning is worth keeping because it will be tempting to
forget:

The vision's engagement model is entirely other-directed. Every reason to
return it lists — a friend sent you something, someone signed your guestbook, a
listening party tonight, a friend changed their space — requires another person
to act first. That is the point of "people, not feeds," and the principle is
right. But in a 20–50 person network where each person has one to three
connections, the rate at which any of those happens to you is close to zero,
and the product has deliberately removed every self-directed reason to show up.
The two mechanics that generate their own occasions — listening parties and
exhibitions — are far out of scope, and Hallways, which exist precisely to fix
thin connectivity, need a population v0 will not have.

So v0 could never have proven the second half of the vision's success
criterion. Rather than build a network that cannot come alive and then measure
it, v0 drops the network entirely and builds the room.

The consequence, accepted with open eyes: with the social layer gone, gloomish has
no competitive differentiation. Bear and Neocities give you a personal site;
are.na gives you a better-curated collection; Letterboxd and Last.fm give you a
richer "what I'm into" profile. v0 does not attempt to beat any of them. It is
not trying to.

## Problem

The vision's problem statement stands, and v0 does not solve it:

Sharing who you are online means posting into a feed, which flattens a person
into a chronological stream ranked against strangers. There is no digital
equivalent of walking into someone's room and learning who they are from what
is on the shelves. And there is no way to give something to one person — the
intimate act, "this reminded me of you," has no home.

v0 addresses only the first half, and only for its author and a few friends. It
builds the room. Whether anyone ever visits it belongs to the social layer,
which is cut (§ Decisions 2) and not scheduled.

## Who this is for

**v0:** Silvio, plus a handful of friends, reachable by hand. Accounts created
manually. No signup, no invitations, no growth.

**Explicitly not for, in v0:** anyone seeking reach or audience; artists,
labels or any professional account; people who want to browse, since without a
feed and without Hallways there is nothing to do but visit specific people;
mobile-app users — responsive web only.

## Outcome signal

Craft-project appropriate, and honestly qualitative:

1. **Silvio keeps his own room current** for a month without it becoming a
   chore. If the author stops tending it, nothing else matters.
2. **A friend looks at it and says something specific** — names a record, asks
   about a book, reacts to the wall. Generic praise is not signal; the
   difference between "nice" and "wait, you like *Stratosphere*?" is the whole
   product.
3. **A friend wants one.** Unprompted.

Deliberately absent: return rates, keep rates, fill rates, any dashboard.
At this size those numbers would be theatre.

## Spike 0 — the design, before anything else

**Not a feature. Does not run the planning loop. Do this first.**

Render one real room — Silvio's — from content hardcoded in a file. No
authentication, no database, no add flow, no editing. Real records, real books,
real notes.

It exists to answer the only question that can kill the project: **can a
fixed-layout room, with no theming and no free placement, still feel like a
small personal world?** That is the entire premise of v0 (see § Decisions 3 and
4), and it is answerable in days rather than months.

Three things to settle inside the spike:

- Whether the deterministic pseudo-arranged Wall (§ Decisions 6) reads as
  hand-pinned and charming, or as fake.
- Whether ageing (§ Decisions 11) reads as **patina or as rot**. Render the
  same room at all four age bands and look at them side by side. If the stale
  and dormant states make the room feel abandoned rather than lived-in, the
  mechanic is wrong and the bands need retuning or dropping.
- What quantity of content makes a room feel inhabited rather than empty. This
  sets the design target for the near-empty state, which is what most rooms
  will look like most of the time.

**Catalog spike, in parallel and independent.** Import the CC0 MusicBrainz
dump and extract every release-group carrying a Bandcamp `free streaming` or
`purchase for download` relation (§ Constraints). Report: how many
release-groups, how much disk, how long the extract takes, and — the part that
actually matters — pull a hundred rows at random and read them. Does the result
*feel* like a scene, or like a random slice of an encyclopaedia?

This is not a coverage measurement. An earlier draft proposed counting what
fraction of records have a Bandcamp link, treating gaps as a defect to be
sized. That was backwards: the gaps are the filter working (§ Decisions 8).
What is genuinely unknown is the *character* of the resulting catalog, and no
number answers that — only reading it does.

Feature order below is provisional and should be re-decided once both spikes
report.

## Feature breakdown

Three features. Each runs its own full loop in
`docs/plans/gloomish-v0/features/<slug>/`.

**1. `the-room`** — *My page says something about me.*
The three surfaces rendered from real content at a public, unindexed URL
(§ Decisions 14), to a logged-out visitor. Fixed layout, no themes, no
reordering. This is the product; the other two features exist to serve it.
Direct continuation of Spike 0, which should leave most of its design settled.

- **Now** — in rotation (3–5 records), reading, lately (2–3 photos), with
  per-slot caps and visible ageing (§ Decisions 11). The largest surface.
- **Shelf** — things kept, mixed media, adjacency doing the expressive work.
- **Wall** — notes and images, deterministically pseudo-arranged
  (§ Decisions 6).

Depends on: Spike 0.

**2. `cultural-objects`** — *I can find a specific record or book, and it looks
right.*
Getting things into a room. One "add something" affordance serving every
medium, because Shelf is mixed (§ Decisions 4), with three paths behind it:

- **Music, in the index** — search the precomputed Bandcamp-linked catalog
  (§ Decisions 8), cover from Cover Art Archive, playback via the Bandcamp
  embedded player.
- **Music, not in the index** — paste a Bandcamp URL and unfurl it
  (§ Decisions 9). The deep-cuts path.
- **Books and everything else** — Open Library search for books, manual entry
  with an uploaded image for the rest. No manual entry for music.

Depends on: 1.

**3. `identity-and-editing`** — *It is mine, and I can change it.*
Whatever authentication and editing turn out to be — deliberately undecided
(§ Decisions 7). Roughly two-thirds of v0's build sits here and none of its
craft, and specifying it before the room exists would be planning the plumbing
before the house. Options range from a single admin login to file-based content
with no editing UI at all. Decide after Spike 0.
Depends on: 1, 2.

## Decisions

Recorded because they were contested, and because a cold reader will otherwise
re-open them.

1. **Craft project, not a product.** Success is "I like it and a few friends
   liked it." Everything about markets, growth and retention is out.
2. **Network cut entirely from v0.** Invitations, friends, guestbook and
   one-to-one recommendations all deferred. See § What v0 is.
3. **Fixed layout, no themes, no reordering** — held after being re-raised on
   changed grounds. Constraint is the craft, as with Bear and are.na. All
   design effort goes into one exceptional layout rather than a theming system.
   The accepted risk is that every room reads as the same template; this is the
   most likely decision in the document to need reversing, and Spike 0 is where
   that will show.
4. **Three mixed surfaces — Now, Shelf, Wall — not five typed modules.**
   Organised by the person's relationship to the object, not by media type. A
   record sits beside a book beside a game; adjacency does the expressive work.
   Rejected the original list (currently listening / currently reading /
   mixtapes / bookshelf / wall) as a database schema showing through the UI —
   music twice, books twice, grouped by type because that is what the data
   model wanted.

   **Amended by § Decisions 11:** `Now` is *not* a mixed surface. It has named
   slots that correlate with media type. Read 11 before acting on this one —
   what survives here is that **Shelf** is mixed, which is where adjacency was
   always doing the work.
5. **Music is a first-class citizen: search, clean metadata, and real
   playback.** MusicBrainz and Bandcamp only. Full-length tracks or silence —
   no 30-second previews, no Apple, no Spotify. Chosen on values, not on
   coverage.
6. **The Wall is deterministically pseudo-arranged.** Rotation, size and offset
   derived from each item's own ID: stable across visits, overlapping,
   hand-pinned in appearance, with no stored coordinates and no editing
   interface. Preserves fixed layout while delivering the one thing fixed
   layout normally cannot. It is the renderer's arrangement rather than the
   user's, and whether that reads as charming or fake is Spike 0's call.
7. **Design before plumbing.** Spike 0 precedes all feature work; identity and
   editing are specified last, not first.
8. **The catalog is the curation, and the filter sits at search time.** gloomish
   should feel like being inside an independent scene, where people are curators
   rather than playlist-havers. Presence on Bandcamp is the proxy: it means
   somebody chose to put the record there. So the only music index is a
   **precomputed table of release-groups carrying a Bandcamp relation**,
   extracted from the CC0 MusicBrainz dump. Not in the index means not findable
   means not shelfable.

   Two rejected alternatives, which look similar to this and are not:

   - *Filtering at playback time* — search all of MusicBrainz, show a player
     only where a Bandcamp link exists. This excludes nothing. Mainstream
     records still reach shelves, as silent playerless cards that read as
     broken rather than as excluded.
   - *Free manual entry* — an earlier draft kept "type it in and upload a
     cover" as a fallback for catalog gaps. It is a door straight through the
     filter, with the interface helping people walk through it. Gone for music.
     Books and other media still need it.

   The scene boundary is now a property of the data, not a rule anyone enforces.
9. **Freshness comes from people, not from a pipeline.** The index is rebuilt
   from the dump on a slow cron — monthly is enough. Anything missing is added
   by **pasting its Bandcamp URL**, which is unfurled directly.

   This is deliberately not the manual entry killed in Decision 8: pasting
   requires the record to exist on Bandcamp, so the filter holds exactly. One
   affordance solves two problems:

   - *Staleness.* A record released yesterday is in no dump, but it can be
     pasted today.
   - *MusicBrainz's documentation bias.* The filter is really two conditions —
     on Bandcamp **and** catalogued in MusicBrainz. The second is volunteer
     labour and skews toward things enough people already cared about. The
     40-copy cassette on a bedroom label is the sleeper record gloomish most wants,
     and is exactly what nobody has entered into MusicBrainz. Paste reaches it;
     search never will.

   Rejected: the Live Data Feed. Hourly freshness, but it means operating a
   full MusicBrainz Server mirror for ten users, and moves the data onto
   CC-BY-NC-SA non-commercial terms that the dump route avoids.
10. **Custom domains are dropped from the product entirely** — not deferred,
    dropped. A member has a profile at `/name` and that is the only address a
    room has. This removes the vision's custom-domain premium feature (and the
    professional-account equivalent), and with it the collision against
    Bandcamp's domain-whitelisted Exclusive Embeds (§ Roadmap constraint).
    A single known host also keeps every future embed, whitelist and
    rights arrangement negotiable in one place instead of per member.
11. **`Now` is structured, and it ages.** Not a free surface — a set of named
    claims about what someone is currently doing:

    - **In rotation** — 3–5 records
    - **Reading** — what is on the go
    - **Lately** — 2–3 photos of recent life

    Caps apply per slot, not to `Now` as a whole. This makes `Now` the largest
    surface in the room rather than the smallest.

    These labels correlate with media type, which looks like a reversal of
    Decision 4. It is not, though the distinction is finer than that decision's
    framing implied: *in rotation* and *reading* are claims about what someone
    is **doing**, not bins for what they **own**. Shelf stays mixed, so
    adjacency still does the expressive work there. `Now` is the legible,
    specific surface; Shelf is the atmospheric one.

    **Ageing.** Each item stores when it was placed. The renderer derives an
    age and expresses it; nothing is ever deleted.

    - *Stated* — a quiet line: "since Tuesday", "three weeks", "since April".
    - *Shown* — appearance shifts across four bands, not a continuous gradient,
      because bands are easier to design and read: **fresh** (0–1 week, crisp,
      full saturation) → **settled** (1–4 weeks, the default) → **stale** (1–3
      months, slightly desaturated, paper warms) → **dormant** (3+ months,
      visibly set aside). Strictly bounded: never ugly, never unreadable.
    - The owner sees a stronger version than a visitor. Your own room nudges
      you; a visitor just sees a room with history.

    This is the only mechanic in v0 that gives someone a reason to return to
    their **own** room — see § What v0 is, where the absence of any
    self-directed reason to show up is what killed the network half of v0. It
    costs a timestamp and a CSS class.

    **The design risk is the whole risk: ageing must read as patina, not rot.**
    A worn record sleeve looks loved; a stale webpage looks abandoned. Same
    information, opposite feeling, and the entire difference is in the visual
    execution. Spike 0 decides this.
12. **Music carries the curation stance; other media are permissive.** Records
    are filtered by the Bandcamp-linked index (§ Decisions 8). Books are
    searched via Open Library with no filter, and everything else is manual
    entry. The asymmetry is accepted deliberately: there is no machine-readable
    indie signal for books the way Bandcamp presence is one for music, and the
    alternatives — publisher filtering, or removing search to make effort the
    filter — were considered and rejected as crude and as self-harm
    respectively.

    **Film and television are cut from v0.** They were a good idea for `Now`
    ("last film I saw" is a strong signal of what someone is into) but they
    would add a third medium, a third visual treatment, and a third integration
    with an API key and terms to accept. Revisit after the room exists.
13. **Mixtapes are cut from v0.** An ordered, titled set of records is a second
    object type needing its own editing surface, and with Bandcamp-only
    playback it means stacking separate iframes — clunky to build, worse to
    use. Emotionally on-brand and the most expendable thing in v0.
14. **A room is public but not indexed.** Anyone with the URL reads it without
    an account; robots are excluded. This is how the thing will actually get
    shown to people — texting someone a link — while keeping a room out of a
    search for someone's name. Rejected: members-only (you could not show your
    room to anyone without first giving them an account) and per-room
    visibility settings (a permissions branch through every render path, for
    ten users who all know each other).

## Constraints discovered during planning

All verified against live endpoints, not from memory.

**Bandcamp has no public catalog API.** `bandcamp.com/developer` documents only
Account, Sales Report and Merch Orders APIs, all gated to labels and fulfilment
partners, all scoped to your own account. No search, no catalog access.

**But Bandcamp links are machine-discoverable through MusicBrainz.** For Duster
– *Stratosphere*, the release-group carries only AllMusic, Discogs and Wikidata
relations; the 2018 Numero reissue *release* carries `free streaming` and
`purchase for download` relations both pointing at
`dusternumero.bandcamp.com/album/stratosphere`, plus Spotify and iTunes
relations. So the resolution chain is: search release-group → browse its
releases with `inc=url-rels` → scan **all** releases for a bandcamp.com
relation. The link lives on a specific release, not on the album concept, and
not on every release.

**Bandcamp embedded players are officially supported.** The Share/Embed control
on every release page generates
`bandcamp.com/EmbeddedPlayer/album=<id>/size=<…>/bgcol=<…>/…`. No key, no auth,
real full-length playback.

**MusicBrainz live API** — free, no API key, real search over artists and
releases, canonical MBIDs. Hard limit of **one request per second** and a
descriptive User-Agent is mandatory; exceeding it gets the IP blocked. That
rate limit is the reason the music index is precomputed rather than resolved
live (§ Decisions 8) — filtering search results by Bandcamp presence would cost
one request per candidate.

**MusicBrainz database dumps** — `mbdump.tar.bz2`, published **twice weekly**
(Wednesdays and Saturdays), licensed **CC0 / public domain**. Contains the core
tables, which include the relationship infrastructure: `url`, the `l_*` link
tables (`l_release_url`, `l_release_group_url`, one per entity pair), and
`link` → `link_type` where the relation type ("free streaming", "purchase for
download") is resolved. Extracting the Bandcamp-linked catalog is therefore a
single offline SQL query with no rate limit.

**Live Data Feed** — hourly replication packets keeping a local mirror within
about an hour of upstream. Free token for non-commercial use, but licensed
**CC-BY-NC-SA 3.0**, unlike the CC0 dumps, and applying packets requires
running the MusicBrainz Server software. Rejected in § Decisions 9.

**Cover Art Archive** — free, no key, no rate limit.
`coverartarchive.org/release/{mbid}/front`, 307-redirects to archive.org.
Thumbnails at 250/500/1200px.

**Open Library** — free public search, no key.

## Roadmap constraint: listening parties cannot run on Bandcamp

Not v0. Recorded because it constrains a v0 decision, and because the vision
assumes otherwise ("Artists and labels could use listening parties for
premieres and prerelease material").

Prior art, and what slot is actually empty, is in
`docs/plans/gloomish-v0/research-listening-parties.md`. Headline: **Bandcamp
already ships listening parties** — synchronised, free, with live chat, working
for unreleased pre-order albums, hosted on bandcamp.com. Building a rival is
not the opportunity; friends-scale parties are.

**Preparing an unreleased record on Bandcamp is possible.** Two mechanisms:

- *Private streaming links* (Bandcamp Pro) — work for private/draft albums, no
  playback limits, revocable, and Bandcamp warns the artist above 100 unique
  visits in 48 hours. But the listener lands on a private page **on
  bandcamp.com**; it is a press-outreach tool, not embeddable. Links disappear
  and redirect once the album goes public.
- *Exclusive Embeds* — the one that fits. Available to any artist with a
  **pre-order** album, or Pro subscribers who disabled streaming on specific
  tracks. Streams tracks absent from the public album page, and is
  **restricted to host sites the artist specifies**. This is how publications
  run track premieres.

  One catch: it is entirely manual — configured in Bandcamp's UI, no API to
  automate. The domain-whitelisting collision with custom domains no longer
  applies; see § Decisions 10.

**Synchronised playback is impossible with any Bandcamp embed.** The player is
a cross-origin iframe with no documented JavaScript or postMessage API. There
is no way to start it on a cue, seek a late joiner to a timestamp, or read its
current position; browser autoplay policy blocks an unprompted start anyway.
"Join ten minutes in and hear what everyone else hears" cannot be built on it.

Real synchronisation requires gloomish to control the audio — either serving the
files and syncing against a server clock (party `started_at` plus an ordered
playlist with durations; client computes elapsed → track + offset, sets
`currentTime`, re-syncs for drift), or running an actual live stream (HLS or
Icecast), where sync is inherent but track boundaries need a side channel.
Both require the artist to **upload audio to gloomish**. For unreleased material,
labels will expect leak protection beyond signed URLs — realistically DRM via
EME, which is a large commitment.

**Consequence for v0:** Bandcamp is a catalog and playback layer for *released*
music, and cannot be the delivery layer for synchronised pre-release events.
The cultural-object model must therefore treat **playback as a pluggable
property of an object**, not hardcode the Bandcamp embed as the only way a
record can play — otherwise events later force the schema back open.

## Out of scope for v0

Everything the vision lists — feed, likes, follower counts, recommendation
algorithms, public metrics, realtime presence, listening parties, artist
accounts, marketplace, paid accounts, room building, drag-and-drop, isometric
Room View, mobile app — plus, from decisions taken here:

- **The entire social layer.** Invitations, friends, guestbook, one-to-one
  recommendations. The vision's core loop is not attempted in v0.
- **Hallways, and discovery of any kind.** Storing canonical MBIDs and OLIDs in
  feature 2 is the hook that keeps them buildable later. Nothing else about
  them is in scope.

  Worth stating plainly, because it is easy to assume otherwise: v0 can make
  someone feel like a **curator** — that is what shelving from a Bandcamp-only
  index does — but it cannot make anyone feel like a **discoverer**. Discovery
  requires other people's rooms to browse, and the network is cut. Finding
  sleeper records *through other people* is a Hallways property and needs a
  population v0 will not have.
- **Themes, palettes, module reordering.** See § Decisions 3.
- **Moderation, blocking, reporting, self-serve account deletion.** No network,
  no strangers, no public signup. These become mandatory the moment any of
  those three facts changes.
- **Business model.** Premium accounts, affiliate commerce, professional
  spaces, events-as-B2B, marketplace. The vision's whole strategy section is
  irrelevant to a craft project and should not shape a single v0 decision.

## Deferred to feature phases

- Authentication method — deliberately undecided until after Spike 0.
- Username rules and root-level routing: `/silvio` at the site root collides
  with every future top-level path. One-way door.
- Image storage: Cover Art Archive hotlink vs. cache; user uploads (limits,
  formats, EXIF stripping).
- The index extract: which link types count as "on Bandcamp" (`free streaming`
  and `purchase for download` both appeared on the Duster release; there may be
  others), and how the monthly rebuild swaps in without downtime.

  **Granularity is settled by default:** the **release-group** is the shelf
  unit — you shelf *Stratosphere*, the album, not the 2018 Numero pressing —
  and a Bandcamp link counts if **any** release beneath it carries one. This is
  what makes the Duster case resolve at all, since the release-group itself has
  no Bandcamp relation and only one of its four releases does.
- Search over the index: matching, ranking, typo tolerance, and what an empty
  result says — the empty state is where someone learns that gloomish has a taste,
  so it carries the message and needs writing, not defaulting.
- Bandcamp: unfurling a pasted URL, extracting `album_id`, and detecting a
  broken parse. Depends on page structure Bandcamp can change without notice —
  needs a visible failure mode.
- Whether a pasted record that is *later* found in a rebuilt index gets
  reconciled to its MBID, or stays a standalone entry forever.
- Playback as a pluggable property of a cultural object rather than a hardcoded
  Bandcamp embed — see § Roadmap constraint. This is the one future-facing
  concession v0 should make, and it is cheap now and expensive later.
- Image upload, now core rather than peripheral: the `Lately` photo slot
  (§ Decisions 11) makes uploads part of the most important surface. Storage,
  resizing, EXIF stripping, orientation handling.
- The exact age thresholds in § Decisions 11. The four bands are the shape;
  1 week / 4 weeks / 3 months are guesses and Spike 0 should tune them against
  a real room.

## Naming

**Settled: the product is `gloomish`.** The earlier working title `ruum` is
gone from the vision and from these artifacts.

One consequence worth holding to, because the rename created it. `ruum` doubled
as a common noun — "a ruum", "their own ruum" — and `gloomish` cannot carry
that; "a gloomish" does not read. So the vocabulary splits, and it is cleaner
than what it replaced:

- **gloomish** is the product. Never pluralised, never preceded by an article.
- **a room** is one person's page. "Silvio's room", "your own room", "a room is
  public but not indexed".

This matches the metaphor the product already runs on — Now, Shelf, Wall, and
the `the-room` feature. Use it consistently in UI copy as well as in these
documents.
