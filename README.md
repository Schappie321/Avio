<p align="center">
  <img src="docs/avio-logo.png" alt="AVIO logo with a vintage aircraft instrument dial" width="650">
</p>

# AVIO

AVIO is a KiCad 10 bench driver for vintage aircraft instruments. It is designed to recreate electrical signals for instrument displays, restoration projects, and repeatable bench tests. The first AC test target is **15 V RMS line-to-line, 250 mA line current, 400 Hz output and 20 kHz PWM**.

## Interfaces and functions

Solid arrows show connections implemented in the schematic. Dashed arrows show planned functions or connections.

~~~mermaid
flowchart TB
    PSU["12 V DC input<br/>Fuse and reverse-polarity protection"] --> PWR["Power supplies<br/>3.3 V, 5 V, ±12 V analog, 31.9 V DC bus"]
    PWR --> MCU["Arduino Nano ESP32<br/>USB-C programming and diagnostics"]
    UI["Browser or test script<br/>Wi-Fi control and logging"] -.-> MCU

    MCU -->|"3× PWM, SPI and fault"| BR["DRV8316R three-phase bridge<br/>Damped LC output filter"]
    PWR --> BR
    PWR --> BRAKE["DC-bus brake chopper<br/>External resistor on J302"]
    BR -->|"Voltage and current feedback"| MCU
    BR --> AC["J301 filtered AC output<br/>One phase, shared-return two phase, or three phase"]

    MCU --> SW["Two low-side DC outputs<br/>Channel 1 and channel 3"]
    PWR --> SW
    SW --> LOAD["J701 and J721<br/>12 V or DC bus per channel<br/>500 mA design target and flyback protection"]

    MCU -.->|"SPI"| DAC["Four analog channels<br/>DAC80504 and output amplifiers"]
    PWR -.-> DAC
    DAC -.-> ANA["Thermocouple mV or voltage outputs<br/>Output ranges under review"]
    MCU -.-> EXP["Expansion<br/>UART, I2C and optional resistance simulation"]
~~~

The schematic also provides test pads for supply rails, ground, SPI, bridge control and measurement signals. The Nano measures DC-bus voltage and two phase-current signals. A third current-sense output is available at a test pad.

## Candidate instruments

| Instrument | AVIO function | Confirm before connecting |
| --- | --- | --- |
| Vintage three-phase tachometer, such as a compatible VDO unit | Filtered AC on J301 with adjustable amplitude and frequency | Pinout, winding topology, voltage, frequency and current |
| Single-phase AC gauge or shared-return two-phase indicator | Filtered differential AC on J301 | Wiring, common return and required phase relationship |
| Synchro radio compass or bearing indicator | Planned angle-dependent stator waveforms on J301 | Synchro or resolver type, stator voltage and rotor reference. The rotor may need a separate phase-locked AC source. |
| Thermocouple EGT or CHT gauge | Planned precision millivolt source | Thermocouple type, cold-junction compensation and grounding |
| Warning lamp, relay or small solenoid | Low-side DC output with selectable supply | Load voltage, steady-state current, inrush and release time |
| Resistance-based temperature or fuel gauge | Planned resistance simulation | Sender curve and instrument excitation current |

## Project and status

- Open [Avio/Avio.kicad_pro](Avio/Avio.kicad_pro) in KiCad 10. The [root schematic](Avio/Avio.kicad_sch), [PCB layout](Avio/Avio.kicad_pcb) and [project libraries](Library/) use relative paths.
- The power, MCU, filtered AC stage and two DC outputs are drawn. PCB routing has started. Firmware and bench verification are pending.
- The 500 mA DC rating is a channel design target. Available output power depends on the selected rail, the input supply and the combined load on the board.
- AVIO is intended for bench use.
