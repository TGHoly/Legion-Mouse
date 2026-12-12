# Legion Mouse

**Version 0.6.7 | HID Stability Edition | Public Beta**

An independent Windows utility designed for the Lenovo Legion Go Gen 1. Legion Mouse turns the built-in controllers into a customizable mouse and keyboard without requiring the trackpad or switching to hardware FPS Mode.

The project began with a simple goal: bring a GPD WIN-style mouse mode to the Legion Go. It was developed with AI assistance and iterative testing on real hardware, including reverse engineering of the controller's vendor-specific HID reports.

## Features

- Native HID input designed to work without launching Legion Space first.
- Toggle mouse mode with Y3 while remaining in normal Controller Mode.
- Customizable button and stick mappings, including Y1, Y2, M2 and M3.
- Adjustable cursor speed, deadzone, acceleration, scrolling, precision and turbo modes.
- Windows touch keyboard support.
- Configurable mouse and battery overlays.
- Optional Windows startup, with mouse mode initially disabled.
- XInput and legacy Scroll Lock alternatives.
- Neutral guard, input release safeguards and emergency reset.
- No additional driver installation.

## Requirements

- Lenovo Legion Go Gen 1 in normal Controller Mode.
- Windows with Windows PowerShell and the .NET Framework C# compiler (csc.exe).
- Other Legion Go models and FPS Mode have not been validated.

## Installation

1. Exit any running version of Legion Mouse from its system tray menu.
2. Extract the complete release ZIP into a folder.
3. Run `Setup.cmd`.
4. Open Settings from the system tray icon.
5. Under System, select Native HID (full mapping) as the input engine and Native HID (Y3) as the toggle method.
6. Press Y3, release the controls and allow both sticks to remain centered for at least 500 ms.

Setup compiles the C# source locally using the Windows .NET Framework compiler. Visual Studio is not required. The application is installed under `%LOCALAPPDATA%\LegionMouseMode`, with a Start menu shortcut and a per-user uninstall entry. Existing registry settings are preserved. Compilation takes place before the installed executable is replaced.

## Default controls

| Control | Default action |
| --- | --- |
| Y3 | Toggle mouse mode |
| Left stick | WASD |
| Right stick | Mouse cursor |
| L3 | Escape |
| R3 | Enter |
| LB / L1 | Left click |
| RB / R1 / M1 | Right click |
| LT / L2 | Precision mode |
| RT / R2 | Turbo mode |
| A | Left click |
| B | Space |
| X | Right click |
| Y | Touch keyboard |
| D-pad Up / Down | Scroll up / down |
| D-pad Left / Right | Home / End |
| Select / View | Alt+Tab |
| Start / Menu | Windows key |
| Y1, Y2, M2, M3 | Disabled |

These are fresh-install defaults. Existing installations retain their saved mappings. Y3 is reserved for toggling mouse mode. RB and M1 share a mapping because they produce the same HID input in the tested Controller Mode.

## Settings

Use the tray menu to open Settings. The Mouse, Keys, Overlay and System sections provide controls for cursor behavior, mappings, display preferences and input engine selection. If upgrading from an earlier version, review the M2 mapping because its HID code was corrected in 0.6.4.

## What's new in 0.6.7

- Experimental HID report classification: 64-byte reports with ID `04` and byte index 2 equal to `A1` are candidates for controller input. Other report types are ignored; existing validation remains in place.
- Input is released when valid reports stop for more than 120 ms. Recovery requires a fresh 500 ms neutral check.
- A three-second valid-report timeout or removal of the selected device disables mouse mode. Unrelated device changes do not reset the selected controller.
- Yellow mouse icon indicates waiting or recovery; green indicates ready; gray in the tray indicates OFF.
- Expanded diagnostic logging for report classification and reset reasons.
- Independent battery percentage overlay remains available even when mouse mode is OFF.

## Safety and troubleshooting

Mouse mode starts OFF. If the tray reports `Release controls to activate`, release all buttons and center both sticks. Press Y3 again to cancel activation if necessary.

If unwanted keyboard or mouse input occurs, toggle mouse mode OFF or exit the program using the touchscreen. `EmergencyReset.cmd` is provided as a fallback; it also disables automatic startup.

Legion Mouse does not hide or block the original controller input from games. Some games may receive both controller input and simulated mouse/keyboard input. Disable mouse mode before playing games where this causes conflicts. Compatibility with anti-cheat systems is not guaranteed.

If native input fails, the XInput engine and legacy Scroll Lock toggle are available as alternatives. The legacy toggle requires a suitable controller-to-Scroll Lock mapping. Avoid using two toggle methods simultaneously.

## Uninstallation and rollback

Exit Legion Mouse and uninstall **Legion Mouse Mode** through Windows Settings > Apps > Installed apps. To roll back, exit the application and run `Setup.cmd` from the previous release ZIP.

## Source files

| File | Purpose |
| --- | --- |
| `LegionMouse.cs` | C# application source |
| `Mouse.ico` | Application icon |
| `Setup.cmd` / `Install.ps1` | Local compilation and installation |
| `Remove.ps1` | Uninstallation |
| `EmergencyReset.cmd` / `Reset.ps1` | Emergency recovery |
| `README-TH.txt` | Thai release instructions |
| `CHANGELOG.txt` | Release changes |

## Testing status and known limitations

Version 0.6.7 has been tested by the maintainer on a Legion Go Gen 1 during Windows startup, sleep/resume and gameplay in Heroes of Might and Magic: Olden Era. Initial results are encouraging, but long-term reliability and compatibility with other units and firmware versions remain unverified.

The `A1` report signature is based on observed data, not an official Lenovo protocol specification. Exclusive fullscreen games may not display overlays. Other Legion Go models, hardware FPS Mode and anti-cheat compatibility have not been validated.

## Contributing

Community feedback, bug reports and improvements are welcome. When reporting an issue, include the application version, device model, Windows version, controller mode, input engine, reproduction steps and relevant diagnostic information. Use **Save Diagnostic Report** from the tray before exiting the application if a problem occurs. Remove personal information from logs before sharing them.

## License and disclaimer

A software license has not yet been selected. The maintainer should add an explicit LICENSE file before inviting redistribution or derivative works under open-source terms.

Legion Mouse is an independent community project, not affiliated with, endorsed by or supported by Lenovo. Lenovo and Legion are names belonging to their respective owners. The utility was developed with AI assistance and is experimental. Use at your own discretion and retain a known-working release for rollback.
