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
