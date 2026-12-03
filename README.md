# ICS Attacks in MiniCPS (SWaT Emulation)

A hands-on industrial control system (ICS) security project using **MiniCPS**, a real-time emulator for ICS networks and processes built on **Mininet** and LXC-based virtualization. MiniCPS provides a simplified virtual replica of a subset of the **SWaT** water-treatment testbed (SUTD), with programmable PLCs talking to a simulated physical process over the network. This project explores how the plant normally runs, then designs and implements a simple process-disruption attack against it.

> Educational project from a Cyber-Physical Systems Security lab. Everything runs inside a self-contained MiniCPS emulation — no real control system or hardware is involved.

## The Testbed

The emulated plant has three PLCs driving a water tank (`T101`) and the stage that follows it:

- **PLC1 (`192.168.1.10`)** — the actual controller. It manages the raw water tank, prevents overflow and protects the pump.
- **PLC2 (`192.168.1.20`)** — a reporter. It reads the flow meter `FIT201` and publishes it on the network.
- **PLC3 (`192.168.1.30`)** — a reporter. It reads the downstream tank level `LIT301` and publishes it.

Communication is Allen-Bradley / Rockwell style: **Ethernet/IP (ENIP)** and **CIP** over **TCP**. The install was verified with `mn --test pingall` (0% dropped) and the `swat-s1` example (12/12 pings received).

## Stage 1: Understanding Normal Operation

Running Wireshark on `plc1-eth0` during a live simulation showed:

- **Protocols:** TCP, ENIP and CIP (the EtherNet/IP application-layer stack used across SWaT).
- **Hosts talking to PLC1:** `192.168.1.10` exchanges traffic with `192.168.1.20` (PLC2) and `192.168.1.30` (PLC3) — confirmed against the address map in `utils.py`.
- **Initial water level** in tank `T101`: **0.800 m** (set in `physical_process.py`).

### Control logic

PLC1 reads the tank level `LIT101` each cycle and applies simple threshold rules (values in metres):

| Threshold | Level | Action |
|---|---|---|
| HH | 1.200 | raise overflow warning |
| H | 0.800 | close inlet valve `MV101` (stop filling) |
| L | 0.500 | open inlet valve `MV101` (refill) |
| LL | 0.250 | close pump `P101` (protect it from running dry) |

PLC1 also fetches `FIT201` from PLC2 and `LIT301` from PLC3 over the network each cycle. PLC2 and PLC3 make no control decisions — they only read their sensors and serve the values to PLC1.

### Enabling P101 control

The P101 pump logic ships commented out. Uncommenting it in `plc1.py` and seeding `LIT301` in `physical_process.py` with a value below the "low" threshold (e.g. 500 instead of the default 850) activates the pump: because the downstream level reads low, PLC1 turns P101 on to move water across.

## Stage 2: A Simple Attack — Keep FIT201 at Zero

**Goal:** stop water from reaching the later stages, i.e. hold the flow `FIT201` at zero. `FIT201` measures water leaving the raw tank, which only flows when pump `P101` runs — so keeping `P101` off keeps `FIT201` at zero. Two ways to achieve this on PLC1:

- **Attack 1 — force P101 permanently off.** The pump never pushes water onward, so `FIT201` stays zero. Side effects: later stages are starved, and because the inlet valve `MV101` keeps filling the tank while nothing drains, the tank slowly rises toward overflow (1.200 m). Easy to spot.
- **Attack 2 — spoof `LIT301` high.** With P101 control enabled, PLC1 only runs the pump when `LIT301` reports the downstream tank is low. Feeding PLC1 a fake high reading (≥ 1 m) makes it believe no pumping is needed, so it keeps P101 off on its own. Stealthier, since PLC1's own logic does the work.

**Implemented (Attack 1):** commenting out the `self.set(P101, 1)` / `self.send(P101, …)` branch in `plc1.py` keeps the pump OFF every cycle. Before the change, `logs/data.csv` showed a transient where P101 briefly turned on (a leak in the attack); after it, every cycle holds P101 at 0 and `FIT201` stays zero.

The exact changes are included as unified diffs in [`code/`](code/): `enable_p101.diff` activates the P101 control logic (Enabling P101 above), and `attack_force_p101_off.diff` forces the pump permanently off (Attack 1).

## General Questions — Detecting Malicious PLC Logic

Three ways a third party (able to talk to the PLC and watch its inputs/outputs) can detect tampered control logic:

1. **Input/output plausibility.** Check that the PLC's actions match the situation — e.g. the tank is full but the inlet valve is still commanded open. An action that contradicts the sensed state is a red flag.
2. **Trusted master copy.** Keep a known-good copy of the control logic and compare it against what's actually running on the PLC; any difference indicates tampering.
3. **Digital twin / invariant model.** Feed the same sensor readings into an independent simulation of the process, compute what the PLC *should* output, and alarm when the real PLC does something different.

## Repository Structure

```
.
├── README.md
├── MiniCPS-lab-handout.pdf   # lab assignment / task description
├── MiniCPS-report.pdf        # full report with commands, screenshots and results
└── code/
    ├── enable_p101.diff            # activate P101 control logic in plc1.py
    └── attack_force_p101_off.diff  # Attack 1: force P101 permanently off
```

## Tooling

- MiniCPS (SWaT `swat-s1` example)
- Mininet, Open vSwitch, POX / OpenFlow
- Wireshark (traffic capture and protocol analysis)
- Python 3 (PLC logic and physical-process simulation)

*Educational project — the attack runs only inside the MiniCPS emulation and is not intended for use against real control systems.*
