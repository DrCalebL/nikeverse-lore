# The Wend: lore proposal (a side game's placement)

**Status: PROPOSAL. Not canon.** The owner (Tier 0) approved the placement for the side game *The Wend*
(`DrCalebL/nikeverse-platform-game`, local `nikeverse-platform-game`) on 2026-12-16: *"Yes approve all three"*, item 2,
the lore placement (game repo `docs/OWNER-RULINGS.md`, section "2026-12-16: where The Wend sits in Nikeverse lore";
synthesis `docs/brainstorm/2026-12-16-lore-synthesis.md`). This file records that placement against the canon so the
two can be checked. **It edits nothing in `CANON.md`, the JSON, or any ratified file.** Like Deadwake
(`GAME_DELTAS.md:28`), The Wend **authors no canon**: nothing it ships may be cited back here as canon unless the owner
later ratifies a line of it into `CANON.md`.

Sources in the game repo: `docs/brainstorm/2026-12-16-lore-A-timeline.md` (timeline lens), `-lore-B-overlap.md`
(overlap lens and red lines), `-lore-C-story.md` (story and action lens), `-lore-synthesis.md` (the approved answer),
`docs/OWNER-RULINGS.md` (2026-12-11: the Wend + "Pull the Pins" hybrid, Dolmorrow, Holdfast; 2026-12-16: the
placement), `docs/brainstorm/2026-12-16-enemy-art-synthesis.md` (Flotsam and Nails, tin-white nail heads, flat paper
only for Dolmorrow). All canon citations below are `file:line` in this repository.

---

## 1 · The placement in one paragraph

The Wend is a living world that walks from reality to reality and never stops. It is **its own reality, on its own
clock**, off the main line. Its one tie to the main line is **Nolem, between the Shattering and Comic Book 1**: he is
awake, not yet at full strength, and reaching into other realities through things he made. He cannot take a world he
cannot find, and a world that never stops walking cannot be found. So he made **Dolmorrow**, whose work is to hold a
moving place still long enough to be found, and Dolmorrow's crew of soulless constructs (working name
**Tackwrights**) hammer **Holdfast nails** into each new reality the Wend's foot lands in, to pin it. Three of the
Wend's own go down the leg and pull the pins: **Ballast** (the Wend's native Nike form), **Kiteback** (a stray Nike form
from another reality) and **Drover** (the Wend's Charles). **Nolem is never on screen and never speaks.** The game ends
with the Wend walking on, unfound, so nothing in Book 1 or after it changes.

## 2 · Canon ties (each one cited)

| # | What The Wend uses | The canon it rests on |
|---|---|---|
| T1 | **The Wend is a reality of its own, with its own clock**, never dated against the main line | Realities keep independent clocks; "how many years apart are two realities" has no referent; crossing is a change of world, not a distance in years (`CANON.md:64-81`). Other realities are expansion room and arrive without rewriting history (`CANON.md:559-561`). Realities are thousands, not eight (`CANON.md:55-59`, quoting `comic-books/book-01/script.md:169`). |
| T2 | **The window: after the Shattering, before Comic Book 1** (working name "the Waking Years", see Q3) | The Shattering ends with "Nolem retreats to adapt his strategy" (`timeline/ages.json:62`, `:73`). The Prime Era opens with Cthulhu's warning (`timeline/prime-era.json:13-15`; `CANON.md:540-541`). No game, comic or expansion stages this window today (game repo lens A, "Why no game lives there"). |
| T3 | **Nolem reaching into other realities through things he made** | Tier-1 evidence (dialogue): *"Nolem has been using his shadow entities to meddle with creatures in other universes"* (`comic-books/book-01/script.md:26`, quoted again at `timeline/prime-era.json:15`). He "can only go into realities and kill and absorb random people" and is "not strong enough yet" (`script.md:177-180`); "dormant for a long time, and awoke just recently" (`script.md:187`). |
| T4 | **Nolem can only take what he can find**; a walking world is unfound | "A Singular can only fold space to coordinates it already knows… what he cannot find he cannot take" (`singulars/nolem.json:90`). "What he cannot LOCATE he cannot touch" (`singulars/index.json:7`). The only thing that has ever held him is a place whose coordinates shift many times a second (`singulars/nolem.json:58`; `comic-books/book-01/script.md:910-912`). "He cannot go where he has never been told" (`CANON.md:602`, item 5). **The Wend's exact wording is proposed, not asserted** (Q2). |
| T5 | **Nolem is never on screen and never speaks**; he is felt through one thing he made | Presence rules: one thing he made on purpose per place, found as a design; never on screen before Void Terminus; never explained; never weather or an ambient force; bound, never killed; he always keeps one (`CANON.md:629-633`, item 12). No Nolem line is approved but "Nearly." (`CANON.md:640`, item 14). The Wend gives him no line at all. |
| T6 | **Nolem is frightening even while weak** | Owner: "He needs to be big, scary and powerful" (`singulars/nolem.json:55`). Read with T3 as "not yet at full strength, already terrifying". |
| T7 | **Ballast is the Wend's one native Nike form** | One form per universe is PROVENANCE, not occupancy: each form originates in one world (`CANON.md:51-62`). |
| T8 | **Kiteback is a stray: a form from another reality who came aboard** | Same ruling: where a form has come to rest is not bounded by where it originated (`CANON.md:55-56`). This also lets each footfall reality keep its own native (Ferrymoss Nike and others) without two forms originating in one world. |
| T9 | **Ballast and Kiteback stand, with hands; each keeps one look** | A Nike stands, has hands, wears its identity; the bond is slack, chest to chest, never a leash (`CANON.md:813-819`, §2.3). A kind keeps its look (`CANON.md:829`, §2.4). |
| T10 | **Drover is the Wend's Charles** | The Charles Constant: "Wherever Nikes exist, a Charles exists to help them" (`characters/charles-variants/index.json:2`); the Constant is born of the Shattering (`CANON.md:538`). Drover is a plain human, never OG Charles, Hub Charles, a listed variant or Charles AI. **He is not a Collector**: the Collector is "a thing only the Echo Era could produce" (`CANON.md:512`). |
| T11 | **Dolmorrow, an instrument Nolem made** | Precedent for a Nolem-made instrument smaller than him: the Dimension Eater, class "Instrument of a Singular" (`entities/index.json:10`), which answers the same coordinate limit a different way: it "EATS ITS WAY" to a place (`singulars/nolem.json:90`). Dolmorrow is the other answer: he holds a moving place still. The `entities/` rule binds him: never a Singular, never given a purify path, never larger in the story than Nolem (`entities/index.json:2-3`). |
| T12 | **The Tackwrights are soulless constructs that go out in sparks** | Constructs "have no soul to free; they die in cold, clean sparks" (`CANON.md:792-793`, §2.1). No soul-mote, nothing to bond, nothing to wake. |
| T13 | **The game ends with the Wend walking on unfound** | Keeps Book 1 untouched: Nolem's next target after this window is Stoner Nike (`comic-books/book-01/script.md:224-227`), and Book 1 begins elsewhere. |

## 3 · The entries

### 3.1 The Wend (a reality)

- A whole living world, a hill-country on four stilt legs, that walks from reality to reality and never stops. Its
  stride is its clock. Each **footfall** sets one foot down in another reality for a while.
- It is safe only while it moves. A pinned foot is a found world.
- It is **never** a Singular, never larger than Nolem, never one of the eight dimensions of the Echo Era, never a
  reserved dimension, never Crossing I-III or the Late Shore (the MMO's other realities), never a prison or trap of
  Nolem's, and never visited by a Collector.
- Why it walks is never fully explained (game repo lens C keeps that as a mystery only). It is not a §4.1 mystery and
  needs no `neverAnswerTerms`; it is simply left unsaid.
- Wording: the Wend **walks, strides, steps**. It never "drifts between realities" (Cosmic Nike's line,
  `characters/legendary-nikes/index.json:461`) and never rides "dimensional currents" (Cardano Whale Nike,
  `characters/legendary-nikes/index.json:439`).

### 3.2 Ballast (a Nike form) · **OWNED BY THE WEND**

- The one Nike form native to the Wend (T7). Heavy, because the world is: he is its ballast.
- A form among the 5,555, a someone and a kind. Stands, hands, one look (T9).
- ⛔ **Owned by The Wend. The MMO, the Discord game and every other sibling must never ship Ballast as a catchable or
  bondable Nike**, never deliver him in a Log release (`CANON.md:737`, item 37), and never stage him outside The Wend.

### 3.3 Kiteback (a Nike form) · **OWNED BY THE WEND**

- A stray: a Nike form whose home is another reality, who came aboard the Wend at an old footfall and stayed (T8). Light;
  rides the gusts of the stride.
- Her home reality stays unnamed. It is never one of the eight dimensions, a reserved dimension, Earth, or a reality
  any sibling owns.
- ⛔ **Owned by The Wend**, on the same terms as Ballast.

### 3.4 Drover (the Wend's Charles)

- The Wend's Charles under the Charles Constant (T10). He drives the stride as a drover drives a herd; he is the one who
  pulls nails and calms frightened creatures. Plain human, origin plain.
- Not a Collector, never bonds or "becomes" a Nike (the Collector rules of §2.4 do not apply to him), never a Reach-Back.
- Proposed **not** to be added to `characters/charles-variants/index.json` (Q5).

### 3.5 Dolmorrow (a new kind of being)

- **An instrument Nolem made from what he took.** His one work: to hold a moving place still so that Nolem can locate
  it. Where the Dimension Eater eats its way to a place, Dolmorrow pins a place that will not hold still (T11).
- **A new kind.** He is **NOT a Retnuhxed** (no husk, no warm soul-mote; game repo `docs/OWNER-RULINGS.md` 2026-12-11),
  **NOT a construct** (he is not soulless junk that sparks out), and **NOT a yokai** or any shape corruption wears
  (`CANON.md:793-795`). He is not a Harbinger (those are fallen human Collectors) and not a Singular.
- Smaller than Nolem and below him. The "one thing he made on purpose" for the Wend (`CANON.md:629-630`, item 12 (i)).
- **Never speaks** (game ruling 2026-12-12: paper-cut notes, a many-voice hum, a step closer each footfall). He stands far
  back in the parallax, and he alone is **flat paper** in a painted world (enemy-art synthesis call 1): the one flat
  thing, which is what makes him wrong.
- If adopted into the bible, he belongs in `entities/` as narrative-only, under its rule (`entities/index.json:2-3`).
  This proposal does not add him there.
- Wording rule: write **"made from what he took"**. Never say whether what he took was souls or only what they knew
  (`CANON.md:644-645`, item 15). See Q1: the game's 2026-12-11 wording and its "souls total" counter press on this.

### 3.6 The Tackwrights (working name): the crew that pins the Wend

- Soulless constructs built by Dolmorrow's crew, at each footfall, out of the lost things of that reality: driftwood,
  hulls, bottles, cart wheels, bells, chains, lanterns (the **Flotsam and Nails** look). The shapes are wrong (a hull
  walking), not monstrous.
- One job: hold the Wend's foot still long enough for the nails to bite. That is why they swarm, block exits and crowd
  the footfall.
- **They go out in sparks** (T12): the nails spring out as sparks and the body drops as plain junk. No soul-mote, no
  waking, no bond. So rooms may hold many of them with no moral weight.
- The **Nailwright** is the crew's foreman construct: it hammers nails and rebuilds nearby constructs.
- Proposed reading: the Tackwrights are **one** kind of what Book 1 calls Nolem's "shadow entities" (T3). That phrase
  is not used as their name in the game, and this proposal does not claim it covers only them (Book 1 also names the
  Retnuhxed as "dark forces" in the same breath, `script.md:224-226`).

### 3.7 The Holdfast nails

- Iron nails with **cold tin-white heads**, the shared mark of every Tackwright (3 to 7 per body). Driven into the ground
  at a footfall, they moor the Wend's foot. Pull them and the Wend lifts its foot and steps on.
- **Never violet.** Cold violet belongs to corruption in the MMO; the game's earlier "cold-violet nails" are retired
  (enemy-art synthesis call 2).
- A nail is a tool, not corruption: nothing a nail touches is numbed by it.
- The game's **Nailed** variant (was "Rimed") is a construct with a Holdfast nail driven through it.

## 4 · Red lines (never in The Wend)

From game repo lens B, section 4, kept here so a sibling can check against them:

- **Names taken elsewhere:** "Nolem's Shadow" (MMO raid boss, `entities/index.json:16-20`) and "shadow entities" as an
  enemy name; the Nexus Watcher; Despair Incarnate; the Dimension Eater / Nol'tur; the Retnuhxed (Nolem's "shadow army",
  `singulars/nolem.json:77-78`); Dexter Hun; Cthulhu on screen; any named Harbinger (Vane, Vesper, Yuki, Erik, Slate,
  Cassius, Echo, the Abyssal Horror). Harbingers are fallen human Collectors of the main line (`CANON.md:465-470`), so
  the Wend has none.
- **Nikes and Charleses taken elsewhere:** the twenty-seven and every expansion Legendary; the MMO starters, Blank and
  Pebble; Fire and Sumo; the Book 1 cast; Shiro; Nike Prime; OG Nike; every named Charles and Charles AI; Earth Charles
  and the four-legged Earth Nike.
- **Places taken elsewhere:** the eight dimensions; every reserved dimension; Crossing I-III and the Late Shore; the
  Training Grounds pockets; Book 1's places; Earth; Charles's Farm; the Hearth and the Sanctuary.
- **Lines and nouns:** Collector, Walker, Guardian, the Seat, the Weaver; "Nearly.", "Carry me.", "the 4,892
  timelines", "the Seven-Tongued Deceiver", "Hold the Door"; "drifting between realities"; "dimensional currents".
- **Rules:** no Nolem on screen; no flashback to or imagery of the Shattering; no third Singular; no time travel and no
  date against the main clock (`CANON.md:704`, item 33); no count of fragments, no *spare*/*extra* Nikes; no answer to
  any §4.1 question (`CANON.md:1055-1065`), Cthulhu's reason and Nike Prime's whereabouts included; no retired term.
- **The fallen taxonomy holds:** nothing in The Wend is a Corrupted Nike, a Retnuhxed or a Harbinger. If a creature is
  ever shown under corruption, the act is a **waking**, never a freeing, and the numbing is accepted, never installed
  (`CANON.md:1164`). See Q6 for the game's "draped" creatures.

## 5 · Open questions for the owner

| # | Question | Recommendation |
|---|---|---|
| Q1 | **Dolmorrow and what he is made of.** The game's ruling (2026-12-11) says "made from many trapped souls", and the game counts "souls" shaken loose from him into a shared total. Canon says it is never said whether what Nolem holds of an absorbed soul is the soul or only what it knew (`CANON.md:644-645`, item 15). Souls coming out of Dolmorrow would answer that. | Lore wording "made from what he took"; in game, what comes loose is shown as lights going home, never called a soul set free from Nolem, and the counter's player-facing noun is reviewed. Owner call. |
| Q2 | **The exact wording of "Nolem can only take what he can find."** Canon has it (`singulars/nolem.json:90`, `singulars/index.json:7`), but only for coordinates. The Wend extends it: a world that never stops walking cannot be located. | Adopt as "a world that never holds still cannot be found, and what he cannot find he cannot take", as The Wend's line only, not a new rule here. Note the risk: a walking world is a natural cousin of the coordinate trap (`singulars/nolem.json:58`); the game must never suggest the Wend could hold Nolem. |
| Q3 | **A name for the window.** "The Waking Years" (lens A) collides with **the Weaver-Waking** (`CANON.md:553`) and with *waking* as the word for reaching a corrupted Nike, and canon dates Nolem's awakening **before** the First Bond (`timeline/ages.json:42`, `:51`), so "waking" after the Shattering misleads. Book 1's "awoke just recently" (`script.md:187`) is a separate tension this proposal does not resolve. | Rename. Candidate: **"the Meddling"**, from Book 1's own word (`script.md:26`; 0 hits in this repo). Or leave the window unnamed. |
| Q4 | **"Crossing" name clash.** The game's approved word "Crossing" (a run of three footfalls; kept 2026-12-11) shares a name with the MMO's Crossing I-III (build repo `EXPANSION_ROADMAP_2026-09-29.md` rows 53-58). Canon itself uses "crossing" only as an ordinary verb (`CANON.md:68`). | Rename in the game for zero shared words (lens recommendation earlier was keep; the owner left it open on 2026-12-16). |
| Q5 | **Is Drover a "Charles Variant"?** The Absolute Order ranks "the Charles Variants" with the twenty-seven (`CANON.md:25-27`). | No: a Charles of the Constant only, unlisted, like Earth Charles. Not added to `characters/charles-variants/index.json`. |
| Q6 | **The "draped" creatures** (game canon line "the drape is struck, never the creature"). A shadow *laid on* a creature by Nolem's crew reads as installed numbing, which canon forbids (`CANON.md:1164`). | Make the drape a construct piece worn over the creature (a thing, not corruption), so striking it is striking junk, and Drover calms the creature. Owner call. |
| Q7 | **Tackwrights as Book 1's "shadow entities."** Naming any being as the referent of a Tier-1 phrase is authoring the comic's back-story. | Keep as "one kind of" (3.6), never the only kind, never named so in game. |
| Q8 | **The other Wend-owned forms.** Ferrymoss Nike, Cairn Charles and the hub natives (game 2026-12-11) are also The Wend's. | Record them as owned by The Wend on the same terms as Ballast and Kiteback when their sheets are approved. |
| Q9 | **Final names.** "Tackwrights" and "Nailwright" are working names; "Holdfast" is kept (also a Steam title). | Name-check each against this repo, the MMO docs and the Discord data before ship (lens B's check found 0 hits for Wend, Ballast, Kiteback, Drover, Dolmorrow, Holdfast, Tackwright). |

## 6 · What this proposal does not do

- It does not change `CANON.md`, `entities/`, `characters/`, `timeline/` or any JSON.
- It does not make the window, the Wend, its forms, Dolmorrow or the Tackwrights canon. If the owner ratifies any of it,
  that ruling lands in `CANON.md` (and `entities/` for Dolmorrow) in its own session, with a `CHANGELOG.md` entry.
- It is recorded as a game in `GAME_DELTAS.md` (header table and §4), in the style of Deadwake: it authors no canon.
