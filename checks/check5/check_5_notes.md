## ISA Project Notes — Part V (Execute)

Continues from `check4/check_4_notes.md` (Part IV: decode with the two-phase
pipeline clock, complete and submitted).

Scope this checkpoint, per the rubric (`check5/rubric/rubric.html`, 15 pts):
the ALU (B, 5.0), NZCV flags and the comparisons built on them (C, 4.0),
load/store address calculation (D, 3.0), forwarding (E, 3.5), the load-use
stall (F, 2.0), and branch resolution against the fetch prediction (G, 2.0),
plus build/structure (A, 0.5).

## Rubric/writeup cross-check (done before any design work)

* **Rubric B1 lists "Slt/SltU" as ALU operations; the writeup's `AluOp` enum
  has none.** The writeup says set-less-than uses `Sub` and takes its 0/1
  result from the flags, and rubric Category C grades exactly that ("SLT/SLTU
  produce the correct set result", deduction for "result placed in the wrong
  bit"). Writeup wins: the enum stays at its 13 operations.
* **"The ALU must not inspect the instruction" (B4, D2) vs. SLT, branches,
  JAL/JALR and MULH*, which all need funct3/opcode.** Reconciled by splitting
  the work in two (decision B0 below): a pure ALU that sees only
  `(aluop, left, right)`, and the execute stage around it, which may read
  `inst` for the things no `AluOp` expresses.
* **Forwarding (E) and the load-use fix (F) assume EX/MEM and MEM/WB latches
  and memory/writeback stages that don't exist yet.** See A2.
* **Load-use detection needs `memop`, which decode doesn't populate yet.**
  Table 5 encoding: 0 = none, `0b0XX` load, `0b1XX` store, `XX` = 01 byte /
  10 half / 11 word (LBU/LHU vs. LB/LH are told apart by funct3 in `inst`).
* **Fetch doesn't consult the branch predictor yet, the BTB stores no
  targets, and `Hart::bp` is private with no accessor.** See F1–F4.
* **The writeup's own timing implies a third RAW case** that the two graded
  forwarding paths don't cover. See E1.

## Decisions

### A. Structure and scope

* **A1 — Files.** `execute.hpp` / `execute.cpp`, following fetch/decode:
  `execute_rising_edge` / `execute_falling_edge`, with the ALU as its own
  function in the same file. *(Files created.)*
* **A2 — Latches.** `HartPipelineObject` extended with `ex_mem_current/next`
  and `mem_wb_current/next`, all seeded with the NOP bubble like the existing
  two pairs. *(Done.)* Minimal placeholder memory/writeback stages (memory
  passes the latch through, with a basic load via `hart.read_memory` so
  load-use is testable; writeback writes `rd` on its falling edge) are the
  recommended way to make forwarding observable end-to-end; Parts VI/VII
  replace them.

### B. ALU (Category B)

* **B0 — Pure ALU.** The ALU is a function of `(aluop, left, right)` that
  returns `result` and NZCV and never sees `inst`. The execute stage calls
  it and then uses `inst` only for SLT/SLTU, the branch condition, JAL/JALR.
  Loads and stores get no special-casing in execute at all (D2).
  *Note:* the current stub `Latch alu(Hart&, Latch)` hands the ALU the whole
  latch, including `inst`. Rubric B4 docks if the ALU inspects the
  instruction, so the signature should end up taking only the op and the two
  operands.
* **B1 — No undefined behavior in the host.**
  - Add/Sub/Mul in `uint32_t` (signed overflow is UB in C++).
  - Shift amounts masked with `& 0x1F` (B2).
  - `RightShiftA` on a signed cast (arithmetic shift is defined since C++20).
  - Division: RISC-V's defined results, checked *before* dividing
    (`INT_MIN / -1` raises SIGFPE on x86, not just a wrong value):
    divide by zero → DIV/DIVU all ones, REM/REMU the dividend;
    `INT_MIN / -1` → DIV `INT_MIN`, REM 0. (B3, 2.5 pts. Confirm against the
    M-extension chapter's table.)
* **B2 — MULH / MULHSU / MULHU: OPEN.** `Mul` is "signed multiplication", and
  a pure ALU that sees only `Mul` can't produce the high half of an unsigned
  or mixed-sign product. Options: execute does those three outside the ALU,
  or `Mul` returns a 64-bit product and execute picks a half (still wrong for
  MULHU/MULHSU). The TA's answers have conflicted, so this is going to the
  instructor.

### C. Flags and conditions (Category C)

* **C1 — Which ops set flags.** N and Z for every op; C and V only for Add
  and Sub (single ≥33-bit add, Sub = `a + ~b + 1`), 0 otherwise.
* **C2 — Flags stay local to execute.** Branches and SLT are decided in the
  same tick, so no flags field is added to `Instruction` (Table 5 unchanged).
* **C3 — Carry convention.** C = 1 means *no borrow* (a ≥ b unsigned).
  Conditions: BEQ Z==1, BNE Z==0, BLT/SLT N!=V, BGE N==V, BLTU/SLTU C==0,
  BGEU C==1. Unit-tested at the `0xFFFFFFFF` boundary per the writeup's
  warning box and rubric C1.

### D. What execute writes into `result`

* **D1 — JAL/JALR `result` = link value (own latch PC + 4).** That's what
  writeback puts in `rd` and what forwarding hands a dependent instruction.
  The jump target is computed separately: JAL = latch PC + `disp`;
  JALR = `(rs1 + imm) & ~1` (ALU Add, then execute clears bit 0 and replaces
  `result` with the link value).
* **D2 — SLT/SLTU `result`** = the condition bit in bit 0 (C2 rubric).

### E. Forwarding and stalls (Categories E, F)

* **E1 — Decode also bypasses from MEM/WB current.** Per the writeup's
  timing, the instruction three behind a producer reads the register file on
  the rising edge of the same tick writeback writes it on the falling edge,
  so it reads a stale value, and by the time it reaches execute the producer
  has left MEM/WB. Fix: when decode reads a register on its rising edge, it
  also checks `mem_wb_current` and takes its `result` if `rd` matches (and
  rd != 0). Reads only a current latch on a rising edge, so it respects the
  two-phase rules. Not graded by the rubric, but needed for correctness.
* **Execute forwarding (graded, E):** EX/MEM current takes priority over
  MEM/WB current; forward only when the producer writes a register and
  rd != 0; read only current latches on the rising edge.
* **E2 — Generalized load-use check.** Forwarding EX/MEM's `result` is wrong
  for any producer whose `rd` value is only known after execute: LOAD, AMO,
  LR, SC (memory stage), CSR instructions (CSR access stage), ECALL (writeback
  writes `a0`). The load-use check becomes "produces its value after execute"
  rather than "is a LOAD"; later parts add to that list.
* **E3 — Stall/redirect/squash via control signals.** Per-HART signals
  (`stall`, `redirect`, `redirect_target`, `squash`, in
  `HartPipelineObject`) are written only during rising edges and read only
  during falling edges; the phase barrier makes that safe. Decode's rising
  edge detects load-use by reading `id_ex_current`. On a stall's falling
  edge: fetch doesn't commit the PC or latch IF/ID; decode loads a NOP
  bubble into ID/EX. Exactly one cycle, then the value forwards from MEM/WB.
  The cycle counter doesn't advance while the PC is frozen.
* **E4 — Priority.** If execute detects a misprediction in the same tick
  decode requests a load-use stall, redirect + squash win: the stalled
  instruction is on the wrong path and is about to be squashed.

### F. Branch prediction and resolution (Category G)

* **F1 — Fetch predicts and computes the target itself** (the BTB holds only
  tag + 2-bit state, per the writeup):
  - conditional branches: own PC + B-type immediate (reuse decode's
    extraction);
  - JAL: always taken, target computable in fetch, never mispredicts;
  - JALR: predict fall-through; take the redirect every time.
* **F2 — The latch carries the prediction** (`predicted_next_pc`, or
  `predicted_taken` + `predicted_target`) so execute compares against what
  fetch actually guessed. Lives in `Latch`, not `Instruction`.
* **F3 — Reading the 2-bit state:** taken if state ≥ 2 (0 = strongly
  not-taken, 3 = strongly taken, matching `-bpD`). To check: whether `-bp 0`
  ("disables branch prediction") should predict not-taken rather than
  returning the `-bpD` default as `predict()` does now.
* **F4 — Update and redirect timing.** Execute records the outcome on its
  rising edge and applies `update()` on its falling edge (fetch reads the
  table during rising edges). Fetch's falling edge commits, in priority
  order: redirect target → its own predicted next PC → hold (stall). A
  correct prediction costs no bubble.

## Build order (writeup's milestone list)

1. ALU + flags (golden reference; unit-testable in isolation).
2. Stall-only hazard handling (always correct).
3. Forwarding.
4. Load-use stall.
5. Branch resolution / prediction.

## Open questions

* ~~B2 — MULH/MULHSU/MULHU~~ **Resolved 2026-11-02.** The TA list requires
  them. Decision: the ALU's `Mul` gives the low 32 bits (MUL); the execute
  stage, when `aluop == Mul` and funct3 is 001/010/011, recomputes the 64-bit
  product with correctly signed operands (sign bit 31 via `int32_t` before
  widening to 64) and takes the upper 32 bits. The ALU stays pure (B4).
* ~~F3 — meaning of `-bp 0`~~ **Resolved 2026-11-04** (instructor; see "Instructor answers" below).
* ~~A2 — placeholder memory/writeback stages~~ **Resolved 2026-11-02** (TA
  quote under "A2 — TA clarification" below).

## TA instruction list (2026-11-02, per the instructor's requirements)

Quoted as relayed by the TA:

> Core: ADD, SUB, SLL, SLT, SLTU, XOR, SRL, SRA, OR, AND, ADDI, SLTI, SLTIU, XORI, ORI, ANDI, SLLI, SRLI, SRAI
> Load/Store: LB, LH, LW, LBU, LHU, SB, SH, SW,
> Branch: BEQ, BNE, BLT, BGE, BLTU, BGEU
> Jump: LUI, AUIPC, JAL, JALR
> M extension: MUL, MULH, MULHSU, MULHU, DIV, DIVU, REM, REMU
> A extension: LR.W, SC.W, AMOSWAP, AMOADD, AMOXOR, AMOAND, AMOOR, AMOMIN, AMOMAX, AMOMINU, AMOMAXU
> CSR: CSRRW, CSRRS, CSRRC, CSRRWI, CSRRSI, CSRRCI
> Other: ECALL + SFENCE.VMA

Checked against decode the same day: all 64 listed instructions decode
without parking and get the expected `aluop` (placeholders as in Part IV).
FENCE, FENCE.I, MRET, WFI and URET, which aren't listed, park as illegal.
No decode changes needed.

* **EBREAK is not on the list.** Decode currently replaces it with the NOP
  word, per the earlier TA ruling (Part IV notes). Open: whether the new list
  means EBREAK should now park instead, or whether the NOP ruling still stands.

## A2 — TA clarification (2026-11-02)

Asked whether/how to build placeholder memory and writeback stages for Part V.
TA's answer, quoted:

> I would set up a latch for exe/mem, and mem/writeback like you've set up for previous stages
>
> You could have each stage perform basic functionality without much error checking:
> Mem should accept registers, perform load/store (assume it will work), forward result to mem/writeback latch
> Writeback would write result to destination register if instruction does that
>
> All you really need is for the registers to have the same values consistently (rd, result, aluop, etc) passed through and available to be grabbed, know which registers are being used by an instruction, and whether the result is available yet

Takeaways: build real (minimal) memory and writeback stages with their own
latches; loads/stores work without the full Part VI error handling;
writeback writes `rd` when the instruction writes a register. The latches
must carry everything forwarding needs (rd, result, aluop, ...), plus
"which registers an instruction uses" and "is the result available yet"
(the E2 generalized load-use check).

## Branch prediction as built (2026-11-03)

* `Latch::predicted_next_pc` carries fetch's guess (decision F2, single next-PC
  field). Fetch's rising edge predicts: conditional branch → table state ≥ 2
  ? PC + B-imm : PC + 4; JAL → PC + J-imm; everything else (JALR included) →
  PC + 4. Fetch's falling edge commits, in order: redirect → `redirect_pc`;
  stall → hold PC and IF/ID; else → `predicted_next_pc`.
* Execute computes the actual next PC for branches/JAL/JALR only and
  redirects only when it differs from `predicted_next_pc`; `redirect_pc` is
  the actual next PC (PC + 4 when a predicted-taken branch isn't taken).
  JAL/JALR go through the same check (rubric G2).
* Predictor update: only conditional branches, recorded on execute's rising
  edge (`branch_resolved_tick`, `recorded_branch_pc`,
  `recorded_branch_outcome`) and applied with `update_bp` on execute's
  falling edge (fetch reads the table on the rising edge; decision F4).
* Verified by `tests/pipeline_predict_test.cpp`: identical results under
  `-bp 0`, `-bp 64 -bpD 0`, `-bp 64 -bpD 3`, `-bp 1 -bpD 2`; correct
  predictions cost no bubble; mispredictions cost exactly 2; a 20-iteration
  loop finishes at tick 51 with `-bp 64` vs. 83 with `-bp 0`.
* Still open: F3 (`-bp 0` currently predicts the `-bpD` default rather than
  "disabled = not taken"); wrong-path fetch past RAM still parks immediately.

## Cycle / instret counters (2026-11-03)

* Both counters move to fetch's **falling** edge (the old `fetch()` rising-edge
  `instret` increment double-counted a stall's re-fetch and changed visible
  CSR state during the rising phase).
* `cycle` increments on every tick the PC moves: the redirect branch and the
  normal-commit branch, not the stall branch, not while parked (writeup:
  "When the program counter (PC) is frozen ... the cycle counter will not
  increase"; "Flushed instructions ... still count towards the cycle count").
* ~~OPEN QUESTION~~ **Resolved 2026-11-04: count in both** (instructor; see "Instructor answers" below). `instret` is incremented in **both**
  the redirect and normal-commit branches, following the writeup's literal
  "When an instruction is fetched, that HART's instruction execution
  (retired) counter will be increased by one". The alternative is counting
  only normal commits, since the instruction fetched on a redirect tick is
  discarded and never retires. The writeup only says flushed instructions
  count toward *cycles*.

## Wrong-path fetch faults (2026-11-03)

* `Latch::illegal` replaced by `ParkReason fault` (`Running` = no fault).
  Fetch sets `Access` for a PC past RAM and `Running` on every good fetch;
  decode sets `IllegalInstruction` (both of its illegal paths) only if
  `fault` is still `Running`, so the first fault recorded wins; execute's
  rising edge parks with `fault` when it reaches `id_ex_current`. A
  squashed wrong-path fetch fault never parks the HART.
* Verified by `tests/pipeline_fetch_fault_test.cpp`.
* Drain on park: writeback now runs even when parked (unnamed `Hart&` for
  the rising edge), memory still stops, so the instruction in WB completes
  but the one in MEM does not. Revisit (user: "We might have to revisit the
  parked-HART drain thing later").

## Instructor answers (2026-11-04)

Asked the instructor the two open questions (F3 and instret at redirects).
Answers, quoted:

> 1) (About F3) I don't think the writeup says, I looked online and found that the most common case is to predict not-taken and continue with the next sequential instruction.

> 2) (About instret) You are right, it should increment the counter in both cases. It's more of a tracker how many times we have fetched an instruction rather than how many times we were correct with branch redirects

Takeaways:
* `-bp 0` = prediction disabled = predict not taken: fetch continues with the
  next sequential instruction, regardless of `-bpD`. (Today `predict()`
  returns `-bpD` when the table has no rows, so `-bp 0 -bpD 3` still
  predicts taken: needs a change.)
* `instret` counts every fetch that's committed, including the tick of a
  redirect; current code already does this.
* Implemented 2026-11-04: `BranchPredictor::predict` returns 0 (not taken)
  when `bp_rows == 0`; the `-bpD` default still applies to a PC missing from
  an existing table. JAL is still predicted taken in fetch under `-bp 0`
  (its prediction never uses the table); user's choice, "fine for now".
  Verified by the "-bp 0 predicts not taken regardless of -bpD" section of
  `tests/pipeline_predict_test.cpp`.

## Precise parking / drain (2026-11-04)

Rule: when an instruction faults, every older instruction completes
(register writes, stores) and neither it nor anything younger has any effect.
* Memory and writeback ignore `is_parked()` (everything in MEM/WB is older
  than any fault from execute), which also removed a stage-order dependence
  in memory's rising edge.
* Execute's falling edge puts a bubble into `ex_mem_current` whenever the
  HART is parked, so the faulting instruction and anything younger never
  reach memory.
* Memory faults are decided on the **rising** edge for both loads and stores
  (a falling-edge store check let execute's falling edge latch the younger
  instruction first in fetch-first order); the faulting instruction passes a
  bubble on, and the falling edge only performs stores that passed.
* `main.cpp`: per-HART `drain_ticks_left` (starts at 2, decremented at the
  end of each tick the HART is parked); a HART counts as finished only when
  parked and drained. `start_hart` will need to reset it.
* Verified by `tests/pipeline_drain_test.cpp` (execute, load, store and
  fetch faults, both stage orders).
