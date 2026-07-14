# Home Row Mods — Karabiner-Elements (MacBook)

This replicates the same Home Row Mods used on the Corne and Defy, but on the MacBook's built-in keyboard via Karabiner-Elements.

The rule is **scoped to the built-in keyboard only** — it does not fire when the Corne or Defy is connected, so there is no double-triggering of modifiers.

## HRM map

| Key | Tap | Hold |
|---|---|---|
| A | a | Left Ctrl |
| S | s | Left Option |
| D | d | Left Shift |
| F | f | Left Command |
| J | j | Right Command |
| K | k | Right Shift |
| L | l | Right Option |
| Ö | ö | Right Ctrl |

Ö sits at the physical `semicolon` position (USB HID code). Karabiner maps by physical position, not the character the OS renders, so this works correctly under Swedish ISO.

---

## Installation

### 1. Install Karabiner-Elements

```sh
brew install --cask karabiner-elements
```

Launch it. macOS will ask for Accessibility and Input Monitoring permissions — both are required. Grant them in **System Settings → Privacy & Security**.

### 2. Copy the complex modification file

```sh
mkdir -p ~/.config/karabiner/assets/complex_modifications
cp karabiner/hrm.json ~/.config/karabiner/assets/complex_modifications/hrm.json
```

### 3. Enable the rule in the UI

1. Open **Karabiner-Elements**.
2. Go to **Complex Modifications** tab.
3. Click **Add rule**.
4. Find **"Home Row Mods – Swedish ISO macOS"** and click **Enable**.

The rule is now active on the built-in keyboard.

### 4. Restrict to built-in keyboard only

The JSON already includes a `device_if` condition that limits the rule to `is_built_in_keyboard: true`. To confirm this is working:

1. Karabiner-Elements → **Devices** tab.
2. For each external keyboard (Corne, Defy), ensure **"Modify events"** is **unchecked**.
3. The built-in Apple keyboard should have "Modify events" checked.

This is a belt-and-suspenders measure — the `device_if` condition in the JSON handles it even if you forget to uncheck an external device.

---

## How the rules work

Each home row key uses two Karabiner actions:

```
to_if_held_down   →   modifier key (fires after hold threshold)
to_if_alone       →   the letter  (fires on quick tap and release)
```

**`to_if_held_down`** fires the modifier only after the key has been physically held for `to_if_held_down_threshold_milliseconds` (200 ms by default). This is more reliable than the `to` + `lazy` approach because the modifier never fires on a fast tap, even if another key is pressed simultaneously.

**`to_if_alone`** fires the letter when the key is released and no other key was pressed during the hold — regardless of how long it was held, as long as the release happens within `to_if_alone_timeout_milliseconds` (200 ms).

**`modifiers: { optional: ["any"] }`** in the `from` block means the rule matches even when other modifiers are already active. This is required for chording (e.g. holding D for Shift and then holding F for Command gives Shift+Command).

---

## Timing

Both thresholds are set to **200 ms** in `hrm.json`. This matches the `tapping_term` used in Vial and Bazecor so muscle memory transfers across boards.

| Symptom | Fix |
|---|---|
| Letters fire as modifiers while typing fast | Increase threshold to 220–250 ms |
| Hold feels sluggish before modifier fires | Decrease threshold to 170–180 ms |
| Modifier fires when you only meant to type the letter | Increase threshold |
| Accidental letters when trying to use modifier | Decrease threshold |

Edit the threshold in `hrm.json` and re-copy to `~/.config/karabiner/assets/complex_modifications/`. Karabiner picks up changes automatically within a few seconds.

To edit the threshold for all eight keys at once:

```sh
sed -i '' 's/"basic.to_if_held_down_threshold_milliseconds": 200/"basic.to_if_held_down_threshold_milliseconds": 220/g' \
  ~/.config/karabiner/assets/complex_modifications/hrm.json
sed -i '' 's/"basic.to_if_alone_timeout_milliseconds": 200/"basic.to_if_alone_timeout_milliseconds": 220/g' \
  ~/.config/karabiner/assets/complex_modifications/hrm.json
```

---

## Verifying it works

Open **Karabiner-Elements → Event Viewer** (from the menu bar icon). Type on the MacBook keyboard and watch the output:

- Tap `a` quickly → should show `a`
- Hold `a` for 200+ ms → should show `left_control` (down) then `left_control` (up)
- Hold `f`, then tap `c` → should show `left_command` + `c` (i.e. Copy)

If the event viewer shows `a` when you expect `left_control`, the threshold is too high relative to how long you're holding. If it shows `left_control` on short taps, it's too low.

---

## Karabiner log location

```
~/.local/share/karabiner/log/
```

If something behaves unexpectedly, check `karabiner.log` and `karabiner_grabber.log`.

---

## Known limitations vs firmware HRM

| Feature | Karabiner-Elements | Vial / Bazecor |
|---|---|---|
| Permissive hold (modifier fires on overlap) | Not supported natively | Configurable per key |
| Per-key timing | Yes (edit JSON) | Yes (Vial UI) |
| Combo support | Via separate rules | Native |
| Layers | Not supported (use other tools) | Native |
| Works without macOS login | No (userspace daemon) | Yes (firmware) |
| Adds latency to every keystroke | ~1 ms | 0 ms |

Karabiner is a solid solution for the MacBook. The main trade-off is that you cannot replicate the full layer stack (NAV, SYM, etc.) without significantly more complex Karabiner rules or a tool like [Goku](https://github.com/yqrashawn/GokuRakuJoudo). For layers on the MacBook, consider using the macOS built-in modifier keys for the shortcuts you need most (Cmd, Option are already on the keyboard in convenient positions).

---

## Alternative: Goku DSL

If you find yourself extending the Karabiner config significantly (layers, combos, tap-dance), switch to [Goku](https://github.com/yqrashawn/GokuRakuJoudo). It compiles a concise EDN config to the full Karabiner JSON:

```sh
brew install yqrashawn/goku/goku
```

The equivalent of the eight HRM rules above in Goku:

```edn
{:main [{:des "Home Row Mods – Swedish ISO"
         :rules [[:a :left_control nil {:alone :a :held 200}]
                 [:s :left_option  nil {:alone :s :held 200}]
                 [:d :left_shift   nil {:alone :d :held 200}]
                 [:f :left_command nil {:alone :f :held 200}]
                 [:j :right_command nil {:alone :j :held 200}]
                 [:k :right_shift   nil {:alone :k :held 200}]
                 [:l :right_option  nil {:alone :l :held 200}]
                 [:semicolon :right_control nil {:alone :semicolon :held 200}]]}]}
```

Run `goku` to compile, then reload Karabiner. Much easier to maintain as the config grows.
