# Control several printers from one pad

One Smart Pad can control several Klipper printers on your local network. The pad shows the list of printers. You tap a printer, and its menu opens on the pad. The pad shows one printer at a time.

![Printer list on the pad](/img/KlipperSmartPad/RemotePads/20240222_170827.jpg)

The photos on this page show an earlier front face and screen theme. Yours can look different.

## What you need

- Each printer runs Klipper **and** Moonraker, the network service of Klipper.
- Each printer is on the same local network as the pad.
- Moonraker on each printer accepts the pad: see [step 3](#3-test-the-connection).

We tested the connection and the menus with these two printers:

| Printer | Port to type |
| --- | --- |
| Artillery Sidewinder X2 run by a Klipper pad | none, the default port 7125 is used |
| Creality K1 Max | 4409, the port of its Mainsail interface |

On some printers, you must first enable or install Moonraker access. A printer without Moonraker cannot be controlled.

## 1. Find the IP address of each printer

Use one of these methods:

- On a printer with a Klipper screen, open the **Network** menu. The IP address is shown there.
- Open the web page of your router and read the list of connected devices.
- If you open the printer in a web browser with an address such as `http://192.168.1.35`, the IP address is `192.168.1.35`.

!!! tip
    In your router, reserve a fixed IP address for each printer. If an address changes, the pad cannot find the printer until you correct the file.

## 2. Find the port

The default Moonraker port is **7125**. If your printer uses it, you do not need to type a port.

Some printers use another port. If the address of the web interface contains a port, such as `http://192.168.1.69:4409`, use this port.

## 3. Test the connection

On a computer on the same network, open this address in a web browser. Replace the IP address and the port with yours:

```
http://192.168.1.35:7125/server/info
```

| Result | Meaning | What to do |
| --- | --- | --- |
| A text that contains `klippy_connected` | Moonraker answers | Go to step 4 |
| `Unauthorized` or error 401 | Moonraker answers but refuses the device | Authorize the pad, see below |
| No answer | Wrong address, wrong port, or Moonraker is not accessible | Check steps 1 and 2, then the documentation of the printer |

This test shows what Moonraker allows for the computer. It must also allow the pad.

### Authorize the pad

Moonraker accepts only the devices that its configuration allows. On the **printer that you want to control**, use one of these methods:

- **Trusted address.** Open `moonraker.conf` and add the address of the pad to `trusted_clients`. Keep the lines that are already there. Then restart Moonraker.

    ```
    [authorization]
    trusted_clients:
      192.168.1.50
    ```

- **API key.** Copy the API key of the printer. You type it in step 4 on the line `moonraker_api_key`.

!!! warning
    Do not open the Moonraker port to the Internet. Use it only on your local network.

## 4. Add the printers to the pad

The file to edit is `KlipperScreen.conf`, **on the pad that controls the other printers**. Open it with one of these methods:

=== "Web interface"

    1. Open the web interface of the pad (Mainsail) in a browser.
    2. Go to the **Machine** tab.
    3. Open `KlipperScreen.conf`. If the file does not exist, create it with this exact name.

=== "SSH"

    ```
    cd ~/printer_data/config
    nano KlipperScreen.conf
    ```

Write one section for each printer:

```
[main]

[printer Sidewinderx2]
moonraker_host: 192.168.1.35

[printer CrealityK1Max]
moonraker_host: 192.168.1.69
moonraker_port: 4409
```

| Line | Meaning |
| --- | --- |
| `[printer Name]` | The name shown in the list. Each name must be different |
| `moonraker_host` | The IP address of the printer |
| `moonraker_port` | The port. Not needed if it is 7125 |
| `moonraker_api_key` | The API key. Only needed if the printer asks for one |

!!! important "Keep the printer of the pad in the list"
    If the pad also runs its own printer, add this printer too. As soon as the file contains one `[printer ...]` section, the pad no longer adds its own printer by itself.

    ```
    [printer My printer]
    moonraker_host: 127.0.0.1
    ```

At the end of `KlipperScreen.conf`, there can be a block that starts with `#~#`. KlipperScreen writes this block. Put your sections above it and do not change it.

## 5. Restart KlipperScreen

Save the file, then restart KlipperScreen. It reads the list of printers only when it starts.

- In Mainsail, open the power menu at the top right and restart the **KlipperScreen** service.
- Or, with SSH:

    ```
    sudo systemctl restart KlipperScreen
    ```

## 6. Use the pad

Tap a printer in the list. Its menu opens:

![Menu of the Sidewinder X2](/img/KlipperSmartPad/RemotePads/20240222_170840.jpg)

Tap the button with the two arrows to go back to the list:

![Button to go back to the list](/img/KlipperSmartPad/RemotePads/20240222_170841.jpg)

Then tap another printer:

![Menu of the Creality K1 Max](/img/KlipperSmartPad/RemotePads/20240222_170854.jpg)

## Troubleshooting

| Problem | Cause | Solution |
| --- | --- | --- |
| The list does not appear | KlipperScreen was not restarted, or the file contains only one printer | Restart KlipperScreen. Check that there are at least two `[printer ...]` sections |
| The printer of the pad is no longer in the list | It is not in the file | Add it with `moonraker_host: 127.0.0.1` |
| The pad stays on the connection screen | Wrong address or port, or the printer is off | Do the test of step 3 again |
| The pad shows an authorization error | Moonraker refuses the pad | Add the address of the pad to `trusted_clients`, or use the API key |
| It worked before, and now the pad cannot find the printer | The IP address changed | Read the new address and reserve it in your router |
| Your changes have no effect | The file has another name | The name must be `KlipperScreen.conf`, with the same capital letters |
