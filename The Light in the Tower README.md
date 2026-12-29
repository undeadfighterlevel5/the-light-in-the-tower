# 🕯️ The Light in the Tower

**Tour de Games · Stop 4 · Atari 2600 (1977)**

> Hollow Hill, Ohio. Halloween night, 1986.
> The old Volkov house has been empty since 1962. Nobody pays the electric bill.
> But every night at nine, the light in the tower comes on.

Your best friend Dusty bet you his whole baseball card binder (even the Mattingly) that you wouldn't go in. The front door is chained. The basement window is not.

There's no such thing as ghosts. Probably. But there are rats, spiders, cats, and not one working staircase. Climb room by room to the tower and find out who left the light on.

---

## ▶️ How to Play

Open `The_Light_in_the_Tower.html` in any modern browser. It's a single file with no install and no internet connection needed. It works on desktop and on phones and tablets.

Sound starts after your first key press or tap (browsers require that).

---

## 🎮 Controls

| Action | Keyboard | Touch |
|---|---|---|
| Walk | ← → (or A / D) | D-pad left / right |
| Climb ladders and ropes | ↑ ↓ (or W / S) | D-pad up / down |
| Jump | Space | **JUMP** button |
| Big bed bounce | Hold Space when you land on a bed | Hold **JUMP** |
| Let go of a ladder or rope | Space | **JUMP** |
| Next story page / start room | Space | **JUMP** or tap the screen |
| Pause | P | **PAUSE** |
| Reset to title | R | **RESET** |

**Touch notes**
- The D-pad steers by the angle from its center, so a drifting thumb still steers correctly.
- Turn your phone sideways and the D-pad and JUMP button move to either side of the screen.
- The game pauses automatically if you switch apps or tabs.

**Forgiving controls**
- **Late jumps count.** If you press JUMP within about 150 ms of starting to walk, you jump from where you started instead of walking off the ledge first.
- **Grab the rope in mid-air.** Touching a rope while airborne latches you onto it.

---

## 🏚️ The House: 12 Rooms

Every room is laid out like the real room, with its own way through.

| # | Room | How you get through | In your way |
|---|---|---|---|
| 1 | The Basement | Climb the crates, jump the drain hole | Rats |
| 2 | The Boiler Room | Climb the pipes, time the steam, ride the dumbwaiter | Steam vents, a rat |
| 3 | The Kitchen | Fridge, table and counter across a rotted floor | A rat, a cat |
| 4 | The Parlor | The floor is gone. Ride the swinging chandelier | Cats |
| 5 | The Library | Bookshelves and a rolling ladder. Cobwebs slow you down | **Six spiders** |
| 6 | The Grand Staircase | What's left of it. Cracked steps crumble | A spider, a rat |
| 7 | The Bedroom | Bounce on the bedsprings to reach the top of the wardrobe | A mouse, spiders, a pit |
| 8 | The Nursery | Toy blocks, the crib, the toy chest | Mice, a spider |
| 9 | The Study | Desk, filing cabinet, then the pull-down attic ladder | A cat, spiders |
| 10 | The Attic | Step on the joists, **never** the pink insulation | Rats, spiders |
| 11 | The Tower Stairwell | Broken stair stubs, then grab the rope | Cats, spiders |
| 12 | The Tower | The reveal | Nothing. It's earned. |

### Watch out for
- **Rats** scurry back and forth. Jump them.
- **Cats** stalk you, crouch when they spot you, then pounce.
- **Spiders** drop from the ceiling and climb back up. Time it.
- **Steam** puffs right before it blasts.
- **Cracked steps** shake, then give way.
- **Pits.** Fall in and you lose a life.

---

## 🏆 Scoring

| What | Points |
|---|---|
| Gold coin (one per room, rooms 1–11) | 100 |
| Clearing a room | 50 |
| Bag of gold (tower) | 2,500 |
| Pez collection (tower) | 1,500 |
| Each life left at the end | 1,000 |

You start with **3 lives**.

---

## 📺 About the System

The **Atari 2600** (1977) had 128 bytes of RAM. Its graphics chip drew a blocky background (the "playfield") plus just five moving objects: two players, two missiles and one ball. Games reused those objects with clever timing, and when too many things shared a line, they **flickered**. Sound came from two channels, and the joystick had one button.

**How this game follows the rules:**
- A blocky 4-pixel playfield, with one playfield color and one background color per line
- One-color, 8-pixel-wide sprites for the kid and every critter
- Critters that share the same lines take turns being drawn (the 2600 flicker)
- One joystick and one button: walk, climb and jump
- Simple two-voice-style beeps and jingles

**Liberties taken (2600-plausible, not strict):**
- Rooms aren't mirrored left to right (later carts used extra chips to pull this off)
- The gold coin's color, the drum's soft glow and the thin-rail ladders are drawn finer than a real 2600 could
- More on-screen story text than most carts had room for
- Touch controls, because 1977 did not see phones coming

---

## 🧪 For Testing

Open the file in a text editor and change this line near the top:

```js
const UNLIMITED_LIVES=false; // set to true for testing
```

Set it to `true` to never run out of lives. Set it back to `false` before you share the game.

---

## 🗺️ Tour de Games

This is **Stop 4** in a personal project to build one small game for each historic system, from early arcade to the PlayStation. Each game follows that machine's real limits.

| Stop | Game | System |
|---|---|---|
| 1 | Shockput | Tennis for Two oscilloscope (1958) |
| 2 | Firefly | Magnavox Odyssey (1972) |
| 3 | Space Cadet | Fairchild Channel F (1976) |
| **4** | **The Light in the Tower** | **Atari 2600 (1977)** |
| 5 | *Coming soon* | Intellivision |

---

## ✍️ Credits

**Design, direction and playtesting:** Nathan Holland
**Coding help:** Microsoft Copilot

The story is fiction. No ghosts were harmed in the making of this game.
