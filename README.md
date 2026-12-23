# Backyard Bombers

A silly home run derby you play in a web browser.

## How to run it

**The easy way:** double-click `index.html`. It opens in your browser and works.

**If you want a local web address** (handy for testing on your phone), open a
terminal in this folder and run:

```bash
node .claude/serve.js
```

Then visit http://localhost:8123

## How to put it on the internet

Drop this whole folder into a GitHub repo, go to **Settings → Pages**, and set
the source to your main branch. No build step, nothing to install.

## The files

| File | What's in it |
|---|---|
| `index.html` | The page and all the menu screens |
| `style.css`  | Colors and layout for the menus. No game art here. |
| `content.js` | **All the numbers and all the jokes.** Bosses, bats, pitches, characters, taunts, landmarks, announcer lines. |
| `sound.js`   | Every noise in the game, built from scratch with the Web Audio API. No sound files. |
| `game.js`    | The machinery. You shouldn't need to open this to rebalance anything. |
| `.claude/`   | Optional dev helper (the little local server). Not part of the game. |

## Rebalancing

Open `content.js`. Change a number, save, refresh the browser.

**The single most important dial is each boss's `target`** — how many total feet
you need over 10 pitches to beat them. For reference, a decent player who manages
the power meter averages roughly **3,600–4,700 ft** a round with the Regular Bat.
Current targets:

| Boss | Target |
|---|---|
| Nana | 900 |
| Pop | 1,600 |
| Pat & Joey | 2,200 |
| Uncle Matt | 2,500 |
| The Dogs | 2,800 |

Nana's is deliberately very low. A kid who just holds the button the whole way
(which maxes out the red overswing zone every time on her slow lobs) still scores
around 1,000–1,600, so she's winnable while you're still learning to let go early.

Other useful knobs, all in `CONFIG` at the top of `content.js`:

- `chargeSeconds` — how fast the power meter fills
- `perfectMs` / `goodMs` / `contactMs` — how forgiving the timing is
- `overswingPenalty` — how badly a full red meter hurts
- `baseDistance` — how far everything goes

## Streaks

Chain solid hits together and you earn **bonus feet** on top of the distance.
The bonus keeps growing the whole way up — +40 ft at a streak of 2, +240 at 7,
+360 at 10 — so pitch 8 of a chain is worth six times pitch 2. A flawless
10-pitch round is worth 1,800 ft of bonus on its own.

It pays a bonus rather than multiplying your score, which is why the boss
targets above still mean what they always meant.

**The chain is judged on your timing only**, before the overswing penalty comes
off. That's deliberate: a kid who reads the pitch right but holds the button too
long still gets credit for the read. Watching the ball is a skill a seven-year-old
can learn; managing the power meter is not, yet. Measured over 1,500 simulated
rounds a boss, judging on timing lifts a young player's best chain from 2.6 to
4.1 and leaves skilled play untouched.

A whiff, a late swing or a ball sliced foul resets you to nothing. Dottie running
one down does *not* — you hit that ball properly, she just got there first.

Knobs in `CONFIG`:

- `streakMinQuality` — how cleanly timed a hit must be to count (0 to 1)
- `streakBonusFeet` — bonus feet for each level above the first
- `streakMaxLevel` — where the chain stops growing (10 = never, in a 10-pitch round)

## Medals, hats and the trophy room

Four medals a boss, **20 in all**, so a boss you've already beaten is still
worth playing:

| Medal | How you get it |
|---|---|
| 🥇 Beat them | Score their target |
| ⭐ No whiffs | Touch all ten pitches |
| 💥 Big bomb | One hit over that boss's bomb distance |
| 🔥 Hot streak | A long enough chain of solid hits |

The bomb and chain numbers live in each boss's `medals` block in `content.js`.
They were picked by simulating 5,000 rounds a boss and sit near the 70th
percentile for a decent player, so they land about a third of the time. Lower
them to hand medals out more freely.

**Hats** (the `HATS` block) are pure decoration and do nothing at all to how
you hit the ball. Each one has a `need` — how many medals you must have won in
total before it turns up. You don't *spend* medals, so nobody has to decide
whether a hat is worth more than a crown. Ten hats, from the Ball Cap at 1 medal
to The Crown at all 20.

If a hat sits badly on somebody's head, each character has `hatX` and `hatY`
in `CHARACTERS` — fractions of the batter's size, negative Y is up — and
`CONFIG.hatSize` makes every hat bigger or smaller at once.

**🏆 TROPHY ROOM** on the title screen shows medals won, what's still to win for
each boss, your longest hit at each place, and every hat.

## The best line

A dashed line sits across the field at your longest hit ever **at that place**.
When the ball goes past it, the line turns teal and says PASSED YOUR BEST. It's
hidden while the camera is down at the plate, so it never clutters the pitch.

Tracked per field and **solo only** — in versus the device is being passed
around, and one person's record sitting on the field all game would just be
confusing.

## The five fields

Each boss plays at their own place. They're all in the `FIELDS` block in
`content.js` — sky colours, grass colours, fence distance and style, the crowd,
the scenery out past the fence, and that field's own landmark list.

| Boss | Venue | Fence |
|---|---|---|
| Nana | The Backyard (wooden privacy fence, tomato plants) | 160 ft |
| Pop | The Neighbourhood Field (chain link, snack stand) | 280 ft |
| Pat & Joey | Boro Park, Milltown (playground, tennis courts, community pool) | 300 ft |
| Uncle Matt | The City Lot (concrete wall, taxis, skyline) | 320 ft |
| The Dogs | Backyard Bombers Park — night game, under the lights | 400 ft |

The fence is **cosmetic only** — the ball flies straight over it, so moving a
fence just changes how the place looks and where "over the wall" starts.

Landmarks are split in two: `NEAR_LANDMARKS` (the dribblers and bloops, shared
by every field) and each field's own `landmarks` list for anything that clears
its fence. A field's list should start at its fence distance.

## Versus mode

**👥 VERSUS** on the title screen. 2–4 people on one device, taking turns —
each player gets a full 10 pitches, then passes it on. Type names at the start,
pick your character and bat before each turn, and there's a ranked results table
at the end with a 🏆 for the winner.

Everybody gets **all four characters and every bat except the Frozen Fish**,
whether or not anyone has touched single player. The Frozen Fish is the one
thing you have to earn — beat the ladder in single player and it shows up in
versus too. To just hand it out, set `versusLocked: false` on it in `content.js`.

Versus never touches your single-player progress: no unlocks, no ladder
movement, and your best scores stay yours.

Settings in `VERSUS` (in `content.js`):

- `bossMode` — `"sameForAll"` (default: one random boss, everybody faces them,
  which is fair) or `"randomEachTurn"` (everybody draws their own, which is
  chaotic and a bit unfair)
- `minPlayers` / `maxPlayers` / `maxNameLength` / `defaultNames`

### A note on gear

The character/bat combo matters a lot, and that's deliberate — but here's the
measured shape of it, so you can tune if you want. Average round vs Pop:

| Combo | Sharp timing | Sloppy (a kid) | Flailing |
|---|---|---|---|
| Batter + Regular | 6,100 | 2,872 | 2,082 |
| Zeus + Pool Noodle | 4,655 | 4,668 | **4,281** |
| Batter + Banana | 5,701 | 2,643 | 1,955 |
| Georgia + Banana | 7,271 | 3,217 | 2,385 |
| Georgia + Regular | 7,421 | 3,419 | 2,540 |
| Batter + Frying Pan | 6,745 | 3,226 | 2,397 |

Look at the Pool Noodle's row: it's practically **flat**. It can barely miss, so
it holds its streak all ten pitches no matter who is holding it, and the streak
bonus does the rest. It's mediocre for an expert and the best bat in the game
for somebody who is flailing — exactly the job it was built for.

The streaks also quietly fixed the old balance problem. Georgia + Banana Peel
used to run away with every game; the Banana's wild accuracy now keeps breaking
the chain, so it no longer leads. If some combo still wins every game at your
house, turn down `chaosJackpot` on Georgia in `content.js`.

## Boss intro cards

Before the first pitch you get a two-and-a-half second card: the boss's faces,
the venue, their blurb, the target, and what you're walking in with. Tap to skip
it. Change `CONFIG.introSeconds` to make it longer, shorter, or set it very
small to skip it entirely.

## Pausing

The ⏸ button in the corner, or the **P** / **Esc** key. Resume, restart the
round, quit to the lineup, or mute. The world freezes completely and comes back
on the exact same pitch — though whatever you were holding gets let go, so you
start that swing's charge fresh.

## Juice knobs

In `content.js`:

- `JUICE` — screen shake amount, particle counts, the crowd on the fence
- `LANDMARKS` — where the ball lands, by distance. Keep them in `min` order.
- `ANNOUNCER` — the silly line after every swing, in five buckets
- `BAT_DEBRIS` — what flies off each bat on contact

In `sound.js`:

- `SOUND.volume` — master volume for everything
- Each noise has its own `vol` if one thing is too loud on its own

## Build status

- **Phase 1 — core loop** ✅
- **Phase 2 — bosses, characters, unlocks, saving** ✅
- **Phase 3 — sound, particles, crowd, announcer, landmarks, screen shake** ✅
- **Phase 4 — versus mode** ✅ (all four phases done)

Plus, since: a pause screen, a different field for every boss, and then:

- **Streak chain and slow motion** ✅
- **Medals and the per-field best line** ✅
- **Hats, boss intro cards and the trophy room** ✅

## Saving

Progress lives in your browser's `localStorage` under `backyardBombers.v2`,
and the sound on/off setting under `backyardBombers.sound`.
The ⚙️ button in the corner of any menu has **SOUND** and **RESET ALL PROGRESS**.
