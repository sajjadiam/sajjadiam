# Sajjad Soltani

**Embedded Systems Engineer | Embedded C & Firmware Architecture**

I develop portable firmware, hardware-independent device drivers and communication
libraries for resource-constrained embedded systems. My work focuses on predictable
execution, explicit hardware interfaces, motor control and industrial communication.

## Engineering focus

- **Firmware architecture:** ISO C11, bare-metal systems, cooperative state machines,
  event-driven design and scheduler-independent components.
- **Hardware integration:** STM32 microcontrollers, GPIO, UART, DMA, interrupts,
  PWM and timing-sensitive peripheral interfaces.
- **Industrial systems:** Modbus, RS-485, motor drivers and power electronics.
- **Verification:** datasheet-driven design, host regression tests, sanitizers,
  cross-compilation, memory-footprint measurement and scoped hardware testing.

## Featured projects

| Project | Focus |
| --- | --- |
| [CharLCD](https://github.com/sajjadiam/charlcd) | HD44780 character LCD driver in C11; blocking and cooperative non-blocking modes, 4-bit/8-bit parallel interfaces and optional shadow buffer. |
| [embmodbus](https://github.com/sajjadiam/embmodbus) | Portable Modbus RTU/MBAP server library; bounded non-blocking execution and documented STM32G0 RS-485/USB integration tests. |
| [ESP8266 AT Driver](https://github.com/sajjadiam/esp8266-at-driver) | Cooperative AT transaction engine, incremental parser, UART transport and profile-gated network operations. |
| [DRV8701 Library](https://github.com/sajjadiam/DRV8701_lib) | Portable C11 driver for DRV8701E/P brushed-DC motor gate drivers, with explicit state and fault handling. |
| [DRV8874 Driver](https://github.com/sajjadiam/drv8874-driver) | Non-blocking driver for the TI DRV8874 H-bridge, with a register-level STM32G030 adapter. |
| [THVD1450 Driver](https://github.com/sajjadiam/thvd1450-driver) | RS-485 direction control and UART transport; documented representative STM32G0B1 hardware testing. |

### More embedded libraries

- [AS608 Library](https://github.com/sajjadiam/AS608_lib) — cooperative UART fingerprint sensor driver.
- [PN532 Library](https://github.com/sajjadiam/PN532_lib) — modular NFC controller protocol and asynchronous HSU transport.
- [embcsv](https://github.com/sajjadiam/embcsv) — resource-conscious CSV formatting and encoding; API under development.

[Browse all public repositories](https://github.com/sajjadiam?tab=repositories).

## Engineering principles

I prefer small, testable components with explicit ownership, bounded work and
predictable memory requirements. Where appropriate, I separate the portable
core from the hardware port and keep compile-time configuration consistent
across translation units.

Software verification, target integration and production qualification are
distinct milestones. See each repository for its current capabilities,
measured results, limitations and hardware validation status.

## Documentation

- [CharLCD online documentation](https://sajjadiam.github.io/charlcd/)
- [CharLCD releases](https://github.com/sajjadiam/charlcd/releases)
- [CharLCD engineering guidelines](https://github.com/sajjadiam/charlcd/blob/main/docs/CODING_GUIDELINES.md)

Technical questions, reproducible issue reports and contributions are welcome
through the relevant project repository.
