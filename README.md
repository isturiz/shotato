# Shotato

Screenshots for macOS, written in [Blood](https://github.com/anomalyco/blood). All of it: there is no
Objective-C or Swift in here.

![A capture with an arrow, a box, hidden text, a note and numbers, and the tool bar below it](docs/capture.png)

> [!WARNING]
> Early development. Blood itself is pre-alpha.

It lives in the menu bar, and these work from any app:

| Shortcut | |
|---|---|
| `⌥⇧X` | captures a portion: drag to select it, or click to take the window below the pointer |
| `⌥⇧F` | captures the whole screen |
| `⌥⇧S` | captures a portion and copies it at once |
| `⌥⇧T` | copies the text in a portion of the screen |
| `⌥⇧H` | shows the history |

The screen freezes, so menus stay open. Draw on the capture, then press `Return` to copy it. `Esc` cancels
at any time, and so does a right click.

| Key | Tool | |
|---|---|---|
| `V` | Move | moves a mark, or the selection; `⌫` removes the mark and a color paints it |
| `A` `L` | Arrow, line | `Shift` keeps them on whole angles |
| `R` `O` | Box, oval | `Shift` makes them square or round |
| `P` `M` | Pen, marker | `Shift` makes them straight |
| `T` | Text | `Return` ends it, `Shift Return` starts a new line |
| `N` | Number | counts by itself |
| `B` | Hide | covers with one color, so nothing below it is left in the picture |

| Key | |
|---|---|
| `F` | selects the whole screen |
| arrow keys | move the mark or the selection, faster with `Shift` |
| `Return`, `⌘C` | copies the picture |
| `⌘S` | saves it as a PNG where macOS puts its screenshots |
| `⌘T` | copies the text in it |
| `⌘Z`, `⇧⌘Z` | undoes and redoes |

It captures the display with the pointer. A window is taken as it's seen, with what covers it.

## History

![The history: a row of the last captures](docs/history.png)

The last 50 captures that you copied or saved are kept. Go through them with the arrow keys or the mouse;
`Return` or a click copies one again, `⌘S` saves it and `⌫` deletes it.

They are files in `~/Library/Application Support/Shotato/History`, a folder that only you can open. What
was hidden in a capture is hidden there too. **Empty History** in the menu deletes them all.

Shotato never uses the network, and macOS reads text on your Mac.

## Build

It needs macOS 14 or later, an Apple silicon Mac, the Xcode Command Line Tools and
[Blood](https://github.com/anomalyco/blood) 0.0.25.

```sh
blood pkg fetch
blood run shotato.bundle.main   # makes build/Shotato.app
open build/Shotato.app
```

Allow Screen Recording when macOS asks, then quit Shotato from its potato in the menu bar and open it
again.

macOS ties that permission to the signature of the app. To keep it from one build to the next, sign with
a certificate of yours, as `security find-identity -v -p codesigning` names it:

```sh
SIGN_ID="Apple Development: …" blood run shotato.bundle.main
```

## License

[MIT](LICENSE)
