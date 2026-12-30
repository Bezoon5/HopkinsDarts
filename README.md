🎯 Darts App

▶ Launch Darts App

https://bezoon5.github.io/HopkinsDarts/

Tap the link to open the app in your browser. It works on iPad, iPhone, Android and computers. You don't need to install anything.

Add it to your Home Screen

iPad / iPhone (Safari)

	1.	Open the link above in Safari.
	2.	Tap Share (the square with an arrow), then Add to Home Screen.
	3.	Tap Add. Darts App opens full screen like a normal app.

Android (Chrome)

	1.	Open the link in Chrome.
	2.	Tap the ⋮ menu, then Add to Home screen (or Install app).

What it does

	•	Games: X01 (501, 301 or custom; double out; legs or sets), Killer (2–8 players), Cricket, Around the Clock, Shanghai, Bob's 27, Halve-It, Count-Up, Knockout nights (3–16 players, X01 or Cricket matches, draw on the TV) and League nights (everyone plays everyone, once or home and away; the app picks the next match so nobody waits too long and keeps the table on the phone and the TV). Stats for every game.
	•	Share the app: Settings › Backup and sharing shows a QR code other players can scan to open the scorer on their own phone (made on the device, so it works offline), plus a Share link button.
	•	Match history: every finished game is listed on the Stats tab. Tap one for a match report (averages, 180s, checkout %, high out, best leg) and share it by message or email.
	•	CSV export and import: in Settings, export your stats to open in Excel, Numbers or Google Sheets, and import a CSV back on this or another device.
	•	Handicap start scores, a bull-off for the throw, head-to-head records, and optional voice scoring (tap the microphone and say "treble twenty", "sixty", "next").
	•	TV scoreboard: on the TV's web browser (or a laptop or tablet) open **https://tinyurl.com/4jtf327r** (a short link to https://bezoon5.github.io/HopkinsDarts/tv.html, a light page made for TV browsers), then scan its QR code with the phone camera, or tap the TV button (top left of the home screen) and type its 6-digit code. The TV follows the game live, remembers the code, and matches whichever colour scheme the scorer is using. With the scoring camera on, the TV can also show the live board, straightened so 20 is at 12 o'clock however the camera is mounted: choose *Side by side* (board left, scores right), *Big board* (board fills the screen, scores top right) or *Scores only* in Link a TV (the TV button, top left of the home screen). The video goes straight from the phone to the TV and works best on the same Wi-Fi; TV browsers that can't play live video keep the normal scoreboard. Each dart the camera scores is marked on the live board with a numbered dot and its score, and its bed (single, double, treble or bull) flashes as it lands and stays lit until the darts come out, so a wrong or phantom score is easy to spot. During X01 the TV shows checkout help: the finish needed at the start of the visit (for example T20 T20 D20 on 140), each dart ticked off as it hits, the best route from what's left, and the next target glowing on the board. Busts get a red flash, the darts crossed out and a line from the caller ("Too many. Still 32"); game shots show the darts one by one with a caller line ("Double tops", "The Big Fish"). At the end of a match the TV shows each player's heat map after the match statistics. Turn an iPad or iPhone sideways for a scoreboard-and-keypad layout that works well with AirPlay mirroring.
	•	Celebrations: a treble 20 or a bull (25 or 50) gets a quick flourish on the TV and the scorer, a visit of 100 or more gets a big one, and a checkout with all three darts is tagged *Three-dart finish*. The caller joins in.
	•	Practice mode with targets.
	•	Stats: PPR, first 9, checkout %, 60+/100+/140+/180 and heat maps. Every finished match also has a Heat map button showing where each player's darts landed in that match.
	•	Checkout guide for 170 and under, plus a full checkout chart.
	•	Scoring: tap the keypad, tap the dartboard, or use a camera.
	•	Caller voice with a choice of voices and a volume control.
	•	Twenty-eight colour schemes, in groups: switch under Colours in Settings (the gear). Claret and Blue is the default.
	•	Classic: Claret and Blue, Royal Blue, Red and Gold, Red and Navy, Irish, Union Jack
	•	Flair: Lime, Neon, Snakeskin (snake scales and rainbow doubles), Bling (gold shimmer and a crown), Dutch Orange, Ice Blue (frosted cards), Pink Palace, Tartan
	•	Venues: Oche Classic (mahogany, brass and cream), Stage Lights (spotlights on deep red and black), Snooker Hall (baize green, walnut and gold), Chalk (chalk on a blackboard), Paddy’s (championship green, bright yellow and black), TV (slate, light blue and purple, with clean rounded lettering), Dartboard (board black and cream, red and green ring stripes, and a bold sans font like the board numbers)
	•	Retro and fun: Arcade, Teletext, Bullseye (game-show blue, yellow, red and white), Christmas (with falling snow), Coral Coast (coral, violet, lagoon and tangerine with a sunset sky), Retro 80s

Works offline: once opened with internet, the app keeps a copy and plays without Wi-Fi.

Stats are saved in the browser on each device. Link nicknames (e.g. Dad, Daddy, Dr Mark as Mark) in Settings so all their games count together. Back up stats in Settings (the gear tab, which also has the colours, caller, TV link and scoring options) (a gentle reminder appears about once a month). They don't sync between devices, and clearing Safari's website data deletes them.

---

## Privacy

Darts App has no accounts, adverts, analytics or cookies, and nothing is uploaded to a server we run.

- **Stats and games** are saved only in this browser on this device (local storage). Back ups and CSV exports are files you save yourself.
- **TV scoreboard:** while a TV is linked, player names and scores are sent through free public relays (HiveMQ, EMQX and Eclipse) under your 6-digit code, so the TV can follow the game. Nothing is sent to a TV when none is linked.
- **Photos:** player photos are kept on the scoring device and in its backups. For a walk-on they are sent to a linked TV through the same relays, encrypted so that only that TV can open them.
- **Remote play:** while an online match is open, both names, the darts and the scores go through the same relays, on a random 8-character code that is new for each invitation. The relays are not asked to keep them.
- **Join by QR code:** from the moment the QR code is shown until the game starts, the names in the player list go through the same relays, under a long random code that changes each time the app is opened.
- **Board video on the TV:** while the scoring camera is on and a TV is linked, the camera picture goes straight from the scoring device to the TV (WebRTC, peer to peer, like a video call). The relays only carry the short messages that set up the link, and Google's public STUN server helps the two devices find each other. Turn it off with *Scores only* in Link a TV.
- **Fix a dart on the picture** (2.32): if the camera read a dart wrong, drag its dot on the camera picture to where the dart really is (or tap the dot, then tap the right spot). The app rescores it and learns from the exact spot. Two darts that land touching are counted as two.
- **TV replay and double zoom** (2.32): after a 180, a checkout or a dart right on a wire, the board video on the TV plays the last couple of seconds again, slowed down and zoomed in, then marks the darts. When a player is left on a single double (40, 32, 16 or the bull), the TV board video eases in on that double.
- **Live stats and finish banner** (2.33): each player's average, best visit and checkout % sit under their name on the TV and the scoring screen, and flash when they change. When a player is on a finish, the TV shows a slim "Requires 87" banner with the route.
- **Leg and set graphic** (2.33): after the game shot, the TV shows "Leg to …" with each player's darts, average and heat map for that leg, then the match stats. The game shot box on the phone or iPad shows the same heat maps.
- **Changing a dart** (3.0): the three dart boxes are about twice the size, and the finish is spelled out in big boxes that follow every correction. Tap a dart, at any point in the visit or after all three, and a panel opens on that visit: tap the right bed (the dart's number and its neighbours are laid out as on the board) or use the keypad, fix the other darts too, then Done. "Not a dart: remove" takes out a phantom, "Fix last visit" and "Earlier" reach older visits after the next player has thrown, and Undo straight after a change takes the change back. The panel stays on the dart you picked even if the camera scores another one meanwhile.
- **Close calls** (2.39): if a dart lands within a few mm of a wire (beside a treble or double, between two neighbouring numbers, or at the bull), the camera scores its best guess straight away and a card at the bottom of the scoreboard offers the bed next door, with a zoomed picture of the tip and the wire marked. Tap to switch, or say it ("twenty", "treble"). Do nothing and the score stays: the card goes with the next dart, and the ones you left come back one by one once the visit is in (3.0.1), until the darts come out or on Next. It only asks when the answer would change the game, and asks less in parts of the board where your answers show it has been right. Choose Often, Normal or Never in Settings.
- **Finer alignment** (3.0.1): calibrating now measures where the coloured rings and the number wires really are, at a few hundred places round the board, together with the ring sizes of your own board (many have trebles and doubles 9 to 10 mm wide, not the official 8). While you play it checks again on the empty board now and then and lines itself up. The tip of a dart is read from the full-size picture, along the steel point to its very end. Learning from corrections starts afresh once, as the old ones made up for tips read short.
- **Clear next player** (2.33): once a visit is in (three darts, a bust or the darts pulled), the strip shows it as done with a bar saying who throws next. The last visit can still be tapped to fix until the next dart, with or without the camera. While the camera waits for darts to come out, Next means "darts out", never three misses for the next player.
- **Auto re-calibrate** (2.33): if the board or camera gets knocked, the camera spots the slide, checks it twice on an empty board, moves the calibration with it and lines the rings up again by itself. If it can't be sure, the "Camera has moved" box asks as before.
- **Leg, set and match calls, and break of throw** (2.34): the caller says which leg or set was won ("Game shot, and the second leg"). In two-player X01, a leg won by the player who didn't throw first is called as a break of throw. The TV shows it on the game shot graphic and in that player's score box until the next dart.
- **Liquid Glass** (3.1): an iOS look, under Settings, Colours, iOS. Floating glass buttons and tab bar over plain, solid scores and keys, in the device's own system font, always light on the device and the TV, whatever the device is set to. Each game has one plain blue symbol on a soft tile. Each player has a colour that lights the screen on their throw; doubles are green and trebles red. Safari can blur and brighten what is behind the glass but cannot bend it the way a native app does.
- **TV colours** (2.34, first called Championship): slate, light blue and purple with clean rounded lettering, under Settings, Colours, Venues. Paddy’s (first called World Champs) has all-yellow lettering with a dark edge.
- **Rows game screen** (4.1): the standard game screen now has its own look. The score sits in the middle of a dartboard that lights up the beds hit and the one to aim for, and the keypad has one row per number, with single, double and treble side by side, so every dart is one tap. Scores that would bust fade but still work. *Done* is part of the Next button, a big X clears the visit on show (Undo brings it back), and the camera cards keep off the keys, the scores and the dart boxes. The TV shows the same dartboard, except beside the live board video. The earlier screen is still there: Settings, Scoring, Game screen, *Classic*. Since 4.1.1 the dartboard is smaller and the keys bigger.
- **Shorter Settings page** (4.3): the first page has the caller, its volume and voice scoring, then one row for each group: colours, caller, scoring and camera, TV, players, backup and sharing, and about. Each row says what is chosen now; tap it to open the group. The colours used last are at the top of the list.
- **Remote play** (4.2): *Online* on the players step, for X01. One of you gives the other the 8-character code (or sends it as a link), and it works between the two darts apps too. The host's rules are used. Each device scores its own player by keypad, voice or camera, the scores and the caller follow at both ends, and each of you can link your own TV. Only you can undo or change your own darts. If the connection drops, the match waits and catches up; after closing the app, *Resume* carries on.
- **Computer opponent** (4.0): *Computer* on the players step adds one, from *Beginner* (25 average) to *Pro* (95), or *My own average*, which plays at the average of your last X01 legs once you have finished 3. It aims at what a player would aim at and misses by a realistic amount, and its darts land on the TV board. It plays X01, Cricket, Killer and the other games. *Next* hurries it up, and *Undo* goes back to your own last dart. It is left out of the stats of people and of the monthly table.
- **Player profiles** (4.0): tap the round button beside a name to add a photo, a walk-on name, or both. Both are optional. If anyone playing has one, the players are introduced on the TV and the scoring screen before the match (*Skip*, or the first dart, goes straight to the game). A rematch has no walk-ons, and *Walk-ons* in Settings turns them off.
- **Badges** (4.0): 25 of them, such as first 180, first ton-plus finish and winning streaks. They are worked out from the games already saved, appear on the match over card and the TV, and are listed on the *Stats* tab.
- **Monthly table** (4.0): on the *Stats* tab. Each game against other people gives 1 point for playing and 2 more for a win. *Show it on the TV* puts it on a linked TV.
- **Join by QR code** (3.10): on the players step tap *QR code*. Friends scan it, type a name on their own phone and appear in the player list, until the game starts. Both devices need internet. Names pass through the same free relays as the TV, under a random code that is new each time the app is opened, and are not kept there.
- **Rematch** (3.10): one tap on the last game shot or the match over card plays again with the same players and rules, and the next player throws first. The other games' *Rematch* and *Same numbers* do the same.
- **Handicaps** (3.10): now on the players step, for X01 and X01 knockouts and leagues. Each player has a start score and a finish (double out or singles out). *Kid* sets both: about 40% of the start, and any finish. *Set fair starts* uses each player's last 30 legs (at least 3) to give everyone about the same number of visits. Choices are remembered by name.
- **Personal bests** (3.10): in X01, the TV, the caller and the scoring screen celebrate a player's best visit, best finish and best match average, once they have a few games behind them. Finishes on a single are compared only with each other, and averages only with matches from the same start and finish.
- **New app icon** (3.10.2): the home screen icon is a dartboard in the TV colours. `icon.svg` is the drawing; the two PNGs and the copies inside `index.html` and `tv.html` are made from it.
- **Visit check by voice** (3.10.1): with the visit check open, saying "yes", "OK" or "correct" ticks it off, like tapping ✓. In 3.9 and 3.10 that stopped with an error and left the card up.
- **Learning from every dart, and a check as the darts come out** (4.5): the camera now learns from the darts you leave as they are, not only the ones you fix (an untouched dart counts for half, and only one near a wire says anything), and it only adjusts while that has been putting darts in the right beds. Close calls are asked more in spots where it has been wrong and less where it keeps getting beds right near the wires. If a small dart-shaped piece shows beside a dart already in the board, the app remembers it, and once the board is empty again the card offers the bed it was in: a dart whose point was behind another one's flight, or a third dart tight beside another that was counted as a miss. Nothing changes without a tap (Detection settings, *Double-check as the darts come out*, to turn it off).
- **Whose throw** (4.6): on the Rows screen a bar across the top names the player throwing and counts down their darts, the other scores step back, and the last player's darts fade once their turn is over. The keypad has the evens from 20 to 2 on the left and the odds from 19 to 1 on the right.
- **Self-test of what the camera learned** (4.7): each time the camera learns something, the app scores its last 100 saved darts again, with what it has learned and without. They are the ones you put right and the ones near a wire it had right. What it learned is only used if it gets more of them right; if not, it is set aside and tested again with the next dart. Detection settings shows the last result.
- **Shorter Stats and players pages, bigger set-up and Killer on an iPad** (4.9): Stats has four tabs. *Averages* shows the nine main numbers as big tiles with the heat map or trend under them, drop-downs for the game, how many to count and the start score, and *All the numbers* opens the full tables; *Table*, *Badges* and *Matches* have the rest. On the players step, past players are names to tap, with four buttons for a new name, the QR code, the computer and online play. On an iPad the set-up pages use the width of the screen, and Killer gives each of up to four players a full-width card.
- **Camera check, pictures of corrected darts, visit check** (3.9): after calibrating, and each time the camera comes back on, the app looks at the empty board once and says if part of it (or the room just past it, where a low dart's barrel shows) is off the edge of the picture, the board is small or seen very side-on, glares white, is dark, or looks out of focus (camera screen, with what to do; a note pops up if it matters). Each time you correct a camera dart, its before and after pictures are kept on the device (the last 60; Detection settings, *Pictures of corrected darts*: Send shares them as one file for tuning the camera, Clear deletes them, and they can be turned off). After the third dart, the card at the bottom of the scoreboard shows the camera's picture of the visit with each dart numbered; darts close to a wire are ringed in amber; tap one to change it, or ✓. It replaces the close calls coming back one by one (Detection settings, *Visit check*, to turn it off).
- **Highlights** (3.8): with the scoring camera on, every 180 and every finish of 100 or more (or 130, or only 170: Settings, Scoring and camera) in X01 is kept as a short video on the device, and so is every leg won on the bull, whatever the finish was worth (4.4, with its own switch); 180s count in practice and Count-Up too. Watch them from the Stats tab or the match over card. The first time one is watched it is made into an upright, TV-style video: a title card, each dart going in with the score counting along, a slow-motion replay of the last dart, and the date and time on screen. Then *Save or share* opens the device's share menu. The video has no sound. Recording only runs while a visit can still be a 180 or a big finish, uses the browser's own recorder, and stops itself if it ever slows the scoring (Settings shows the check). Putting a dart right afterwards adds or removes the video. Clips never leave the device unless shared, and clearing the browser's website data deletes them.
- **Sharper point finding** (3.7): the camera takes several looks at each dart while it sits in the board (up to five, about three seconds) and scores the middle of them, so one grainy picture can't put it on the wrong side of a wire; each new dart is another look at the ones already in, unless it landed over them. The steel point is never read as ending short of the barrel. `node scripts/accuracy.js FOLDER` replays the app's own test recordings and counts the darts it gets right (see the top of the script).
- **Re-lining up at a safe moment** (3.5): the camera's own fine re-calibration now waits until the darts come out (or the board has been still for 15 s), because a dart thrown at that moment was taken into the new picture of the empty board and never seen. The Recal button in the camera bar snaps the saved points back onto the board in one tap, mid-game too (if darts are in, it does it as they come out); only if it can't find the board does it ask for the 9 taps.
- **Camera fixes** (3.3): a camera dart with nothing left in its spot a moment later (a phantom, often a 3 from the board swaying) is taken off by itself, so the real darts after it stay in the right visit. If the camera is knocked a long way or turned, it looks wider and lines itself up again on the empty board. Once you've used the camera it turns itself back on for the next match or game until you tap Stop or close the app.
- **Sideways layouts** (3.6): "Pull your darts" and its Done button sit at the bottom of the scoreboard, never over the number keys, and a quick second tap on Done or Darts out does nothing. On a phone held sideways, camera set-up gives the picture the full height of the screen, with the steps and buttons beside it.
- **Camera scoring:** video is processed on the device and never leaves it, unless you choose to save or share a test clip.
- **Voice scoring:** uses the browser's own speech recognition. Depending on the browser, Apple or Google may process the audio to turn it into text.
- **Fonts** load from Google Fonts when online, which lets Google see that a device opened the page.

## Licence

Copyright © 2026 Bezoon5. All rights reserved. See [LICENSE](LICENSE).

---

## Development

The app has no build step: `index.html` is the whole scorer and `tv.html` the TV scoreboard. Edit them directly.

**Tests.** Automated tests in `tests/` check the scoring rules (X01 busts and double out, every checkout route, Cricket, Killer and the party games) and tap through real games on phone and iPad screen sizes. They run on every pull request through GitHub Actions. To run them on your own computer you need Node.js 22:

```
npm ci
npx playwright install chromium
node scripts/check-syntax.js
npx playwright test
```

**Releasing.** Raise the version in `index.html` (`APP_VERSION`), `tv.html` (`VER` and the "Version" line) and `version.json` together; a test checks they match, and the in-app update banner relies on it. Bump `CACHE` in `sw.js` whenever `sw.js` changes. Keep `tv.html` to old-style JavaScript (no `=>`, `let`/`const` or template strings) so older smart-TV browsers can run it; `scripts/check-syntax.js` checks this.
