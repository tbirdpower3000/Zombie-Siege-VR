# Working in Zombie Siege VR

This game is one of tbirdpower3000's VR projects and follows the house rules in the VR-Portal repository's
`CLAUDE.md` (the engine it is built on). The ones that matter most here:

- The owner is not a programmer: plain words, few questions, working results. Nothing is "tested on a phone" unless
  the owner did it; the driver is a desktop browser.
- Every change bumps `VERSION` in `index.html` and adds to the README's version list.
- Before a push: `node .claude/skills/run-zombie-siege/driver.cjs` must pass; a new check must be seen to fail with
  the fix taken out; the push is a command of its own; read GitHub's result after.
- The game loads `v1/vr-engine.js` live from the VR-Portal site. If it needs something new from the engine, the
  engine is pushed first.
- Hands: the engine's camera, two-hand finder and hand cursors (the parts Fruit Slicer uses); inside the home they
  are the home's, lent. The driver's hand checks use VR-Portal's stand-in hand (`../vr-portal/tests/fake-hands-v2.mjs`).
- Flat ground under the player is laid in rings of small pieces, never one fan of long ones (it drew over nearer things).
- Zombies come from in front only, words in the viewer are 2.3 degrees tall or more, and nothing new is made for
  each picture: keep it so.
- Original work only: do not copy a specific existing game's name, characters, art or levels.
