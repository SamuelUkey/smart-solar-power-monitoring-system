# Smart Solar Power Generation Monitoring System (KiCad)

A KiCad 10 project for a **smart solar power generation monitoring system**. The board monitors solar panel voltage/current and battery voltage/current, measures temperature, exposes data over Wi‑Fi (ESP32), and can switch a DC load.

## Files
- `solar_monitor.kicad_pro` — KiCad project
- `solar_monitor.kicad_sch` — Schematic (KiCad 10 / eeschema)
- `solar_monitor.kicad_pcb` — PCB layout (100 x 80 mm, 2-layer)
- `BOM.csv` — Bill of materials with selected parts
- `images/` — exported schematic/PCB renders

## Screenshots / renders
### Schematic
![Schematic](images/solar_monitor.svg)

### PCB (top)
![PCB top](images/pcb-top.svg)

### PCB (bottom)
![PCB bottom](images/pcb-bottom.svg)

### 3D render
![PCB 3D](images/pcb-3d-top.png)

Open with **KiCad 10.0+** (`kicad solar_monitor.kicad_pro`).

## System overview
- **MCU:** Espressif **ESP32-WROOM-32E** (Wi‑Fi + Bluetooth) for "smart" telemetry (MQTT/HTTP dashboard), local control, and OTA updates.
- **PV sensing:** TI **INA219AIDR** (I2C, addr `0x40`) + 50 mΩ / 2512 shunt measures PV bus voltage, current, and power.
- **Battery sensing:** TI **INA219AIDR** (I2C, addr `0x41`, A0 tied high) + 50 mΩ shunt measures battery/load-side current and voltage.
- **Voltage ADC (backup/aux):** resistor dividers into ESP32 ADC inputs (IO34/IO35) for PV and battery voltage.
- **Temperature:** **DS18B20** (1-Wire header, data on IO4 with 4.7k pull-up).
- **Load control:** **AO3400A** N-MOSFET low-side switch (gate driven from IO25 via 100 Ω, 10 k pull-down) for switching a DC load.
- **Power:** PV/battery input (7–30 V) → **SS34** reverse-polarity protection → **LM2596S-5.0** buck to 5 V → **AMS1117-3.3** LDO to 3.3 V.
- **Programming/USB:** **USB-C** (USB4105) + **CH340C** USB-UART to ESP32 U0TXD/U0RXD, with auto/reset-boot buttons.
- **Expansion:** 1x4 I2C header (GND/3V3/SDA/SCL), status LEDs (power + IO2).

## Key connections / nets
| Function | ESP32 pin |
|---|---|
| I2C SDA / SCL | IO21 / IO22 |
| PV voltage divider (ADC) | IO34 (input only) |
| Battery voltage divider (ADC) | IO35 (input only) |
| Load MOSFET gate | IO25 |
| DS18B20 data | IO4 |
| Status LED | IO2 |
| UART (USB) | U0TXD / U0RXD |

## Power / measurement notes
- PV divider: 100k/10k (scales ~33 V max to ~3.0 V). Battery divider: 100k/27k. Tune for your panel/battery range.
- INA219 shunt: 50 mΩ gives ±163.8 mV full-scale (±3.2 A) in default PGA / 16V range; adjust `RSH1/RSH2` for your current.
- LM2596 input is rated to 40 V; keep PV open-circuit voltage within margin (typ. <= 30 V for this design).
- Add appropriate fusing/TVS for field deployment (PV surge) as needed.

## PCB notes
- Board: **100 x 80 mm**, 2-layer, ground pour on B.Cu, mounting holes M3 at corners.
- Components are placed by functional block (power input/buck left, MCU center-right, sensing middle, connectors on edges).
- The PCB contains footprints, nets, and placement. **Trace routing is intentionally left for final routing in KiCad** (run DRC, route critical power/sense nets, then pour/fill). The included design passes KiCad file parsing; DRC will report unrouted/unconnected items until routing is completed.
- Verify footprint courtyard/pad dimensions against your chosen manufacturer's parts before fabrication.

## How to finish
1. Open the project in KiCad 10.
2. Review schematic symbols against your local libraries and assign any missing footprints if needed.
3. Update PCB from schematic (`Tools > Update PCB from Schematic`) to sync net assignments.
4. Route power nets (wide traces for PV/BAT/SW/5V) and signal nets; keep INA219 Kelvin sense traces short.
5. Run DRC/ERC, generate Gerbers/drill/BOM, and fabricate.

## License
Design files provided as-is for use and modification.

<img width="74" height="43" alt="image" src="https://github.com/user-attachments/assets/c2544cb9-c160-49ed-b9f7-7bcff0aa6303" />

