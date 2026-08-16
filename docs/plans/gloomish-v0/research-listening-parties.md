---
feature: gloomish-v0
phase: product
status: research
depth: full
updated: 2026-08-16
---

# Prior art: online listening parties

Research note, not a plan. Written because the vision proposes listening
parties as a core future feature and assumed they would be built on Bandcamp;
`00-epic.md` § Roadmap constraint establishes that they cannot be. This
document asks the prior question: **what already exists, and what slot is
actually empty?**

Verified against primary sources (help centres and product pages) in August
2026, not from memory.

## The finding that matters most

**Bandcamp already ships listening parties, and they do precisely what the
vision describes.** From Bandcamp's own help centre:

> All listeners hear the album simultaneously. The album will automatically
> begin playing the first track and progress through the tracks until the end.
> If you join late, you'll tune in to wherever everyone else is in the album —
> there's no individual playback from the start.

Specifics:

- **Free** to attend, anyone with the link. Basic listening needs no account;
  some interactions need a free fan account.
- **Live chat** throughout, staying open one hour after the last track.
- **Works for unreleased albums** — explicitly positioned as "an excellent
  companion to a pre-order", letting fans "hear your entire album before it's
  available anywhere else".
- **Artist sets it up in minutes** — pick an album, pick a time, write a
  description; Bandcamp runs playback. No manual start.
- **Purchase integration** — buy or pre-order in any format during the event,
  with shout-outs in chat for buyers.
- Albums must be under 24 hours; all published tracks play.
- **Hosted on bandcamp.com.** No evidence of an embed path for external sites.

So the answer to "I can't be the first person to have this idea" is: correct,
and the incumbent whose catalog gloomish is built on shipped it, free, aimed at
exactly the independent artists gloomish cares about.

## The three architectures

Every product in this space is one of three things. The distinction is not
cosmetic — it determines the rights burden, which determines whether a small
project can build it at all.

### 1. Synchronised clock, listener brings their own audio

The platform delivers **no audio**. It publishes a time and hosts the
conversation; everyone presses play on their own copy at the same moment.

**Tim's Twitter Listening Party** is the canonical example — devised by Tim
Burgess in the March 2020 UK lockdown, an album a night at 10pm GMT, with the
musicians who made it live-tweeting alongside. Listeners used vinyl, CD,
cassette, streaming, whatever they had. It became a genuine cultural moment and
attracted academic study.

- **Rights burden: none.** The platform never touches a master recording.
- **Build cost: trivial.** A scheduled time, a countdown, a chat room.
- **Weakness:** no true synchronisation. Drift is real and late joiners must
  self-seek. In practice this mattered far less than anyone expected.

### 2. Listener's own subscription, orchestrated by the platform

Each listener connects their own streaming account; the platform commands
those accounts to play the same thing at the same time.

**Stationhead** is the significant one. It links to Spotify and Apple Music,
each listener needs their own subscription (not necessarily the same service),
and playback stays synchronised. Its decisive feature is that **every listen
counts as an official stream on the listener's own account** — 100 listeners
means 100 streams — which is why fandoms adopted it at scale. It has hosted
parties for Taylor Swift, BTS, Stray Kids and PLAVE. Same family: Spotify Group
Session, Apple Music SharePlay, JQBX, and the plug.dj / turntable.fm lineage.

- **Rights burden: none directly** — Stationhead makes no label deals; the
  licence lives with the DSP, and the listener's subscription pays for it.
- **Build cost: high.** Deep integrations with DSP playback APIs.
- **Hard limits:** everyone needs a paid subscription to a supported service,
  and **it cannot work for unreleased music** — the track has to exist on the
  DSP to be played.

### 3. The platform delivers the audio

A real broadcast. The platform holds the file or the stream and serves it.

**Bandcamp Listening Parties** and **YouTube Premieres** are the standards.
YouTube Premieres are now routine for music releases: scheduled debut,
countdown, everyone watching the same frame, chat aligned to moments in the
track, no skip controls. Internet radio (NTS, Rinse, dublab), Twitch DJ
streams, and Mixcloud Live are the same architecture with different framing.

- **Rights burden: full.** The platform needs licences, or the rights-holder's
  direct permission for their own material.
- **Build cost: high** — streaming infrastructure, and for unreleased material,
  leak protection that realistically means DRM.
- **Unique capability:** the **only** architecture that works for unreleased
  music. This is exactly why premieres happen on YouTube and Bandcamp.

## Summary

| Product | Architecture | Rights held by | Unreleased? | Scale |
|---|---|---|---|---|
| Tim's Twitter Listening Party | 1 — clock only | nobody | no | one host → many |
| Stationhead | 2 — BYO subscription | the DSP | no | fandom |
| Spotify Group Session / Apple SharePlay | 2 — BYO subscription | the DSP | no | small groups |
| Bandcamp Listening Parties | 3 — platform delivers | Bandcamp + artist | **yes** | artist → fans |
| YouTube Premieres | 3 — platform delivers | YouTube + rights-holder | **yes** | artist → fans |
| Internet radio (NTS, Rinse) | 3 — platform delivers | the station | no | broadcast |

## What this means for gloomish

**1. Do not build a type-3 delivery platform.** It would mean competing
directly with Bandcamp, on Bandcamp's own territory, for Bandcamp's own
artists, while taking on licensing and DRM obligations Bandcamp already carries
— and Bandcamp gives it away free. The vision's "artists and labels could use
listening parties for premieres and prerelease material" describes a product
that exists and that gloomish is poorly positioned to beat.

**2. There is an empty slot, and it is the one gloomish is shaped for.** Every
product above is **broadcast**: one host, many listeners, artist to audience.
Tim's is one host to thousands. Stationhead is fandom-scale. Bandcamp and
YouTube are artist-to-fans. **Nobody serves six friends listening to a record
together.** That is not a premiere — it is the vision's actual emotional
territory, "listening to an album alone after school", except not alone.

**3. Friends-scale parties fit architecture 1, which costs nothing.** No
rights, no DRM, no streaming infrastructure. A time, a countdown, a chat, and
everyone plays their own copy — including, for released music, the Bandcamp
embed gloomish already has. The synchronisation is social rather than technical:
the same mechanism that carried Tim's Listening Party through a pandemic.

This does not deliver "join ten minutes late and land at the same timestamp".
Only architectures 2 and 3 do, and both are out of reach — 2 needs DSP
integrations and a subscription per listener, 3 needs licensing. A late joiner
can be *told* where to seek to, which is the honest version of the feature at
this cost.

**4. Integrate with Bandcamp's parties rather than competing.** A room could
surface that a friend is attending a Bandcamp listening party tonight and link
out to it. Cheap, useful, and it points at the artist getting paid — which is
consistent with "never monetize reach".

## Would anyone actually attend one?

The obvious objection is that a scheduled event costs people time. That is the
weaker objection: an album is forty minutes, against a book club's month of
reading or a film night's two hours. Forty minutes is cheap for a scheduled
social occasion.

The stronger objection is **why tonight**. Appointment media has been in
decline for thirty years, and what survives — live sport, finales, results
nights — survives because it genuinely cannot be had later. A record has no
spoilers and does not expire. Nothing about the record compels attendance.

It follows that the draw must be **the people**, which is a design constraint
rather than a reason not to build it:

- Invitation from a specific person, not an open listing.
- Small enough that an absence is noticed. Six where you would be missed is a
  different product from sixty where you would not.
- The record is the occasion, not the reason.

Tim's Twitter Listening Party is confounded evidence. It exploded when nobody
had anywhere else to be and contracted afterwards. It shows the format can
work; it does not show it works against an ordinary week.

**The untested assumption, and the one that could sink it:** does chatting over
a record actually work? Music is not film — conversation competes with it
rather than layering over it, because reading a chat and properly hearing a
song are the same attention. Tim's worked partly because the person typing made
the record, so the text added to the listening rather than fighting it, and
partly because Twitter is skimmable enough to ignore. Six friends typing over a
forty-minute album may be worse than either listening alone or simply hanging
out.

This is testable with friends, a group chat and a stopwatch, before any code
exists. It should be tested that way.

**The real competitor is Discord**, not Bandcamp — a friend sharing their
screen, free and already installed. gloomish's version only wins on ritual and
artifact: a record chosen deliberately, an invitation that means something, it
happening inside someone's room, and something left behind afterwards. It does
not win on mechanics.

## Consequence for the business model

An artist hosting an architecture-1 party on gloomish would get a **strictly worse
product than Bandcamp's free one** — Bandcamp delivers the audio, sells the
record during the event, and shouts out buyers in chat. Nobody pays for a
weaker version of a free thing.

The conclusion is not that the business fails but that **the artist is not the
customer**. Members are, via premium personal accounts, which the vision
already proposed and which do not depend on events at all. The
professional-spaces and events-as-B2B tiers assumed gloomish could be a venue; it
cannot, and those tiers should be considered dead rather than deferred.

If artists appear, they appear as **guests in someone's room** rather than as
tenants with a storefront — which is more consistent with "there are no
communities to join, there are only places where paths cross" than a paid
artist account ever was.

## Open questions

- Is a Bandcamp Listening Party embeddable, or strictly bandcamp.com? Nothing
  found either way; assumed bandcamp.com only.
- Do Bandcamp Listening Parties require Bandcamp Pro? Eligibility is not stated
  in either the help centre or the product page.
- Does Bandcamp expose scheduled parties in any machine-readable form? If not,
  the integration in point 4 is manual — a member says they are going.
- Does architecture 1 actually feel good at six people, or does drift ruin it?
  Untested, and cheap to test with friends and a stopwatch long before any code
  is written.
