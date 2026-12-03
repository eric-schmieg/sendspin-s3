# Sendspin S4

ESPHome-based Sendspin audio player firmware for ESP32-S3 with an external I2S DAC and onboard WS2812 RGB status LED.

## Firmware Installers

Flash directly from Chrome, Edge, or Opera over USB (no tools required):

<table>
  <tr>
    <th>Device / Configuration</th>
    <th>Installer</th>
  </tr>
  <tr>
    <td><strong>Sendspin S4</strong></td>
    <td><a href="https://eric-schmieg.github.io/sendspin-s4/"><img src="https://img.shields.io/badge/FLASH-FIRMWARE-ff6b00?style=for-the-badge&labelColor=111827" alt="Open Installer"></a></td>
  </tr>
</table>

### Flashing & Wi-Fi Setup

1. Connect the device to your computer via USB.
2. Open https://eric-schmieg.github.io/sendspin-s4/ in Chrome or Edge and click **Connect** (or **Install**).
3. Select the USB serial port and confirm installation.
4. Once flashing finishes, configure your Wi-Fi credentials directly in the browser via **Improv Serial**.
   - If you skip Wi-Fi setup over USB, the device starts a fallback Wi-Fi hotspot (`Sendspin S4 ...`) with a captive portal so you can enter your Wi-Fi credentials from a phone or laptop.
5. Add the discovered device in **Home Assistant** (or adopt it in the **ESPHome Dashboard**).

### Using Multiple Devices

`name_add_mac_suffix: true` is enabled, so each flashed board automatically gets a unique hostname and friendly name suffix based on its MAC address. You can flash multiple units from the same web installer and rename each room/device inside Home Assistant or ESPHome.

### Over-the-Air (OTA) Updates & Take Control

- **OTA updates:** Devices flashed from the web installer automatically check the published GitHub Pages manifest and expose a **Firmware** update entity in Home Assistant whenever a new build is pushed to `main`.
- **ESPHome Dashboard ("Take Control"):** Because `dashboard_import` is embedded in the factory build, you can click **Take Control** in your local ESPHome Dashboard to adopt and customize `sendspin-s4.yaml` locally.

## Hardware Pinout

| Function | Pin / Setting |
| --- | --- |
| MCU | ESP32-S3 (`esp-idf`, Quad PSRAM @ 80 MHz) |
| I2S LRCLK | `GPIO4` |
| I2S BCLK | `GPIO5` |
| I2S DOUT | `GPIO6` |
| Onboard RGB LED (WS2812, GRB) | `GPIO48` |

## Credits

Forked and customized from [RealDeco/SendspinZero](https://github.com/RealDeco/SendspinZero).
