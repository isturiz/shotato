<div align="center">

<img src="docs/icon.png" alt="A potato between the corners of a camera's finder" width="128">

# Shotato

**Screenshots and screen recordings for your Mac, with a potato.**

[![test](https://github.com/isturiz/shotato/actions/workflows/test.yml/badge.svg)](https://github.com/isturiz/shotato/actions/workflows/test.yml)
[![release](https://img.shields.io/github/v/release/isturiz/shotato)](https://github.com/isturiz/shotato/releases/latest)
[![license](https://img.shields.io/github/license/isturiz/shotato)](LICENSE)

</div>

Shotato lives in the menu bar. It takes a picture of a portion, a window or the whole screen, and lets you draw on
it before you copy it. It also joins pages that are longer than the screen, copies the text in a picture, and
records the screen with your voice and the sound of the Mac.

![A capture with an arrow, a box, hidden text, a note and numbers, and the tool bar below it](docs/capture.png)

It's written in [Blood](https://github.com/anomalyco/blood), all of it: there is no Objective-C or Swift in here.
The app takes less than a megabyte.

> [!WARNING]
> Early development. Blood itself is pre-alpha.

## Install

It needs macOS 15 or later and an Apple silicon Mac.

```sh
brew install --cask isturiz/tap/shotato
```

Or take the zip of the [latest release](https://github.com/isturiz/shotato/releases/latest) and move the app to
Applications.

Apple hasn't checked this app, so macOS stops it the first time. Allow it in System Settings → Privacy & Security,
with *Open Anyway*, or [build it yourself](#build).

## Permissions

- **Screen Recording**, which every picture and recording needs. macOS asks for it the first time. Allow Shotato,
  and then open it again. macOS may ask again from time to time.
- **Microphone**, only if you want your voice in a recording. macOS asks when you turn it on.

Until it can see the screen, the potato in the menu bar is crossed out. Its menu, and any shortcut that needs the
permission, help to give it.

## Shortcuts

They work from any app, and all of them can be changed in the settings.

| Shortcut | |
|---|---|
| `⇧⌘X` | captures a portion: drag to select it, or click to take the window below the pointer |
| `⇧⌘F` | captures the whole screen |
| `⇧⌘S` | captures a portion and copies it at once |
| `⇧⌘L` | captures the area of the last picture again |
| `⇧⌘D` | captures a page that is longer than the screen, while you scroll it |
| `⇧⌘T` | copies the text in a portion of the screen |
| `⌥⇧⌘R` | records a portion, a window or a display; again, it stops |
| `⇧⌘H` | shows the history |

While Shotato is open, other apps don't get these keys. If you need one of them, such as `⇧⌘S` to save with another
name, change it or take it away in the settings.

## Drawing on a capture

All displays freeze, so menus stay open, and a selection can go from one to another. Draw on it, and then press
`Return` to copy it. `Esc` cancels at any time, and so does a right click.

| Key | Tool | |
|---|---|---|
| `V` `S` | Move | moves a mark, or the selection; `⌫` removes the mark and a color paints it |
| `A` `L` | Arrow, line | `Shift` keeps them on whole angles |
| `R` `O` | Box, oval | `Shift` makes them square or round |
| `P` `M` | Pen, marker | `Shift` makes them straight |
| `T` | Text | `Return` ends it, `Shift Return` starts a new line |
| `N` | Number | counts by itself |
| `B` | Hide | covers with one color, so nothing below it is left in the picture |

| Key | |
|---|---|
| `F` | selects the display with the pointer; again, all displays |
| `R` | before you select something, takes the area of the last picture |
| arrow keys | move the mark or the selection, faster with `Shift` |
| `Return`, `⌘C` | copies the picture |
| `⌘S` | saves it as a PNG where macOS puts its screenshots, or in the folder that you choose |
| `⌘T` | copies the text in it |
| `⌘P` | pins it on the screen |
| `⌘Z`, `⇧⌘Z` | undoes and redoes |

A capture starts with the tool and the color that you drew with last. A window is taken as it's seen, with what
covers it.

## Long pages

Press `⇧⌘D` and select the part of the window that moves, or use the button in the tool bar. Then scroll the page
down, without haste. A panel shows how tall the picture is by now, and says when you go too fast: scroll back up a
little and it goes on. `Return` copies the result.

What stays in place at the top or the bottom, such as a header, is in the picture once. Pages are joined only
downwards, and up to 30,000 pixels.

## Recordings

Press `⌥⇧⌘R` and select as for a capture: drag for a portion, click for a window or an empty place for its display,
or press `F`. A panel beside the selection counts to three, and there you choose what is heard:

<img src="docs/recording-begins.png" width="348" alt="The panel where a recording begins: the count, a switch for the microphone with its level, another for the sound of the Mac, and the buttons to cancel and to record">

`M` turns the microphone on or off and `S` the sound of the Mac, as a click does. The bars move when the microphone
hears, and the panel says so when nobody will be heard. There is no hurry: the count waits while the pointer is on
the panel, and `Return` begins at once. Shotato remembers the choice. `Esc` cancels.

While it records, the potato is red, with the time and a microphone beside it, which is crossed out when your voice
isn't recorded. Its menu says why, mutes the microphone and takes it again, and stops, pauses or discards the
recording. The same shortcut stops it too. If you forgot the microphone, the menu goes on with it in another movie.

<img src="docs/recording.png" width="280" alt="The panel of a recording that has ended, with a frame of it, its length and the buttons to open it, to find it and to copy it">

It ends as an MP4 file (H.264) where your captures are saved. A panel shows it for a while, and says when there is
no voice in it: drag its picture to where you want the file, or open, find or copy it. In QuickTime Player, `⌘T`
trims its ends. A discarded recording goes to the Trash.

- What is recorded is a place on one display. A window that moves away isn't followed.
- No window of Shotato is in the movie, not even pinned pictures. The time in the menu bar can't be left out by
  itself, so neither is the menu bar, unless you want it in the settings.
- Your voice and the sound of the Mac are put in one track when the recording ends, as browsers play only the first
  one. A voice that is lower than the Mac is brought up, and the Mac goes down while somebody speaks if that isn't
  enough. It takes about a minute for an hour. The recording with two tracks then goes to the Trash. The settings
  can turn this off.
- It can't take away the noise of a room: who is as low as that noise won't be understood.

The file is written in pieces of two seconds that can be played on their own. If Shotato or the Mac is cut off, what
was recorded up to the last piece is there, and Shotato shows it the next time that it's opened. A recording ends by
itself, and is saved, when the Mac goes to sleep, when macOS stops it, as it does when the display is unplugged, and
when less than 500 MB are left on the disk.

## Pinned pictures

A pinned picture stays above the windows of all apps, on all spaces. Drag it to move it, scroll on it to change its
size, and close it with a double click or `Esc`. A right click has the rest.

## History

![The history: a row of the last captures](docs/history.png)

The last 50 captures that you copied or saved are kept. Go through them with the arrow keys or the mouse; `Return`
or a click copies one again, `⌘S` saves it, `P` pins it and `⌫` deletes it. The settings can turn the history off,
or empty it.

## Settings

![The settings, with the history, the folder, the recordings and the shortcuts](docs/settings.png)

They are in the menu of the potato. Click a shortcut and press the new keys: `⌫` leaves the command without any, and
`Esc` leaves it as it was.

Shotato speaks English and Spanish, as macOS does.

## Privacy

Shotato never uses the network. macOS reads the text in pictures, finds the voice in recordings and encodes them, all
on your Mac.

This is what it keeps, and nothing else:

- the history, in `~/Library/Application Support/Shotato/History`, a folder that only you can open. What was hidden
  in a capture is hidden there too;
- the settings, in `~/Library/Preferences/io.github.isturiz.shotato.plist`;
- what you save and record, where macOS puts its screenshots or in the folder that you choose.

It listens to the microphone only while it's on for a recording, from the panel where that begins.

To remove all of it, `brew uninstall --zap --cask shotato` moves the app, the history and the settings away, and
leaves what you saved.

## Build

It needs the Xcode Command Line Tools and [Blood](https://github.com/anomalyco/blood), in the version that
`package.blood` names.

```sh
blood pkg fetch
blood run shotato.bundle.main   # makes build/Shotato.app
open build/Shotato.app
```

macOS ties the permissions to the signature of the app, and takes them away when it changes. To keep them from one
build to the next, sign with a certificate of yours, as `security find-identity -p codesigning` names it:

```sh
SIGN_ID="Apple Development: …" blood run shotato.bundle.main
```

## License

[MIT](LICENSE). The app also has parts of the library of Blood in it. Its licences are inside of the app, in
`Contents/Resources/Licenses`.
