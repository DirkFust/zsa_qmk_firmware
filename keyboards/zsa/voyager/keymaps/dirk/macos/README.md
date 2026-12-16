# ABC Dirk — macOS keyboard layout

Apple's **ABC** (US) layout plus:

| Keys | Output |
|------|--------|
| ⌥A / ⌥O / ⌥U / ⌥S | ä / ö / ü / ß |
| ⇧⌥A / ⇧⌥O / ⇧⌥U / ⇧⌥S (or with Caps Lock) | Ä / Ö / Ü / ẞ |
| ⇧⌥Y / ⇧⌥X / ⇧⌥C / ⇧⌥V | ⌃ / ⌥ / ⌘ / ⇧ |
| ⌥E (also with ⇧ or Caps Lock) | € (replaces ABC's acute dead key) |

Everything else is plain ABC: no dead keys on `" ' ^ ~ \``. The Voyager firmware in this repo (`keymaps/dirk`) assumes this layout is the active input source.

## Install

No admin rights needed.

1. Copy the bundle into your user's layout folder:

   ```sh
   cp -R "ABC Dirk.bundle" ~/Library/Keyboard\ Layouts/
   ```

2. If the bundle arrived via browser download or AirDrop, clear the quarantine flag (harmless if there is none):

   ```sh
   xattr -dr com.apple.quarantine ~/Library/Keyboard\ Layouts/ABC\ Dirk.bundle
   ```

3. Log out and back in. macOS only loads keyboard layouts at login.

4. **System Settings → Keyboard → Input Sources → Edit → "+"** and add **ABC Dirk** (listed under English or "Others"). Remove the other Latin layouts (e.g. U.S. International – PC, ABC) so it can't be switched away by accident.

Input-source ID, e.g. for scripts selecting it via `TISSelectInputSource`: `cloud.fust.keyboardlayout.abcdirk.abcdirk`.

## Update

Copy the new bundle over the old one, then **clear macOS's keyboard-layout cache** before logging out and back in. Otherwise macOS keeps using the cached old version of the layout even after a fresh login:

```sh
find "$(getconf DARWIN_USER_CACHE_DIR)" -name 'com.apple.IntlDataCache*' -delete
```

If the old mappings still show up after that, remove ABC Dirk from the input sources, log out, log in and add it again.

## Also needed on a new Mac for the Voyager firmware

- **Caps Lock:** System Settings → Keyboard → Keyboard Shortcuts → Modifier Keys → select the Voyager → Caps Lock must be "⇪ Caps Lock", not "No Action".
- **Leader Key** app listening on ⇧⌘F12 (the key under Esc).
- **Screenshot tool** bound to F13 (⇧⌥Del on the Voyager).

## Editing

The layout is plain XML in `ABC Dirk.bundle/Contents/Resources/ABC Dirk.keylayout` (Ukelele: `brew install --cask ukelele`, or edit the XML directly). Keep the bundle identifier and file names unchanged — the input-source ID above depends on them.
