# Waffle Audio Track Splitter

**Splits one long MP3 — a full-album rip or a DJ mix — into separate per-track MP3s, using a pasted tracklist.**

You know how someone uploads a whole album to YouTube, and a commenter drops the track times and names underneath? Waffle turns exactly that into individual MP3 files: point it at an MP3, paste the tracklist, and it cuts one file per track with FFmpeg.

![Waffle Audio Track Splitter screenshot](https://katianie.com/images/WaffleAudioTrackSplitter.png)

### 📖 Download

- **[Download (Windows)](https://katianie.com/Install/WaffleAudioTrackSplitter.zip)** — a packaged build (bundles FFmpeg).
- More on my [portfolio](https://katianie.com).

## How it works

The tracklist is one line per track, `<start time> <track name>`:

```
0:00 Intro
3:24 First Song
7:15 Another One
```

- **Parse.** `TrackTextParser` splits each line into a track name and a start timestamp, producing parallel lists.
- **Measure.** `AudioSplitter` converts each `hh:mm:ss` start into seconds and derives each track's length from the next track's start. The final track has no "next", so it calls **ffprobe** to read the source file's total duration.
- **Cut.** For each track it builds an **ffmpeg** command (`-ss <start> -t <length>`) and runs `ffmpeg.exe` via `Process.Start`, writing `<track name>.mp3` beside the source file and advancing a progress bar as each finishes.

The C# app is a thin GUI, tracklist parser, and command generator; FFmpeg and FFprobe do the actual audio work.

## Requirements

Needs **`ffmpeg.exe`** and **`ffprobe.exe`** on your `PATH` or sitting next to the executable. They are **not** included in this repository — FFmpeg's full Windows builds are GPL-licensed, so download them from [ffmpeg.org](https://ffmpeg.org/download.html) and drop them in. (The packaged download above bundles them for convenience.)

## Building

Open `WaffleAudioTrackSplitter.sln` in Visual Studio and build. Targets **.NET Framework 4.6.1**; no NuGet packages — just the BCL, plus the two external FFmpeg executables at runtime.

## License

Released under the [MIT License](LICENSE). FFmpeg, if you add it, is licensed separately under its own terms.

---

*Waffle Audio Track Splitter is written and maintained by Eddie O'Hagan.*
