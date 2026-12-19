# grandMA3 facts verified on a console (onPC 2.5.0.3 and 2.5.1.x)

Only what a probe or a build log showed. "UNTESTED" = never run on a console. When something is not here: probe it.

## Lua plugin basics
- Chunk: `local pluginName, componentName, signalTable, myHandle = select(1, ...)`, `return main` with `main(displayHandle, argument)`.
  `myHandle:Parent().no` = the plugin's pool number (to call itself: `Plugin <no> "arg"` from a macro line).
- File-level locals persist between runs of the same plugin; reset state inside main. Max 200 locals at file level.
- `Cmd(cmd, undo)` is blocking. Long loops: `pcall(coroutine.yield, sec)`; ~60 addresses per command line. `CreateUndo`/`CloseUndo`.
- Every failed `Cmd()` pops up an error on the console. Try values with `h:Set` in pcall instead. Wrap a whole run in `xpcall(fn, debug.traceback)`.
- `GetPath(Enums.PathType.Library)` + `io.open` for logs. A file left open by a run that died stays locked until MA restarts.
- Lua memory: a table of ~650 000 strings (every property of every cue of a big DataPool) = `not enough memory`. Snapshot only what you need.
- Windows: `MessageBox{title, message, commands={{value,name}}, inputs={{name,value}}, states={{name,state}}, selectors=...}`
  -> `.result`, `.inputs[name]`, `.states[name]`. Inputs show alphabetically. `TextInput(title, default)`. `PopupInput{title, caller=displayHandle, items}` returns index AND name (use the name).
- Selection: `SelectionFirst()` / `SelectionNext(idx)` -> `idx, gridX, gridY, gridZ` (PATCH order); `GetSubfixture(idx)`; `:ToAddr()` -> "Fixture 21.3.1".
- `GetDMXValue` returns nil / -1 on onPC: never verify by DMX.
- Programmer read: `GetProgPhaser(GetUIChannelIndex(SelectionFirst(), GetAttributeIndex("Zoom")), false)[1].absolute` (also `absolute_value`, `channel_function`).
- Code that must travel with the show (a console without your files): an imported component's code is stored in the show (manual: InStream = Yes), but files it reads
  with `io.open` / `loadfile` are not. Embed the modules as long strings `[=====[ ... ]=====]` in the ONE component file and `load(src, "@name", "t", env)` them;
  let the disk files win when ALL are present (development), log which was used. Re-import the plugin before going to a console.

- Re-import a plugin by command (verified over OSC, 2.5.1.1): `Delete Plugin n /NoConfirm` then `Import Plugin Library "Name.xml" At Plugin n` - the xml's ComponentLua file is read from the same library folder (local or the selected USB drive) and embedded in the show.

## Objects from Lua
- Children: `parent:Append(class)` (not `Create`): macro line `m:Append()` + `l:Set("Command", c)`; recipe line `part:Append("StandardRecipe")` (no pop-up); empty layout element `layout:Append()`.
- Pool `Create(n)` fails for high numbers -> `Cmd("Store Macro n")` then `pool[n]`.
- Iterate pools with `pool:Ptr(i)` for i = 1..Count, or by number `pool[n]` for n = 1..9999 (a `Ptr(Count)` once came back nil; `pools[i]` on DataPools gave nil).
- Properties: scan `h:PropertyCount()` / `h:PropertyName(i)` for real names, `h:Get(name)` in pcall. Do not guess names.
- `h:HasActivePlayback()` on a sequence works. `ObjectList("Sequence 5")[1]`, `ObjectList("Page 2.111")[1].Object` (what an executor holds).
- User variables: `SetUserVariable "X" value` (command); Lua `GetVar(UserVars(), "X")` reads them. `SetVar` with TEXT + read back works (231 chars); writing a NUMBER with SetVar silently fails (assume).
  `SetUserVariable "X" <tapped object>` stores NOTHING usable (reads nil) - you cannot capture a tapped object in a variable.
  `GlobalVars()` same API (command `SetGlobalVariable`).
- Names: MA DROPS dots from names ("L1.36.1" -> "L1361", cue label "0.25" -> "025"). "Not allowed characters" are changed. Duplicate names get "#2".
  Never read a value back from a name.

## Commands, macros, variables
- Macro lines without `DataPool n` resolve in the SELECTED DataPool, even inside a macro of another pool. Start a macro of another pool with `Go+ DataPool 2 Macro n` (`DataPool 2 Macro n` alone = Illegal object). `Call` ignores `If Tag`.
- `... If Tag "T"` filters the target list. No match at all = "Illegal object" pop-up -> keep a "park" object in every list that always carries the tag.
- Tags on macro LINES: `Assign Tag "T" At Macro 1301.2`; switch many lines: `Set Macro a Thru b.* Property "Enabled" "No" If Tag "T"`.
- `$VAR` unquoted expands (also as object number, as the command word: `$CMD DataPool 3 Sequence $N`). Inside quotes: not expanded. Not inside a variable name. Adjacent numeric vars are ADDED (`$A$B` 2100+30).
- `SetUserVariable "X" (prompt?)` opens a text input window (the `( )` syntax). Any macro line with `( text )` asks the same way; Esc in that window stops the whole macro (a cheap "are you sure" before a wipe).
- A macro line "Macro n" (or `Go+ DataPool d Macro n`) does NOT finish n before the caller's next line: n runs after (verified 25 Nov: a sub-macro that set variables, then a line reading them, saw the old values). Chain by calling the next step at the END of the sub-macro.
- A variable can be the command word of a line: `$DS_CL Sequence 26 Cue 3` with DS_CL = "Goto" (LIVE) or "List" (only prints) = a conditional Goto as the FIRST line of a tap, no sub-macro (verified 25 Nov).
- Every macro line costs time: a Goto after ~25 lines of bookkeeping (appearances, variables, MAtricks copies) came ~0.5 s late in the 3D. Put the Goto first; avoid MAtricks copies on a tap.
- Measured again 13 Dec (onPC, a Lua `coroutine.yield(0.001)` loop looks every ~17 ms): a sub-macro started with `Go+` runs on the NEXT
  macro tick. Line 1 `Go+` -> the sub-macro's line-1 `Goto` moved the cue after 31 ms ; line 4 `Go+` -> its line-1 `Go+ Loaded` after 64 ms.
  So put the time-critical call on line 1 and keep it one macro deep (line 9 + 3 levels deep was ~0.2 s, felt on the console).
- Measured (2.5.1, Lua `CurrentChild()` polled with `coroutine.yield`): a macro runs ~2 lines per frame (~32 ms). One `Goto` line per sequence = the 8th sequence 127 ms late. One line for all: `Goto Sequence 26 + 27 + 34 Cue 3` (or `Goto Cue 3 Sequence 26 + 27`) moves them in the same frame. `If Tag "T"` filters sequences too (`Assign Tag "T" At Sequence n`); keep an always-tagged park sequence (17 empty cues: `Store Sequence n Cue 1 Thru 17` with an empty programmer works).
- Oops takes back the objects of a plugin run (one `CreateUndo`) but NOT user variables set with `SetVar` -> a plugin that remembers objects in a variable must check they still exist.
- A new DataPool comes with an empty Sequence 1 "Default".
- `SetUserVariable "X" At Sequence n Property "SpeedScale"` stores a property in a variable.
- Macro line `Execute` = No (`line:Set("Execute", "No")`): the line is only TYPED into the command line; the next tap on an object completes and runs it, then the macro goes on with the next line. (A plugin macro: line 1 Lua snapshot, line 2 typed `Store`, line 3 Lua finds what the tap made.)
- `Wait` per line: `line:Set("Wait", "0.3")` = the wait comes AFTER that line (verified 6 Dec: line 1 ran at once, line 2 a second later). Line name: `l:Set("Name", ...)`.
- A `Go+` on a macro that is still running (e.g. inside a Wait) is IGNORED - not restarted, not stopped (verified 6 Dec, two taps 0.15 s apart = one run).
  A wait inside a tap's own macro therefore swallows the next tap: put a delayed step in its own small macro.
- `;` commands in one line run in order, and a variable set by one is already read with its NEW value by the next (`SetUserVariable "A" 11 ; Set ... $A` -> 11, verified 6 Dec over OSC).
- Two macros started from one line run side by side: `Macro A ; Macro B` with B one line and A four lines -> B finished before A's last lines (A set PREP, B copied the old PREP to LIVE).
- A macro started from Lua `Cmd("Macro N")` runs asynchronously - wait before reading results.
- Several commands in one line / cue command: ` ; `.
- `Go+ Loaded` fires the FIRST loaded on top (order reversed); `Go+ DataPool N Loaded` does nothing; `Go+ Loaded` with nothing loaded = Illegal object.
- Verified 17 Dec (onPC 2.5.1.1): a sequence's `LOADEDCUE` property (read from Lua) = the loaded cue or nil. A show that was closed and opened again comes back with NOTHING loaded.
- Measured 17 Dec: `Load` on macro line 1 and `Go+ Loaded` on line 2 is not reliable (both lines can run in one frame, the go then misses the load) ; `Wait` 0.04 on line 1 worked 3 of 3, 0.01 / 0.02 did not.
- Verified 15 Dec (Amir, onPC 2.5.1.1): Goto pressed twice = Load ; then an executor key opens the Load pop-up (pick the cue) -
  the way to Load on keys without a knob (e.g. Xkeys 191-198).
  Goto pressed ONCE, executor key, pick the cue = it goes out at once (verified on the console 16 Dec, onPC 2.5.1.1).
- Hardware (Amir, 15 Dec, seen on the console and in the onPC Xkeys window): the upper Xkey row 291-298 HAS encoders (key + knob,
  like rows 300 / 400) ; the lower row 191-198 is keys only. The manual's Executor Elements page does not say so - do not deny it.
- Verified 15 Dec (onPC 2.5.1.1, fixture sheet Output): Dimmer Absolute 100 from one sequence + a Relative -30 preset from another
  sequence = 70 (relative adds onto the absolute layer). Two RELATIVE values from two sequences on the same fixture do NOT add:
  the last one wins (LTP) - -30 then -50 gave 50, not 20. So a relative strobe over a relative dimmer FX replaces the FX.
- Verified 15 Dec (onPC 2.5.1.1): an executor whose `EncoderRight` / `EncoderLeft` = "Load" loads a cue by turning the encoder ; a global
  `Go+ Loaded` (from a macro / OSC) then moved that sequence to the loaded cue in 31 ms - executor loads and macro loads go in the same frame.
- Measured 15 Dec (onPC 2.5.1.1, OSC): `Load` works on a sequence that is OFF - `Off Sequence n`, `Load Sequence n Cue 4`, then `Go+ Loaded`
  started it on cue 4 (34 ms). (An older BuskDFX note said a Load counts only on a running sequence - wrong.)
- Measured 15 Dec (onPC 2.5.1.1, OSC): `Load Sequence a Cue x ; Load Sequence b Cue y ; Go+ Loaded` in ONE command line moves nothing
  (the Go does not see the Loads of its own line) ; the loads stay waiting, and a later `Go+ Loaded` alone moved both in the same frame (32 ms).
- Measured 15 Dec: a macro whose line 1 assigns presets into cues (`Assign Preset ... At Sequence n Cue 2 Part 0.1`, 3 sequences, `;` joined)
  reached them in 14 ms when called alone ;
- Measured 15 Dec: editing a LOADED cue (`Assign Preset ... At Sequence n Cue <the loaded cue> Part 0.1`) cancels the Load - a `Go+ Loaded` after it
  moved nothing. Load AFTER the last edit. `Go+ Loaded ; Assign Preset ... At Sequence m Cue 2 Part 0.1` in one line: the assign reached m in 15 ms
  (look 1), the loaded sequence moved at 32 ms (look 2) - `Go+ Loaded` always showed one frame later than a direct edit.
  With 3 `Copy MAtricks a Thru b At MAtricks c /Overwrite /NoConfirm` in the same line before the go: the same 16 / 31 ms, no freeze
  (whether the go then uses the copied timing was not measured - it reads cue data, not fixture output). the same macro called from line ~4 of another macro (after other `Go+` macro lines): 89 ms (first run 227 ms, a 125 ms freeze).
- Ranges: `Part 0.1 Thru 3` works, `Part 0.1 Thru 0.3` = Cannot Create Object. `Sequence a Thru b`, `a + b` work. `Master 4.41 Thru 48` works.
- `Store DataPool N` does not change the selected DataPool. DataPool 128 is reserved.
- `Cook` without an option opens a pop-up - never in a cue command.
- Two `Go+` on the SAME sequence within ~60 ms count as one step (verified 14 Dec 2.5.1.1: cue-command "remote" sequences lost steps). A cue command runs ~1 frame after its cue (~65 ms vs ~30 ms for a direct press).
- A macro with `Wait "Go"` lines on an executor with Double Go: press and release each advance one step - a fast, reliable press/release macro (verified 14 Dec by hand).
- Variables inside an object number after a dot work: `Assign Preset 4.$S1 At ...` takes the preset number from the variable (verified 14 Dec: the cue's recipe named the right presets).

## Store / Copy with a tap
- Typed `Store` + tap: empty pool slot -> new sequence ; empty executor -> new sequence AND assigned to it ; existing sequence with several cues -> new cue at the end ;
  a sequence with ONE cue -> MA's own window (Overwrite / Merge / Remove / Release / Create Second Cue).
  `Merge` with an empty programmer leaves NO trace (nothing changes) - ask the user which cue.
- `Store <cue> /Remove` removes the programmer values from a cue; part property `OwnDataPresent` says if the cue holds values.
- Typed `Copy <seq> At` + tap: works on an empty POOL slot (copy named "<name>#2"...), on an empty executor answers OK but assigns NOTHING.
- `Copy MAtricks a At b /Overwrite` keeps recipe references to b but copies a's name -> relabel. Target needs `At DataPool 2 MAtricks b`.
- `Copy Appearance a At b /Overwrite` works.
- Copying a preset inside one DataPool while the original exists: copy gets "#2", relabel only after the original is deleted.

## Sequences, cues, recipes
- Bump with Double Go that sticks on Cue 1 after a fast double press: OffCue `TrigType ""` (= No Trigger, `Set Sequence n Cue "OffCue" Property "TrigType" ""`) + `WrapAround` true (verified 14 Dec). Wrap Around is turned off by MA when the OffCue has a trigger.
- Sequence properties by xml name: `AutoStop`, `AutoStart`, `UseExecutorTime`, `MasterGoMode`, `WrapAround`, `RestartMode` ("Current Cue"). `h:Get("AutoStop")` read back nil while the console showed it off.
- Cue `.no` = cue * 1000 (cue 2 -> 2000). CueZero has no 0, the OffCue is the child named "OffCue".
- Cue command = property `Command` on the cue's Part 0 (`ObjectList("Sequence S Cue C Part 0")[1]:Set("Command", c)`), several with ` ; `. Runs on Goto; the OffCue's runs on Off.
  A Goto on a picker from another cue command runs that picker's cue command.
- Recipe line: `Assign Group n / Preset p.n / MAtricks m At Sequence S Cue C Part 0.k`. Lua reads `line:Get("Selection")` (group handle), `Values` (preset), `MAtricks`.
  `Assign Group n At Sequence s Cue 1 Thru Part 0.1` swaps all at once; a running recipe follows.
- Shared Data copy: `Assign Sequence X At Sequence Y` (Y empty) -> Y's cues ARE X's cue objects (`ObjectList("Sequence Y Cue 2")[1] == ObjectList("Sequence X Cue 2")[1]`);
  a change to a cue of X shows in Y; each sequence keeps its own playback (Go / X fader). Deleting Y keeps X's cues. Executors of ONE sequence share its filters -> a copy per fader.
- `Assign World n At Sequence m` sets InputFilter AND OutputFilter; clear the input one with `Set Sequence m Property "InputFilter" ""` (else a store into the cue keeps only
  that world's fixtures). No filter: `Set Sequence m Property "OutputFilter" ""`. A world from a selection with minus: `Group 6 - Group 11 - Group 12`, `Store World n /Overwrite /NoConfirm`
  (verified on the faders: the rest stays on the main fader). World 1 is locked.
- Recipe line on / off: property `Enabled` ("Yes"/"No", reads false) - `ACTIVE` changes but does nothing. A disabled line just stops (no fade).
- `SelectionMode` "Normal" (values reach sub-fixtures) / "Strict" (masters only).
- Recipe lines have their own MAtricks fields; writing cue lines at show time freezes the screen 1-2 s (Total Reference Update) - use MAtricks objects.
- A recipe that references a MAtricks object reacts LIVE to changes of it (prep / live MAtricks split).
- One cue can hold many recipe lines, each with its OWN MAtricks: each line runs with its own delay / fade (verified 2.5.1.1). `Assign ... At Sequence S Cue C`
  into a cue that already has lines appends the next Part 0.k. To freeze a press: copy the live MAtricks to a new number and reference that one.
- MAtricks timing fields: "None" = no value, the fade of an earlier line on the same fixtures can win; an explicit 0 makes the line snap.
- Colours split over fixtures inside one group: recipe lines on the same group with MAtricks `XGroup n` and property `"X" k` (k = 1..n) - line k reaches every n-th fixture. With `XWings 2` on the same MAtricks the order mirrors (1-2-3-3-2-1) ; rotating which preset gets X 1..n moves a colour to the middle.
- `Goto` to a cue uses only that cue's timing (the cues jumped over do not play).
- A group stored from a selection keeps its Selection Grid (MAtricks X/Y work on it as on the grid).
- Sequence props by command: `Priority` "LTP" / "Swap" / "High"..., `OFFWHENOVERRIDDEN` "No", `SpeedScale` Div2 / One / Mul2 (not Half / x2), `SpeedMaster` = the master's current NAME ("Speed1" silently fails after a rename), `PlaybackMaster` = master name via Lua `seq:Set("PlaybackMaster", name)`, `PreferCueAppearance` (Lua), `Wrap` (scan the property names for "WRAP").
- Cue fade: `CueInFade` (also on `Cue "OffCue"`). `TrigType` Follow on the OffCue.
- Release: a recipe line with a `Specials:Release` preset + MAtricks fades back to what is underneath.
- Off When Overridden: a sequence goes off when another takes ALL its attributes.
- Priority order: Super > Swap > Highest > High > LTP > Low. Swap sits above Highest (a Swap sequence beats Highest).
- Building a look sequence from Lua: `Store Sequence S Cue n /Overwrite` with an EMPTY programmer, then per cue `part:Append("StandardRecipe")`
  + `line:Set("Selection", group)`, `Values` (preset handle), MAtricks fields `SPEEDFROMX` (BPM of one phaser cycle), `PHASEFROMX`/`PHASETOX`,
  `XGROUP`, `XBLOCK`, `XWINGS`, `XSHUFFLE`. Alternating odd/even: `XGROUP 2` + phase 0 -> 180. Cue name via `cue:Set("Name", ..)`.
- A bump sequence from the programmer: select, `At Preset p.n`, `Store Sequence S Cue n /Overwrite`; OffCue `CueInFade` = the release fade; `AutoStomp` true.
- A 2-cue sequence that flips by itself (half rig A / half rig B): both cues `TrigType` "Time", `TrigTime` = 60/BPM, the sequence's `WRAPAROUND` true,
  and Tracking off (otherwise cue 1's half keeps running in cue 2).
- Strobes / flashes: NO phase spread across fixtures (0 -> 360 turns a strobe into a chase). Spread phase only for waves and chases.
- Phase spread over N fixtures (verified on 6): a range of exactly 0 -> 360 is divided by N (last = 300) ; any other range by N - 1 (the last gets To exactly).
- MAtricks `Copy a At b /Overwrite` replaces the WHOLE object: a property that is None in a clears it in b (verified 6 Dec on Speed). Copy of a MAtricks onto itself = OK, no change.
- MAtricks `SpeedFromX` / `SpeedToX`: 60 = the speed master's own speed, 120 = twice (Amir). A speed spread drifts the fixtures apart; when the speed is even again
  they KEEP the offset until the cue restarts or a ReSync (verified 6 Dec).
- `ReSync Sequence n` brings a sequence back onto its speed master's beat, only that sequence (also OK on a sequence that does not play). Timing (Amir watched, 6 Dec):
  after `SpeedScale` the ReSync works in the same line ; after a MAtricks SPEED change it must come 0.2 s later (same line / 0.1 s = nothing ; 0.2 / 0.3 s = works).
  A new preset assigned to a running cue (form change) does not drift from the speed master.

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

## Fixture types, channel sets, gobo pictures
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

## Images, appearances, symbols
- Own PNGs: `gma3_library/media/images/<folder>/` + an `.xml` sidecar (`<UserImage FileName="x.png" FilePath="<folder>"/>`).
  Import: `cd Root`, `cd ShowData.MediaPools.Images`, `list lib`, `Import Image "Images".N /File "x.png.xml" /Path "<abs>" /NC`, `cd Root`. Name becomes `[x_png]`.
  Re-import: `Delete Image "Images".N /NoConfirm` first. Make PNGs with PowerShell System.Drawing (128x128, transparent, white).
- MA symbols: `Image 2.<n>` (pool 2 = Symbols), names like `[number_1_white_png]`, files in `gma3_2.5.1\shared\resource\lib_symbols\symbols\` (number_N_white / _black, calculator_white, arrows...).
  Find one: from a known appearance `ap:Get("Image"):Parent()` = the pool, then by name. Set: `ap:Set("Image", handle)` works (read back the name).
- Appearances: `ShowData().Appearances[n]` (global, not DataPool). Props IMAGE, IMAGEMODE ("Stretch"/"Bar"), IMAGER/G/B/ALPHA, BACKR/G/B/ALPHA. `h.Image = handle`, `h.BackR = 0..255` from Lua.
- A group's own appearance (`Assign Appearance n At Group g`): `DataPool().Groups[g]:Get("appearance")` = the handle, nil when none ; read its BackR/G/B to reuse the colour.
  `Assign Appearance "Name" At Macro a + b If Tag "T"` (by name or number). `Set Appearance a Property "Color" At Appearance b` copies only the image tint.
  Tags work on appearances. Setting `el.appearance` of a LAYOUT ELEMENT from Lua did not work: use `Assign Appearance n At Layout L.<i>`.
- A sequence on a layout shows its own appearance while off, the cue's while on when `PreferCueAppearance` = true (per-cue pictures: beat / width / speed pickers).
- Custom text over a picture appearance is unreadable; text-only button at size 12 is readable.
- MA's StartShow appearances can be used by name: "Dimmer Phaser XGroup 2" / "... 2 Active" (white / black number symbols), "Dimmer Phaser XGroup 0", "... INPUT" (calculator). Read their properties from Lua before using them.

## Layouts
- `Store Layout N`, `Assign Macro M At Layout N` -> new element = `layout[layout:Count()]`. Props `PosX`, `PosY` (bottom edge, Y grows UP -> negative rows), `Width`, `Height`,
  `CustomTextText` / `CustomTextSize` / `CustomTextAlignmentH/V` ("Center") / `CustomTextColor`, `VisibilityObjectName`, `VisibilityBar`, `VisibilityIndicatorBar`, `VisibilityBorder`, `BorderSize`, `BorderColor` "RRGGBBFF", `Action`.
- Sequence element `Action` "Goto" (reads back a number) -> tapping opens the Goto list; "Go+" works too. `Set Layout 104.1 Thru n Property "Action" "Goto"/"Load"`.
- Preset element `Action` "None" as TEXT does not take (stays `<Object: PoolDefault>`, no error - a `pcall` hides it): set the NUMBER 0 (reads back None). Verified 14 Dec 2.5.1.1.
- Two elements at the same place: the later one is normally drawn on top, but MA sometimes drew a PRESET over the macro placed after it, and the press went to the preset (seen 14 Dec, one button, cause unknown). Do not stack a pressable macro exactly over a preset element.
- A preset element shows its indicator bar (fixtures running it) only from ~40 px height (Amir 14 Dec: 10-30 px show nothing).
- An EMPTY pool slot (e.g. a preset number that holds nothing) cannot be assigned to a layout - check it exists first.
- Empty element (frame / title, like StartShow's "XGroup" boxes): `layout:Append()` + PosX/Y/Width/Height + `CustomTextText` + `BorderSize 1`.
- `layout.CanvasAppearance = appearance` (black canvas). A layout in DataPool 1 shows objects of DataPool 2; element object reads "DataPool 2.9.n" (7 Sequences, 9 Macros, 11 MAtricks).
- StartShow's user profile gives new elements its own defaults - reset them (layout_element_defaults.xml of the MA install) before a plugin builds layouts.

## Masters, executors, pages, MIDI
- `ShowData().Masters`: Selected, Grand, Speed (Master 3.n), Playback (Master 4.n), Timing. Playback Masters 41-48 = the group faders; a sequence takes one via `seq:Set("PlaybackMaster", <name>)` (a handle is ignored).
  `Assign Appearance n At Master 4.41` works (screen colour; hardware LED untested). `Learn Master 3.1` = tap tempo, `Master 3.1 At BPM 120`.
- Group masters: Positive / Negative / Scaling / Additive (good as limiters ; a Playback Master scales only its sequences).
- Page children: `page:Children()` (sparse; `page[i]` gives nil). Executor references in page xml are by NAME.
- A MIDI remote cannot take an executor (Cannot Create Object), only objects.
- Executor buttons have press and release functions.
- Executor configuration: `Assign Configuration n At Page 1.101` works ; read back with `ObjectList("Page 1.101")[1]:Get("Config")` (or "ExecutorConfiguration") - `Configuration` / `ExecConfig` read nil.
  A sequence of ANOTHER DataPool goes on an executor with `Assign DataPool 6 Sequence 2 At Page 1.101` (the executor shows `6.7.2`).

## Patch, fixture types, MVR
- Import a library fixture type: `ChangeDestination Root`, `ChangeDestination "ShowData"`, `ChangeDestination "Patch"`, `ChangeDestination "FixtureTypes"`,
  `Import Library "<file from gma3_library/fixturetypes or the MA library>"`, `ChangeDestination Root`. (`Import FixtureType Library ..` fails.)
- Patch from Lua: `Patch()` (= LivePatch; `ShowData().Patch.Stages` is nil). Fixtures `Patch().Stages[1]` child "Fixtures".
  Settable: `PosX/PosY/PosZ`, `RotX/RotY/RotZ`, `FID`, `Patch`, `Mode`, `Layer`. NOT possible: creating fixtures (`Fixtures:Append()` returns nil)
  and changing the type (`Set FixtureType` is silently ignored).
- New rigs therefore come in by MVR (Partial Show Read): real GDTFs in the zip, `GDTFMode` = the mode name, `<Addresses><Address break="0">abs</Address>`
  after `UnitNumber` -> fixtures arrive typed, moded and patched.
- MVR orientation: the 3D camera "Front" looks from -Y, so the audience must be on -Y. An already imported rig turns in place: every fixture
  `PosX=-x, PosY=-y, RotZ+=180`.
- Tilt direction of a type depends on the GDTF and the mount rotation: check in the 3D view, then flip the sign per type in the presets.
- 3D shadows (verified 13 Dec 2026, 2.5.1.1 onPC): Render Quality `Shadow` = Enabled is not enough. The fixture needs `SHADOWQUALITY` > None
  and every object that should block light needs Cast Shadow: `Set Stage 1.2.n Property "CastShadow" "Yes"` (reads back true; scene objects
  imported by MVR came in with it off, so no shadow at all until it was set). Render Quality `Multi LED Beam Mode` = Separated Beams draws a
  beam per emitter: the FPS fell hard with JDC1 + Color Strike lit (Amir) ; Single Beam Dynamic Gobo keeps the pixel pattern as one beam.

## Timecode, sound
- Sound: file + sidecar `<GMA3 DataVersion="2.5.1.1"><Sound FileName="x.mp3"/></GMA3>` in `gma3_library/media/sounds`,
  `Import Sound 1 /File "x.mp3.xml" /Path "<dir>" /NoConfirm` -> `ShowData().MediaPools.Sounds[1]` (DURATION read-back), rename with `:Set("Name", ..)`.
- Timecode: `Store Timecode n` + `Label`. Tree: Timecode -> TrackGroup -> Track (`tg:Append("Track")`, `Set("Target", seqOrSound)`) -> TimeRange
  -> CmdSubTrack (`range:Append("CmdSubTrack")`) -> CmdEvent (`sub:Append("CmdEvent")`: `Time`, `Name`, `Token` "Goto" / "Temp",
  `Status` "On"/"Off" for Temp press / release, `CueDestination` = cue handle).
- The TimeRange exists only after the run that created the track -> build scripts run TWICE. A sound track = a track whose Target is the Sound.
- Remove events: `sub:Delete(i)` from the end. Length: `tc:Set("Duration", "163")` (a STRING; a number set it to 0). `Store Timecode` also makes an empty "Track 1".
- A Temp that starts a cue with Trig Time keeps running the follow-on cues (self-flipping sequence works from timecode).

## Lyrics / song analysis (outside MA)
- Word timestamps of a sung Hebrew song: faster-whisper `large-v3-turbo`, CPU int8, `language="he"`, `word_timestamps=True`, an `initial_prompt`
  with the made-up words. Decode the mp3 with ffmpeg to 16 kHz float yourself (faster-whisper's PyAV call can break). Spoken countdowns get lost.

## Views, setup, export
- `object:Export(dir, file)` works for View, Appearance, Configuration, Layout, Page, Stage, Group, Timecode; `Import View 99 /File .. /Path .. /NoConfirm`.
- Views: `ObjectList("View 1")` (not in DataPool). View buttons: `CurrentProfile().ScreenConfigurations[1][2][screen][button]:Get("OBJECT")`.
- Windows: `ScreenContents`, X / Y / W / H in half cells (screen = 36 x 20).
- System Monitor shows Lua errors with file + line; Command Line History does not.
- `CopyCrashLog If Drive 1` copies crash logs.

## Videos, Bitmaps (2.5.1.1, verified playing)
- Video: file + sidecar `<Video FileName="x.webm"/>` in `gma3_library/media/videos`, then `Import Video n /File "x.webm.xml" /Path "<dir>" /NoConfirm`
  (works directly, no cd). Pool = `ShowData().MediaPools.Videos`. Third-party software must be on in the EULA for playback.
- Bitmap pool = `DataPool().GeneratorTypes.Bitmaps`; `Store Bitmap n` creates one. Children: `BitmapConfigs` -> `BitmapConfig`
  (CONTENT = video handle via `:Set`, WIDTH, HEIGHT, INTERPOLATE, ALPHA, CONTENTMODE None/Clip/Wrap, CONTROLX/Y/ZOOM/ASPECT/ROTATE, COLORR/G/B)
  and `BitmapChannels` (default: Dimmer<-Intensity, Dimmer VirtualDimmer<-Const, ColorRGB_R/G/B<-Red/Green/Blue).
- The canvas maps onto the SELECTION GRID of the selection (no layout, no bitmap fixture as in MA2). Apply: `Group n` then `At Bitmap m`.

## Remote control over OSC (verified 2.5.1.1 onPC)
- OSC commands run as the OSC user (here Guest: a macro's USER reads Guest). Deduction: per-user state such as the SELECTED pool object is that user's, not the operator's (`Select Preset 2.1` over OSC changed nothing on Admin's screen, 14 Dec).
- `GetDMXValue` / `GetDMXUniverse` return nil on onPC 2.5.1.1 (no DMX read-back from Lua).
MA3 has no telnet. Command lines go in over OSC, answers come back from a Lua plugin.
- Quick read-only probe with no plugin (verified 6 Dec): send `Lua "local o=io.open('C:/.../gma3_library/x.txt','w') o:write(tostring(DataPool().MAtricks[1]:Get('SpeedFromX'))) o:close()"`
  and read the file (single quotes inside ; `Cmd(...)` inside returns "OK" / the error, no pop-up). A macro needs `Go+ DataPool 2 Macro n` from the command line.
- Setup (the USER does it - remote-access setting). `Menu -> In & Out -> OSC`: Enable Input + Output, interface Loopback (127.0.0.1).
  Line 1: `127.0.0.1` UDP `8000`, Receive Command = Yes, everything else No. Line 2: `127.0.0.1` UDP `8001`, Send Command = Yes, everything else No.
  Never Send / Send Command on the receive line (it loops back).
- **The station must be in a session** (Network menu, MA-Net interface Loopback, IdleMaster). Standalone opens NO OSC socket. Preferred IP must be current.
- Check (no command needed): `Get-NetUDPEndpoint` / `netstat -ano -p udp` shows `0.0.0.0:8000` owned by app_gma3.
- Send: `/cmd,s,<command line>`. No command-line feedback comes back. MA binds `0.0.0.0:<port>` for EVERY line, so the listener binds
  `127.0.0.1:8001` with ReuseAddress.
- Answer from Lua: `Cmd('SendOSC 2 "/bp,s,<text>"')` (2 = the OSC line number; no commas, no quotes in the text). Big results go to a file in `gma3_library`.
- Pattern: a loader plugin imported ONCE runs scripts from disk with `loadfile`; Claude writes the script, triggers `Plugin "<loader>" "run <name> osc"`,
  the script writes its log, then SendOSC says done. The script only answers over OSC when the argument holds `osc` (manual runs skip it).
- Run the sender in-process in PowerShell (`& .\ma3osc.ps1 -Command '...'`); through `powershell -File` the inner double quotes get lost.
- Read-only commands freely; anything that changes the show: ask the user first. Never while the user runs a show. Before a show: Receive Command = No.
- Answers can lag: wait ~3 s after a command before reading the reply / a value it changed. Never test while the user presses on the console (the presses mix).
- Selecting sub-fixtures (instances) by command: `Fixture 201.2 + Fixture 201.3` works (repeat the keyword); `Fixture 201.2 + 201.3` and `Fixture 201.2 Thru 208.2` select nothing (2.5.1.1, verified by storing a group and counting its items).
  A group of main fixtures selects only the mains: GetUIChannelIndex finds no colour channels when the colour lives in the parts (JDC1: .1 Beam = Dimmer, .2 Plate + .3 Background = RGB).
- `Import Group n /File "x.xml" /Path "<dir>" /NoConfirm` builds a group with grid positions from a hand-written xml
  (`<Group Name=..><SelectionData Size=N><Item IDType="0" ID="31.4" X="3" Y="0" Z="0"/>`; no Guid needed).

## MA's StartShow
- `MA_StartShow.show` (in the MA install, shared\resource\demoshows): groups Grid 1-8, Linear 19-26, Even 37-44, Odd 55-62, thirds 73-116 ;
  presets colours 4.1-4.15, positions 2.1-2.17, Gobo / Prism Rotate Stop / Left / Right 3.19-21 / 5.23-25 ; appearances 4987-5480 ; Layout 4 'Dimmer Phaser'.
  Export it to xml and read it - never guess its numbers.
- If Speed Master 3.1 was renamed, a sequence's `SpeedMaster` must be set by its current name.
- NEVER run `startshow_import` (deletes library files).

- MAtricks `PhaserTransform` = `Mirror` (Lua: `m:Set("PhaserTransform","Mirror")`) with `XWings 2` + `XGroup 1`, referenced by a recipe line, mirrors a relative phaser per wing: the two halves move opposite (verified 6 Dec 2026, Amir watched). In the programmer it is `Set UserProfile 1.1.1.1 Property PhaserTransform Mirror`. `MAtricksWings` is not a command in 2.5.1 (Object not found) - set MAtricks properties through Lua.

## Phasers, tags, cue commands - verified 7 Dec 2026 (2.5.1.1)
- Phaser recipe `RawValueRel` is a % of the channel range, not degrees. For degrees give the step a size PRESET (`PhaserRecipeValueSource:Set("Preset", h)`, one step `RelativePhys`, Universal). A running recipe follows when another preset is copied over it (`Copy Preset a At Preset b /Overwrite /NoConfirm`).
- `PhaserTransform` values `Mirror` / `None` ; Mirror flips pan only and needs wings. FastSync = immediate restart, ReSync = gradual ; FastSync on an off sequence does not start it.
- The `OffCue` command of a sequence runs when it goes off (Off / Toggle): `Sequence n Cue "OffCue" Part 0` (Lua children: 1 OffCue, 2 CueZero, 3 first cue).
- A cue command's `/NoConfirm` reads back as `/NoConfirmation`.
- `If Tag $VAR` and `Assign Tag $VAR At ...` work unquoted ; `If Tag "$VAR"` does not.
- `Copy MAtricks a At MAtricks b /Overwrite` also copies the TAGS: b loses its own (an untagged source wipes them). Put the tag back after the copy.
- `Goto Sequence n Cue $a$b` adds the two values. `Set Sequence n Property "SpeedScale" $VAR` works (Div4 Div2 One Mul2). Go+ / Go- past the end of a no-wrap sequence = Failed, harmless.
- Copying a preset counts up a trailing number in its name (`Pan 40` -> `Pan 41`) ; text after the number (`40 deg`) gets `#2` instead.
- Executor key by Lua: `ObjectList("Page 2.201")[1]:Set("KeyPress","Toggle")`. Layout element: `CustomTextSize` takes any number, MA breaks a word wider than the cell ; `CustomTextAlignmentV "Top"` works.
- Lua `GetVar` may return NO value: write `tostring((GetVar(...)))`.
- `LoadShow "x" /NoSave` sent over OSC opened a save prompt on the user's screen: never switch shows remotely without asking.

## Colour phasers, reading the output - verified 7 Dec 2026 (2.5.1.1)
- READ THE OUTPUT from Lua on onPC: select fixtures, `Store Preset p.n /Output /AllForSelected /Overwrite /NoConfirm`, then `GetPresetData(preset)[GetUIChannelIndex(subfixture, GetAttributeIndex("ColorRGB_R"))][1].absolute`. No entry = nothing plays on that channel.
- `part:Append("PhaserRecipe")` puts a phaser recipe straight into a cue (no preset); steps `r:Children()[1]:Append("PhaserRecipeStep")`, yield ~0.3 s before touching the new step's value source; `valueSource:Set("Preset", h)`, no attribute needed. Group / MAtricks are assigned as on a standard recipe line.
- A value source has an address: `Assign Preset 4.4 At Preset p.n.1.1.<step>.1` or `... At Sequence s Cue c Part 0.<line>.1.<step>.1` (the first verified by command) swaps a step while it runs. `Copy Preset a At Preset slot /Overwrite` does it for every recipe on that slot (0.2 ms).
- A step on a preset of `Specials:Release` fades / snaps to what is underneath and follows it. The sequence underneath needs OffWhenOverridden No, or a fully covering effect switches it off.
- Sequence Priority High over LTP: the LTP sequence below may change, the effect stays and its Release step shows the change. A High sequence started later wins over it and gives it back.
- `pool:Acquire()` makes an empty preset (Create returns nil). Layout `ViewPosScale` reads in %, is set as a factor (divide by 100).
- Shared Data copy (`Assign Sequence a At Sequence b`): its WrapAround is true by default, so it stays on after a last Release cue; `seq:Set("WrapAround", false)`.
- A sequence with 60 phaser-recipe cues imports from xml in ~20 ms (`Import Sequence n /File "x.xml" /Path "dir"`); the cues must be in number order.
- `Cue $A$B$C$D`: MA adds adjacent number variables (four verified). Preset ranges repeat no pool number: `Copy Preset 4.58 Thru 60 At Preset 4.55` (`4.58 Thru 4.60` fails).
- Rainbow: MA's predefined one is a 3-step recipe (R, G, B). Six steps (R Y G C B M) keep every in-between colour at full level.

## Executor pages, fixture places, rate - verified 8 Dec 2026 (2.5.1.1 onPC)
- `Move Page a At Page b` moves a whole executor page (b must not exist) ; Page 1 comes back empty by itself. Deleting / remaking a sequence empties its executors on every page.
- Executor properties from Lua: `KeyPress` ("Toggle", "Temp", "Flash"), `Encoder` ("Master", "Temp"), `Fader`, `Height` (1 / 2 rows). Command wing: 101-110 + 201-210 buttons, faders 201-210, 301-310 + 401-410 buttons + knobs, X-keys 291-298 / 191-198.
- A sequence's `RateMaster` takes a SPEED master's current name (like `SpeedMaster`): cues with Trig Time then run at BPM / 60 of their time.
- `Set Sequence s Cue 1 Thru 3 Part 0.k Property "Enabled" "No"` switches recipe line k in all the cues. A range of lines (`Part 0.1 Thru 0.3`) = "Cannot Create Object": one command per line.
- Fixture `PosX` / `RotX`...: assign numbers (`f.PosX = 1.5`, metres / degrees). `f:Set("PosX", "1.5", undo)` did nothing.
- A layout element's `Action` reads back as a number (Go+ 3, Temp 13, Goto 16).
- Deleting a sequence also removes its elements from EVERY layout ; storing the same number again does not bring them back: place them again (19 Dec 2026).
- A sequence that is off has no current cue: with `PreferCueAppearance` its layout button shows MA's striped default picture.
- OSC in: `/Fader201` moves the executor of the CURRENT page, `/Key101` presses its key. MIDI remotes take notes / CC only (pitch bend is ignored).
- A second onPC instance on the same PC uses its own configuration (`onpc/config2`, window title `{1}`) and opens its own last show.

## Relative dimmer FX, bumps, recipe switching - measured 16 Dec 2026 (2.5.1.1 onPC, output read back)
- An absolute bump (even Priority High) does NOT mask a relative phaser of another sequence: bump 100 + relative wave 0..-100 = 0..100. `AutoStomp "Yes"` on the bump sequence = solid 100, the phaser comes back after it.
- Negative relative dimmer never lights a fixture whose base is 0, but clips when its size is above the base. An absolute phaser on a Temp fader does light it.
- Temp faders of two relative sequences on one fixture crossfade (the later one takes over), they do not add.
- Group master (Positive or Scaling, one group) multiplies: base 40 x master 60 = 24. It scales a relative FX proportionally, and it also limits bumps (Super / Swap / HTP too). A second group in Additive mode did not get past it.
- A Playback Master scales the size of a relative phaser ; the same master on base + FX sequence = a proportional effect.
- Recipe `Enabled` / preset / XGroup changes on a running sequence keep the phase (within ~3 deg). `Property "Enabled" "Toggle"` = Illegal value.
- Changing a group's content (`Store Group n /Overwrite`) moves running recipes to the new fixtures by itself, no Cook.
- The same 11 commands: one macro line with ` ; ` = ~18 ms, 11 macro lines = ~200 ms. One `Go+ Macro` level adds ~16 ms.
- A button macro that another macro rewrites loses a press when two are pressed in the same tick (30 ms apart is fine). State sequences (Cue 1 command = on, OffCue command = off, `Toggle`) do not ; ~50 ms.
- Output read-back through `Store Preset .. /Output` disturbs the programmer: only playback values can be tested this way.
- `LoadShow "x"` over OSC right after a `SaveShow` (nothing unsaved) loads without a prompt ; with unsaved changes `/Save` did not load.
- Toggle and Load (RestartMode "Current Cue", commands over OSC): `Toggle` with nothing loaded = off, again = on, same cue. `Load Sequence n Cue x` then `Toggle` = goes to cue x, both when the sequence runs (it does not go off) and when it is off. So Toggle key + Load encoder = show / hide + pick on one executor.
- A cue name loses `^` (`Label ... Cue 3 "Tilt ^"` reads back `Tilt `): use another sign.
- Put a picker sequence on a cue WITHOUT running its command: blank the cue Command (Lua `Set`), `Goto` the cue, wait ~0.15 s (`coroutine.yield`), put the command back (verified 2.5.1, 112 lists, nothing ran).

## Relative dimmer strobe in recipes - measured 18 Dec 2026 (2.5.1.1 onPC)
- Two recipe lines on the same dimmer in one cue part: a RELATIVE phaser line AFTER an absolute line wipes the absolute (dark). The relative line BEFORE the absolute one: both are cooked (100 + 0/-100) and it strobes. Holds with many groups in one cue and with live line edits.
- The other way: cue property `AllowDuplicates` "Yes" + the relative line in Part 1 works too, but only after a new Go (a live edit did not show).
- Phaser recipe `SpeedX` is set in BPM and reads back in Hz ("1200" -> 20.0) ; 1200 BPM is accepted. Measure 2 = 2 beats per loop, so flashes per second = BPM / 120.
- Reading the output: `Store Preset .. /Output /Selective` + export gives one value per fixture. Without `/Selective` it is one universal value. A value of 0 is left out of the file.

## Master + instance dimmers (Air 5 Fan: 501 + 501.1-5, each with its own Dimmer) - measured 18 Dec 2026 (2.5.1.1 onPC)
- A dimmer value on the masters' group (SelectionMode Normal) reaches the instance dimmers too. A value on instances only leaves the master where it is.
- FX inside the fixture with the master open: recipe line 1 = the phaser on the instances' group, line 2 (after it) = the masters at 100 with the line property `SelectionMode` "Strict" -> master 100, instances keep the FX.
- `Assign Group $A$B At ...` adds the two number variables (900 + 98 = Group 998), as with presets.
- A group with a grid by command: `Grid x/y/0`, `Fixture 501.1`, ... then `Store Group n`.
- A new sequence has `OffWhenOverridden` Yes: another sequence that takes all its values switches it off for good (a bump by On / Goto ; Temp and Flash did not).

## MIDI remotes by command, speed master commands - measured 18 Dec 2026 (2.5.1.1 onPC)
- `Store Remote 2.n`, `Assign <object> At Remote 2.n`, then properties `MIDIChannel`, `MIDIIndex` (= note / CC number), `MIDIType` ("Note" / "Control"), `Key`, `Fader`. One key function per remote, no separate release.
- `Key` "Temp" on a sequence = on at note on, off at note off. A helper sequence whose cue command = the press and OffCue command = the release gives two actions on one key (about 35 ms slower than the target itself: 50 vs 17 ms).
- A controller key that latches (note on / note off on alternate presses): the same command in the cue and in the OffCue makes every press count. A second note on without a note off in between is ignored.
- `Temp` off does not go through a later "release" cue: a fade that lives in that cue is skipped.
- `DoubleSpeed`, `HalfSpeed`, `FastSync`, `ReSync` + `Master 3.n` work as commands ; setting them as a remote's `Key` by Lua `Set` read back nil.
- Replace a plugin inside a show: `Delete Plugin n /NoConfirm`, then `Import Plugin Library "file.xml" At Plugin n`.
- APC40 mkII in its power-up mode (logged): small keys above the faders 48 record arm, 49 S, 50 number = latching ; 66 A|B = three states (note on 1, note on 2, note off).
- APC40 mkII pad colours without a mode change: in the power-up mode `SendMIDI "Note" 1/<pad> <palette 0-127>` lights the RGB pads (checked by eye). The device paints a pad itself on press (green) and release (off), so the colour must be sent again. `SendMIDI` has Note / Control / Program only, no sysex.
- State colours: a 2-cue sequence (TrigType Time 0.1, WrapAround) with `Lua "..."` as the cue command (900 characters were stored whole ; use single quotes inside, `string.char(34)` for a double quote), reading `HasActivePlayback()` of ~40 sequences and sending `SendMIDI`: pad follows within 100 ms, no added key delay, frame gap stays 19 ms.
- Windows 11 with the new MIDI service lets a second program open a MIDI port MA already uses. On Windows 10 the class driver normally allows one program per port (from a driver vendor's page, not tested).
