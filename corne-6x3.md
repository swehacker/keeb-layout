# Corne 6×3 — Vial Layout

42 keys: 6 columns × 3 rows per side + 3 thumb keys per side.

## Layer 0 — Base

```
┌─────┬─────┬─────┬─────┬─────┬─────┐   ┌─────┬─────┬─────┬─────┬─────┬─────┐
│ Tab │  Q  │  W  │  E  │  R  │  T  │   │  Y  │  U  │  I  │  O  │  P  │  Å  │
├─────┼─────┼─────┼─────┼─────┼─────┤   ├─────┼─────┼─────┼─────┼─────┼─────┤
│ HYP │  A  │  S  │  D  │  F  │  G  │   │  H  │  J  │  K  │  L  │  Ö  │  Ä  │
│     │^Ctl │^Opt │^Sft │^Cmd │     │   │     │^Cmd │^Sft │^Opt │^Ctl │     │
├─────┼─────┼─────┼─────┼─────┼─────┤   ├─────┼─────┼─────┼─────┼─────┼─────┤
│  <  │  Z  │  X  │  C  │  V  │  B  │   │  N  │  M  │  ,  │  .  │  -  │ Del │
└─────┴─────┴─────┴─────┴─────┴─────┘   └─────┴─────┴─────┴─────┴─────┴─────┘
                  ┌─────┬─────┬─────┐   ┌─────┬─────┬─────┐
                  │ Esc │ Spc │ NAV │   │ SYM │ Ret │ Bsp │
                  └─────┴─────┴─────┘   └─────┴─────┴─────┘
```

**Key:** `^Mod` = hold activates modifier, tap types the letter.  
**HYP** = Hyper (Ctrl+Shift+Option+Command) — use for global shortcuts that never conflict.  
**NAV / SYM** = momentary layer (active while held).

### Notes

- `<` at row-3 col-0 is the Swedish ISO extra key between left Shift and Z.
- `,` with Shift = `;`, `.` with Shift = `:`, `-` with Shift = `_` — all via HRM Shift (D / K).
- `Del` on the outer right of row 3 fills a key that would otherwise be wasted.

---

## Layer 1 — NAV

Hold **NAV** (left-inner thumb).

```
┌─────┬─────┬─────┬─────┬─────┬─────┐   ┌─────┬─────┬─────┬─────┬─────┬─────┐
│     │MCtl │DskL │DskR │AppX │     │   │     │Home │PgDn │PgUp │ End │     │
├─────┼─────┼─────┼─────┼─────┼─────┤   ├─────┼─────┼─────┼─────┼─────┼─────┤
│     │ Ctl │ Opt │ Sft │ Cmd │     │   │  ←  │  ↓  │  ↑  │  →  │     │     │
├─────┼─────┼─────┼─────┼─────┼─────┤   ├─────┼─────┼─────┼─────┼─────┼─────┤
│     │Undo │ Cut │Copy │Paste│     │   │ W←  │ W→  │     │     │     │ Del │
└─────┴─────┴─────┴─────┴─────┴─────┘   └─────┴─────┴─────┴─────┴─────┴─────┘
                  ┌─────┬─────┬─────┐   ┌─────┬─────┬─────┐
                  │ Esc │     │[hld]│   │     │ Ret │ Del │
                  └─────┴─────┴─────┘   └─────┴─────┴─────┘
```

| Key | Action |
|---|---|
| MCtl | Mission Control — `Ctrl+↑` |
| DskL | Desktop Left — `Ctrl+←` |
| DskR | Desktop Right — `Ctrl+→` |
| AppX | App Exposé — `Ctrl+↓` |
| W← / W→ | Word left / right — `Option+←` / `Option+→` |
| Undo / Cut / Copy / Paste | `Cmd+Z` / `Cmd+X` / `Cmd+C` / `Cmd+V` |

**Left home row** (Ctl Opt Sft Cmd) mirrors the HRM positions but as plain modifiers — no hold-timing required because the thumb is already holding NAV. Use them to extend navigation: `Cmd+→` = end of line, `Shift+↓` = select line, etc.

### tmux

Use native HRM for tmux instead of a dedicated layer:
- `Ctrl+B` = hold **A** (Ctrl) + tap **B** on base layer
- Change tmux prefix to `` Ctrl+` `` or `Ctrl+A` to avoid the reach if desired

---

## Layer 2 — SYM

Hold **SYM** (right-inner thumb).

```
┌─────┬─────┬─────┬─────┬─────┬─────┐   ┌─────┬─────┬─────┬─────┬─────┬─────┐
│     │  !  │  @  │  #  │  $  │  %  │   │  ^  │  &  │  *  │  '  │  "  │     │
├─────┼─────┼─────┼─────┼─────┼─────┤   ├─────┼─────┼─────┼─────┼─────┼─────┤
│     │  (  │  )  │  {  │  }  │  ~  │   │  +  │  -  │  =  │  /  │  \  │  |  │
├─────┼─────┼─────┼─────┼─────┼─────┤   ├─────┼─────┼─────┼─────┼─────┼─────┤
│     │  [  │  ]  │  <  │  >  │  `  │   │  _  │  ?  │  ;  │  :  │  €  │     │
└─────┴─────┴─────┴─────┴─────┴─────┘   └─────┴─────┴─────┴─────┴─────┴─────┘
                  ┌─────┬─────┬─────┐   ┌─────┬─────┬─────┐
                  │ Esc │ Spc │     │   │[hld]│ Ret │ Bsp │
                  └─────┴─────┴─────┘   └─────┴─────┴─────┘
```

**Left side groupings:**
- Row 0: shift-number symbols (`!`, `@`, `#`, `$`, `%`)
- Row 1: round and curly brackets — `(`, `)`, `{`, `}`
- Row 2: square and angle brackets — `[`, `]`, `<`, `>`

**Right side groupings:**
- Row 0: remaining symbols (`^`, `&`, `*`, `'`, `"`)
- Row 1: arithmetic / path separators (`+`, `-`, `=`, `/`, `\`, `|`)
- Row 2: prose / identifier symbols (`_`, `?`, `;`, `:`) + `€`

### Swedish ISO notes

Under Swedish ISO macOS, the SYM layer must send the correct key combinations. In Vial, type each symbol directly in the key field with the OS input source set to Swedish – Pro. Vial captures the correct keycode.

Characters that need AltGr in Swedish ISO: `@`, `{`, `[`, `]`, `}`, `\`, `|`, `~`. These are **already available natively** on Swedish ISO — the SYM layer just puts them in ergonomic positions.

---

## Layer 3 — NUM / FN

Hold **NAV** and **SYM** simultaneously (QMK tri-layer).

```
┌─────┬─────┬─────┬─────┬─────┬─────┐   ┌─────┬─────┬─────┬─────┬─────┬─────┐
│     │ F1  │ F2  │ F3  │ F4  │ F5  │   │  *  │  7  │  8  │  9  │  -  │     │
├─────┼─────┼─────┼─────┼─────┼─────┤   ├─────┼─────┼─────┼─────┼─────┼─────┤
│     │ Ctl │ Opt │ Sft │ Cmd │ F6  │   │  /  │  4  │  5  │  6  │  +  │     │
├─────┼─────┼─────┼─────┼─────┼─────┤   ├─────┼─────┼─────┼─────┼─────┼─────┤
│     │ F7  │ F8  │ F9  │ F10 │F11  │   │  =  │  1  │  2  │  3  │  .  │  0  │
└─────┴─────┴─────┴─────┴─────┴─────┘   └─────┴─────┴─────┴─────┴─────┴─────┘
                  ┌─────┬─────┬─────┐   ┌─────┬─────┬─────┐
                  │     │     │[hld]│   │[hld]│     │     │
                  └─────┴─────┴─────┘   └─────┴─────┴─────┘
```

- Left side: F1–F11 (F12 accessible via any other means or add it somewhere)
- Right side: numpad layout — `7 8 9` / `4 5 6` / `1 2 3` with operators on the outer column and `0` at bottom-right

---

## Layer 4 — JAVA

**Activation:** combo `B + N` (toggle). Press both simultaneously to enter/exit.

All entries are Vial macros (keystroke sequences).

```
┌─────┬─────┬─────┬─────┬─────┬─────┐   ┌─────┬─────┬─────┬─────┬─────┬─────┐
│     │     │     │     │     │     │   │     │     │     │     │     │     │
├─────┼─────┼─────┼─────┼─────┼─────┤   ├─────┼─────┼─────┼─────┼─────┼─────┤
│     │     │     │     │     │     │   │ ->  │ ::  │ &&  │ ||  │ ==  │ !=  │
├─────┼─────┼─────┼─────┼─────┼─────┤   ├─────┼─────┼─────┼─────┼─────┼─────┤
│     │     │     │     │     │     │   │ <=  │ >=  │>>>  │ ... │ ()  │     │
└─────┴─────┴─────┴─────┴─────┴─────┘   └─────┴─────┴─────┴─────┴─────┴─────┘
                  ┌─────┬─────┬─────┐   ┌─────┬─────┬─────┐
                  │     │     │     │   │     │     │     │
                  └─────┴─────┴─────┘   └─────┴─────┴─────┘
```

| Position | Output |
|---|---|
| J | `->` |
| K | `::` |
| L | `&&` |
| Ö | `\|\|` |
| Ä | `==` |
| Right-outer row 1 | `!=` |
| N | `<=` |
| M | `>=` |
| `,` | `>>>` |
| `.` | `...` |
| `-` | `()` (cursor inside) |

---

## Combos

| Keys | Action |
|---|---|
| `B` + `N` | Toggle JAVA layer (Layer 4) |
| `J` + `K` | Escape (Vim-friendly) |

Configure combos in Vial under **Combo** tab. Term: 50 ms.

---

## Vial setup checklist

1. Flash Vial firmware for your Corne variant (check [get.vial.rocks](https://get.vial.rocks) or build from source).
2. Open Vial. Set layer count to 5.
3. Configure Layer 0 — Base: place letters, HYP, `<`, Tab, Del.
4. On home row keys (A, S, D, F, J, K, L, Ö), open **Key Properties** → set hold action to the corresponding modifier using `MT()` (mod-tap):
   - A → `MT(MOD_LCTL, KC_A)`
   - S → `MT(MOD_LALT, KC_S)`
   - D → `MT(MOD_LSFT, KC_D)`
   - F → `MT(MOD_LGUI, KC_F)`
   - J → `MT(MOD_RGUI, KC_J)`
   - K → `MT(MOD_RSFT, KC_K)`
   - L → `MT(MOD_RALT, KC_L)`
   - Ö → `MT(MOD_RCTL, KC_SCLN)` *(Ö is SCLN in HID)*
5. Set thumb keys:
   - Left: `KC_ESC`, `KC_SPC`, `MO(1)`
   - Right: `MO(2)`, `KC_ENT`, `KC_BSPC`
6. Enable **Tri-layer**: Layer 3 activates when both Layer 1 and Layer 2 are held simultaneously (Vial → Quantum → Tri Layer).
7. Configure Layers 1–3 per diagrams above.
8. Add JAVA macros in **Macro** tab (e.g. Macro 0 = `-` then `>`).
9. Place macros on Layer 4 keys.
10. Add combos in **Combo** tab.
11. Set tapping term (Vial → Quantum → Tapping Term): 200 ms.
