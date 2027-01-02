# grandMA3 facts: fixture types, gobo pictures, patch, MVR, 3D

## Fixture types, channel sets, gobo pictures
- CRASH (31 Dec 2026, 2.5.1.1): changing the DMX mode of patched fixtures from Lua (`ChangeDestination "Patch"`, then `f.ModeDirect = mode`) while their dimmer effect was running: worked once (16 -> 8 pixels), took onPC down the second time (8 -> 16), under 0.1 s after the Patch destination. Change modes by hand in the patch, never from a script in a show that matters. Without the Patch destination the mode simply does not change.
- Type of a fixture: `GetSubfixture(idx):Get("FixtureType")` (handle; name matching is unsafe - two types can share a name), mode `tonumber(h:Get("Mode"):match("^(%d+)"))`.
  Types: `Patch().FixtureTypes`.
- Tree: FixtureType -> child "DMXModes" -> mode[modeIdx] -> [1] = DMX channels -> DMXChannel -> LogicalChannel (name = attribute family, e.g. "Gobo1") -> ChannelFunction
  (`Attribute`, `DMXFrom`/`DMXTo` 24 bit, `PhysicalFrom/To`, `ModeMaster`/`ModeFrom`/`ModeTo`, `Wheel`) -> ChannelSet (`name`, `DMXFrom`, `DMXTo`).
- A rotating gobo's channel set name ends with "<>". Restricted function = ModeMaster set and not full range.
- Gobo picture: the channel function's `Wheel` -> slot (match the set name: exact, loose, prefix, same index, number "Gobo 3" -> "G03 (Cross)") -> slot `MediaFileName`
  -> image in `ShowData().MediaPools.Gobos` whose name contains the file's base name; else `slot:Get("Image")`. Put it on an appearance: `ap.Image = imgHandle`.
  MegaPointe: sets "Gobo 1..10" vs slots "G01 (MultiDots)..."; rotating sets "Gobo N - Rotation".
- Not every strobe is on `Shutter1`: blinders in RGB modes (SOL I Blinder 4ch, 2-lite 1ch) have only Dimmer (+ RGB) ; JDC 1 strobes with logical channels
  `StrobeRate` / `StrobeDuration` / `StrobeModeStrobe` per module (Beam / Plate). Read the logical channels before assuming.
- Masters / sub-fixtures: values to a master reach sub-fixtures in Normal mode. Selecting a module's IF group keeps the value on that module. `Down` goes one level.
- Group handle `:Count()` = 0 - count by selecting. `Grid x/y/0` + `Fixture a Fixture b` stores positions; `Fixture N.` = parent + descendants.

## Patch, fixture types, MVR
- Import a library fixture type: `ChangeDestination Root`, `ChangeDestination "ShowData"`, `ChangeDestination "Patch"`, `ChangeDestination "FixtureTypes"`,
  `Import Library "<file from gma3_library/fixturetypes or the MA library>"`, `ChangeDestination Root`. (`Import FixtureType Library ..` fails.)
- Patch from Lua: `Patch()` (= LivePatch; `ShowData().Patch.Stages` is nil). Fixtures `Patch().Stages[1]` child "Fixtures".
  Settable: `PosX/PosY/PosZ`, `RotX/RotY/RotZ`, `FID`, `Patch`, `Mode`, `Layer`. NOT possible: creating fixtures (`Fixtures:Append()` returns nil)
  and changing the type (`Set FixtureType` is silently ignored).
- `AddFixtures({mode=, amount=, fid=, name=, patch={..}})` (in the manual) CRASHED onPC 2.5.1.1 in the one try, called from a Lua command over OSC with the destination on Stage 1 / Fixtures (cause not known). MA restarts with the last SAVED show: save first, or do not use it.
- New rigs therefore come in by MVR (Partial Show Read): real GDTFs in the zip, `GDTFMode` = the mode name, `<Addresses><Address break="0">abs</Address>`
  after `UnitNumber` -> fixtures arrive typed, moded and patched.
- MVR orientation: the 3D camera "Front" looks from -Y, so the audience must be on -Y. An already imported rig turns in place: every fixture
  `PosX=-x, PosY=-y, RotZ+=180`.
- Tilt direction of a type depends on the GDTF and the mount rotation: check in the 3D view, then flip the sign per type in the presets.
- 3D shadows (verified 13 Dec 2026, 2.5.1.1 onPC): Render Quality `Shadow` = Enabled is not enough. The fixture needs `SHADOWQUALITY` > None
  and every object that should block light needs Cast Shadow: `Set Stage 1.2.n Property "CastShadow" "Yes"` (reads back true; scene objects
  imported by MVR came in with it off, so no shadow at all until it was set). Render Quality `Multi LED Beam Mode` = Separated Beams draws a
  beam per emitter: the FPS fell hard with JDC1 + Color Strike lit ; Single Beam Dynamic Gobo keeps the pixel pattern as one beam.
- Fixture `PosX` / `RotX`...: assign numbers (`f.PosX = 1.5`, metres / degrees). `f:Set("PosX", "1.5", undo)` did nothing.
- Fixture gives no light in the 3D though its dimmer is up (seen and fixed 23 Dec 2026, 2.5.1.1). Look in the fixture type for: a Color / Gobo channel function with no wheel or an
  empty one (link a wheel with an "open" slot, set WheelSlotIndex 1) ; `Shutter1` physical range 0..1 with a closed default (1..1 keeps the 3D open, the DMX stays) ;
  no Beam geometry, or BeamType None. The Zoom function's physical range overrides the beam angle of the geometry.
- Edit an existing type: `ChangeDestination Root` / `"ShowData"` / `"Patch"` / `"FixtureTypes"`, edit, `ChangeDestination Root`. Work in a copy of the show and compare the presets before / after.
- A GeometryReference takes `RotY` / `PosZ`: beams of one bar can be spread in the 3D without touching the DMX.
- How the 3D light edits go (Lua, all run and read back 23 Dec 2026, 2.5.1.1). A fixture type's children by `GetClass()`: `Wheels`, `Models`, `Geometries`, `DMXModes`.
  - Open wheel: `wh = wheels:Append()`, `wh.name = "C open"`, `wh:Append().name = "open"` ; then per channel function `fn.Wheel = wh`, `fn:Append()` when it has no set,
    and on each set `s:Set("WHEELSLOTINDEX", "1")`. Default and DMX from / to of the function stayed the same.
  - Shutter: `fn:Set("PHYSICALFROM", "1")` + `PHYSICALTO "1"`. The 3D then shows no strobe for that type.
  - Missing beam: `b = geometry:Append("Beam")`, `b.Model = model`, `b.PosZ = -0.05` (in front of the face), then BEAMTYPE, BEAMANGLE, FIELDANGLE, BEAMRADIUS, LUMINOUSINTENSITY by `Set` with text.
  - Balance between types = `LUMINOUSINTENSITY` + angles of the Beam geometry. Worked by eye in one rig: strobe 60000 at 90 / 120 deg, strobe plate 300000 at 40 / 60, small LED wash 5000.
    LED walls / floor pixels: BEAMTYPE `Glow` + 300, so they shine without throwing a beam.
  - Thin LED bar beams: angle 3 / field 4 / radius 0.02 AND the Zoom function's PHYSICALFROM / TO (3..8), else the zoom wins.
  - Fan: `RotY` on each GeometryReference (15, 7.5, 0, -7.5, -15). Body: models WIDTH / LENGTH / HEIGHT after `Set("DIMENSIONSFOLLOWRATIO", "No")`.
  - Fixtures in a ring, facing outward: angle a from the back: `PosX = r*sin(a)`, `PosY = r*cos(a)`, `RotZ = -a`, tilt in `RotX`.

## GDTF made by hand, pixels with a virtual dimmer (used on a console 31 Dec 2026)
- One template geometry "Pixel", a GeometryReference per pixel with `<Break DMXBreak="1" DMXOffset="1+3*i"/>`, and the DMX channels written once on "Pixel".
- Virtual dimmer: a Dimmer DMXChannel with `Offset=""` on "Pixel", and a Relation per colour: Master = the Dimmer channel, Follower = the colour channel function, `Type="Multiply"`.
- Patched, and both the pixels and the dimmer of each pixel worked.
- With a virtual dimmer and 8 bit colour, a limit on the colour does not make a low fade smoother (same step size, fewer steps). With a real dimmer channel it does (deduction).
- The GDTF folder is a plain zip with `description.xml` in its root.
- A bar hung the wrong way round = a second DMX mode with its own geometry tree: same GeometryReference order, only the `DMXOffset` values reversed.
  Changed in the patch from the normal to the reversed mode (onPC 2.5.1, 2 Jan 2027, 10 pixels with one dimmer each): a running chase carried on, the layout stayed the same, the DMX channels ran in the opposite order.
