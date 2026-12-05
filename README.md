# Modbus Tools (Windows, offline)

Two small Windows tools for people who maintain Modbus equipment. Both run fully offline on one PC, use a local web screen in your browser, and are one-time purchases.

## Modbus RTU Bus Sniffer — $79
Listen to an RS-485 Modbus RTU line without touching it and see which slave is causing errors.

- Passive capture through any USB-RS485 adapter (it never transmits while listening)
- Splits frames by silence gap, function-code length and CRC
- Per-slave statistics: requests, timeouts, CRC errors, exception codes, response time
- Saves raw bytes with timestamps (.mbsniff) and exports CSV
- Simple read/write test (FC 1, 2, 3, 4, 5, 6, 15, 16)
- English and Korean screens

First version (v0.1.x). Tested on a virtual RS-485 bus; there is no confirmed list of real adapters yet, so please try the 3-day trial on your own hardware before buying.

- Free 3-day trial: https://gidong.gumroad.com/l/modbus-sniffer-trial
- Buy: https://gidong.gumroad.com/l/modbus-sniffer

## Modbus Uptime Monitor — $149
Read a run signal and a part counter from each machine over Modbus TCP or RTU, and get uptime, downtime and output per machine.

- Up to 50 machines on one PC, runs as a Windows service
- Live dashboard (open it from a tablet on the same network) and daily history
- CSV export
- Free 14-day trial (2 machines): https://gidong.gumroad.com/l/modbus-uptime-trial
- Buy: https://gidong.gumroad.com/l/modbus-uptime

## License
One license key = one PC. Payments and license keys are handled by Gumroad.

## Support
Use "Create support file" in each app (License/Settings tab) and send the zip through the Gumroad purchase page. The zip contains logs only, not your license key.

## Downloads
Trial installers are also on the [Releases](https://github.com/Gidonge/modbus-tools/releases) page.

## Guides
- [How to find the failing slave on an RS-485 Modbus RTU line](guides/rs485-modbus-troubleshooting.md)
- [Tracking machine uptime with two Modbus signals](guides/machine-uptime-modbus.md)
