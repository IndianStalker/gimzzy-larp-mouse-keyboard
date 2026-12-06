# Mouse and keyboard fixes for the GIMZZY larp build 2.0.0

**This is a modified version of the GIMZZY build of larp (2.0.0).** All of GIMZZY's work, credits and
notices are kept unchanged (`COPYRIGHT-GIMZZY.txt`, `CREDITS*.txt`, `README.md`). The changes below were
made on 6 December 2026 and are licensed, like the rest, under the GNU GPL version 3 or later.
The first commit of this repository is GIMZZY's 2.0.0 source exactly as shared; each fix is its own
commit on top, so `git diff` against that first commit shows everything that changed.

No game files are included. You need your own copy of the game.

## What it fixes

### 1. Stealing a car: the right half of the dial would not move

The hot-wiring dial reads the controller's two sticks. WASD turned the left half, but nothing turned the
right half: the shipped `bindings.ini` binds no key to the right stick (the arrow keys are the D-pad),
and in the world the mouse only moves the camera.

- **I, J, K and L** now push the right stick when `bindings.ini` binds no `LookUp/LookDown/LookLeft/LookRight`
  key (as Darner does). Your own look keys win; a letter the file already uses for something else is left out.
- **The mouse** pushes the right stick while it is captured but the game's camera has not run for 0.3 s
  (a screen that reads only the stick). *Whether the camera stops during the dial is not yet confirmed;
  if the mouse does nothing there, use I/J/K/L.*

Files: `crates/larp-hle/src/modules/gameinput/mnk.rs`, `crates/larp-hle/src/mouselook.rs`.

### 2. Key-cap prompts named the wrong keys

With F10 → "Keyboard icons" on, every prompt was drawn from a fixed built-in table (left shoulder Q,
right shoulder E, triggers Z/C, X and Y as X and Y…), not from `bindings.ini`. With the shipped layout the
radio prompt said **Q** while **Tab** opens it, and most other prompts were wrong too.

Now the prompts show the first key `bindings.ini` binds to each button (sprint keys listed after A or the
left stick, as `SprintMode` uses them). Prompts with a "hold" animation keep the controller picture (a known
limit inherited from Darner's prompt code).

Files: `crates/larp-hle/src/modules/gameinput/mnk.rs` (`prompt_keys`), `crates/larp-hle/src/modules/gameinput.rs`,
`apps/larp/src/run.rs`.

### 3. Frame generation stopped when video memory ran out

When the card's memory is past its budget, NVIDIA Streamline answers frame-generation calls with result 39,
a *warning* ("out of VRAM") — the call still worked. The build treated it as a failure: it re-sent the
frame-generation options at every frame and stopped reading frame generation's state (no more status lines,
the F9 panel's shown rate stopped counting generated frames). Darner saw the same mistake end with no
generated frames at all. Now 39 counts as done, with one log warning that frames may come unevenly.

File: `crates/larp-gpu/src/streamline.rs`.

## Install (ready-to-run zip)

1. Close the game.
2. Download `gimzzy-mouse-keyboard-v1.zip` from Releases and unzip **all of it into your GIMZZY larp folder**
   (the folder with `play.cmd`).
3. Double-click **`INSTALL.cmd`**. It backs up GIMZZY's `bin\larp.exe` as `bin\larp-gimzzy-original.exe`
   and puts the fixed one in its place.
4. Play as usual with `play.cmd`.

To go back to GIMZZY's own version, double-click **`UNINSTALL.cmd`**. The file name stays `larp.exe`, so an
NVIDIA driver profile you made for `larp.exe` keeps working.

To check it is running: the start window or `%APPDATA%\GimzzyLarp\logs\play.log` says
`prompts        keyboard key caps: the keys bindings.ini binds (24 controls)` (with Keyboard icons on).

## Build

Same as GIMZZY's: Rust 1.98.1 (pinned in `rust-toolchain.toml`), Visual Studio 2022 C++ tools, then

```
cargo build --release --locked -p larp
```

The program is `target\release\larp.exe`. The shader replacements are unchanged from GIMZZY 2.0.0, so the
`bin\shader-replace` folder of the GIMZZY package is used as it is.

## Credits

- **GIMZZY** — the GIMZZY build of larp, which this modifies.
- **larp** and **VIctory** (Marvisak and contributors) — the base.
- **Darner** (TrustNo1, GPL-3.0) — the I/J/K/L right stick, the bound-key prompts and the handling of
  Streamline's out-of-VRAM result follow Darner's.
