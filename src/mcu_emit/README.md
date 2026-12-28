# `libzed::mcu_emit` — Bare-Metal MCU Instruction Encoders & Firmware Image Codecs

`libzed::mcu_emit` (`src/mcu_emit/`) is a pure-Zed bare-metal instruction encoder/decoder and
firmware image toolchain with **zero ambient capabilities (`PortCaps = []`)** and **zero external
assembler/SDK dependencies**.

It covers three microcontroller ISAs plus complete firmware image packaging and static resource
certification:

1. **ARM Cortex-M Thumb-1 (16-bit) & Thumb-2 (32-bit) (`thumb`)**:
   Algorithmic checked encoder and lossless round-trip decoder (`ThumbInst` -> `encode_thumb` /
   `encode_thumb_packed` / `encode_thumb_bytes` <-> `decode_thumb` / `decode_thumb_packed`) covering
   24 ALU, load/store, push/pop, branch/link (`BL`), and system (`NOP`, `WFI`, `CPSID`, `CPSIE`)
   instructions with strict register, immediate, alignment, and range guards (`ThumbError`).
2. **RISC-V Embedded `RV32IMAC` (`rv32`)**:
   Checked 32-bit RV32IM + 16-bit RVC compressed instruction encoder and lossless decoder (`Rv32Inst`,
   27 instructions including `LUI`, `AUIPC`, `JAL`, `JALR`, branches, `LW`/`SW`, `MUL`/`DIV`, and
   `C.ADDI`/`C.LW`/`C.SW`/`C.JR`/`C.RET`) with typed `Rv32Error` guards.
3. **AVR8 (`ATmega328P` / `ATmega2560`) (`avr8`)**:
   Checked 16-bit AVR instruction encoder and lossless decoder (`AvrInst`, 18 instructions including
   register ALU, `LDI`, `IN`/`OUT`, `SBI`/`CBI`, `RJMP`/`RCALL`, `RET`/`RETI`, `BREQ`/`BRNE`) with
   typed `AvrError` guards (`#invalidReg`, `#invalidIoPort`, `#invalidBit`, etc.).
4. **Cortex-M Vector Tables, Static Call-Stack Budgets & Intel HEX / UF2 Codecs (`firmware_image`, `firmware_hex_util`)**:
   Synthesizes little-endian Cortex-M interrupt vector tables (automatically setting the Thumb LSB),
   verifies static flash, SRAM, and acyclic call-graph stack depth (`verify_firmware_budget`, rejecting
   cycles with `#cycleInCallGraph`), and encodes/decodes raw BIN, Intel HEX (records `00`, `01`, `04`
   with checksum verification), and Microsoft UF2 (512-byte blocks carrying 256-byte payloads with
   official `UF2_FAMILY` IDs for RP2040, RP2350, STM32F4, and ESP32-C3).

## 1. Quick Start — Encoding Thumb-1/2, RV32IMAC & AVR8 Streams

```zed
import src.mcu_emit.avr8.{AvrInst, decode_avr8, encode_avr8, encode_avr8_bytes};
import src.mcu_emit.rv32.{Rv32Inst, decode_rv32, encode_rv32, encode_rv32_bytes};
import src.mcu_emit.thumb.{ThumbInst, decode_thumb, encode_thumb, encode_thumb_bytes};

example_encode_isos() -> bool {
    thumb_ok = match encode_thumb_bytes([
        #movImm(0, 42),
        #addImm(0, 8),
        #bx(14),
    ]) {
        (#invalidReg | #immOutOfRange | #branchOutOfRange | #unalignedBranch | #invalidOpcode) -> false,
        bs -> bs.len == 6,
    };

    rv32_ok = match encode_rv32_bytes([
        #addi(10, 0, 7),
        #cAddi(10, 3),
        #cRet,
    ]) {
        (#invalidReg | #immOutOfRange | #branchOutOfRange | #unalignedBranch | #invalidOpcode) -> false,
        bs -> bs.len == 8,
    };

    avr_ok = match encode_avr8_bytes([
        #ldi(16, 0x55),
        #outPort(0x05, 16),
        #ret,
    ]) {
        (#invalidReg | #invalidIoPort | #invalidBit | #immOutOfRange | #branchOutOfRange | #invalidOpcode) -> false,
        bs -> bs.len == 6,
    };

    thumb_ok && rv32_ok && avr_ok
}
```

## 2. Cortex-M Vector Table, Static Stack Budget & Intel HEX / UF2 Emission

```zed
import src.mcu_emit.firmware_image.{
    CallFrameSpec,
    FirmwareBudget,
    UF2_FAMILY,
    VectorTableSpec,
    decode_ihex,
    decode_uf2,
    emit_cortex_m_vectors,
    emit_ihex,
    emit_raw_bin,
    emit_uf2,
    verify_firmware_budget,
};
import src.mcu_emit.thumb.{encode_thumb_bytes};

example_firmware_image() -> bool {
    vecs = emit_cortex_m_vectors(VectorTableSpec(
        initial_msp: 0x20004000,
        reset_addr: 0x08000040,
        nmi_addr: 0x08000080,
        hardfault_addr: 0x08000090,
        systick_addr: 0x080000A0,
        irq_addrs: [0x080000B0],
    ));

    budget_ok = match verify_firmware_budget(FirmwareBudget(
        flash_limit: 65536,
        sram_limit: 16384,
        stack_limit: 2048,
        flash_used: 1024,
        static_sram_used: 512,
        call_graph: [
            CallFrameSpec(fn_id: 0, frame_bytes: 64, callees: [1]),
            CallFrameSpec(fn_id: 1, frame_bytes: 48, callees: []),
        ],
    )) {
        (#flashExceeded | #sramExceeded | #stackExceeded | #cycleInCallGraph | #badChecksum | #badRecord | #badMagic | #badBlockSize) -> false,
        rep -> rep.max_stack_depth == 112 && rep.total_sram_used == 624,
    };

    match encode_thumb_bytes([#movImm(0, 1), #wfi, #bx(14)]) {
        (#invalidReg | #immOutOfRange | #branchOutOfRange | #unalignedBranch | #invalidOpcode) -> false,
        code -> {
            img = emit_raw_bin(vecs, code);
            hex_text = emit_ihex(0x08000000, img);
            uf2 = emit_uf2(0x10000000, img, UF2_FAMILY[#rp2040]);
            hex_ok = match decode_ihex(hex_text) {
                (#flashExceeded | #sramExceeded | #stackExceeded | #cycleInCallGraph | #badChecksum | #badRecord | #badMagic | #badBlockSize) -> false,
                seg -> seg.base_addr == 0x08000000 && seg.bytes.len == img.len,
            };
            uf2_ok = match decode_uf2(uf2) {
                (#flashExceeded | #sramExceeded | #stackExceeded | #cycleInCallGraph | #badChecksum | #badRecord | #badMagic | #badBlockSize) -> false,
                u -> u.family_id == UF2_FAMILY[#rp2040] && u.bytes.len == img.len,
            };
            budget_ok && hex_ok && uf2_ok
        },
    }
}
```

## 3. Public API Reference

### ARM Cortex-M Thumb-1 / Thumb-2 (`src/mcu_emit/thumb.zed`)

| Symbol / Function | Signature / Purpose |
|---|---|
| `ThumbError` | `#invalidReg \| #immOutOfRange \| #branchOutOfRange \| #unalignedBranch \| #invalidOpcode` |
| `ThumbInst` | 24-variant union: `#movImm`, `#addReg`, `#subReg`, `#addImm`, `#subImm`, `#cmpImm`, `#lslImm`, `#lsrImm`, `#asrImm`, `#andReg`, `#eorReg`, `#orrReg`, `#ldrImm`, `#strImm`, `#push`, `#pop`, `#bUncond`, `#bCond`, `#bl`, `#bx`, `#nop`, `#wfi`, `#cpsid`, `#cpsie` |
| `encode_thumb_packed(inst)` / `decode_thumb_packed(packed)` | Encodes/decodes a single Thumb-1 (16-bit) or Thumb-2 (32-bit `BL`) packed word |
| `encode_thumb(inst)` / `decode_thumb(words)` | Encodes/decodes 1 or 2 halfwords (`[int]`) |
| `encode_thumb_bytes(insts)` | Encodes an instruction list into a little-endian byte stream (`[int] \| ThumbError`) |
| `encode_thumb_add_imm_scalar(rd, imm8)` / `decode_thumb_add_imm_sum(hw)` | Zero-allocation `O(1)` scalar encode/decode benchmark kernels |

### RISC-V Embedded `RV32IMAC` (`src/mcu_emit/rv32.zed`)

| Symbol / Function | Signature / Purpose |
|---|---|
| `Rv32Error` | `#invalidReg \| #immOutOfRange \| #branchOutOfRange \| #unalignedBranch \| #invalidOpcode` |
| `Rv32Inst` | 27-variant union: `#lui`, `#auipc`, `#jal`, `#jalr`, `#beq`, `#bne`, `#blt`, `#bge`, `#lw`, `#sw`, `#addi`, `#slti`, `#xori`, `#ori`, `#andi`, `#slli`, `#srli`, `#srai`, `#add`, `#sub`, `#mul`, `#divSigned`, `#cAddi`, `#cLw`, `#cSw`, `#cJr`, `#cRet` |
| `encode_rv32(inst)` / `decode_rv32(word)` | Encodes/decodes a 32-bit RV32IM or 16-bit RVC instruction word |
| `encode_rv32_bytes(insts)` | Encodes mixed 32-bit/16-bit instructions into little-endian bytes (`[int] \| Rv32Error`) |
| `encode_rv32_addi_scalar(rd, rs1, imm12)` / `decode_rv32_addi_sum(word)` | Zero-allocation `O(1)` scalar encode/decode benchmark kernels |

### AVR8 (`src/mcu_emit/avr8.zed`)

| Symbol / Function | Signature / Purpose |
|---|---|
| `AvrError` | `#invalidReg \| #invalidIoPort \| #invalidBit \| #immOutOfRange \| #branchOutOfRange \| #invalidOpcode` |
| `AvrInst` | 18-variant union: `#nop`, `#mov`, `#add`, `#sub`, `#andReg`, `#orReg`, `#eorReg`, `#ldi`, `#inPort`, `#outPort`, `#sbi`, `#cbi`, `#rjmp`, `#rcall`, `#ret`, `#reti`, `#breq`, `#brne` |
| `encode_avr8(inst)` / `decode_avr8(word)` | Encodes/decodes a 16-bit AVR instruction word |
| `encode_avr8_bytes(insts)` | Encodes an AVR instruction list into little-endian bytes (`[int] \| AvrError`) |
| `encode_avr8_ldi_scalar(rd, imm8)` / `decode_avr8_ldi_sum(word)` | Zero-allocation `O(1)` scalar encode/decode benchmark kernels |

### Firmware Image & Budgets (`src/mcu_emit/firmware_image.zed`, `firmware_hex_util.zed`)

| Symbol / Function | Signature / Purpose |
|---|---|
| `FirmwareError` | `#flashExceeded \| #sramExceeded \| #stackExceeded \| #cycleInCallGraph \| #badChecksum \| #badRecord \| #badMagic \| #badBlockSize` |
| `VectorTableSpec` / `emit_cortex_m_vectors(spec)` | Synthesizes little-endian Cortex-M vector table with Thumb bit set on handlers |
| `emit_raw_bin(vectors, code)` | Concatenates vector table and machine code bytes |
| `CallFrameSpec` / `FirmwareBudget` / `BudgetSummary` / `verify_firmware_budget(b)` | Static flash, SRAM, and DFS call-graph stack-depth verifier (rejects cycles) |
| `FirmwareSegment` / `emit_ihex(base_addr, payload)` / `decode_ihex(hex_text)` | Intel HEX encoder & checksum-verified contiguous decoder |
| `Uf2Image` / `UF2_FAMILY` / `UF2_MAGIC` / `emit_uf2(base_addr, payload, family_id)` / `decode_uf2(uf2_bytes)` | Microsoft UF2 512-byte block encoder & magic/sequence-verified decoder (`#rp2040`, `#rp2350Arm`, `#stm32f4`, `#esp32c3`) |
| `push_u32_le` / `read_u32_le` / `hex_nibble` / `byte_to_hex` / `parse_hex_char` / `parse_hex_byte` / `push_zeros` | Low-level little-endian word and ASCII hex helpers (`firmware_hex_util.zed`) |

## 4. Submodule & Contents Map (`src/mcu_emit/`)

| File | LOC | Role & Contents |
|---|---:|---|
| `src/mcu_emit/thumb.zed` | 407 | ARM Cortex-M Thumb-1 / Thumb-2 checked encoder & lossless decoder |
| `src/mcu_emit/rv32.zed` | 464 | RISC-V `RV32IMAC` (32-bit + 16-bit RVC) checked encoder & lossless decoder |
| `src/mcu_emit/avr8.zed` | 236 | AVR8 (`ATmega328P`/`ATmega2560`) 16-bit checked encoder & lossless decoder |
| `src/mcu_emit/firmware_image.zed` | 500 | Cortex-M vector tables, static call-stack budget verifier, Intel HEX, UF2, and raw BIN codecs |
| `src/mcu_emit/firmware_hex_util.zed` | 106 | Little-endian `u32` and ASCII hexadecimal encode/parse utilities |
| `src/mcu_emit/parity_driver.zed` | 193 | 4-way differential parity driver (`main() -> 11111`) |
| `src/mcu_emit/bench_pmu.zed` | 180 | Hardware-PMU `1x -> 8x` scaling benchmarks and fail-closed negative controls |
| `src/mcu_emit/mcu_emit_test.zed` | 409 | Core unit, round-trip, and negative-control test suite |
| `src/mcu_emit/tests/thumb_tests.zed` | 208 | Exhaustive encoder guard & invalid-opcode tests for `thumb` |
| `src/mcu_emit/tests/rv32_tests.zed` | 138 | Exhaustive encoder guard & invalid-opcode tests for `rv32` |
| `src/mcu_emit/tests/avr8_hex_tests.zed` | 139 | Exhaustive tests for `avr8` and `firmware_hex_util` |
| `src/mcu_emit/tests/firmware_image_tests.zed` | 247 | Exhaustive budget, Intel HEX, and UF2 tests for `firmware_image` |
| `src/mcu_emit/tests/mcu_emit_drivers_tests.zed` | 63 | Coverage tests for `bench_pmu` and `parity_driver` |

## 5. Running Tests

From the `libzed` repository root:

```bash
# Type-check test suites and drivers
zedc check src/mcu_emit/mcu_emit_test.zed
zedc check src/mcu_emit/parity_driver.zed
zedc check src/mcu_emit/bench_pmu.zed
zedc check src/mcu_emit/tests/thumb_tests.zed
zedc check src/mcu_emit/tests/rv32_tests.zed
zedc check src/mcu_emit/tests/avr8_hex_tests.zed
zedc check src/mcu_emit/tests/firmware_image_tests.zed
zedc check src/mcu_emit/tests/mcu_emit_drivers_tests.zed

# Run the 4-way parity driver (returns 11111 on full pass)
zedc run src/mcu_emit/parity_driver.zed
```
