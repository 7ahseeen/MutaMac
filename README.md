# MutaMac

A DNA mismatch counter built from logic gates.

MutaMac compares a reference sequence with a variant sequence, one nucleotide at a time, and shows the number of mismatches on a two-digit hexadecimal display. It is built in the [Digital](https://github.com/hneemann/Digital) logic simulator from basic gates, latches and flip-flops, without hardware description languages or ready-made counters. The project explores how a small piece of sequence comparison can be expressed directly in hardware.

---

## Project Showcase & Video Trailer

<div align="center">
  <table border="0" cellpadding="0" cellspacing="0" style="border: 1px solid #2a2e38; border-radius: 8px; background-color: #0b0e14; width: 100%; max-width: 850px; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;">
    <tr>
      <td style="padding: 20px;">
        <div style="position: relative; padding-bottom: 56.25%; height: 0; overflow: hidden; border-radius: 6px; background-color: #000; border: 1px solid #1f232b;">

https://github.com/user-attachments/assets/c9074b4e-7fc5-43d9-ba5b-8b89e462f9ed

</div>
      </td>
    </tr>
    <tr>
      <td style="padding: 0 20px 20px 20px; text-align: left;">
        <span style="background-color: #ff4757; color: #fff; padding: 4px 8px; font-size: 0.75rem; font-weight: bold; border-radius: 3px; text-transform: uppercase; letter-spacing: 0.05em;">Hardware Showcase</span>
        <h3 style="color: #ffffff; margin: 10px 0 6px 0; font-size: 1.35rem; font-weight: 600;">MutaMac Development Hyper-Lapse & Simulation</h3>
        <p style="color: #95a5a6; margin: 0; font-size: 0.9rem; line-height: 1.4;">
          Watch the entire development workflow compressed into a high-octane architectural trailer. From raw NAND/NOR latches to building fully synchronous multi-bit carry chains and deploying a complete dual-ROM genetic comparative system capable of processing stream buffers at runtime.
        </p>
      </td>
    </tr>
  </table>
</div>

---

## Introduction

Modern bioinformatics heavily relies on software alignment algorithms (like Smith-Waterman or Needleman-Wunsch) executing on top of generalized CPU architectures. While highly flexible, these abstractions introduce massive processing overheads via instruction fetching, caching delays, and branch mispredictions. 

**MutaMac** explores the alternative: **Hardware-Native Genomic Processing**. 

Designed to sit at the exact intersection of Digital Logic Design and Bioinformatics Engineering, MutaMac implements a specialized Application-Specific Integrated Circuit (ASIC) architecture optimized purely for stream-based variant scanning. By implementing state machines, parallel comparators, and carry chains wire-by-wire out of fundamental logic gates, the platform achieves execution times bounded purely by the gate propagation delay of the physical hardware clock cycles.

## How it works

Two ROMs hold the reference sequence (A) and the variant sequence (B) as 8-bit ASCII characters (`A`, `C`, `G`, `T`). An 8-bit address counter steps through both ROMs together.

1. A bank of eight XOR gates compares the two bytes bit by bit. An OR gate combines the results into one `Miss` signal that is high when the characters differ.
2. A D flip-flop samples that signal on the clock edge, which prevents short propagation glitches from being counted as mutations.
3. A second 8-bit counter increments on every mismatch, and its value drives the hexadecimal display.
4. When the address reaches 255, an 8-input AND gate stops the clock through the control latch, so the run ends cleanly.

## Features

- Built from the core, only from NAND, NOR, XOR, AND, OR and NOT gates, and bus and clock
- Reads characters directly as ASCII, with no separate encoding step
- Fully synchronous design driven by one master clock
- Start, stop and reset controls
- Live mismatch count on a dual 7-segment display

## Requirements

- Java 8 or later
- The [Digital](https://github.com/hneemann/Digital) simulator by H. Schweiger

## Usage

```bash
git clone https://github.com/7ahseeen/MutaMac.git
cd MutaMac
```

1. Put your sequences in `data/seqA.txt` (reference) and `data/seqB.txt` (variant). Write each character as 8-bit ASCII, separated by single spaces.
2. Open `main.dig` in Digital (*File > Open*).
3. Start the simulation, press **RESET**, then press **STA**.
4. Watch the display count mismatches. The run stops by itself at address 255.

## Repository layout

```
MutaMac/
├── main.dig                top-level circuit
├── Arithmetic/
│   └── fullAdder.dig       1-bit full adder
├── Control/
│   ├── controlUnit.dig     start/stop SR latch built from NOR gates
│   └── nuccDiff.dig        8-bit XOR comparator with OR reduction
├── Storage/
│   ├── counter_8bit.dig    8-bit synchronous counter
│   ├── d_flip_flop.dig     master-slave D flip-flop
│   └── d_latch.dig         D latch from NAND gates, with active-low clear
└── data/
    ├── seqA.txt            reference sequence
    └── seqB.txt            variant sequence
```

## Component Breakdown & Technical Specifications

### 1. Main System Core (`main.dig`)
The top-level coordination fabric. It routes power, links the synchronous buses, and hooks up user inputs (`STA` for Start, `RESET`, and the physical hardware `MASTER CLK` source).

* **Logic Loop Fix:** To eliminate simulator crashing via infinite feedback loops, the system implements a strict separation between tracking and clearing. An 8-input structural `AND` gate samples the primary address line. The instant it evaluates to `255` (`11111111`), it issues a persistent stop signal directly to the `STO` pin of the control latch, locking the clock distribution network in a static `0` state without wiping out memory indices or counts.
* **Glitch Filtration:** To prevent propagation delay sparks (ripple artifacts) from registering as fake mutations, the raw comparison stream is routed through an isolated tracking D Flip-Flop acting as a synchronous window filter before entering the accumulation counter.
<img width="1359" height="768" alt="Screenshot 2026-07-16 143311" src="https://github.com/user-attachments/assets/3dac92c1-6cb0-4627-b73b-12ef3b5209f1" />

### 2. Control Latch Engine (`Control/controlUnit.dig`)
The central execution brain of MutaMac is built out of a cross-coupled, bi-stable NOR-gate SR Latch configuration.

* **Operational Theory:** Pressing the `STA` button inputs a high pulse to the top gate, setting the `RUN` line to high. This opens the system's central `AND` gate, allowing the `MASTER CLK` signal to feed into the computational components.
* **Automatic Intercept:** When the system reaches the terminal sequence boundary, or if a manual `STO` pulse is generated, the bottom NOR gate flips the internal state instantly, pulling `RUN` to ground and freezing all operations in place until a manual hardware reset is triggered.
<img width="1359" height="768" alt="Screenshot 2026-07-16 143356" src="https://github.com/user-attachments/assets/3a884ae4-2c5c-44fc-832a-5c853387d648" />

### 3. Bitwise Genomic Matcher Array (`Control/nuccDiff.dig`)
A high-throughput parallel comparison array capable of evaluating data bytes instantly at the hardware layer.

* **Architecture:** It accepts two independent 8-bit buses ($R_0 \dots R_7$ from the reference ROM, and $S_0 \dots S_7$ from the target sequence ROM). Eight discrete, parallel XOR gates compare the corresponding bits line-by-line.
* **Reduction Layer:** The outputs of all eight XOR gates pass into a massive wide-input reduction OR gate. If any single bit mismatch is encountered anywhere inside the ASCII characters, the `Miss` wire instantly surges to `1`.
<img width="1359" height="768" alt="Screenshot 2026-07-16 143452" src="https://github.com/user-attachments/assets/0a5ae0ba-534c-40db-8719-820dabfc4ac1" />

### 4. 8-Bit Synchronous Cascade Counter (`Storage/counter_8bit.dig`)
To maintain clean phase transitions and total immunity from the multi-nanosecond timing race conditions inherent in simple ripple counters, MutaMac utilizes a highly optimized Synchronous Counter with Carry-Look-Ahead Cascade Enable Gate Logic.

* **Synchronous Clock Bus:** Every single D Flip-Flop stage shares the exact same `Master CLK` signal line directly. This guarantees that all bits change states at the exact same physical instant.
* **Conditional Enable Logic:** Toggling behavior is governed by a cascade chain of 2-input AND gates. A given bit will only flip its value on the rising clock edge if its own local enable line is driven high. The local enable line is active if and only if the primary control line (`Mis`) is active **AND** every single preceding lower-order flip-flop currently outputs a logic 1 ($Q_n = 1$).
* **Independent Local Feedback Loops:** Each stage contains an independent inverter loop that feeds its own inverted output ($\bar{Q}$) cleanly back to its own input ($D$). This isolates data registers completely from neighboring interference, resulting in perfect binary mathematical addition.
<img width="1359" height="768" alt="Screenshot 2026-07-16 143408" src="https://github.com/user-attachments/assets/c6715d19-71c5-4fc0-af14-6ef7e1a94945" />

### 5. Edge-Triggered Master-Slave Flip-Flops & Transparent Latches
The low-level state-retention foundation is built layer-by-layer up from fundamental logic primitives:

* **`d_latch.dig`:** Constructed purely out of cross-coupled NAND gates to establish a stable feedback storage loop. Includes an active-low asynchronous clear line (`CLR`) tied directly into the cross-coupled loops to instantly force a clean zero-state output when requested.
<img width="1359" height="768" alt="Screenshot 2026-07-16 143429" src="https://github.com/user-attachments/assets/84584d6f-4622-4681-a36f-696febbd315c" />

* **`d_flip_flop.dig`:** Combines two distinct transparent `d_latch` units linked together in a traditional Master-Slave configuration with an explicit inverter positioned along the `CLK` distribution wire. This ensures that the master stage samples data strictly during one half of the clock phase, while the slave stage latches and holds that value steady for the output during the opposite clock edge, delivering precise edge-triggered synchronization.
<img width="1359" height="768" alt="Screenshot 2026-07-16 143417" src="https://github.com/user-attachments/assets/ec36b8d3-b97e-4310-b199-c5a7acbc15e9" />


## Interconnect Routing & Signal Path Matrix

To replicate this architectural build exactly or trace the execution flow during testing, refer to the global system bus mapping table outlined below:

| Source Component | Output Signal Node | Target Destination Block | Input Port Destination | Bus Width | Signal Purpose / Functional Description |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **Control Board** | `STA` (Start Button) | `Control/controlUnit` | `STA` Pin Input | 1-Bit | Initiates the bi-stable latch to start computation cycle. |
| **Control Board** | `RESET` (Clear Key) | `Storage/counter_8bit` (Both) | `CLR` Pin Input | 1-Bit | Flushes the memory address index and mutation tally to zero. |
| **`Control/controlUnit`** | `RUN` Line State | Master Gating `AND` Gate | Input Port A | 1-Bit | Acts as the primary power gate for the main system clock line. |
| **Address Counter** | Outputs $Q_0 \dots Q_7$ | System Data Splitter | Multi-wire Bus Input | 8-Bit | Provides the current execution cycle step index value. |
| **System Data Splitter** | Address Bus Array | `ROM Array 1` & `ROM Array 2` | `A` (Address Port) | 8-Bit | Drives parallel lookup address queries inside the data arrays. |
| **System Data Splitter** | Address Bus Array | 8-Input System `AND` Gate | Parallel Inputs 0-7 | 8-Bit | Continuously evaluates the stream boundary state for the value 255. |
| **8-Input AND Gate** | Boundary Hit (`1`) | `Control/controlUnit` | `STO` Pin Input | 1-Bit | Forces an execution freeze the microsecond the array scan completes. |
| **Reference ROM 1** | Data Output Stream | `Control/nuccDiff` | Inputs $R_0 \dots R_7$ | 8-Bit | Streams the baseline reference genome character sequence (ASCII). |
| **Variant ROM 2** | Data Output Stream | `Control/nuccDiff` | Inputs $S_0 \dots S_7$ | 8-Bit | Streams the mutated target genome character sequence (ASCII). |
| **`Control/nuccDiff`** | Mismatch Detected | Sampling `Storage/d_flip_flop` | `D` Data Input | 1-Bit | Signals that the characters scanned at the current index are unequal. |
| **Mutation Counter** | Tally Bits $Q_0 \dots Q_7$ | Telemetry Output Panel | Dual Hex 7-Seg Panel | 8-Bit | Drives real-time hexadecimal counter outputs directly on screen. |

## Limitations

- Compares at most 256 positions, because the address counter is 8 bits wide
- Compares position by position, so it detects substitutions but not insertions or deletions
- Runs in simulation only; it has not been built as physical hardware

## Author

7ahseeen
