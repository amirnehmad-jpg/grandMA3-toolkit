# grandMA3 facts: masters, executors, pages, MIDI

## Masters, executors, pages
- `ShowData().Masters`: Selected, Grand, Speed (Master 3.n), Playback (Master 4.n), Timing. Playback Masters 41-48 = the group faders; a sequence takes one via `seq:Set("PlaybackMaster", <name>)` (a handle is ignored).
  `Assign Appearance n At Master 4.41` works (screen colour; hardware LED untested). `Learn Master 3.1` = tap tempo, `Master 3.1 At BPM 120`.
- Group masters: Positive / Negative / Scaling / Additive (good as limiters ; a Playback Master scales only its sequences).
- Page children: `page:Children()` (sparse; `page[i]` gives nil). Executor references in page xml are by NAME.
- A MIDI remote cannot take an executor (Cannot Create Object), only objects.
- Executor buttons have press and release functions.
- Executor configuration: `Assign Configuration n At Page 1.101` works ; read back with `ObjectList("Page 1.101")[1]:Get("Config")` (or "ExecutorConfiguration") - `Configuration` / `ExecConfig` read nil.
  A sequence of ANOTHER DataPool goes on an executor with `Assign DataPool 6 Sequence 2 At Page 1.101` (the executor shows `6.7.2`).
- Executor key by Lua: `ObjectList("Page 2.201")[1]:Set("KeyPress","Toggle")`. Layout element: `CustomTextSize` takes any number, MA breaks a word wider than the cell ; `CustomTextAlignmentV "Top"` works.
- `Move Page a At Page b` moves a whole executor page (b must not exist) ; Page 1 comes back empty by itself. Deleting / remaking a sequence empties its executors on every page.
- Executor properties from Lua: `KeyPress` ("Toggle", "Temp", "Flash"), `Encoder` ("Master", "Temp"), `Fader`, `Height` (1 / 2 rows). Command wing: 101-110 + 201-210 buttons, faders 201-210, 301-310 + 401-410 buttons + knobs, X-keys 291-298 / 191-198 ; 291-298 HAVE a knob each (told by the operator, 27 Dec 2026).
- OSC in: `/Fader201` moves the executor of the CURRENT page, `/Key101` presses its key. MIDI remotes take notes / CC only (pitch bend is ignored).
- A second onPC instance on the same PC uses its own configuration (`onpc/config2`, window title `{1}`) and opens its own last show.

- An executor key with a command of its own while the fader keeps its object (Lua `Set`, checked on a physical key, 29 Dec 2026, 2.5.1.1): `KeyPress` "Go+", `KeyUseCustomCommand` true, `KeyAddExecutor` false, `KeyCommand` "..." ; the release the same with `KeyUnpress`, `KeyUnpressUseCustomCommand`, `KeyUnpressAddExecutor`, `KeyUnpressCommand`.
- The second function of a key (MA key held ; Shift on a PC keyboard, from the manual) = the same properties with `MA` in front: `MAKeyPress`, `MAKeyUnpress`, `MAKeyCommand`, `MAEncoder` .. `MAKeyPress` = "Flash" was set and read back (29 Dec 2026), the press itself UNTESTED.
- `Temp On <sequence>` / `Temp Off <sequence>` as commands = hold and release: on while held, the OffCue fade runs at the release (measured on the output, 29 Dec 2026).
- `Go+ Page 1.312` and `Go+ Executor 312` over OSC did nothing on an executor that holds a macro ; `Go+ DataPool d Macro n` does (29 Dec 2026).

## MIDI remotes by command, speed master commands (measured 18 Dec 2026, 2.5.1.1)
- `Store Remote 2.n`, `Assign <object> At Remote 2.n`, then properties `MIDIChannel`, `MIDIIndex` (= note / CC number), `MIDIType` ("Note" / "Control"), `Key`, `Fader`. One key function per remote, no separate release.
- `Key` "Temp" on a sequence = on at note on, off at note off. A helper sequence whose cue command = the press and OffCue command = the release gives two actions on one key (about 35 ms slower than the target itself: 50 vs 17 ms).
- A controller key that latches (note on / note off on alternate presses): the same command in the cue and in the OffCue makes every press count. A second note on without a note off in between is ignored.
- `Temp` off does not go through a later "release" cue: a fade that lives in that cue is skipped.
- `DoubleSpeed`, `HalfSpeed`, `FastSync`, `ReSync` + `Master 3.n` work as commands ; setting them as a remote's `Key` by Lua `Set` read back nil.
- APC40 mkII in its power-up mode (logged): small keys above the faders 48 record arm, 49 S, 50 number = latching ; 66 A|B = three states (note on 1, note on 2, note off).
- APC40 mkII pad colours without a mode change: in the power-up mode `SendMIDI "Note" 1/<pad> <palette 0-127>` lights the RGB pads (checked by eye). The device paints a pad itself on press (green) and release (off), so the colour must be sent again. `SendMIDI` has Note / Control / Program only, no sysex.
- State colours: a 2-cue sequence (TrigType Time 0.1, WrapAround) with `Lua "..."` as the cue command (900 characters were stored whole ; use single quotes inside, `string.char(34)` for a double quote), reading `HasActivePlayback()` of ~40 sequences and sending `SendMIDI`: pad follows within 100 ms, no added key delay, frame gap stays 19 ms.
- Windows 11 with the new MIDI service lets a second program open a MIDI port MA already uses. On Windows 10 the class driver normally allows one program per port (from a driver vendor's page, not tested).
- `Assign Sequence n At Page p.x` on an executor whose configuration is "Double Go" keeps `KeyUnpress` = Go+ : after setting `KeyPress` to Toggle the release would fire again. Read `KeyUnpress` back and clear it (`x:Set("KeyUnpress", "")`) (verified 24 Dec, 2.5.1.1).
- `Toggle Page p.x` works as a command for the key of a Toggle executor (verified 24 Dec).
- Double Go bumps (Go+ on press, Go+ on release) can hang: one lost release and the bump cue stays on while nothing is pressed, another tap ends in the bump cue again. `Off Sequence n` frees it and the next press starts right (seen 24 Dec).
- A 2-row executor (201 with Height 2): the entry of its upper half (301) is there with a name but `Object` = nil. Not an empty key (read 24 Dec).
- A fader as the SIZE of an effect: a sequence with a relative phaser, executor property `Fader` = `Temp` (`exec:Set("Fader", "Temp")`, by command `FaderTemp Page p.x At 50`). Read on the output: the swing is linear with the fader (50 = half), 0 switches the sequence off (27 Dec 2026, 2.5.1.1).
- `Assign Sequence n At Page p.x` on a page that does not exist gave no executor to read: `Store Page p` first (27 Dec 2026).
- `FaderTemp` / a Temp fader starts the cue but does NOT run its cue command (Goto / Go+ does) (27 Dec 2026, 2.5.1.1).
- Master section faders by command: `Assign Master 3.3 At Special 1` ; `ObjectList("Special n")[1].Object`. Special 1 / 2 default to Master / XFade of the selected sequence, 5 = grand master. They live in the user profile (27 Dec 2026).
- onPC 2.5.1.1, 27 Dec 2026: the knobs drawn in the onPC window "Xkeys" (291-298) are not connected: the UI element `XKeysHardwareMiniEncoder` has `Target` = nil (the one of 301 in the Playbacks window has the executor), no ring is drawn for any setting (custom command, Go+, Load, Master) and turning it does nothing, while the same settings work on 301. Hardware X-key knobs with a custom command: UNTESTED.
- A knob that steps through something: `Encoder` "" + `EncoderRightUseCustomCommand` / `EncoderLeftUseCustomCommand` true + `EncoderRightAddExecutor` / `EncoderLeftAddExecutor` false + `EncoderRightCommand` / `EncoderLeftCommand` = the command (set from Lua, 27 Dec 2026). From Lua a console screenshot: `Keyboard(1, "press", "F11")` + release, files in gma3_library/media/images.
