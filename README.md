# Shotato

Screenshots and screen recordings for macOS, written in [Blood](https://github.com/anomalyco/blood). All of it: there is no
Objective-C or Swift in here.

![A capture with an arrow, a box, hidden text, a note and numbers, and the tool bar below it](docs/capture.png)

> [!WARNING]
> Early development. Blood itself is pre-alpha.

It lives in the menu bar, and these work from any app:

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

All of them can be changed in the settings.

All displays freeze, so menus stay open, and a selection can go from one to another. Draw on the capture, then press `Return` to copy it. `Esc` cancels
at any time, and so does a right click.

| Key | Tool | |
|---|---|---|
| `V` `S` | Move | moves a mark, or the selection; `⌫` removes the mark and a color paints it |
| `A` `L` | Arrow, line | `Shift` keeps them on whole angles |
| `R` `O` | Box, oval | `Shift` makes them square or round |
| `P` `M` | Pen, marker | `Shift` makes them straight |
| `T` | Text | `Return` ends it, `Shift Return` starts a new line |
| `N` | Number | counts by itself |
| `B` | Hide | covers with one color, so nothing below it is left in the picture |

A capture starts with the tool and the color that you drew with last, also after you quit Shotato. The
settings can turn that off, and then it's always a red arrow.

| Key | |
|---|---|
| `F` | selects the display with the pointer; again, all displays |
| `R` | before you select something, takes the area of the last picture |
| arrow keys | move the mark or the selection, faster with `Shift` |
| `Return`, `⌘C` | copies the picture |
| `⌘S` | saves it as a PNG where macOS puts its screenshots |
| `⌘T` | copies the text in it |
| `⌘P` | pins it on the screen |
| `⌘Z`, `⇧⌘Z` | undoes and redoes |

A window is taken as it's seen, with what covers it.

## Long pages

Press `⇧⌘D` and select the part of the window that moves, or use the button in the tool bar. Then scroll
the page down, without haste. A panel shows how tall the picture is by now, and says when you go too fast:
scroll back up a little and it goes on. `Return` copies the result.

What stays in place at the top or the bottom, such as a header, is in the picture once. Pages are joined
only downwards, and up to 30,000 pixels.

## Recordings

<img src="docs/recording.png" width="280" alt="The panel of a recording that has ended, with a frame of it, its length and the buttons to open it, to find it and to copy it">

Press `⌥⇧⌘R` and select as for a capture: drag for a portion, click for a window or an empty place for its
display, or press `F`. A panel beside the selection counts to three, and there you choose what is heard:

<img src="docs/recording-begins.png" width="348" alt="The panel where a recording begins: the count, a switch for the microphone with its level, another for the sound of the Mac, and the buttons to cancel and to record">

`M` turns the microphone on or off and `S` the sound of the Mac, as a click does. The bars move when the
microphone hears, and the panel says so when nobody will be heard. There is no hurry: the count waits while
the pointer is on the panel, and `Return` begins at once. Shotato remembers the choice, which is also in the
settings. macOS asks for the microphone the first time that you turn it on. `Esc` cancels.

While it records, the potato is red, with the time and a microphone beside it, which is crossed out when your
voice isn't recorded. Its menu says why, mutes the microphone and takes it again, and stops, pauses or
discards the recording. The same shortcut stops it too. If you forgot the microphone, the menu goes on with it
in another movie.

It ends as an MP4 file (H.264) beside the saved captures. A panel shows it for a while, and says when there is
no voice in it: drag its picture to where you want the file, or open, find or copy it. macOS opens it with
QuickTime Player, where `⌘T` trims its ends. A discarded recording goes to the Trash.

- What is recorded is a place on one display. A window that moves away isn't followed.
- No window of Shotato is in the movie, not even pinned pictures. The time in the menu bar can't be left out
  by itself, so neither is the menu bar, unless you want it in the settings.
- The settings also have the pointer, a circle where you click, and the count. Without it, a recording begins
  when you press `Return`.
- With both sounds, each has a track of its own. QuickTime Player plays them together, but browsers play only
  the first one, which is the microphone. [Labs](#labs) can put them in one.

The file is written in pieces of two seconds that can be played on their own. If Shotato or the Mac is cut
off, what was recorded up to the last piece is there, and Shotato shows it the next time that it's opened. A
recording ends by itself, and is saved, when the Mac goes to sleep, when macOS stops it, as it does when the
display is unplugged, and when less than 500 MB are left on the disk.

## Pinned pictures

A pinned picture stays above the windows of all apps, on all spaces. Drag it to move it, scroll on it to
change its size, and close it with a double click or `Esc`. A right click has the rest.

## History

![The history: a row of the last captures](docs/history.png)

The last 50 captures that you copied or saved are kept. Go through them with the arrow keys or the mouse;
`Return` or a click copies one again, `⌘S` saves it, `P` pins it and `⌫` deletes it.

They are files in `~/Library/Application Support/Shotato/History`, a folder that only you can open. What
was hidden in a capture is hidden there too. The settings can turn the history off, or empty it.

## Sounds

Shotato makes a short sound when it takes a picture, when it copies one from the history or a text, when it
deletes one, and when a recording ends. They are sounds of macOS, as loud as its alerts, and silent when *Play user interface
sound effects* is off in System Settings. The settings of Shotato can turn them off too.

## Settings

![The settings, with the history, the folder, the recordings and the shortcuts](docs/settings.png)

They are in the menu of the potato. Click a shortcut and press the new keys: `⌫` leaves the command without
any, and `Esc` leaves it as it was. To replace an app that you already use, take the keys away from it
first.

Shotato never uses the network, and macOS reads text and encodes recordings on your Mac.

### Labs

What is being tried is in Labs, in the settings. It's off until you turn it on, and may change or go away.

- **Put the sound of the Mac and the microphone in one track**, for browsers and apps that play only one of
  them. They are joined when the recording ends. The picture is copied as it is. An hour takes about a minute,
  and the panel shows how far it is. The recording with two tracks goes to the Trash only when the new file is
  whole. If that fails, or you quit Shotato before, it stays as it was.

  A voice that is lower than the Mac is brought up, and when that isn't enough the Mac goes down while
  somebody speaks. A voice that was fine isn't touched, and without a voice both stay as loud as they were. It
  can't take away the noise of a room: who is as low as that noise won't be understood.

## Build

It needs macOS 15 or later, an Apple silicon Mac, the Xcode Command Line Tools and
[Blood](https://github.com/anomalyco/blood), in the version that `package.blood` names.

```sh
blood pkg fetch
blood run shotato.bundle.main   # makes build/Shotato.app
open build/Shotato.app
```

Allow Screen Recording when macOS asks, and then open Shotato again. While that permission is missing, the
potato in the menu bar is crossed out. Its menu, and any shortcut that needs to see the screen, help to give
it.

macOS ties that permission to the signature of the app, and takes it away when the signature changes. To keep it from one build to the next, sign with
a certificate of yours, as `security find-identity -v -p codesigning` names it:

```sh
SIGN_ID="Apple Development: …" blood run shotato.bundle.main
```

## License

[MIT](LICENSE)
