# STATUS — true as of 8 October 2026, 08:15

**Live:** sw `gcd306-v470`, worker version `b5686feb-0a01-4b63-849e-443c71360808`.
Deployed and verified against the live URL.

## TODAY'S FIX — THE GPS HAYWIRE (shipped, verified live)

Ritchie, mid-tour: *"we are not even at the Kristin lava and it's already
moving to Selfoss."*

**Cause: the position fix, not the pager.** `nearestProgress` and
`AIM.nearestIdx` each ran their own GLOBAL nearest-point search over the route
geometry. Every tour drives home on the road it drove out on and OSRM returns
the SAME coordinates for both legs — **72% of SC.4's homeward geometry is
character-for-character identical to the outbound**. A real GPS fix sits
100–150 m off the drawn line, so the global nearest could just as easily be the
homeward twin of the road the bus is on, reporting the coach 777 km along.
One such fix sets the pager's target to the last block and the
one-block-per-fix guard then walks the screen there a block a second.

Measured on the live route files with a ±150 m fix:

| tour | fixes landing on the wrong leg | worst forward jump |
|---|---|---|
| SC.1 / SC.2 | 7.3% | 415.8 km |
| SC.3 / SC.4 | 5.3% | 777.1 km |
| SN.01 / SN.02 | 5.3% | 448.8 km |
| RK.1 / RK.2 | 4.4% / 4.8% | 155.0 km |
| GDC.1–4 | 1.9% | 238.4 km |

**The fix — AIM now TRACKS the bus instead of searching for it.** Acquire the
road once, then only look in a window around the last known point: forward as
far as a coach could plausibly have travelled since the previous fix
(`MAX_KMH=140`), `BACK=0.5` km behind for jitter and standing still. The window
widens in three steps before giving up. Re-acquire only when the trail is
`COLD` (60 s) or nothing in the window is within `LOST` (1.0 km) — and on
re-acquire, when two stretches of road are equally close (`TIE=0.05` km, which
on an out-and-back is ALWAYS), take the one nearest in PROGRESS to the last
cursor, never the one that comes first in the file. `AIM.reset()` on GPS off.

Verified over 8,433 simulated fixes down the full SC.4 geometry — clean, ±50 m,
±120 m, and thirty 2.5-minute blackouts: worst error **11.7 km** (was 777),
worst backward jump **under 1 km**, finishes at 777.1 of 777.2 km. A 2.5-minute
blackout re-acquires at the correct km. 30 km off-route correctly reports lost.

**`nearestProgress` is deleted.** There is now ONE position for the bus, from
`AIM.feed()`, read by the pager, the ETA chip, the travelled line and the
sightline. `AIM.feed(pos)` runs BEFORE the paging in `tick()` and `pr` comes
off that same fix.

### Also changed, and it was a no-op — recorded so nobody re-derives it

The pager loop was rewritten to walk forward from the current block and `break`
at the first block not yet reached, instead of scanning the whole list and
keeping the last match. **This changed no behaviour.** `PROG` is already made
monotonic by the `keepTheAgreeingOnes` sanitiser before the pager ever sees it,
so "last match in the list" and "walk forward until the first unreached" are
identical. It was shipped on a measurement taken against the RAW cue
`progress`, not against the sanitised `PROG` the app actually uses. It is kept
because it is a cheap second belt, but it fixed nothing.

## STANDING RULES ADDED TODAY

1. **MEASURE AGAINST WHAT THE APP ACTUALLY USES.** `PROG` is not
   `CUE[id].progress`. Any audit of paging, ordering or progress must rebuild
   `PROG` through `keepTheAgreeingOnes` and the gap interpolation first, or it
   is measuring a file the app never reads.
2. **NEVER TEST A POSITION SOLVER ON POINTS TAKEN FROM THE ROUTE ITSELF.**
   Exact geometry points hid this bug completely — 0 forward misreads across
   all twelve tours. The bug only appears with a fix 100–150 m off the line,
   which is every real fix. Jitter the test input or the test proves nothing.
3. **ONE POSITION, ONE BUS.** There must never be a second "where are we"
   search anywhere in the app. Everything reads `AIM.feed()`/`AIM.live()`.
   Two searches means two answers and the one that is wrong will be the one
   that gets used.
4. **ON AN OUT-AND-BACK, "NEAREST POINT" IS NOT A POSITION.** Both legs share
   coordinates. Any nearest-point lookup on route geometry must be bounded by
   where the bus already was, or it is a coin toss between outbound and
   homeward.

## ROLLBACK

```
cd ~/Documents/golden-circle-direct
cp index.html.bak-2026-10-08-pretracker index.html   # before the GPS tracker
cp index.html.bak-2026-10-08-pagerfix   index.html   # before both of today's edits
cd ~/Documents/Claude/iGuide-deploy && ./sync-app.sh
```

## STILL OPEN

- **The Buffer is still distance, not time.** `MAX_BUFFER=6.0` km is 4 minutes
  at 90 kph. Median measured sightline 0.85 km = 34 seconds. Route chat owns
  the maths, app chat owns the runtime.
- **The paging tolerance `+0.2` is a PERCENTAGE, not a distance** — 1.56 km of
  early firing on SC.4, 0.12 km on RK.2. Same number, ten times the effect.
  Needs to become a fixed distance. Ritchie's call, not shipped.
- **The sightline should originate from the moving dot only.** `drawSight`
  still falls back to the baked pin whenever `AIM.live()` returns null. The pin
  should decide WHEN a block fires, never WHERE the line starts.
- SC.4 blind blocks that look like they want a Location: Sólheimajökull,
  Fjaðrárgljúfur, Foss á Síðu, Hofskirkja, Breiðamerkursandur.
- 3 SC.4 pins sit far from the route point their own `progress` maps to:
  `SC.4.15.1` Eldhraun **7.42 km** off, `SC.4.7.1` 1.76 km, `SC.4.13.1` 1.62 km.
- `ORDER_FROM_PLAN` stays `false`.

---

# STATUS — true as of 8 October 2026, 04:15

**Live:** worker `7ff5f43e-2c09-4ed8-9d32-55202298565a`.
Fleet gate **PASS** | fullcheck **FAIL(0)** | 462 sightlines, none behind the bus |
`_beforecheck` OK | `_appsync` OK | `_editorsync` OK | `_trfieldcheck` OK |
all 20 translation packs validate.

---

## SC.4 — WHAT I DID TONIGHT (information only, no structure)

Two sessions were in this folder. The other one owns structure, I own the words
and the facts. Everything below is text or cue data. **I ran no rebuild of
SC.3 or SC.4** because `build-any.py` regenerates the 20-section shape and that
is what ate the back office work five times.

**Shipped and verified live:**

1. **Language pass over all 66 blocks.** Em-dashes in spoken text **0** (was
   1,046 in the document). Bold spans **355** (was 2,222), one per bullet at
   most, none in the callout, point, mic or weather lines. Short sentences,
   plain words, jokes that survive translation, because most guests are not
   native English speakers. Verified mechanically: **zero figures and zero
   names lost** across all 66 blocks, titles and cue lines byte-identical,
   bullet counts never grew.
2. **Two self-pointing sightlines dropped.** `Smiðjan Brugghús` was aiming
   0.33 km at 109 degrees behind the bus and `Kirkjubæjarklaustur` 0.19 km at
   -78. You stand inside both. `target` is now null, same as `Jökulsárlón`,
   `Eldhraun` and `Gljúfrabúi`. Done on SC.3 and SC.4.
3. **Last two em-dashes** in the `Foss á Síðu` and `Sveinn Pálsson` cue lines,
   and the other session's direction-correct wording for both carried back into
   Craft so a rebuild cannot undo it.
4. **Craft documents renamed.** `7.0 Glacial Lagoon.md` is now
   **`SC.3 Glacial Lagoon.md`**, and **`SC.4 Glacial Lagoon Winter.md`** is a
   copy of it. `build-any.py` finds both by name.

## 🟥 LIVE AND BROKEN — NOT MINE, NOT TOUCHED

**13 blocks on SC.3 and SC.4 are out of road order, live right now.** One cause:
`Foss á Síðu` is pinned at **65.0202%** while sitting second in the
`Kirkjubæjarklaustur → Fjallsárlón` leg. Everything from `Orustuhóll` (35.47%)
through `Landnám` (57.00%) is reached by the road *before* it:

    Orustuhóll 35.47 · Lómagnúpur 36.28 · Núpsstaður 37.07 · Skeiðarársandur 38.00
    Skaftafell 38.09 · Ingólfshöfði 44.92 · Vatnajökull 45.46 · Hofskirkja 45.56
    Fjallsárlón 47.85 · Breiðamerkursandur 49.36 · Jökulsárlón 49.36
    Fellsfjara 50.49 · Landnám 57.00

It was **35.4044%** before 03:21 and the move to the return pass put it after
the whole leg. Either the pin goes back to the outbound crossing or the block
moves to the return leg. **That is a pin and order decision, so it is not mine
and I left it alone.** `_fleetgate` reports it as a warning, not a failure, so
it will not stop a deploy. Somebody has to decide it.

## FIVE BLOCKS THAT CANNOT HAVE A SIGHTLINE WHERE THEY SIT

`Sólheimajökull` · `Hlíðarendi` · `Fjaðrárgljúfur` · `Foss á Síðu` ·
`The Elliðaár Falls`

I searched every point of the road inside each block's own leg. In all five the
subject is **already behind the coach when the block fires**. Worst cases:
Foss á Síðu 1.9 km at 132 degrees behind, Hlíðarendi 10.9 km at 121 behind,
Hofskirkja 19 km. `The Elliðaár Falls` has a **zero-width window** — the cues
either side of it are both on 0.7595%, so there is nowhere to put it.
**These need their position changed, not their pin.** A pin alone cannot fix any
of them.

I proposed a pin for `Fjaðrárgljúfur` earlier and it was **wrong** — the canyon
is closest to the road at 32.54% and my pin was at 33.50%, past it. The
1-degree reading came from measuring heading over 200 m right where the route
doubles back at Klaustur. Measured over 0.5, 1 and 2 km it reads 179, -143,
-143. Retracted.

## FINE, DO NOT "FIX" THESE

- `Orustuhóll` 84 degrees right at 0.35 km and `Ingólfshöfði` 85 degrees right
  at 8.74 km. Both cues say "Look right at 3 o'clock" and "at 2 o'clock".
  That is a side-window sightline and it is correct.
- `Driving into Reykjavík` sharing the BSÍ pin with `Leaving Reykjavík`. The
  route is a loop, start and end are the same coordinate, and the two are
  separated by progress. Correct.
- `Eldhraun`'s pin lies on the road at **both 31.78% and 68.25%** because you
  cross Eldhraun twice. The cue says 68.25%, the return pass, the 17:25 stop.
  Correct. A nearest-point check will keep flagging this one; it is not a fault.
- 15 blocks carry no target at all. Eight of those correctly: the Reykjavík open
  and close, `Landnám`, `Landeyjar Plains`, `Breiðamerkursandur`, and the stops
  you stand inside.

## TRANSLATIONS — PRIMED, NOT RUN

`corpus.json` rebuilt: **5,135 unique strings**, up from 3,670, because the
language pass rewrote most of SC.4 and SC.3. New chunks **27, 28 and 29** created
by `i18n-chunks.py --missing` — 603, 440 and 854 strings. Chunk files are
append-only; nothing existing was re-partitioned.

**All 20 packs still validate**, 2,706/5,135 each (52.7%). The apparent drop from
65.6% is the corpus growing, not translations being lost. I did **not** rerun
`i18n-build.py` to rewrite `i18n/tours/*.js`: the shipped packs are keyed by a
hash of the English, so a reworded line simply falls back to English on the
guest's phone. Rebuilding would gain nothing and risk a live tour.

**The remaining job is 1,897 strings across 20 languages, about 38,000 lines.**
That is a scheduled run with `_tr/BRIEF.md`, not a 4am sprint, and it wants
Ritchie to say which languages matter first.

## STILL OPEN FROM EARLIER

- `plan.json` overrides the running order on the four Golden Circle tours. Fix is
  **"Back in tour order" then Save** in the back office. Needs the PIN.
- `_mirrorcheck.py` cannot see any tour since the recode: it maps Craft documents
  to the old numbers. `_baseline/` and `_targetsrc/` still hold `cues-7.0.js` and
  friends under the old names.
- `_craftmirror.py`, `_renumthreads.py`, `_resplit.py`, `_splitdiff.py` and
  `build-route.py` still reference `7.0 Glacial Lagoon`, which no longer exists.
- `SC.4` and its Craft document still disagree on structure. Craft does not know
  about the merged legs, the leg times, Diamond Beach or Smiðjan inside the Vík
  stop. **Any `build-any.py` run on SC.3 or SC.4 will undo all of it.**
- `👑 Konungsvegurinn` is live in the Golden Circle scripts and absent from their
  Craft documents. A rebuild there deletes it.

## 🟥 OPEN RIGHT NOW — TWO WRITERS ON 7.0 / 7.01

At **00:17 on 8 Oct** `script-7.01.js`, `cues-7.01.js`, `route-7.01.js` and the `7.01`
entry in `tours.js` were **re-created by something other than this session** — this
session had moved them to `_to_delete/2026-10-08-tour7.01-duplicate/` at 00:10. So
another chat (or a scheduled task) is building tomorrow's run as a SEPARATE tour `7.01`
while this session put the same stops into `7.0` itself.

**Both are now live and they disagree.** `7.01` ships as `ready:true` with
**0 blocks**, which means it shows in the guest picker as an empty tour. Nothing
was deleted a second time — fighting a concurrent writer over one source of truth
is how files get shredded. **Ritchie picks which approach wins.**

- Keep `7.0` (this session): the stops are real places the Glacial Lagoon drives
  past every single day, so they belong in the tour, and which ones get *used* on
  a given day is what the back office tick-boxes are for. Then `7.01` and its three
  files come out of `tours.js`.
- Keep `7.01`: then the three blocks added to `7.0` should be pulled back out, and
  `7.01` needs 65 blocks and 65 cues written into it before the 07:30 pick-up.

---

## ✅ THIS SESSION — THREE STOPS 7.0 NEVER HAD

Tomorrow's sheet had three stops with no block anywhere in `7.0`. All three now exist,
are coded, are in the register, and are live in all three apps.

| block | code | id | progress | pin |
|---|---|---|---|---|
| 🥐 Faxi Bakery | `SUÐ-BAKERY-FAXI` | `7.0.4.1` | 18.7381 | 63.54321, −19.66774 |
| Eldhraun (moved) | `SUÐ-LAVA-ELDHRAUN` | `7.0.15.1` | 68.2511 | 63.72351, −18.23246 |
| 🍺 Smiðjan Brugghús | `SUÐ-BREWERY-SMIÐJAN` | `7.0.17.1` | 75.7534 | 63.41877, −19.00530 |

**Both new codes are in the `ruled` family, not `generated`.** They were put in
`generated` first and `_mkcodes.py` overwrote them on the very next run with its own
nearest-town guesses (`SUÐ-PLACE-FAXI`, `SUÐ-VIK-SMIÐJAN`). `generated` is scratch.
A code you chose goes in `ruled` or it does not survive the next build.

**Faxi Bakery is at 63.5429, −19.6677 on Route 1** — nothing in the system had ever
heard of it, so it was located from OSM: Suðurlandsvegur, Rangárþing eystra, 900 m
from **Þorvaldseyri** and 7.5 km west of Skógafoss, which is exactly what the 09:30–09:50
slot before a 10:00 Skógafoss needs. The block is built on Þorvaldseyri — the farm's own
history page (1886 Þorvaldur Bjarnarson, 1906 Ólafur Pálsson for 9,000 kr, 1918 house,
1928 11 kW hydro, 1989 borehole at 116 °C, barley every year since 1960, ash 16–17 April
2010) plus Iceland Review 24 Apr 2011 on the memorial house and Bændablaðið 15 Dec 2022
for the national grain figures (3,450 ha · 9,500 t · 3.1 t/ha).

**Smiðjan Brugghús** opened **March 2018** at Sunnubraut 15 — two independent sources
agreeing (the brewery's own About page and *veitingageirinn.is*, 25 Jan 2018: 55 seats,
10 taps, and the building was the village's old **kaupfélag smithies**, which is where
the name comes from).

### The drive leg had to be split, and Rútshellir had to move
Faxi Bakery sits at **18.74%** and Rútshellir's cue was firing at **18.78%** — from the
bakery's own car park, 7.5 km before the cave. A stop section cannot live inside a drive
leg, so `🚌 Hvolsvöllur → Skógafoss` became **`🚌 Hvolsvöllur → Faxi Bakery`** (6 blocks)
+ **`📍 Faxi Bakery`** + **`🚌 Faxi Bakery → Skógafoss`** (Rútshellir alone), and
Rútshellir's pin moved forward to **19.2183 / 63.5278, −19.60178** — 1.55 km out, 4° off
the nose. Better block, and the only way the order stays monotonic.

### Eldhraun was firing six hours early
It sat at **29.64%** on the OUTBOUND Skógafoss → Klaustur leg; the stop is at **17:25**
on the way home. It is now a stop section on the return at **68.2511%**, which also fills
the 25-point hole in the `Fellsfjara → Vík` leg (its three blocks all fired inside the
first 2 km of a 190 km run). Rewritten for standing still rather than driving past:
"Admire it through the window" → "Photograph it all you like. Do not walk on it", plus a
fifteen-minute housekeeping line. **The pin is on Route 1 in Eldhraun, not on Ritchie's
actual layby** — nothing in the system records which pull-off he uses. Drag it in the
back office.

### The cue array must not be re-sorted
Re-keying cues by title and then sorting the array into block order surfaced
`Ingólfshöfði` (45.55 → 44.92) as a brand-new step-back and failed the gate. That
disagreement is old and real — the script order says Ingólfshöfði is last, the road says
it comes before Skaftafell — but it is an editorial reorder and not this job. **Only the
inserted cues move.** Same lesson as 26 Sep.

### 13 backups were being served publicly from outside /app/
`sync-app.sh`'s rsync excludes only guard `/app/`. Everything else under
`iGuide-UPLOAD-THIS/` goes to Cloudflare as-is, so **seven copies of Guide Mode's own
source** (`guide/index.html.bak-*`, 1–2 Oct) plus four site pages and two stylesheets
were live at guessable URLs — the same family as the 92 files found on 21 Sep, just one
directory up. All 13 moved to `iGuide-UPLOAD-THIS/_to_delete/2026-10-08-served-baks/`,
and **`iGuide-UPLOAD-THIS/.assetsignore`** now excludes `*.bak`, `*.bak-*`, `*.pre-*`,
`*.orig`, `_to_delete/**` and `_repro-tmp.html` from every future deploy. Verified 404.

### Still open
- `plan.json` overrides the running order on the four Golden Circle tours. Fix is
  **"Back in tour order" → Save** in the back office. Needs the PIN, so it is Ritchie's.
- `7.0.9.10 Ingólfshöfði` — the road reaches it before the block in front of it.
  Pre-existing, editorial.
- `_mkcodes.py` and `_shellcheck.py` cannot run through the Cowork device bridge:
  both call `os.remove`, and the bridge forbids unlink. Run them through Desktop
  Commander instead, or wrap `os.remove` in a try/except.

## 🔁 THIS SESSION — CRAFT AND THE BUS ARE ONE DOCUMENT AGAIN

**They had split, in both directions, and nothing was watching.** Craft was last touched
1 Oct 05:14. The shipped scripts were last written 2 Oct 06:50 — by tools editing the
GENERATED js and never telling Craft. The tell: live `1.0` carried a block with id
`1.0.2.900`, and `build-any.py` can only ever emit `X.Y.Z`.

| | Craft | bus | |
|---|---|---|---|
| 1.0 | 83 | 75 | 10 blocks never shipped, 2 shipped with no Craft source |
| 2.0 / 3.0 | 83 | 74 | same ten, plus How Gullfoss Was Made |
| 4.0 | 68 | 75 | **eight live blocks a rebuild would have deleted** |
| 7.0 / 12.0 / 13.0 | 61 / 42 / 42 | same | 26 / 18 / 21 cues differed — the clock bearings |

**Which side was right: the bus.** `_condense.js` carries Ritchie's own instruction in its
header — *"finish the consolidating that drive section theres too many blocks"* — twelve
Þingvellir geology blocks merged into seven, facts folded into the survivors, absorbed blocks
archived to `_to_delete/`. `_adoptblock.js` made Ölfusá Intro a native block of 1.0.
`_match40.js` gave 4.0 the geology set. The aim tools wrote ~65 clock bearings. All of it
newer than Craft, none of it in Craft.

So the job was **bus → Craft**, not the other way, and `_backport.py` did it with a round-trip
proof: rewrite Craft, rebuild with `build-any.py`, demand a zero diff against the live script.
**22 of 22 tours now mirror.**

### Two traps this walked into, both now gates

1. **The gate compared content but not ORDER.** Membership and wording matched while the
   running order did not — and block ids are positional, so the rebuild would have handed
   every cue to the wrong block. Caught by diffing the rebuilt ids against the live ids.
   `verify()` now compares the full ordered `(id, title)` sequence, not just a title→fields map.
2. **`build-any.py` does not write the stop number into the js.** It emits `id/title/sub/cue`
   only; `no` exists solely to resolve the 🧵 Threads index. The first pass compared `no` on
   both sides, found it absent on both, called that agreement — and stripped `> ### 1.34` off
   every heading it rewrote. **144 dead Threads rows.** Rolled back, and the number is now
   carried through from the existing Craft heading and checked separately by `numbers_ok()`.
   **Write this down: a field missing from BOTH sides of a diff is not agreement.**

### The guard

`_finalsweep.sh` rebuilds every script from Craft as its first action — which is exactly what
would have thrown all of the above away. It now runs `_mirrorcheck.py` **first** and refuses
to rebuild while Craft and the shipped scripts disagree, because that is a decision about
which side wins and not one a script should make on its own.

Its two dead paths are also fixed: `~/Documents/iGuide-deploy/_blocklib.py` and
`~/Documents/iGuide-Iceland-Site/app/` were the symlinks deleted on 26 Sep, so **blocklib had
not run in the sweep at all and the live-vs-local hash compare globbed a path that does not
exist and printed a fake MISMATCH every single time.** Real paths are under
`~/Documents/Claude/`. The sweep now reports 22 files OK, 0 mismatches.

### Also

- `🌊 Ölfusá Intro` lost its made-up `1.0.2.900` and took its true id `1.0.3.11`; the five
  blocks after it shifted down one and their cues moved with them, re-keyed **through the
  title**, never by arithmetic — `_recueid.py`.
- 208 codes, every block coded, no orphans. leakcheck 7 → 4.

---

## PREVIOUS STATUS — 1 October 2026

**Live right now:** service worker `gcd306-v357`, worker version `8591b3ec-da56-46a7-a2c9-a7a1b9fd2803`.
Fleet gate **PASS** · fullcheck **FAIL(0)** · threadcheck **0** · photocheck **0** ·
blocklib **0 malformed** · shellcheck **ok** · 218 codes, every block coded, no orphans.

---

## 🎧 THIS SESSION — THE MUSIC LEG IS THREE BLOCKS, AND ACT III IS BACK

`🎧 Iceland Through the Years — Music Leg` was one 28-bullet slab. It is now three:

| block | sub | bullets |
|---|---|---|
| `🎧 Iceland Through the Years: Act I` | Borrowed Clothes | marker + 13 tracks |
| `🎧 Iceland Through the Years: Act II` | Finding the Voice | marker + 13 tracks |
| `🎧 Iceland Through the Years: Act III` | Iceland Everywhere | marker + 17 tracks |

On 1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 10.0 and 11.0. Codes `Music01` / `Music02` / `Music03`.

**This was not a split. It was a split plus a rescue.** Craft only ever held Acts I and II —
tracks **27–43 existed nowhere in the system**, not in Craft, not in any live script, not in
any cue. They survived in exactly one place: `_RECOVER-splitblocks-20260925/`. Seventeen
tracks were one `rm -rf` away from being gone. They are back in Craft now, which is the only
copy that counts.

### Five things that were wrong and are now right

1. **10.0 / 11.0 run a longer cut.** They carry an extra track — `03 · Ísland farsælda frón`,
   Karlakór Reykjavíkur — which pushes every later number up by one. The hook still said
   *"Forty-three tracks"* on both. It is **forty-four** on Snæfellsnes, forty-three everywhere
   else, and the hook now says so per tour.
2. **Act II's hook said "these fourteen tracks."** There are **thirteen** (14–26). Fixed.
3. **Act III's mic said "not one of them is borrowed."** Track 29, *Enginn veit*, is **I Will
   off the White Album** with Icelandic words — and Act I's own concept bullet counts it among
   the five secret covers. The mic now says one of them is still wearing somebody else's
   clothes, which is the truth and a better line anyway.
4. **Track 29 had no `[Secret-cover thread]` marker.** The other four covers all carry it.
   Added, so the thread is whole.
5. **Track 43's closer described the wrong opening track.** It said the playlist *"opens with
   a Danish schlager wearing an Icelandic coat"* — that was true when track 01 was Elsa
   Sigfúss. Track 01 is now **Raquel Rastenni**: a 1949 **Swedish** Brita Borg song in a
   **Danish** coat. Corrected to match.

**Population check, because it ships to humans:** the Act III hook's *"fewer than 400,000
people"* holds. Hagstofa Íslands puts Iceland at **394,324 on 1 January 2026**.

### Cues

Block ids are positional, so turning one block into three pushed every later block in that
one drive section up by two. `_recue3.py` re-keys by id — never by position — and splits the
single music cue into three, interpolated into the gap so the acts fire in order exactly
where the one block used to. Where there was no gap (4.0 baseline, 5.0, 6.0, and the 10.0/11.0
baselines) the three sit on the same mark: equal is not backwards, so the gate is happy.
`_targetsrc` was re-keyed but **not** repaired — it is stale, sparse, has duplicate ids and no
`secs`, and nothing ships it. Left as found, said out loud.

### ⚠️ Two things to know

**Another session was writing to this tree while this ran.** Scripts rebuilt at 05:19:25 and
`_codes.json` written at 05:20:38 — neither by me. It added `Music01/02/03` to `ruled` (the old
single entry had lived in `thread`) and deployed `gcd306-v354` carrying these blocks before
this session's own deploy bumped it to v355. **That wrong family had a visible cost:** the
back office groups by family, so the three Acts rendered under *"Goes anywhere"* with the
geology rulings instead of under *Threads · goes on any tour*, and the Threads group dropped
to two rows. Moved back to `thread` and re-ordered Act I / II / III / Rícharður's Mix /
Icelandic Horses — `gcd306-v356`. **Thread blocks belong in `thread`. A code in the wrong
family is not cosmetic; it moves the row.**

And once they were in the right box they still sorted by luck: the row sort reads a number off
the end of the code after splitting on `-`, which is NaN for `Music01`, and NaN compares equal,
so the browser left the rows in whatever order the library emitted them. The threads group now
sorts on the code string with numeric collation — `Music01 < Music02 < Music03 < Music04 <
Nature01` — so Act I, II and III sit above Rícharður's Mix. Every other group keeps the
trailing-number rule, which is the order the bus meets them. No damage, same direction of travel — but if two
chats are on this, say the word and one of us stops.

**`_photocheck.py` was reporting 20 phantom dead keys.** Its block regex only knew the compact
`{id:"…", title:"…"}` build shape, so a pretty-printed script made **every** photo key look
dead while the deploy's own checker said all 53 resolved. It now reads both shapes. 20 → 0.

---

## PREVIOUS STATUS — 1 October 2026, 01:45

**Live right now:** worker version `40d43633-74a2-45a0-9a90-d26f15aa0199`.
Fleet gate **PASS** · `_nobackwards.js` **381 sightlines, none behind the bus** ·
**0 progress inversions**.

---

## ✅ THIS SESSION — ÞINGVELLIR, THE ROUTE, AND THE MAP FURNITURE

**Þingvellir sightlines were all pointing at the NEXT block's subject.** Almannagjá aimed at
Skjaldbreiður 25 km away while the guests stood in the gorge. All 14 blocks × 4 tours
re-pointed at their own subject, every coordinate from OpenStreetMap — `_thingsight.js`.

**The bus parks at P1 HAKIÐ, not P1.** `way/763346294` (ref=P1) is the car asphalt;
coaches use **P1 Hakið, `64.25538, -21.13163`** (`relation/9628615`). All 56 Þingvellir stop
blocks anchored there. **Write this down: "P1" at Þingvellir is ambiguous and the obvious
OSM hit is the wrong one.**

**The drawn route now actually drives in.** The old spur speared across the grass to the car
park. It now follows the real **Hakið** road (`way/692638054` + `way/1320968820`) in and back
out — `_hakidroute.js`. Coach bays 0 m off the line on 1.0–4.0.

**The travelled line had vanished at Þingvellir.** A saved back-office override put
`1.0.1.3` Elliðaárdalur at **96.12%** — the back office matched its pin to the HOMEWARD pass
of the loop. The app's no-backwards clamp then dragged every later block to 96%, so the blue
line was drawn back in Reykjavík. `_reprog.js` now walks the route FORWARDS in tour order,
which cannot pick the wrong pass.

**One unreachable block found by the same fix:** `x.0.6.2` Tungufljót sat before Gullfoss, so
the pager skipped past it — `_scriptorder.js` pushes any such block just past the one in
front of it.

**Guest app map furniture (all in `index.html`):**
- The here-marker is a **bus badge**, heading shown as a notch on its own rim. The old gold
  triangle marker (`HEREDIR`, `dirIcon`, `.hereptr`) is deleted.
- **ONE sightline.** The casing line and the swell overlay are gone; the pulse is painted
  into the single stroke by an SVG gradient (`#sgrad`) whose stops slide bus → target,
  3.6 s, 2 s when closing. Dashes no longer march.
- Sightline ends in the **arrow only** — the ring and its halo are deleted.
- The name pill sits **flat right of the arrow**, 14 px clear, same row.
- `.slbl` collapsed to a dark circle because a divIcon's box is 0×0 — fixed with
  `position:absolute; display:inline-block; width:max-content`.

**Chip row and dot row are built once per tour/leg and only restyled.** Rebuilding them on
every render tore the chips out from under the finger mid-tap, so stops looked dead on a
moving bus.

---

## 🔴 DEPLOY REFUSED — FIVE BLOCKS NEED A RULING FROM RITCHIE

`sync-app.sh` stops at the back-office gate: **five blocks have no code**, and `_mkcodes.py`
files all five under *"NEED A RULING: thread, or place awaiting a coordinate?"* — which is the
one thing a tool is not allowed to decide, because it settles whether a block can own a
sightline at all.

```
💧 The Elliðaár Falls      Reykjavík → Þingvellir        was HOF-RVK-03 on 24 Sep
🪨 Lóndrangar              Arnarstapi → Djúpalónssandur  was VES-ARN-03 on 24 Sep
🗼 Malarrif                Arnarstapi → Djúpalónssandur  never had a code
Breiðamerkursandur        Fjallsárlón → Jökulsárlón     was SUD-JOK-04 on 24 Sep
Jökulsárlón               Jökulsárlón                   was SUD-JOK-03 on 24 Sep
```

**Not caused by this session.** The register backup taken immediately before
`_mkcodes.py --full` holds **0 of the 5**, and that run was a **no-op** — nothing added,
removed or changed. The old codes are also in the retired `REGION-TOWN-NN` scheme while the
register now generates `SUÐ-TYPE-NAME`, so they cannot simply be pasted back.

Everything else is green, including the new `🛖 Búðirnar` block and its code
`SUÐ-PARLIAMENT-BÚÐIRNAR`.

---

## 🛖 BÚÐIRNAR — THE TRADE MARKET, IN CRAFT AND BUILT, NOT LIVE

Ritchie asked whether any Þingvellir block covered the trade market. **None did** — the whole
commercial side of the Alþingi was one clause in ⚖️ Alþingi. It now has a block of its own in
the **Þingvellir stop group**, straight after ⚖️ Alþingi: `1.0.2.4`, `2.0.2.4`, `3.0.2.4`,
`4.0.8.5`. Nine bullets, nine say-lines, sourced to **Þingvellir National Park**
(*"Miðstöð þjóðlífs"*, quoted verbatim) and **Vísindavefur Háskóla Íslands** (Gunnar Karlsson
on the Grágás date rule and the worked Thursdays; Gísli Gunnarsson on vaðmál as the unit of
price). Full account and the list of what it deliberately refuses to claim are in
`HANDOVER.md`.

---

## ⚠️ FOUND WHILE DOING IT — FOR WHOEVER OWNS EACH ONE

- **`~/Documents/iGuide-deploy` has been deleted.** It worked at 07:46 on 26 Sep. The real
  deploy path is now **`~/Documents/Claude/iGuide-deploy`**.
- **4.0's 🏔️ Langjökull is out of step with its own id** — id says section 7, cue progress
  belongs elsewhere on the road. Harmless while the cue file keeps its historical order;
  **re-sort 4.0's cues by id and the gate hard-fails with PROGRESS STEPS BACK**. Moving it is
  a route call. **Route chat.**
- **Code collision:** `🌊 Ölfusá` and `🌊 Ölfusá Intro` both derive **`SUÐ-SEF-ÖLFUSÁ`**.
  194 codes, 193 distinct. `🌊 Ölfusá Intro` also still has no cue on 4.0. **Back office.**
- **`_mkcodes.py` had been archived** by the tool sweep although `BLOCK-CODES.md` names it as
  the register's rebuild command. Restored to the repo.
- **`_types.json` went 191 → 182 entries at 23:51 on 30 Sep**, mid-session, from another
  chat. Third concurrent-write incident in five days. **Craft is the source; edit Craft.**

---

---

## 🟢 PINS AND SIGHTLINES — ZERO CUES FIGHT THE ROAD — 30 Sep

Ritchie's rule: *"pins and sightlines correct, and before the topic block location."*
Nothing measured the second half of that until today.

```
_aimaudit.js      497 blocks   273 agree · 0 disagree        (was 5 disagreeing)
_beforecheck.js   381 blocks   338 ahead · 36 beam · 2 held
_trfieldcheck.js  every prose field a block carries is reachable by the app
```

**Five cues were lying to guests, and one was not even meant for them.** `b.cue` renders
straight onto the guest's phone, and 12.0 and 13.0 both carried *"Bus content once the last
houses drop away behind us"* — an internal delivery note, on two tours. It also claimed the
town was behind. It is ahead on both: 2 o'clock on 12.0, 11 o'clock on 13.0.

| tour | block | was | now |
|---|---|---|---|
| 5.0 | ⛰️ Pétursey | "Look back" · **179° astern, 10.94 km** | "Look straight ahead" · **3° off the nose** |
| 11.0 | 🕳️ Rauðfeldargjá | "left at 8 o'clock" · 110° astern | "Look straight ahead" · **2° off the nose** |
| 12.0 | 🏘️ Keflavík | a stage direction | "Look right at 2 o'clock — Keflavík." |
| 13.0 | 🏘️ Keflavík | the same, and backwards | "Look left at 11 o'clock — Keflavík." |
| 4.0 | 🏗️ Selfoss | "Behind us now" | "Look right at 1 o'clock — Selfoss." |

Selfoss is the one that explains the whole class: 4.0 is the **anticlockwise** tour. The
wording was written for the clockwise ones, where the town really is behind you, and nobody
re-read it when the loop turned around.

**Eighty translation edits, none of them written by hand.** The packs are keyed by FNV-1a of
the English, so a one-word cue change orphans it in twenty languages at once. Pétursey's new
line is one 7.0 already used for the same mountain; the rest were built by swapping the
Icelandic place name inside each language's own reviewed translation — which works *because*
Icelandic names stay Icelandic. **RULE #43.**

**And 13.0's pin moved rather than its clock rounded.** Keflavík sat at 10 o'clock; the aim
audit forgives an hour, so calling it 11 would have gone green. Instead the pin moved to where
the road genuinely bears 11 o'clock. **RULE #42** — change the thing that makes the sentence
true, not the thing that makes the check quiet.

### 🔴 STILL WRONG, RECORDED, NOT GUESSED — see `_PINLEDGER.md`

**Six sightlines point at the wrong thing entirely**, and nothing had ever checked, because
nothing compared the target's *name* to the block's subject. 🌋 Snæfellsjökull aims at
**Lóndrangar**. ⚡ Svartsengi's "tall white steam towers" aim at **Fagradalsfjall**, which has
none. 🏭 Straumsvík's "low silver sheds" aim at **Hafnarfjörður**.

Each needs a coordinate from an Icelandic, academic or official source, and **nothing has been
invented** — a coordinate made up to turn a check green is worse than the fault it hides. The
Catalogue of Icelandic Volcanoes publishes Snæfellsjökull's page but no coordinate; the
Smithsonian GVP is behind a bot check, which was not bypassed. Held in the gate, reason on the
line.

**✈️ DC-3 on 7.0** needs an editorial call, not a coordinate: its window closes at 20.91% and
🧊 Sólheimajökull sits at 21.27%, so moving the pin would make the script run backwards along
the road. The wreck really does come first. Moving the *block* is Ritchie's decision.

---

## 🟢 THE THREE APPS — SEAMLESS, AND NOW GATED THAT WAY — 30 Sep

```
guest  /app/     index.html   ← the catalogue, the plan, the map
guide  /guide/   Ritchie's mic app, reads the guest's own scripts + cues + plan
editor /editor/  backoffice.html + codes.json + targets.json
```

Every check below is in `sync-app.sh`, so these cannot drift again without a refused deploy:

| gate | asks | now |
|---|---|---|
| `_guidesync.py --check` | does Guide Mode show the same tours as the guest? | **13/13 ✅** |
| `_guidesync.py --check` | does `guide/sw.js` precache every ready tour? | **11/11 ✅** |
| `_appsync.js --strict` | same blocks, same order, in both apps? | **all 11 tours ✅** |
| `_guideswtest.js` | does Guide Mode still answer with the network switched off? | **parachute opens ✅** |
| `_editorsync.js --strict` | does the library match the scripts, and do all four title-keyed references resolve? | **198 blocks · 198 codes · 0 orphans ✅** |

**Shipped today, and this was the big one: Guide Mode had NO service worker.** A reload in the dead
patch past Laugarvatn = white screen, forty guests, one microphone. The code said otherwise; only a
comment said it, and the comment was wrong (`/app/`'s worker has scope `/app/` and never saw a
single one of `/guide/`'s fetches). `guide/sw.js` now does network-first with cache-as-parachute:
newest build when there's signal, every byte from the cupboard when there isn't. **RULE #39.**

**And fixing it nearly cost him the lot.** The guest worker's cleanup said *delete every cache that
is not mine*, which would have wiped Guide Mode's offline data on every single deploy. Now scoped to
its own prefix, derived from `VERSION` so a rename cannot re-arm it. **Verified live: the app worker
activated on a new version, binned its own v222/v223 shells, and `gmsw-v1-box` survived intact.**

**Verified live, in a real browser, not inferred:** both workers activated · 26 files precached ·
`/app/route-1.0.js` (never precached) fetched from `/guide/` and found in the box afterwards, which
is the interception that was impossible yesterday · `loadLiveTour('1.0')` returns 58 blocks in 6
sections with **a cue on all 58**, matching the guest app and the plan's 6 removals exactly.

**Still true and still unsolved:** the editor and Guide Mode are English-only. The 20 language packs
serve the guest app. Nobody has asked for a Polish back office, so this is noted, not a fault.

---

## 🟡 FACT-CHECK — THE SYSTEM EXISTS NOW. 11 CLAIMS OF 1,533 DONE. — 29 Sep

```
612 blocks · 202 make a checkable claim · 1,533 distinct claims
  107 risk-3   an absolute a guest can check on a phone mid-sentence
  948 risk-2   a figure or a date
  478 risk-1   an attribution with no figure
CHECKED 11   ·  OK 8  ·  FIXED 1  ·  UNVERIFIED 2
```

**"Fact-check 612 blocks" was a wish, not a task** — no way to know what was done or what was
left. `_factscan.py` turns it into a countable list; `_factledger.json` records every claim
checked with **both sources named**, so it is resumable and nothing gets checked twice.

**Verified correct** against the Catalogue of Icelandic Volcanoes (IMO + Institute of Earth
Sciences UI + Civil Protection) and Veðurstofa: Hekla's **1104 eruption — ~2 km³ of tephra over
55,000 km², VEI 5 — matches the official table exactly.** So do "20+ eruptions since the Vikings"
(officially 23), "last erupted February 2000", and the ~80-minute warning. Þingvallavatn's
**largest / 84 km² / 114 m / ~100 m a.s.l.** all confirmed by Þingvellir National Park.

**FIXED:** Hekla was given as a hard **1,491 m**. Both official sources say **1490**, and the
Catalogue notes the summit **fluctuates through the eruptive cycle** — so 1,491 claimed a metre of
precision the authority disclaims. Now **"about 1,490 m"**.

**⚠️ AND THAT ONE-WORD FIX BROKE TWENTY LANGUAGES.** The packs are keyed by FNV-1a of the English,
so it orphaned those translations in all twenty at once (100.0% → 99.9%). `_factrekey.py` re-keys
**and corrects the numeral inside each translation in that language's own format**. Back to
**100.0%**, verified live. **Any English script edit is two jobs, always.**

**UNVERIFIED and recorded as such** — not quietly dropped: Þingvallavatn's catchment (1,300 km²)
and mean depth (34 m) are internally consistent but not yet sourced to Tier 1.

**Rate check, honestly:** 1,533 claims at two independent sources each is a many-session job. The
107 risk-3 claims are the ones worth doing first.

---

## 🟡 PICTURES — 35%, NOT 2%. I HAD THIS WRONG AND SAID SO THREE TIMES. — 29 Sep

```
REAL      166 / 479 drive blocks carry a picture   (35%)
WAS SAID  9 / 479                                  (2%)  — the check was broken
_photocheck.py   0 problems · 53 keys · 0 duplicates · 0 orphans
```

`_stresstest.py` looked for `img` / `image` / `photo` keys — **no block has ever had one** — then
fell through to matching the text `btgt`, a block-target *label*. **It was counting text fields
and calling them photographs.** It now reads `STOPPHOTOS` off the live app, the same map the
guest's browser uses.

**And the real gap is finally visible, which is the whole point of fixing a metric:**

| tour | pictures | | tour | pictures |
|---|---|---|---|---|
| 1.0 | 24 / 47 | | 7.0 | 22 / 52 |
| 2.0 | 24 / 46 | | 10.0 | **7 / 54** |
| 3.0 | 24 / 47 | | 11.0 | **4 / 48** |
| 4.0 | 23 / 46 | | 12.0 | **0 / 35** |
| 5.0 / 6.0 | 19 / 34 | | 13.0 | **0 / 36** |

**Snæfellsnes and Reykjanes are the gap, not the fleet.** 12.0 and 13.0 have **no pictures at
all**. Every image on disk is already keyed to something (`0 orphans`), so this needs new
photographs — it is not a wiring job.

**Fixed while in there:** the key `"laugarvatnshellar"` pointed at nothing, because **the block is
titled "The Cave People"** and `photoKey()` works off the title — `laugarvatnshellir.webp` had been
on disk unused. Now keyed correctly, **4 more blocks show a picture.** And `fridheimar`,
`reynisfjara`, `hlidarendi`, `kerid` were each **defined twice**; now once.

**⚠️ Gotcha worth keeping:** `_photocheck.py`'s regex needs the colon hard against the closing
quote. Pad a key — `"the cave people"    :` — and the app still works while the checker goes
blind to it. I did exactly that for ten minutes.

---

## 🟢 THE CHECKERS NOW TELL THE TRUTH — 68 FLAGS DOWN TO 11 REAL — 29 Sep

```
STRESS TEST   0 FAIL · 112 WARN · 322 noted     (was 147 WARN)
  WRONGLOC    6      (was 41)   — and all 6 are real
AIM AUDIT     5 WRONG SIDE      (was 19)   ·  266 agrees · 21 walking · 37 positional
```

**Nothing was silenced. Two checkers were asking questions the situation has no answer to.**

- **On foot there is no road.** 15 of the aim audit's 19 flags were `stop` blocks. The guest is
  standing in Almannagjá turning on the spot; `head` is the direction the *coach* was travelling.
  Left/right is meaningless, and every walking stop with a direction in its cue was being marked
  wrong for disagreeing with a heading that does not apply to it.
- **At 50 metres everything is every side.** Víkurkirkja fires at **0.05 km**. "Left 10 o'clock"
  and "right 1 o'clock" are both true within a few seconds as the coach turns in.
- **WRONGLOC 41 → 6.** "The Other Eight Springs" really are at Geysir, Gullfoss really is on the
  Hvítá, Víkurkirkja really is in Vík. 17 co-locations are now declared correct **with the reason
  written on the line**, so the next person can disagree with the judgement instead of guessing it.
- **NEW: GONE PAST** — a target you have already driven by, which the old check could not see.
  It immediately caught two non-bugs, and both are worth knowing: **Pétursey** is 11 km behind
  and its cue says *"Look back"* — that is a guide doing their job; **Eldborg** is 36 km behind
  but is a `stop` block, and **a stop has no heading, so it has no "behind" either.**

**⚠️ Editorial question that geometry cannot answer — 🌋 Eldborg on 10.0.** The route passes
within **2.66 km of it at 24.98%**; the block fires at **35.68%**, by which point it is 36 km
back. Is it right to talk about a crater you passed twenty minutes ago? **Your call, not the
checker's.**

---

## 🟡 MAP PINS — 8 BLOCKS FIXED, 4 LEFT AND EACH ONE HAS A REASON — 29 Sep

```
STRESS TEST   0 FAIL · 147 WARN · 322 noted     (was 155 WARN)
WRONGLOC      41                                (was 49)
AIM AUDIT     20 WRONG SIDE — all pre-existing, none of the changed cues
```

**Fixed, all from our own data (Tier 2 — no web lookups):** ⚖️ **Kjalarnesþing** on 1.0/2.0/3.0
was aimed at a crag on top of Esja; tour 4.0 already had `Leiðvöllur (Kjalarnesþing)`.
💧 **Öxarárfoss** on 2.0/3.0/4.0 was aimed at Peningagjá. 🛡️ **Hjörleifshöfði** on 5.0/6.0 was
aimed at Vík í Mýrdal **0.1 km away** while its own cue says *"Due east, twelve kilometres out"* —
the fix reads 87.1°, 12.5 km. **The prose was the proof.**

**Left alone, deliberately — `_fixaim.py` prints all four with the reason every run:**

| block | aimed at | why not fixed |
|---|---|---|
| ⚡ Svartsengi (12.0) | Fagradalsfjall | cue says *"2 o'clock"* and **2 o'clock matches the wrong pin.** Steam towers are Svartsengi, not a bare mountain — so the pin AND one word of mic copy have to change together. **Your call.** |
| 🌋 Snæfellsjökull (10.0) | Hellissandur | needs a verified summit coordinate; no tour has one |
| 🏡 Keldur (5.0/6.0/7.0) | Ægissíðufoss | Keldur is ~11 km inland up road 264; no tour has it |
| 💙 Brúará (4.0) | Kerið | cue is *"Crossing Brúará"*, so the pin must be **this route's** crossing point. 1.0's Brúará point is 29.7 km away — a long river |

**Most of the remaining 41 WRONGLOC are not bugs.** "The Other Eight Springs" really is at
Geysir, Gullfoss really is on the Hvítá, Víkurkirkja really is in Vík. The check has no way to
tell a deliberate co-location from a mistake, so it flags both — worth teaching it an allowlist
the way `_trnameaudit.py` has one, or the next real one will hide among forty that are fine.

**⚠️ `_stresstest.py` reads the LIVE site, not disk.** A local cue fix looks like nothing changed
until you deploy.

---

## 🟢 TRANSLATIONS — 20 / 20 AT A NUMBER THAT IS NOW ACTUALLY TRUE — 29 Sep

```
TRUE COVERAGE  3,665 / 3,665  ·  100.0%  ·  worst-case 100.0%  ·  20 languages
PACK ENTRIES   3,903 × 20     ·  verified live off iguideiceland.is, counted in node
NAME AUDIT     0 entries fleet-wide where an Icelandic name did not survive
               ar da de es fi fr he hi is it ja ko nl no pl pt ru sv tr zh
```

**Two things changed today after the packs already said "100%".**

**1. The 100% was measured with a blind eye.** `_trcoverage.py` reads a hand-written list of
script fields and had never opened the **`threads`** structure — so **597 strings were never
looked at**, and true coverage was **86.0%**. Found only because the name audit shared the
blind spot and called Turkish clean while it was saying "Althing'in". **A harvester that
cannot see a gap will always report 100%.** `_trcoverage.py` now walks the whole object.
Of the 597: **239** are say[0]/say[1], the Icelandic phrase and its pronunciation, which must
never be translated; **346** are thread item labels, already language-neutral; **11** are tour
product names; **4** were real, and are now done in all twenty.

**2. An Icelandic name is Icelandic in every language — including English.**
**105 corrections** across the packs (雷克雅未克, 레이캬비크, Reiquiavique, Рейкьявик, רייקיאוויק,
レイキャビク all gone) and **10 in the English scripts** (Althing → **Alþingi**, Thór → **Þór**).
Changing English is the dangerous half: the packs are keyed by **FNV-1a of the English**, so
one character orphans every translation of that string in all twenty — silently.
`_trsourcename.py` rewrites and **re-keys in the same run.**

The last **203 strings** — long drive-block prose, ⚠️ safety warnings, 🎬 on-screen credits —
hand-written into every pack this session. **4,060 translations, 0 refused.** Written directly,
not machine-translated, so the Icelandic place names, the emoji, the `**bold**` and the clock
bearings all survive the trip. Not a guest on any bus, in any language, now hears English
fall-through.

**Kit — one name per job, no second opinions:**

| run this | for |
|---|---|
| `_trcoverage.py` | **the scoreboard.** Walks the whole object. `--missing <lang>`, `--dump` |
| `_trnameaudit.py` | Icelandic names, all twenty packs, retrospectively |
| `_trnamefix.py` | applies name corrections, with a rollback copy |
| `_trsourcename.py` | fixes the **English** scripts **and re-keys the packs in the same run** |
| `_trexport_lang.py` | what **one** language still owes |
| `_trapply.py --write` | the guard: refuses empties, unbalanced `**`, dropped Icelandic names, changed emoji, untranslated English |

`_trcoverage.py` **was** the tool reporting a false 100%; it has been rewritten in place to walk
everything, and there is deliberately **no second coverage script** — the old body and the
short-lived `_trcoverage.py` are both in `_to_delete/trcoverage-superseded-20260929/`. Two
scoreboards means one of them is lying and you will read whichever you opened first.

**⚠️ ONE OPEN QUESTION, needs a word from Ritchie:** the **11 tour titles** — *Golden Circle
Direct*, *South Coast*, *Snæfellsnes North* and the rest — are English in all twenty packs.
Product names usually stay as they are sold, so they are **reported but not scored**.
`_trcoverage.py` prints them every run so they cannot quietly become a decision nobody made.

**⚠️ Deploy gotcha, learned the hard way:** a `sync-app.sh` fired seconds after a pack is
written will ship the **stale** file and still report success — LOCAL read 3,900 for da/sv/no
while LIVE served 3,697. Always `sleep 3 && sync-app.sh && sleep 6+ && curl && node`, and
**count LIVE, never assume it.**

**✅ Closed:** the Russian Cyrillic-name inconsistency that was open earlier today is fixed —
and so is the same problem in six other languages that nobody had looked for. See the name
audit line above.

---

## 🟢 CAP MODEL AND PACING — BOTH FIXED AND SHIPPED — 28 Sep, 21:40

```
STRESS TEST — 0 FAIL · 109 WARN · 332 noted
GATE: PASS   ·   aim audit: 368 sightlines, none behind the bus
live verified: 36 files identical, 0 differ
guest app ✅   guide mode ✅   back office ✅
```

### The cap model — `is_big()` replaces `BIG.search()`

The old test looked for landscape words **anywhere inside a name**, and Icelandic builds
names by stacking elements, so it got both directions wrong at once:

| it said | reality |
|---|---|
| Mosfells**kirkja** is the horizon → 60 km cap | it is a **church** |
| Mosfells**bær** is the horizon → 60 km cap | it is a **town** |
| Hvalfjörður **Tunnel** is the horizon | it is a **tunnel** |
| Hamra**hlíð** is not → 1.6 km town cap | a hillside you see for twenty minutes |
| Sax**hóll**, Hjörleifs**höfði**, Voga**stapi**, **Kirkju**fell, Þorbjörn → 1.6 km | crater cone, tuff mountain, cliff plateau, 463 m mountain, 243 m mountain |

`is_big()` reads the **end** of the name, where Icelandic puts the thing itself
(Úlfars|**fell**, Mosfells|**heiði**, Hamra|**hlíð**), and vetoes anything ending in a
man-made or inhabited word — kirkja, bær, hús, viti, virkjun, flugvöllur, farm, church,
tunnel. Checked against all 160 Locations in the fleet by hand.

**482 blocks now aimed, up from 472 — ten got their sightline back. 83 honestly blind,
down from 93.** And the 1.6 km leash that pinned six blocks on 1.0 to one spot is gone.

### Pacing — the gap is TIME, and the spread goes FORWARD

`GAP_KM` was a flat 180 metres. At 90 kph that is **seven seconds**, and a block takes
thirty to forty-five to say — so the first de-stack turned 135 blocks firing *simultaneously*
into 135 firing *seven seconds apart*, which is the same problem wearing a hat. The gap is
now each block's **own spoken length at the speed this stretch is actually driven**.

And the spread runs **forward from the first block**, not backward from the last. Holding the
last block still cannot work: the first block in a pile-up is usually the one that *cannot*
move — on 1.0 it is Tómas Tómasson looking at the Ölgerðin brewery, a building already at its
1.56 km limit — and stepping the others back past it puts blocks that come *later* in the
script *earlier* on the road.

```
STACKED   176 → 57      CROWDED   185 → 39
```

### Four builds refused themselves before reaching live

Worth writing down, because the guards earned their keep tonight:

1. `PROGRESS STEPS BACK` ×2 — the de-stack inverting blocks. Fleet gate.
2. `BEHIND the bus` ×2 — pins pushed past their own Location. Deploy aim audit, which found
   **Kermóafoss at +136°** because my forward limit checked only the headline Location and
   not the `targets` list. Every line a block draws has to be checked, not just the first.

**Live was never broken once.** Every refusal happened before upload.

### What is left, and none of it is a bug

- **57 stacked, 39 crowded** — blocks sharing ground because the road genuinely runs out
  before the words do. Down from 361 combined to 96.
- **9 of 479 drive blocks have a picture.** Biggest hole in the product. Scripts' lane.
- **11 long sightlines** (Hekla 59.9 km, Vatnajökull 57.2 km) — all under the horizon cap,
  all pointed at things genuinely on the skyline.
- **332 noted** — 122 blocks with nothing to point at (history, concepts, people) and 210
  say-lines teaching the Icelandic for something said in English. Both correct.

---


---

## 🟠 FULL STRESS TEST — EVERYTHING, NOT JUST GEOMETRY — 28 Sep, 17:40

`_stresstest.py` now checks eleven groups, not four: the words themselves, the cue
numbers, pacing, pictures, the routes and all three apps. Output is now three tiers so
the report is actually readable — **FAIL** (wrong on the bus), **WARN** (look at it), and
**NOTED** (true, almost always fine; counted, listed with `--noloc` / `--sayorphan`).

```
STRESS TEST — 1 FAIL · 205 WARN · 343 noted
guest app ✅   guide mode ✅   back office ✅
Selfoss: 1.0/2.0/3.0 all 2.41 km out · 4.0 2.36 km out ✅
```

### The one FAIL

`10.0 Djúpalónssandur → Ólafsvík` — **3.6 minutes of material on a 2.8 minute leg.** Six
blocks (Saxhóll, Hellissandur, Ingjaldshóll, Columbus, Björn the Rich, The Tern Capital)
crammed into 0.62% of the route. Four of them are 150 m apart. This is a content-pacing
call, not a geometry bug: either the leg loses a block or two of them merge.

### The big finding: 176 blocks fire at the same instant as the one before

Across the fleet, **176 pairs of drive blocks share an identical pin** — and **97 of those
pairs both carry a Location**, so two sightlines get drawn from one point at one moment.
A further 21 are "crowded": the block needs 40 seconds and the next one starts in 10.

This is **not new breakage**. `_leadpin.py` has a spacing pass (`GAP = 0.18` km, line 668)
that buys every block its own stretch of road. Two things defeat it:

1. It only considers cues with **both a pin and a Location**. Blind blocks are neither
   spaced nor counted, so they collide freely and shove nothing aside.
2. Its FINAL SWEEP deliberately **re-collapses** anything the backward shove pushed behind
   its neighbour — "order beats spacing", on the grounds that a dot jumping backwards is
   worse than two blocks sharing ground. That is a reasonable call; it is just being made
   176 times.

**FIXED, SHIPPED, 20:56.** New **DE-STACK PASS**, last thing `_leadpin.py` does, on the
numbers that actually ship. It spreads a pile-up backwards only — that direction is free,
because moving a pin back puts the Location further *in front*, never behind, so it cannot
break the "is it ahead" guarantee and cannot fire late. Stops are left alone: thirteen
blocks in one car park at Þingvellir *should* share a pin.

**176 → 144 stacked pairs.** Gate PASS, deploy check clean, live verified (36 files
identical, 0 differ).

It took three attempts, and the two failures are worth keeping:

1. Moving each block independently let one **overtake** the block behind it — the fleet gate
   caught it instantly: `PROGRESS STEPS BACK`, five tours, ten blocks. The deploy refused
   itself and live was never touched.
2. Moving a pin back makes the sightline **longer**, and the first version pushed Langjökull
   to 60.1 km and Hekla to 60.0 — over the horizon cap. The stress test caught it as TOOFAR.
   The cap applies in both directions.

The rule now written into the code: *a stacked pair is a nuisance; a dot that jumps
backwards is a bug — never trade the second for the first.*

### Why the other 144 will not move — and it is the CAP model, not the spacing

Tracing the six blocks on 1.0 that still share 10.59 km (Hamrahlíð, Esja, Kjalarnesþing,
Mosfellsbær, Mosfellsdalur, Mosfellskirkja) with four kilometres of empty road behind them,
the blocker is the visibility cap, and it has two real defects:

1. **`CITY_CAP` is 1.6 km and applies to mountains.** Inside 12 km of BSÍ every Location
   that is not matched by the `BIG` pattern gets a 1.6 km cap — including **Hamrahlíð** and
   **Kjalarnesþing**. A 1.6 km leash on a hill you can see for twenty minutes is wrong, and
   it is what pins those blocks to one spot.
2. **`BIG` matches `fell` inside words that are not mountains.** `Mosfellskirkja` is a
   **church**, `Mosfellsbær` is a **town**, `Mosfellsdalur` is a **valley** — all three match
   and are handed the 60 km horizon cap. The pattern needs a word boundary, or an explicit
   exclusion list.

Fixing the cap model changes sightline lengths on all eleven tours, so it is written down
here rather than shipped quietly at nine in the evening. It is the next real job.

### Three checks that were wrong, and what they taught

- **"Twenty corrupted blocks"** — Hvítá, Keflavík, Árnason, the Höfðabrekka emoji, all
  showing as `�`. **Every one was perfect on the server.** `subprocess.run(text=True)`
  decodes a pipe chunk by chunk using the locale, so a two- or four-byte character landing
  on a chunk boundary comes back as a replacement character. `s+=d` in node does the same
  at the other end. Every live file was then checked byte by byte: **all 33 are clean
  UTF-8.** Rule now in all four tools: **bytes in, decode once, name the encoding.**
- **"271 stacked blocks"** — most were **stop** sections, where the bus is parked and
  thirteen Þingvellir blocks correctly share one pin. Only moving blocks can crowd.
- **"260 say-lines never spoken"** — Icelandic inflects (*Hnappadalur* appears as
  *Hnappadal*), and a say-line often teaches the Icelandic for something said in English:
  *hákarl* for fermented shark, *bleikja* for char. Stem-matched now, and demoted to NOTED.

### What is fine

Nine long sightlines (Hekla 59.9 km, Vatnajökull 57.2 km) — all under the 60 km horizon
cap and all pointed at things genuinely on the skyline. 122 blocks with no Location:
history, concepts, people, thread blocks. Nothing out of the window to point at, and
inventing something would be worse.

### Pictures: 9 of 479

Only nine drive blocks in the whole fleet carry an image. That is the largest single gap
left in the product and it belongs to the Scripts chat.

---


One page. What is live, what is blocked, what is held. If this file and your memory
disagree, this file was fetched off the live server and your memory was not.

---

## 🟢 STRESS TEST: 0 FAIL, ALL 11 TOURS — 28 Sep, 16:45

New tool, `~/Documents/Claude/_stresstest.py`. It reads **nothing off this Mac** — every
byte comes off www.iguideiceland.is, because what is on disk is not what the bus plays.
Read-only; it cannot write, deploy or delete. Run it after every deploy:

```
python3 ~/Documents/Claude/_stresstest.py        # all eleven
python3 ~/Documents/Claude/_stresstest.py 4.0    # one
```

It walks every block on every tour and asks: does it have a cue, does the cue have a pin
and a Location, is the Location **ahead of the bus**, can you actually see it from there,
do the direction words agree with the road, are there orphan cues or duplicate ids, and
does the editor's plan still point at blocks that exist.

**First run: 10 FAIL. Now: 0 FAIL.** What the ten were, and what each one really was:

| what it said | what it was |
|---|---|
| 🎧 Rícharður's Mix aiming at Ingólfsfjall, pin 10.8 km past it — 1.0/2.0/3.0 | **A playlist is not a place.** Every other 🎧 block in the fleet already had no Location. Three cues were the odd ones out, and the solver kept failing to place them because there is nowhere honest to put them. Fixed by `_nomusicline.py`. |
| ✈️ DC-3 Wreck firing 24.5 km past it — 5.0 | Block filed on the leg **after** the glacier stop. The wreck is on Sólheimasandur, which the bus crosses on the way **to** Sólheimajökull. Moved. |
| 🌋 Eldborg firing 12.9 km past it — 11.0 | Halfway down its leg instead of at the top of it. Moved. |
| 🏔️ Langjökull firing 30.9 km past it — 4.0 | Filed on Geysir → Þingvellir; it comes onto the skyline on the run up to **Gullfoss**. Moved. |
| 🌊 Ölfusá Intro — no cue at all, 4.0 | The block existed and said "look right at 1–2 o'clock" with no pin and no line. Given the same Location its own main block already uses, one Buffer earlier. That is what an intro block is **for**. |
| 🚪 Dýrhólaey "says right, road says left" — 5.0/6.0 | **The test was wrong, not the script.** Dýrhólaey is 16° off the nose: straight ahead through the windscreen. The checker's "ahead" cone was 10°. It is 25° now. |
| 💧 Gullfoss (2.0), 💧 Apavatn (1.0) "in the plan, not in the script" | **Both were sitting right there.** The stress test had caught the server mid-upload. It now re-reads once before accusing anyone. |

### The real bug underneath four of them

`_leadpin.py`'s final sweep asked *"is the Location within 100° of the nose"* — a question
about **direction**. It never asked the other one: **has the bus already driven past it?**
Those are not the same. Twenty-four kilometres beyond the DC-3 on a road that bends south,
the wreck is still roughly off the nose, so the bearing test waved it through while every
passenger had had their back to it for a quarter of an hour.

New **PASSED SWEEP** in `_leadpin.py`. If the closest the bus ever gets is behind the pin,
the block is late: pull the pin **earlier**, never delete the line, and never behind the
block in front of it. If the running order will not allow the move, say so out loud in the
report rather than silently binning the sightline.

Three things that cost a full solve each, written down so they are not rediscovered:

1. **The routes are loops.** They leave BSÍ and come back to BSÍ. Ask "where does the bus
   come nearest to Perlan" **globally** and the answer is kilometre zero, so a block firing
   at kilometre 230 looks 229 km late when the bus is pulling up beside it. That reading
   condemned Öskjuhlíð, Perlan, Hafnarfjörður, Straumsvík and the word "Reykjavík" on five
   tours. Compare a **30 km window** ahead against 30 km behind, never the whole route.
2. **`_baseline/` is the solver's input, not `_targetsrc/`.** Strip a Location from
   `_targetsrc/` only and `_leadpin.py` re-attaches it from `_baseline/` (line 229) — the
   shipped cue comes out carrying the Location it was just told to drop.
3. **Moving a block in the script is only half a move.** The solver walks the **cue array**
   in file order and advances its leg counter as it meets each stop. Move a block and leave
   its cue where it was, and the block goes straight back. `_recueorder.py` sorts every
   `_baseline/` cue list into its script's order — it also cleaned up three pre-existing
   order mismatches on 6.0, 10.0 and 12.0 that the gate had been grumbling about for days.

### Still open, and it is one block

`4.0.8.11 Þingvallavatn` — fires 13.2 km after the closest approach on Þingvellir →
Reykjavík. It cannot move without the dot running backwards. It is a **lake you drive
along**, so this is arguably right: "that, on your left, is Þingvallavatn." Left alone on
purpose, not missed.

### Reordering: proven, end to end

Editor Save → `plan.json` carries the **running order** → guest app and Guide Mode both
follow it. Tested with a real block swap on 1.0, confirmed in `plan.json` and through the
app's own `applyOrder`, then put back exactly as found: the six removals
(Úlfarsfell, Hamrahlíð, Vífilsfell, Þvottalaugarnar, Öskjuhlíð, Perlan) and `added: []`.

---

## 🟢 THE ORPHAN-CUE BLOCK WAS CLEARED — 26 Sep, 00:31 (history)

`_fleetgate.py` said **FAIL, 127 orphan cues, all 11 tours** for most of the night. It now
says:

```
GATE: PASS — no orphan cues, no duplicate ids, no backward progress
tour   blocks   cues   aimed  noline  stops  problems
1.0   64  64 · 2.0  64  64 · 3.0  64  64 · 4.0  64  63 · 5.0  45  45 · 6.0  45  45
7.0   61  61 · 10.0 60  60 · 11.0 60  60 · 12.0 42  42 · 13.0 42  42        all "-"
```

### What was actually wrong, and it was not a person

`build-any.py` line 167 builds every id as `%s.%d.%d`. There is no code path in it that
can emit a `-2`. `_finalsweep.sh` line 9 rebuilds every script from its Craft document
before it runs a single check. **The 24 Sep split was cut into the generated scripts and
never into Craft**, so the first sweep of the evening deleted all 124 child blocks in
silence and left their 127 cues pointing at nothing.

### What was done about it

`_resplit.py` put the splits into **Craft**, which is the only place they survive a build.
Every block it wrote was then rebuilt with `build-any.py` and compared field by field
against the copy it was rendered from — title, sub, cue, hook, point, mic, weather,
bullets, `btgt` photo markers and say-lines. **232 restored blocks, 0 field differences.**

```
90 famil(ies) restored   93 child blocks    3 whole blocks re-inserted
fleet blocks  549 -> 660     say-lines  2,845 -> 2,893
```

Two things that make a script-to-markdown render lossless, and both bite silently:

- **`{@photo}` markers.** `build-any.py`'s TGT regex is anchored at the end of a bullet,
  so it swallows only the LAST marker into `btgt` and leaves earlier ones in the text. A
  bullet round-trips as `text + " {@" + btgt[i] + "}"`. Get it wrong and photos just stop.
- **Say-line stress marks.** `[**ET**-li-thow-...]` loses its `**` on the way into the
  script, so the script cannot give them back. Every say-line in every Craft document was
  harvested first and matched on the plain pronunciation, so **all but 4 came back marked**
  — the 4 are `goði / goðar`, which no document carries with marks.

### Held back on purpose, and it is the interesting one

**The 🎧 music leg was NOT re-split, on any of the eight tours that have it.** The split
copy cut it into three Acts; Craft has since been rewritten into one 28-bullet block and
Craft's version is **newer** — it says *"Five of the biggest singalongs"* where the split
copy still says *"Four"*. Restoring the split would have reverted a real edit, so
`_resplit.py` classifies it as a conflict, leaves Craft alone, and drops the 16 cues that
belonged to Acts II and III. **If those Acts are wanted back as separate blocks, they have
to be cut in Craft from the newer text, not restored from the old.**

### Two checker bugs found on the way through

- **`_threadcheck.py` `norm()`** stripped emoji (category `So`) but not `U+FE0F VARIATION
  SELECTOR-16` (`Mn`) or `U+200D ZWJ` (`Cf`). That left an invisible character glued to the
  front of every heading, which made its substring test depend on which string was longer:
  a compound heading passed, a short one failed. Splitting the blocks produced **24
  mismatches that were never wrong.** Fixed in place; 24 -> 6.
- **This tool's own block-extent** ran from a heading to the next heading, and the
  `+ # 🧵 Threads` index is not a heading it knew about — so on 1.0 to 4.0 the last block
  swallowed the whole Threads index and the render replaced it. Caught by `_threadcheck.py`
  saying **NO THREADS INDEX (62 stops)**, rolled back from backups, fixed, re-run. That
  check earned its keep tonight.

The 6 real mismatches were three index rows per tour on 10.0 and 11.0 citing
`Ingjaldshóll` while pointing at the `🏘️ Hellissandur` block. Two of them are about the
Winnipeg short story, which is in the Hellissandur block, so they were relabelled; the
third is about the 1903 concrete church, so it was re-pointed at `10.44` / `11.54
Ingjaldshóll`. **total mismatches: 0.**

### Two numbers that got better without being touched

| | before | after |
|---|---|---|
| `_photocheck.py` problems | 14 | **1** |
| register ghost codes | 68 | **4** |

Both for the same reason: the ghosts and the dead photo keys belonged to the split blocks.
Give each Location its own block again and the keys resolve. **This is the answer to
Ritchie's question about Reykholt and Friðheimar** — those two register rows were never
fossils of a merge, they were the split blocks, and they are real blocks again:
`🏘️ Reykholt` and `🍅 Friðheimar`, one Location each, exactly as the standing rule says.

The one photo key still dead is `laugarvatnshellar`, because that block is now
`🕳️ The Cave People`. One line in `index.html`, which the app chat holds.

**DEPLOYED** as `gcd306-v208` on 26 Sep at 07:46, on Ritchie's instruction. Backups: Craft `.bak-resplit-2026-09-26-002535` (and `-002507` for
1.0), scripts and all three cue sets the same stamp, Threads rows
`.bak-threadrows-2026-09-26-0035`.

---

## 📝 IN CRAFT AND BUILT, NOT DEPLOYED — 25 Sep, late

Three jobs landed in the **Craft documents** tonight, which means they survive the build
instead of being eaten by it. All three are in the local scripts and **none is live.**

| what | where | proof |
|---|---|---|
| `🏞️ Elliðaárdalur` — two blocks became one | 9 docs: 1.0 2.0 3.0 4.0 5.0 6.0 7.0 10.0 11.0 | 10 bullets, 10 say-lines, one block per tour, register down to one row |
| `🎧 Music Leg` ×2 → real names | 8 docs: 1.0 2.0 3.0 4.0 5.0 6.0 10.0 11.0 | `🎧 Iceland Through the Years — Music Leg` · `🎧 Rícharður's Mix — The Road Home` |
| `🌍 Almannagjá` rewrite | 4 docs: 1.0 2.0 3.0 4.0 | Hreppar microplate, Hrafnagjá, 30–40 m — the old claims all gone |

`_craftmirror.py` rebuilds each touched tour with `build-any.py` afterwards and compares
title, sub, hook, point, mic, bullets and say field by field. All nine round-trip clean,
so **the document and the script say the same thing** — which is the whole point, and is
exactly what the split blocks never had.

**Two things for Ritchie to rule on** (flagged, not guessed):

- **"Years" or "Ages"?** The register already rules the playlist as
  `🎧 Iceland Through the Ages`, in three Acts (`Music01/02/03`, `thread` family — your
  ruling). The block heading says **Years**. One of the two is drift and it is not mine
  to pick.
- **Skötufoss, one name, two pronunciations on the same tour.** `💧 The Elliðaár Falls`
  says `[SKUR-too-foss]`; the old 🌋 block said `[SKUR-tu-foss]`. The merge kept
  `SKUR-tu-foss` because that is the block being merged and no source settles the vowel.

**Fixed on the way through, with receipts:** the 🌋 block called **Skötufoss** the
drowning pool. It is not — Reykjavíkurborg's own deiliskipulag greinargerð for the valley
lists *"Skötufoss. Drekkjarhylur og skessukatlar í fyrrum árfarvegi"* as separate
features, and `💧 The Elliðaár Falls` already had it right two blocks later. The merged
bullet and its say-line now both say **Drekkjarhylur, beside Skötufoss.**

**~~Five photos rendering on nothing~~ — FIXED an hour later, by accident.** This said
`🍅 Reykholt & Friðheimar`, `🎵 Grímsnes & Kerið`, `🛁 Laugarvatn & Apavatn`,
`🛡️ Markarfljót & Hlíðarendi` and `🌊 Reynisfjara & Reynisdrangar` all had no photo,
because the key was the compound title while the image was filed under one half of it.
Restoring the split blocks gave each Location its own title, and the keys resolved
themselves: `_photocheck.py` went **14 problems → 1**. The survivor is
`laugarvatnshellar`, whose block is now `🕳️ The Cave People` — one line in `index.html`,
which the app chat holds.

---

## ✅ LIVE AND VERIFIED

✅ **DEPLOYED 26 Sep 07:46 as `gcd306-v208`.** Live and the Mac agree: every `script-*.js` and
`cues-*.js` fetched back off the edge with a cache-buster matches byte for byte, **0
mismatches**. Live 1.0 is 64 blocks with **no `-2` ids left**; 4.0 is 65.

⚠️ **It nearly went out stale.** At 07:21 another session overwrote every generated script with
the old pre-split copy while Craft still held the restored blocks. `sync-app.sh` reported
"identical: 36, differs: 0" and was telling the truth about itself — deploy folder and live
agreed, and both were a version behind the source. Caught by fetching 1.0 off the edge and
counting `-2` ids, then rebuilt from Craft with `_recue.py`. **Craft is the source. Editing the
generated scripts is writing in sand, and this is the second time in eight hours.**

| | |
|---|---|
| service worker | `gcd306-v208` — **this session's work is LIVE**, 0 hash mismatches, fetched back off the edge |
| `index.html` | byte-identical Mac ↔ live (`3ed18f1f…`) |
| `/app/plan.json` · `blocks.json` · `aim.json` · `/editor/targets.json` | all 200 |
| sightlines | drawn from the live bus position; clock face and left/right from the live bearing; baked pin as the fallback |
| Rule — never behind the bus | 0 violations, all 11 tours, both directions |

**Known wrong and already flagged:** the Buffer is still distance-capped at 6 km —
4 minutes at 90 kph — when it should be time. Median sightline on the Golden Circle is
0.85 km, about 34 seconds of talking. Route owns the rewrite; the app will take the new
numbers when they land. Nobody should tune those constants alone.

---

## 🧹 BASE CAMP — DONE TONIGHT

```
root files        1,144  ->  316
backup files        838  ->  126        720 archived, 80.2 MB
_*.py / _*.js       162  ->   44        118 archived, one-off patchers
```

Both archives sit in `_to_delete/` with their own `MANIFEST.md`.

**Nothing was archived on a hunch.** The tool sweep kept anything named in the deploy
chain or in this file, plus — computed transitively, not assumed — anything referenced
by name from a file being kept. That is how `_applyplan.py`, `_durations.js`,
`_addsight.py`, `_fixpins.py` and `_autosight.py` survived: they are helpers a gate
calls. Every one of the 118 was checked against the deploy chain and against all 44
keepers before it moved.

**Verified after the sweep:** `_nobackwards.js`, `_fullcheck.py` and `_shellcheck.py`
all still exit 0. `_fleetgate.py` exits 1 on the orphan cues above and `_photocheck.py`
exits 1 on the ten photo problems — both were failing before the sweep, for reasons
that have nothing to do with it. All nine files the deploy chain calls are present.

Moved to `_to_delete/bak-archive-2026-09-25/` with a `MANIFEST.md` saying what each
backup was a copy of and when it was taken. **Nothing was deleted.** The two newest
backups of every file stayed behind — the newest is what you roll back to, the one
behind it is what you roll back to when the newest turns out to be the problem.

Left alone deliberately:

- **18 backups whose original no longer exists** (`cues-9.0.js.*`, `cues-14.0.js.*`).
  They are the only surviving copy, so they stay.
- **`_baseline/` and `_targetsrc/`** — the solver's frozen working copies. They contain
  files called `cues-*.js` that look exactly like the live ones and have been published
  to the live site once already by a deploy that could not tell the difference.
- **The 143 `_*.py` tools.** Most are one-offs that will never run again, but working
  out which is a judgement call and those are Ritchie's. Inventory below.

### `HANDOVER.md` — not what I thought, so not touched

It is 337 KB, and the plan was to archive anything older than 30 days. **There is
nothing older than 30 days** — 12 entries, all recent. The size is one entry:

```
251 KB   ## 2026-09-24 — Pins and sightlines rebuilt around a MOVING BUS
 14 KB   ## 2026-09-25 gcd306-v171 — THE BREWER IS A PERSON NOW
 13 KB   ## 2026-09-25 gcd306-v132 — THE FIVE AUDIT ITEMS
```

One entry is **74% of the file**. Splitting by date was the wrong tool and it has been
archived. Shortening that entry means editing someone else's write-up, which is not a
tidy-up, so it is left for its author.

---

## 🛠 TOOLS — WHAT EARNS ITS KEEP

**Gates, run by `sync-app.sh` before any deploy:**
`_nobackwards.js` · `_fullcheck.py` · `_shellcheck.py` · `_fleetgate.py`

**Checks worth running by hand:**
`_rule12.py` (pin before the Location, sightline in front of the bus) ·
`_photocheck.py` (dead `STOPPHOTOS` keys — if the number goes UP, someone landed on you) ·
`_clockcheck.py` (cue text vs geometry) · `_ordercheck.py` · `_leakcheck.py` ·
`_dupecheck.py` · `_blockaudit.py` · `_simadapt.js` (drive a tour both ways in a sim) ·
`_finalsweep.sh`

**Build:** `_leadpin.py` (solver — re-projects `secs` as its last act, do not remove
that) · `_shipsecs.py` · `_onecopy.py` · `_aimdata.js`

**Broken, refusing to run on purpose:** `_pinsafe.py` and `_mockdata.py` both stop with
*"112 split blocks exist and this tool's id pattern cannot see them"*. Correct behaviour
— they would edit around them silently. Two tools out of service until the pattern is
widened. **Note:** if tonight's merge removes the split blocks, these may simply start
working again.

---

## 📌 HELD, NOT SHIPPED

- **Five `STOPPHOTOS` keys** need re-applying. They were fixed and verified at zero
  problems this morning; a later `index.html` deploy from another chat carried an older
  copy of the map and five went dead again. Not reverting on top of anyone — whoever is
  holding `index.html` says when, then it is re-applied against their version as the base.
- **The reorder pass in `applyPlan`.** The per-tour running order is already sitting in
  `/app/plan.json` as `tours[].blocks` — 11 tours, 60 titles on 1.0 — and `applyPlan`
  reads `removed` and throws the order away. Built to the simulator, held.
- **Vocabulary rename.** `lead`, `MIN_LEAD`, `MAX_LEAD`, `target` are dead words but
  they are live identifiers in `index.html` and in the cue schema. Renaming `target`
  touches every tool in the repo, so it is a team change, not a solo one.

---

## Files being held

`index.html` and `sync-app.sh` — the app chat. Say so before you write them.

---

## 📏 STANDING RULE — ONE LOCATION, ONE BLOCK

**Ritchie, 25 September:** *"everything location topic should have its own script block."*

A block that carries two Locations cannot obey the other rules. It gets one pin, so
one of its Locations is always pinned in the wrong place. It gets one sightline, so
the other Location never gets pointed at. And it gets one photo key, so a picture
bought and credited for one of them renders on neither.

✅ **DONE, 26 Sep 00:31 — and done in Craft, so it stays done.** The list below is the
compound titles as they stood; **90 of those families are now split, one Location per
block**, and the fleet went from 549 blocks to 660. The 24 Sep split had been cut into
the generated scripts only, which is why it kept disappearing — `build-any.py` cannot
emit a `-N` id and `_finalsweep.sh` rebuilds from Craft before it checks anything. Root
cause and proof at the top of this file.

**The exceptions, so nobody "fixes" them twice:**

- **🎧 Iceland Through the Years** — held back on all eight tours it appears on. Craft's
  one-block version is NEWER than the three-Act split ("Five of the biggest singalongs",
  not "Four"), and a music leg is not a Location anyway. To get the Acts back, cut them
  in Craft from the newer text.
- **🫧 Öskjuhlíð & Perlan** — split; the index rows that cited the compound title were
  relabelled to the parent, so a thread about Perlan still lands on Öskjuhlíð. Worth a
  proper row of its own.
- **🍅 Reykholt & Friðheimar** — split into `🏘️ Reykholt` and `🍅 Friðheimar`. Both now
  carry the same subtitle, *Tomatoes in the Arctic*, which reads odd on the second one.
  Cosmetic, Ritchie's call.

**One thing that is NOT that job:** the `🏞️ Elliðaárdalur` merge of 25 Sep. That was
*two blocks about one Location* collapsing into one — which is this rule being obeyed,
not broken. The rule is one block per Location; it has never said one block per two.

| title | kind | on tours |
|---|---|---|
| `Lómagnúpur & Núpsstaður` | drive | 7.0 |
| `Skaftafell & Vatnajökull` | drive | 7.0 |
| `⚖️ Lögberg & the Alþingi` | stop | 1.0, 2.0, 3.0, 4.0 |
| `⚡ Tungufoss & Álafoss` | drive | 10.0, 11.0 |
| `⛓️ Festarfjall & Ísólfsskáli` | drive | 12.0, 13.0 |
| `⛪ Hellissandur, Ingjaldshóll & the Columbus Story` | drive | 10.0, 11.0 |
| `⛪ Þingvallabær & Skáldareitur` | stop | 1.0, 2.0, 3.0, 4.0 |
| `⛰️ Stapafell & Rauðfeldargjá` | drive | 10.0, 11.0 |
| `⛰️ Úlfarsfell & Hamrahlíð` | drive | 1.0, 2.0, 3.0, 4.0, 10.0, 11.0 |
| `⛳ Staðarhverfi & Húsatóftir` | drive | 12.0, 13.0 |
| `🌊 Reynisfjara & Reynisdrangar` | stop | 5.0, 6.0, 7.0 |
| `🍅 Reykholt & Friðheimar` | drive | 1.0, 2.0, 3.0, 4.0 |
| `🎵 Grímsnes & Kerið` | drive | 1.0, 2.0, 3.0, 4.0 |
| `🏭 Straumsvík & Kapelluhraun` | drive | 12.0, 13.0 |
| `🐟 Þingvallavatn & Silfra` | stop | 1.0, 2.0, 3.0, 4.0 |
| `🐧 Eldey & The Great Auk` | stop | 12.0, 13.0 |
| `💚 Grænavatn & Augun` | drive | 12.0, 13.0 |
| `💧 Helgufoss & Helgusel` | drive | 1.0, 2.0, 3.0, 4.0 |
| `💧 Hvítá & Gullfoss` | stop | 1.0, 2.0, 3.0, 4.0 |
| `💧 Seljalandsfoss & Gljúfrabúi` | stop | 5.0, 6.0, 7.0 |
| `💧 Öxarárfoss, Drekkingarhylur & Peningagjá` | stop | 1.0, 2.0, 3.0, 4.0 |
| `💪 Djúpalónssandur & Dritvík` | stop | 10.0, 11.0 |
| `🔥 Hítardalur & Ljósufjöll` | drive | 10.0, 11.0 |
| `🕳️ Dunknahellir & The French Schooners` | stop | 12.0, 13.0 |
| `🕳️ Malarrif & Vatnshellir` | drive | 10.0, 11.0 |
| `🛁 Laugarvatn & Apavatn` | drive | 1.0, 2.0, 3.0, 4.0 |
| `🛡️ Markarfljót & Hlíðarendi` | drive | 5.0, 6.0, 7.0 |
| `🛣️ Vatnsskarð & Sveifluháls` | drive | 12.0, 13.0 |
| `🫧 Öskjuhlíð & Perlan` | drive | 1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 10.0, 11.0, 12.0, 13.0 |

Three Locations in one block, worst first:

- `💧 Öxarárfoss, Drekkingarhylur & Peningagjá` — 1.0, 2.0, 3.0, 4.0
- `⛪ Hellissandur, Ingjaldshóll & the Column` — 10.0, 11.0

`🫧 Öskjuhlíð & Perlan` is on all eleven tours.

**Splitting them is the Scripts chat's job** — block structure is theirs. The app chat
keeps the list because the photo map is keyed on titles and has now broken three times
in one day for exactly this reason: split in the morning, merged at night, and the keys
chase whatever the titles were the last time someone looked. `_photorekey.py` re-derives
them from the live scripts, so run that after any split or merge rather than hand-editing.

