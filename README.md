# IP Integration

This document records the important concepts studied in the ChipCraft IP Integration chapter. It covers reusable RTL IP, bus protocols, interface contracts, clock/reset crossing, hierarchical integration, and a practical APB–UART bridge design and verification exercise.

## 1. Introduction to IP Integration

IP integration is the process of connecting independently developed RTL blocks into a larger subsystem or SoC. A reusable IP block is expected to have a defined interface, parameter set, reset behavior, clock requirement, register map, timing contract, and verification scope.

An IP may pass standalone verification and still fail after integration. The failure may be caused by:

- An incompatible bus protocol or interface
- Incorrect address decoding or register mapping
- A reset-polarity or reset-sequence mismatch
- Unsynchronized signals crossing clock domains
- A data-width or signedness mismatch
- Parameter values that differ between the IP and its parent
- Incorrect busy, ready, error, or handshake behavior
- Interrupt routing or event-generation errors
- Timing assumptions that were valid only in unit-level verification

### Benefits of IP-based design

- **Reusability:** A verified block can be reused across several projects or subsystems.
- **Modularity:** Development teams can build, test, and maintain functional blocks independently.
- **Scalability:** Standard interfaces allow new peripherals and subsystems to be added without redesigning the complete system.
- **Parallel development:** Hardware, verification, firmware, and integration teams can work on separate components.
- **Verification efficiency:** Unit verification validates the IP, while integration verification validates the complete connected system.

The main engineering rule is that standalone verification does not replace subsystem or SoC integration verification.

## 2. Point-to-Point and Bus-Based Interfacing

### 2.1 Point-to-point interfacing

Point-to-point interfacing uses dedicated signals connecting one block directly to another.

```text
Master IP  ---> dedicated control/data/signals ---> Slave IP
```

**Advantages:**

- Simple for small systems
- Predictable timing between a known pair of blocks
- No arbitration or shared-bus contention
- Lower protocol complexity

**Disadvantages:**

- Wiring becomes difficult as the number of blocks increases
- Each connection may use a custom protocol
- Reuse and replacement become harder
- Connecting one block to many targets requires duplicated or glue logic

### 2.2 Bus-based interfacing

A bus-based system connects multiple masters and peripherals through a shared or switched interconnect.

```text
CPU --------+
            |      System/Peripheral Bus
DMA --------+--------------------------+
                                       |
                                Address decode
                                       |
                    UART       TIMER       GPIO
```

**Advantages:**

- Standard transaction and signal behavior
- Better scalability
- Easier addition of peripherals
- Address-based register access
- Supports shared clock/reset and interconnect infrastructure

**Trade-offs:**

- Protocol and arbitration overhead
- Shared bandwidth and possible contention
- Added latency and buffering
- Interconnect timing and address decoding become verification concerns

A bus protocol defines the signals and transfer rules. The interconnect routes transactions and may contain decoder, arbitration, buffering, width-conversion, and clock-domain logic. Direct point-to-point connection does not automatically guarantee lower latency or better performance; routing, timing, clock frequency, workload, and buffering must be considered.

## 3. Bus Protocol Overview

| Protocol | Typical application | Important characteristics |
|---|---|---|
| AXI | CPU, DMA, memory, high-performance paths | Independent read/write channels, pipelining, bursts, outstanding transactions |
| AHB | Embedded processors and system peripherals | Pipelined transfers, bursts, arbitration, central bus operation |
| APB | UART, GPIO, timers, configuration registers | Simple interface, low complexity, memory-mapped register access |

### 3.1 AXI

AXI is designed for high-performance systems. It supports:

- Separate read and write address channels
- Separate read and write data channels
- A write-response channel
- Burst transfers
- Pipelined operations
- Multiple outstanding transactions
- Data buffering and higher throughput

The independent read/write channels allow reads and writes to progress separately. However, out-of-order or outstanding transaction support increases complexity for the interconnect and verification environment.

### 3.2 AHB

AHB is a pipelined system-bus protocol used in embedded and system-level designs. It supports bursts and provides a balance between throughput and implementation complexity.

### 3.3 APB

APB is a simple peripheral bus intended for control and status registers. It is generally selected for UART, GPIO, timer, interrupt-controller, and other low-bandwidth peripherals.

APB is usually not suitable for a high-throughput DMA data path because it lacks burst-oriented and independent channel features required for efficient bulk movement.

## 4. APB Bus Interface

APB is memory-mapped: software or an interconnect sends an address, direction, and data. The peripheral decodes the address and exposes software-visible registers.

### 4.1 APB signals

| Signal | Direction | Purpose |
|---|---|---|
| PCLK | Input | APB clock |
| PRESETn | Input | Active-low reset |
| PADDR | Input | Register address |
| PWRITE | Input | 1 for write, 0 for read |
| PSEL | Input | Selects the target peripheral |
| PENABLE | Input | Marks the ACCESS phase |
| PWDATA | Input | Write data |
| PRDATA | Output | Read data |
| PREADY | Output | Indicates transfer completion or wait-state behavior |
| PSLVERR | Output | Indicates a rejected or failed transfer |

The exact reset polarity and signal widths must be documented in the peripheral interface specification.

### 4.2 APB transfer phases

```text
IDLE -> SETUP -> ACCESS -> IDLE
```

**IDLE**

- No transfer is active
- PSEL is low
- PENABLE is low

**SETUP**

- PSEL is asserted
- PENABLE is low
- Address, write/read direction, and write data are stable

**ACCESS**

- PSEL remains asserted
- PENABLE is asserted
- PREADY determines whether the transfer completes

A transfer that remains in SETUP or ACCESS may require the bridge to hold address and control information stable. When PREADY is high during ACCESS, the transfer completes on the rising PCLK edge.

### 4.3 PREADY wait states

PREADY low means that the peripheral is not ready to complete the access. The interconnect or master must hold the transfer signals stable until PREADY becomes high.

For a PREADY-controlled write:

```verilog
if (PSEL && PENABLE && PWRITE && PREADY) begin
    // Write the addressed register
end
```

PREADY may be used for:

- A slow peripheral
- A busy UART or timer
- Read timing in a register or datapath
- FIFO or bridge backpressure

### 4.4 Address decoding

Address decoding determines whether PADDR belongs to a register or peripheral address range.

```verilog
assign psel_register = (PADDR >= BLOCK_BASE) &&
                       (PADDR <= BLOCK_MAX);
```

For a decoded register, the address offset is used to select the read or write path:

```verilog
case (PADDR)
    32'h0000: begin
        // DATA register
    end
    32'h0004: begin
        // STATUS register
    end
    32'h0008: begin
        // CONTROL register
    end
    32'h000C: begin
        // BAUD divider register
    end
    default: begin
        // Invalid address handling
    end
endcase
```

The register map should define:

- Absolute or relative address
- Register width
- Read/write or read-only access
- Reset value
- Reserved fields
- Side-effect behavior
- Status flag behavior
- Interrupt or error behavior
- Policy for invalid addresses

### 4.5 PSLVERR and rejected accesses

PSLVERR indicates that the peripheral did not successfully complete a requested transaction. A transfer may be rejected because it is:

- Directed to an invalid address
- A write to a read-only register
- Issued while the peripheral is busy
- Using an unsupported mode or configuration
- Rejected by a protection or access-control mechanism

PSLVERR should be asserted only during the transfer response phase and must not corrupt active peripheral operation.

### 4.6 Example register map

| Offset | Register | Access | Purpose |
|---:|---|---|---|
| 0x00 | DATA | RW | Receive/transmit data |
| 0x04 | STATUS | RO | Busy, ready, done, or error flags |
| 0x08 | CONTROL | RW | Enable/start/mode configuration |
| 0x0C | BAUD_DIV or TIMER_DIV | RW | Baud or timer divider |

The DATA register may trigger transmission, the STATUS register reports peripheral state, the CONTROL register controls behavior, and the divider register determines timing.

## 5. AXI-to-APB Bridge

An AXI-to-APB bridge converts a high-performance AXI transaction into an APB peripheral transfer.

Typical bridge operation:

1. Accept an AXI read or write request.
2. Decode or forward the target address.
3. Select the appropriate APB peripheral.
4. Assert PSEL and enter the APB SETUP phase.
5. Assert PENABLE and enter the APB ACCESS phase.
6. Wait for PREADY or an error response.
7. Convert APB completion and data/error fields into an AXI response.

The bridge must maintain transaction state, preserve data, handle wait states, and prevent a second transaction from overwriting an active bridge state.

## 6. Interface Contracts and Signal Mapping

An interface contract specifies all assumptions made by connected blocks. It should document:

- Clock name and frequency
- Reset polarity and reset sequence
- Data widths and signedness
- Parameter values
- Handshake behavior
- Protocol timing
- Setup and hold expectations
- Transfer and burst limits
- Busy and error behavior
- Data ordering
- Address map
- Interrupt behavior
- Power or clock-gating assumptions

### 6.1 Named port mapping

Named mapping is preferred because it is easier to review and less dependent on declaration order.

```verilog
uart_tx u_uart_tx (
    .clk     (system_clk),
    .rst_n   (system_rst_n),
    .data_in (tx_data),
    .tx      (uart_tx_pin)
);
```

Positional mapping is less readable:

```verilog
uart_tx u_uart_tx (system_clk, system_rst_n, tx_data, uart_tx_pin);
```

Positional mapping can connect the wrong signal if the module declaration changes.

### 6.2 Width mismatch

Unsigned 8-bit data assigned to a 16-bit signal is commonly zero-extended:

```verilog
wire [7:0]  parent_data;
wire [15:0] ip_data;
assign ip_data = parent_data;
```

Potential risks include:

- Truncation of a wide value
- Zero-extension or sign-extension mismatch
- Incorrect signed or unsigned interpretation
- Alignment mistakes in endian-sensitive systems
- Silent functional failure
- Protocol payload that does not match the required width

Width compatibility must be verified at both compile and functional levels.

## 7. Clock Domain Crossing

CDC occurs when a signal crosses from one clock domain to another. If a receiving flip-flop does not have a known timing relationship to the source signal, metastability is possible.

### 7.1 Setup and hold time

- **Setup time:** The input must remain stable before the active clock edge.
- **Hold time:** The input must remain stable after the active clock edge.
- **Metastability:** A flip-flop output resolves unpredictably when setup or hold constraints are violated.

A synchronizer reduces the probability that downstream logic observes a metastable value, but it does not eliminate the need for correct CDC design.

### 7.2 Two-flip-flop synchronizer

```verilog
always @(posedge clk_b or negedge rst_b_n) begin
    if (!rst_b_n) begin
        sync1 <= 1'b0;
        sync2 <= 1'b0;
    end else begin
        sync1 <= async_signal;
        sync2 <= sync1;
    end
end

assign synchronized_signal = sync2;
```

The first stage may become metastable. The second stage gives extra resolution time before downstream logic consumes the value.

A two-flip-flop synchronizer is suitable for a slow or level-like single control bit. It is not suitable for arbitrary pulses or independent synchronization of a multi-bit bus.

### 7.3 CDC methods

| Method | Typical use |
|---|---|
| Two-flip-flop synchronizer | Single-bit level/control signal |
| Pulse handshake | Low-rate event or pulse transfer |
| Handshake synchronizer | Multi-bit low-rate transfer |
| Asynchronous FIFO | Continuous or burst data between asynchronous domains |
| Gray-coded pointers | Safe FIFO pointer crossing |

### 7.4 Multi-bit synchronization

Synchronizing every bit of a multi-bit bus with separate two-flip-flop synchronizers can produce an incoherent word because each bit may be sampled on a different edge.

For multi-bit data:

- Use a handshake protocol
- Use an asynchronous FIFO
- Ensure control and data are synchronized with a coherent method
- Preserve coherent ownership of the source and destination data

### 7.5 Clock enable and clock domains

A clock enable divides the effective activity within an existing clock domain. It does not create a separate clock domain.

For example, a UART running with a 50 MHz clock and a 9600 baud enable tick remains in the 50 MHz clock domain. CDC analysis is required only when the logic is driven by genuinely asynchronous or differently sourced clocks.

## 8. Reset Domain Crossing

Reset Domain Crossing occurs when reset signals interact across clock domains or reset domains.

Reset behavior must define:

- Reset polarity
- Synchronous or asynchronous assertion
- Synchronous or asynchronous deassertion
- Clock availability during reset
- Reset release order
- Initial values
- X and unknown-state behavior
- Reset of synchronizers and state machines

A common strategy is asynchronous reset assertion and synchronous reset deassertion relative to each destination clock domain. Reset synchronizers are usually separate for each destination clock domain.

## 9. Hierarchical IP Integration

A SoC is commonly partitioned into reusable IP blocks and subsystems.

```text
SoC Top
  |
  +-- Clock and reset management
  +-- CPU subsystem
  +-- AXI/AHB system interconnect
  +-- AXI-to-APB bridge
  |     |
  |     +-- UART
  |     +-- TIMER
  |     +-- GPIO
  +-- Memory subsystem
  +-- Interrupt routing
  +-- External top-level pins
```

### 9.1 Integration levels

| Level | Responsibility |
|---|---|
| IP level | Individual block function and standalone verification |
| Subsystem level | Connected IPs, protocol handshakes, shared clock/reset, address decode |
| SoC level | CPU, memory, interconnect, peripherals, interrupts, DMA |
| Top level | External pins, clocks, resets, IO, packaging, and physical integration |

### 9.2 Integration responsibilities

- Port and width matching
- Clock/reset consistency
- Address map and decoding
- Bus protocol compliance
- Parameter consistency
- Interrupt routing
- Power and clock control
- Error and backpressure handling
- Shared resource ownership
- Subsystem-level functional and negative testing

## 10. Design and Verification of APB_UART_Bridge

### 10.1 Project overview

The APB_UART_Bridge connects an APB master to a UART peripheral through memory-mapped registers. It combines:

- APB bus protocol behavior
- Address decoding
- Register read/write logic
- UART TX/RX control
- Baud-rate configuration
- Status and error reporting
- Verification in bus and waveform environments

```text
APB Master or CPU
        |
        | PADDR/PWDATA/PWRITE/PSEL/PENABLE/PREADY
        v
APB_UART_Bridge
        |
        +-- Address decoder
        +-- DATA register
        +-- STATUS register
        +-- CONTROL register
        +-- BAUD_DIV register
        |
        v
UART TX/RX Core
        |
        v
Serial TX and RX pins
```

### 10.2 Separation of register bank and UART core

The register bank and UART core should be separate RTL components.

The register bank owns:

- APB protocol handling
- Address decoding
- Software-visible register storage
- Read-data multiplexing
- PREADY and PSLVERR responses
- Mapping control/status fields to the UART core

The UART core owns:

- Start/stop, data, and parity behavior
- TX serialization
- RX deserialization
- Baud-rate timing
- TX-ready and RX-valid state
- UART-specific error detection

This separation improves reuse, maintainability, unit testing, and integration debugging.

### 10.3 UART register map

| Address | Register | Access | Purpose |
|---:|---|---|---|
| 0x00 | DATA | RW | TX write data or RX read data |
| 0x04 | STATUS | RO | TX_READY, RX_VALID, BUSY, DONE, errors |
| 0x08 | CONTROL | RW | TX enable, RX enable, interrupt control |
| 0x0C | BAUD_DIV | RW | Baud-rate divider |

The selected register map must be reflected consistently in RTL, testbenches, software, documentation, and address-decode logic.

### 10.4 UART register behavior

**DATA**

- A valid APB write may start or enqueue transmission when TX is ready.
- A read may return the received byte depending on the protocol and FIFO policy.
- A write when TX is busy may be rejected, stalled, or queued.

**STATUS**

- TX_READY indicates that the UART can accept another byte.
- RX_VALID indicates that received data is available.
- BUSY indicates an active transmit or receive operation.
- DONE indicates completion of a transmit operation.
- Error fields indicate framing, overrun, or parity errors if implemented.

**CONTROL**

- Enables or disables TX and RX
- Configures interrupt enable or RX behavior
- May initiate transmission if the implementation defines a start bit

**BAUD_DIV**

- Controls the UART bit period
- Must be wide enough for the required baud rates
- A change during active transmission should be treated according to the interface specification

### 10.5 Busy-write policy

A DATA write when UART TX is busy may use one of the following policies:

| Policy | Behavior | Trade-off |
|---|---|---|
| Stall APB | Assert PREADY only when TX is ready | Blocks the bus and increases worst-case latency |
| Reject write | Complete APB access with PSLVERR | Software must detect the error and retry |
| FIFO queue | Accept and store data in a transmit FIFO | Higher throughput but larger hardware and verification scope |

For an initial implementation, rejecting a busy DATA write is a simple policy:

- Return PSLVERR high
- Do not overwrite the active TX data
- Preserve the busy UART state
- Complete the APB access in the current ACCESS phase

A PREADY-based policy may instead hold PREADY low until TX_READY becomes high.

### 10.6 UART TX core behavior

A UART transmitter serializes a byte with:

1. Idle line high
2. Start bit low
3. Data bits
4. Optional parity bit
5. One or more stop bits

The TX core normally uses a baud-rate tick or clock-enable. The baud divider determines how long each serial bit remains on the line.

The TX core should expose:

- tx_data
- tx_start or tx_valid
- tx_ready
- tx_busy or tx_done
- serial tx output

The register bank uses tx_ready to decide whether a DATA write is accepted.

### 10.7 UART RX core behavior

A UART receiver detects a start edge and samples data at the midpoint of each expected bit period. It may also validate stop bits and optional parity.

The RX core should expose:

- serial rx input
- rx_valid or rx_ready
- received byte
- framing error
- parity error
- overrun error

The STATUS and optional interrupt registers expose receive activity to software.

### 10.8 APB read/write RTL

The register write condition should include the selected register address:

```verilog
always @(posedge PCLK or negedge PRESETn) begin
    if (!PRESETn) begin
        control_reg <= reset_control_value;
        baud_div_reg <= reset_baud_div_value;
    end else if (PSEL && PENABLE && PWRITE && PREADY) begin
        case (PADDR)
            32'h0008: control_reg <= PWDATA;
            32'h000C: baud_div_reg <= PWDATA;
            default: ;
        endcase
    end
end
```

Read data should be selected only for valid addresses:

```verilog
case (PADDR)
    32'h0000: PRDATA = rx_data;
    32'h0004: PRDATA = status_reg;
    32'h0008: PRDATA = control_reg;
    32'h000C: PRDATA = baud_div_reg;
    default:  PRDATA = 32'h00000000;
endcase
```

The actual implementation may use 8-bit or 32-bit bus widths according to the specification.

## 11. APB_UART_Bridge Verification

### 11.1 Testbench responsibilities

The testbench should act as an APB master and verify:

- Reset behavior
- Idle, SETUP, and ACCESS timing
- PSEL and PENABLE transitions
- PADDR and PWDATA stability
- PREADY wait-state behavior
- PRDATA read values
- PSLVERR responses
- Back-to-back accesses
- UART TX and RX behavior
- Status and interrupt behavior

### 11.2 APB test cases

- Reset APB and UART register state
- Write valid CONTROL and BAUD_DIV values
- Read back configuration registers
- Write a byte to DATA and observe UART TX serialization
- Attempt a write while TX is busy
- Attempt an invalid address access
- Attempt a write to a read-only register
- Insert wait states with PREADY low
- Drive back-to-back reads and writes
- Verify register reset values
- Verify unknown or reserved fields according to specification

### 11.3 UART test cases

- Verify idle line level
- Verify start, data, parity, and stop bits
- Verify baud-divider timing
- Verify TX_READY before and after a DATA write
- Verify TX_BUSY and TX_DONE transitions
- Verify RX start detection and data sampling
- Verify framing and parity errors if implemented
- Verify RX overrun behavior
- Verify RX_VALID and receive-data clearing
- Correlate UART pin activity with register writes in the waveform

### 11.4 Waveform debugging

A complete waveform view should show:

- PCLK and PRESETn
- PADDR
- PWRITE
- PSEL
- PENABLE
- PWDATA
- PRDATA
- PREADY
- PSLVERR
- UART TX serial output
- UART RX serial input
- TX/BUS/STATUS state changes
- Baud-divider ticks or UART clock enable

Waveform inspection should confirm not only the final register value but also the exact bus timing and UART bit sequence.

## 12. Integration Review Checklist

Before declaring the bridge integrated and functional:

- [ ] APB signal widths and reset polarity match
- [ ] Register offsets and access permissions are documented
- [ ] Address decoding has no overlaps or gaps
- [ ] SETUP and ACCESS timing follows APB
- [ ] PREADY and PSLVERR behavior is defined
- [ ] Address and write data remain stable during wait states
- [ ] Reset values are correct
- [ ] Busy DATA writes do not corrupt active transmission
- [ ] UART baud-divider values produce the requested bit period
- [ ] TX serial formatting is correct
- [ ] RX sampling and error handling are correct
- [ ] Interrupt and status behavior is consistent
- [ ] Clock domains and resets are identified
- [ ] Unit tests pass for register bank and UART core
- [ ] Integration tests pass for APB-to-UART behavior
- [ ] Invalid address, back-to-back access, wait-state, reset, and busy cases are covered
- [ ] Waveforms confirm the complete transaction
