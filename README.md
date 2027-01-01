# NotificationBar

## Original project

- Original repository: https://code.google.com/archive/p/mpnotificationbar/
- Original author(s): GetWell
- Licence: No licence file in the archived source; all rights remain with the original author.
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

Global notification overlay plugin for MediaPortal 1.39 (x86 and x64). Process/window plugins can add information or warning notifications through `MPNotificationBar.NotificationBarManager`.

## Package

`dist/NotificationBar_Titan.mpe1` (9,019 bytes, 1 file) installs `MPNotificationBar.dll` to `Plugins\windows`.

Install from MediaPortal Configuration via *Extensions -> File -> Install package*.

## Status

- Builds against MediaPortal 1.39 for x64 and x86 (MSBuild): 0 errors.
- AnyCPU assembly (`MPNotificationBar.dll` 0.8.4.0).
- MPE1 static preflight: PASS (1 package file).
- Portable client smoke x64: PASS; MPE1 installed and plugin loaded from `Plugins\windows`.
- Portable client smoke x86: PASS.
- Runtime overlay verified in the x64 Titan BasicHome client: a test process plugin called `NotificationBarManager.AddNotification`; the information icon and message text render in the upper-left overlay area.
- `CompatibleVersion` set to `1.39.0.0`; manifest `Sections` include `InstallFiles`.

## Usage

Plugin developers reference `MPNotificationBar.dll` and call `NotificationBarManager.AddNotification(...)` (information/warning, optional progress and time-to-live). The overlay requires a supported skin file; the Titan skin carries `NotificationBar.xml` and the overlay icons.

## Building

See the project solution `MPNotificationBar.sln` and `MPNotificationBar/MPNotificationBar.csproj`. Target framework is .NET Framework 4.7.2; references point to the MediaPortal 1.39 assemblies.

## Skins

The package ships only the plugin payload and no `%Skin%` files. The maintained
MediaPortal 1.39 skins carry this plugin's layouts and media.

## Origin and licence

See `NOTICE.md`.
