# Connecting the screen

<!-- PHOTO MISSING: img/penscreen-ports.jpg, side view with every port labelled (full-featured USB-C,
     power-only USB-C, HDMI, USB-A, audio jack, buttons). Then add:
     ![PenScreen ports](img/penscreen-ports.jpg){ width="600" } -->

The full list of ports is in the [specifications](specifications.md#connectivity-and-power).
Two ports matter for a first connection:

- the **full-featured USB-C** port: image, touch and power in one cable;
- the **power-only USB-C** port: for a charger, when the computer cannot power the screen.

!!! warning "Port list being checked"
    The port list comes from the panel maker and is being checked on the production units.
    This page will be updated with the exact port names.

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

Connect the USB-C to USB-C cable the same way as on a Mac. Basic touch and pen work natively, without any app.
Yumi Desktop for Windows is coming soon.

## HDMI source

Use HDMI for a computer or device without a USB-C port that outputs video.

1. Connect the **HDMI cable** from the source to the HDMI input of the screen.
2. Power the screen through the power-only USB-C port: a USB-C charger, or the **USB-C to USB-A cable** to a
   USB port.

!!! note "Touch and pen over HDMI"
    HDMI carries no touch data. Touch and pen need a USB link to the same computer.
    This setup is being validated and will be described here.

## Power

- The screen takes 5 V over USB-C (rating in the [specifications](specifications.md#connectivity-and-power)).
- With one cable on the full-featured USB-C port, the computer powers the screen.
- If the computer's port cannot supply enough power, connect a USB-C charger to the **power-only** USB-C port.
- The charger is sold separately, with an EU, UK or US plug.
