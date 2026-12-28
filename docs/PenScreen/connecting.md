# Connecting the screen

## Ports

The sides are named as you see them when the screen faces you. Each list goes from top to bottom.

<div class="grid" markdown>

![Left side of the PenScreen with every port named](img/penscreen-ports-left.png){ width="380" }

![Right side of the PenScreen with every port and button named](img/penscreen-ports-right.png){ width="380" }

</div>

| Side | Port or button | Use |
|---|---|---|
| Left | 3.5 mm audio | Headphones or speakers |
| Left | USB-C, power only | A charger, when the computer cannot power the screen, or with HDMI |
| Left | Small light | Its meaning is to be confirmed |
| Left | **USB-C, full-featured** | Image, touch and power in one cable. **Use this port first** |
| Left | HDMI, standard size | Image from an HDMI source |
| Right | Volume and brightness | Two-way button |
| Right | Small button | Its function is to be confirmed |
| Right | USB-A | A keyboard or a mouse |

*3D views from manufacturer data, to be confirmed on a production unit.*

## Mac

1. Connect the **USB-C to USB-C** cable from the full-featured USB-C port of the screen to a USB-C or
   Thunderbolt port of the Mac.
2. The YUMI logo appears, then the Mac extends the desktop to the screen.
3. Open **System Settings > Displays**. The screen is listed as `YUMi-SF15TPEN`. Arrange it or mirror it there.
4. Open [Yumi Desktop](yumi-desktop.md) for the pen and pressure.

!!! note "Without Yumi Desktop"
    macOS has no native touch screen support: without a driver, the screen acts as a simple mouse, without pressure.
    Yumi Desktop switches it to pen mode.

## Windows

Connect the USB-C to USB-C cable the same way as on a Mac. Basic touch and pen are native (Windows Ink).
We have not tested them yet. Yumi Desktop for Windows is coming, no date yet.

## HDMI source

Use HDMI for a computer or device without a USB-C port that outputs video.

1. Connect the **HDMI cable** from the source to the HDMI input of the screen.
2. Power the screen through the power-only USB-C port: a USB-C charger, or the **USB-C to USB-A cable** to a
   USB port.

!!! note "Touch and pen over HDMI"
    HDMI carries no touch data. Touch and pen need a USB link to the same computer.
    This setup is being validated and will be described here.

## Power

- The screen takes 5 V 3 A (15 W) over USB-C.
- With one cable on the full-featured USB-C port, the computer powers the screen.
- If the computer's port cannot supply enough power, connect a USB-C charger to the **power-only** USB-C port.
- The charger is not included. Use a 5 V 3 A USB-C charger.
