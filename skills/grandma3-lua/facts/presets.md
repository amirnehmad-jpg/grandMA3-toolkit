# grandMA3 facts: presets, attributes, phasers, reading the output

## Presets, attributes
- Write a value: `Attribute "<logical channel>" At Absolute Decimal24 <dmx>` (sub-function names like `Gobo2PosRotate` are refused -> logical channel). `Attribute "ColorRGB_R" At Absolute Percent n` reaches fixtures AND cells.
- Store: `Store Preset p.n /Global|/Universal|/Selective /Overwrite`; another fixture type joins with `/Global /Merge`. One Global preset holds several types.
- `Copy Preset a At Preset b /Merge /NoConfirm` with a holding ONE fixture type changes only that type in b ; a running recipe on b follows at once
  (verified 2.5.1.1: per-type "focus sets" copied onto the live zoom presets when a gobo goes out).
  Universal dimmer works across types; Universal ZOOM does NOT (values differ per type) -> zoom Global with every type merged.
- Empty preset check: `GetPresetData(h, false, true)` returns a non-table for an empty preset (AutoCreate / Show Creator can make empty presets).
- Verify a preset by recalling it (`At DataPool 2 Preset p.n` on a group, read the programmer); compare by channel, not by attribute name.
- `Copy [DataPool 1] Preset p.n At DataPool N Preset p.m /Overwrite` works (data identical, MA renames when the name exists).
- `At Gel "book"."gel"` refused only by a group without colour mixing (whole command then reads Failed). `AutoCreate Gel` = Object locked.
- Activation groups drag linked channels into presets (prism rotation brings Prism1/Prism2/Prism2Pos). `Attribute "x" At KnockOut` works but breaks the next write by function name.
- `ToAddr()` of a preset = `DataPool 2.5.<pool>.<no>`.
- Import: `Import DataPool 2 Filter n /File "x.xml" /Path "..." /NoConfirm` (presets the same way).
- Phaser by command: `Step 1`, `Attribute "Dimmer" At 100`, `Step 2`, `Attribute "Dimmer" At 0` ... then `Store Preset p.n /Universal|/Global`. Works for colour and position steps too.
- `At -40 Thru 40` fans the values over the selection (selection order). A fan stored `/Global` collapses (one value per TYPE) -> fans need `/Selective`.
  A Global preset still takes different values per fixture TYPE (e.g. one type with reversed tilt).
- Programmer read-back `GetProgPhaser(..)[i].absolute` is in % of the channel range, not degrees (Tilt 0 deg = 50).
- RGB-only fixtures (no dimmer channel) ignore every dimmer preset: they need a BLACK colour, colour phasers, colour bump sequences.
- Colour of multi-instance fixtures lives in the sub-fixtures: read it with `Fixture N.*` selected, not the master.
- `XYZ_X/Y/Z` attributes are refused when the fixture types have no XYZ ("Failed").
- XYZ vs PanTilt (verified 13 Dec 2026, 2.5.1.1): with XYZ on in a mode (DMX mode prop `XYZ = true`; the PanTilt encoder page then shows a 3rd
  encoder, `PanTiltDistance`), a position preset stored from XYZ values holds ONLY the XYZ virtual channels (XYZ_X/Y/Z/Flip/MArker), no Pan/Tilt.
  Pan/Tilt in the programmer then beats a playback's XYZ: an XYZ pick from a sequence did not move fixtures after a tilt encoder move;
  the same pick as PanTilt did. Convert a preset in place: `ClearAll`, `SelFix Preset p.n` (selects the preset's fixtures),
  `At Preset p.n`, `On FeatureGroup "Position"."PanTilt"` (MA converts: Pan, Tilt, PanTiltDistance active, XYZ gone),
  `Store Preset p.n /Overwrite /Selective /NoConfirm` (name kept ; cues that reference it follow).
- Filters (verified 13 Dec 2026, 2.5.1.1): the default "Only Position" = one rule `Filter n.1.1.1` (FilterRuleCollect > Ruleset > Attributes)
  whose `Attributes` = { {name="Pan", obj=Attribute 2}, {name="Tilt", ...} } ; "Only Color" = ColorRGB_R/G/B/W. A new filter: `Copy Filter 4 At Filter n`,
  then from Lua `rule:Set("Attributes", { { name = "Zoom", obj = ObjectList('Attribute "Zoom"')[1] } })` (a string or a bare handle EMPTIES the
  list ; the command `Set Filter n.1.1.1 Property "Attributes" ...` changes nothing). `Filter n ; Store ...` stores only those attributes, and
  the called filter STAYS selected - call `Filter 1` (All) after.
- What a preset holds: `GetPresetData(h, false, true)` = table keyed by UI channel index ; `GetUIChannel(i)` gives `attr_index` (0-based:
  attribute k in `Attribute k` = attr_index + 1) and `special` (XYZ virtual channels 5, Pan/Tilt 4 here).
- Phaser recipe in a preset (verified 6 Dec, 2.5.1.1): the preset's child of class `PhaserRecipe`, steps in `PhaserRecipeSteps` (per step `Attributes="A: Dimmer"`,
  `RawValueAbs`, `TransX`, `WidthX`, `AccelX "P x%"`, `DecelX`). Recipe props: `PlaybackDirection` Forward / Backward / Alternate (= BOUNCE ; Lua reads 0 / 2),
  `SpeedX` in BPM ("120" reads 2.0 Hz), MAtricks props on the recipe itself (`XGroup`, `XShuffle`, `PhaseFromX` / `PhaseToX`...).
  - Imported from xml, `Measure`, `PlaybackAdaptiveMeasure`, `PlaybackAdaptiveWidth` are NOT taken: set them with `r:Set(...)` after the import.
  - `r:Set("Shape", <shape handle>)` keeps the steps but resets the direction to Forward: set `PlaybackDirection` AFTER the shape.
  - The Chase shape turns Adaptive Measure on: set `PlaybackAdaptiveMeasure "No"` BEFORE `Measure`.
  - Shapes pool names: Sine, Linear, Ramp Up, Ramp Down, Snap, Trapeze, Chase, the "... 1/2" variants ("Ramp Up   1/2" has 3 spaces), Strobe, Circle, Wipe In/Out ...
  - Check a recipe the way it plays: temp sequence, `Assign Preset`, `Cook Sequence n /Merge` (no pop-up), Export Sequence, compare the phaser steps per fixture.
- MA's predefined phasers (Import > Predefined Phasers) land in a preset pool ("All 5" = pool 25 here): Dim Sinus, Strobe, Rnd Strobe, Chase,
  Circle, Eight, Tilt Sin, Pan Sin, Flyout, Rainbow, two-colour phasers ("SeaGreen Blue"...). Usable directly as recipe values.

## Phaser size, mirror, sync
- MAtricks `PhaserTransform` = `Mirror` (Lua: `m:Set("PhaserTransform","Mirror")`) with `XWings 2` + `XGroup 1`, referenced by a recipe line, mirrors a relative phaser per wing: the two halves move opposite (verified 6 Dec 2026, watched in 3D). In the programmer it is `Set UserProfile 1.1.1.1 Property PhaserTransform Mirror`. `MAtricksWings` is not a command in 2.5.1 (Object not found) - set MAtricks properties through Lua.
- Phaser recipe `RawValueRel` is a % of the channel range, not degrees. For degrees give the step a size PRESET (`PhaserRecipeValueSource:Set("Preset", h)`, one step `RelativePhys`, Universal). A running recipe follows when another preset is copied over it (`Copy Preset a At Preset b /Overwrite /NoConfirm`).
- `PhaserTransform` values `Mirror` / `None` ; Mirror flips pan only and needs wings. FastSync = immediate restart, ReSync = gradual ; FastSync on an off sequence does not start it.

## Colour phasers, reading the output (7 Dec 2026, 2.5.1.1)
- READ THE OUTPUT from Lua on onPC: select fixtures, `Store Preset p.n /Output /AllForSelected /Overwrite /NoConfirm` (more than one fixture: add `/Selective`, else only one channel comes back), then `GetPresetData(preset)[GetUIChannelIndex(subfixture, GetAttributeIndex("ColorRGB_R"))][1].absolute`. No entry = nothing plays on that channel.
- `part:Append("PhaserRecipe")` puts a phaser recipe straight into a cue (no preset); steps `r:Children()[1]:Append("PhaserRecipeStep")`, yield ~0.3 s before touching the new step's value source; `valueSource:Set("Preset", h)`, no attribute needed. Group / MAtricks are assigned as on a standard recipe line.
- A value source has an address: `Assign Preset 4.4 At Preset p.n.1.1.<step>.1` or `... At Sequence s Cue c Part 0.<line>.1.<step>.1` (the first verified by command) swaps a step while it runs. `Copy Preset a At Preset slot /Overwrite` does it for every recipe on that slot (0.2 ms).
- A step on a preset of `Specials:Release` fades / snaps to what is underneath and follows it. The sequence underneath needs OffWhenOverridden No, or a fully covering effect switches it off.
- Sequence Priority High over LTP: the LTP sequence below may change, the effect stays and its Release step shows the change. A High sequence started later wins over it and gives it back.
- `pool:Acquire()` makes an empty preset (Create returns nil). Layout `ViewPosScale` reads in %, is set as a factor (divide by 100).
- Shared Data copy (`Assign Sequence a At Sequence b`): its WrapAround is true by default, so it stays on after a last Release cue; `seq:Set("WrapAround", false)`.
- A sequence with 60 phaser-recipe cues imports from xml in ~20 ms (`Import Sequence n /File "x.xml" /Path "dir"`); the cues must be in number order.
- `Cue $A$B$C$D`: MA adds adjacent number variables (four verified). Preset ranges repeat no pool number: `Copy Preset 4.58 Thru 60 At Preset 4.55` (`4.58 Thru 4.60` fails).
- Rainbow: MA's predefined one is a 3-step recipe (R, G, B). Six steps (R Y G C B M) keep every in-between colour at full level.
- Output read-back through `Store Preset .. /Output` disturbs the programmer: only playback values can be tested this way.

## Relative dimmer strobe in recipes (measured 18 Dec 2026, 2.5.1.1)
- Two recipe lines on the same dimmer in one cue part: a RELATIVE phaser line AFTER an absolute line wipes the absolute (dark). The relative line BEFORE the absolute one: both are cooked (100 + 0/-100) and it strobes. Holds with many groups in one cue and with live line edits.
- The other way: cue property `AllowDuplicates` "Yes" + the relative line in Part 1 works too, but only after a new Go (a live edit did not show).
- Phaser recipe `SpeedX` is set in BPM and reads back in Hz ("1200" -> 20.0) ; 1200 BPM is accepted. Measure 2 = 2 beats per loop, so flashes per second = BPM / 120.
- Reading the output: `Store Preset .. /Output /Selective` + export gives one value per fixture. Without `/Selective` it is one universal value. A value of 0 is left out of the file.
- Two sequences whose phasers must stay in phase (pan in one, tilt in the other = a circle) but start at different moments: `part:Set("PhaserSync", true)` on the cue part of both. Read on the output: exact in any order and delay ; without it they drift by the start time (27 Dec 2026, 2.5.1.1).
