# Architecture Deep Dive

This document explains every component of the FPGA MoE Trading Engine — what it does, why it exists, and how data flows through the system.

## Table of Contents

1. [The Big Picture](#the-big-picture)
2. [Why FPGA? Why Not GPU or CPU?](#why-fpga-why-not-gpu-or-cpu)
3. [Data Flow: End to End](#data-flow-end-to-end)
4. [Stage 1: ITCH 5.0 Parser (SystemVerilog)](#stage-1-itch-50-parser)
5. [Stage 2: MoE Router (HLS)](#stage-2-moe-router)
6. [Stage 3: Expert MLPs (HLS)](#stage-3-expert-mlps)
7. [Stage 4: Matching Engine / LOB (HLS)](#stage-4-matching-engine)
8. [The Golden Model (C++)](#the-golden-model)
9. [Verification Strategy](#verification-strategy)
10. [Fixed-Point Arithmetic](#fixed-point-arithmetic)
11. [AXI-Stream Protocol](#axi-stream-protocol)
12. [Key Design Decisions](#key-design-decisions)
13. [Performance Analysis](#performance-analysis)

---

## The Big Picture

This project implements a **complete trading pipeline in hardware**:

```
Market Data (ITCH) → Parse → AI Decision (MoE) → Execute (LOB) → Trade Signal
        │                │              │                │              │
    10GbE wire     SystemVerilog    Vitis HLS       Vitis HLS      Output
    (raw bytes)    (RTL FSM)       (C++ → gates)   (C++ → gates)  (action)
```

**In plain English:** Raw stock market data arrives over a 10 Gigabit Ethernet wire as a stream of bytes. Our FPGA chip:
1. **Parses** the bytes to understand "someone wants to buy 100 shares of AAPL at $150"
2. **Runs AI** (a neural network called Mixture of Experts) to decide "should we trade?"
3. **Checks the order book** to see if we can match against existing orders
4. **Outputs a trade signal** — all in under 450 nanoseconds (444ns verified, see below)

For context, 444 nanoseconds is the time it takes light to travel about 130 meters. A CPU-based system would take 1-10 *micro*seconds — 2x to 20x slower.

---

## Why FPGA? Why Not GPU or CPU?

### The Latency Ladder

| Platform | Typical Latency | Why |
|----------|----------------|-----|
| **CPU** | 1-10 μs | OS scheduling, cache misses, branch mispredictions |
| **GPU** | 10-50 μs | PCIe transfer latency (~10μs) before compute even starts |
| **FPGA** | 10-100 ns | Data flows through logic gates — no instruction fetch, no memory hierarchy |
| **ASIC** | 1-10 ns | Custom silicon — but costs $10M+ to manufacture |

### Why FPGAs Win for Trading

1. **Deterministic latency**: Every clock cycle does the same work. No jitter from garbage collection, context switches, or cache behavior. In trading, *consistency* matters as much as raw speed.

2. **Wire-to-wire processing**: The FPGA sits directly on the network path. Data bytes enter one side of the chip and trade decisions exit the other side — no PCIe bus, no DMA, no kernel drivers in the way.

3. **Spatial parallelism**: Instead of executing instructions one at a time (like a CPU), an FPGA runs *everything simultaneously*. The parser, AI model, and order book all operate in parallel as physical circuits.

4. **Reprogrammability**: Unlike an ASIC, we can update the FPGA's logic without manufacturing new hardware. Change the AI model? Just recompile and reprogram.

---

## Data Flow: End to End

```
┌─────────────────────────────────────────────────────────────────────┐
│                        FPGA Chip (Simplified)                       │
│                                                                     │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────────────┐│
│  │  10GbE   │──→│  ITCH    │──→│   MoE    │──→│    Matching      ││
│  │  MAC     │   │  Parser  │   │  Engine  │   │    Engine (LOB)  ││
│  │          │   │          │   │          │   │                  ││
│  │ Raw bytes│   │ Structured│   │ Trade    │   │ Trade Signal     ││
│  │ 64b/clk │   │ order    │   │ decision │   │ (Buy/Sell/Hold)  ││
│  └──────────┘   └──────────┘   └──────────┘   └──────────────────┘│
│                                                                     │
│  Interface: ────AXI-Stream────→────AXI-Stream──→────AXI-Stream────→│
└─────────────────────────────────────────────────────────────────────┘
```

### Clock-by-Clock: What Happens When a Market Data Packet Arrives

1. **Clock 0**: 10GbE MAC delivers the first 8 bytes on `s_axis_tdata[63:0]`. The ITCH parser sees byte 0 = `0x41` ('A' = Add Order) and enters the parsing FSM.

2. **Clocks 1-4**: The parser accumulates timestamp, order reference, side, shares, stock symbol, and price across 5 beats of 8 bytes each (36 bytes total for an Add Order).

3. **Clock 5**: The parser asserts `order_out.valid = 1` for exactly one cycle, presenting all parsed fields to the next stage.

4. **Clock 6**: The MoE router reads the parsed order, extracts features, and computes gating scores for all 4 experts in a single cycle (fully unrolled/pipelined).

5. **Clock 7**: The top-2 expert MLPs compute their outputs in parallel.

6. **Clock 8**: The weighted expert outputs are combined into a trade decision (Buy/Sell/Hold + confidence score).

7. **Clock 9**: The matching engine checks the Limit Order Book and produces a trade signal.

**Total (simplified walkthrough): ~10 clock cycles at 250MHz = 40 nanoseconds.** This is a conceptual, one-cycle-per-stage illustration and does not model realistic per-module cycle counts (e.g. a multi-beat LOB update or a multi-cycle MoE routing pass). The actual synthesized pipeline takes 111 cycles (444 ns) end-to-end at 250MHz — see the [Latency Budget](#latency-budget) below for the verified, per-module breakdown.

---

## Stage 1: ITCH 5.0 Parser

**File**: `src/rtl/itch_parser.sv`

### What is ITCH?

ITCH 5.0 is NASDAQ's native market data feed protocol. It's a binary protocol — unlike JSON or XML, every field is a fixed number of bytes at a known offset. This makes it ideal for hardware parsing: no string matching, no variable-length fields, just byte extraction.

### How the Parser Works

The parser is a **Finite State Machine (FSM)** that processes one 64-bit AXI-Stream beat (8 bytes) per clock cycle:

```
            ┌────────┐  supported msg_type   ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
  ─────────→│  IDLE  │─────────────────────→│ PARSE_B1 │─→│ PARSE_B2 │─→│ PARSE_B3 │─→│ PARSE_B4 │─→│   EMIT   │─┐
            │(beat 0)│                       │ (beat 1) │  │ (beat 2) │  │ (beat 3) │  │ (beat 4) │  │(1 cycle) │ │
            └───┬────┘                       └──────────┘  └──────────┘  └──────────┘  └──────────┘  └──────────┘ │
                │ unsupported msg_type                                                                             │
                └─────────────────────────────────────────────────────────────────────────────────────────────────┘
                  (loops back to IDLE; beat 0 already consumed)                              order_out.valid = 1 in EMIT
```

**Key insight**: The parser never buffers an entire message. It extracts bytes *as they arrive* using the `` `BYTE(...) `` macro, which indexes into the current 64-bit beat via a bit-slice. This means parsing takes exactly 5 clock cycles (beats 0–4) for the 36-byte Add message, plus 1 cycle to assert `EMIT`.

### ITCH Add Order Message Layout

```
Byte:  0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15
     ┌──┬─────┬─────┬──────────────┬────────────────────
     │'A│Locte│Track│  Timestamp   │   Order Reference
     │  │     │ Num │  (6 bytes)   │     (8 bytes)
     └──┴─────┴─────┴──────────────┴────────────────────

Byte: 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35
     ─────────────┬──┬───────────┬───────────────────────┬──────────┐
      Ref (cont)  │BS│  Shares   │    Stock Symbol        │  Price   │
                  │  │ (4 bytes) │    (8 bytes ASCII)     │(4 bytes) │
     ─────────────┴──┴───────────┴───────────────────────┴──────────┘
```

---

## Stage 2: MoE Router

**Files**: `src/hls/moe_router/moe_router.hpp`, `moe_router.cpp`

### What is Mixture of Experts (MoE)?

MoE is a neural network architecture where instead of one big network, you have many small "expert" networks and a "router" that picks which experts to use for each input. Think of it like a hospital:

- **Dense network** = one doctor who does everything (slow, overworked)
- **MoE network** = reception desk (router) + specialist doctors (experts)

The router looks at your symptoms (input features) and sends you to the 2 most relevant specialists. This is much faster because:
- Only 2 of N experts run (not all N) — **sparse activation**
- Each expert is small and specialized
- Different market conditions route to different experts

### Router Algorithm

```
Input: Feature vector [f0, f1, ..., f7]

Step 1: Score each expert
  score[e] = bias[e] + Σ(weight[e][f] × feature[f])  for each expert e

Step 2: Top-K selection (K=2)
  Find the 2 experts with the highest scores

Step 3: Softmax approximation
  Convert scores to gating weights that sum to ~1.0
  Uses piecewise-linear sigmoid (hardware-friendly, no exp() needed)

Step 4: Dispatch
  Send the feature vector + gating weight to each selected expert
```

### HLS Pragmas Explained

```cpp
#pragma HLS PIPELINE II=1      // Process one input per clock cycle
#pragma HLS UNROLL             // Convert loop into parallel hardware
#pragma HLS ARRAY_PARTITION    // Split array into separate BRAM banks
#pragma HLS INTERFACE axis     // Use AXI-Stream protocol for I/O
#pragma HLS BIND_STORAGE variable=table impl=bram  // Store this array in Block RAM
```

---

## Stage 3: Expert MLPs

**Files**: `src/hls/experts/expert_kernel.hpp`, `expert_kernel.cpp`

Each expert is a 2-layer Multi-Layer Perceptron (MLP):

```
Input (8 features)
        │
        ▼
┌───────────────┐
│   Layer 1     │  8 inputs × 16 hidden neurons
│   (Linear)    │  + bias + ReLU activation
└───────┬───────┘
        │ 16 values
        ▼
┌───────────────┐
│   Layer 2     │  16 hidden → 1 scalar output
│   (Linear)    │  + bias
└───────┬───────┘
        │ 1 value
        ▼
  Expert Output (scalar)
```

**ReLU activation**: `relu(x) = max(0, x)`. In hardware, this is literally checking the sign bit — if negative, output zero. One of the simplest possible activation functions.

**Why MLP?** MLPs are the simplest neural network architecture that can learn nonlinear patterns. In HLS, each multiply-accumulate becomes a DSP slice on the FPGA. With `#pragma HLS UNROLL`, all 16 hidden neurons compute simultaneously.

---

## Stage 4: Matching Engine

**Files**: `src/hls/matching_engine/lob.hpp`, `lob.cpp`

### What is a Limit Order Book (LOB)?

A LOB tracks all outstanding buy and sell orders for a stock, organized by price:

```
     SELL (Ask) Side          BUY (Bid) Side
     ──────────────          ──────────────
     $150.05  ×200           $150.00  ×100   ← Best Bid
     $150.10  ×500           $149.95  ×300
     $150.15  ×150           $149.90  ×200
         ↑                       ↑
     Best Ask               Prices decrease
     (lowest sell)          downward
```

**The spread** is the gap between best bid and best ask ($150.05 - $150.00 = $0.05 in this example). This is where market makers profit.

### How Matching Works (Conceptually)

This is how a limit order book *in general* decides whether an incoming order crosses the spread:
1. **Buy order at $150.10**: Price ≥ best ask ($150.05), so it **crosses** — the exchange matches it against the ask, filling 200 shares at $150.05, and the remaining quantity goes on the bid book.
2. **Sell order at $149.80**: Price ≤ best bid ($150.00), so it **crosses** — the exchange matches it against the bid.
3. **Buy order at $149.90**: Price < best ask, so **no match** — add to bid book.

This project does not implement its own order-crossing logic. The exchange has already matched orders before publishing the ITCH feed, so `lob.cpp`'s `process_one()` only replays Add/Delete/Execute/Cancel/Replace messages into per-price-level share counts — it never checks whether an incoming order's price crosses the opposite side's best price.

### BRAM-Partitioned Design

Instead of searching through a sorted list (slow), we use the price itself as a BRAM address:

```
BRAM Address = Price in ticks
BRAM[1000] = quantity at $10.00
BRAM[1001] = quantity at $10.01
BRAM[1002] = quantity at $10.02
...
```

This gives O(1) price-level access — no searching needed. The FPGA's Block RAM is perfect for this because it provides single-cycle read/write access.

---

## The Golden Model

**Files**: `src/golden_model/itch_parser.{hpp,cpp}`, `order_book.{hpp,cpp}`, `main.cpp`

The golden model is a **pure C++ implementation** of ITCH parsing and order-book maintenance. It exists for one reason: to provide ground truth for verification of those two stages (see the "Golden Model Units" row in the Verification Strategy table below). MoE router/expert parity is verified separately, via the HLS C-simulation testbenches under `src/hls/`.

### Components

1. **`ITCHParser` class** (`itch_parser.hpp`/`.cpp`): Parses raw ITCH byte buffers, matching the RTL parser byte-for-byte, and dispatches parsed messages via callbacks.

2. **`OrderBook` class** (`order_book.hpp`/`.cpp`): Software LOB using `std::map` (red-black tree) — a different data structure than the hardware's BRAM-addressed arrays, but one that produces identical matching results.

3. **`main.cpp`**: CLI driver that wires the parser's callbacks to the order book's mutators and reports benchmark/book-state output.

### Why "Golden"?

In hardware verification, the "golden model" is the trusted reference. You run the same inputs through both the golden model and the hardware, then compare outputs field by field. If they match, the hardware is correct.

---

## Verification Strategy

```
                    ┌──────────────┐
                    │  Test Data   │
                    │ (ITCH msgs)  │
                    └──────┬───────┘
                           │
              ┌────────────┴────────────┐
              │                         │
              ▼                         ▼
     ┌────────────────┐       ┌────────────────┐
     │  Golden Model  │       │  Verilator     │
     │  (C++ on CPU)  │       │  (RTL → C++)   │
     └───────┬────────┘       └───────┬────────┘
             │                        │
             ▼                        ▼
     ┌────────────────┐       ┌────────────────┐
     │ golden_trace   │       │ verilator_trace│
     │   .csv         │       │   .csv         │
     └───────┬────────┘       └───────┬────────┘
             │                        │
             └───────────┬────────────┘
                         │
                         ▼
                ┌────────────────┐
                │ verify_trace.py│
                │  (field-by-    │
                │   field diff)  │
                └───────┬────────┘
                        │
                        ▼
                   PASS / FAIL
```

### Three Levels of Verification

1. **Golden Model + Sanitizers**: The CI debug build (`make debug`) compiles the golden model with AddressSanitizer + UndefinedBehaviorSanitizer to prove the reference implementation is memory-safe (no leaks, no out-of-bounds access). A stricter `make valgrind` target also exists but is run manually, not in CI (see [LEARNING_GUIDE.md](LEARNING_GUIDE.md)).

2. **Verilator Simulation**: Compiles SystemVerilog into C++ and runs a cycle-accurate simulation. The testbench feeds ITCH packets and checks parser outputs. It also links the golden model directly into the harness (`sim/verilator/sim_main.cpp`) and compares `best_bid` after every message in-process, reporting a running match/mismatch count — this is the bit-accuracy check that actually runs today, in CI's `verilator` job.

3. **Trace Comparison**: `sim/scripts/verify_trace.py` compares golden and hardware traces field-by-field from `golden_trace.csv` / `verilator_trace.csv` files, as shown in the diagram above. Nothing in this repo currently generates those two CSVs, so treat this as a template for a more detailed, file-based diff you can wire up yourself — not a step that runs as-is. `sim/compare.py` is a closer-to-working starting point: it runs the golden model and the Verilator sim on the same input and reports latency stats, but it only diffs `best_bid`/order counts loosely, not a full per-field trace (see the `NOTE` it prints).

---

## Fixed-Point Arithmetic

### Why Not Floating Point?

Floating-point (`float`, `double`) on FPGAs is:
- **Slow**: FP multiply takes ~5 clock cycles vs 1 for fixed-point
- **Large**: FP units use ~5x more logic resources
- **Non-deterministic**: Rounding can vary between implementations

### How Fixed-Point Works

The project uses `ap_fixed<16, 6>` (see `src/hls/moe_router/moe_router.hpp`), which means:
- 16 total bits
- 6 integer bits (range: -32 to +31.999)
- 10 fractional bits (resolution: 1/1024 ≈ 0.001)

```
Bit layout:  [S IIIII . FFFFFFFFFF]
              │ │     │ │
              │ │     │ └── 10 fractional bits
              │ │     └──── decimal point (implied)
              │ └──────────── 5 integer bits
              └────────────── 1 sign bit

Example: 3.75 in decimal
  = 3 + 0.5 + 0.25
  = 000011.1100000000 in binary
  = raw value: 0x0F00 = 3840
  Verify: 3840 / 1024 = 3.75 ✓
```

### Multiplication

Fixed-point multiply: multiply the raw values, then shift right by FRAC_BITS.

```
  3.75 × 2.5
  = 3840 × 2560 = 9830400
  9830400 >> 10 = 9600
  9600 / 1024 = 9.375 ✓
```

---

## AXI-Stream Protocol

AXI-Stream is the standard interface for streaming data on FPGAs. Think of it like a conveyor belt:

```
Signal      Description                     Analogy
──────      ───────────                     ───────
tdata       The data payload (64 bits)      The package on the belt
tvalid      "Data is ready"                 Green light: belt is moving
tready      "I can accept data"             Receiver says "I'm ready"
tlast       "This is the last beat"         End-of-packet marker
tkeep       Which bytes are valid           Which of the 8 bytes matter
```

**Handshake rule**: Data transfers only when `tvalid && tready` are both high on the same clock edge. This creates **backpressure** — if the receiver isn't ready, the sender waits.

In our design, `tready` is high whenever the parser is not in its `EMIT` state (and reset is deasserted) — it deasserts for one cycle per parsed message while the output is presented, then reasserts. The parser must otherwise keep up with line rate; dropping packets in trading would be catastrophic.

---

## Key Design Decisions

### 1. "Parse-as-you-go" vs. "Buffer-then-parse"
We chose parse-as-you-go: the FSM extracts fields from each AXI-Stream beat as it arrives, without buffering the full message. This minimizes latency (5 cycles vs. 5+N cycles) at the cost of more complex FSM logic.

### 2. Piecewise-linear sigmoid vs. LUT-based
The MoE softmax uses `sigmoid(x) ≈ 0.5 + 0.25x` for |x| < 2. This avoids both a lookup table (BRAM cost) and a Taylor series (compute cost). The approximation error is negligible for gating weights.

### 3. Top-2 experts (K=2)
With K=2, only 2 of 4 experts run per input. This means the compute cost scales with K, not N — critical for meeting the sub-microsecond budget. The two experts run in parallel on separate hardware.

### 4. BRAM-addressed LOB
Using price-as-address gives O(1) access but limits the price range to MAX_PRICE_LEVELS ticks. With `MAX_PRICE_LEVELS=64` and a $0.01 tick size, the flat book covers a $0.63 window (e.g. $175.00–$175.63) — a production design would re-center this window around the current best bid/ask rather than use one fixed range.

### 5. Separate golden model (not just HLS csim)
The golden model is a standalone C++ program, not an HLS cosimulation. This means it can run without Xilinx tools, making CI/CD possible on standard GitHub Actions runners.

---

## Performance Analysis

### Latency Budget

Verified, synthesis-measured cycle counts (250MHz clock, 4 ns/cycle) — see `src/hls/generate_hft_plots.py`:

| Stage | Cycles | Time @ 250MHz |
|-------|--------|---------------|
| LOB Update | 42 | 168 ns |
| MoE Routing | 65 | 260 ns |
| Expert Inference | 4 | 16 ns |
| **Total pipeline** | **111** | **444 ns** |

This matches the headline "444 nanoseconds" figure in the [README](../README.md). The simplified clock-by-clock walkthrough above illustrates the conceptual pipeline stages, not this verified breakdown.

### Throughput

The MoE router and expert kernels pipeline at II=1, but the matching engine (LOB update) is the throughput bottleneck at II=3 — one order every 3 clock cycles (see `src/hls/README.md`). At a 250MHz clock, this yields the synthesized design's **83.3 million messages/sec** (see README) — throughput is decoupled from the 111-cycle pipeline latency once the pipeline is full.

### Resource Estimates (approximate)

| Resource | ITCH Parser | MoE Router | Experts (×2) | Matching Engine |
|----------|-------------|------------|--------------|-----------------|
| LUTs | ~500 | ~2,000 | ~3,000 | ~1,000 |
| FFs | ~300 | ~1,000 | ~1,500 | ~500 |
| DSPs | 0 | 64 | ~288 | 0 |
| BRAM | 0 | 2 | 4 | 8 |
