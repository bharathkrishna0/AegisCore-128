# AegisCore-128: AES Encryption/Decryption Accelerator

AegisCore-128 is a hardware accelerator for AES-128, the symmetric block cipher standardised by NIST in FIPS-197. A host processor writes a 128-bit key and a 128-bit data block over AXI4-Lite, starts the core, and reads back the encrypted or decrypted result.

The design is written in SystemVerilog/Verilog and targets Xilinx Artix-7. It computes one AES round per clock cycle and reuses the round logic, instead of building a separate copy for each round. It is verified with a UVM environment that compares the hardware output with a reference model.

| Core latency | Target clock | Fmax | System throughput | Functional coverage |
|:---:|:---:|:---:|:---:|:---:|
| 11 cycles | 100 MHz | ~102.72 MHz | 320 Mbps | 100% |

## Contents
- [Features](#features)
- [How AES-128 works](#how-aes-128-works)
- [Architecture](#architecture)
- [Register map](#register-map)
- [Programming guide](#programming-guide)
- [Verification](#verification)
- [Performance](#performance)
- [Getting started](#getting-started)
- [Project structure](#project-structure)

## Features
- AES-128 encryption and decryption (FIPS-197)
- One round per clock cycle
- 32-bit memory-mapped AXI4-Lite control
- One-cycle start pulse from a rising edge on `CTRL[0]`
- Output registers protected from bus writes
- `done` flag cleared automatically on each new start

## How AES-128 works

![AES-128 encryption, round by round](aes_rounds.gif)

The animation follows one block through all 10 rounds, using the FIPS-197 Appendix C.1 key and plaintext. It shows the algorithm's steps, not clock-cycle timing.

- **Same key both ways:** AES is symmetric, so the key that encrypts a block also decrypts it.
- **Key expansion:** the 128-bit key becomes 11 round keys, one for the start and one for each round.
- **Why four steps:** SubBytes adds non-linearity, ShiftRows and MixColumns spread each byte's influence across the block, and AddRoundKey makes the result depend on the key.
- **Decryption:** the inverse operations recover the plaintext, using the round keys in reverse order.

AES processes a 128-bit block held as a 4×4 byte matrix called the *state*. AES-128 uses a 128-bit key, expanded into 11 round keys.

```mermaid
flowchart LR
    A[Plaintext] --> B[AddRoundKey 0]
    B --> C["Rounds 1–9<br/>SubBytes → ShiftRows →<br/>MixColumns → AddRoundKey"]
    C --> D["Round 10<br/>SubBytes → ShiftRows →<br/>AddRoundKey"]
    D --> E[Ciphertext]
```

### SubBytes
Each byte is replaced using the S-box. This is the non-linear step (`SubBytes.v`, `sbox.v`).

<img src="https://commons.wikimedia.org/wiki/Special:FilePath/AES-SubBytes.svg" width="520" alt="AES SubBytes step">

### ShiftRows
Row *n* is rotated left by *n* bytes (`ShiftRows.v`).

<img src="https://commons.wikimedia.org/wiki/Special:FilePath/AES-ShiftRows.svg" width="520" alt="AES ShiftRows step">

### MixColumns
Each column is multiplied by a fixed matrix in GF(2⁸). The final round skips this step (`MixColumns.v`).

<img src="https://commons.wikimedia.org/wiki/Special:FilePath/AES-MixColumns.svg" width="520" alt="AES MixColumns step">

### AddRoundKey
The state is XORed with the round key (`ExpandKey.v` generates the keys).

<img src="https://commons.wikimedia.org/wiki/Special:FilePath/AES-AddRoundKey.svg" width="520" alt="AES AddRoundKey step">

<sub>Step diagrams: Matt Crypto, via Wikimedia Commons (public domain).</sub>

## Architecture

```mermaid
flowchart TD
    H[Host / AXI4-Lite master] <--> S[AXI4-Lite slave<br/>register buffer]
    S -- key, data, start, mode --> E[Encryption core]
    S -- key, data, start, mode --> D[Decryption core]
    E --> M[Output mux]
    D --> M
    M -- result, done --> S
```

`enc_dec_en` steers the start pulse and selects the output.

**Design decisions**
- A single `slv_mem` array holds all registers, avoiding multiple drivers.
- One `always_ff` block sets write priority: AES done > start pulse > AXI write.
- Registers 8–11 (`DOUT`) can only be written by the AES core.

## Register map

| Offset | Name | Access | Description |
|---|---|---|---|
| `0x00–0x0C` | `KEY[0:3]` | Write | 128-bit key |
| `0x10–0x1C` | `DIN[0:3]` | Write | Input block |
| `0x20–0x2C` | `DOUT[0:3]` | Read | Output block |
| `0x30` | `CTRL` | Write | bit 0 `start`, bit 1 `enc_dec_en`, bit 2 `key_en` |
| `0x34` | `STATUS` | Read/Write | bit 0 `done` |
| `0x38–0x3C` | — | — | Reserved |

## Programming guide

1. Write the key to `KEY[0:3]`.
2. Write the input block to `DIN[0:3]`.
3. Write `CTRL` with the mode, `key_en` and `start` set.
4. Poll `STATUS[0]` until it reads 1.
5. Read the result from `DOUT[0:3]`.
6. Clear `CTRL[0]` so that the next start produces a rising edge.

## Verification

```mermaid
flowchart LR
    SQ[Sequence] --> DR[AXI4-Lite driver] --> DUT[DUT]
    DUT --> MO[Monitor] --> SB[Scoreboard<br/>+ reference predictor]
```

- Constrained-random keys and input blocks
- Directed known-answer tests
- Reference model comparison in the scoreboard
- Functional cover groups for modes, boundary values and back-to-back transactions

**Example known-answer vector (FIPS-197 Appendix C.1)**

| Field | Value |
|---|---|
| Key | `000102030405060708090a0b0c0d0e0f` |
| Plaintext | `00112233445566778899aabbccddeeff` |
| Ciphertext | `69c4e0d86a7b0430d8cdb78070b4c55a` |

### Simulation waveform
![AXI4-Lite simulation waveform](Waveform.png)

- **0–300 ns:** key and plaintext are written over AXI4-Lite.
- **300–500 ns:** the core runs the encryption.
- **500–700 ns:** the output is read from `0x20`–`0x2C`.

## Performance

| Metric | Value |
|---|---|
| Target clock | 100 MHz |
| Fmax | ~102.72 MHz |
| WNS | +0.265 ns |
| Core latency | 11 cycles |
| System latency, including AXI | ~40 cycles |
| System throughput (128 bits / 40 cycles at 100 MHz) | 320 Mbps |

## Getting started

**Requirements:** Vivado 2024.x, and a simulator with UVM support.

1. Clone the repository.
2. Create a Vivado project for `xc7a35tcpg236-1` (Basys 3).
3. Add all `.v` and `.sv` files.
4. For simulation, set `AES_AXI_Lite_slave_tb` as the simulation top.
5. Run the simulation and check that the scoreboard reports no errors.
6. For implementation, apply the XDC constraints, then run synthesis and place and route.

## Project structure

```
├── AES_encryption_decryption_top.v   # Encryption/decryption wrapper
├── AES_encryption_core.v             # Iterative encryption FSM
├── AES_decryption_core.v             # Equivalent Inverse Cipher FSM
├── AES_AXI_Lite_slave.sv             # AXI4-Lite slave and register map
├── ExpandKey.v                       # Key schedule
├── SubBytes.v / InvSubBytes.v        # Byte substitution
├── ShiftRows.v / InvShiftRows.v      # Row shifts
├── MixColumns.v / InvMixColumns.v    # Column mixing
├── sbox.v / InvSbox.v                # S-box lookup tables
├── mix_single_column.v               # Single-column MixColumns
├── inv_mix_single_column.v           # Single-column InvMixColumns
└── *_tb.sv                           # UVM and directed testbenches
```

---

<p align="center"><b>Made by Bharat Krishna</b></p>
