# Glowtide Cove: how it's made

Glowtide Cove is a relaxed fishing game for Roblox, set in a moonlit sea cave. This is the story of how it's being built: what we did, what went wrong and how we fixed it.

> **The game's code is not public.** This repository is only a development log. It has no scripts or game files, and it leaves out details that could help cheaters.

**Status (3 December 2026):** in development and private. This log covers 29 November – 3 December. The creator has published the game privately on Roblox, but we haven't checked the live version yet.

**Made with:** Roblox Studio, Luau (Roblox's coding language), and Claude, an AI assistant connected to Studio. Claude wrote code, ran tests and took screenshots. The game's creator chose the direction, gave feedback and approved or rejected designs.

## Contents

1. [The starting point](#1-the-starting-point)
2. [The first map](#2-the-first-map)
3. [The cave and custom rock](#3-the-cave-and-custom-rock)
4. [Lighting and decorations](#4-lighting-and-decorations)
5. [Making fishing feel good](#5-making-fishing-feel-good)
6. [The catch bar](#6-the-catch-bar)
7. [The ocean](#7-the-ocean)
8. [Settings and music](#8-settings-and-music)
9. [Testing on a bad connection](#9-testing-on-a-bad-connection)
10. [The new spawn](#10-the-new-spawn)
11. [Talking worms](#11-talking-worms)
12. [Security review](#12-security-review)
13. [Staff and tester tools](#13-staff-and-tester-tools)
14. [Saving progress](#14-saving-progress)
15. [Phone, console and slow internet tests](#15-phone-console-and-slow-internet-tests)
16. [A separate test game](#16-a-separate-test-game)
17. [A big bug test](#17-a-big-bug-test)
18. [A faster map](#18-a-faster-map)
19. [Ranks, leaderboards and the catch bar](#19-ranks-leaderboards-and-the-catch-bar)
20. [What we learned](#what-we-learned)
21. [What's left](#whats-left)

---

## 1. The starting point

This log starts with a fishing game that already had one main script. It built the map when you pressed Play, so there was little to see while editing.

**What we did:** we put new scenery in separate scripts. That let us change the map or turn parts off without rewriting the fishing code. The scenery scripts run in a set order because some parts depend on others.

## 2. The first map

**What went wrong:** Claude built a whole new map without showing a design first. The creator didn't like it, so that work was wasted.

**How we fixed it:**
- Claude drew a new idea: a moonlit cove seen from inside a sea cave. The creator loved it.
- We turned the old map off and started the new one in small batches.

**Next problem:** the map script stopped early because it used a material that Roblox terrain doesn't support.

**Fix:** we switched to a supported material. The error came back, so we checked that the change had really saved, then turned the scripts on one at a time. The texture script then ran without errors.

## 3. The cave and custom rock

**What went wrong:** the first cave looked lumpy because it was made from big, overlapping balls of rock. Strong colored lights split the walls into purple and blue, and the rock and moss looked like camouflage. Claude had only checked the view out to sea, not the back wall.

**How we fixed it:**
- Rebuilt the cave as one smooth, curved shape with slimmer rock spikes.
- Made an original rock texture with code, using three images for color, bumps and roughness.

**Uploading got stuck:** one upload tool hung for over four minutes without showing an error.

**Fix:** a different upload method showed that Studio needed permission for the image folder. The creator allowed it, and all three images uploaded. We never found out for sure why the first tool hung.

**Then Play got stuck:** the test wouldn't finish starting.

**Fix:** we found a breakpoint, a marker that pauses code, in a script. After we removed it, the map ran. Now we look for breakpoints first if Play gets stuck.

**Brown patches:** the leafy grass material turned into brown dirt on steep walls.

**Fix:** we used rock there instead and added small bumps. All 1,382 wall spots we checked were rock.

## 4. Lighting and decorations

**What we did:** the first rock test was too dark, and the pier was too orange. We added soft moonlight, vines and seven glowing fish lanterns. Later, we added an anglerfish sign, a weathered wooden dock, buoys, mist, jumping fish and splashes.

| What went wrong | What we did |
|---|---|
| The first decorations were sunk into the sand, and one touched a sign. | Measured the ground height, moved them and checked for overlaps. |
| The entrance sign looked blank because its text was squashed. | Replaced it with the anglerfish sign. |
| The dock flickered where it was too close to the water. | Made the planks thicker so their undersides were farther from the water's surface. |
| Claude misunderstood "redo the sand" and changed its color and shape, not its texture. | Kept the original sand. Now we ask when a request is unclear. |
| Claude took feedback on a picture as permission and uploaded an image. | Didn't use the image. Uploads now need a clear yes. |
| Several player list designs looked too AI-made. | Went back to Roblox's normal list. |
| Tall mist and thicker air didn't look right. | Used lower mist and kept the mountains easy to see. |

## 5. Making fishing feel good

**What we did:** we added a rod that scales with the character's hand, casting animations and a ball that flies into the water. Players can fish from more of the dock, and a Fish Book shows their unsold fish.

| What went wrong | How we fixed it |
|---|---|
| Clicking during a cast could cancel it. | Clicking no longer cancels, and players stay in place until the cast ends. |
| Players needed a way to cancel. | Added cancelling with Space and a Cancel button for phones. |
| Pressing Space to cancel could also make the player jump. | Jumping now turns back on shortly after the cancel. |
| Extra cancel presses were saved up and cancelled the **next** cast. | Cancels no longer carry over. Thirty extra presses before and during a cast didn't break it. |
| The phone's Cancel button overlapped the jump button. | Moved it up. It no longer overlaps on a simulated phone, but we haven't confirmed a tap in its new spot. |
| Cancelling still played the full reel animation. | Added a quick cancel that starts before the server replies. If the line hasn't been thrown, it stays in. If it has, the ball comes straight back. |

**Wrong timer:** the creator asked for three seconds **between throws**. Claude shortened the wait for a bite instead, but that starts **after** the throw.

**Fix:** we added a separate three-second wait after each catch, lost fish or cancelled cast. In our tests, it lasted three seconds after a catch and after a lost fish.

## 6. The catch bar

**What we did:** fishing is meant to be relaxing, so the bar slowly fills by itself. Clicking helps it fill faster, and rarer fish take longer.

**What went wrong:** players could click as fast as possible. We tried a bubble idea, but the creator found it annoying.

**Fix:** clicking too fast now shows "Slow down!" and turns the bar red. If the player keeps going, the fish gets away.

**The first limit was too high:** normal spam-clicking was still allowed.

**Fix:** we lowered the limit and made the check react faster. It now counts clicks outside the bar too. In scripted tests, spam-clicking lost the fish and steady clicking caught it. After trying the update, the creator said it works.

## 7. The ocean

The ocean took a lot of tries.

1. **Bright water:** adding strong lights washed out the colors and tinted the dock.
   **Fix:** we used darker water with a few soft blue and teal lights.
2. **Glowing smoke:** we could see the straight edges of the smoke layer from above, so we removed it.
3. **Glowing lines:** these looked fake, so we removed them too.
4. **Moving light pattern:** we tried a free pattern from the Roblox store that looks like light moving through water. The creator liked how it looked, so we built it into the ocean.
5. **"Clear water":** Claude made the water see-through, but the creator wanted dark, shiny water like in their photo.
   **Fix:** the photo used Studio's highest graphics level, but our test used Automatic. At the highest level, the reflections came back. We then made the water a little more reflective.

**Still a limit:** the water can look flat on lower graphics settings, and the game can't raise a player's graphics level.

**Gentler movement:** we slowed the moving pattern and softened the glow to help lower the seizure risk. The Less Motion setting calms the ocean even more. This hasn't been medically tested, and we haven't checked the rest of the game for seizure risk, so **we can't promise it's safe for everyone**.

**Ladders:** climbable ladders didn't work in our swimming tests. Now players can use a "Climb out" button at the ladders. It worked on both sides when a test script triggered it.

We also removed a whirlpool that didn't lead anywhere yet.

## 8. Settings and music

**What we did:** we made a hand-drawn settings menu with three tabs:
- **General:** music, sounds, fish splashes, skipping songs and choosing which songs play
- **Appearance:** menu colors, text size and transparency
- **Accessibility:** less motion, high contrast, an easier-to-read font and sound captions

We dropped a fish-shaped menu and some thin writing that was hard to read.

**Settings wouldn't load in Studio:** the same error came back after several tries.

**Fix:** a screenshot showed that Studio's access to saved data was off. Once the creator turned it on, saved settings loaded after we restarted the test. We later turned it off again before setting up friend testing. We haven't tested saving in the published game.

**A review found more risks:** if settings didn't load, players weren't told and the game didn't try again. Some last-second changes could also be lost.

**Fix:** the game now tries again and shows a message if loading fails. It also sends changes sooner and tries harder to save them when a player leaves. This makes losing changes less likely, but it can still happen. We haven't tested the load and save failures yet.

**Music:** we started with one song, then added a shuffled list of 16 from APM's music on Roblox. We chose APM because Roblox says its music is licensed for use in Roblox games. The songs are **still copyrighted**, and that doesn't mean they can be used anywhere else. In Studio, the game remembered our song choices after we restarted the test.

## 9. Testing on a bad connection

We used Studio to copy a slow connection, like playing from Australia. We also added a lag spike of just under a second. A test script did the clicking.

| Test | Fish caught |
|---|---|
| Slow connection | 3 out of 3 |
| Slow connection + lag spike, **before the fix** | 0 out of 3 |
| Slow connection + lag spike, **after the fix** | 3 out of 3 |

**Likely cause:** the lag spike made several normal clicks arrive at once, so they looked like spam.

**Fix:** we changed the spam check to handle late clicks. In one more test on the slow connection, real spam was still caught. We made the check safer later, during the [security review](#12-security-review). We haven't repeated the lag spike test since then.

We also tested performance on one PC, before some of the newer features were added. Standing still, the game averaged 60 frames per second. The vines and lanterns made up about a third of the shapes drawn in one view. We tried simpler leaves, but the first ones looked blocky and the next looked a bit like thorns, so we haven't added them.

## 10. The new spawn

**What we did:** we designed a big starfish spawn, wide wooden paths, rope and shell decorations, and three leaderboards. Creator feedback shaped a lot of changes:
- **Too busy:** we removed 80 small pieces from the paths.
- **Paths too narrow:** we made them much wider.
- **Side paths looked separate:** we joined them to the main path.
- **Paths looked plain:** we added broken wood, paint, stakes and rope.
- **The characters' faces were too similar:** we gave the worms different faces.
- **The starfish's two-tooth face didn't look right:** we gave it big, shiny eyes, rosy cheeks and a small smile.

**Our biggest mistake:** the preview grew to **847 parts** that only existed while the game was running. Claude couldn't find a practical way to copy them into the saved game.

**How we fixed it:** we rebuilt the spawn area as a permanent script. All 847 parts were there, and the part counts and combined positions of the five main groups matched the preview. We didn't compare every detail of the other 69 parts.

**New rule:** build each part properly once it's approved, before adding more.

The boards say **"Coming soon!"** because score saving isn't built yet. We didn't put the preview's fake names and scores in the real game.

## 11. Talking worms

**What we did:** we turned the four spawn worms into characters that sway, look at nearby players and sleep when everyone is far away. One of them, JojoFluffy, can talk.

**What didn't work:** the creator didn't like the spotted skin, the worms popping in and out, Roblox's gray button or the plain chat box.

**How we fixed it:** we gave the worms cloth-like skin and sandy burrows, and gave JojoFluffy a teal chat box. They're solid too, so players can't walk through them. Other buttons are hidden during the chat, except the one for casting. In testing, the chat opened and closed, and the hidden buttons came back.

## 12. Security review

We read through the active game scripts before adding saved coins or real leaderboards. The review didn't include real attacks or a full check of the scripts that were turned off.

**What looked good:** the server controls coins, prices, fish and rod upgrades. We didn't find a way for players to directly give themselves coins or free rods.

**What needed work:** some checks trusted information from the player's device too much. We also found ways that errors, or leaving at the wrong time, could cause problems.

**What we changed:**
- Added stronger movement and fishing checks.
- Limited how many messages players can send to the server.
- Made the game clean up better after errors, or if someone leaves while joining.
- Kept saved settings that an older version of the game doesn't recognize.
- Moved the main game script to a folder that's only for server scripts.

In a test with one player, a fake long-distance teleport was pulled back and faked clicks didn't catch a fish. Walking to the dock and normal fishing still worked. Several other changes still need testing, and **no game can block every cheat**. We're keeping the exact checks private.

## 13. Staff and tester tools

**What we did:**
- **Bug reports:** we built a report form for testers. The server checks their role, and there are limits to stop spam. Reports **can't be sent or saved anywhere yet**.
- **Rank tags:** staff get a colorful rank name and a small doodle above their username. We've only seen the Developer tag in the game so far.
- **Data wipe:** chosen staff can clear an online player's fish, coins, rods, Catch Book or settings. A Select all button picks everything. The server checks their role each time, and they must type the player's username to confirm.

**What didn't work:** some tag doodles looked too polished or too AI-made, and the first wipe screen felt corny.

**How we fixed it:** we used simple, wonky line doodles for the tags and a plain dark gray wipe screen.

**Testing:** with one account, people without a tester role couldn't use the report form. In scripted tests, wiping fish and coins left the rod alone, and wiping rods reset the rod. A wrong username or choosing nothing was blocked. The Catch Book wipe ran, but that book was empty. We haven't tested wiping settings or another player's data, or tried the tools with real testers.

## 14. Saving progress

**What we did:** we built saving for coins, rods, unsold fish and the Catch Book. The game saves regularly and when a player leaves. It's also built to stop two servers from changing the same save at once.

**If loading fails:** players see a message and can still play, but that visit isn't saved. This helps protect their old save. When Studio's access to saved data was off, the failed load was handled safely.

**Testing:** all 10 checks with fake saves passed. In a playtest with temporary fake storage, loading, regular saves, saving on leaving and saving after a progress wipe worked. **We haven't tested real Roblox saves yet**, or saving with two real servers.

**Known limit:** after a server crash, players may have to wait up to about two and a half minutes for their save.

## 15. Phone, console and slow internet tests

We did these tests in Studio, not on real devices. Saving was off, and scripts or simulated buttons did the pressing.

| Test | What happened |
|---|---|
| Phone | The catch bar and Cancel button didn't overlap in one picture. We didn't finish a catch. |
| Console | Casting and cancelling worked. The Settings button and rank tag look small on a TV, and Settings is close to the edge. We haven't fixed this yet. |
| Slow 3G | One catch worked, with no spam warning. The cast took about half a second to show. |

**What went wrong:** the data wipe screen was too tall for the phone.

**Fix:** it now shrinks to fit. Staff still can't open it on a phone or console.

## 16. A separate test game

The creator made a private copy of the game for testing. Its saves are separate, so tests there won't change saves in the main game. Changes don't copy between the two games, so we check which one is open before editing, saving or publishing.

In Studio, the test game's map and spawn loaded. The only errors in the log were about saving, because Studio's access to saved data is off. We haven't tested fishing, selling or saving in the live test game.

## 17. A big bug test

We tested almost everything with scripts. Found 4 bugs, fixed all 4:

- Lag ate some clicks
- Staff could use tools on the owner
- Tiny Fish Book buttons on phones
- Fast clicks got wasted

Nobody escaped the map. Spamming buttons broke nothing.

## 18. A faster map

**New stuff:** straight dock, octopuses, buoys, seaweed net, new beach and seabed.

**Problem:** the seabed was 7,000 tiny pieces. Only 16 FPS.

**Fix:** merged it into 500 pieces. Now 47 FPS.

**Oops:** a beach change flooded the dock. Now the dock is off-limits.

## 19. Ranks, leaderboards and the catch bar

- **Rank icons:** new ghost icons for each staff rank.
- **Leaderboards:** tabs for weekly and monthly scores.
- **Catch bar:** sped up a little. The creator liked it.
- **Store:** a wooden plank store, with no items yet.

None of these have been play-tested yet.

---

## What we learned

1. **Show the design first.** A quick picture can save a lot of work.
2. **Ask if something isn't clear.** One question is faster than fixing the wrong thing.
3. **Work in small batches.** Test each one before starting the next.
4. **Don't let previews get too big.** Build each approved part before adding more.
5. **Check that changes saved, and where.** A copy on your computer isn't the same as the Roblox version.
6. **If something gets stuck, find out why.** Don't just keep trying.
7. **Check more than one view.** The cave looked worse from the other side.
8. **Match the graphics settings.** Check them before comparing pictures.
9. **Know when a timer starts and stops.** Check this before changing it.
10. **Test like a real player.** Try normal clicking speeds and slow connections.
11. **Say what hasn't been tested.** One good test doesn't prove everything works.

## What's left

**To build or finish**
- [x] Build saving for fishing progress (real saves still need testing)
- [ ] Add real leaderboard scores
- [ ] Give better rods their own look (we've previewed five goofy rods and a rowboat shop, but they aren't in the game)
- [ ] Give bug reports somewhere to go
- [ ] Finish the tester panel and its tools
- [ ] Find and fix the character head animation problem
- [ ] Add more floors (players will try to reach the bottom, then start over; what they'll get for that isn't decided)

**To check or test**
- [ ] Check the newest work in the live version
- [ ] Test saving progress with real Roblox saves
- [ ] Fix the custom rock images, which didn't load in a test after the game moved to a group (they may need new permissions, but we haven't confirmed the cause)
- [ ] Test on real phones, tablets and controllers
- [ ] Test with several players
- [ ] Test the staff tools with real staff and testers
- [ ] Test the published game, including saved settings
- [ ] Finish testing the security changes, including with lag and respawning

---

## About this repository

This log is based on our saved project notes, security review and earlier chats. The early parts come from shortened chat messages, so it doesn't include every small change. Test results are from when each test was done, and we haven't repeated them all since.

**The game's code is private.** Sharing this log doesn't give anyone permission to use the game's code, art or other content. Roblox, APM and other third-party content belongs to its owners.

This is an independent project. It isn't endorsed by Roblox.
