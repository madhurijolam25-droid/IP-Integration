# Design and Verification of APB_UART_Bridge

Personal ChipCraft learning record covering RTL IP integration, APB peripheral design, UART bridge integration, and verification.

## Project Overview

The APB_UART_Bridge connects an APB bus to a UART peripheral through a memory-mapped register interface. The bridge is responsible for APB protocol handling, register address decoding, control/status/data access, and transfer to the UART TX/RX datapath.

```text
CPU or APB Master
        |
        | APB
        v
APB_UART_Bridge
  - Address decoder
  - Register bank
  - BUS/baud control
        |
        v
UART TX/RX Core
```

## Learning Goals

- Implement APB SETUP and ACCESS transaction timing
- Decode memory-mapped UART register addresses
- Connect software-visible registers to UART control and datapath logic
- Verify reset, read/write, wait-state, and error behavior
- Use waveform observations to debug bus and serial activity
- Document interface assumptions for safe IP integration

## APB Interface

| Signal | Direction | Purpose |
|---|---|---|
| PCLK | Input | APB clock |
| PRESETn | Input | Active-low reset |
| PADDR | Input | Register address |
| PWRITE | Input | Write/read selection |
| PSEL | Input | Peripheral selection |
| PENABLE | Input | ACCESS-phase indication |
| PWDATA | Input | Write data |
| PRDATA | Output | Read data |
| PREADY | Output | Transfer-completion indication |
| PSLVERR | Output | Rejected or failed transfer indication |

### APB Transaction Phases

```text
IDLE -> SETUP -> ACCESS -> IDLE
```

- **SETUP:** PSEL is asserted, PENABLE is low, and address/control/data signals are stable.
- **ACCESS:** PSEL and PENABLE are high.
- A transfer completes when PREADY is high during ACCESS.
- PREADY low inserts wait states; address, control, and write data must remain stable.

## UART Register Map

| Address | Register | Access | Purpose |
|---:|---|---|---|
| 0x00 | DATA | RW | UART transmit or receive data |
| 0x04 | STATUS | RO | TX_READY, RX_VALID, BUSY, ERROR |
| 0x08 | CONTROL | RW | TX enable, RX enable, interrupt control |
| 0x0C | BAUD_DIV | RW | Baud-rate divider configuration |

The final register map should match the implemented RTL and document reset values, reserved bits, and access restrictions.

## Bridge Responsibilities

- Decode PADDR and select the UART register
- Generate read data through a register read mux
- Update control and divider registers on valid APB writes
- Start UART transmission when DATA is written and TX is ready
- Return TX/RX status through memory-mapped reads
- Reject or hold invalid/busy transactions according to the interface policy
- Preserve PWDATA and PADDR stability while PREADY is low
- Complete every APB access with PREADY and the correct PSLVERR value

## UART Operation

The UART core serializes transmitted bytes according to the configured baud division and reconstructs received bytes from serial samples.

- TX DATA register accepts a byte for transmission
- STATUS indicates TX readiness and active RX/TX state
- CONTROL enables or disables UART functions
- BAUD_DIV determines the serial bit period
- TX and RX may share the baud configuration but remain logically separate datapaths

## Design and Verification Plan

### RTL Design

1. Define the APB and UART interface contracts
2. Implement register address decoding
3. Implement register read and write behavior
4. Add reset values and access-control logic
5. Connect DATA, STATUS, CONTROL, and BAUD_DIV registers to the UART core
6. Implement PREADY and PSLVERR response behavior

### Verification Tests

- APB reset behavior and register reset values
- SETUP-to-ACCESS timing
- Valid APB reads and writes
- Back-to-back bus transactions
- Invalid address behavior
- PREADY wait states
- PSLVERR or busy-write rejection
- UART TX byte serialization
- UART baud divider behavior
- RX data reception
- TX-ready, RX-valid, busy, and error status
- Waveform visibility of APB writes and UART serial activity

## Integration Checklist

- [ ] APB signal widths and reset polarity match
- [ ] Register offsets and access permissions are documented
- [ ] APB SETUP and ACCESS timing is correct
- [ ] PREADY and PSLVERR behavior is defined
- [ ] UART TX/RX control and status are connected correctly
- [ ] Address decoding has no overlapping ranges
- [ ] Reset values are stable before software access
- [ ] Back-to-back and wait-state transactions pass
- [ ] UART output and timing match the selected baud rate
- [ ] Waveforms confirm bus transactions and serial behavior
