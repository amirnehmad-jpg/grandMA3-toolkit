# grandMA3 facts: timecode, sound, video, bitmaps, lyrics

## Timecode, sound
- Sound: file + sidecar `<GMA3 DataVersion="2.5.1.1"><Sound FileName="x.mp3"/></GMA3>` in `gma3_library/media/sounds`,
  `Import Sound 1 /File "x.mp3.xml" /Path "<dir>" /NoConfirm` -> `ShowData().MediaPools.Sounds[1]` (DURATION read-back), rename with `:Set("Name", ..)`.
- Timecode: `Store Timecode n` + `Label`. Tree: Timecode -> TrackGroup -> Track (`tg:Append("Track")`, `Set("Target", seqOrSound)`) -> TimeRange
  -> CmdSubTrack (`range:Append("CmdSubTrack")`) -> CmdEvent (`sub:Append("CmdEvent")`: `Time`, `Name`, `Token` "Goto" / "Temp",
  `Status` "On"/"Off" for Temp press / release, `CueDestination` = cue handle).
- The TimeRange exists only after the run that created the track -> build scripts run TWICE. A sound track = a track whose Target is the Sound.
- Remove events: `sub:Delete(i)` from the end. Length: `tc:Set("Duration", "163")` (a STRING; a number set it to 0). `Store Timecode` also makes an empty "Track 1".
- A Temp that starts a cue with Trig Time keeps running the follow-on cues (self-flipping sequence works from timecode).

## Videos, Bitmaps (2.5.1.1, verified playing)
- Video: file + sidecar `<Video FileName="x.webm"/>` in `gma3_library/media/videos`, then `Import Video n /File "x.webm.xml" /Path "<dir>" /NoConfirm`
  (works directly, no cd). Pool = `ShowData().MediaPools.Videos`. Third-party software must be on in the EULA for playback.
- Bitmap pool = `DataPool().GeneratorTypes.Bitmaps`; `Store Bitmap n` creates one. Children: `BitmapConfigs` -> `BitmapConfig`
  (CONTENT = video handle via `:Set`, WIDTH, HEIGHT, INTERPOLATE, ALPHA, CONTENTMODE None/Clip/Wrap, CONTROLX/Y/ZOOM/ASPECT/ROTATE, COLORR/G/B)
  and `BitmapChannels` (default: Dimmer<-Intensity, Dimmer VirtualDimmer<-Const, ColorRGB_R/G/B<-Red/Green/Blue).
- The canvas maps onto the SELECTION GRID of the selection (no layout, no bitmap fixture as in MA2). Apply: `Group n` then `At Bitmap m`.

## Lyrics / song analysis (outside MA)
- Word timestamps of a sung Hebrew song: faster-whisper `large-v3-turbo`, CPU int8, `language="he"`, `word_timestamps=True`, an `initial_prompt`
  with the made-up words. Decode the mp3 with ffmpeg to 16 kHz float yourself (faster-whisper's PyAV call can break). Spoken countdowns get lost.
