# CaptureMouseBridge

CaptureMouseBridge is a native Win32 HDMI/UVC capture and ESP32 USB HID bridge. The desktop data plane keeps video capture, preview, MCP automation, and input transport independent so a stalled capture device cannot block keyboard and mouse control.

## Quick links

- [ESP32 Wi-Fi and hotspot](ESP32-WIFI)
- [MCP API](MCP-API)
- [UDP protocol](UDP-Protocol)
- [Troubleshooting](Troubleshooting)

## Architecture

HDMI/UVC capture card -> Win32 Media Foundation preview -> CaptureMouseBridge MCP and transport layers -> UDP or serial -> ESP32 -> USB HID -> controlled computer.

The ESP32 firmware supports:

- STA connection with credentials stored in NVS.
- Automatic WPA2 AP fallback when STA is missing or unavailable.
- mDNS name ai-kvm.local when the network provides multicast DNS.
- UDP HID packets on port 4210.
- HTTP status on port 80 at /api/status.
- Serial provisioning and recovery commands.
- A 2 second input watchdog that releases all keys and buttons.

## Build

On Windows install Visual Studio Desktop development with C++ and a Windows SDK, then run build.bat. The script uses vswhere to locate MSVC and does not depend on a maintainer's local installation path.

For ESP32, open firmware/esp32_cmb_firmware.ino in Arduino IDE, install the ESP32 board package, select an ESP32-S2 or S3 with USB-OTG/HID enabled, and upload it while the board is connected to the development USB port.

## Safety and release rules

The public repository contains source, protocol documentation, tests, and build scripts. Do not commit passwords, private keys, board addresses, model artifacts, captures, or generated binaries. Run scripts/redact_scan.py . --public before pushing.

The project is MIT licensed. Contributions must preserve the 16-byte UDP packet layout, serial compatibility, MCP tool names, and release-all behavior.
