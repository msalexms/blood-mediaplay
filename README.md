<p align="center"><img src=".github/header.svg" alt="blood-mediaplay: Audio and video with the codecs of Windows" width="100%"></p>

# blood-mediaplay

[![CI](https://github.com/msalexms/blood-mediaplay/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-mediaplay/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-mediaplay?color=d3202f)](https://github.com/msalexms/blood-mediaplay/releases) ![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-d3202f) ![Platforms](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)
[![BloodPkg](https://bloodpkg.org/badge/msalexms/blood-mediaplay.svg)](https://bloodpkg.org/pkg/msalexms/blood-mediaplay/)

**Plays audio and video files in Blood programs, with the codecs that Windows already has.**

It drives the media engine of Media Foundation (`IMFMediaEngine`) from Blood, without any C. The sound goes to the speakers by itself, in time with the picture, and the frames of a video are given as 8-bit RGBA, to be drawn where you want in your own window.

## Features

- MP4, MOV, MKV, WebM, AVI, WMV, MP3, WAV, M4A, FLAC, Ogg and whatever else that Windows can open.
- Play, pause, seek, volume, mute and loop.
- Frames of the size that you show, made smaller by Windows.
- One `poll` between frames of the screen, and no threads or callbacks to look after.
- Says why a file can't be played: not there, damaged, protected, or without a codec.

## Install

Requires Blood 0.0.26. With Blood 0.0.23, use [`v0.1.1`](https://github.com/msalexms/blood-mediaplay/tree/v0.1.1); with Blood 0.0.19, [`v0.1.0`](https://github.com/msalexms/blood-mediaplay/tree/v0.1.0). Blood is pre-alpha, so expect this library to change with it.

The engine is made of COM objects, whose methods are called through pointers. Blood only lets the packages of your own workspace do that, so it refuses this one as a `.Git` dependency, in all its versions: have a copy of it beside your program.

```sh
git clone --branch v0.1.2 https://github.com/msalexms/blood-mediaplay mediaplay
```

A `workspace.blood` in the folder where both are says so, here with the program in `app`:

```blood
Workspace { members: ["app", "mediaplay"] }
```

And in the `package.blood` of the program:

```blood
deps: [
    Dep { name: "mediaplay", allow_ffi: true }
]
ffi: Ffi {}
```

`main` has to provide `mediaplay.MediaSys` inside of `std.Unsafe`:

```blood
provide { std.Unsafe } {
    provide { mediaplay.MediaSys } { run() }
}
```

## Quick start

```blood
/// To call once in each frame of the screen: the picture to show, when there is a new one.
fn next_frame(mut player: mediaplay.Player) -> Option<mediaplay.Frame> needs { mediaplay.MediaSys } {
    if player.poll() && player.loaded && player.paused && !player.ended && player.at == 0.0 { player.play() }
    player.take()
}
```

`mediaplay.open("film.mp4")` gives the `Player`.

## Guide

### Opening

`open` comes back at once, and the file stays in pause. Its length and its kind are known when `loaded` is true, some calls of `poll` later. The first frame of a video comes without playing it. If something goes wrong, now or while it plays, `problem` says what.

### While it plays

Call `poll` in each frame of the screen while `is_moving()`, and some times a second otherwise, for the clock. It never waits. It is true when there is something new to show; then `take` gives the frame, if it is that.

### The size of the frames

`fit(side)` sets the largest side, 1920 at first. Copying a frame is what costs the most, so ask for the size that it has on the screen.

### Threads

Call everything from the same thread. If it has no COM apartment yet, `open` makes it a multithreaded one; one that your toolkit prepared is good too.

## API

| API | What it does |
| --- | --- |
| `open(path)` | Opens a file, in pause |
| `Player.poll()` | Reads how it goes; true when there is something new |
| `Player.take()` | The new frame: `w`, `h` and `pixels` |
| `Player.play()`, `Player.pause()`, `Player.seek(seconds)` | Moves through it |
| `Player.set_volume(0..1)`, `Player.set_muted(on)`, `Player.set_looping(on)` | The sound, and starting again at the end |
| `Player.fit(side)` | The largest side of the frames |
| `Player.is_moving()` | Whether to `poll` in each frame of the screen |
| `Player.close()` | Stops and lets go of the file |
| `Player` | `loaded`, `at`, `length`, `paused`, `ended`, `has_video`, `has_audio`, `w`, `h`, `volume`, `muted`, `looping` and `problem` |
| `Problem` | `NoEngine`, `Unreadable`, `Unsupported`, `Damaged`, `Protected` or `System { code }` |

## Platforms

Windows 10 and 11. Editions N need the Media Feature Pack. Elsewhere it compiles, and every file has the problem `NoEngine`. The tests that play run on Windows; CI checks the rest on Linux.

## Limits

- The kinds of file are those of Windows: HEVC and AV1, for example, may need an extension of its store.
- Frames are copied through the memory of the program, which is fine up to full HD.
- No subtitles, and no choice between several tracks of sound.

## Development

```sh
blood test
```

## Related

- [blood-winpdf](https://github.com/msalexms/blood-winpdf): PDF pages, with the engine of Windows.

## Licence

MIT, see [LICENSE](LICENSE).
