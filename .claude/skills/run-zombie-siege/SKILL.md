---
name: run-zombie-siege
description: Run, drive, test and screenshot Zombie Siege VR (the Cardboard VR game in this repo). Use when asked to run or start the game, play a round, take a screenshot of it, check a change works, or check that it opens from the VR Portal home.
---

# Run Zombie Siege VR

```bash
node .claude/skills/run-zombie-siege/driver.cjs [--out DIR]     # plays the game through its rules: 19 checks, three pictures (the hand checks need ../vr-portal)
node .claude/skills/run-zombie-siege/driver.cjs --inside        # from the VR Portal home's tile; needs ../vr-portal
```

Run it from the repository's root. It serves the page itself and exits 1 if a check fails or the page had an error.
With the VR-Portal checkout beside this one as `../vr-portal` it uses that copy of the engine; otherwise the site's.

For checks, the page offers `window.__zombie`: the state `S`, `look(rightDeg, upDeg)`, `spawnAt(rightDeg, metres)`,
`fire()`, `press()`, `reload()`, `aimed()`, `clearField()`, `newRound()`.

Zombies are figures used again and again: when one is stopped its figure is handed to the next. Count stops
(`S.kills`), never look for one figure in the list.

The driver is a desktop browser. Nothing it shows was tried on a phone: only the owner does that.

House rules are VR-Portal's (`CLAUDE.md` there): every change bumps `VERSION` and the README's version list; a new
check must be seen to fail without the fix; push only what the driver passes, and read GitHub's result after.
