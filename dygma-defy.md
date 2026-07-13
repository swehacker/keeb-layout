# Dygma Defy — Bazecor Layout

The Defy has significantly more keys than the Corne. The extra room is used for:
- A full number row (no NUM layer needed for numbers)
- Direct symbol access on the outer columns
- A richer thumb cluster (5 keys per side)
- F-keys mapped to a dedicated layer toggle

The same **Home Row Mods** and **layer philosophy** as the Corne applies — same muscle memory, just more keys available.

## Key layout overview

```
┌────┬────┬────┬────┬────┬────┬────┐       ┌────┬────┬────┬────┬────┬────┬────┐
│ § │  1  │  2  │  3  │  4  │  5  │      │  6  │  7  │  8  │  9  │  0  │  +  │  ´  │
├────┼────┼────┼────┼────┼────┼────┤       ├────┼────┼────┼────┼────┼────┼────┤
│Tab │  Q  │  W  │  E  │  R  │  T  │      │  Y  │  U  │  I  │  O  │  P  │  Å  │ Ret│
├────┼────┼────┼────┼────┼────┤               ├────┼────┼────┼────┼────┼────┤
│HYP │  A  │  S  │  D  │  F  │  G  │      │  H  │  J  │  K  │  L  │  Ö  │  Ä  │
│    │^Ctl │^Opt │^Sft │^Cmd │    │              │    │^Cmd │^Sft │^Opt │^Ctl │    │
├────┼────┼────┼────┼────┼────┤               ├────┼────┼────┼────┼────┼────┤
│  < │  Z  │  X  │  C  │  V  │  B  │      │  N  │  M  │  ,  │  .  │  -  │  '  │
└────┴────┴────┴────┴────┴────┘               └────┴────┴────┴────┴────┴────┘
```

*Outer columns and exact row widths vary slightly by physical Defy layout.*

## Thumb cluster

```
Left                                Right
┌─────┬─────┬─────┐         ┌─────┬─────┬─────┐
│ HYP │ Esc │ Bsp │         │ Del │ Ret │ HYP │
└─────┴─────┴─────┘         └─────┴─────┴─────┘
         ┌─────┬─────┐   ┌─────┬─────┐
         │ Spc │ NAV │   │ SYM │ FN  │
         └─────┴─────┘   └─────┴─────┘
```

| Thumb key | Action |
|---|---|
| Left outer | Hyper (Ctrl+Shift+Opt+Cmd) |
| Left middle | Esc |
| Left inner top | Backspace |
| Left inner bottom | Space |
| Left inner-most | NAV (momentary) |
| Right inner-most | SYM (momentary) |
| Right inner bottom | FN (momentary — F-keys) |
| Right inner top | Delete |
| Right middle | Return |
| Right outer | Hyper |

The bottom two thumb keys per side sit in the arc/well and are slightly harder to reach — reserve them for layers (NAV, SYM, FN).

---

## Layer 0 — Base

Same as Corne base, but with number row and extra outer column keys in place.

### Number row
```
§   1   2   3   4   5       6   7   8   9   0   +   ´
```
Keep the number row at full-width Swedish ISO. Java developers type digits constantly; don't sacrifice the number row to a layer.

`§` = outer left top — useful for a system shortcut or Hyper. Can also map to `` ` `` or `~` for terminal convenience.

### Home Row Mods

Same configuration as Corne:

| Key | Tap | Hold |
|---|---|---|
| A | a | Ctrl |
| S | s | Option |
| D | d | Shift |
| F | f | Command |
| J | j | Command |
| K | k | Shift |
| L | l | Option |
| Ö | ö | Ctrl |

In Bazecor: configure each home-row key as a **Superkey** with:
- Tap = letter
- Hold = modifier
- Double-tap = letter (or leave unset)

---

## Layer 1 — NAV

Hold **NAV** (left inner-bottom thumb).

```
┌────┬─────┬─────┬─────┬─────┬─────┐       ┌─────┬─────┬─────┬─────┬─────┬────┐
│    │     │MCtl │DskL │DskR │AppX │       │     │Home │PgDn │PgUp │ End │    │
├────┼─────┼─────┼─────┼─────┼─────┤       ├─────┼─────┼─────┼─────┼─────┼────┤
│    │     │     │     │     │     │       │     │     │     │     │     │    │
├────┼─────┼─────┼─────┼─────┼─────┤       ├─────┼─────┼─────┼─────┼─────┼────┤
│    │ Ctl │ Opt │ Sft │ Cmd │     │       │  ←  │  ↓  │  ↑  │  →  │     │    │
├────┼─────┼─────┼─────┼─────┼─────┤       ├─────┼─────┼─────┼─────┼─────┼────┤
│    │Undo │ Cut │Copy │Paste│     │       │ W←  │ W→  │     │     │     │    │
└────┴─────┴─────┴─────┴─────┴─────┘       └─────┴─────┴─────┴─────┴─────┴────┘
```

| Key | Action |
|---|---|
| MCtl | Mission Control `Ctrl+↑` |
| DskL | Desktop Left `Ctrl+←` |
| DskR | Desktop Right `Ctrl+→` |
| AppX | App Exposé `Ctrl+↓` |
| W← / W→ | Word left/right `⌥←` / `⌥→` |
| Undo/Cut/Copy/Paste | `Cmd+Z/X/C/V` |
| Home/End/PgUp/PgDn | Standard navigation |
| ← ↓ ↑ → | Arrow keys (Vim positions H J K L) |

---

## Layer 2 — SYM

Hold **SYM** (right inner-bottom thumb).

```
┌────┬─────┬─────┬─────┬─────┬─────┐       ┌─────┬─────┬─────┬─────┬─────┬────┐
│    │  !  │  @  │  #  │  $  │  %  │       │  ^  │  &  │  *  │  '  │  "  │    │
├────┼─────┼─────┼─────┼─────┼─────┤       ├─────┼─────┼─────┼─────┼─────┼────┤
│    │     │     │     │     │     │       │     │     │     │     │     │    │
├────┼─────┼─────┼─────┼─────┼─────┤       ├─────┼─────┼─────┼─────┼─────┼────┤
│    │  (  │  )  │  {  │  }  │  ~  │       │  +  │  -  │  =  │  /  │  \  │  | │
├────┼─────┼─────┼─────┼─────┼─────┤       ├─────┼─────┼─────┼─────┼─────┼────┤
│    │  [  │  ]  │  <  │  >  │  `  │       │  _  │  ?  │  ;  │  :  │  €  │    │
└────┴─────┴─────┴─────┴─────┴─────┘       └─────┴─────┴─────┴─────┴─────┴────┘
```

Same semantic grouping as the Corne SYM layer. Brackets together, arithmetic together.

---

## Layer 3 — FN

Hold **FN** (right inner-bottom-arc thumb).

```
┌────┬─────┬─────┬─────┬─────┬─────┐       ┌─────┬─────┬─────┬─────┬─────┬────┐
│    │ F1  │ F2  │ F3  │ F4  │ F5  │       │ F6  │ F7  │ F8  │ F9  │ F10 │    │
├────┼─────┼─────┼─────┼─────┼─────┤       ├─────┼─────┼─────┼─────┼─────┼────┤
│    │ F11 │ F12 │     │     │     │       │     │     │     │     │     │    │
├────┼─────┼─────┼─────┼─────┼─────┤       ├─────┼─────┼─────┼─────┼─────┼────┤
│    │ Ctl │ Opt │ Sft │ Cmd │     │       │Brgt-│Brgt+│Vol- │Vol+ │Mute │    │
├────┼─────┼─────┼─────┼─────┼─────┤       ├─────┼─────┼─────┼─────┼─────┼────┤
│    │     │     │     │     │     │       │ ⏮  │ ⏯  │ ⏭  │     │     │    │
└────┴─────┴─────┴─────┴─────┴─────┘       └─────┴─────┴─────┴─────┴─────┴────┘
```

F-keys on left, media/brightness on right. Modifiers on left home row allow `Cmd+F5`, `Shift+F6`, etc.

---

## Layer 4 — JAVA

**Activation:** Defy has enough thumb keys that this can be a dedicated thumb toggle. Map to the **left outer thumb** (currently Hyper) or use a **Color key** shortcut in Bazecor.

Alternative: configure as a **one-shot layer** on a Superkey double-tap.

All entries are Bazecor macros.

```
┌────┬─────┬─────┬─────┬─────┬─────┐       ┌─────┬─────┬─────┬─────┬─────┬────┐
│    │     │     │     │     │     │       │     │     │     │     │     │    │
├────┼─────┼─────┼─────┼─────┼─────┤       ├─────┼─────┼─────┼─────┼─────┼────┤
│    │     │     │     │     │     │       │     │     │     │     │     │    │
├────┼─────┼─────┼─────┼─────┼─────┤       ├─────┼─────┼─────┼─────┼─────┼────┤
│    │     │     │     │     │     │       │ ->  │ ::  │ &&  │ ||  │ ==  │ != │
├────┼─────┼─────┼─────┼─────┼─────┤       ├─────┼─────┼─────┼─────┼─────┼────┤
│    │     │     │     │     │     │       │ <=  │ >=  │ >>> │ ... │  () │    │
└────┴─────┴─────┴─────┴─────┴─────┘       └─────┴─────┴─────┴─────┴─────┴────┘
```

---

## Differences from Corne

| Feature | Corne | Defy |
|---|---|---|
| Number row | Layer 3 (numpad) | Base layer (direct) |
| F-keys | Layer 3 (left side) | Layer 3 / FN thumb |
| Layer activation | 3 thumb keys per side | 5 thumb keys per side |
| NUM/FN tri-layer | NAV+SYM held | Dedicated FN thumb key |
| JAVA activation | B+N combo | Dedicated thumb or Superkey |
| Media keys | Not mapped | Layer 3 right side |
| `<` (ISO key) | Row 3, col 0 | Row 4, outer left (standard position) |

The Corne requires more discipline with layer combos because of the limited key count. The Defy allows more direct access — resist the temptation to fill every spare key with something just because you can.

---

## Bazecor setup checklist

1. Open Bazecor. Connect the Defy.
2. Create 5 layers (0–4).
3. **Layer 0**: Place letters in Swedish ISO positions. Set number row to default Swedish ISO.
4. **Home row Superkeys** (A, S, D, F, J, K, L, Ö):
   - Open Superkey editor for each key.
   - Tap: letter. Hold: modifier (per HRM table above).
   - Leave double-tap and other actions unset unless you have a specific use.
5. **Thumb cluster**: assign per thumb cluster table above.
6. **Layers 1–4**: fill per diagrams. Use Bazecor's macro editor for Java bigrams.
7. Set **hold delay** in Bazecor preferences to 200 ms (matches QMK tapping term).
8. **Color coding**: use different LED colors per layer to visually confirm active layer.
   - Layer 0: white
   - Layer 1 NAV: blue
   - Layer 2 SYM: green
   - Layer 3 FN: yellow
   - Layer 4 JAVA: red

### Bazecor HRM limitations

Bazecor's Superkey implementation may not support permissive-hold tuning per key. If you experience:
- **Accidental modifier fires while typing fast**: increase hold delay.
- **Slow modifier activation**: decrease hold delay.

Bazecor 1.3+ has improved Superkey timing — make sure firmware is up to date.
