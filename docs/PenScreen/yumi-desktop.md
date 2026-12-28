# Yumi Desktop

Yumi Desktop is the YUMI-LAB desktop app for Yumi products. On a Mac it turns the PenScreen into a pen display:
pointer under the pen or the finger, pressure, pen mapping and a drawing tool.
It recognises the screen by its display name `YUMi-SF15TPEN`.

| System | Status |
|---|---|
| macOS | Available |
| Windows | Coming, no date yet. Basic touch and pen are native (Windows Ink), not tested by us yet |

## Install on a Mac

<!-- TO COMPLETE: download link for Yumi Desktop (macOS) and system requirements. -->

1. Download and install Yumi Desktop for macOS.
2. Open it and connect the PenScreen.
3. Grant the permissions below, then relaunch the app when it asks.

Yumi Desktop needs no system extension and no administrator password. It checks for updates by itself.

## Permissions

macOS asks for these permissions the first time. Grant them one by one, in order, from
**Settings > Permissions** in the app.

| Permission | Why |
|---|---|
| Accessibility | Drive the pointer and clicks from the pen |
| Input monitoring | Read the pen tip and the panel touch |
| Event posting | Send clicks and scrolling to other apps |
| Screen recording | Capture a screen to annotate it (optional) |

!!! tip "A permission does not take effect"
    Some permissions are active only after the app relaunches: use **Relaunch**.
    macOS does not ask twice: **Reset** forces a new prompt.

## Pen settings

Open the **Pen** page of the app.

| Group | Setting | What it does |
|---|---|---|
| Pressure & click | First switch of the group | The pen clicks by pressing on the panel. When off, only the pen buttons click |
| | Pressure threshold | Pressure needed to click |
| | Click trigger | **On press** or **On release** |
| | Mode | **Ink**: the pen replaces the mouse. **Mouse**: the pen and the mouse both drive the pointer |
| Stabilization & tilt | Stabilization strength | Stroke smoothing: **Light**, **Medium** or **Strong** |
| | Tilt compensation | Corrects the pointer position when the pen is tilted |
| | X offset, Y offset | Moves the pointer relative to the pen tip |
| | Calibrate… | Touch five targets with the pen to place the pointer under the tip |
| Behavior | Palm rejection | Ignores the palm resting on the screen |
| | Pointer teleportation | The pointer jumps to where the pen or finger touches (in **Mouse** mode) |
| | Multitouch | Several fingers at once. Off by default, so the pen has priority |
| Pen buttons | Tip, Button 1, Button 2 | Left click, Right click, Middle click, Eraser and more, or **Customize…** to send a keyboard key |
| | Per-application profile | Different button actions per app |

The **Live map** shows what the panel detects: the cursor follows the tip, the ring follows pressure,
a red dot marks each click, and touch contacts show in orange.

## Whiteboard

The Whiteboard opens full screen on the PenScreen. Draw with the pen or the mouse, with pressure.

## Settings tabs

**Status**, **Permissions**, **Buttons**, **Pen**, **Touch**, **Display**, **Layout**, **Diagnostics** and **About**.
The home screen arranges the displays: drag them left, right, above or below.
