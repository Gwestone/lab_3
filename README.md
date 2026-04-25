# Lab 3: Smart Lightbulb with ESP RainMaker

## Project Overview

This project implements a smart IoT-connected lightbulb using the **ESP RainMaker** ecosystem. It demonstrates core embedded systems concepts including hardware abstraction, cloud connectivity, state management, and the command-response framework.

The device can be controlled both locally via a physical button and remotely through the ESP RainMaker phone application or CLI. It supports power toggling, brightness adjustment, and color (Hue/Saturation) control.

## Hardware Requirements

- **Microcontroller**: ESP32-S3 (configured for this laboratory)
- **LED**: WS2812 Addressable RGB LED
- **Local Control**: Boot Button
- **GPIO Configuration**:
  - **WS2812 LED GPIO**: 48
  - **Boot Button GPIO**: 0

## Key Features

- **Dual Control Paths**: Seamless synchronization between local button presses and cloud-based commands.
- **Rich State Control**:
  - **Power**: Toggle ON/OFF.
  - **Brightness**: 0% to 100% control.
  - **Color**: Full Hue and Saturation control via HSV mapping.
- **ESP RainMaker Integration**:
  - **Wi-Fi Provisioning**: Easy setup via BLE and QR Code.
  - **OTA Updates**: Remote firmware upgrade capability.
  - **Insights**: Remote logging and diagnostics.
  - **Scheduling & Scenes**: Cloud-side automation support.
- **Command-Response Framework**: Demonstrates low-latency custom command handling outside the standard parameter system.

## Setup and Installation

### Prerequisites

1. **ESP-IDF**: Ensure you have ESP-IDF v5.0 or later installed and configured.
2. **ESP RainMaker Account**: Download the ESP RainMaker app (iOS/Android) and create an account.
3. **CLI Tools**: (Optional) Install the [RainMaker CLI](https://rainmaker.espressif.com/docs/cli-setup) for advanced interaction.

### Build and Flash

1. Clone this repository to your local machine.
2. Set the target to ESP32-S3:
   ```bash
   idf.py set-target esp32s3
   ```
3. Build the project:
   ```bash
   idf.py build
   ```
4. Flash the firmware and monitor the output:
   ```bash
   idf.py flash monitor
   ```

### Provisioning

1. Upon first boot, the device enters provisioning mode.
2. Scan the QR code printed in the serial monitor using the ESP RainMaker app.
3. Follow the app instructions to connect the device to your Wi-Fi network.

## Usage Guide

### Local Interaction
- **Single Press**: Toggles the lightbulb power state.
- **Hold (3s)**: Resets Wi-Fi configuration.
- **Hold (10s)**: Factory resets the device (erases all provisioning data).

### Cloud Control
- Use the ESP RainMaker app to adjust parameters like Power, Brightness, and Color.
- The state on the app will update automatically if the physical button is pressed.

### Command-Response Demo
This assignment includes a custom command handler (`led_light_cmd_handler`) to demonstrate direct interaction.

**Example CLI Command (Set Brightness to 50%):**
```bash
./rainmaker.py create_cmd_request --timeout 60 <node_id> 4096 '{"brightness":50}'
```

## Project Structure

- `app_main.c`: Initializes the RainMaker node, creates the lightbulb device, and registers callbacks for parameter updates and commands.
- `app_driver.c`: Contains the hardware-specific driver logic for the LED and button, using the `led_indicator` and `iot_button` components.
- `app_priv.h`: Defines private constants, default values, and function prototypes for the driver.
- `partitions_4mb_optimised.csv`: Custom partition table optimized for OTA and NVS storage.

---
**Lab 3 - Embedded Systems Assignment**

