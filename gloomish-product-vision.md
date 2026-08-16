# gloomish — Product Vision

> **Working title:** `gloomish`  
> A quieter social platform for personal connection, self-expression, and cultural exchange.

## Mission

Social networks increasingly optimize for attention, reach, and passive consumption. `gloomish` should optimize for something else:

**Helping people feel closer to each other through the things they care about.**

Instead of broadcasting content to an audience, people create a personal space that reflects who they are right now: what they are listening to, reading, making, thinking about, and recommending to others.

The goal is not to keep people scrolling.

The goal is to make them want to **visit someone**.

## Product principles

### People, not feeds

There is no infinite feed.

You navigate to people and their spaces intentionally. Seeing what changed in a friend's `gloomish` requires visiting them.

Friction is a feature when it creates attention and intention.

### Connection, not broadcasting

The most important interactions happen between people.

Examples:

- "This song reminded me of you."
- "I think you'd love this book."
- Leaving a note in someone's guestbook.
- Giving someone a piece of art, a recommendation, or another small digital object.
- Inviting friends to a listening party or other cultural event.

The primary question is not:

> What do I want everyone to see?

It is:

> What do I want this person to receive?

### Expression, not performance

A profile is a personal space rather than a stream of posts.

People can express themselves through:

- music
- books
- art
- photos
- projects
- notes
- themes
- layout
- collected objects
- memories from events

There should be no public follower counts, engagement scores, or other mechanics that turn identity into a popularity contest.

### Culture, not content

Music, books, visual art, games, writing, and other cultural artifacts are first-class parts of the product.

`gloomish` should help people discover culture through people whose taste they trust, rather than through engagement algorithms.

### Presence, not compulsion

Engagement should come from meaningful reasons to return:

- a friend sent you something
- someone signed your guestbook
- a listening party starts tonight
- an artist is hosting an exhibition
- a friend changed their space and you notice when you visit

Avoid mechanics designed around compulsive checking.

## Brand

### Emotional territory

`gloomish` should evoke the feeling of having a small personal world.

The reference is less "retro social network" and more:

- warm September light through bedroom blinds
- listening to an album alone after school
- playing games late at night
- posters, books, CDs, sketches, and objects that quietly say something about you
- visiting a friend's bedroom and learning who they are through what is around them
- the smaller, slower, more personal internet

The nostalgia should feel **warm and familiar**, not like retro cosplay.

### Tone

`gloomish` should feel:

- cozy
- intimate
- culturally curious
- slightly lo-fi
- expressive
- calm
- personal
- grown-up enough to avoid feeling like a virtual dollhouse

It should not feel:

- gamified
- hyperactive
- corporate
- influencer-driven
- childish
- optimized for virality

### Visual direction

For v0, favor a strong 2D web interface over a fully isometric room.

The interface can still feel spatial and tactile through:

- expressive typography
- warm palettes
- subtle texture
- overlapping objects
- shelves, walls, notes, covers, posters, and physical metaphors
- small atmospheric interactions

An optional isometric **Room View** can come later as a richer representation of the same underlying profile data.

This keeps the product accessible and broadly appealing while preserving the possibility of a more playful spatial mode.

## Core social model

### Personal spaces

Every member gets a public URL:

`/silvio`

Their space represents who they are **now**, not everything they have ever posted.

Possible sections include:

- currently listening
- currently reading
- mixtapes
- bookshelf
- wall
- projects
- guestbook
- friends
- things people sent them

The page is primarily a **state**, not a timeline.

### Invitations

The network grows through people.

Initial model:

1. A member receives a small number of invites.
2. They invite someone they actually want in the network.
3. The invited person gets their own `gloomish`.
4. They receive invites of their own.
5. Inviter and invitee become connected.

The invitation graph should encourage small, meaningful neighborhoods rather than indiscriminate growth.

### Friends

Connections are reciprocal rather than followers.

The product should encourage browsing outward through real relationships:

`Silvio → Anna → Martin → Jo`

There is no global popularity graph driving discovery.

### Hallways

`gloomish` needs a discovery layer beyond direct friendship.

**Hallways connect people through shared taste and interests without becoming communities people post into.**

A hallway might form around:

- indie rock
- shoegaze
- science fiction
- Ursula K. Le Guin
- handheld games
- photography
- a specific artist, album, author, or cultural scene

The purpose of a hallway is to help someone discover **people worth visiting**, not content to consume.

A hallway should therefore contain:

- people
- small signals of why they are relevant
- shared taste
- current cultural activity
- paths into their personal spaces

It should not contain:

- posts
- threads
- karma
- upvotes
- moderators
- a chronological feed
- public engagement competitions
- an incentive to build an audience inside the hallway

The product principle is:

> **Hallways lead to people. They are not destinations themselves.**

For example, an `indie rock` hallway might show a handful of people whose rooms contain overlapping artists, records, mixtapes, or listening-party activity.

Instead of:

> 48,000 members

the interface might explain:

> You both listen to Low, Duster, and Yo La Tengo.

Hallway membership should be **fuzzy and taste-driven**, not primarily a list of categories people manually join.

Signals can come from:

- music, books, art, and other objects in a person's space
- recommendations they chose to keep
- cultural events they attended
- artifacts they collected
- people they are connected to
- explicit interests when useful

This allows discovery through evidence of taste rather than identity labels.

Hallways can also emerge around events.

Examples:

> You and Nina collected three of the same tracks at Anna's listening party.

> You both attended Maja's exhibition.

> You are both reading the same book.

These moments can create an introduction without creating a permanent "community" around them.

The broader discovery model becomes:

**Door** — someone you already know.  
**Friend's door** — someone connected through your social graph.  
**Hallway** — someone whose taste overlaps with yours.  
**Event** — someone who chose to show up to the same cultural moment.

All of these routes ultimately lead back to:

> **a person and their space**

Two guiding principles:

> **Discovery should create introductions, not audiences.**

> **There are no communities to join. There are only places where paths cross.**

### Guestbook

Visitors can leave a small message behind.

This is intentionally different from comments under content.

A guestbook entry says:

> I was here, and I wanted to leave something for you.

### Recommendations

Recommendations are deliberately one-to-one.

Examples:

- recommend a book
- send a song
- send an album
- share a piece of art
- send a link with a personal note

Recipients can decide whether to keep those things in their own space.

Mass recommendation mechanics should be avoided.

## Cultural events

Scheduled events provide synchronous social experiences without requiring a feed.

### Listening parties

A host curates a listening session at a specific time.

Participants:

- enter the host's space
- hear the same music together
- chat while listening
- collect songs for their own space
- leave with artifacts from the event

Artists and labels could use listening parties for premieres and prerelease material.

### Artist exhibitions

Visual artists can temporarily turn their space into an exhibition.

Possible features:

- scheduled opening
- curated sequence of works
- artist commentary
- live chat or Q&A
- collectible exhibition artifacts
- links to prints or physical work

### Readings and book events

Authors, publishers, and bookstores could host:

- live readings
- launches
- book clubs
- Q&A sessions
- prerelease excerpts
- recommendation events

The common pattern is:

**people intentionally show up somewhere together for a cultural experience.**

## Business strategy

`gloomish` should not monetize attention.

### Principle

**Never monetize reach.**

Avoid:

- ads
- promoted posts
- boosted profiles
- paid recommendations inserted into personal interactions
- algorithmic promotion based on advertiser spend
- selling access to user attention

Revenue should increase when the platform creates more:

- expression
- connection
- cultural participation
- useful transactions

### Premium personal accounts

The social layer should remain useful without paying.

Premium should focus on expression and ownership.

Possible premium features:

- more themes
- custom palettes
- richer typography
- custom layouts
- additional profile modules
- custom domains
- more advanced visual customization
- optional isometric Room View
- expanded media/storage allowances

Avoid putting basic human connection behind the paywall.

### Affiliate commerce

When a genuine recommendation naturally leads to a purchase, `gloomish` can earn a commission where appropriate.

Example:

> Anna recommends a book to Silvio.

Silvio can:

- add it to his shelf
- follow a purchase link

If an affiliate relationship exists, `gloomish` receives a small commission.

The recommendation itself must never be influenced by commission rates.

### Professional cultural spaces

Artists, labels, publishers, galleries, bookstores, record shops, and other cultural organizations can have professional spaces.

Paid professional features could include:

- team accounts
- custom domains
- scheduled events
- larger audience capacity
- private or prerelease media
- ticketing or invitations
- analytics
- mailing-list capture
- multiple exhibitions or rooms
- richer commerce integrations

These organizations should exist as destinations people intentionally visit, not advertisements inserted into personal spaces.

### Events as a B2B product

Organizations could pay to host:

- album listening parties
- release premieres
- readings
- exhibitions
- artist Q&As
- label showcases
- record-store sessions

The platform provides the venue and event infrastructure rather than selling impressions.

### Marketplace

Artists and designers can sell digital goods people use to decorate or personalize their spaces.

Examples:

- themes
- wallpapers
- illustrations
- posters
- objects
- animations
- layout packs
- typography packs
- full room packs

`gloomish` can take a marketplace commission.

Discovery happens naturally through taste:

1. An artist creates something.
2. Someone uses it in their space.
3. A visiting friend notices it.
4. They can view the artist or add/buy it themselves.

Avoid mechanics that turn digital goods into speculative status assets.

No resale markets, rarity scores, or artificial financialization.

### Event artifacts

Cultural events can leave behind meaningful digital objects.

Examples:

- listening-party poster
- exhibition card
- signed digital bookplate
- tour artwork
- track collected during a premiere

These should feel like memories of participation rather than achievement badges.

## v0

The goal of v0 is to prove the core social loop:

> **Create a personal space → invite someone → visit them → leave something meaningful.**

### v0 must include

#### Identity

- authentication
- unique username
- public profile URL such as `/silvio`

#### Personal space

A responsive, visually distinctive 2D profile.

Initial modules:

- currently listening
- currently reading
- mixtapes
- bookshelf
- wall / notes
- guestbook

The interface should already feel personal and tactile, even without a room editor.

#### Invitations

- small initial invite allowance
- single-use invitation flow
- invitee receives their own profile
- invitee receives invites of their own
- inviter and invitee become connected

#### Friends

- reciprocal connections
- easy navigation between connected people
- no follower counts

#### Guestbook

- authenticated visitors can leave a message
- profile owner can manage entries

#### One-to-one recommendations

At minimum:

- send a song
- recommend a book
- attach a personal message
- recipient sees who sent it
- recipient can keep or dismiss it

### Explicitly not in v0

- feed
- likes
- follower counts
- recommendation algorithm
- public engagement metrics
- realtime presence
- listening parties
- artist accounts
- marketplace
- paid accounts
- arbitrary room building
- drag-and-drop layouts
- isometric Room View
- mobile app

## v0 success criterion

The first version succeeds if this feels true:

> **I send someone my `/silvio` URL. They spend a minute there and feel like they know me a little better. Then they create their own space, and we have a reason to visit each other again.**

The product should feel meaningfully different from posting into a feed even before the larger vision exists.

## Long-term product thesis

`gloomish` can become a platform for:

**personal connection, self-expression, and cultural exchange.**

The social network is the foundation.

On top of it can grow:

- personal spaces
- meaningful recommendations
- hallways for discovery through shared taste
- live cultural events
- artist and organization spaces
- digital goods
- cultural commerce
- new ways of discovering people through taste

The constraint holding everything together:

> **Build reasons for people to spend time with each other, not reasons for them to spend more time staring at the platform.**
