---
title: Tracking machine uptime in a small shop with Modbus (without an MES)
description: How small plants can log real run time, stops and parts per hour by reading two signals from each machine over Modbus.
---

# Tracking machine uptime in a small shop with Modbus (without an MES)

In many plants with 3–15 machines, uptime is written on paper at the end of the shift. Those numbers are usually optimistic, and nobody remembers the ten-minute stops. A full MES or a per-machine cloud subscription is often more than a small shop needs.

If your machines have a PLC, you can usually get honest numbers from **just two signals per machine**.

## The two signals

1. **Run signal** – a bit that is 1 while the machine is producing. It can be a coil, a discrete input, or one bit of a holding register. If the PLC only has a "stopped" or "fault" bit, invert it.
2. **Part counter** – a register that counts good parts (16 or 32 bit). Watch for word order on 32-bit values and for the counter resetting at shift change or rolling over.

Ask whoever programmed the PLC for these two addresses. If they don't exist, adding them to the PLC program is usually a small change.

## What you can calculate from them

| Number | How |
|---|---|
| Run time / stop time | Time the run bit was 1 or 0 |
| Availability % | Run time ÷ planned time |
| Parts per hour | Counter difference ÷ run hours |
| Stop list | Every period the run bit was 0, with start time and duration |

That already answers the questions most owners ask: *Which machine stops most? When? For how long?* Quality and performance (the rest of OEE) can come later.

## Connecting

- **Modbus TCP:** the PLC is on the network; you need its IP address and unit ID.
- **Modbus RTU (RS-485):** one USB-RS485 adapter on a PC can poll several machines on the same line, each with its own slave ID.

Poll every second or two. Store the data locally so it keeps working when the internet doesn't, and export to CSV for Excel.

## Common pitfalls

- Counting the run bit while the machine is in setup mode – decide what "running" means first.
- Counters that reset at power-up – handle the reset instead of recording a huge negative jump.
- Polling too fast on RS-485 – a few machines at 1 s is fine; dozens may need a longer interval.

---

*Disclosure: I make a small Windows tool that does exactly this, Modbus Uptime Monitor. It reads a run signal and a part counter over Modbus TCP or RTU and shows a run/stop timeline, availability %, parts per hour and a stop list, with CSV export. It runs offline on one PC. 14-day trial: https://gidong.gumroad.com/l/modbus-uptime-trial*
