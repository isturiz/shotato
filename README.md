# Shotato

Screenshots for macOS, written in [Blood](https://github.com/anomalyco/blood). All of it: there is no
Objective-C or Swift in here.

![A capture with an arrow, a box, hidden text, a note and numbers, and the tool bar below it](docs/capture.png)

> [!WARNING]
> Early development. Blood itself is pre-alpha.

Press `⌥⇧X`. The screen freezes, so menus stay open. Drag to select an area, or click to take the window
below the pointer. Then draw on it, and press `Return` to copy it.

| Key | Tool | |
|---|---|---|
| `V` | Move | moves the selection; its corners and sides always resize it |
| `A` | Arrow | `Shift` keeps it on whole angles |
| `R` | Box | `Shift` makes it square |
| `T` | Text | `Return` ends it, `Shift Return` starts a new line |
| `N` | Number | counts by itself |
| `B` | Hide | covers with one color, so nothing below it is left in the picture |

| Key | |
|---|---|
| `F` | selects the whole screen |
| `Return`, `⌘C` | copies the picture |
| `⌘S` | saves it as a PNG where macOS puts its screenshots |
| `⌘T` | copies the text in it |
| `⌘Z`, `⇧⌘Z` | undoes and redoes |
| `Esc`, right click | closes, and keeps nothing |

`⌥⇧T` copies text from the screen: select it, and it's on the clipboard. macOS reads it on your Mac, and
Shotato never uses the network.

It captures the display with the pointer. A window is taken as it's seen, with what covers it.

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
