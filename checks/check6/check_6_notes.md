## ISA Project Notes — Part VI (Memory)

Continues from `check5/check_5_notes.md` (Part V: execute, forwarding, load-use
stall, branch prediction, precise parking; complete and submitted). Part V
built a placeholder memory stage: loads/stores straight to RAM, always one tick.

Scope this checkpoint, per the rubric (`check6/rubric.html`, 20 pts): build (A,
0.5), load/store with sub-word extension (B, 3.0), cache hierarchy and lookup
(C, 3.0), associativity and eviction (D, 2.5), write policies (E, 2.0), MESI
coherency (F, 3.5), SV32 MMU and TLB (G, 3.5), structural stalls and multi-cycle
memory (H, 2.0).

All design decisions below were made by the user on 2026-11-06, after discussing
the options. Nothing is implemented yet; `B1` gives the build order.

## Rubric/writeup cross-check (done before any design work)

* **Switch names.** Rubric uses `-cbs` and `-cw`; the writeup and `config.cpp`
  use `-cB1/2/3` and `-cW1/2/3`. Writeup wins; same meaning.
* **Block size is an exponent.** `-cB1 4` means 2^4 = 16 B. `Config`'s comment
  says "block sizes in bytes" but the stored value is the exponent.
* **Is coherency required?** Writeup Part I: "cache coherency is not a
  requirement since the level 3 cache may be shared." But the Cache section,
  `-cC` (default `snoop`), the dormant-HART text and rubric F (3.5 pts, including
  `-cC dir`) all require it. Treat as required.
* **TLB eviction.** Writeup Part I: "You will use the ... (LRU) eviction policy
  for the TLB", but `-tlbE` offers fifo/lfu/lru, default lru. Honor `-tlbE`.
* **AMO/LR/SC are not in the rubric** (B says "LOAD and STORE only"), but the
  writeup's Part VI requires them and they're on the instructor's required list
  (`check_5_notes.md`). In scope, even though ungraded by name.
* **Non-memory pass-through vs. CSR work.** Rubric B1 says non-memory
  instructions pass through untouched. See decision P1.
* **`-cL 0` must bypass**, not route through an always-missing cache (rubric C2).
* **Access fault vs. page fault.** Writeup: out-of-bounds physical address =
  access fault (status 6); the three page faults (status 2/3/4) come only from
  the MMU.
* **Locks and threads.** Rubric F and H mention a serialized bus and "contended
  lock"; the writeup requires threaded stages overall ("if you do not multithread
  the pipeline stages, you will not earn full credit"), but no part's rubric seen
  so far grades threading. Current machine is single-threaded. Settled by T1.
* **`BUILD.md`.** The writeup says to document lock ordering in `BUILD.md`; this
  project's equivalent is `README.N.md`.
* **Not specified anywhere:** cache/RAM latency values, write-miss policy
  (rubric E2 only asks for consistency), LFU tie-breaking, misaligned accesses,
  A/D bit handling, inclusion between levels.

## Carry-overs from Part V that Part VI has to change

* **Bounds faults use the wrong reason (correction).** `memory.cpp` parks with
  `Load`/`AmoStore` for an out-of-range address. That was advice given during
  Part V and it's wrong per the writeup: those are status codes for *page*
  faults. Out-of-range physical addresses must park with `Access`.
  `tests/memory_stage_test.cpp` and `tests/pipeline_drain_test.cpp` encode the
  old reasons and need updating with the code.
* **Zicsr doesn't execute yet.** CSR instructions decode with an `Add`
  placeholder but never touch a CSR. Software turns the MMU on with `csrw satp`,
  so rubric G can't work end to end without it.
* **SFENCE.VMA, AMO/LR/SC:** decode only so far.
* **`Machine::read/write` take `uint32_t`.** SV32 physical addresses are 34 bits,
  so the bounds check has to happen in `uint64_t` before narrowing.
* **`std::vector<Hart>` grows with `push_back`,** so pointers to a `Hart` (for
  example from a snoop bus) would dangle. Matters for decision M1.

## Decisions

### Batch 1: foundations (all DECIDED 2026-11-06)

* **T1 — Threading: DECIDED, single-threaded for Part VI.** Per the user,
  threading isn't due until the final submission after Part VII. Use real
  `std::mutex` objects for the bus, L3 and RAM anyway, so threads drop in later
  and the serialization point is visible in the code (rubric F).
* **M1 — Ownership: DECIDED.** One memory-system object owned by `Machine`
  holding RAM, shared L3, the bus/directory, and each HART's L1/L2/TLB indexed by
  HART id. Avoids pointers into `std::vector<Hart>` and gives snooping one place
  to reach every cache.
* **M2 — Seam: DECIDED.** One call for fetch, load, store and AMO: takes a virtual
  address and access type, returns data, latency in cycles and a fault reason.
  Layers MMU → cache hierarchy → RAM, each in its own file.
* **M3 — Real data in caches: DECIDED, yes.** RAM can be stale behind a dirty
  line, which is what makes write-back and MESI real.
* **M4 — Timing: DECIDED.** Do the access once, immediately, then hold the stage
  for `latency - 1` more ticks. Data is known on the first tick, but nothing
  advances until the countdown ends.
* **M5 — Latency values: DECIDED.** Named constants in one place, starting at
  L1 1, L2 4, L3 12, RAM 50.
* **P1 — Zicsr: DECIDED, memory stage.** Read on rising, write on falling, in its
  own function (rubric B1's pass-through wording). Supersedes the Part V remark
  suggesting execute: older instructions can still fault in MEM while a CSR is in
  EX, and the existing "not ready in EX/MEM" and load-use logic already assumes
  the value appears in MEM/WB.

### Batch 2: stalls (all DECIDED 2026-11-06)

* **S1 — Memory hold and priority: DECIDED.** While memory is waiting, IF, ID and EX
  hold and a bubble goes to MEM/WB each tick (rubric H1). Falling-edge
  priority: redirect, then memory hold, then load-use stall, then advance. A
  redirect found on the first held tick is applied right away, because the branch
  is already finished and its result sits in `ex_mem_next`.
* **S2 — Protecting forwarded operands during a hold: DECIDED.** Hazard: with
  `P; L; Y`, where `L` misses and `Y` reads `P`'s register, `Y` forwards from
  MEM/WB on the first held tick, but `P` then leaves the pipeline. If execute
  recomputes on the next held tick it gets the stale operand decode read.
  Memory publishes a registered "busy" flag (written on falling,
  read on rising); execute's rising edge skips recomputing while it's set and
  keeps `ex_mem_next`. `branch_resolved_tick` still resets at the top, so the
  predictor updates once. Memory works from its own saved latch during the hold.
* **S3 — Fetch misses: DECIDED.** A fetch countdown like memory's.
  While waiting, the PC holds and IF/ID gets bubbles. A redirect cancels the wait.
  Also, don't re-access memory for an instruction fetch already holds: today a
  stall re-fetches every tick, which would double-count LRU/LFU bookkeeping.
* **S4 — Fetch and memory in the same tick: DECIDED.** L1 and the TLB are unified, so
  both stages can touch them in one rising phase, which makes LRU state depend on
  stage order. Treat them as single-ported. Fetch reads
  `ex_mem_current` on rising, and if memory has an operation this tick, fetch
  waits a tick (bubble into IF/ID, PC holds). Deterministic, at the cost of one
  tick per load/store. This is a true structural stall, so it shouldn't count as
  over-stalling.
* **S5 — Parking drain: DECIDED.** `drain_ticks_left` = 2 assumed memory takes one
  tick. A HART is finished only when parked, its countdown is 0,
  and memory isn't busy.

### Batch 3: caches (all DECIDED 2026-11-06)

`Config` already parses everything needed (`c1/2/3`, `cS*`, `cB*`, `cW*`, `cE*`).

* **C1 — Geometry and validation: DECIDED.** One `Cache` class, instantiated per
  level. Block = 2^cB bytes; ways = 1 (dm), 2^k (sa), or size/block (fa); sets =
  size / (block × ways). Index = block number % sets, tag = block
  number / sets, which works for any set count. At startup, `fatal_error` on a
  level in use whose size isn't a multiple of block × ways. Defaults check out:
  L1 64 sets × 1 way, L2 8 × 8, L3 1 × 64.
* **C2 — Mixed block sizes: DECIDED.** Defaults are 16/32/64 B, but `-cB` allows any
  order. Levels talk through a byte-range read/write, so a level
  never assumes its block size relates to the next level's.
* **C3 — Inclusion: DECIDED.** Rubric C1 requires a lower-level hit to fill the higher
  levels. Non-inclusive, so evicting from L2 doesn't touch L1. On
  a miss, get the data first, then pick a victim and install, because writing back
  a dirty victim can itself evict at the next level.
* **C4 — Write-miss policy: DECIDED.** Write-allocate at every level,
  for both wb and wt (rubric E2 asks for consistency). wt hit: update and pass
  down. wb hit: update and set dirty.
* **C5 — Eviction bookkeeping: DECIDED.** An invalid way is always
  chosen first; each cache keeps an access counter, not the clock, as the time
  source. FIFO: insertion stamp, never updated on a hit. LRU: stamp updated on fill
  and hit. LFU: count = 1 on fill, +1 on hit, ties go to the oldest insertion.
  Hits and fills from the level above count as uses; snoops don't.
* **C6 — Latency of an access: DECIDED.** The latency of the deepest
  level the access touched, cascaded writes and write-backs included. L1 hit = 1,
  L2 hit = 4, wt store with the default config = 12 (stops at wb L3).
* **C7 — Misaligned accesses: DECIDED.** Writeup is silent, and there's no misaligned
  status code. Scalar loads/stores and fetches split into per-line
  pieces (and per-page, faulting if either page faults), since Part V's
  byte-at-a-time RAM already allowed them. AMO/LR/SC misaligned: `Access` fault.

### Batch 4: coherency (all DECIDED 2026-11-06)

* **F1 — What's coherent: DECIDED.** MESI state lives on per-HART L1
  and L2 lines only. L3 is already shared, so it's the memory side of the protocol
  and needs a lock, not MESI. `-cL 0` has nothing to keep coherent. `-cC none` skips
  all bus activity, so HARTs can see stale data, which is what that switch means.
* **F2 — Coherence granularity: DECIDED.** L1 and L2 block sizes can differ. One coherence granule, the larger block of the per-HART levels in use. Every
  smaller aligned line sits inside exactly one granule, and every transition
  applies to all lines overlapping the granule, in any HART, at either level.
* **F3 — Modified vs. dirty under write-through: DECIDED.** The default L1/L2 are wt, so a
  writer in Modified has nothing to write back. Keep them separate.
  MESI state means ownership; `dirty` means a lower level is stale, and only wb
  levels set it. A snoop flushes only dirty lines, L1 before L2 so the newest data
  lands last. Rubric F2 docks redundant M→S write-backs; this avoids them.
* **F4 — Transactions: DECIDED.**
  - Read that misses L1 and L2: BusRd. Holders drop M/E to S (flushing if dirty);
    the reader gets S if anyone held it, otherwise E.
  - L1 miss, L2 hit: no bus; L1 takes L2's state.
  - Write hit in M: no bus. In E: silent move to M.
  - Write hit in S, or write miss: BusRdX. Others flush if dirty and go to I; the
    writer goes to M.
  - Snoop first, then read below, so a flushed value is what gets fetched.
  - Clean evictions are silent; dirty ones write down.
  - Fetches and page-table walks are ordinary reads on the same path.
* **F5 — `-cC dir`: DECIDED.** Same transitions as snoop, with one
  difference in who gets contacted: all other HARTs vs. the directory's sharers. An
  entry per granule holds a 16-bit sharer mask and an owner, with a per-line lock
  rather than the global bus. A HART's bit clears when its last overlapping line is
  evicted.
* **F6 — Locks and contention: DECIDED.** Fixed order bus → L3 → RAM,
  held with `std::lock_guard`, documented in `README.6.md` (the writeup's
  `BUILD.md`). Single-threaded code never really contends, so model it: a shared
  "busy until tick" counter past L2, so an access arriving early adds wait ticks to
  its latency (rubric H1 "contended lock"), plus a named bus-latency constant.
  Per-HART cache locks get added when threads arrive.
* **F7 — All data accesses on memory's rising edge: DECIDED (changes Part V).** Decision
  S1/S2 need latency on the rising edge, so the falling edges can act on the hold,
  but Part V performs stores on the falling edge, when it's too late. Loads, stores and atomics all happen once on the rising edge. This is safe because
  of S4: fetch waits while memory has an operation, so nothing else in that HART
  touches the caches, and a store in MEM can never be squashed. Across HARTs the bus
  serializes, and HART loop order keeps it deterministic. CSR writes stay on the
  falling edge (P1). `tests/memory_stage_test.cpp`'s "not visible until falling"
  checks change with this.

### Batch 5: atomics (all DECIDED 2026-11-06)

Decode already gives AMO/LR/SC `left` = rs1, `disp` = rs2, `aluop` = `Add` for the
address, and memop 0b011 (LR) or 0b111 (SC/AMO). Forwarding and the load-use stall
already treat opcode `0x2F` as not ready in EX/MEM.

* **A1 — Routing: DECIDED.** Memop 0b111 looks like a plain store, so today's memory
  stage would store `disp`. Check opcode `0x2F` first and send all
  of RV32A to its own function before the load/store paths. Fetch's S4 check is
  on memop, so it already waits for these.
* **A2 — AMO atomicity: DECIDED.** One seam operation under the bus
  lock, on the rising edge: get the line in M (BusRdX), read the old word, compute
  by funct5, write the new word, put the old word in `result`. The min/max
  variants compare signed or unsigned by funct5, and that arithmetic stays out of
  the ALU (no new `AluOp`). `aq`/`rl` need nothing extra, because accesses already
  happen one at a time.
* **A3 — LR/SC reservations: DECIDED.** One reservation per HART: a
  valid bit and the physical word address, kept in the memory system.
  - LR loads and sets it (replacing any earlier one).
  - SC succeeds only if valid and the address matches: it writes, `rd` = 0.
    Otherwise it doesn't write, `rd` = 1. Either way the reservation clears.
  - Any store, AMO or successful SC from **another** HART to that word clears it.
    Checked directly against every HART's reservation at commit, not via snoops,
    so it also works with `-cL 0` and `-cC none`.
* **A4 — Faults: DECIDED.** LR translates as a load (`Load` page fault);
  SC and AMO translate as stores (`AmoStore` page fault); AMO needs both R and W.
  Misaligned parks with `Access` (C7).
* **A5 — `-cC none`: DECIDED.** No special case. Atomicity across
  HARTs needs coherence, so with `-cC none` a multi-HART program can see stale
  data. That's what the switch asks for.

### Batch 6: MMU, TLB, SFENCE.VMA (all DECIDED 2026-11-06)

SV32 layouts (from the RISC-V privileged spec; re-check against the course's spec
link while building): satp = MODE[31], ASID[30:22], PPN[21:0]. PTE = V[0], R[1],
W[2], X[3], U[4], G[5], A[6], D[7], RSW[9:8], PPN[0] [19:10], PPN[1] [31:20].

* **V1 — Walk rules: DECIDED.** Satp is checked first; BARE or `-mmu
  off` bypasses everything (rubric G4). Otherwise probe the TLB, then walk from
  satp.PPN × 4096: VPN[1] then VPN[0], 4-byte PTEs. V = 0 → page fault. R or X set
  → leaf. Neither → next level, and no leaf by level 0 → page fault. R = 0 with
  W = 1 is reserved: page fault, per the spec. Then check R/W/X for the access
  type. A level 1 leaf is a 4 MiB page, keeping only PPN[1] as the writeup says.
* **V2 — Address width and access faults: DECIDED.** Physical addresses
  are `uint64_t` (34 bits) through the walk, the bounds check happens before
  narrowing, and an out-of-range data or PTE address parks with `Access` for any
  access type. Page faults use `Fetch`, `Load`, `AmoStore`. Fetch records them in
  `Latch::fault`, so wrong-path faults are squashed as before.
* **V3 — Walks go through the caches: DECIDED.** Yes, as physical reads
  on the normal read path. With write-back levels RAM can be stale, so a walk reading
  RAM directly could miss a PTE software just wrote.
* **V4 — A, D, U bits: DECIDED.** Store them in the TLB (the writeup
  lists them) but don't check or update them: the writeup's fault causes don't
  include them, and there's only one privilege mode.
* **V5 — TLB: DECIDED.** Per-HART, fully associative, `-tlb` slots,
  `-tlbE` eviction using C5's rules. Fields per the writeup: PPN, VPN, leaf level,
  access bits, policy field. Level 1 entries compare VPN[1] only. Filled only by a
  successful walk. A hit failing the permission check is a page fault with no
  re-walk. `-tlb 0` walks every time.
* **V6 — SFENCE.VMA and satp writes: DECIDED.** Both act on memory's
  falling edge, since the TLB is read on rising. A satp write flushes the whole TLB
  (rubric G2). SFENCE form depends on register *numbers*, which `Latch::rs1/rs2`
  hold: rs1 = rs2 = x0 flushes all; rs1 ≠ x0 limits it to that page; rs2 ≠ x0 spares
  global entries. No ASID is stored (the writeup's five parts don't include one),
  which is safe because the TLB only ever holds one ASID after the satp flush, and
  over-flushing is legal. `-tlb 0`: silent no-op.
* **V7 — Flush younger instructions after SFENCE/satp write: DECIDED.** Instructions
  already fetched used the old translation, and one could even carry a stale fault.
  Memory requests a redirect to its own PC + 4 that squashes IF, ID
  and EX. It outranks execute's redirect, since that instruction is younger.
* **V8 — Walk latency: DECIDED.** PTE reads are sequential, so add each
  read's latency to the data access's. A TLB hit adds nothing.
* **B1 — Build order: DECIDED.** Following the writeup's layering:
  (1) seam and Access-fault fix; (2) hold logic with a fake fixed latency (S1–S5);
  (3) Zicsr; (4) one HART's cache hierarchy; (5) coherency; (6) atomics; (7) TLB and
  MMU, SFENCE. After each step, `-cL 0 -mmu off -tlb 0` must still give identical
  results.

### Step 3 details: Zicsr (DECIDED 2026-11-08, extends P1)

From the writeup's CSR section and the RISC-V spec:

* **Operands.** The source value is already in `result` (ALU `Add` of `left` and
  `right` = 0), forwarding included. The CSR number is `inst >> 20`. `rd` gets the
  old value.
* **Timing.** Read and decide on memory's rising edge, in its own function; the write
  is recorded in `HartPipelineObject` and applied on the falling edge.
* **Read-only CSRs.** Writing one parks with `IllegalInstruction` (writeup).
* **No-write forms.** CSRRS/CSRRC whose rs1 *field* (`inst` bits 19:15) is 0 don't
  write, including the immediate forms, so `rdcycle` (`csrrs rd, cycle, x0`) never
  parks. CSRRW always writes. `Latch::rs1` can't be used here: it's 0 for immediates.
* **`time`/`timeh`** return host UNIX time in seconds (writeup); nothing sets the
  field yet.
* **Writing `mhartid`: DECIDED, allowed but ignored.** The writeup's table says RW,
  but `Hart::access` uses it as the index into per-HART state, so it can't change.
* **Nonexistent CSR number: DECIDED, park with `IllegalInstruction`** in the memory
  stage. The writeup is silent; this follows the spec. Decode still accepts it.

## Questions for the TA / instructor

* M5 (optional) — Are there expected cache and RAM latencies? Constants are in
  one place, so an answer is a one-line change.
