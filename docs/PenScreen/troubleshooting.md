# Troubleshooting

## The YUMI logo shows, then no image

The logo is drawn by the screen itself: it only proves the screen has power, not that the computer sees it.

1. Unplug the USB-C cable at **both ends**, wait a few seconds, plug it back. This fixes most cases.
2. Use the **USB-C to USB-C** cable from the box. A charge-only USB-C cable gives power but no image.
3. Try another USB-C port of the computer. The port must output video (USB-C with DisplayPort, or Thunderbolt).
4. Check that the cable is in the **full-featured** USB-C port of the screen, not the power-only one.
5. With HDMI, check that the screen is powered through USB-C (see [Connecting the screen](connecting.md#hdmi-source)).

On a Mac, the screen must appear as `YUMi-SF15TPEN` in **System Settings > Displays**.

??? tip "Mac: check from the Terminal"
    ```sh
    system_profiler SPDisplaysDataType   # the screen should be listed as YUMi-SF15TPEN
    system_profiler SPUSBDataType        # the touch controller should be listed
    ```
    If neither command shows the screen, the Mac has no data link with it: it is a cable or port problem,
    not a software one.

## No logo, screen stays black

- The screen gets no power. Try another cable or port, or connect a 5 V 3 A USB-C charger to the power-only USB-C port.

## The screen turns off or restarts

- The computer's port may not supply enough power. Connect a 5 V 3 A USB-C charger to the power-only USB-C port.

## Image but no touch

- Use the USB-C to USB-C cable: it carries touch as well as image.
- With HDMI, touch needs a USB link to the same computer (see [Connecting the screen](connecting.md#hdmi-source)).
- Unplug and replug the USB-C cable.

## No pressure, or stylus not detected

- On a Mac, open Yumi Desktop: without it the screen stays in mouse mode, without pressure.
  See [Yumi Desktop](yumi-desktop.md).
- On a Mac, check the **Accessibility**, **Input monitoring** and **Event posting** permissions of Yumi Desktop.
- Check that you use the YUMI active stylus. A passive stylus has no pressure.

<!-- TO COMPLETE: stylus battery or charging check, once the stylus details are confirmed. -->

## Still not working

Note your serial number (rear label) and the computer model and system version, then contact the seller you bought
the screen from.
