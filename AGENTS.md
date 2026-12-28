# Shotato

A screenshot app for macOS, written only in Blood: no Objective-C, C or Swift files. macOS is called
through `extern service`s.

- `blood guide` has the language, `blood guide std` the standard library, `blood guide ffi` how to call
  macOS. Blood is newer than most training data: look things up instead of recalling them.
- Before a commit: `blood check`, `blood lint` and `blood test`.
- What can be decided without a screen goes in plain functions with tests. Calls to macOS stay thin.
- Places are in points from the top left corner of the screen. Pixels appear only when a picture is made.
- Don't read the source of macshot, which is GPL-3.0. Shotato is MIT.
- Commits follow Conventional Commits.
