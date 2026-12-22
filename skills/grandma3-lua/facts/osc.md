# grandMA3 facts: remote control over OSC

## Remote control over OSC (verified 2.5.1.1 onPC)
MA3 has no telnet. Command lines go in over OSC, answers come back from a Lua plugin.
- OSC commands run as the OSC user (here Guest: a macro's USER reads Guest). Deduction: per-user state such as the SELECTED pool object is that user's, not the operator's (`Select Preset 2.1` over OSC changed nothing on the operator's screen, 14 Dec).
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
- `LoadShow "x" /NoSave` sent over OSC opened a save prompt on the user's screen: never switch shows remotely without asking.
- `LoadShow "x"` over OSC right after a `SaveShow` (nothing unsaved) loads without a prompt ; with unsaved changes `/Save` did not load.
