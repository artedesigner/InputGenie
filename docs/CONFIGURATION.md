# Configuration

InputGenie stores settings as plain TOML. The GUI and agent read the same file:

- macOS: `~/.config/inputgenie/config.toml`; a development build uses
  `inputgenie-dev`. On its first start InputGenie copies an OpenLogi
  install's `~/.config/openlogi/config.toml` there once, with update checks
  switched off again. When it cannot make sense of that file, a newer
  OpenLogi's for example, it takes nothing over, leaves the file alone and
  starts on its defaults. A copy that failed for another reason, such as a full
  disk, is tried again at every start, until InputGenie has settings of its
  own: those are never replaced. Your answer to the update question alone does
  not count as such.
- Windows and Linux builds of the code use the same `inputgenie` directory
  under their config base; InputGenie ships for macOS only.

macOS starts the app and its agent without the variables your shell exports;
`inputgenie` on the command line inherits them. With `XDG_CONFIG_HOME` set to
another folder it looks there for the settings and the agent, with
`XDG_RUNTIME_DIR` for the agent alone, and misses the ones the app uses. A
variable set for the whole login (`launchctl setenv`) reaches the app and its
agent as well.

The complete, tested example is [config.example.toml](config.example.toml).
Copy only the sections you need and replace its example physical device keys
with keys already written by InputGenie for your devices.

## settings.toml

InputGenie keeps the settings that came with 1.2 beside `config.toml`, in
`settings.toml`. InputGenie 1.2.1 reads both files as 1.3 writes them. This is
the whole of `settings.toml`:

```toml
version = 1
# The notice at the bottom right when a mouse or keyboard runs below 15 %
# battery; Settings › General switches it.
battery_warning = true
# The app colour, Settings › Appearance › App color: "green" (the default),
# "blue", "graphite" or "gray".
accent = "green"
```

Only the app writes the file, one setting at a time, atomically and under
the same writer lock as `config.toml`; the agent reads it when it starts and
whenever it reloads its configuration. Until a setting is first changed the
file is not there, which means the defaults; the log notes it. Each setting
is read on its own: a value of the wrong type, or a colour InputGenie does
not offer, means the default for that setting alone, with a warning in the
log. Keys InputGenie does not know are ignored and kept when it writes the
file, and a file from a newer InputGenie (a higher `version`) is read as far
as InputGenie knows its keys. A file that is not TOML — or not even UTF-8
text — means the defaults, with a warning; the next change keeps it aside,
byte for byte, as `settings.toml.broken` and writes a fresh one.

### App colour and app icon

The app colour paints buttons, switches, sliders, selections, links and the
focus ring in the app, in Light and in Black; in the battery notice the dot
beside the name wears it, in the Actions Ring the chosen slot. "Connected"
and other good news stay green whatever the colour. An Actions Ring that is
open while the colour or the appearance changes in Settings keeps its look
until it closes and shows the change the next time it opens; with the
appearance `system` it still follows macOS while it is open.

Choosing a colour also sets the app icon, `app_icon` in `config.toml`, to the
colour's own: `openlogi` (Sage) for green, `blue`, `graphite` or `gray` for
the others — unless the icon is `chalk` (Chalk) or `night` (Night), which
stays. The app writes such a change to both files as one: `settings.toml`
first, then `config.toml`, under one hold of the writer lock. If
`config.toml` cannot be written, `settings.toml` is put back as it was — or
removed again, if it was not there before — and the app shows the error. The
agent is told to reload once both files are written, and once after a change
that was undone: it reads `settings.toml` without the lock and may have
caught the colour in between. Should `settings.toml` not go back, the app
shows the colour it holds, beside the old icon. Under Chalk or Night only
`settings.toml` is written; if that fails, the colour stays as it was, with
a warning in the log. An icon can still be picked on its own afterwards,
under Settings › Appearance › App icon.

Going back to InputGenie 1.2.1 keeps every setting: it knows all the app
colours and icons.

## Editing and recovery

InputGenie writes atomically and keeps earlier versions of the file as
`config.toml.backup.1`, the newest, through `config.toml.backup.5`: at most one
new backup an hour, and none when the newest already holds the same, so that a
few saves from a shortcut do not push out yesterday's. Existing comments and
formatting are retained when it updates known fields.

When `config.toml` is a symbolic link, saves update its target and preserve
the link. A missing target and its parent directories are created. Backups stay
beside the configured `config.toml`, while a persistent `.lock` file stays beside
the target so different links to the same file share the writer lock.

The schema is strict: misspelled, obsolete, and out-of-range fields stop the
config from loading instead of silently selecting a default or disappearing on
the next save. The exception is what InputGenie records about a device by
itself (`identity`, a link's `capabilities`, `accent_color`): a name this
version does not know there is passed over, and may be gone after the next
save. While the file does not load, the GUI saves nothing. When it starts, or
when you change something, it says in your language what kind of error it is,
with line and column where they are known; it never shows the file's contents.
If the file was already broken when InputGenie started, fix it and choose
Relaunch InputGenie.

If the file changes while the GUI is open, by `inputgenie api … --save`, in an
editor, or because you put a backup back, the GUI takes the new version over,
at the latest before its own next change, and tells the agent to load it. No
restart is needed. What each of the two changed stays; where both changed the
same setting, the GUI's change counts, as the later one. A version the GUI
cannot read is neither taken over nor overwritten: the GUI goes on with the
last one it could read, and saves nothing until the file is right again. Nor
does it write a deleted file anew; the backups are beside it. Opening the GUI
also tells the resident agent to load the current file. One exception: a
script, text or workflow action written or changed by hand waits for your
[confirmation](#script-text-and-workflow-actions).

Schema versions newer than the running build are rejected before their fields
are parsed. v1 binding maps and the v2–v3 gesture-owner layout migrate on load.
The v3 physical-device-key transition cannot safely assign older model-scoped
device settings when two identical devices exist, so v2 model-key entries must
be copied manually to the generated physical keys. Pre-v7 thumb-wheel scroll
pairs on the old defaults are migrated in both device and per-application
profiles so they keep their native direction.

Schema 9 (InputGenie 1.1) converts a schema 8 or older file on load, before its
fields are read. The first save keeps that file, unchanged, beside the new one
as `config.toml.v8.bak` (`config.toml.v<N>.bak` for an older schema `N`).
InputGenie 1.0.x cannot read a schema 9 file; to go back to it, restore that
backup as `config.toml`. A backup already there is never replaced: if it holds
a different file — say, a restored backup that was edited on 1.0.x and then
upgraded again — the new copy is saved beside it as `config.toml.v8.bak.2`
(then `.3`, …), and the log names both.

## Shape

`schema_version` is required and currently `9`. `selected_device` is an
optional physical device key.

`[app_settings]` contains application-wide preferences:

- startup, update, menu-bar / tray, and input-capture toggles
- `auto_download_assets` and `asset_source` (`automatic`, `openlogi`,
  `cloudflare`, or `fastly`) are still read, for files carried over from
  OpenLogi, and have no effect: InputGenie ships its device images in the app
  and never downloads any
- `language`, `appearance` (`light` for «Hell», `dark` for «Schwarz», or
  `system` to follow macOS; the battery notice and the Actions Ring follow
  it too), and `ui_scale`. Schema 9 dropped the theme names
  (`theme_light`, `theme_dark`), the gallery layout (`device_view_mode`) and
  the radius override (`ui_radius`): InputGenie 1.1 ships only its own two
  themes and its design system decides the view and the radii. An upgraded
  file keeps its `appearance`
- `app_icon` (macOS): the icon InputGenie wears in the Dock, the Finder and
  Launchpad — `openlogi` (Sage, the icon the app is signed with, and the
  default), `blue`, `graphite`, `gray`, `chalk` (Chalk) or `night` (Night).
  1.1.0's `prism` and any name this build does not offer read as `openlogi`.
  Choosing an app colour sets it, unless it is `chalk` or `night` (see
  [App colour and app icon](#app-colour-and-app-icon))
- `smooth_scroll` and `vertical_scroll_factor`: the standard for every mouse
  without scroll settings of its own (see the device fields below).
  `smooth_scroll` toggles finite animation for traditional mouse-wheel input.
  With it off, a diverted horizontal thumb wheel still scrolls as a phased
  gesture (ended after 120 ms idle) so apps that reveal content on horizontal
  swipes, like Messages, react; vertical wheel output stays a plain wheel.
  `vertical_scroll_factor` multiplies the wheel's distance: `1.0` (the default)
  is the native distance, and a value runs from `1/14` (0.0714…) through
  `100/14` (7.142…), the range of the 1.0.x scale; the settings slider offers
  0.25 through 4.0 in 5 % steps. Continuous trackpad input remains native. A
  1.0.x `vertical_scroll_sensitivity` (`1` through `100`, `14` is 1×) is
  converted on the first load to the exact factor it scrolled with. With
  `capture_mouse_events` off, every main wheel scrolls natively and unscaled
- `thumbwheel_sensitivity`, from `1` through `100` (`14` is 1×): the standard
  for every mouse without a thumb-wheel sensitivity of its own
- `mouse_profile_target`: `pointer` (default, including existing configs that
  omit this preference) or `focused`. Mouse button profiles follow the window
  under the pointer; the desktop uses the global bindings. Keyboard profiles
  continue to follow the focused application. Pointer targeting is supported
  on macOS, Windows, and X11; unsupported sessions such as Wayland use the
  focused application, and so does a pointer over a surface InputGenie cannot
  identify, such as a system overlay, or a lookup that fails. An unidentified
  surface uses the focused application's profile rather than the desktop's;
  with no focused application there is no such profile and the global bindings
  apply, as in focused mode. InputGenie never activates a background window to
  send a shortcut. With `pointer`, mouse bindings therefore skip, without a
  message, keyboard shortcuts and single keys (built-in actions such as Copy or
  Browser Back included), typed text, shell commands, AppleScripts, workflows
  and App Exposé while the pointer is over the desktop, the Dock or an
  identified window that is not focused. Choose `focused` if such an action has
  to run wherever the pointer is. Global actions such as desktop switching,
  Lock Screen or a screenshot can run without changing application focus.

`[devices."<physical-key>"]` contains per-device state. Receiver keys look like
`receiver:<receiver-id>:slot:<number>`; direct, raw-HID, and camera devices use
other generated keys. Do not substitute a model id such as `2b042`.

Deleting a device in the app, possible only while it is offline, removes its
table. From a Logi Bolt receiver it is unpaired as well, but only when the
receiver reports this very device in its slot. A Unifying, Nano or Lightspeed
receiver is left alone, as it never proves which device is in a slot: the
device stays paired with it and can show up again, with default settings. If a
Bolt receiver is busy or does not answer, nothing changes; try again.

A camera without a USB serial has no unique port-stable identity. Its
`custom_name` key therefore follows the OS capture id so two same-model cameras
remain distinguishable; moving it to another USB port may require naming it
again.

Common device fields are:

- `custom_name`, `enabled`, `dpi`, `dpi_presets`, thumb-wheel sensitivity,
  scroll inversion, and scroll resolution
- `accent_color`: the device's Kennfarbe, the stage colour it stands on —
  `sage`, `teal`, `slate`, `lilac`, `mauve`, `rose`, `clay`, or `sand`.
  InputGenie assigns it (the model family suggests one; up to eight devices
  shown together always get different colours) and keeps it here, under the
  device's key, so it survives restarts; schema 9 gives every device in an
  upgraded file one. There is no setting for it in 1.1
- `vertical_scroll_factor` and `smooth_scroll` (`true` or `false`) give one
  mouse scroll settings of its own; absent, it follows the standard in
  `[app_settings]`. They take effect on a wheel InputGenie can take over: a
  HID++ `0x2121` wheel on the current connection, on a route no identical
  mouse shares (two identical Bluetooth mice cannot be told apart), with the
  input access the mouse hook needs (Accessibility on macOS, “Device Control
  and Data Access” from macOS 27 on) and
  `capture_mouse_events` on. The agent takes such a wheel over only while the
  mouse's settings differ from the standard: it switches the wheel to
  diverted reporting and posts the scrolling itself — eased with smoothing,
  at once without — applying the mouse's factor and scroll inversion. Every
  other Logitech wheel scrolls with the standard, which the system-wide hook
  applies; non-Logitech mice are left alone. The agent hands a wheel back to
  native reporting when its settings match the standard again, the mouse is
  disabled, the input access goes, or the agent exits. If the agent crashes
  first, the wheel does not scroll until the agent runs again (the
  launch-at-login service restarts it, also after a panic in a HID++
  watcher or one of its capture sessions) or the mouse reconnects, which
  drops the diversion. A mouse's
  own `smooth_scroll` also smooths its thumb wheel and the sideways
  scrolling a wheel-hold button makes of its main wheel, whatever the
  standard says: a choice that differs from the standard diverts a
  `0x2150` thumb wheel under the same conditions as the main wheel (the
  input access, `capture_mouse_events` on, no identical mouse on the
  route). Without one, or on a route an identical mouse shares, they
  follow the standard. A 1.0.x
  `smooth_wheel = true` becomes `smooth_scroll = true` on the first load; any
  other `smooth_wheel` is dropped, and schema 9 refuses the key. The
  desktop's pointer sheet offers the mouse's scroll speed (a slider from
  25 % to 400 % in 5 % steps that shows a carried-over factor exactly) and
  its smoothing choice (like the standard, on, off) in its «Scrolling – this
  mouse» section when the current connection has `0x2121`; a speed or a
  choice made over another connection can still be put back to the standard
  there («Like the standard»). A speed set to the standard's own value is
  stored as following the standard
- scroll inversion: a wheel with its own `0x2121` invert bit reverses itself;
  InputGenie reverses one without it for that mouse alone — by the session
  of a wheel it takes over for the mouse's own scroll settings, else by the
  system-wide hook while that wheel is the only one the hook sees (a mouse
  used on its own, as in 1.0.3; a touchpad, or a device of unknown kind
  with keyboard features and no wheel, is no other wheel), else by taking a
  `0x2121` wheel over for
  the inversion alone, on a route no identical mouse shares and with the
  input access the mouse hook needs. Until a probe has read a wheel's
  invert bit (its capability read went unanswered, and no earlier complete
  probe of the mouse answers for it), only the session of a wheel taken
  over for the mouse's own scroll settings reverses it. Which device the
  app shows plays no part. A connection's own value (`links."<route>".overrides.invert_scroll`,
  left by folding an older route-keyed entry) decides on that connection,
  for the agent and the settings alike; switching the inversion in the
  settings sets the device's value and drops that connection's own, and
  switching it off drops every connection's own, so no connection the mouse
  is not reached by right now brings it back
- `bindings`: a button maps to one action, an independent short/long action
  pair, or a gesture-direction map.
  `Thumbwheel` is the thumb wheel's capacitive tap — it has no GUI control and
  stays inert unless bound here, because the wheel reports taps from incidental
  thumb contact as well as from deliberate ones.
  `DpiToggle` is the button behind the wheel of an MX Master, the precision
  button of an MX Ergo, or the DPI button of another mouse. Without an entry it
  does what the mouse itself does with it ("Factory function" in the app), such
  as switching the wheel between ratchet and free spin. Any entry takes the
  button over, `None` included: `DpiToggle = "None"` switches it off. Until
  1.2.1 an unbound button cycled the DPI presets: the first start of 1.3 writes
  `DpiToggle = "CycleDpiPresets"` once for every device that has `dpi_presets`
  and nothing bound to the button (the file `.dpi-button-carried-over` beside
  the settings says that this is done).
  Keyboard keys are named by their HID++ `0x1b04` control: a catalog name such
  as `KeyScreenCapture`, `KeyCalculator` or `KeyLock`, or `control:0x<cid>` for
  any control `inputgenie diag controls` reports as divertable. A bound key is
  diverted to InputGenie while the agent runs; an unbound key keeps its firmware
  function. Binding `None` silences the key: it is diverted and does nothing. To
  give a key its own function back, remove the entry, as "Native function" in
  the app does. Naming one control under both spellings in the same table is an
  error, not a merge
- `per_app_bindings`: sparse action overlays keyed by macOS bundle id (or the
  exact executable path for applications without a bundle id), Linux application
  id, exact lower-cased Windows executable path, or `exe:<filename>.exe`. macOS
  paths retain their original spelling and case. The Buttons panel edits these
  under its Profile selector. After bringing an application to the foreground,
  choose it from Recent applications to use the identifier the agent observed.
  Identifiers differ between platforms, so a profile authored under one
  namespace will not match under another. An overlay holds one action per
  button; gesture-direction maps live in `bindings`
- `action_ring`: default and complete per-application eight-slot layouts;
  `action_ring.per_app` takes the same selectors as `per_app_bindings`,
  including the Windows `exe:<filename>` fallback
- `lighting`, `smartshift`, standalone `light`, and camera controls / profiles
- `host_switch_targets` for a keyboard with Easy-Switch keys: the devices that
  change computer along with it when such a key is pressed, each named by its
  physical device key. A device that is not connected then, or that has no
  computer on that channel, stays where it is. To a channel the keyboard itself
  has no computer on, it goes alone, as it would without InputGenie: that is
  how it is paired with a new one
- `fn_lock` for compatible keyboards
- `keep_os_layout` for keyboards whose key layout software can set (HID++
  `0x4531`): absent or `true` keeps the layout on the host OS, as Logi Options+
  does; `false` leaves the keyboard's layout to its own shortcuts
- `report_rate` for mice with an adjustable report rate (HID++ `0x8060` or
  `0x8061`), in hertz. The agent writes it when the mouse reconnects over a
  connection that offers that rate; absent leaves the mouse's own rate
- `identity` and `disabled_gestures`, which are application-managed metadata

`[keyboard.bindings]` contains global key triggers such as `f1` or
`shift+command+f5`. Supported trigger modifiers are `shift`, `control`,
`option`, and `command`; aliases such as `ctrl`, `alt`, and `cmd` are accepted.
They have no effect on macOS: InputGenie does not read what you type, so it
cannot act on them. The entries stay in the file; the app lists them under
"More bindings", where they can be removed. A Logitech keyboard's special keys
go into the `bindings` of that keyboard.

## Actions

Action names are the serialized Rust variant names, including `Copy`,
`BrowserBack`, `PlayPause`, `CycleDpiPresets`, and `ShowActionsRing`.
`CycleDpiPresets` and `SetDpiPreset` need `dpi_presets`, and no button runs them
unless you bind it. Payload actions use a one-key inline table:

```toml
Back = { CustomShortcut = "Cmd+Shift+P" }
Forward = { HoldShortcut = "Ctrl+Space" }
GestureButton = { TapKeyHoldingModifiers = "Cmd+Tab" }
MiddleClick = { OpenApplication = { path = "~/Downloads", display_name = "Downloads" } }
DpiToggle = { short = "ShowDesktop", long = "MissionControl" }
```

Chord modifiers are `Cmd`, `Ctrl`, `Alt`, `Shift`, and `Super`. `Cmd` is the
cross-platform primary modifier: Command on macOS, Control on Linux and Windows,
so `Cmd+C` copies everywhere. `Super` (aliases `Win`, `Meta`) always presses the
platform's logo key — Command on macOS, the Windows key, `KEY_LEFTMETA` on Linux —
so `Win+L` locks Windows and `Super+End` reaches GNOME and KDE shortcuts bound to
Super.

`CustomShortcut` emits an immediate key-down/key-up pair. `HoldShortcut` keeps
the chord down until the originating physical button is released, also when the
pointer moves into another window meanwhile. The chord acts everywhere, also in
a window that got the focus since. It ends earlier if another app comes to the
front, the settings are reloaded, or the agent shuts down, and if capture is
interrupted or starts over, for instance because the profile of the window under
the pointer binds other buttons of this mouse or its thumb wheel. On a mouse
whose buttons reach InputGenie through the operating system's event hook instead
of a HID++ session, it also ends when the pointer reaches another window, unless
`mouse_profile_target` is `focused`. Use it for push-to-talk and other
hold-to-activate controls.

`TapKeyHoldingModifiers` splits the chord: the modifiers are held for the same
lifetime as `HoldShortcut`, while the ordinary key is tapped exactly once when
the press starts. That is what an application switcher needs. `Cmd+Tab` steps
one window forward and leaves the switcher on screen until the button is
released, where `HoldShortcut` would hold Tab down too and let key repeat walk
the switcher to its last window, and `CustomShortcut` would release Cmd at once
and dismiss it. The same shape covers ``Cmd+` ``, `Alt+Tab`, and an IDE's
`Ctrl+Tab`. A chord with no modifier degrades to a plain tap of its key. If
another button is already holding the same key through `HoldShortcut`, the tap
is skipped and only the modifiers go down, so that button keeps its key held.

A `{ short = ..., long = ... }` binding waits for the button's outcome instead
of firing on press. Releasing before 500 ms fires `short`; keeping the button
down for 500 ms fires `long` exactly once, and the later release does not also
fire `short`. If capture is interrupted, the binding changes, the pointer
reaches another window (unless `mouse_profile_target` is `focused`), or the
agent shuts down before either outcome, neither action fires. A source that can
only report an instantaneous button pulse falls back to `short`. `long` may
itself be a `HoldShortcut`, in which case its chord stays down from the 500 ms
threshold until the physical release.

Long-press pairs currently apply to global device `bindings` and are authored
in TOML. The GUI presents their `short` action; changing that button in the GUI
replaces the whole pair with the selected single action. `per_app_bindings` and
`keyboard.bindings` remain single-action maps.

A wheel-hold binding on `Back` or `Forward` turns the main scroll wheel into a
virtual thumb wheel while the button is held, as Logi Options+ offers on mice
without a thumb wheel such as the MX Anywhere family:

```toml
Back = { click = "BrowserBack", wheel = "HorizontalScroll" }
```

Turning the wheel away from you scrolls left and toward you scrolls right,
reversed when the device's `invert_scroll` is on. Releasing the button without
turning the wheel fires `click`; a press that scrolled fires nothing else. It is
off unless you bind it.

The held scroll needs raw-wheel reporting on that button, which only some
firmware offers, and the mouse hook, so InputGenie can post the scroll (on macOS,
the Accessibility permission). Without either, InputGenie captures the button for
`click` alone, as it does a long-press pair, and the wheel scrolls as usual.
With mouse capture turned off the button keeps its native function, like every
other mouse binding. While the button is diverted the wheel scrolls only through
InputGenie, so InputGenie hands both back to the firmware when the binding changes
or the agent exits. It never sets the firmware's persistent flag, so the
diversion does not outlive a device power cycle.

In the desktop app, select `Back` or `Forward` in the default profile and turn
on **Hold to scroll sideways**. The switch appears only on mice that report raw
wheel on that button; a binding carried over to another mouse still shows it,
so it can be turned off. Picking a different action for the button keeps the
wheel hold and changes `click`. A button in gesture mode offers the switch too:
turning it on leaves gesture mode with the gesture map's `Click` as the press,
and turning gestures back on restores the saved directions. The setting is per
device, not per application: an app profile that gives the button its own
action replaces the wheel hold in that application.

An Actions Ring entry wraps the action and may add an icon or literal label:

```toml
Top = { action = { CustomShortcut = "Cmd+Shift+P" }, icon = "Keyboard", label = "Command Palette" }
```

`ShowActionsRing` is rejected inside a ring slot to prevent recursive rings.

## Script, text and workflow actions

`RunShellCommand`, `RunAppleScript`, `TypeText` and `Workflow` run only after
they are confirmed in the app. "Save" in an editor confirms an action that was
written or changed there. An unconfirmed action that is saved unchanged stays
unconfirmed: press "Confirm" on its card, which shows where the action sits and
all of its content. While actions wait, the main window and the menu bar icon's
menu say so; "Show" in the window lists them under "Waiting confirmations".

A confirmation holds for exactly this place and this content. An action that is
copied, moved, imported or changed in the file waits again, and saving other
settings confirms nothing.

InputGenie Agent keeps the confirmations in your login keychain, in the item
`app.inputgenie.agent.script-approvals`, which it opens to no other program.
The first confirmation creates it, and an update keeps it. If the agent cannot
read it, because the keychain is locked, say, these actions wait until it can.
Once InputGenie was moved to another folder or renamed, the item counts as
another program's: delete it in Keychain Access, then confirm your actions once
more.

Confirmed shell commands and AppleScripts run with the rights of InputGenie
Agent, Accessibility and Input Monitoring included. Confirm only what you know.
When one of them is about to control another app for the first time, macOS asks
you whether InputGenie Agent may; it asks once for each app, also when a shell
command calls `osascript`. You can change your answer under System Settings ›
Privacy & Security › Automation.

A shell command runs with `/bin/sh -c`, not a login shell, so your shell
profile is not read. Homebrew's folders (`/opt/homebrew/bin`,
`/opt/homebrew/sbin`, `/usr/local/bin`) are searched after the system's own;
name the full path when you need a tool from there that macOS ships as well.
Whatever a script prints is thrown away. The log says only which kind of script
ran, its exit code and how long it took, and for an AppleScript the number of
its error: `-1743` means that macOS has not allowed InputGenie Agent to control
the other app. At most eight scripts and workflows run at the same time; while
they do, another press is ignored.

With `mouse_profile_target = "pointer"`, the default, mouse bindings skip these
actions over the desktop, the Dock and an identified window that is not
focused. A keyboard key and a slot of the Actions Ring run them anywhere.
