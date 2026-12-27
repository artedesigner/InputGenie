<h4 align="right"><strong>English</strong> | <a href="docs/README.de.md">Deutsch</a></h4>

<p align="center">
  <img src="docs/assets/readme/icon.png" width="112" height="112" alt="InputGenie app icon">
</p>

<h1 align="center">InputGenie</h1>

<p align="center">
  <strong>Your Logitech mouse and keyboard, set up beautifully on your Mac.</strong><br>
  Native, local-first, no account, no telemetry.
</p>

<p align="center">
  <a href="https://github.com/artedesigner/InputGenie/releases/latest"><img alt="Download for macOS" src="https://img.shields.io/badge/Download_for_macOS-Apple_silicon-2E5E4A?style=for-the-badge&amp;logo=apple&amp;logoColor=white"></a>
</p>

<p align="center">
  <a href="https://github.com/artedesigner/InputGenie/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/artedesigner/InputGenie?style=flat-square&amp;color=2E5E4A&amp;label=release"></a>
  <img alt="macOS 13 or later" src="https://img.shields.io/badge/macOS-13%2B-4E5A53?style=flat-square">
  <img alt="Notarized by Apple" src="https://img.shields.io/badge/notarized-by_Apple-4E5A53?style=flat-square">
  <a href="#license"><img alt="MIT or Apache-2.0" src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-4E5A53?style=flat-square"></a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/hero-dark.jpg">
  <img src="docs/assets/readme/hero-light.jpg" width="100%" alt="A mouse and a keyboard under a calm green wave">
</picture>

InputGenie talks to your Logitech devices directly — over a Logi Bolt or
Unifying receiver, Bluetooth, or a cable — using Logitech's own HID++
protocol. Remap buttons, tune the pointer, give every mouse its own scrolling,
and keep it all on your Mac.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/main-dark.png">
  <img src="docs/assets/readme/main-light.png" width="100%" alt="InputGenie's main window: an MX Master 4 with its buttons, pointer, SmartShift and scrolling settings">
</picture>

## What it does

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>Every button, your way</h3>
      Remap buttons to built-in actions or your own shortcuts, put gestures on
      the gesture button, and switch profiles per app automatically.
    </td>
    <td width="33%" valign="top">
      <h3>Scrolling per mouse</h3>
      Each mouse gets its own scroll speed (25 % to 400 %), smoothing — the
      thumb wheel included — and scroll direction.
    </td>
    <td width="33%" valign="top">
      <h3>Pointer and SmartShift</h3>
      DPI presets you cycle with a button of your choice, the SmartShift
      wheel's sensitivity, and the wheel's resolution.
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h3>Actions Ring</h3>
      A menu that opens right at your pointer, with the actions you choose for
      it.
    </td>
    <td width="33%" valign="top">
      <h3>Keyboards, cameras, lights</h3>
      Backlight and RGB lighting on the keyboards that have it, picture
      controls for webcams, settings for Litra lights.
    </td>
    <td width="33%" valign="top">
      <h3>Light, Black or like macOS</h3>
      Two calm themes of its own in green, blue, graphite or gray, a quiet
      colour for every device, and keyboard and VoiceOver support.
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="60%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/editor-dark.png">
        <img src="docs/assets/readme/editor-light.png" alt="The button editor with the five directions of the gesture button">
      </picture>
      <p align="center"><sub>Pick a button on the device and choose what it does.</sub></p>
    </td>
    <td width="40%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/assets/readme/settings-dark.png">
        <img src="docs/assets/readme/settings-light.png" alt="Settings › Appearance with the Light, Black and Match macOS themes">
      </picture>
      <p align="center"><sub>Light, Black, or follow macOS.</sub></p>
    </td>
  </tr>
</table>

The app comes in four colours — Green, Blue, Graphite and Gray — each in
Light and in Black: Settings › Appearance › App color. Buttons, switches and
selections take the colour in the app; in the battery notice the dot beside
the name wears it, in the Actions Ring the chosen slot. "Connected" stays
green. The app icon changes with the colour (Green wears Sage), unless you
chose the Chalk or Night icon.

When a mouse or keyboard runs below 15 % battery, a small notice in
InputGenie's design appears at the bottom right of the screen. Settings ›
General switches it off. The notice comes from InputGenie Agent: without
"Launch at login" the agent starts only when you open InputGenie, and after
"Quit InputGenie Completely" in the menu bar icon's menu it does not run —
then there is no battery notice. With the menu bar icon shown, its menu lists
the open notices at the top, within keyboard reach (by default Control-F8
moves the focus to the menu bar's icons), and choosing one does what a click
on the notice does. Without the menu bar icon there is no keyboard path to a
notice: it is reached with the mouse, VoiceOver reads it out when it appears,
and the app shows the battery level at the device.

## Private by design

- No account, no telemetry, no analytics.
- InputGenie does not read what you type. It does not ask macOS for keyboard
  events, and ordinary keystrokes are never evaluated, stored or logged: where
  a keyboard connected directly over Bluetooth brings them onto the device
  channel, they are discarded the moment they are read.
- Device images ship inside the app; it never downloads them.
- Update checks are **off until you agree**. The first start asks once. With
  your consent InputGenie checks at every launch and every 6 hours after
  whether
  [a newer release](https://github.com/artedesigner/InputGenie/releases) exists
  — with its window closed too: InputGenie Agent then starts the app unseen
  while the Mac is awake and unlocked, the app checks and quits again. Only the
  app goes online, never the agent. While the agent rests — you quit InputGenie
  completely, or "Launch at login" is off and you have not opened InputGenie
  since you logged in — InputGenie checks the next time you open it, and every
  6 hours as long as it stays open.
- A check reads the release feed from `github.com`. GitHub hands the feed,
  and the download of an update, over to its release-asset host under
  `*.githubusercontent.com` by an HTTPS redirect. These are the only hosts
  InputGenie contacts, and only for updates.
- Updates are notarized by Apple and signed with InputGenie's own key. When a
  check finds one, the update window comes up, and the update installs when you
  click. With "Automatically download and install" on under Settings › Updates,
  it downloads in the background and installs as soon as InputGenie's window is
  closed. InputGenie Agent then restarts once, and your button assignments
  pause for a few seconds. If you close the window while the update is still
  loading in the background, InputGenie stays in the Dock for it, half an hour
  at most.
- "Version History" in the update window and the links on Settings › About
  open github.com in your browser.
- Nothing else leaves your Mac.

## Install

1. Download `InputGenie-v<version>-macos-arm64.dmg` from the
   [latest release](https://github.com/artedesigner/InputGenie/releases/latest).
2. Open it and drag **InputGenie** to **Applications**.
3. Start InputGenie from there: opened from the disk image itself, it starts no
   background service and asks you to move it first. Grant **InputGenie Agent**
   the permissions it asks for in System Settings → Privacy & Security:
   **Accessibility** (**Device Control and Data Access** from macOS 27 on) and
   **Input Monitoring**. The app **InputGenie** asks for the **Camera** itself,
   and only for the webcam preview.

InputGenie runs on Macs with Apple silicon, macOS 13 or later. Three parts
run on your Mac: the app with its settings window, **InputGenie Agent** in the
background (it talks to the devices and puts an icon in the menu bar), and
**InputGenie Overlay**, which draws the Actions Ring and the battery notice.
Quitting the app (⌘Q) only closes its window: your button assignments keep
working until you choose "Quit InputGenie Completely" in the menu bar icon's
menu.

You can move or rename InputGenie.app on the same drive; your button
assignments keep working. Close InputGenie's window first, and an open update
window too, and open InputGenie once at its new place afterwards: only then
does it look for updates by itself again and start reliably after your next
login. Confirmed script, text and workflow actions rest after that until you
delete the old item in Keychain Access and confirm them again
([details](docs/CONFIGURATION.md#script-text-and-workflow-actions)).

<details>
<summary><strong>Coming from OpenLogi</strong></summary>

On its first start InputGenie copies your OpenLogi settings once — the
`config.toml`, its backups and the `debug-log` switch from
`~/.config/openlogi/` to `~/.config/inputgenie/`. Your OpenLogi files are not
changed. If InputGenie cannot read the settings, because they come from a newer
OpenLogi for example, it takes nothing over and starts with its own defaults;
settings you have already made in InputGenie are never replaced. Update checks
start switched off again and wait for your consent.

Quit and remove OpenLogi before you switch, so the two apps do not both talk
to your devices: turn off "Launch at login" in OpenLogi, quit its agent from
the menu bar and the app, then move OpenLogi to the Trash. macOS asks for the
permissions again because InputGenie is a different app.

</details>

<details>
<summary><strong>Settings, logs and the command line</strong></summary>

- Settings: `~/.config/inputgenie/config.toml`
  ([reference](docs/CONFIGURATION.md)); the battery notice's switch and the
  app colour live beside it in `~/.config/inputgenie/settings.toml`. Going
  back to InputGenie 1.2.1 keeps every setting
  ([details](docs/CONFIGURATION.md#app-colour-and-app-icon))
- Script, text and workflow actions run only after you have confirmed them in
  the app ([details](docs/CONFIGURATION.md#script-text-and-workflow-actions))
- Logs: `~/.local/state/inputgenie/` — one file per part and day, a new one
  every 10 MB, at most 50 MB per part (the oldest go first). For detailed
  logs switch on Settings › Diagnostics › Detailed log; every part follows
  within seconds, without a restart (the switch writes
  `~/.config/inputgenie/debug-log`). Never logged: keystrokes, key codes and
  what an action types or runs.
- Diagnostics package: Settings › Diagnostics › Create Diagnostics Package…
  (also in the Help menu) saves a ZIP with the logs of the last three days,
  the device and permission status and the configuration without its
  contents, serial numbers, ids and names replaced by pseudonyms. None of the
  applications you use is named. Nothing is sent; you send the file yourself.
  Under a name that is taken InputGenie replaces only an earlier diagnostics
  package, never another file.
- Command line: `/Applications/InputGenie.app/Contents/MacOS/inputgenie`
  ([usage](docs/USAGE.md)), for example `inputgenie list`. The list leaves
  serial numbers and device ids out; `--show-ids` shows them, so remove them
  before you share it.

</details>

## Feedback

Found a problem, or is your device missing something?
[Open an issue](https://github.com/artedesigner/InputGenie/issues).
Settings › About › Report an issue leads there too, and Copy Diagnostics
puts the details on the clipboard, with each device's model and not the name
you gave it.

## License

InputGenie's source is licensed under the [MIT License](LICENSE-MIT) or the
[Apache License 2.0](LICENSE-APACHE), at your option — like
[OpenLogi](https://github.com/AprilNEA/OpenLogi), by AprilNEA, which it is
based on. See [NOTICE](NOTICE). OpenLogi's name, logo and design assets are
not part of InputGenie. The interface is set in Figtree (SIL Open Font
License 1.1). The app carries the license, copyright and NOTICE texts of the
software InputGenie ships — InputGenie, the Figtree typeface, Sparkle and every
third-party Rust crate; Settings › About › Show licenses opens them.

Logitech, Logi, MX Master, MX Keys and the other device names are trademarks
of Logitech. InputGenie is not affiliated with or endorsed by Logitech. The
banner pictures show no real product.
