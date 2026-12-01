## ISA Project Notes — Part IV (Decode)

Continues from `check3/check_3_notes.md` (Part III: fetch, pipeline
instruction structure, branch predictor — all complete and verified).

Scope this checkpoint, per the rubric: read the 7-bit opcode and classify
every instruction into one of six types (R/I/S/B/U/J); extract rs1/rs2/rd/
funct3/funct7 and reassemble each type's immediate (sign-extended via Part
I's `sign_extend`); select the ALU's left/right operands (and `strval` for
stores) per type, reading the register file on the rising edge per the
two-phase discipline; map opcode+funct3(+funct7) to an `AluOp`; and handle
the encoding-specific setup for LUI/AUIPC/JAL/JALR.

## Rubric/writeup cross-check (done before any design work)

Compared `check4/rubric/rubric.html` against the writeup's "Part IV:
Decoding" section (Table 6 instruction types, Table 7 opcode map, the ALU
operation enum, "Decoding Operands," "Decoding ALU Operation"). No direct
rubric-vs-writeup contradictions found — every rubric criterion traces to
writeup text, field-for-field (including the scrambled B-type
`imm[12|10:5]`/`imm[4:1|11]` and J-type `imm[20|10:1|11|19:12]` bit layouts).
Several things worth flagging before design work starts, though:

* **Illegal-instruction handling scope.** The writeup's point 5 under
  "Instruction Types" describes a full mechanism: unsupported instructions
  park the HART, trackable/restartable via `hart_status`/`start_hart`
  system calls. That infrastructure doesn't exist yet (same gap already
  noted for fetch's out-of-bounds case in Part III) -- there's no HART
  "parked" state, no `hart_status`/`start_hart` syscalls built. Rubric B1
  only requires "unknown opcodes flagged as illegal," so the actual bar
  this checkpoint is almost certainly "detectable, not the full park
  mechanism" -- likely the same `fatal_error(...)` precedent used
  everywhere else so far, revisited once HART-parking actually exists.
* **The `-m`/`-a` extension-disable paths are now genuinely graded, not
  just parsed.** Rubric E2 explicitly docks for "the -m disable path not
  honored (M ops decode even when RV32M is off)." Part I's `Config::m`
  (and `Config::a` for RV32A) have existed since Part I but were never
  previously *enforced* anywhere -- decode is the first stage that
  actually needs to read that flag and treat M-extension (and likely
  A-extension) encodings as illegal when their switch is off. This needs
  a way for decode to know `-m`/`-a`'s state, the same "thread the
  primitive through, don't hand over the whole Config" pattern already
  used for `mmu`/`bp`/`bpD` on `Hart`.
* **Probable typo in the writeup itself** (not a rubric conflict, a
  self-inconsistency within the writeup): under "Instruction Type
  Support," item k lists "AMO (11_011; see ...)" -- but `11_011` is JAL's
  opcode (item e, immediately above it), and Table 7 (the actual opcode
  map, which matches the real RISC-V spec) correctly shows AMO at
  `01_011` (row `inst[6:5]=01`, column `inst[4:2]=011`). Table 7 is the
  one to trust; the prose list entry looks like a copy-paste slip from
  the JAL line above it.
* **RV32A/AMO is likely out of ALU-op scope for Part IV.** The writeup's
  own `enum AluOp` (Add/Sub/Mul/Div/DivU/Rem/RemU/LeftShift/RightShiftA/
  RightShiftL/Or/Xor/And) has no atomic-specific operation at all, and
  rubric Category B only asks for six types with no separate "AMO" type.
  AMO instructions are structurally closest to R-type (opcode, funct3,
  rd, rs1, rs2 all present, per the real spec), so they likely classify
  as R-type for Category B's purposes, but their actual atomic
  read-modify-write semantics don't map onto this ALU model and are
  almost certainly deferred to a later part (memory stage territory, not
  decode/execute). Worth deciding explicitly rather than guessing.
* **SYSTEM-opcode (ECALL and friends) detail is likely deferred too.**
  The writeup's "Supported Instructions" point 3 warns to carefully
  disambiguate ECALL from other SYSTEM-opcode instructions (CSR ops,
  etc.), but rubric Category F only names LUI/AUIPC/JAL/JALR as the
  special cases this checkpoint grades. Table 7 classifies SYSTEM as
  I-type -- likely all Part IV needs is that correct type classification,
  with ECALL/CSR-instruction-specific semantics left for later (matches
  "syscalls" being grouped with "Memory and writeback" -- Parts VI/VII --
  in the writeup's own Suggested Build Order from Part II's cross-check).
* **`disp` (the Part III `Instruction` struct field) is genuinely dual-role
  at decode time**, not just in name: for B/J types it holds the
  sign-extended PC-relative immediate; for S-type it holds the actual
  register *value* read from rs2 (the data to store), per rubric D1 ("the
  store value from rs2 in strval"). Decode needs to populate it
  differently depending on type, not treat it as always "the immediate."
* **`memop` population isn't named by any Part IV rubric category**, but
  Part III's `Instruction` struct already gives it real meaning (load vs.
  store vs. none, plus width), and decode is the only stage with the
  opcode/funct3 bits needed to set it (LOAD/STORE width is encoded in
  funct3). Worth deciding explicitly whether decode populates it now
  (even though ungraded by name) or whether that's left for whichever
  later part actually consumes it.

## Design Decisions

### Opcode -> type lookup — std::array<InstType, 128> indexed directly by the raw opcode
* `enum class InstType { R, I, S, B, U, J, Illegal };` -- matches the
  project's existing convention for categorical state (`CacheType`,
  `WritePolicy`, the writeup's own `AluOp`).
* Lookup table: `std::array<InstType, 128>`, pre-filled with
  `InstType::Illegal`, then only the ~10-11 real opcodes (LOAD, STORE,
  BRANCH, JALR, JAL, OP-IMM, OP, SYSTEM, AUIPC, LUI) explicitly set to
  their real types. Indexed directly by the raw 7-bit opcode value --
  no hashing, no presence check needed.
* Rationale: "no opcode resolves to more than one type" and "unknown
  opcodes flagged as illegal" both fall out of the data structure itself
  rather than needing separate logic to get right. Deliberately NOT a
  `std::unordered_map<uint8_t, InstType>` (the shape already used for
  `Csr::csr_table`) specifically because `operator[]` on a non-const map
  silently inserts a default-constructed value for a missing key instead
  of signaling absence -- a real footgun if the lookup ever used `[]`
  instead of `.find()`/`.at()`. The array has no equivalent failure mode:
  reading any of the 128 slots always returns a real, intentional value.

### Illegal-instruction handling — fatal_error(...), same precedent as elf.cpp/fetch.cpp
* An opcode that classifies as `InstType::Illegal` calls
  `fatal_error(...)`, consistent with every other "this shouldn't happen"
  case so far.
* Rationale: the writeup describes a full HART-park/`hart_status` restart
  mechanism for unsupported instructions, but that infrastructure doesn't
  exist yet (same gap as fetch's out-of-bounds case in Part III). No
  premature stub for a consumer that doesn't exist.

### fatal_error extracted into its own error.hpp/error.cpp
* Moved out of `config.hpp`/`config.cpp` into a dedicated, dependency-free
  pair. `config.hpp` includes `error.hpp` itself, so `config.cpp` and
  `main.cpp` (which already depend on `config.hpp` for unrelated reasons)
  need no changes. New files that only need error reporting --
  `decode.hpp` from the start -- include the smaller `error.hpp` directly.
* Rationale: `elf.cpp`/`fetch.hpp` previously included the entire
  `config.hpp` (the `Config` struct, every validator/modifier
  declaration, several STL headers) solely to get one function. Whether
  to retroactively swap those two over to `error.hpp` too is left as an
  optional cleanup, same category of decision as the deferred
  `config.cpp` unused-parameter warnings -- cosmetic, touches
  already-submitted files, no correctness implication either way.

### B-type and J-type immediate reconstruction — derived bit layouts
General technique for any scattered-bit-field immediate: for each piece,
identify (1) source -- where it lives in the instruction, (2) destination
-- where it lands in the logical immediate, (3) width: then mask it out at
the source position, shift it to the destination position, and OR all
pieces into one accumulator. Derived (not handed over) for both types:

**B-type** (13-bit logical immediate, bits 0-12; bit 0 always 0):
| Piece | Source (inst bits) | Destination (imm bits) | Width |
|---|---|---|---|
| `imm[12]` | 31 | 12 | 1 |
| `imm[10:5]` | 30:25 | 10:5 | 6 |
| `imm[4:1]` | 11:8 | 4:1 | 4 |
| `imm[11]` | 7 | 11 | 1 |

Sign-extend with `sign_extend(value, 12)`.

**J-type** (21-bit logical immediate, bits 0-20; bit 0 always 0 --
independently confirmed against the writeup's own prose, "sign-extended
21-bit immediate"):
| Piece | Source (inst bits) | Destination (imm bits) | Width |
|---|---|---|---|
| `imm[20]` | 31 | 20 | 1 |
| `imm[10:1]` | 30:21 | 10:1 | 10 |
| `imm[11]` | 20 | 11 | 1 |
| `imm[19:12]` | 19:12 | 19:12 | 8 (source == destination, no relocation) |

Sign-extend with `sign_extend(value, 20)`.

I-type's immediate is one contiguous, already-ordered 12-bit field (no
reordering needed). S-type has two pieces (`imm[11:5]`, `imm[4:0]`), also
already in the same relative order as the final immediate -- just two
chunks to place, not a reordering problem. U-type needs no sign_extend at
all: its 20-bit immediate already sits in the upper bits where it belongs,
so it's a plain mask (`inst & 0xFFFFF000`).

### SLLI/SRLI/SRAI shamt — masked to 5 bits, not the full sign-extended immediate
* For these three instructions specifically, the right ALU operand is the
  5-bit `shamt` field (instruction bits 24:20, masked to `0x1F`), used
  directly with no sign-extension -- not the usual full
  sign-extended-12-bit-immediate path every other I-type instruction uses.
* Rationale: bits 31:25 of these three instructions' encoding aren't
  immediate data at all -- they're a funct7-like disambiguator (bit 30
  distinguishes SRAI from SRLI, same trick as R-type SUB/SRA). Treating
  the whole 12-bit field as a normal immediate would fold that
  disambiguator bit into the shift count, producing a shift amount
  outside 0-31 -- the same "shift exponent too large" UB class already
  hit and fixed multiple times earlier in this project (`Machine::write`,
  `read_bytes`'s `e_padding` case), just from a mis-extracted field this
  time instead of a mis-sized loop bound.

### ALU-op decode runs before operand selection; operand selection consults the result
* `decode()`'s internal order: classify opcode -> extract raw fields ->
  **determine AluOp** -> select operands (consulting the just-determined
  AluOp to decide, for I-type, whether `.right` is the masked shamt or
  the full sign-extended immediate) -> handle LUI/AUIPC/JAL/JALR special
  cases.
* Rationale: the funct3/bit-30 inspection needed to detect "this is
  SLLI/SRLI/SRAI" is the exact same inspection ALU-op decode (Category E)
  already has to do to pick between `LeftShift`/`RightShiftL`/
  `RightShiftA`. Computing `AluOp` first means operand selection (Category
  C/D) never re-examines those bits itself -- it just checks the already-
  computed `AluOp` value, so the underlying bit inspection exists exactly
  once in the whole function. This reorders decode's internal execution
  relative to the rubric's B/C/D/E listing order, but nothing requires the
  code's internal sequence to match that listing -- the rubric describes
  what must be correct per category, not a mandated execution order.

### Category D scope — R/I/S/B only; U/J deferred to Category F
* Rubric D1 only names R, I, S, B explicitly. U-type (LUI/AUIPC) and
  J-type (JAL/JALR) show up instead under Category F's special cases,
  which makes sense given how differently they behave (LUI/AUIPC don't
  read any register at all; JAL/JALR's operand story is bound up with
  the PC-relative vs. rs1-relative distinction F covers).
* ~~"Reads on the rising edge" (D1/D2) is satisfied by construction right
  now~~ -- **SUPERSEDED** by the TA's guidance: build the two-phase clock
  this checkpoint. See "Two-phase clock and double-buffered latches"
  below.

### Per-type operand table (R/I/S/B) — switch on the already-computed InstType
| Type | left | right | disp (`strval`) | rd |
|---|---|---|---|---|
| R | `reg[rs1]` | `reg[rs2]` | -- | captured |
| I | `reg[rs1]` | sign-extended imm (or masked shamt, per the SLLI/SRLI/SRAI decision) | -- | captured |
| S | `reg[rs1]` | sign-extended imm | `reg[rs2]` (the value to store) | 0 |
| B | `reg[rs1]` | `reg[rs2]` | sign-extended imm (the branch displacement) | 0 |
* B-type's `disp` isn't spelled out directly by rubric D1 (which only
  explicitly covers S-type's `strval` usage) -- it follows from Table 5's
  general description of `disp` as "the displacement for BRANCH/JUMP
  instructions." Same struct field, genuinely different *kind* of value
  per type: an immediate for B, an actual register value for S.
* Structure: a `switch` on `InstType` (one case per R/I/S/B), the natural
  fit for dispatching on a small, fixed enum.

### ALU-op lookup — dispatch on opcode first, then a small per-category funct3 table
* Outer `switch`/dispatch on opcode selects the relevant narrow context
  (OP-IMM vs OP vs BRANCH, etc.), then a small `std::array<AluOp, 8>`
  indexed by `funct3` within that category. The handful of funct3 slots
  that collide across multiple real instructions (e.g. ADD/SUB/MUL at
  OP's funct3=000, SRL/SRA/DIVU at funct3=101) get an explicit `funct7`
  check layered on just those specific slots, not the whole table.
* Rationale: opcode+funct3+funct7 is a sparse, hierarchical key space
  (funct7 isn't even a real field for non-R-type instructions -- those
  bits are immediate data instead, per Category C), not a dense flat one
  like Category B's opcode lookup. A single combined-key map would work
  across most of a 17-bit space that's largely meaningless, add a
  pack/unpack indirection layer, and reintroduce the `operator[]`
  auto-insert footgun from the Category B discussion. Scoping small
  arrays per opcode category keeps the same safe-default-array
  philosophy as `classify_opcode`, just applied at the right granularity.

### -m/-a access — direct parameters to decode(), not threaded into Hart
* `-m`/`-a` are stateless, machine-wide config flags with no evolving
  data behind them -- unlike `mmu`/`bp`/`bpD`, which configure genuinely
  stateful per-HART objects (`Csr`'s `satp` register, `BranchPredictor`'s
  table). Every HART sees the same `-m`/`-a` values for the whole run, so
  there's nothing to own per-HART.
* `decode()` takes them as plain parameters (e.g.
  `decode(fetched, hart, m_enabled, a_enabled)`) rather than becoming new
  `Hart` members with new accessors -- avoids bloating `Hart` with
  identical, non-evolving state duplicated across every HART instance
  for no structural reason.
* An M-extension (or A-extension) encoding detected while its switch is
  off is treated as illegal -- same `fatal_error` path as any other
  `InstType::Illegal` case, not a new error category.

### Category F — LUI/AUIPC/JAL/JALR operand setup
* **AUIPC's PC trap (rubric F2's named common mistake), derived not
  handed over**: by the time `decode()` runs, `fetch()` has already
  advanced `Hart`'s PC by 4 for this instruction (Part III's fetch
  design). So `hart.get_pc()` inside decode returns the *next*
  instruction's address, not AUIPC's own. Since fetch always advances by
  exactly 4 and nothing else touches PC in between, the fix needs no new
  storage anywhere: `hart.get_pc() - 4` recovers AUIPC's own address
  directly from the current PC.
* **LUI**: `left = 0`, `right` = U-type immediate (masked, no
  sign-extend), `aluop = Add`, `rd` captured normally.
* **AUIPC**: same as LUI, except `left = hart.get_pc() - 4`.
* **JALR**: needs no special decode-time handling at all -- the writeup
  says it's "correctly treated as I-type (rs1 + immediate), not J-type,"
  so it just follows Category D's ordinary I-type rule: `left =
  reg[rs1]`, `right` = sign-extended immediate, `aluop = Add`, `rd`
  captured. The only real "special case" is making sure JALR doesn't get
  swept into J-type's classification/handling by mistake -- the operand
  logic itself is already covered by the existing I-type path.
* **JAL**: `disp` = sign-extended J-type immediate (same mechanism as
  B-type's displacement), `rd` captured normally. The writeup says "the
  ALU will not perform any actions" for JAL, so `left`/`right`/`aluop`
  don't need meaningful values here.

### OPEN (deferred to Part V/VI/VII, not blocking Part IV): JAL's link value and PC redirect
* JAL's actual link value (return address = PC+4) and the redirect
  itself (moving PC to the jump target) aren't decode's job -- per the
  writeup, that happens in writeback, the same stage that handles
  B-type's conditional PC update.
* Open question for later: writeback will need "this instruction's own
  PC" the same way decode just needed it for AUIPC -- but by writeback
  time, PC will have moved on many more times than a single, fixed `-4`
  can undo. Whatever mechanism solves this (carrying the original PC
  forward through the struct some other way, recomputing it from
  something else, etc.) is a Part V/VI/VII design question, not
  something Part IV's decode needs to resolve. Flagged here so it isn't
  forgotten once those parts start.

## Build Order (Part IV)

1. **`error.hpp`/`error.cpp`** -- extract `fatal_error` out of
   `config.hpp`/`config.cpp` first. Small, isolated, and `decode.hpp` can
   then depend on the smaller header from day one instead of ever
   touching `config.hpp`.
2. **`classify_opcode()`** (in `decode.hpp`/`decode.cpp`) -- the
   `InstType` enum and the 128-entry opcode lookup. Fully standalone and
   testable against known opcodes before anything else in decode depends
   on it.
3. **Field extraction + immediate reconstruction** -- `rs1`/`rs2`/`rd`/
   `funct3`/`funct7`, and the per-type immediate reassembly (the derived
   B-type/J-type bit tables above, plus I/S/U's simpler cases). Testable
   against hand-encoded instruction words with known expected immediates.
4. **ALU-op lookup** -- the per-opcode-category `funct3` tables, with the
   `funct7` disambiguation layered on the colliding slots (ADD/SUB,
   SRL/SRA, M-extension overlaps), plus the `-m`/`-a` illegal-when-off
   check.
5. **Operand selection** -- the `switch` on `InstType` populating
   `left`/`right`/`disp`/`rd` per the R/I/S/B table above, consuming the
   already-computed `AluOp` for the SLLI/SRLI/SRAI shamt decision.
6. **LUI/AUIPC/JAL/JALR special cases** -- last, since they're the most
   intricate (the AUIPC PC correction especially) and benefit from
   everything else already being solid.
7. **`decode()` itself** -- the orchestrating function tying 2-6
   together, mirroring `fetch(Hart&)`'s shape from Part III.

Open question, same shape as Part III's: whether `main.cpp` needs any
change this checkpoint. There's still no execute/writeback to consume
decode's output in a real loop, so leaning toward no -- `decode()` gets
verified via a standalone test harness instead, same as `fetch()` was.

Habit (same as Parts I-III): exercise each piece standalone before
building the next one on top of it, especially the B-type/J-type
immediate reconstruction and the AUIPC PC correction -- both are exactly
the kind of thing that looks right by inspection but is worth checking
against a hand-traced example first.

### AMO (RV32A) — classifies as InstType::R; full atomic semantics deferred, not Part IV's job
**Partly superseded** -- the opcode correction and R-type classification
below still hold, but AMO's `AluOp` and operand layout changed. See "Full
RV32I/M/A coverage" below.
* Corrected a typo in the writeup itself: the prose "Instruction Type
  Support" list gives AMO's opcode as `11_011`, but that's JAL's opcode
  (listed immediately above it). Table 7 (the actual structured opcode
  map, matching the real RISC-V spec) correctly shows AMO at row `01`,
  column `011` -- full 7-bit opcode `0101111` (`0x2F`, decimal 47).
  Table 7 is the one to trust.
* `classify_opcode()` maps `0x2F` to `InstType::R` -- the closest
  structural fit among the six types (AMO's encoding has `rd`/`rs1`/
  `rs2` and a "funct7-like" upper field, same shape as R-type, just
  encoding `funct5`+`aq`+`rl` instead of a plain funct7). That satisfies
  Category B's "every opcode maps to exactly one type" requirement.
* Full atomic read-modify-write semantics are NOT implemented this
  checkpoint and don't need to be: the writeup's own `AluOp` enum has no
  atomic operation at all, and explicitly says "do not add any other
  operations to the ALU." None of Part IV's six rubric categories
  mention AMO/RV32A. Atomics are fundamentally a memory-stage concern
  (locked read-modify-write to an address), not an ALU one -- almost
  certainly deferred to whichever later part builds that machinery.
* OPEN (deferred, not blocking Part IV): `-a` should, in principle, make
  AMO instructions illegal when off, the same way `-m` gates M-extension
  instructions -- but there's no ALU-op branch for AMO to attach that
  check to yet (no atomic entries exist in any lookup table). Flagged
  for whenever the project reaches real atomic-memory-operation support.

### ~~RESOLVED (TA-confirmed): SLT/SLTU/SLTI/SLTIU/MULH/MULHSU/MULHU are explicitly NOT implemented~~
**SUPERSEDED** -- see "Full RV32I/M/A coverage" below. The writeup's
Introduction lists these as required, and the writeup itself says how
SLT* maps onto the existing ALU ops. The HART-parking mechanism this
section led to still stands; it's used for genuinely illegal encodings.
* Asked the TA directly about the `AluOp` enum's missing slots for these
  7 operations (no set-less-than, no high-multiply variants). TA's exact
  answer: *"You do not need to implement those 7 ... operations. You
  should park the hart and give the reason of 'illegal instruction'
  rather than stopping the program."*
* This settles both the earlier open scope question AND reveals that
  the illegal-instruction *mechanism* needs to change project-wide, not
  just for these 7: `fatal_error` (program-exit) is wrong for illegal
  instructions in general -- it needs to be HART-parking instead, per
  the writeup's own original description under "Illegal Instructions"
  (Category B's cross-check, Part IV) and now directly TA-confirmed.
* `-m`'s MUL/DIV/etc. decoding and enforcement (the earlier bug where
  disabling `-m` silently reinterpreted M ops as colliding base ops
  instead of rejecting them) is unaffected by this -- already fixed and
  verified separately. This note is specifically about the 7 operations
  that are never implemented at all, regardless of `-m`.

### HART-parking mechanism (replaces fatal_error for illegal instructions)
* Verified against the writeup's actual `hart_status` return-value table
  (Table 10) before designing anything, rather than from memory:
  `0`=running, `1`=stop_hart syscall, `2`=AMO/STORE page fault,
  `3`=LOAD page fault, `4`=FETCH page fault, `5`=illegal instruction,
  `6`=access fault (`-1`=HART doesn't exist, a `hart_status`-query-time
  case, not a park reason).
* `Hart` gets a new `enum class ParkReason` matching those six codes
  exactly (type-safe, same convention as `InstType`/`AluOp`, not raw
  ints) -- building this to already match `hart_status`'s numbering now
  means that syscall (whenever `SYSTEM`/`ECALL` decode exists) can
  report it directly later, no translation layer needed.
* `Hart` gets a `parked` flag + the stored `ParkReason`, a
  `Hart::park(ParkReason reason)` method to set both, and a
  `Hart::is_parked()` getter (unused today, but costs nothing to add
  now and `hart_status` will need exactly this later).
* `decode()`'s signature needs a `Hart&` parameter added -- it doesn't
  have one yet, which is why it couldn't call `park()` at all before
  this. The `classify_opcode`-driven `InstType::Illegal` check swaps its
  `fatal_error(...)` call for `hart.park(ParkReason::IllegalInstruction)`
  followed by an early return (same shape as before, just a real return
  instead of an unreachable one after `fatal_error`).
* `aluop_decode()`'s return type changes from `AluOp` to
  `std::optional<AluOp>` -- `std::nullopt` for the 7 unsupported
  encodings (replacing their `Sub`/`Mul` placeholders), a real value
  otherwise. `decode()` checks the result and calls
  `hart.park(ParkReason::IllegalInstruction)` itself if it's
  `std::nullopt`.
* Rationale for `optional<AluOp>` over having `aluop_decode()` take a
  `Hart&` and park itself: keeps `aluop_decode()` pure (compute-or-fail,
  no side effects, same character as `classify_opcode()`) and keeps
  `decode()` as the single authority for when a HART actually gets
  parked -- consistent with how `decode()` already owns the
  `classify_opcode`-driven illegal check. Also avoids any question of
  whether adding a sentinel value to the `AluOp` enum itself would count
  as "adding an operation" under the writeup's explicit restriction,
  since this approach never touches `AluOp`'s definition at all.
* Related, not yet decided: `fetch()`'s out-of-bounds case (Part III)
  uses the same writeup language ("if the fetch cycle faults, it will
  park the HART") and currently also calls `fatal_error`. Worth
  revisiting with the same mechanism once the `Hart`-side pieces above
  exist, but that's a Part III file change, not required for Part IV's
  own grading -- a deliberate, separate decision, not an oversight.

### Two-phase clock and double-buffered latches (TA-directed, built this checkpoint)
* **Why now:** the TA's answer to "does D1's rising-edge read need a real
  clock this checkpoint?": *"Yes, since he specifically put it in the
  rubric and bolded rising edge, I would strongly recommend that you do
  it for this Checkpoint... it will be easier on you if you complete each
  section with that in mind."* This overturns the earlier "satisfied by
  construction" reading of D1.
* **What the writeup prescribes** (verified against the text, not from
  memory -- "Pipeline Stages," "Two-Phase Clock and Intermediate
  Registers," "Clocking on Register File," "Wrong Turns to Avoid"):
  * Every stage has `rising_edge` and `falling_edge` functions. All rising
    edges run to completion, then all falling edges.
  * Each stage boundary is double-buffered: a **current** latch (read on
    the rising edge) and a **next** buffer (written on the rising edge).
    The falling edge copies next -> current, and that copy is the only
    moment visible pipeline state changes.
  * The register file needs no structural change: "decode reads on rising,
    writeback writes on falling" is satisfied by *where the calls live*.
    `read_register` is called only from decode's rising edge; writeback's
    `write_register` (later) only from its falling edge.

**Decision 1 -- latches live in a small per-HART pipeline object, not on `Hart`.**
* Each HART has its own pipeline, so latches are per-HART state. A
  dedicated object holds the latches and the stage edge functions, rather
  than adding more members to `Hart`.
* Rationale: keeps `Hart` from becoming a catch-all (it already owns CSRs,
  PC, register file, predictor, park state), and gives the later
  per-stage threads and `std::barrier` a natural place to attach.

**Decision 2 -- each latch is a wrapper of `Instruction` + the instruction's own PC.**
* `Instruction` (Table 5) stays exactly as specified; the latch type wraps
  it together with a `pc` field.
* Rationale: AUIPC's `hart.get_pc() - 4` only works while nothing changes
  the PC between fetch and decode. That holds for a plain fetch -> decode
  flow, but breaks under branch redirects and stalls. Writeback will also
  need each instruction's own PC (JAL's link value, branch targets) --
  the earlier "OPEN: JAL's link value and PC redirect" note. The
  writeup's "Design the Hard-to-Change Things First" says the pipeline
  register should have "every field you will ever need... even if unused
  until a later part." Wrapping (vs. adding a field to `Instruction`)
  avoids any question of deviating from Table 5's specified layout.
* Follow-on: once the latch carries the PC, AUIPC should take its own PC
  from the latch, not from `hart.get_pc() - 4`.

**Decision 3 -- single-threaded clock loop now; threads + barrier later.**
* One tick = call every stage's rising edge, then every stage's falling
  edge, on one thread.
* Rationale: the rubric grades *reading on the rising edge*, not
  threading, and the barrier only becomes meaningful once there are more
  stages to synchronize. Stage functions are written so threading later
  needs no changes to them: rising edges write only next buffers, falling
  edges only latch.

**Per-stage edge responsibilities**
| Stage | Rising edge | Falling edge |
|---|---|---|
| Fetch | Read PC and memory; write the instruction (and its PC) into IF/ID.next; compute next PC without committing it | IF/ID.next -> IF/ID.current; commit PC |
| Decode | Read IF/ID.current; read the register file; write the decoded result into ID/EX.next | ID/EX.next -> ID/EX.current |
* The existing `fetch()`/`decode()` stay as the compute cores, called from
  the rising-edge wrappers, so existing tests stay valid.

**Pitfalls to design around**
* **Startup bubble:** a default-constructed latch has `inst = 0`, which
  classifies as `Illegal` -- decode would park the HART on cycle 1. Seed
  latches with the writeup's NOP bubble, `ADDI x0, x0, 0` (`0x00000013`),
  which decodes cleanly with no side effects (the same bubble later
  injected for stalls).
* **Parked HARTs:** each rising edge does nothing if the HART is parked.
* **Fetch's PC:** `fetch()` currently calls `set_pc` immediately, mid-rising
  edge -- the "write straight into current state" pattern the writeup
  warns about. The PC commit moves to fetch's falling edge.
* **Correctness check:** calling the rising edges in either order (fetch
  then decode, or decode then fetch) must give identical results. If
  order matters, something is reading a next buffer or writing a current
  latch.

### Full RV32I/M/A coverage — every instruction in the Introduction decodes, using only the 13 given AluOps
* **Why the change:** the writeup's Introduction requires all of RV32I,
  RV32M, and RV32A ("Zaamo: amoswap, amoadd, amoand, amoor, amoxor,
  amomax[u], amomin[u]" and "Zalrsc: LR and SC"). That overrides the
  earlier "never implement these 7" answer. The writeup also says "do not
  add any other operations to the ALU," so each instruction maps onto an
  existing `AluOp`, and a later stage reads funct3/funct5 from `inst` to
  finish the job. Branches already work this way (six branches, one `Sub`,
  funct3 picks the flag condition).
* **SLT/SLTU/SLTI/SLTIU -> `Sub`.** Stated outright under "Computing the
  NZCV Flags": "BRANCH and the set-on-less-than instructions all use the
  Sub op." Execute turns flags into 0/1 (SLT: `N != V`; SLTU: `C == 0`).
  SLTIU's immediate is still sign-extended like any I-type immediate.
* **MULH/MULHSU/MULHU -> `Mul`.** Not stated directly by the writeup (my
  inference, consistent with its pattern): `Mul` means "multiply," and
  execute uses funct3 to choose which half of the 64-bit product to keep
  (MUL = low 32 bits, the other three = high 32 bits) and each operand's
  signedness. Signedness only affects the high half, which is why there's
  one MUL but three high-multiply variants.
* **Every AMO, LR, and SC -> `Add`, for the address.** The read-modify-write
  can't happen in the ALU: execute runs before memory, so the memory value
  doesn't exist yet. The writeup puts the whole operation in the memory
  stage ("The memory stage is only used for AMO, LOAD, and STORE";
  hold the lock "across the entire load-modify-store"). The memory stage
  reads funct5 from `inst` to choose swap/add/min/max/etc.
  * Operand layout (store-shaped, not plain R-type): `left = reg[rs1]`
    (the address; AMOs have no offset), `right = 0`, `strval = reg[rs2]`,
    `rd` captured (receives the old memory value). Selected by the AMO
    opcode, not by funct3 -- an earlier version keyed on `a && funct3 ==
    010`, which also caught SLT and MULHSU whenever `-a` was on (the
    default).
  * Validation keys on **funct5** (`funct7 >> 2`), ignoring the aq/rl
    bits. Only the 11 listed instructions are accepted; any other funct5
    parks as illegal ("You do not need to implement any other atomic
    instructions"). `-a off` or funct3 != 010 also parks.

### SFENCE.VMA — accepted as valid this checkpoint (TA-confirmed, writeup-supported)
* Writeup: "You will need to implement the sfence.vma privileged
  instruction... It takes four different forms depending on the operands"
  and "If the TLB is disabled, sfence.vma silently returns without doing
  anything. It does NOT cause an illegal instruction."
* Encoding: SYSTEM opcode (`1110011`), funct3 `000`, rd `0`, bits 31:25
  `0001001`, rs1 = virtual address, rs2 = ASID. It shares opcode and funct3
  with ECALL, which is why the writeup warns to check "all of the other
  fields" before identifying a SYSTEM instruction.
* **Recognition:** SYSTEM classifies as I-type, but SFENCE.VMA is R-shaped.
  `field_extraction` extracts SYSTEM instructions R-style (rs2 and funct7
  from the raw bits, no immediate). The check is keyed on the SYSTEM opcode;
  an earlier version keyed only on bits 31:25 and misread every
  ADDI/LW/JALR immediate in 288..319 as SFENCE.VMA.
* **Validation:** `aluop_decode` accepts only the exact pattern (funct3 =
  000, rd = 0, bits 31:25 = `0001001`). Every other SYSTEM encoding parks.
* **`AluOp` = `Add`** as a placeholder (the flush is a memory-system
  operation; the ALU does nothing, same situation as JAL).
* **Operands:** `left = reg[rs1]`, `strval = reg[rs2]`. Decode's rising edge
  is the only place the register file is read, so the ASID value must be
  captured here even though it's used later.
* Decodes as valid regardless of `-tlb`/`-mmu`; the "silently does nothing
  when the TLB is disabled" behavior belongs to whichever stage performs
  the flush.
* **OPEN (later part):** the four forms depend on whether rs1/rs2 are
  **x0**, not on the register values (`rs1 = x5` holding 0 means "address
  0"; `rs1 = x0` means "all addresses"). The flushing stage must re-derive
  the register indices from `inst`. Which stage performs the flush (memory,
  near the TLB, or writeback) is undecided.
* ~~**OPEN (waiting on TA):**~~ **RESOLVED** -- see "ECALL, EBREAK, and
  Zicsr" below. Original question: whether ECALL (and EBREAK / the Zicsr
  instructions) must decode as valid this checkpoint. Until then they park.
  ECALL is the program's only way to make system calls, so any real
  program parks at its first ECALL until it's accepted.

### ECALL, EBREAK, and Zicsr — every SYSTEM instruction the project needs now decodes
* **TA's answer:** "ECALL, yes. The project specifies in the Traps section
  that your machine should handle Ecall, and shows how in Table 8: System
  Calls. Since this is in the Checkpoint 7 Writeback section, you don't
  have to implement it yet, but ECALL should be a supported instruction.
  EBREAK - no. Zicsr instructions - yes, the project says the 6 needed
  instructions up at the top of section 1." A follow-up from another
  student: EBREAK may be treated as a NOP.
* **One extraction path for all of SYSTEM.** Every SYSTEM instruction uses
  the I-type bit layout; only the meaning of bits 31:20 differs (CSR number,
  ECALL/EBREAK's 0/1, or SFENCE.VMA's `0001001` + rs2). `field_extraction`
  extracts SYSTEM once: `immediate` = bits 31:20 **unsigned** (via
  `sign_bit_index = 31`, the same no-op U-type uses), plus `rs2`/`funct7` from
  the raw bits for SFENCE.VMA. All per-instruction validation stays in
  `aluop_decode`. (An earlier attempt split SYSTEM by funct3 inside
  `field_extraction` and became unmanageable.)
* **ECALL:** accepted only as the exact word `0x00000073` (funct3, rd, rs1,
  and bits 31:20 all zero -- the writeup's "ensure that for ECALL, all of
  the other fields are as presented"). `AluOp` = `Add` placeholder, no
  operands. `inst` is kept as ECALL so writeback recognizes it; per the
  writeup, writeback reads a7 and a0-a6 itself ("the writeback stage will
  execute the system call... on the rising edge").
* **EBREAK -> NOP substitution.** `decode()`'s first step replaces
  `0x00100073` with the NOP word `0x00000013`, before `classify_opcode` and
  `field_extraction`, so the NOP decodes through the normal ADDI path and
  every field is right (an earlier version substituted after extraction
  and left EBREAK's immediate of 1 in `right`). The latch `pc` is kept.
  Substitution is used **only** for EBREAK: ECALL, the CSR instructions, and
  SFENCE.VMA keep their real `inst` because a later stage must act on them.
* **Zicsr (CSRRW/CSRRS/CSRRC, CSRRWI/CSRRSI/CSRRCI):**
  * Accepted for funct3 001/010/011/101/110/111. funct3 000 is accepted
    only for the exact SFENCE.VMA and ECALL patterns; funct3 100 always
    parks.
  * **Decision: `Add` placeholder for all six.** `left` = the source value,
    `right = 0`. A later stage reads funct3 from `inst` and does the CSR
    read-modify-write. With `right = 0`, `Add` yields the source value,
    which is exactly CSRRW's new CSR value. Considered and rejected: having
    decode read the CSR and map CSRRS/CSRRC to `Or`/`And` (puts CSR reads
    in decode, needs an inverted source for CSRRC, and raises a timing
    question for `cycle`/`time`).
  * Source value: `reg[rs1]` for the register forms; for the immediate
    forms, the rs1 field itself as a 5-bit zero-extended value (no register
    read).
  * The CSR number (bits 31:20) is **not** sign-extended -- real CSR
    numbers have bit 11 set (`cycle` = `0xC00`, `mhartid` = `0xF14`), and
    sign extension would turn `0xC00` into `0xFFFFFC00`, which `Csr::read`
    can't find. It's recovered from `inst` by the later stage.
  * `disp` is filled from `reg[rs2]` only for SFENCE.VMA; for CSR
    instructions those bits are the low 5 bits of the CSR number, not a
    register.
* **Decision: illegal CSR accesses are detected later, not in decode.**
  Writing a read-only CSR must park the HART ("Writing to a read-only CSR
  will trigger an illegal instruction and park the HART"), and the RISC-V
  spec treats access to a nonexistent CSR as illegal. That check belongs to
  the stage that performs the CSR access. Subtlety for that stage:
  CSRRS/CSRRC with rs1 = x0 (or a zero immediate) don't write at all, so
  `csrrs x5, cycle, x0` is a legal read while `csrrw x5, cycle, x5` is
  illegal.
