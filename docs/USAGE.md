# Usage (CLI)

The `inputgenie` command-line tool. For install and configuration, see the
[README](../README.md).

```sh
inputgenie list                 # paired devices: slot, codename, kind, online, battery
inputgenie list --show-ids      # the same, with serial numbers and device ids
inputgenie diag features        # dump every HID++ feature the active device reports
inputgenie diag controls        # dump reprogrammable controls and capability flags
inputgenie diag dpi             # read → write → read-back → restore DPI (smoke test)
inputgenie diag pointer-speed   # test 0x2205 pointer scaling and attempt to restore it
inputgenie diag smartshift      # toggle SmartShift and restore (smoke test)
inputgenie diag lighting ff0000 # solid colour for a wired RGB keyboard (any RRGGBB hex)
```

Running `inputgenie` with no subcommand defaults to `list`.
`OPENLOGI_LOG=debug` in your shell makes the command line log in detail, to
stderr. The app and the agent do not see it, as macOS starts them without your
shell's variables: for them, switch on Settings › Diagnostics › Detailed log.

`inputgenie list` writes what is connected to stdout, and what there is to say
about the list to stderr. If it finds nothing (status 3), the message that says
so and its notes go to stdout, in place of the list. The exit status says what
the list is worth:

| Status | Meaning |
| --- | --- |
| 0 | What is connected is listed |
| 1 | The command failed: the search for devices does not work, or, without an agent, the app the command runs in may not read HID devices |
| 2 | The command line could not be read, as with every command |
| 3 | The search is complete and found no device and no webcam; the notes name what can hide one |
| 4 | The agent has not finished its first search after eight seconds: more may be connected than is listed |

Webcams are listed however the search for receivers, mice and keyboards went.
Litra lights are never in the list: `inputgenie light list` shows those.

The list leaves serial numbers, unit IDs, receiver IDs and camera IDs out.
`inputgenie list --show-ids` shows them: remove them before you share the
output.

When no agent answers, `list` reads the devices itself. What counts then is
whether the app the command runs in, Terminal for example, has Input
Monitoring, not `inputgenie`. `list` only checks that and says what is missing;
the `diag` commands have macOS ask you.

`inputgenie diag pointer-speed` temporarily changes the selected device's pointer scaling. The command attempts to restore and verify the original scaling even when the test write fails. `--device NAME` selects a device; `--target RAW` sets the temporary 8.8 fixed-point value (`256` is 1×). By default, the command halves the current value, or doubles it when the raw value is `1`. Firmware may accept extreme values without clipping. A restoration error means the original speed could not be confirmed.

## Automation API

`inputgenie api` is the JSON interface for launchers such as Raycast and local
scripts. It requires a running, protocol-compatible InputGenie agent. It never
opens hardware directly, starts the agent, or falls back to diagnostic commands.
Start InputGenie normally before using it. Existing human-readable commands are
unchanged.

The agent runs from login while "Launch at login" is on. Without it, macOS
still starts the agent at login, but it rests, and ends after a minute unless
you open InputGenie. While it rests, `inputgenie api status` reports the
inventory as `scanning` without getting any further, and device operations
answer `inventory_not_ready`; once it has ended, `inputgenie api` answers
`agent_unavailable`. Your button assignments and the battery notice work only
once you have opened InputGenie. After "Quit InputGenie Completely" in the
menu bar icon's menu no agent runs until you open InputGenie or log in again.

The message of `agent_unavailable` names the socket the command tried. A shell
that sets `XDG_CONFIG_HOME` or `XDG_RUNTIME_DIR` can lead the command to
another socket than the app's agent listens at, because macOS starts the app
without your shell's variables. The message then names those variables and the
agent's socket: run the command without them.

```sh
inputgenie api status
inputgenie api devices
# Copy an exact, non-null id from api devices; quote it as one argument.
inputgenie api dpi --device "$DEVICE_ID"
inputgenie api dpi --device "$DEVICE_ID" --set 1200
inputgenie api dpi --device "$DEVICE_ID" --set 1200 --save
inputgenie api smartshift --device "$DEVICE_ID"
inputgenie api smartshift --device "$DEVICE_ID" --mode free
inputgenie api smartshift --device "$DEVICE_ID" --mode ratchet --auto-disengage 255
inputgenie api fn-lock --device "$DEVICE_ID"
inputgenie api fn-lock --device "$DEVICE_ID" --set on
inputgenie api os-layout --device "$DEVICE_ID" --set off --save
inputgenie api report-rate --device "$DEVICE_ID"
inputgenie api report-rate --device "$DEVICE_ID" --set 1000 --save
inputgenie api easy-switch --device "$DEVICE_ID"
inputgenie api easy-switch --device "$DEVICE_ID" --channel 2 --name "Work laptop"
```

### Output and compatibility

After arguments parse, stdout contains exactly one JSON object and a newline.
Success exits with status **0**; runtime failure exits with status **1**:

```json
{"schema_version":1,"ok":true,"data":{"inventory":"ready","devices":[]}}
```

```json
{"schema_version":1,"ok":false,"error":{"code":"agent_unavailable","message":"…"}}
```

Consumers must check `schema_version` and `ok`, ignore unknown object fields,
and handle unknown error codes as failures. Breaking changes to this JSON
contract require a schema version change; it is not the internal IPC version.
Error messages are explanatory text, not stable values to parse. CLI syntax
errors retain standard clap behavior (exit **2**, diagnostics on stderr);
`--help` and `--version` are text. Logging also goes to stderr. Failure to write
stdout cannot provide a JSON envelope.

| Command | `data` fields |
| --- | --- |
| `status` | `agent_version`, `inventory`, `accessibility_granted`, `input_monitoring_granted`, `hook_installed`, `hid_open_failures`, `launch_at_login` |
| `devices` | `inventory`, `devices`: array of `id`, `name`, `kind`, `online`, `battery`, `capabilities`, `light_capabilities` |
| `dpi` | `device`, `persistence`, `current` (integer), `supported` (array of integers) |
| `smartshift` | `device`, `persistence`, `mode` (`free` or `ratchet`), `auto_disengage` (integer), `tunable_torque` (1–100, percent of the wheel's maximum force, or null) |
| `fn-lock` | `device`, `persistence`, `fn_lock`, `default_fn_lock` (boolean, or null when the keyboard reports no firmware default) |
| `os-layout` | `device`, `persistence`, `keep_os_layout` (boolean) |
| `report-rate` | `device`, `persistence`, `current` (integer, hertz), `supported` (array of integers in hertz, for the current connection) |
| `easy-switch` | `device`, `persistence`, `current_channel` (integer from 1, or null), `can_rename` (boolean), `channels`: array of `channel` (integer from 1), `paired` (boolean), `connection` (`unknown`, `unifying`, `usb`, `bluetooth`, or `bolt`), `name` (string or null), `name_max_len` (integer, UTF-8 bytes), `os` (string such as `macOS 15.2`, or null) |

`inventory` is `scanning`, `ready`, or `unavailable`. Only `ready` with an empty
device array means enumeration completed and found no peripherals. Device
operations are refused with `inventory_not_ready` until inventory is ready. An
agent that rests because "Launch at login" is off stays at `scanning`: queries
do not wake it, only opening InputGenie does.

Device IDs are opaque current-route identifiers, not persistent physical-device
keys. Refresh them after reconnects or updates; do not construct IDs, parse them,
or use array positions or names to address devices. Missing routes have a null
ID. Duplicate IDs are returned without deduplication, and operations against
them fail with `ambiguous_device`. In particular, the current transport cannot
distinguish identical direct-attached devices that share one route. IDs can
contain hardware identity information: keep them local and redact before sharing.

`name`, `battery`, and measured `capabilities` may be null; null does not mean
zero charge or an unsupported feature. Battery objects contain `percentage`,
`level`, and `status` (for example `charging` or `discharging`). `percentage`
is null when the device has no state-of-charge gauge and reports only a level,
or when the reading carries no charge figure; read `level` in that case.
Capabilities are the agent's measured feature flags, not guesses based on
device kind.
Not every readable setting has an inventory flag; a setting read can return
`unsupported_feature`. Standalone lights are listed with their light capability
descriptor and null battery. Cameras are not part of this agent inventory API.
The response excludes pairing passkeys, application history, and model serials.

### Immediate control and saved preferences

The DPI, SmartShift, Fn-lock, and report-rate commands read only unless a setting flag is supplied. Without
`--save`, writes return `persistence: "not_saved"`: they do not modify
`config.toml` or request a config reload. Saved preferences may be reapplied on
reconnect, wake, or later configuration changes; firmware may retain some values.

Add `--save` to an explicit DPI, SmartShift, Fn-lock, or report-rate change to save the verified
setting and request an agent config reload. Success returns `persistence: "saved"`.
An open InputGenie window takes the saved value over; no restart is needed.
The device must have a probed physical identity. Existing legacy configuration
entries are respected; CLI route IDs are never used directly as config keys.
Saving edits only the selected setting, preserving unrelated preferences and
comments. Saving a DPI or SmartShift value with `--save` removes all per-link
overrides of that setting for the device. The saved device-level value then
applies on every connection. There is no profile-switch API yet.

`os-layout` changes an agent setting rather than the device, so it requires
both `--set` and `--save`; without `--save` it fails with `invalid_value`. The
agent applies the saved value after the reload. `on`, the default for keyboards
that allow it, sets the keyboard's key layout (HID++ `0x4531`) to the host OS
when the keyboard connects, when the setting turns on, and after the keyboard
reports that a layout shortcut switched it. `off` leaves the keyboard's layout
as it is; it does not restore an earlier layout. A keyboard whose measured
capabilities lack `os_layout` returns `unsupported_feature`.

`report-rate --set` accepts only a rate in `supported`. That list belongs to
the device's current connection — a gaming mouse can offer more rates over its
receiver or a cable than over Bluetooth — so any other value fails with
`invalid_value` before anything is written. A saved rate is re-applied on
reconnect only over a connection that lists it. A device without HID++
`0x8060` or `0x8061` returns `unsupported_feature`.

`easy-switch` lists the device's Easy-Switch channels (HID++ `0x1815`) and the
name and OS each paired computer reported. `--channel` and `--name` together
rename the computer on that channel; the device stores the name itself, so
there is no `--save` (it fails with `invalid_value`) and the result is always
`persistence: "not_saved"`. Surrounding whitespace is trimmed. A name that is
empty, contains NUL, or is longer than the channel's `name_max_len` bytes, or a
channel with no paired computer, fails with `invalid_value` before anything is
written. A device that does not let software rename hosts (`can_rename` is
false) returns `unsupported_feature`, and a name the device does not read back
returns `readback_mismatch`. A device without `0x1815` returns
`unsupported_feature`.

The desktop app shows the same channels in an Easy-Switch card on the Device
tab and renames a paired channel under the same name rules. Neither the CLI
nor the app renames a channel on its own: unlike Logi Options+, InputGenie does
not write this computer's name or OS onto the current channel when it starts.

Hardware writes, file persistence, and reload are separate steps, not an atomic
transaction. The config revision is checked under a writer lock; concurrent edits
are not overwritten. A lock conflict is reported after a moment. The persistent
`config.toml.lock` sidecar must not be deleted while writers run.
External editors that do not honor this lock can still race with a save.

If saving fails after verified hardware readback, the JSON error includes
`persistence: "not_saved"` with `config_conflict`, `config_busy`, or
`config_save_failed`. The live hardware has already changed; no rollback or
automatic retry is attempted. If saving succeeds but reload fails, the error
includes `persistence: "saved"`: `config_reload_failed` means rejection;
`config_reload_unknown` means timeout/disconnection with an unknown reload
outcome. Neither is reported as success. Other errors occur before persistence;
hardware outcomes after a failed write/readback may still be uncertain.

DPI must be in the device-reported supported list; values are never silently
rounded. SmartShift preserves unspecified fields, including wheel torque.
`auto_disengage` is 1–254 in firmware units of 0.25 turn/s; 255 means permanent
ratchet, and 0 is rejected. `--mode ratchet` alone does not disable automatic
release: use `--auto-disengage 255` as well. Fn lock `on` means bare function keys
send F1–F12; `off` means the printed media functions.
With `--save`, SmartShift must use the configuration-supported range 8–255;
this also validates a threshold retained from the device when only mode changes.

DPI and SmartShift are read back after writes; Fn lock returns the firmware
echo. Reads and writes are not a transaction against simultaneous GUI changes.
A timeout, disconnect, or readback error after a write means its outcome may
be uncertain: read the setting again rather than blindly retrying the write.

Stable error codes: `agent_unavailable`, `handshake_failed`, `version_mismatch`,
`timeout`, `disconnected`, `permission_denied`, `inventory_not_ready`,
`device_not_found`, `device_offline`, `ambiguous_device`, `unsupported_feature`,
`invalid_value`, `readback_mismatch`, `device_error`, `identity_unavailable`,
`config_error`, `config_conflict`, `config_busy`, `config_save_failed`,
`config_reload_failed`, and `config_reload_unknown`. A protocol mismatch
requires matching InputGenie CLI and agent builds; it never triggers
direct-hardware fallback. `permission_denied` means that the agent is there and
does not let the command line make this call; no command described here gets it
today.

## Battery notice

When a mouse or keyboard runs below 15 % battery, the agent shows a notice
at the bottom right of the screen. It is reached with the mouse, and
VoiceOver reads it out when it appears. With the menu bar icon shown, its
menu lists the open notices within keyboard reach (by default Control-F8
moves the focus to the menu bar's icons); without the menu bar icon there is
no keyboard path to a notice. The app shows the battery level at the device,
and so does `inputgenie api devices`.

## Device images

InputGenie ships its device images inside the app, and no build of the CLI,
GUI or agent downloads any — release or development. The hidden
`inputgenie assets sync` command only reports that downloads are disabled,
and Settings has no page for image sources. The configuration keys
`auto_download_assets` and `asset_source` are still read, for files carried
over from OpenLogi, and have no effect.
