# GDTF maker - state

Live: https://amirnehmad-jpg.github.io/grandMA3-toolkit/gdtf-maker/ (served from `main`, so a push to `main` reaches everybody).
Every release raises the number in `<span id="v">`; the orange "new version" line compares it.

## State, 2 Jan 2027: 0.19 is live
- Fixtures with pixels also get a flipped version (pixel addresses reversed, sub-fixture order kept).
  MA3: a second mode "<mode> Flipped" in the same GDTF. MA2: a second file "..._flipped.xml"; the grandMA2 button saves both, a small button saves only the flipped one.
- Code: `turns()`, `flip()`, `mode()` inside `toGDTF()`, `normalise()`, `save2()`.
- Tried in onPC: 10 pixels with one dimmer each, MA3 2.5.1 and MA2 3.9.60.2. Changing to Flipped kept the running chases.
- Browser only: RGB pixels (16 pixel tube), the two downloads from one click (the clicks were caught, no real files).

## Still to check on real devices
- RGB pixels flipped: red on pixel 1 of a 10 x RGB bar moves from channel 1 to 28 (30 = the colours turned round too).
- Both MA2 files really arrive on a phone, iPhone above all.
- iPhone: the parameter list closes after a choice and does not jump open again.
- A fixture without a virtual dimmer does not light up by itself after patching.
- A fixture with two kinds of pixels: channels and selection in the console.
- The "follows the grand master" option really lowers the extra dimmer.
- Saving to a real USB stick.

## Known, not fixed (ask first)
- Filling from text finds only one kind of pixels.
- "Reserved" lines inside a pixel break the automatic pixel detection.
- "Add channel" suggests a channel without counting the calculated pixels.
- An empty last channel makes the fixture one channel short.
- Reopening an MA2 file with 2 pixels and no master: the first pixel lands in the body.
- MA2 names for a 2nd / 3rd dimmer (`DIMMER_2` ..) are our own, not checked against MA2's "Select Attribute" list.
