# grandMA3 facts: sequences, cues, recipes, MAtricks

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
- MAtricks `SpeedFromX` / `SpeedToX`: 60 = the speed master's own speed, 120 = twice. A speed spread drifts the fixtures apart; when the speed is even again
  they KEEP the offset until the cue restarts or a ReSync (verified 6 Dec).
- `ReSync Sequence n` brings a sequence back onto its speed master's beat, only that sequence (also OK on a sequence that does not play). Timing (watched, 6 Dec):
  after `SpeedScale` the ReSync works in the same line ; after a MAtricks SPEED change it must come 0.2 s later (same line / 0.1 s = nothing ; 0.2 / 0.3 s = works).
  A new preset assigned to a running cue (form change) does not drift from the speed master.
- A sequence's `RateMaster` takes a SPEED master's current name (like `SpeedMaster`): cues with Trig Time then run at BPM / 60 of their time.
- `Set Sequence s Cue 1 Thru 3 Part 0.k Property "Enabled" "No"` switches recipe line k in all the cues. A range of lines (`Part 0.1 Thru 0.3`) = "Cannot Create Object": one command per line.

## Relative dimmer FX, bumps, recipe switching (measured 16 Dec 2026, output read back)
- An absolute bump (even Priority High) does NOT mask a relative phaser of another sequence: bump 100 + relative wave 0..-100 = 0..100. `AutoStomp "Yes"` on the bump sequence = solid 100, the phaser comes back after it.
- Negative relative dimmer never lights a fixture whose base is 0, but clips when its size is above the base. An absolute phaser on a Temp fader does light it.
- Temp faders of two relative sequences on one fixture crossfade (the later one takes over), they do not add.
- Group master (Positive or Scaling, one group) multiplies: base 40 x master 60 = 24. It scales a relative FX proportionally, and it also limits bumps (Super / Swap / HTP too). A second group in Additive mode did not get past it.
- A Playback Master scales the size of a relative phaser ; the same master on base + FX sequence = a proportional effect.
- Recipe `Enabled` / preset / XGroup changes on a running sequence keep the phase (within ~3 deg). `Property "Enabled" "Toggle"` = Illegal value.
- Changing a group's content (`Store Group n /Overwrite`) moves running recipes to the new fixtures by itself, no Cook.
- Toggle and Load (RestartMode "Current Cue", commands over OSC): `Toggle` with nothing loaded = off, again = on, same cue. `Load Sequence n Cue x` then `Toggle` = goes to cue x, both when the sequence runs (it does not go off) and when it is off. So Toggle key + Load encoder = show / hide + pick on one executor.
- A cue name loses `^` (`Label ... Cue 3 "Tilt ^"` reads back `Tilt `): use another sign.
- Put a picker sequence on a cue WITHOUT running its command: blank the cue Command (Lua `Set`), `Goto` the cue, wait ~0.15 s (`coroutine.yield`), put the command back (verified 2.5.1, 112 lists, nothing ran).

## Master + instance dimmers (Air 5 Fan: 501 + 501.1-5, each with its own Dimmer; measured 18 Dec 2026)
- A dimmer value on the masters' group (SelectionMode Normal) reaches the instance dimmers too. A value on instances only leaves the master where it is.
- FX inside the fixture with the master open: recipe line 1 = the phaser on the instances' group, line 2 (after it) = the masters at 100 with the line property `SelectionMode` "Strict" -> master 100, instances keep the FX.
- A fixture whose parts have dimmers and the main has none (a strobe with beam / plate / background): a dimmer value, a phaser or a colour on the whole fixtures reaches every part, in step (27 Dec 2026, output read back).
- Hide one kind of part while an effect runs on the whole fixture: a group of those parts, `Set Group n Property "Mode" "Scaling"`, `FaderMaster Group n At 0`. Steady values and absolute phasers go dark, the other parts keep running ; At 50 = half (27 Dec 2026).
- A group with a grid by command: `Grid x/y/0`, `Fixture 501.1`, ... then `Store Group n`.
- A new sequence has `OffWhenOverridden` Yes: another sequence that takes all its values switches it off for good (a bump by On / Goto ; Temp and Flash did not).
- MAtricks phase: the output phase of a fixture = its X phase + its Y phase. An offset (a "clock") written to both axes counts twice: keep it on one axis only (proven on the output, 24 Dec, 2.5.1.1).
- Fades by command (31 Dec 2026, output read back): `Goto Sequence s Cue n Fade t` and `Off Sequence s Fade t` fade. A recipe changed in the same cue fades too when the `Assign` and the `Goto` stand in ONE line.
- `Assign Configuration n` on an executor resets its KeyPress and drops a custom key command: set the key after it.
