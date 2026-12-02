<div align="center">

<img src="banner.svg" alt="Glowtide Cove" width="100%">

![Status](https://img.shields.io/badge/status-in%20development-7ef9ff?style=for-the-badge&labelColor=0b1030)
![Log](https://img.shields.io/badge/log-29%20Nov%20%E2%80%93%203%20Dec%202026-c9a7ff?style=for-the-badge&labelColor=0b1030)
![Roblox](https://img.shields.io/badge/made%20in-Roblox%20Studio-ffd27e?style=for-the-badge&labelColor=0b1030)
![Luau](https://img.shields.io/badge/code-Luau-1fb5b0?style=for-the-badge&labelColor=0b1030)

*How it's being made: what we built, what broke, and how we fixed it.*

</div>

> [!IMPORTANT]
> **The game's code is not public.** This is only a dev log. No scripts, no game files, nothing that helps cheaters.

---

## Contents

| Building the world | Gameplay | Testing and safety |
|---|---|---|
| [1. The starting point](#1-the-starting-point) | [5. Making fishing feel good](#5-making-fishing-feel-good) | [9. Bad connection test](#9-bad-connection-test) |
| [2. The first map](#2-the-first-map) | [6. The catch bar](#6-the-catch-bar) | [12. Security review](#12-security-review) |
| [3. The cave](#3-the-cave) | [8. Settings and music](#8-settings-and-music) | [14. Saving progress](#14-saving-progress) |
| [4. Lights and decorations](#4-lights-and-decorations) | [11. Talking worms](#11-talking-worms) | [15. Phone and console tests](#15-phone-and-console-tests) |
| [7. The ocean](#7-the-ocean) | [13. Staff tools](#13-staff-tools) | [16. A separate test game](#16-a-separate-test-game) |
| [10. The new spawn](#10-the-new-spawn) | [19. Ranks and leaderboards](#19-ranks-and-leaderboards) | [17. The big bug test](#17-the-big-bug-test) |
| [18. A faster map](#18-a-faster-map) | | [What we learned](#what-we-learned) |

**Who did what:** the creator chose the direction and said yes or no to designs. Claude, an AI assistant connected to Studio, wrote code and ran tests.

---

## 1. The starting point

The game started as one big script that built the map only when you pressed Play.

- **Fix:** split the scenery into its own scripts, so the map can change without touching fishing.

## 2. The first map

| Problem | Fix |
|---|---|
| Claude built a whole map without showing a design. The creator didn't like it. | Drew an idea first: a moonlit cove inside a sea cave. The creator loved it. |
| The map script crashed on an unsupported terrain material. | Swapped to a supported one, then turned scripts on one at a time. |

## 3. The cave

| Problem | Fix |
|---|---|
| Lumpy walls made of big rock balls | Rebuilt as one smooth curved cave |
| Purple and blue lights split the walls | Softer lighting, plus a custom rock texture |
| Image upload hung for 4 minutes | Another upload method showed a missing permission |
| Play got stuck | A forgotten breakpoint. Removed it. |
| Grass turned into brown dirt on steep walls | Used rock there. All 1,382 spots checked. |

## 4. Lights and decorations

Moonlight, vines, 7 fish lanterns, an anglerfish sign, a wooden dock, buoys, mist, jumping fish and splashes.

| Problem | Fix |
|---|---|
| Decorations sunk into the sand | Measured the ground and moved them |
| The dock flickered near the water | Thicker planks |
| "Redo the sand" was misunderstood | Kept the old sand. Now we ask when unsure. |
| An image was uploaded without a clear yes | Not used. Uploads now need a yes. |
| Player list designs looked too AI-made | Back to Roblox's normal list |

## 5. Making fishing feel good

A rod that fits the hand, casting animations, a flying ball and a Fish Book.

| Problem | Fix |
|---|---|
| Clicking could cancel a cast | It can't anymore |
| Space to cancel also jumped | Jump comes back after the cancel |
| Extra cancels carried over to the next cast | They don't anymore. 30 spam presses: fine. |
| The phone Cancel button covered Jump | Moved it up |
| "3 seconds between throws" was set in the wrong place | Added a real 3-second wait after each catch |

## 6. The catch bar

The bar fills by itself. Clicking helps, and rarer fish take longer.

- **Problem:** players could spam-click.
- **Fix:** click too fast and you see "Slow down!", the bar turns red, and the fish can escape.
- The creator tried it and said it works.

## 7. The ocean

The ocean took the most tries.

| Try | Result |
|---|---|
| Strong lights | Washed out. Used darker water instead. |
| Glowing smoke | Hard edges showed. Removed. |
| Glowing lines | Looked fake. Removed. |
| A moving light pattern | The creator liked it. Kept. |
| See-through water | Wrong. The creator wanted dark and shiny. |

> [!NOTE]
> The shine only shows on high graphics. Low settings look flatter.

> [!WARNING]
> Movement is slowed down, and **Less Motion** calms it more. Not medically tested, so we can't promise it's safe for everyone.

## 8. Settings and music

Three tabs: **General**, **Appearance**, **Accessibility** (less motion, high contrast, easy font, captions).

- **Problem:** settings wouldn't load in Studio. **Fix:** Studio's save access was off.
- **Music:** 16 shuffled songs from APM on Roblox. Licensed for Roblox games, still copyrighted.

## 9. Bad connection test

We faked an Australian connection plus a lag spike.

| Test | Fish caught |
|---|:---:|
| Slow connection | 3 / 3 |
| Plus lag spike, before the fix | **0 / 3** |
| Plus lag spike, after the fix | **3 / 3** |

- **Cause:** the spike bunched normal clicks together, so they looked like spam.

## 10. The new spawn

A big starfish spawn, wide wooden paths, rope, shells and three leaderboards.

> [!CAUTION]
> **Biggest mistake:** the preview grew to **847 parts** that vanished when Play stopped.

> [!TIP]
> **Fix:** rebuilt it all as saved parts. **New rule:** save each approved piece before adding more.

## 11. Talking worms

Four worms that sway, watch players and sleep. One, **JojoFluffy**, can chat.

- The creator didn't like the spotted skin or the plain chat box.
- **Fix:** cloth-like skin, sandy burrows, a teal chat box.

## 12. Security review

- **Good:** the server controls coins, prices, fish and rods.
- **Fixed:** stronger movement and fishing checks, limits on messages, better cleanup.
- No game can block every cheat. The exact checks stay private.

## 13. Staff tools

- **Bug report form** for testers (can't send anywhere yet)
- **Rank tags** above staff names
- **Data wipe** for chosen staff, with a typed username to confirm

## 14. Saving progress

Coins, rods, fish and the Catch Book save regularly and when you leave.

> [!NOTE]
> 10 of 10 checks passed with fake saves. **Not tested yet:** real Roblox saves.

## 15. Phone and console tests

Done in Studio, not on real devices.

| Device | Result |
|---|---|
| Phone | Buttons fit. The wipe screen was too tall, now fixed. |
| Console | Cast and cancel work. Some text is small on a TV. |
| Slow 3G | One catch worked. Casting took half a second. |

## 16. A separate test game

A private copy of the game with its own saves, so tests never touch the real game.

## 17. The big bug test

Almost everything tested with scripts. **4 bugs found, all 4 fixed:**

- Lag ate some clicks
- Staff could use tools on the owner
- Tiny Fish Book buttons on phones
- Fast clicks got wasted

Nobody escaped the map. Spamming buttons broke nothing.

## 18. A faster map

**New stuff:** straight dock, octopuses, buoys, seaweed net, new beach and seabed.

| Before | After |
|:---:|:---:|
| 7,000 seabed pieces | 500 pieces |
| 16 FPS | **47 FPS** |

> [!CAUTION]
> **Oops:** a beach change flooded the dock. The dock is now off-limits.

## 19. Ranks and leaderboards

- Ghost icons for each staff rank
- Weekly and monthly leaderboard tabs
- A slightly faster catch bar (the creator liked it)
- A wooden plank store, no items yet

Not play-tested yet.

---

## What we learned

> [!TIP]
> 1. **Show the design first.**
> 2. **Ask when something is unclear.**
> 3. **Work in small batches.**
> 4. **Save before adding more.**
> 5. **Check that changes really saved.**
> 6. **If it's stuck, find out why.**
> 7. **Check every side of the map.**
> 8. **Match graphics settings before comparing.**
> 9. **Test like a real player,** with laggy connections too.
> 10. **Say what hasn't been tested.**

---

<div align="center">

<sub>The game's code, art and content are private and not licensed for reuse. Roblox, APM and other third-party content belongs to its owners. Not endorsed by Roblox.</sub>

</div>
