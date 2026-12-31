# grandMA3 facts: images, appearances, layouts, views, StartShow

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
- A preset element shows its indicator bar (fixtures running it) only from ~40 px height (seen 14 Dec: 10-30 px show nothing).
- An EMPTY pool slot (e.g. a preset number that holds nothing) cannot be assigned to a layout - check it exists first.
- `CustomTextSize` from Lua takes a NUMBER (32-96 tried, all read back) ; the string "96" gave Default. Verified 27 Dec 2.5.1.1.
- A window can be moved into a stored view through the xml: export the view, change X / Y / W / H of its `ViewWidget`, import to a free number, `Copy View a At View b /Overwrite /NoConfirm`: the view buttons that show b keep working. Verified 27 Dec 2.5.1.1.
- Empty element (frame / title, like StartShow's "XGroup" boxes): `layout:Append()` + PosX/Y/Width/Height + `CustomTextText` + `BorderSize 1`.
- `layout.CanvasAppearance = appearance` (black canvas). A layout in DataPool 1 shows objects of DataPool 2; element object reads "DataPool 2.9.n" (7 Sequences, 9 Macros, 11 MAtricks).
- StartShow's user profile gives new elements its own defaults - reset them (layout_element_defaults.xml of the MA install) before a plugin builds layouts.
- A layout element's `Action` reads back as a number (Go+ 3, Temp 13, Goto 16).
- Deleting a sequence also removes its elements from EVERY layout ; storing the same number again does not bring them back: place them again (19 Dec 2026).
- A sequence that is off has no current cue: with `PreferCueAppearance` its layout button shows MA's striped default picture.
  `Goto Sequence n Cue x` on the cue it held brings the picture back, but runs the cue's command (24 Dec 2026).
- `PosY` of an element reads back unsigned: -880 reads 64656 (65536 based).

## Views, setup, export
- `object:Export(dir, file)` works for View, Appearance, Configuration, Layout, Page, Stage, Group, Timecode; `Import View 99 /File .. /Path .. /NoConfirm`.
- Deleting a layout clears it from every view that shows it, and a new layout on the same number does not come back there (27 Dec 2026, 2.5.1.1). Empty it instead: `for i = L:Count(), 1, -1 do L:Delete(i) end`. Repair: on the `WindowLayoutView` of the view, `e[1]:Set("LAYOUT", DataPool().Layouts[n])`.
- An exported view finds its layouts again when it is imported into the same show (27 Dec 2026).
- View buttons: `Count()` of a screen = the buttons in use, `MaxCount()` = 300 ; assigning above Count works (27 Dec 2026).
- Views: `ObjectList("View 1")` (not in DataPool). View buttons: `CurrentProfile().ScreenConfigurations[1][2][screen][button]:Get("OBJECT")`.
- Windows: `ScreenContents`, X / Y / W / H in half cells (screen = 36 x 20).
- System Monitor shows Lua errors with file + line; Command Line History does not.
- `CopyCrashLog If Drive 1` copies crash logs.

## MA's StartShow
- `MA_StartShow.show` (in the MA install, shared\resource\demoshows): groups Grid 1-8, Linear 19-26, Even 37-44, Odd 55-62, thirds 73-116 ;
  presets colours 4.1-4.15, positions 2.1-2.17, Gobo / Prism Rotate Stop / Left / Right 3.19-21 / 5.23-25 ; appearances 4987-5480 ; Layout 4 'Dimmer Phaser'.
  Export it to xml and read it - never guess its numbers.
- If Speed Master 3.1 was renamed, a sequence's `SpeedMaster` must be set by its current name.
- NEVER run `startshow_import` (deletes library files).
- Layout element property `Action` reads back as a number: 3 = Go+, 8 = Off (24 Dec, 2.5.1.1). Copy it from an element that works: `e:Set("Action", (ref:Get("Action")))`.
- `Export Layout 124 "name.xml" /NoConfirm` writes the layout to `datapools/layouts` of the library (29 Dec 2026, 2.5.1.1).
- An element that does nothing when pressed: `el:Set("Action", 0)` (31 Dec 2026). The text "None" gives the pool default instead.
- `Assign Appearance 0 At ...` makes a new empty appearance every time.
