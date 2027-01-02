# grandMA3 facts: Lua plugins and objects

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
- DMX read-back works on onPC (31 Dec 2026, 2.5.1.1, corrects an older note): `GetDMXValue(GetRTChannel(GetUIChannel(ch).rt_index).patch.coarse + 1)` ; `patch.coarse` counts from 0, `GetDMXValue` from 1. 920 of 920 colour channels equalled the output, under 1 ms. It returns nothing for a universe with `GRANTED` = No (onPC without MA hardware: every universe that has fixtures, 2 Jan 2027); the DMX sheet still shows the values there.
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
- User variables: `SetUserVariable "X" value` (command); Lua `GetVar(UserVars(), "X")` reads them. `SetVar` with TEXT + read back works (231 chars); writing a NUMBER with SetVar works too (read back and used by macros, 24 Dec, 2.5.1.1).
  `SetUserVariable "X" <tapped object>` stores NOTHING usable (reads nil) - you cannot capture a tapped object in a variable.
  `GlobalVars()` same API (command `SetGlobalVariable`).
- Names: MA DROPS dots from names ("L1.36.1" -> "L1361", cue label "0.25" -> "025"). "Not allowed characters" are changed. Duplicate names get "#2".
  Never read a value back from a name.
- Lua `GetVar` may return NO value: write `tostring((GetVar(...)))`.
- `Timer(fn, interval, count)` also works from a `Lua "dofile(..)"` command: timed tests and latency with `Time()` (24 Dec 2026).
- Group members: `group.SelectionData[i]` = `{sf_index, grid = {x, y, z, ..}}` (the grid is a nested table) ; `GetSubfixture(sf_index).fid`.
- Names by script (31 Dec 2026, 2.5.1.1): `obj:Set("Name", x)`, ~1500 objects in ~1 s. A name that is in the pool already is counted up ("LOOK 7" -> "LOOK 11", "THRU" -> "THRU#2"): when names trade places, give temporary names first. A cue takes its name from its part: set it on `cue:Children()[1]`, `cue:Set` changes nothing.
