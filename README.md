# Zombie Siege VR

Hold a small tropical island against zombies wading up out of the sea, in VR, for a phone in a Google Cardboard
viewer, played in the browser. They come from in front of you. Aim by looking, or hold your hands out: each hand
becomes a gun, and two hands give you two.

**[Play Zombie Siege VR](https://tbirdpower3000.github.io/Zombie-Siege-VR/)** · [Privacy](PRIVACY.md) · [Safety and disclaimer](DISCLAIMER.md) · [VR Portal](https://github.com/tbirdpower3000/VR-Portal)

Nothing to install and no account. The game is built on the shared [VR Portal engine](https://github.com/tbirdpower3000/VR-Portal)
(two-eyed view, lens correction, head tracking, hand tracking, sound) and also opens from the VR Portal home screen
without leaving the viewer. The camera is used only to find your hands, on the phone, and only if you leave "Use
your hands" on.

> **Status:** version 1.2.0. Checked in a desktop browser; not yet confirmed on a phone in a viewer.

## Play

Open <https://tbirdpower3000.github.io/Zombie-Siege-VR/> on the phone, press **Start**, allow motion if asked, turn
the phone sideways and put it in the viewer.

- **Aim** by looking: the crosshair is the middle of your view.
- **Hands as guns:** with "Use your hands" and "Your hands are guns" on, hold a hand out in front of the viewer and
  a gun appears for it, with its own crosshair, aimed by moving that hand. Hold out both hands for two guns. Touch
  thumb to index finger to fire that hand's gun; a gun's crosshair held on a zombie fires by itself too. Both guns
  draw on the one magazine. With "Your hands are guns" off, a pinch fires where you are looking.
- **Fire** by keeping the crosshair on a zombie for a moment (a ring fills, then it fires), or with the viewer's
  button, which is a tap on the screen. "Hold your aim to fire" can be switched off on the start page.
- **Zombies** start out in the sea, under the water, and wade up the beach from in front, within about sixty degrees
  either side, so there is no need to turn round. The part of one still under the water cannot be hit. One takes two
  hits at first and more in later waves.
- **Waves:** clear a wave to start the next. Each has more zombies and they come faster. A cleared wave gives twelve
  rounds and ten health.
- **Reloading** happens by itself when the magazine of twelve is empty, and takes a little over a second.
- **A zombie that reaches you** costs health. At nothing, the round ends; look at the board, or fire, to play again.
- On a computer: drag to look, click or press Space to fire, R to reload.

## Versions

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
refuses to start, with a plain message, if the engine is missing or too old.

```bash
node .claude/skills/run-zombie-siege/driver.cjs            # plays the game through its rules
node .claude/skills/run-zombie-siege/driver.cjs --inside   # from the VR Portal home's tile (needs ../vr-portal)
```

With the VR-Portal checkout beside this one as `../vr-portal`, the driver uses that copy of the engine, so an engine
change can be tried against the game before it goes live. The numbers that set the feel (how wide the arc is, how
fast zombies walk, how long an aim must be held) are named at the top of the script.

## Credits and licence

Original game by WittyPromethus; rebuilt on the VR Portal engine with Claude by tbirdpower3000 and contributors.
3D by three.js (MIT). Lens figures from Google's Cardboard viewer profile. This project is not affiliated with or
endorsed by Google or any other company whose software or hardware it uses.

Released under the MIT licence (see [LICENSE](LICENSE)).
