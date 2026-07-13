# keeb-layouts

A **Miryoku-SE for macOS Developers** — a Swedish ISO-aware, macOS-first keyboard layout designed for Java/Kotlin development, Neovim, tmux, and IntelliJ IDEA.

## Philosophy

- **Swedish ISO native**: ÅÄÖ stay on their natural positions on the base layer. The symbol layer sends live (non-dead) characters directly.
- **macOS Command-first HRM**: Home Row Mods optimize for ⌘ Command over Ctrl, unlike most guides which target Linux.
- **Semantic symbol grouping**: `(){}[]<>` are together on the symbol layer — not scattered by physical US-ANSI position.
- **One logical layout**: the same muscle memory across all boards. Per-board configs derive from this document.
- **Minimal layers**: base, nav, sym, num/fn, java bigrams. That's it.

## Keyboards

| Board | Config tool | File |
|---|---|---|
| Corne 6×3 | Vial | [corne-6x3.md](corne-6x3.md) |
| Dygma Defy | Bazecor | [dygma-defy.md](dygma-defy.md) |
| MacBook | Karabiner-Elements | *(planned)* |

## Layer stack

```
Layer 0  BASE     Swedish ISO, Home Row Mods
Layer 1  NAV      Vim arrows, word/line navigation, Mac desktop shortcuts, clipboard
Layer 2  SYM      Programming symbols (semantic grouping)
Layer 3  NUM/FN   Numpad + F-keys  (NAV + SYM held simultaneously = tri-layer)
Layer 4  JAVA     Java/Kotlin bigrams as macros  (combo: B + N)
```

## Home Row Mods

```
Left hand:     A        S        D        F
               Ctrl     Option   Shift    Command

Right hand:    J        K        L        Ö
               Command  Shift    Option   Ctrl
```

Ö replaces the semicolon position — this is the natural resting spot of the right pinky on Swedish ISO.

### macOS vs Linux difference

Most HRM guides map `A=Ctrl, F=Super`. On macOS, the workhorse modifier is ⌘ Command (cut/copy/paste, app shortcuts, everything). So here it is on the index fingers (F and J) — the strongest, fastest fingers — not on the pinky.

### Timing (Vial / QMK)

| Setting | Value |
|---|---|
| Tapping term | 200 ms |
| Quick tap term | 100 ms |
| Permissive hold | on for index fingers (F, J); off for pinkies (A, Ö) |

Adjust tapping term to taste. If you misfire modifiers while typing fast, increase it. If hold-to-trigger feels slow, lower it.

## macOS input source

Set the macOS input source to **Swedish – Pro** (or Swedish ISO). The keyboard firmware sends raw HID keycodes; macOS interprets them through the Swedish layout.

### Dead keys

Swedish ISO has dead keys for `^`, `` ` ``, `~`, `"`, `'`. The SYM layer bypasses this — it sends the actual characters directly via appropriate key combinations (e.g. `[` + AltGr for `{`). Never use dead key positions in the SYM layer; always use the live-character sequence.

## Swedish ISO symbol reference

Useful reference for QMK keycodes when building the SYM layer under Swedish ISO macOS:

| Symbol | Swedish ISO keycode in QMK |
|---|---|
| `@` | `RALT(KC_2)` |
| `{` | `RALT(KC_7)` |
| `[` | `RALT(KC_8)` |
| `]` | `RALT(KC_9)` |
| `}` | `RALT(KC_0)` |
| `\` | `RALT(KC_MINUS)` |
| `\|` | `RALT(KC_NUBS)` (`NUBS` = the `<` key) |
| `~` | `RALT(KC_RBRC)` |
| `^` | `LSFT(KC_RBRC)` (then Space to unlatch dead key) |
| `` ` `` | `LSFT(KC_EQL)` (then Space) |

In Vial GUI, type the symbol in the key field — Vial resolves the keycode automatically when the OS layout is set correctly.
