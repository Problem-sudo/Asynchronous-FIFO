# Asynchronous FIFO (Verilog)

A parameterized asynchronous FIFO that transfers data between independent write and read clock domains. The design uses Gray-coded pointers and two-flip-flop synchronizers for clock-domain crossing (CDC).

## Features

- Configurable data width (`DSIZE`) and address width (`ASIZE`)
- Independent write (`wclk`) and read (`rclk`) clocks
- Binary pointers for memory addressing and Gray pointers for CDC
- `wfull` and `rempty` status flags
- Active-low asynchronous resets for the write and read control logic

FIFO depth is `2^ASIZE`. Each pointer has `ASIZE+1` bits; the extra bit distinguishes wraparound when checking full and empty conditions.

## Architecture

| Module | Purpose |
|---|---|
| `FIFO.v` | Top-level module connecting memory, pointer logic, and synchronizers |
| `FIFO_memory.v` | Stores data; writes on the rising edge of `wclk` when enabled and not full, with a combinational read output |
| `two_ff_sync.v` | Two-stage synchronizer for transferring Gray-coded pointers between clock domains |
| `wptr_full.v` | Maintains the write pointer and generates `wfull` |
| `rptr_empty.v` | Maintains the read pointer and generates `rempty` |
| `FIFO_tb.v` | Simulation testbench |

## How It Works

1. A write is accepted when `winc` is high and `wfull` is low. Data is stored at `waddr` on a rising `wclk` edge.
2. A read is accepted when `rinc` is high and `rempty` is low. The read pointer advances on a rising `rclk` edge; `rdata` reflects the memory location selected by `raddr`.
3. Each binary pointer is converted to Gray code using `gray = (binary >> 1) ^ binary`.
4. Each Gray-coded pointer passes through a two-flop synchronizer into the opposite clock domain.
5. The read side asserts `rempty` when its next Gray pointer matches the synchronized write pointer. The write side asserts `wfull` when its next Gray pointer matches the synchronized read pointer with the two most-significant bits inverted.

Gray coding limits each pointer transition to one changing bit, reducing the risk of incoherent pointer samples during clock-domain crossing. The synchronizer reduces metastability risk; it does not eliminate it.

## Simulation

Open the project in Vivado, add the five design modules as design sources, and add `FIFO_tb.v` as a simulation source. Set `FIFO_tb` as the simulation top and run behavioral simulation.

The supplied testbench uses `DSIZE=8`, `ASIZE=3` (depth = 8), a 10 ns write-clock period, and a 20 ns read-clock period. It exercises concurrent write/read activity, writes while reads are stopped, and reads after writing stops.

**Testbench limitation:** The current testbench generates data and allows waveform inspection, but it does not contain a scoreboard or automated data comparisons. Therefore, it does not by itself prove error-free data ordering or verify every full/empty condition.

## Important Notes

- `FIFO_memory.v` has a synchronous write and a combinational (asynchronous) read; it does not clear the memory array on reset.
- `wrst_n` resets write-side control logic; `rrst_n` resets read-side control logic. In normal use, reset both sides consistently before starting transfers.
- The full-detection slice `wq2_rptr[ADDR_SIZE-2:0]` requires `ASIZE >= 2`.
- RTL simulation cannot demonstrate real hardware metastability behavior. FPGA implementation also requires appropriate CDC and timing review.
  ## Simulation Results

The following waveform demonstrates the asynchronous FIFO read/write operations and full/empty flag behavior.

![Asynchronous FIFO Simulation Waveform](Assets/Waveform.png)

## References


- [VLSI Verify – Asynchronous FIFO](https://vlsiverify.com/verilog/verilog-codes/asynchronous-fifo/)
