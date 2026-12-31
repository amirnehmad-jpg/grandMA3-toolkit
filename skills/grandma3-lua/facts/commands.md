# grandMA3 facts: commands, macros, variables, tags

## Commands, macros, variables
- Macro lines without `DataPool n` resolve in the SELECTED DataPool, even inside a macro of another pool. Start a macro of another pool with `Go+ DataPool 2 Macro n` (`DataPool 2 Macro n` alone = Illegal object). `Call` ignores `If Tag`.
- `... If Tag "T"` filters the target list. No match at all = "Illegal object" pop-up -> keep a "park" object in every list that always carries the tag.
- Tags on macro LINES: `Assign Tag "T" At Macro 1301.2`; switch many lines: `Set Macro a Thru b.* Property "Enabled" "No" If Tag "T"`.
- `$VAR` unquoted expands (also as object number, as the command word: `$CMD DataPool 3 Sequence $N`). Inside quotes: not expanded. Not inside a variable name. Adjacent numeric vars are ADDED (`$A$B` 2100+30).
- `SetUserVariable "X" (prompt?)` opens a text input window (the `( )` syntax). Any macro line with `( text )` asks the same way; Esc in that window stops the whole macro (a cheap "are you sure" before a wipe).
- A macro line "Macro n" (or `Go+ DataPool d Macro n`) does NOT finish n before the caller's next line: n runs after (verified 25 Nov: a sub-macro that set variables, then a line reading them, saw the old values). Chain by calling the next step at the END of the sub-macro.
- A variable can be the command word of a line: `$CL Sequence 26 Cue 3` with CL = "Goto" (LIVE) or "List" (only prints) = a conditional Goto as the FIRST line of a tap, no sub-macro (verified 25 Nov).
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
- Verified 15 Dec (onPC 2.5.1.1): Goto pressed twice = Load ; then an executor key opens the Load pop-up (pick the cue) -
  the way to Load on keys without a knob (e.g. Xkeys 191-198).
  Goto pressed ONCE, executor key, pick the cue = it goes out at once (verified on the console 16 Dec, onPC 2.5.1.1).
- Hardware (15 Dec, seen on the console and in the onPC Xkeys window): the upper Xkey row 291-298 HAS encoders (key + knob,
  like rows 300 / 400) ; the lower row 191-198 is keys only. The manual's Executor Elements page does not say so - do not deny it.
- Verified 15 Dec (onPC 2.5.1.1, fixture sheet Output): Dimmer Absolute 100 from one sequence + a Relative -30 preset from another
  sequence = 70 (relative adds onto the absolute layer). Two RELATIVE values from two sequences on the same fixture do NOT add:
  the last one wins (LTP) - -30 then -50 gave 50, not 20. So a relative strobe over a relative dimmer FX replaces the FX.
- Verified 15 Dec (onPC 2.5.1.1): an executor whose `EncoderRight` / `EncoderLeft` = "Load" loads a cue by turning the encoder ; a global
  `Go+ Loaded` (from a macro / OSC) then moved that sequence to the loaded cue in 31 ms - executor loads and macro loads go in the same frame.
- Measured 15 Dec (onPC 2.5.1.1, OSC): `Load` works on a sequence that is OFF - `Off Sequence n`, `Load Sequence n Cue 4`, then `Go+ Loaded`
  started it on cue 4 (34 ms).
- Measured 15 Dec (onPC 2.5.1.1, OSC): `Load Sequence a Cue x ; Load Sequence b Cue y ; Go+ Loaded` in ONE command line moves nothing
  (the Go does not see the Loads of its own line) ; the loads stay waiting, and a later `Go+ Loaded` alone moved both in the same frame (32 ms).
- Measured 15 Dec: a macro whose line 1 assigns presets into cues (`Assign Preset ... At Sequence n Cue 2 Part 0.1`, 3 sequences, `;` joined)
  reached them in 14 ms when called alone ; the same macro called from line ~4 of another macro (after other `Go+` macro lines): 89 ms (first run 227 ms, a 125 ms freeze).
- Measured 15 Dec: editing a LOADED cue (`Assign Preset ... At Sequence n Cue <the loaded cue> Part 0.1`) cancels the Load - a `Go+ Loaded` after it
  moved nothing. Load AFTER the last edit. `Go+ Loaded ; Assign Preset ... At Sequence m Cue 2 Part 0.1` in one line: the assign reached m in 15 ms
  (look 1), the loaded sequence moved at 32 ms (look 2) - `Go+ Loaded` always showed one frame later than a direct edit.
  With 3 `Copy MAtricks a Thru b At MAtricks c /Overwrite /NoConfirm` in the same line before the go: the same 16 / 31 ms, no freeze
  (whether the go then uses the copied timing was not measured - it reads cue data, not fixture output).
- Ranges: `Part 0.1 Thru 3` works, `Part 0.1 Thru 0.3` = Cannot Create Object. `Sequence a Thru b`, `a + b` work. `Master 4.41 Thru 48` works.
- `Store DataPool N` does not change the selected DataPool. DataPool 128 is reserved.
- `Cook` without an option opens a pop-up - never in a cue command.
- Two `Go+` on the SAME sequence within ~60 ms count as one step (verified 14 Dec 2.5.1.1: cue-command "remote" sequences lost steps). A cue command runs ~1 frame after its cue (~65 ms vs ~30 ms for a direct press).
- A macro with `Wait "Go"` lines on an executor with Double Go: press and release each advance one step - a fast, reliable press/release macro (verified 14 Dec by hand).
- Variables inside an object number after a dot work: `Assign Preset 4.$S1 At ...` takes the preset number from the variable (verified 14 Dec: the cue's recipe named the right presets).

## Tags, cue commands, variables in numbers (7 Dec 2026, 2.5.1.1)
- The `OffCue` command of a sequence runs when it goes off (Off / Toggle): `Sequence n Cue "OffCue" Part 0` (Lua children: 1 OffCue, 2 CueZero, 3 first cue).
- A cue command's `/NoConfirm` reads back as `/NoConfirmation`.
- `If Tag $VAR` and `Assign Tag $VAR At ...` work unquoted ; `If Tag "$VAR"` does not.
- `Copy MAtricks a At MAtricks b /Overwrite` also copies the TAGS: b loses its own (an untagged source wipes them). Put the tag back after the copy.
- `Goto Sequence n Cue $a$b` adds the two values. `Set Sequence n Property "SpeedScale" $VAR` works (Div4 Div2 One Mul2). Go+ / Go- past the end of a no-wrap sequence = Failed, harmless.
- Copying a preset counts up a trailing number in its name (`Pan 40` -> `Pan 41`) ; text after the number (`40 deg`) gets `#2` instead.
- `Assign Group $A$B At ...` adds the two number variables (900 + 98 = Group 998), as with presets.

## Macro speed and button macros (measured 16 Dec 2026, 2.5.1.1)
- The same 11 commands: one macro line with ` ; ` = ~18 ms, 11 macro lines = ~200 ms. One `Go+ Macro` level adds ~16 ms.
- A button macro that another macro rewrites loses a press when two are pressed in the same tick (30 ms apart is fine). State sequences (Cue 1 command = on, OffCue command = off, `Toggle`) do not ; ~50 ms.

## Store / Copy with a tap
- Typed `Store` + tap: empty pool slot -> new sequence ; empty executor -> new sequence AND assigned to it ; existing sequence with several cues -> new cue at the end ;
  a sequence with ONE cue -> MA's own window (Overwrite / Merge / Remove / Release / Create Second Cue).
  `Merge` with an empty programmer leaves NO trace (nothing changes) - ask the user which cue.
- `Store <cue> /Remove` removes the programmer values from a cue; part property `OwnDataPresent` says if the cue holds values.
- Typed `Copy <seq> At` + tap: works on an empty POOL slot (copy named "<name>#2"...), on an empty executor answers OK but assigns NOTHING.
- `Copy MAtricks a At b /Overwrite` keeps recipe references to b but copies a's name -> relabel. Target needs `At DataPool 2 MAtricks b`.
- `Copy Appearance a At b /Overwrite` works.
- Copying a preset inside one DataPool while the original exists: copy gets "#2", relabel only after the original is deleted.
- A macro line with `Enabled` = false can hold a slow Plugin call for a rare second use of the same button (store / play): another macro switches the lines. Playing such a macro stayed at 34-57 ms (24 Dec).
- `Goto`-type "conditional" sub-macro numbers built from two user variables (`Go+ DataPool 2 Macro $A$B`) are ADDED as well (24 Dec).

## Users and profiles from Lua (27 Dec 2026, onPC 2.5.1.1)
- Views, view buttons (`ScreenConfigurations`), special executors (master faders) and the user variables are all inside the user profile: a user with its own profile leaves the others' screens alone.
- `Store UserProfile "X"` (comes with MA's 12 default views), `Store User "X"` (rights Admin, profile 1), then `user:Set("Profile", profileHandle)` ; `Assign UserProfile ... At User` = Illegal object.
- `LogIn "X"` works inside a running script: `CurrentUser()`, `UserVars()`, `SetUserVariable` and later OSC commands are the new user's at once.
- `Copy UserProfile a At UserProfile b` copies the views and buttons but NOT the variables ; an exported profile has an empty `<Variables/>` too. After the copy check both names, `profile:Set("Name", ...)` sets them.
- `Export View 1 /File "name" /NoConfirm` -> `gma3_library/userprofiles/views` ; with a /Path it failed.
- Globals do not carry over between parallel runs of one plugin that loads its code from disk: a lock has to be a user variable.
- A show saved while another user was logged in opened again as `Admin` (seen once, 28 Dec 2026, 2.5.1.1): other views, and `GetVar(UserVars(), ...)` returned nothing. After a load check `CurrentUser().name` first.

## Order inside a macro (27 Dec 2026, onPC 2.5.1.1)
- A macro called in a line (`Go+ Macro 5 ; Assign Appearance 7 At Macro 9`) ran AFTER the rest of that line: what it set won over the command written behind it. Order matters = write the commands out in the line.
- `Macro a + b + c If Tag "T"` in one line plays only the tagged macros: a choice of groups on a page needs no waits and no Lua.

## Traps (28 Dec 2026, onPC 2.5.1.1)
- `Property "Enabled" $VAR` with the text "No" in the variable TOGGLES ; use 0 / 1 in the variable.
- A `Goto` of a picker sequence from another sequence's cue command shows the cue, but the picker's own cue command writes nothing: call macros from the cue command instead.
- A cue command set by hand needs the full form `Go+ DataPool 2 Macro 5 + 6` ; `Macro 5` alone looks in DataPool 1.
- MA removes the space after `;` in front of a `$VAR` when a command is stored: compare read-backs without spaces. It also removes "." from appearance names.
- The macro pool ends at 9999 (31 Dec 2026): `Store Macro 10000` fails.
- MA adds numbers / variables that stand next to each other with `+` in a command.
