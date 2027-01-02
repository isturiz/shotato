# Shotato

An app for macOS that takes screenshots and records the screen, written only in Blood: no Objective-C, C or
Swift files. macOS is called through `extern service`s.

- `blood guide` has the language, `blood guide std` the standard library, `blood guide ffi` how to call
  macOS. Blood is newer than most training data: look things up instead of recalling them.
- Before a commit: `blood check src`, `blood lint FILE` for what changed, `blood test src` and `blood run
  shotato.rehearsal.main`, which goes through a capture with real events in a hidden window. A `blood
  check` without `src`, or `blood lint src`, complains about 7 functions of the `objc` package that
  aren't used here, and so does linting some of the files.
- `blood run shotato.rehearsal.main -- --film` records a window of its own, and nothing else, for what CI can't
  do: it needs the permission to see the screen. Never record the screen of the user to test: `roll` in the
  rehearsal is the only way to record there, and refuses anything but the window of the test.
- Frames and sounds for tests are invented in `band.blood`, and need neither a screen nor a microphone. Never
  turn the real microphone on to test, as whoever is beside the Mac would be heard.
- All tracks of a film get something all the time, if only silence: the pieces of the file wait for all of
  them, and without that nothing would be safe on the disk.
- How loud the voice and the Mac are in a mix is decided in `balance.blood`, from figures. What was tried to
  choose them: voices 0 to 20 dB lower than music, speech and alerts, in quiet and noisy rooms.
- `blood run shotato.probe.main -- FILE.png` draws a made-up capture, to see changes in how it looks.
- The version of Shotato is written only in `package.blood`. It's an early alpha, so it stays in 0.1: each
  change to the app raises the last number, 0.1.1, 0.1.2 and so on. Another minor version is up to the user.
- For a release: `SIGN_ID=… blood run shotato.bundle.main -- --zip` makes the file that goes to GitHub, and its
  sum goes to the cask in `isturiz/homebrew-tap`. `.github/workflows/published.yml` tries that file on the
  oldest macOS that the app supports, also while the release is a draft.
- The version of Blood is written only in `package.blood` and `package.lock`. `.github/workflows/upgrade.yml`
  opens a pull request when there's a new one, and merges it if nothing else changes and the tests pass.
- Pictures for the README have their text in English.
- State lives in the main loop. A callback of macOS only posts an event for it (`tell`).
- What can be decided without a screen goes in plain functions with tests. Calls to macOS stay thin.
- Places are in points from the top left corner of the screen. Pixels appear only when a picture is made.
- Don't read the source of macshot, which is GPL-3.0. Shotato is MIT.
- Commits follow Conventional Commits.
