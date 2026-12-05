---
title: How to find which device is causing Modbus RTU errors on an RS-485 line
description: A practical checklist for intermittent Modbus RTU communication errors, and how to find the slave that causes them by listening to the bus.
---

# How to find which device is causing Modbus RTU errors on an RS-485 line

Your master (PLC, HMI or SCADA) shows "communication error" a few times an hour. Everything works most of the time. Swapping cables at random takes a whole shift. This guide is a short, ordered way to narrow it down.

## 1. First, find out *which* slave is failing

On a multi-drop RS-485 line, the master usually reports a generic error. Before touching wiring, find out whether the problem is:

- **one slave that never answers** (wrong address, wrong baud rate, dead device),
- **one slave that answers slowly** (busy device, master timeout too short),
- **one slave that returns exceptions** (wrong register address or function code), or
- **CRC errors spread over several slaves** (wiring, termination, noise).

The quickest way is to **listen to the bus** without transmitting. Connect a USB-RS485 adapter in parallel (A to A, B to B, plus signal ground if available), capture for a while, and count requests and replies per slave address.

## 2. Pattern → likely cause

| What you see | Likely cause | What to check |
|---|---|---|
| One slave: 0 % answered | Wrong slave ID, baud rate, parity or stop bits; device off; A/B swapped on that drop | Device settings, power, polarity at that device |
| One slave: answers, but the 95th-percentile reply time is close to the master timeout | Slow device or timeout too tight | Increase master timeout or poll interval |
| One slave: exception replies (code 02 or 03) | Register address or quantity not supported | Register map, 0- vs 1-based addressing |
| CRC errors on many slaves, worse at certain times | Electrical noise, missing termination or bias | 120 Ω termination at both ends only, biasing, shield grounded at one end, cable routing away from VFD output cables |
| Frames look merged or cut | Two masters on the line, or two slaves with the same ID | Only one master, unique IDs |

## 3. Wiring checks that fix most CRC errors

1. **Termination:** one 120 Ω resistor at each physical end of the line. Not at every device, not in the middle.
2. **Biasing:** exactly one place on the line should pull A/B to a defined idle state (often a switch on the master or a converter).
3. **Topology:** daisy chain, not a star. Long stubs to each device cause reflections.
4. **Ground:** connect the signal common between devices if they have one. Large ground potential differences cause errors that come and go.
5. **Polarity:** A/B (or D+/D−) naming is not consistent between vendors. If one device never answers, try swapping its two wires.

## 4. Keep the evidence

Save the raw bytes with timestamps. If the problem only happens at night or when a certain motor starts, a saved capture lets you compare "good" and "bad" periods, and you can send the file to the device vendor instead of describing the problem in words.

---

*Disclosure: I make a small Windows tool for this, Modbus RTU Bus Sniffer. It listens passively through a USB-RS485 adapter, pairs requests with replies and shows a per-slave table (answered %, no response, exceptions, CRC errors, response times). It's a first version (v0.1.0) and RTU only. There is a free 3-day trial: https://gidong.gumroad.com/l/modbus-sniffer-trial*
