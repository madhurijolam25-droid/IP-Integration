# ChipCraft: IP Integration

Personal learning notes for the ChipCraft course on RTL, IP integration, and SoC signoff.

## Topics Covered

- Reusable RTL IP and modular SoC design
- Point-to-point and bus-based interfacing
- AXI, AHB, and APB protocols
- APB bus interface for peripheral control
- Interface contracts and port mapping
- Data-width, signedness, and parameter compatibility
- Clock-domain crossing (CDC)
- Reset-domain crossing (RDC)
- Hierarchical IP and subsystem integration
- UART + APB peripheral integration

## Learning Outcomes

- Explain why an IP may pass standalone verification but fail after integration
- Compare AXI, AHB, and APB based on throughput and system requirements
- Describe the SETUP and ACCESS phases of an APB transfer
- Map control, status, configuration, and data registers through memory-mapped APB addresses
- Identify address decoding, protocol, reset, clock, and width mismatches
- Choose synchronization methods for single-bit control and multi-bit data
- Understand separation of a UART register bank from its TX core
- Plan integration tests for timing, reset, back-to-back accesses, and error behavior

## Key Concepts

### IP-Based Design

IP reuse improves modularity, scalability, parallel development, and verification efficiency. A standalone IP can be verified and still fail after integration because of mismatched protocols, address maps, clocks, resets, widths, or handshake behavior.

### Bus Protocols

- **AXI:** Independent read/write channels, pipelining, bursts, and outstanding transactions
- **AHB:** Pipelined system-bus transfers with burst support
- **APB:** Simple, low-complexity peripheral register accesses

APB is appropriate for UART control/status registers. AXI or AHB is more suitable for high-performance memory or DMA paths.

## APB Bus Interface

APB is a memory-mapped peripheral bus designed for simple register access. The lab design integrates a timer and a peripheral register interface by using basic APB address decoding and exposing control, status, data, and divider registers to software.

### APB Signals

| Signal | Direction | Purpose |
|---|---|---|
| PCLK | Clock input | Synchronizes APB transfers |
| PRESETn | Reset input | Resets APB and peripheral state |
| PADDR | Peripheral input | Selects the register address |
| PWRITE | Peripheral input | Selects write or read access |
| PSEL | Peripheral input | Selects the peripheral |
| PENABLE | Peripheral input | Marks the ACCESS phase |
| PWDATA | Peripheral input | Data written to a register |
| PRDATA | Peripheral output | Data returned during a read |
| PREADY | Peripheral output | Indicates whether the transfer can complete |
| PSLVERR | Peripheral output | Reports a failed or rejected transfer |

### APB Two-Phase Transfer

APB transfers operate in two phases:

```text
IDLE -> SETUP -> ACCESS -> IDLE
```

- **SETUP:** PSEL is asserted, PENABLE is low, and the address/control/data signals are stable.
- **ACCESS:** PSEL and PENABLE are asserted. The peripheral evaluates the transfer and PREADY determines completion.
- When PREADY is high during ACCESS, the transfer completes on the rising PCLK edge.
- When PREADY is low during ACCESS, wait states are inserted and all transfer signals must remain stable.

A valid write condition commonly includes PSEL, PENABLE, PWRITE, PREADY, and the decoded register address:

```verilog
if (PSEL && PENABLE && PWRITE && PREADY) begin
    case (PADDR)
        // Addressed register write logic
    endcase
end
```

### Address Decoding

The APB master or interconnect supplies a bus address. The peripheral decodes only addresses assigned to its register map and asserts PSEL for the selected peripheral.

Example register map:

| Address | Register | Access | Purpose |
|---:|---|---|---|
| 0x00 | DATA | RW | Data written to or returned from the peripheral |
| 0x04 | STATUS | RO | Ready, busy, done, or error flags |
| 0x08 | CONTROL | RW | Enable, start, interrupt, or mode control |
| 0x0C | BAUD_DIV / TIMER_DIV | RW | Divider or prescaler configuration |

The exact register layout depends on the lab or peripheral specification. A complete interface contract should document address offsets, reset values, access permissions, reserved bits, and error behavior.

### Memory-Mapped Peripheral Observation

Control and status registers expose peripheral behavior to software. For example, software can:

1. Write configuration to a control or divider register.
2. Start or enable the peripheral through the control register.
3. Poll the status register or wait for an interrupt.
4. Read data or status from memory-mapped APB addresses.

This memory-mapped view makes it possible to observe, debug, verify, and control the peripheral using a waveform and bus transaction-level tests.

### APB Verification

Verify the following behavior:

- IDLE, SETUP, and ACCESS timing
- Correct PSEL and address decoding
- Stable address and write data during wait states
- Read data for valid addresses
- Reset values and reset behavior
- Back-to-back read and write transactions
- PREADY wait-state handling
- PSLVERR or rejection behavior for invalid or busy accesses
- Control register, status register, and timer/peripheral interaction
- Waveform visibility of register writes and resulting peripheral output

### CDC and RDC

- A 2-flip-flop synchronizer is appropriate for a single-bit level or control signal
- A handshake synchronizer or asynchronous FIFO should be used for multi-bit or high-throughput transfer
- Synchronizing each bit of a bus independently can produce an incoherent word
- Clock enable does not create a separate clock domain
- Reset deassertion and reset release must be analyzed for every reset domain

### Hierarchical Integration

Integration proceeds from individual IP blocks to subsystems, complete SoCs, and the top-level physical interface.

## UART + APB Practical Plan

```text
CPU -> AXI -> AXI-to-APB Bridge -> APB Peripheral Bus -> UART
```

| Address | Register | Access | Purpose |
|---:|---|---|---|
| 0x00 | DATA | RW | TX data byte |
| 0x04 | STATUS | RO | BUSY, DONE, TX_READY |
| 0x08 | CONTROL | RW | TX enable/start control |
| 0x0C | BAUD_DIV | RW | Baud-rate divider |

Initial busy-write policy: reject a DATA write while UART is busy, complete the APB access with PSLVERR, and preserve the active transmission.

## Engineering Checklist

- [ ] APB interface signals and reset polarity match
- [ ] Address map and decoding are correct
- [ ] SETUP and ACCESS timing is correct
- [ ] PREADY and PSLVERR behavior is defined
- [ ] Interface widths and signedness match
- [ ] Port mapping is correct
- [ ] Clock domains are identified
- [ ] Reset release behavior is documented
- [ ] Unit tests pass for each IP
- [ ] Integration tests cover transactions between IPs
- [ ] Reset, invalid address, wait states, back-to-back access, and error cases are tested
# ChipCraft: IP Integration

Personal learning notes for the ChipCraft course on RTL, IP integration, and SoC signoff.

## Topics Covered

- Reusable RTL IP and modular SoC design
- Point-to-point and bus-based interfacing
- AXI, AHB, and APB protocols
- Interface contracts and port mapping
- Data-width, signedness, and parameter compatibility
- Clock-domain crossing (CDC)
- Reset-domain crossing (RDC)
- Hierarchical IP and subsystem integration
- UART + APB peripheral integration

## Learning Outcomes

- Explain why an IP may pass standalone verification but fail after integration
- Compare AXI, AHB, and APB based on throughput and system requirements
- Identify address decoding, protocol, reset, clock, and width mismatches
- Choose synchronization methods for single-bit control and multi-bit data
- Understand separation of a UART register bank from its TX core
- Plan integration tests for timing, reset, back-to-back accesses, and error behavior

## Key Concepts

### IP-Based Design

IP reuse improves modularity, scalability, parallel development, and verification efficiency. Standalone verification does not replace subsystem or SoC integration verification.

### Bus Protocols

- **AXI:** Independent read/write channels, pipelining, bursts, and outstanding transactions
- **AHB:** Pipelined system-bus transfers with burst support
- **APB:** Simple, low-complexity peripheral register accesses

APB is appropriate for UART control/status registers. AXI or AHB is more suitable for high-performance memory or DMA paths.

### APB Transfers

- IDLE: No active transfer
- SETUP: PSEL is asserted and PENABLE is low
- ACCESS: PSEL and PENABLE are asserted; completion occurs when PREADY is high
- PREADY low inserts wait states; address, control, and write data must remain stable

### CDC and RDC

- A 2-flip-flop synchronizer is appropriate for a single-bit level or control signal
- A handshake synchronizer or asynchronous FIFO should be used for multi-bit or high-throughput transfer
- Synchronizing each bit of a bus independently can produce an incoherent word
- Clock enable does not create a separate clock domain
- Reset deassertion and reset release must be analyzed for every reset domain

### Hierarchical Integration

Integration proceeds from individual IP blocks to subsystems, complete SoCs, and the top-level physical interface.

## UART + APB Practical Plan

```text
CPU -> AXI -> AXI-to-APB Bridge -> APB Peripheral Bus -> UART
```

| Address | Register | Access | Purpose |
|---:|---|---|---|
| 0x00 | DATA | RW | TX data byte |
| 0x04 | STATUS | RO | BUSY, DONE, TX_READY |
| 0x08 | CONTROL | RW | TX enable/start control |
| 0x0C | BAUD_DIV | RW | Baud-rate divider |

Initial busy-write policy: reject a DATA write while UART is busy, complete the APB access with PSLVERR, and preserve the active transmission.

## Engineering Checklist

- [ ] Interface widths and signedness match
- [ ] Port mapping is correct
- [ ] Clock domains are identified
- [ ] Reset polarity and release behavior are documented
- [ ] Address map and decode are correct
- [ ] Protocol timing and wait states are verified
- [ ] Busy and error behavior is defined
- [ ] Unit tests pass for each IP
- [ ] Integration tests cover transactions between IPs
- [ ] Reset, invalid address, back-to-back access, and error cases are tested

## Status

ChipCraft IP-integration concepts completed. UART APB register-bank implementation and verification are planned next.
