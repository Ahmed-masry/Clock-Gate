# Latch-based clock gating cell

A clock-gating cell in Verilog: a level-sensitive latch captures the clock enable while the clock is low, and the latched enable is ANDed with the clock to produce the gated clock. This avoids glitches on the gated clock when the enable changes.

## Design overview

- Inputs: `CLK`, `CLK_EN`. Output: `GATED_CLK`.
- The latch is transparent while `CLK` is low; the AND gate passes the clock only while the latched enable is high.
- A commented-out standard-cell instance (`TLATNCAX12M`) in the source shows the intended cell mapping for synthesis.

## Repository map

| File | Purpose |
| --- | --- |
| `CLK_GATE.v` | Clock-gating cell |

## Verification status

RTL only; no testbench is included in this repository.
