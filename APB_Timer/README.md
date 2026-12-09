# APB Timer — RTL Design & IP Integration Learning Project

> A compact RTL learning project for APB slave interfacing, memory-mapped registers, synchronous timer logic, module integration, and functional verification.

## 1. Project Scope

This project describes a simple timer peripheral connected to a testbench through an APB-style interface. The objective is to learn peripheral design and IP integration concepts, not to claim that a particular implementation is production-ready or fully AMBA-compliant.

### Learning goals

- Understand APB transaction phases and signal roles.
- Design synchronous sequential logic using a clock and reset.
- Implement register decoding and read/write behavior.
- Connect a DUT to a testbench through explicit port mapping.
- Verify functionality through simulation and waveform inspection.
- Identify protocol assumptions, corner cases, and limitations.

## 2. Block Diagram

```text
                 APB Timer Verification Environment

        +---------------------+       +---------------------+
        |      TESTBENCH      |       |        DUT          |
        |    apb_timer_tb     |       |     apb_timer       |
        |                     |       |                     |
        | PCLK -------------->|------>| PCLK                |
        | PRESETn ------------|------>| PRESETn             |
        | PSEL -------------->|------>| PSEL                |
        | PENABLE ------------|------>| PENABLE             |
        | PWRITE ------------>|------>| PWRITE              |
        | PADDR[7:0] -------->|------>| PADDR[7:0]          |
        | PWDATA[31:0] ------>|------>| PWDATA[31:0]        |
        |                     |       |                     |
        | PRDATA[31:0] <------|<------| PRDATA[31:0]        |
        | timer_done <--------|<------| timer_done          |
        +---------------------+       +---------------------+
```

The testbench drives the DUT's APB inputs and observes its outputs. This is a direct module-level verification connection, not a complete SoC interconnect.

## 3. APB Interface Signals

| Signal | Direction relative to DUT | Description |
|---|---|---|
| `PCLK` | Input | APB interface clock |
| `PRESETn` | Input | Active-low reset |
| `PSEL` | Input | Selects the peripheral for a transfer |
| `PENABLE` | Input | Indicates the APB ACCESS phase |
| `PWRITE` | Input | 1 = write, 0 = read |
| `PADDR[7:0]` | Input | Address of the selected register |
| `PWDATA[31:0]` | Input | Write data from the master |
| `PRDATA[31:0]` | Output | Read data returned by the peripheral |
| `timer_done` | Output | Timer completion indication |

Check the signal names and directions against the actual RTL module declaration before integration.

## 4. APB Transfer Basics

A basic APB transfer follows SETUP and ACCESS after IDLE.

### SETUP

- `PSEL = 1`
- `PENABLE = 0`
- The master drives address, direction, and write data as applicable.

### ACCESS

- `PSEL = 1`
- `PENABLE = 1`
- Address, control, and write data remain stable.
- In an APB design with `PREADY`, the transfer completes when `PREADY = 1`.

For an interface with `PREADY`, completion is commonly qualified by:

```verilog
PSEL && PENABLE && PREADY
```

A completed write additionally requires `PWRITE` and the selected register's address decode:

```verilog
PSEL && PENABLE && PREADY && PWRITE && address_is_valid
```

**Interface limitation:** The pictured learning DUT does not show `PREADY` or `PSLVERR`. Do not describe it as a complete APB3 implementation unless those signals and their protocol behavior are implemented. A simplified APB-like interface can still be useful for learning.

## 5. APB Register Access Concepts

A memory-mapped peripheral exposes internal control and status through registers.

Typical register roles include:

- **Control register:** Software configures operation.
- **Data/load register:** Software provides timer values or parameters.
- **Status register:** Software reads current state or completion flags.

Register access involves:

1. Address decoding
2. Write qualification
3. Register update on a clock edge
4. Read-data selection
5. Defined behavior for invalid addresses

Conceptual write qualifier:

```verilog
wire apb_write = PSEL && PENABLE && PWRITE;
```

This is only a conceptual qualifier. A robust implementation must also account for transfer completion, address decoding, and the exact protocol signals supported by the DUT.

## 6. Synchronous Timer Design Concepts

A digital timer commonly uses a counter that changes on a clock edge.

```text
Reset
  |
  v
Initialize counter
  |
  v
Wait for enable/load
  |
  v
Count clock cycles
  |
  v
Compare against terminal count
  |
  +---- Not reached ----> Continue counting
  |
  +---- Reached --------> Assert timer_done
```

### Concepts to understand

- Clocked sequential logic
- Counter width and range
- Reset value
- Load and enable control
- Terminal-count comparison
- Completion pulse versus sticky status
- Counter overflow and off-by-one behavior

Document the actual timer behavior from the implemented RTL and testbench rather than assuming it from a block diagram.

## 7. RTL Design Considerations

### Clock and reset

- Use a clearly defined clock.
- Document reset polarity.
- Define whether reset is synchronous or asynchronous.
- Reset all state required for deterministic operation.

### Counter sizing

For a counter that must represent values from 0 through `MAX_COUNT`, the minimum width is:

\[
W = \lceil \log_2(MAX_COUNT + 1) \rceil
\]

Check edge cases such as `MAX_COUNT = 0`, maximum parameter values, and counter overflow.

### Register behavior

For every register, define its address, access type (RO, RW, WO), reset value, read behavior, write behavior, side effects, and reserved-bit behavior.

### Completion indication

Decide whether `timer_done` is:

- A one-cycle pulse
- A sticky flag cleared by software
- A level held until another control event

These behaviors are not interchangeable and should be verified explicitly.

## 8. Testbench and Verification

The testbench drives inputs and checks outputs. It is not part of the synthesized hardware.

### Basic test scenarios

- Reset assertion and release
- Register write
- Register read
- Timer start/load
- Counting behavior
- Timer completion
- Repeated timer operation
- Invalid address behavior, if specified
- Writes during active counting, if supported
- Reset during active counting

### Verification approach

1. Apply reset.
2. Drive an APB SETUP phase.
3. Drive the ACCESS phase.
4. Check the expected register effect.
5. Start the timer using the implemented control mechanism.
6. Observe counter behavior or completion.
7. Compare actual output against expected behavior.
8. Inspect waveforms for protocol timing and off-by-one errors.

### Waveform signals to inspect

- `PCLK`
- `PRESETn`
- `PSEL`
- `PENABLE`
- `PWRITE`
- `PADDR`
- `PWDATA`
- `PRDATA`
- `timer_done`
- Internal counter and FSM state, if visible in simulation

## 9. Integration Lessons

- The testbench and DUT must agree on interface signal names, widths, and directions.
- Port mapping errors can cause incorrect behavior even if the DUT logic is correct.
- Bus timing assumptions must match between stimulus and design.
- Reset behavior must be deterministic.
- Internal functionality and external protocol behavior need separate verification.
- A block diagram describes connectivity; it does not prove protocol compliance.

## 10. Limitations to Document

Record these based on the actual implementation:

- Is this a simplified APB-style interface or a fully compliant APB version?
- Are `PREADY` and `PSLVERR` implemented?
- Is address decoding complete?
- Is read data valid only during an APB read, or continuously driven?
- Is timer start programmable?
- Is the completion indication a pulse or sticky status?
- Are parameter values constrained?
- Are invalid accesses handled?
- Has synthesis or timing analysis been performed?

Do not claim features that are not implemented or verified.

## 11. Suggested Repository Structure

```text
APB_Timer/
├── README.md
├── rtl/
│   └── apb_timer.v
├── tb/
│   └── apb_timer_tb.v
├── sim/
│   ├── run_sim.sh
│   └── waveform.vcd
└── docs/
    └── block_diagram.png
```

Keep generated simulation files out of version control unless they are intentionally included as project evidence. A waveform screenshot in `docs/` is usually more useful than committing a large generated VCD file.

## 12. Results to Add After Verification

Fill these in only after running the design:

- Simulator and version:
- Test cases passed:
- Test cases failed:
- Synthesis tool and version:
- Synthesized cell/gate statistics:
- Timing constraints used:
- Critical path / timing result:
- Known limitations:
- Next improvement:

## 13. Further Study Questions

### Protocol

1. Why does APB use SETUP and ACCESS phases?
2. Why must address and write data remain stable during a wait state?
3. What does transfer completion mean?
4. What behavior should an unmapped address produce?
5. What is missing from a simplified APB interface compared with a complete APB3 slave?

### RTL

1. Why should timer state update on a clock edge?
2. How do you determine counter width?
3. What causes off-by-one errors in terminal-count logic?
4. What is the difference between a pulse and a sticky completion flag?
5. How should reset during counting behave?

### Integration

1. What can go wrong if testbench and DUT widths do not match?
2. Why is named port mapping safer than positional mapping?
3. Which signals should be checked in a waveform?
4. How would you integrate this peripheral into a larger APB subsystem?
5. What additional logic is needed to connect an AXI master to this APB peripheral?

### Verification

1. How would you verify the exact number of timer clock cycles?
2. Which corner cases should be tested?
3. How would you detect an APB protocol violation?
4. How do simulation and synthesis answer different questions?
5. What evidence is needed before calling the design verified?

## 14. Summary

The APB Timer is a compact exercise in APB-style peripheral interfacing, register access and address decoding, synchronous counter design, testbench-to-DUT integration, functional simulation, and waveform analysis.

Its value comes from understanding and verifying the design—not from the complexity of the feature set.
