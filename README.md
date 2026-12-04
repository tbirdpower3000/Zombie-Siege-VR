# Zombie Siege VR

Hold a small tropical island against zombies wading up out of the sea, in VR, for a phone in a Google Cardboard
viewer, played in the browser. They come from in front of you. Aim by looking, or hold a hand out: it
becomes a gun, aimed by moving your hand.

**[Play Zombie Siege VR](https://tbirdpower3000.github.io/Zombie-Siege-VR/)** · [Privacy](PRIVACY.md) · [Safety and disclaimer](DISCLAIMER.md) · [VR Portal](https://github.com/tbirdpower3000/VR-Portal)

Nothing to install and no account. The game is built on the shared [VR Portal engine](https://github.com/tbirdpower3000/VR-Portal)
(two-eyed view, lens correction, head tracking, hand tracking, sound) and also opens from the VR Portal home screen
without leaving the viewer. The camera is used only to find your hands, on the phone, and only if you leave "Use
your hands" on.

> **Status:** version 1.9.3. Checked in a desktop browser; not yet confirmed on a phone in a viewer.

## Play

Open <https://tbirdpower3000.github.io/Zombie-Siege-VR/> on the phone, press **Start**, allow motion if asked, turn
the phone sideways and put it in the viewer.

- **Aim** by looking: the crosshair is the middle of your view.
- **Your hand as a gun:** with "Use your hands" and "Your hand is a gun" on, hold a hand out in front of the viewer
  and a gun appears for it, with its own crosshair, aimed by moving that hand. Touch thumb to index finger to fire;
  the gun's crosshair held on a zombie fires by itself too. With "Your hand is a gun" off, a pinch fires where you
  are looking. **Both hands: two guns** on the start page gives each hand a gun of its own; it is off unless you
  choose it.
- **Fire** by keeping the crosshair on a zombie for a moment (a ring fills, then it fires), or with the viewer's
  button, which is a tap on the screen. "Hold your aim to fire" can be switched off on the start page.
- **Zombies** start out in the sea, under the water, and wade up the beach from in front, within about sixty degrees
  either side, so there is no need to turn round. The part of one still under the water cannot be hit. One takes two
  hits at first and more in later waves.
- **Waves:** clear a wave to start the next. Each has more zombies and they come faster. A cleared wave gives twelve
  rounds and ten health.
- **Reloading** happens by itself when the magazine of twelve is empty, and takes a little over a second.
- **A zombie that reaches you** costs health. At nothing, the round ends; look at the board, or fire, to play again.
- **Target range:** a minute of targets in place of the zombies, for practice. Chosen on the start page, or by looking
  at the sign off to your right for two seconds.
- On a computer: drag to look, click or press Space to fire, R to reload.

## Versions

- **1.9.3** (4 Dec 2026): the steady shot works on slower phones. When the hand finder was slow to look, the game could take a pinch that knocked the gun for a sweep and fire where the gun had been knocked to. The pinch and the gun's aim are now timed by the same clock, and the game remembers a little further back. The game's checks now include slow looks.
- **1.9.2** (4 Dec 2026): a fix to a check, not to the game: the steady-shot check now lets the gun settle before it knocks the hand (on a slower machine the gun was still turning when the knock began, and the game rightly took that for a sweep).
- **1.9.1** (2 Dec 2026): a check of the steady shot made steady on slower machines; nothing in the game changed.
- **1.9.0** (2 Dec 2026): animated zombies. The zombies are now four animated figures from the Zombie Apocalypse Kit
  by Quaternius (CC0): a green walker, a stout blue one, a walking ribcage and a large one with a long arm. Each walks
  by its own animation (running when it is quick), flinches when hit and falls by its own death before sinking into
  the sand. A shot is tested against an unseen box round each figure's trunk as it walks (its shoulders, body and head,
  mid-stride), so you hit what you see and a shot past a reaching hand misses; the big one is the widest target. The block figures of earlier versions are kept: **Block zombies** on the start page
  brings them back, and they are used if the figures cannot be loaded. The figures add about 2.7 MB to the first load
  (about 0.9 MB as sent). Checked in a desktop browser; not yet tried on a phone.
- **1.8.1** (1 Dec 2026): the new look made lighter. The sand's texture was filtered more finely than it needed (two
  smaller copies blended, at four angles); one copy at a time looks the same and lets the game keep about a quarter
  more of its sharpness at the same frame rate on the test browser (settled width 994 against 884; 1.7.0 was about 1080).
  Nothing else changed.
- **1.8.0** (1 Dec 2026): a new look. The zombies stay blocky, now shaded on every side and casting a soft shadow on
  the sand; a hit flashes the whole figure and knocks it back a step, and a zombie stopped tips over and sinks into the
  sand. Bits fly off as small tumbling cubes, with a puff of sand. Around them, a more lifelike beach: clear turquoise
  water deepening to blue, with moving ripples and glints of the sun; fine, bright sand; soft billowing clouds; the sun
  low enough to be seen; a haze where the sea meets the sky; the sky's light and the sun's on everything. The words
  are bold and rounded on a deep blue plate, and a zombie reaching you shows as a red glow at the edge of the view.
- **1.7.0** (1 Dec 2026): Aim from where my hand rests, a choice on the start page (and "Aim from rest" on the
  game's card in the VR Portal home), off unless chosen. The gun used to aim level with the hand 64% of the way down
  the camera's picture, for everyone. Chosen, wherever your hand settles in its first second in view becomes level and
  straight ahead, so the arm can rest wherever is easiest; that place then follows, slowly, where the hand spends its
  time, only while the gun is still, not on a zombie and not pinched. It is kept for each hand, and each round's
  record notes it. Not yet tried on a phone.
- **1.6.0** (1 Dec 2026): Forgiving shots, a choice on the start page (and on the game's card in the VR Portal
  home), off unless chosen: a hand-gun shot whose line passes within a degree and a half of a zombie or a target
  still hits the nearest one. Nothing pulls the aim, and the head's own crosshair is never forgiving. On the range a
  forgiven hit scores as the outer ring, so Middle stays a fair measure of aim. Each round's record now also has the
  arm's effort while a hand was in view (the engine's figure, 1.22.0: how high and how far out the hand was held),
  so two versions can be compared for the shoulder as well as the score. Not yet tried on a phone.
- **1.5.0** (1 Dec 2026): a steadier pinch shot. Closing the thumb on the finger moves the hand, and the gun with
  it. Each gun now remembers where it pointed for the last part of a second, and a pinch fires along the aim from
  just before the fingers began to close; if that misses, the target the gun was on most in that time takes the
  shot. A hand that was already sweeping across fires where the gun points now, as before. The pinch itself is now
  the VR Portal engine's shared one (engine 1.21.0), so "Pinch learns" in the home's Tuning applies here too; with an
  older engine the game keeps its own. Each round's record notes how many pinch shots hit and how many the plain aim
  would have hit, so the target range shows the difference. Not yet tried on a phone.
- **1.4.0** (1 Dec 2026): a target range. Tick Target range on the start page (or, in the viewer, look for two
  seconds at the sign off to your right) and the zombies give way to a minute of targets that pop up on the sand. A
  hit scores 100, 60 or 30 by how near the middle it is; a miss costs nothing. Every way of aiming and firing works
  as in the game, so it is practice for the hand gun, and each round's record says how many shots hit and how near
  the middle they fell. 24 checks.
- **1.3.2** (1 Dec 2026): opened from a copy of the VR Portal home too old to follow two hands held apart, the game
  says so in the viewer ("Reload home: 2 guns") instead of quietly showing one gun. Reloading the home page gets
  the current one.
- **1.3.1** (1 Dec 2026): Both hands now works with the hands apart. Only the part of the camera's picture round the
  first hand was being looked at, so a second hand was found only when it was beside the first; each hand is now
  looked for in its own part of the picture, in turn. 21 checks.
- **1.3.0** (30 Nov 2026): "Both hands: two guns" on the start page, to try a gun for each hand; off unless chosen.
  The hand tracking now grades its own guesses and learns from them (how best to follow a moving hand, and how far
  each clue to right or left can be trusted); what it learns is kept on the phone. 20 checks.
- **1.2.3** (30 Nov 2026): the hand is followed by the shared engine's new hand tracks, which keep hold of it from
  one look to the next and decide whether it is the right or the left from the lean of the arm and the hand
  tracker's own label, not only from which side of the picture it is on. Each round's record says which hand held
  the gun and whether the tracker changed its mind.
- **1.2.2** (30 Nov 2026): the gun is held by an arm. A forearm is drawn running back from the gun the way your own
  does, and which hand it is (right or left) is read from the arm's lean rather than from which side of the picture
  the hand is on, so a hand reaching across is not mistaken for the other one. 19 checks.
- **1.2.1** (30 Nov 2026): one gun. A single hand is followed and gives a single gun; a second hand in view does
  nothing. The two-gun part of 1.2.0 is kept in the code, switched off.
- **1.2.0** (30 Nov 2026): the island, and hands as guns. You stand on a small tropical island and the zombies wade
  up out of the sea; what is under the water cannot be hit. Each hand held out in front of the viewer becomes a gun
  with its own crosshair, aimed by that hand and fired by its pinch or by holding its aim on a zombie, and two hands
  give two guns; the hands are followed by the shared engine's two-hand tracking, on the phone. The look is that of
  an early 3-D console: few flat-sided shapes, coarse square-dotted paint, blocky jointed zombies with painted faces,
  now the height of a person. Put right: the engine's own lights were being added to the game's, washing the ground
  out to white; and the ground, drawn as one fan of long pieces, covered the zombies' legs. 18 checks.
- **1.1.0** (30 Nov 2026): rebuilt on the shared VR engine, to the standard of the other games. The picture is
  fitted to the viewer's lenses; the game opens from the VR Portal home and Exit goes back to it; zombies come only
  from in front; holding your aim fires; the magazine reloads by itself; words in the viewer are large enough to
  read; rounds and the best score are kept in the browser and listed on the start page; sound is placed left or
  right of where a thing is. Put right: a counting slip that could stall a wave, a second drawing loop started by
  every restart, the line of figures redrawn every picture, and new shapes and paints made for every zombie. A
  driver plays the game through its rules (13 checks), and they run on GitHub with every push.
- **1.0.0** (30 Nov 2026): first version.

## For developers

One page, `index.html`, with no build step. It loads three.js r128 and `v1/vr-engine.js` from the VR Portal site and
refuses to start, with a plain message, if the engine is missing or too old. The zombie figures are in `models/`
(binary glTF, with their credits), loaded with three.js's own glTF loader and skeleton copier in `vendor/`.

```bash
node .claude/skills/run-zombie-siege/driver.cjs            # plays the game through its rules
node .claude/skills/run-zombie-siege/driver.cjs --inside   # from the VR Portal home's tile (needs ../vr-portal)
```

With the VR-Portal checkout beside this one as `../vr-portal`, the driver uses that copy of the engine, so an engine
change can be tried against the game before it goes live. The numbers that set the feel (how wide the arc is, how
fast zombies walk, how long an aim must be held) are named at the top of the script.

## Credits and licence

Original game by WittyPromethus; rebuilt on the VR Portal engine with Claude by tbirdpower3000 and contributors.
3D by three.js (MIT), including its glTF loader and skeleton utilities (`vendor/`). Zombie figures from the Zombie
Apocalypse Kit by Quaternius (quaternius.com), CC0 1.0 (`models/CREDITS.txt`). Lens figures from Google's Cardboard viewer profile. This project is not affiliated with or
endorsed by Google or any other company whose software or hardware it uses.

Released under the MIT licence (see [LICENSE](LICENSE)); the zombie figures in `models/` are CC0, as their author released them.
