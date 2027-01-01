# Shotato

Screenshots for macOS, written in [Blood](https://github.com/anomalyco/blood). All of it: there is no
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

Shotato makes a short sound when it takes a picture, when it copies one from the history or a text, and
when it deletes one. They are sounds of macOS, as loud as its alerts, and silent when *Play user interface
sound effects* is off in System Settings. The settings of Shotato can turn them off too.

## Settings

![The settings, with the history, the folder and the shortcuts](docs/settings.png)

They are in the menu of the potato. Click a shortcut and press the new keys: `⌫` leaves the command without
any, and `Esc` leaves it as it was. To replace an app that you already use, take the keys away from it
first.

Shotato never uses the network, and macOS reads text on your Mac.

## Build

It needs macOS 14 or later, an Apple silicon Mac, the Xcode Command Line Tools and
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
