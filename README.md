# Modular 8-Bit CPU & Gate-Level ALU

**Logisim-evolution v5.0.0 Project**

## Images
![main](main.png)
![ALU](ALU.png)
## Project Overview

This project is a custom, modular 8-bit Central Processing Unit (CPU) designed and simulated in Logisim-evolution. The Arithmetic Logic Unit (ALU) and Control Unit are constructed strictly from foundational logic gates (`AND`, `OR`, `XOR`, `NOT`) without relying on built-in arithmetic or shifter blocks.

The CPU integrates a Program Counter, Instruction ROM, Control Unit, Register File, Multiplexers, and a 4-bit Status Flags register to execute stored 16-bit instructions autonomously on every clock cycle.

* **File:** `Modular_8bit_CPU_Complete.circ`
* **Tool:** [Logisim-evolution v5.0.0](https://github.com/logisim-evolution/)

---

## System Architecture & Modules

The circuit is organized hierarchically into modular subcircuits:

### 1. `main` (Top-Level CPU Datapath)
* **System Control:** `CLK` (Clock) and `RST` (Reset) inputs.
* **Fetch Stage:** `PC_8bit` feeding a `256x16`-bit Instruction ROM (`PROG_ROM`).
* **Decode Stage:** 16-bit instruction splitter and gate-level `CONTROL_UNIT`.
* **Execute Stage:** 2-to-1 Bus MUX, `Reg_A`, `Reg_B`, `ALU_8bit`, `Reg_OUT`, and a 4-bit `FLAGS` register (`Z`, `N`, `C`, `V`).
* **Monitor Output:** Live hex/binary pins for PC, Instruction, Registers, ALU result, Status Flags, and `HALTED` indicator.

### 2. `ALU_8bit` (Modular 8-Bit ALU)
Combines all arithmetic, logic, and shift subcircuits using two 16-to-1 Multiplexers controlled by a 4-bit `OPCODE` (one for the 8-bit result and one for the Carry flag).

**Subcircuits inside `ALU_8bit`:**
* **`Full_Adder_1bit`:** 1-bit full adder built from 2 `XOR`, 2 `AND`, and 1 `OR` gate.
* **`ADD_SUB_8bit`:** 8-bit ripple-carry adder/subtractor using 8x `Full_Adder_1bit` and 8x `XOR` gates for two's complement subtraction. Outputs Result, Carry-Out (`C`), and Signed Overflow (`V = C7 XOR C8`).
* **`LOGIC_UNIT_8bit`:** 8-bit bitwise `AND`, `OR`, `XOR`, and `NOT` gates. `NAND`, `NOR`, and `XNOR` are derived by passing `AND`/`OR`/`XOR` through `NOT` gates.
* **`SHIFTER_8bit`:** 1-bit Logical Shift Left (`SHL`) and Logical Shift Right (`SHR`) implemented via pure wiring/splitters, routing the shifted-out bit to the Carry flag.
* **`ZERO_FLAG_8bit`:** Detects when `ALU_OUT == 0x00` using a 7-gate `OR` tree followed by a `NOT` gate.

### 3. `PC_8bit` (8-Bit Program Counter)
Reuses `ADD_SUB_8bit` (with `B = 0x01`, `SUB = 0`) to compute `PC + 1`. Includes a 2-to-1 MUX to support unconditional/conditional jumps and freezes when `HALT` is asserted.

### 4. `CONTROL_UNIT` (Instruction Decoder)
Purely combinational logic (`NOT`, `AND`, `OR` gates) that decodes the 4-bit instruction opcode and drives `SRC_SEL`, `LOAD_A`, `LOAD_B`, `LOAD_OUT`, `LOAD_FLAGS`, `PC_JUMP`, and `HALT`.

---

## Instruction Set Architecture (ISA)

Each instruction in `PROG_ROM` is 16 bits wide:

```text
[ 15 .. 12 ]  |  [ 11 .. 8 ]  |  [ 7 .. 0 ]
   INSTR      |     ALU_OP    |     IMM
```

* **`INSTR` (4-bit):** Instruction type decoded by `CONTROL_UNIT`.
* **`ALU_OP` (4-bit):** Operation code passed directly to `ALU_8bit`.
* **`IMM` (8-bit):** Immediate data value or 8-bit ROM jump target address.

### Instruction Table

| INSTR | Mnemonic | Operation |
| :---: | :--- | :--- |
| `0x0` | `NOP` | No operation (`PC = PC + 1`) |
| `0x1` | `LDI_A imm` | Load 8-bit immediate into `Reg_A` |
| `0x2` | `LDI_B imm` | Load 8-bit immediate into `Reg_B` |
| `0x3` | `ALU_A op` | `Reg_A = ALU(Reg_A, Reg_B, op)`; update `FLAGS` |
| `0x4` | `ALU_B op` | `Reg_B = ALU(Reg_A, Reg_B, op)`; update `FLAGS` |
| `0x5` | `ALU_OUT op` | `Reg_OUT = ALU(Reg_A, Reg_B, op)`; update `FLAGS` |
| `0x6` | `JMP addr` | Unconditional jump: `PC = addr` |
| `0x7` | `JZ addr` | Jump if Zero flag (latched `FLAG_Z == 1`): `PC = addr` |
| `0xF` | `HALT` | Stop execution (freeze PC, assert `HALTED = 1`) |

### ALU Opcode Table (Bits `11..8`)

| Opcode | Hex | Operation | Expression | Flags Updated |
| :---: | :---: | :---: | :--- | :--- |
| `0000` | `0x0` | `ADD` | `A + B` | `Z`, `N`, `C`, `V` |
| `0001` | `0x1` | `SUB` | `A - B` (2's complement) | `Z`, `N`, `C`, `V` |
| `0010` | `0x2` | `AND` | `A & B` | `Z`, `N` |
| `0011` | `0x3` | `OR` | `A \| B` | `Z`, `N` |
| `0100` | `0x4` | `XOR` | `A ^ B` | `Z`, `N` |
| `0101` | `0x5` | `NOT` | `~A` | `Z`, `N` |
| `0110` | `0x6` | `NAND` | `~(A & B)` | `Z`, `N` |
| `0111` | `0x7` | `NOR` | `~(A \| B)` | `Z`, `N` |
| `1000` | `0x8` | `XNOR` | `~(A ^ B)` | `Z`, `N` |
| `1001` | `0x9` | `SHL` | `A << 1` | `Z`, `N`, `C` (bit 7 out) |
| `1010` | `0xA` | `SHR` | `A >> 1` | `Z`, `N`, `C` (bit 0 out) |
| `B..F` | `B..F` | Reserved | `0x00` | `--` |

### Status Flags (Latched on ALU instructions)
* **`Z` (Zero):** `1` when `ALU_OUT == 0x00`.
* **`N` (Negative):** Copy of MSB (bit 7) of `ALU_OUT` (signed two's complement).
* **`C` (Carry):** Carry-out from `ADD`/`SUB`, or shifted-out bit from `SHL`/`SHR`.
* **`V` (Overflow):** Signed arithmetic overflow (`C7 XOR C8`) during `ADD`/`SUB`.

---

## How to Run & Test in Logisim-evolution

1. Open **Logisim-evolution v5.0.0** and load `Modular_8bit_CPU_Complete.circ`.
2. In the top menu bar, verify that:
   * **Simulate -> Simulation Enabled** is **CHECKED**.
   * **Simulate -> Auto-Propagate** (`Ctrl+E`) is **CHECKED**.
3. Select the **Poke Tool** (hand icon) in the toolbar.
4. Click `RST` once to set it to `1`, then click it again to return it to `0`. All registers and `PC_VAL` will reset to `0x00`.
5. Step through the program either by:
   * Clicking `CLK` manually (`0 -> 1 -> 0`) for each instruction cycle, **OR**
   * Enabling **Simulate -> Auto-Tick Enabled** (`Ctrl+K`) at 1 Hz.

---

## Pre-Loaded Demo Program Trace

`PROG_ROM` is pre-loaded with a 16-instruction test suite verifying arithmetic, bitwise logic, shifting, signed overflow, conditional branching, and halting:

| Cycle | PC_VAL | INSTR_HEX | Assembly | State After Rising Edge |
| :---: | :---: | :---: | :--- | :--- |
| `0` | `0x00` | `1005` | `LDI_A 0x05` | `Reg_A = 0x05` |
| `1` | `0x01` | `2003` | `LDI_B 0x03` | `Reg_B = 0x03` |
| `2` | `0x02` | `5000` | `ALU_OUT ADD` | `Reg_OUT = 0x08` |
| `3` | `0x03` | `3000` | `ALU_A ADD` | `Reg_A = 0x08` |
| `4` | `0x04` | `5100` | `ALU_OUT SUB` | `Reg_OUT = 0x05` (`C=1`) |
| `5` | `0x05` | `5400` | `ALU_OUT XOR` | `Reg_OUT = 0x0B` |
| `6` | `0x06` | `5900` | `ALU_OUT SHL` | `Reg_OUT = 0x10` |
| `7` | `0x07` | `107F` | `LDI_A 0x7F` | `Reg_A = 0x7F` (+127 signed) |
| `8` | `0x08` | `2001` | `LDI_B 0x01` | `Reg_B = 0x01` |
| `9` | `0x09` | `5000` | `ALU_OUT ADD` | `Reg_OUT = 0x80` (`V=1` Overflow, `N=1`) |
| `10` | `0x0A` | `1005` | `LDI_A 0x05` | `Reg_A = 0x05` |
| `11` | `0x0B` | `2005` | `LDI_B 0x05` | `Reg_B = 0x05` |
| `12` | `0x0C` | `3100` | `ALU_A SUB` | `Reg_A = 0x00` (`Z=1` Zero Flag) |
| `13` | `0x0D` | `700F` | `JZ 0x0F` | Branch taken! Skips `0x0E` (`10FF`) |
| `14+` | `0x0F` | `F000` | `HALT` | `HALTED = 1`; PC frozen at `0x0F` |

---

## Writing Custom Programs

To run your own machine code:

1. Right-click the `PROG_ROM` component on the `main` circuit.
2. Select **"Edit Contents..."** to open the hex editor.
3. Enter 4-digit hex instructions following the `[INSTR][ALU_OP][IMM]` format (for example, `100A` loads `0x0A` into `Reg_A`; `5000` outputs `A + B` to `Reg_OUT`).
4. Close the editor, pulse `RST` (`1 -> 0`), and tick `CLK` to execute.
