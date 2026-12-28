# `libzed::arduino` — Dimensional-Unit Microcontroller HAL & Deterministic Bus Simulator

`libzed::arduino` (`src/arduino/`) is a pure-Zed microcontroller Hardware Abstraction Layer (HAL),
dimensional-unit embedded math library, and deterministic zero-ambient-port hardware simulator with
**zero ambient capabilities (`PortCaps = []`)** and **zero C dependencies**.

It provides two complementary HAL layers plus physical-unit helpers and an interrupt-safe sketch loop:

1. **Dimensional-Unit Embedded Primitives (`units`)**:
   Uses Zed's built-in physical units (`ms`, `us`, `Hz`, `V`, `mV`, `mA`, `V/A`) to prevent unit mix-ups
   in AVR/ARM timer prescaler search (`timer_prescaler`), PWM duty/pulse-width conversion, Ohm's law,
   voltage dividers, ADC count/millivolt scaling, and UART baud-rate tolerance verification.
2. **Board Specs & Classic MockBoardBus HAL (`boards`, `buses`, `hal`, `sketch_loop`)**:
   Declarative board tables for 6 families (`#uno`, `#mega`, `#rp2040`, `#esp32c3`, `#stm32f4`, `#teensy4`),
   `O(1)` 128-bit bitmask pin-conflict tracking (`PinClaimTable`), GPIO/PWM/ADC/servo/debounce/WS2812B
   NeoPixel GRB drivers, deterministic UART/I2C/SPI bus simulation (`MockBoardBus`), and a bounded
   interrupt-safe `IrqRing` + reactive `SketchState` loop (`#dropOldest | #dropNewest | #rejectFull`).
3. **Capability-Typed `PortCaps` Mock-MMIO HAL (`boards_uno_rp2040_esp32`, `hal_gpio_pwm_adc`, `hal_serial_dma`)**:
   Distinct typed peripheral handle structs (`GpioInPin`, `GpioOutPin`, `PwmPin`, `AdcPin`, `UartPort`,
   `I2cPort`, `SpiPort`, `DmaChannel`) carrying per-pin hardware `PortCaps` masks over `MockMmioBus`
   across `#uno`, `#nano`, `#mega`, `#rp2040`, `#esp32`, and `#teensy4`, eliminating cross-mode pin bugs
   and DMA channel conflicts at the API boundary.

## 1. Quick Start — Physical Units, Board Pin Claims & NeoPixel / HAL

```zed
import src.arduino.boards.{board_spec};
import src.arduino.buses.{
    bus_claim_pin,
    bus_new,
    bus_set_adc_raw,
};
import src.arduino.hal.{
    analog_read,
    debounce_new,
    debounce_step,
    digital_out_level,
    digital_write,
    neopixel_encode_grb,
    pwm_write,
    servo_pulse_us,
};
import src.arduino.units.{timer_prescaler, uart_baud_verify};

example_arduino_hal() -> bool {
    uno = board_spec(#uno);
    timer_ok = match timer_prescaler(uno.cpu_hz, 1000.0 with units("Hz"), 65535) {
        (#invalidFreq | #unachievableRate) -> false,
        cfg -> cfg.prescaler >= 1 && cfg.top > 0,
    };
    baud_ok = match uart_baud_verify(uno.cpu_hz, 9600.0 with units("Hz"), 2.0) {
        (#invalidFreq | #baudErrorTooHigh) -> false,
        chk -> chk.error_pct <= 2.0,
    };

    bus0 = bus_new(#uno);
    led_ok = match bus_claim_pin(bus0, 13, #digitalOut) {
        (#pinOutOfRange | #pinConflict | #unsupportedMode) -> false,
        bus1 -> match digital_write(bus1, 13, true) {
            (#pinNotClaimed | #unsupportedMode) -> false,
            bus2 -> digital_out_level(bus2, 13),
        },
    };

    (db1, edge) = debounce_step(debounce_new(false, 20), true, 25);
    grb = neopixel_encode_grb(255, 128, 64);
    servo_ok = match servo_pulse_us(90.0) {
        #invalidAngle -> false,
        pulse -> (pulse without units("us")) == 1500.0,
    };

    timer_ok && baud_ok && led_ok && db1.stable && edge && grb.len == 24 && servo_ok
}
```

## 2. Capability-Typed `PortCaps` Mock-MMIO HAL (GPIO, PWM, ADC, UART, DMA)

Use `boards_uno_rp2040_esp32`, `hal_gpio_pwm_adc`, and `hal_serial_dma` when you want distinct
typed handle structs (`GpioOutPin`, `PwmPin`, `AdcPin`, `UartPort`, `DmaChannel`) that prevent
passing an input pin to `gpio_write` or colliding on pins/DMA channels.

```zed
import src.arduino.hal_gpio_pwm_adc.{
    adc_read_mv,
    claim_adc,
    claim_gpio_out,
    claim_pwm,
    gpio_read_out,
    gpio_write,
    mmio_inject_adc_mv,
    mock_mmio_new,
    pwm_read_ccr,
    pwm_set_duty,
};
import src.arduino.hal_serial_dma.{
    claim_dma,
    claim_uart,
    dma_mem_copy,
    dma_mem_read,
    dma_mem_write,
    mmio_inject_uart_rx,
    uart_read_all,
    uart_write_bytes,
};

example_mmio_rp2040() -> bool {
    b0 = mock_mmio_new(#rp2040);
    match claim_gpio_out(b0, 25) {
        (#pinOutOfRange | #pinConflict | #unsupportedMode) -> false,
        (b1, led) -> {
            b2 = gpio_write(b1, led, true);
            match claim_pwm(b2, 2, 1000.0 with units("Hz")) {
                (#pinOutOfRange | #pinConflict | #unsupportedMode | #invalidFreq | #unachievableRate) -> false,
                (b3, pwm) -> match pwm_set_duty(b3, pwm, 50.0) {
                    #invalidDuty -> false,
                    b4 -> match claim_dma(b4, 0) {
                        (#dmaUnsupported | #dmaOutOfRange | #dmaChannelConflict) -> false,
                        (b5, ch) -> match dma_mem_write(b5, ch, 0, [10, 20, 30, 40]) {
                            #dmaOutOfBounds -> false,
                            b6 -> match dma_mem_copy(b6, ch, 0, 8, 4) {
                                #dmaOutOfBounds -> false,
                                b7 -> match dma_mem_read(b7, ch, 8, 4) {
                                    #dmaOutOfBounds -> false,
                                    copied -> gpio_read_out(b7, led)
                                        && pwm_read_ccr(b7, pwm) > 0
                                        && copied.len == 4,
                                },
                            },
                        },
                    },
                },
            }
        },
    }
}
```

## 3. Deterministic Interrupt-Safe Sketch Loop (`IrqRing` & `SketchState`)

`src.arduino.sketch_loop` pre-allocates a bounded `IrqRing` once during `sketch_setup` so steady-state
ISR event dispatch runs deterministically with explicit overflow semantics (`#dropOldest`,
`#dropNewest`, or `#rejectFull`).

```zed
import src.arduino.sketch_loop.{
    irq_push,
    sketch_loop_step,
    sketch_run_ticks,
    sketch_setup,
};

example_sketch_loop() -> int {
    match sketch_setup(#uno, 13, 8, #dropOldest) {
        (#pinOutOfRange | #pinConflict | #unsupportedMode | #invalidCapacity) -> -1,
        st0 -> {
            st1 = sketch_run_ticks(st0, 10, 1000);
            st1.ticks
        },
    }
}
```

## 4. Public API Reference

### Physical-Unit Primitives (`src/arduino/units.zed`)

| Symbol / Function | Signature / Purpose |
|---|---|
| `TimerConfig` | `{ prescaler: int, top: int, actual_hz: f64 with units("Hz") }` |
| `UartBaudCheck` | `{ divider: int, actual_baud: f64 with units("Hz"), error_pct: f64 }` |
| `millis_to_micros` / `micros_to_millis` | Converts `ms <-> us` with dimensional-unit safety |
| `volts_to_mv` / `mv_to_volts` | Converts `V <-> mV` with dimensional-unit safety |
| `freq_to_period_us` / `period_us_to_freq` | Converts `Hz <-> us` (`#invalidFreq` / `#invalidPeriod` on non-positive inputs) |
| `timer_prescaler(cpu_hz, target_hz, max_top)` | Finds optimal prescaler + TOP -> `TimerConfig \| #invalidFreq \| #unachievableRate` |
| `prescaler_divisor_fast(cpu_hz_int, target_hz_int, max_top)` | Integer `O(1)` prescaler lookup |
| `pwm_duty_ticks(top, duty_pct)` / `pwm_high_time_us(freq, duty_pct)` | Computes timer compare ticks and high-time pulse width (`#invalidDuty` outside `0..100`) |
| `ohms_voltage_mv` / `ohms_current_ma` / `voltage_divider_mv` | Unit-checked Ohm's law and resistor divider (`#invalidResistance`) |
| `adc_max_code(bits)` / `adc_count_to_mv` / `mv_to_adc_count` | Calibrated ADC count `<-> mV` conversion (`#invalidAdc`) |
| `uart_baud_verify(cpu_hz, target_baud, max_err_pct)` | Checks hardware UART divider error -> `UartBaudCheck \| #invalidFreq \| #baudErrorTooHigh` |

### Boards, Buses, HAL & Sketch Loop (`boards`, `buses`, `hal`, `sketch_loop`)

| Symbol / Function | Signature / Purpose |
|---|---|
| `BoardId` | `#uno \| #mega \| #rp2040 \| #esp32c3 \| #stm32f4 \| #teensy4` |
| `PinMode` | `#digitalIn \| #digitalOut \| #pwm \| #adc \| #uart \| #i2c \| #spi` |
| `BoardSpec` / `board_spec(id)` | Declarative clock, SRAM, flash, pin-count, ADC, Vref, and peripheral pin lists |
| `PinClaimTable` / `pin_table_new` / `pin_claim` / `pin_release` / `pin_mode_of` | `O(1)` bitmask pin allocation (`#pinOutOfRange \| #pinConflict \| #unsupportedMode \| #pinNotClaimed`) |
| `MockBoardBus` / `I2cDevice` / `bus_new(board)` | Deterministic board-level simulator carrying pins, GPIO, PWM, ADC, UART, I2C, and SPI state |
| `bus_{claim_pin,require_mode,set_input_pin,set_adc_raw,inject_uart_rx,attach_i2c_device,set_spi_miso}` | Pin claiming and deterministic external stimulus injection |
| `serial_write` / `serial_read` / `i2c_transfer` / `spi_transfer` | Mode-checked UART, I2C register R/W, and full-duplex SPI bus transfers |
| `digital_write` / `digital_read` / `digital_out_level` / `pwm_write` / `analog_read` | Mode-checked GPIO, 8-bit PWM, and calibrated `(raw, mV)` ADC reads |
| `servo_pulse_us(angle_deg)` | Maps `0..180` degrees -> `500..2500 us` (`#invalidAngle` out of range) |
| `DebounceState` / `debounce_new` / `debounce_step` | Pure-value time-threshold input debouncer returning `(DebounceState, edge)` |
| `neopixel_encode_grb(r, g, b)` / `neopixel_encode_strip(rgb_triples)` | Linear-time WS2812B 24-bit GRB bit-stream encoder |
| `IrqEvent` / `OverflowPolicy` / `IrqRing` / `SketchState` | Typed ISR events (`#timerIrq`, `#pinChangeIrq`, `#uartRx`, `#i2cDone`, `#spiDone`) and bounded ring |
| `irq_ring_new` / `irq_push` / `irq_pop` / `sketch_setup` / `sketch_loop_step` / `sketch_run_ticks` | Interrupt-safe ring buffer and reactive `setup` + `loop` execution engine |

### Capability-Typed `PortCaps` MMIO HAL (`boards_uno_rp2040_esp32`, `hal_gpio_pwm_adc`, `hal_serial_dma`)

| Symbol / Function | Signature / Purpose |
|---|---|
| `HalBoardId` / `HalPinMode` / `HalPinError` | `#uno \| #nano \| #mega \| #rp2040 \| #esp32 \| #teensy4`; modes including `#dma` |
| `PortCaps` / `port_caps_{single,has,union,for_pin}` | Hardware capability bitmask per pin (`CAP_BITS`) |
| `HalBoardSpec` / `HalPinTable` / `hal_board_spec` / `hal_pin_{table_new,claim,release,claim_many,release_many}` / `hal_dma_{claim,release}` | Board specs (including `analog_only_pins` and `dma_channels`), batch pin claims, and DMA allocation |
| `ns_to_us` / `us_to_ns` / `ms_to_ns` / `ns_to_ms` / `freq_to_period_ns` / `period_ns_to_freq` / `timer_ticks_for_ns` | Nanosecond-precision timing conversions |
| `MockMmioBus` / `mock_mmio_new` / `mmio_advance_{ns,us,ms}` | Deterministic MMIO register bus with nanosecond clock tracking |
| `GpioInPin` / `GpioOutPin` / `PwmPin` / `AdcPin` | Capability-typed peripheral handles (`claim_*`, `release_*`, `gpio_{read,write,read_out}`, `pwm_{set_duty,read_ccr}`, `adc_read_{raw,mv}`, `mmio_inject_{gpio_in,adc_mv}`) |
| `UartPort` / `I2cPort` / `SpiPort` / `DmaChannel` | Capability-typed serial & DMA handles (`claim_*`, `release_*`, `uart_{write_bytes,read_all}`, `i2c_{write_reg,read_reg}`, `spi_transfer`, `dma_mem_{write,copy,read}`) |

## 5. Submodule & Contents Map (`src/arduino/`)

| File | LOC | Role & Contents |
|---|---:|---|
| `src/arduino/units.zed` | 219 | Physical-unit timing, prescaler, PWM, Ohm's law, divider, ADC, and UART baud math |
| `src/arduino/boards.zed` | 245 | 6-board `BoardSpec` table (`#uno`, `#mega`, `#rp2040`, `#esp32c3`, `#stm32f4`, `#teensy4`) and `PinClaimTable` |
| `src/arduino/buses.zed` | 468 | `MockBoardBus` simulator and UART / I2C / SPI bus drivers |
| `src/arduino/hal.zed` | 212 | GPIO, PWM, ADC, servo, debounce, and WS2812B NeoPixel GRB HAL |
| `src/arduino/sketch_loop.zed` | 322 | Bounded `IrqRing` event queue and deterministic `sketch_setup` / `sketch_loop_step` / `sketch_run_ticks` |
| `src/arduino/boards_uno_rp2040_esp32.zed` | 431 | `PortCaps` pin/DMA capability bitmasks, `HalBoardSpec` (Uno/Nano/Mega/RP2040/ESP32/Teensy 4), and `ns` unit helpers |
| `src/arduino/hal_gpio_pwm_adc.zed` | 328 | Capability-typed `GpioInPin` / `GpioOutPin` / `PwmPin` / `AdcPin` handles over `MockMmioBus` |
| `src/arduino/hal_serial_dma.zed` | 249 | Capability-typed `UartPort` / `I2cPort` / `SpiPort` / `DmaChannel` handles over `MockMmioBus` |
| `src/arduino/parity_driver.zed` | 331 | 4-way differential parity driver (`main()`) across all HAL, bus, and sketch layers |
| `src/arduino/bench_pmu.zed` | 215 | Hardware-PMU `1x -> 8x` scaling benchmarks and fail-closed negative controls (`main()`) |
| `src/arduino/arduino_test.zed` | 264 | Top-level unit & negative-control suite (`main()`) |
| `src/arduino/arduino_test_cases.zed` | 435 | Core unit tests (units, boards, GPIO/PWM/ADC/servo/debounce/NeoPixel) |
| `src/arduino/tests/units_boards_tests.zed` | 291 | Unit tests for `units`, `boards`, and `hal` |
| `src/arduino/tests/buses_sketch_tests.zed` | 331 | Unit tests for `buses` and `sketch_loop` |
| `src/arduino/tests/hal_mmio_tests.zed` | 310 | Comprehensive unit tests for `boards_uno_rp2040_esp32`, `hal_gpio_pwm_adc`, and `hal_serial_dma` |
| `src/arduino/tests/drivers_tests.zed` | 86 | Unit tests for `bench_pmu` and `arduino_test_cases` |
| `src/arduino/tests/parity_driver_tests.zed` | 46 | Unit tests for `parity_driver` |

## 6. Running Tests

From the `libzed` repository root:

```bash
# Type-check test suites and drivers
zedc check src/arduino/arduino_test.zed
zedc check src/arduino/parity_driver.zed
zedc check src/arduino/bench_pmu.zed
zedc check src/arduino/tests/units_boards_tests.zed
zedc check src/arduino/tests/buses_sketch_tests.zed
zedc check src/arduino/tests/hal_mmio_tests.zed
zedc check src/arduino/tests/drivers_tests.zed
zedc check src/arduino/tests/parity_driver_tests.zed

# Run executable test, parity, and PMU drivers
zedc run src/arduino/arduino_test.zed
zedc run src/arduino/parity_driver.zed
zedc run src/arduino/bench_pmu.zed
```
