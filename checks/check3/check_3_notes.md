## ISA Project Notes — Part III (Fetch)

Continues from `check2/notes.md` (Part II: ELF loader — complete, submitted,
verified against the instructor's `viewelf` on `stdio.elf`). Same
language/version/extension constraints apply.

Scope this checkpoint, per the rubric: read 4 bytes at the PC, assemble them
little-endian into a 32-bit instruction word, advance the PC, define the
shared per-instruction pipeline structure (only `inst` populated for now),
and build a per-HART 2-bit branch prediction table implemented as a shift
register (not an if/switch state machine).

## Rubric/writeup cross-check (done before any design work)

Compared `check3/rubric/rubric_3.html` against the writeup's "Part III:
Fetching" and "Branch Predictors" sections. No direct contradictions found —
every rubric criterion traces to writeup text. But the writeup embeds Part
III inside the document's full multithreaded-pipeline narrative, and a
literal reading of nearby sections (two-phase rising/falling-edge clock,
MMU/TLB-translated fetch, page-fault HART-parking) would imply far more than
this checkpoint actually requires. The writeup's own "Suggested Build Order"
table resolves this explicitly:

* Row 2 (two-phase barrier clock, double-buffered pipeline register) and
  row 8 (overlapping the five stages into threads) are DIFFERENT, LATER
  milestones than row 4 (Part III = "Fetch (single stage) feeding the
  golden-reference loop"). The milestone list also says explicitly: step 1
  is "a single-instruction-at-a-time loop: fetch, decode, execute, memory,
  writeback, no overlap, no threads."
* Conclusion: Part III's fetch is a plain, synchronous function call. No
  `rising_edge`/`falling_edge` methods, no threading, no barrier clock yet
  -- that's a later checkpoint (Pipeline Hazards / "Overlap the five
  stages"), not graded here.
* Similarly, TLB/MMU integration is step 9 in the same build-order table
  ("Cache hierarchy, coherency, TLB/MMU behind the memory seam"), i.e.
  explicitly AFTER Part III. The writeup's Part III text does mention MMU
  translation and page-fault HART-parking (via `hart_status`/`start_hart`),
  but building that now would be working ahead of the milestone the MMU
  itself belongs to, and there is no HART-parking/status mechanism in the
  codebase yet to hook into. Rubric Category B3's actual bar is much
  smaller: "the 4-byte read is not bounds-checked against RAM" -- a direct
  physical-address bounds check, not real MMU translation.

Two gaps noted in the *existing code* (not writeup/rubric conflicts, same
category as the `Hart::set_pc` gap found before Part II):
* `Csr::write` only ever allows writes to `satp`; every other CSR (including
  `instret`) is unconditionally read-only from outside the class. The
  writeup requires fetch to increment `instret` by 1 per instruction (Part
  III, point 2b) -- there is currently no API for that.
* No per-HART branch-predictor storage exists yet; `Hart` doesn't own
  anything like it (analogous to how `Hart` didn't have a PC setter before
  Part II).

## Design Decisions

### Instruction structure — its own header, instruction.hpp
* The Table 5 struct (`inst`, `left`, `right`, `result`, `disp`, `rd`,
  `memop`, `aluop`) lives in a new `instruction.hpp`, header-only (plain
  data, no logic -- no `.cpp` needed).
* Rationale: fetch populates it now, but decode/execute/memory/writeback all
  need the same definition later. A dedicated header lets every future stage
  depend on the struct without depending on `fetch.hpp` (the fetch stage's
  own header) or on each other. Field types: `uint32_t` for the four 4-byte
  fields, `uint8_t` for `rd`/`memop`/`aluop`, matching the table's sizes and
  the project's existing explicit-width convention. `disp/strval` is stored
  as one plain `uint32_t` field (named `disp`) -- the writeup describes it
  as one physical slot with a dual meaning depending on instruction type,
  not two separate fields, so a union/variant would be solving a problem
  the spec doesn't have.

### instret increment — new Hart::increment_instret() / Csr::increment_instret(), Csr::write untouched
* A dedicated, narrow method pair: `Hart::increment_instret()` calls a new
  `Csr::increment_instret()` that directly bumps the private `instret`
  field. `Csr::write`'s existing software-facing contract (only `satp` is
  writable; every other CSR silently rejects writes) is not touched at all.
* Rationale: `Csr::write`'s read-only enforcement was a deliberate Part I
  design choice protecting CSRs like `instret`/`cycle` from being written
  by software through a CSR-write instruction later. Routing fetch's
  internal counter bump through that same path would require carving an
  exception into it, weakening the guarantee for everyone else. A second,
  separate, narrowly-scoped entry point keeps "software can't write
  instret" and "the machine's own fetch logic can advance it" as two
  independent facts instead of one path serving both. Mirrors the
  `Hart::set_pc()` precedent from Part II (a new dedicated method rather
  than reworking an existing one).

### Fetch interface — free function `Instruction fetch(Hart& hart)` in fetch.hpp/fetch.cpp
* One function taking a `Hart&`, returning an `Instruction` with only
  `.inst` populated (everything else left zero-initialized -- rubric C2
  penalizes fetch touching fields it shouldn't yet).
* Rationale: mirrors `load_elf(path, Machine&)`'s free-function shape from
  Part II -- a stage operating on an object through its existing public API
  (`get_pc`/`read_memory`/`set_pc`/`increment_instret`), not a new method
  bolted onto `Hart` itself. Keeps `Hart` a per-HART state container and
  fetch-stage orchestration in its own file, matching rubric A1's "fetch
  stage in its own file."

### Out-of-bounds fetch — fatal_error(...), same as every other unrecoverable case
* If the 4-byte read at the PC would fall outside `Machine`'s RAM, call
  `fatal_error(...)` and exit, same path used throughout config parsing and
  the ELF loader.
* Rationale: there is no MMU, page-fault tracking, or HART-parking/
  `hart_status` mechanism built yet -- those belong to a later milestone
  per the writeup's own "Suggested Build Order" (TLB/MMU is step 9; Part
  III is step 4, explicitly "single stage"). Building a placeholder
  park/fault signal now, for a consumer that doesn't exist yet, is exactly
  the kind of working-ahead-of-the-milestone the writeup's incremental
  "golden reference first" philosophy warns against. `fatal_error` is a
  real behavior (not a stub) and matches the "one consistent error path"
  precedent already established project-wide. Revisit when the MMU and
  HART-parking are actually built.
* Needed addition to close this: `Hart` doesn't currently expose the
  machine's RAM size (only `read_memory`/`write_memory` forward to
  `Machine`). Fetch needs it for the bounds check, so a
  `Hart::get_memory_size()` forwarding to `m.getMemorySize()` is needed,
  the same forwarding pattern `read_memory`/`write_memory` already use.

### Branch predictor location — new branch_predictor.hpp/.cpp, owned as a Hart member
* A dedicated `BranchPredictor` class in its own file pair, held as a
  member of `Hart` alongside `Csr` and `RegisterFile`, constructed from
  `-bp`/`-bpD` (primitives threaded in from `Config`, same pattern already
  used for `mmu`).
* Rationale: Categories D (3.5 pts) and E (0.5 pts) -- 4 of Part III's 5
  points -- are entirely about this one piece. Its own file makes it
  trivial to cite exact file/lines in `RUBRIC.3.md`, matching Part I's
  "fine-grained, one concern per file" precedent, rather than bundling 4/5
  of this checkpoint's points into `hart.cpp`, a file nominally about
  Part I/II's classes.

### Branch predictor indexing — direct-mapped, index = pc % bp_rows (SUPERSEDES an earlier, incomplete note)
* Fixed-size array of `bp` rows; index is `pc % bp_rows`.
* Watch for: `pc % bp_rows` is UB (divide-by-zero) when `-bp 0`.
  `BranchPredictor` needs an explicit `bp_rows == 0` guard (prediction
  short-circuits to the `-bpD` default, table/index math never runs) rather
  than relying on the modulo itself to "naturally" do the right thing.
* An earlier version of this note said collisions should just alias
  (whichever PC updated a row last silently owns it, with no way to detect
  a collision happened). That was wrong -- caught by re-reading the
  writeup's "Table Specification": "The branch target buffer will hold
  the memory address of the branch instruction itself **and** the 2-bit
  history of the branch." That's describing a TAGGED table, not an
  index-only one: each row stores the PC that owns it (a tag), not just
  the 2-bit state. This directly explains rubric D3's "collisions not
  handled as spec requires" -- blind aliasing is exactly the un-handled
  case that criterion is naming.
* Row storage: one struct per row, one vector.
  `struct BranchEntry { uint32_t tag; uint8_t state; bool valid; };`
  `std::vector<BranchEntry>` sized to `bp`. Matches the project's existing
  struct-per-record pattern (`elf_headers`/`program_headers`,
  `CacheTypeConfig`); also avoids the `std::vector<bool>` proxy-reference
  quirk that a standalone validity vector would hit, since a `bool` field
  inside a normal struct behaves like an ordinary bool.
* Lookup/update behavior: on `predict(pc)`/`update(pc, ...)`, compute
  `idx = pc % bp_rows`, then check `branch_target_buffer[idx].valid &&
  branch_target_buffer[idx].tag == pc`. A tag match is a real hit --
  return/update `.state` as normal. A tag mismatch (row occupied by a
  different PC) is treated exactly like a fresh compulsory miss: no
  writeup distinction is made between "never touched" and "currently
  owned by someone else" from a given row's point of view, both are just
  "haven't seen *this* PC here" -- fall back to `bpD`, then claim the row
  (`tag = pc`, `valid = true`) for the new PC.
* `valid` is a separate flag, not inferred from a sentinel tag value
  (e.g. "tag == 0 means never touched"), because PC `0` could be a
  legitimate branch address -- collapsing "never touched" into a
  reserved tag value would misidentify a real PC-0 branch as unclaimed.

### Shift-register update and prediction-derivation rule (SUPERSEDES an earlier, mistaken note)
* An earlier version of this note said prediction should be `state & 1`
  (most-recently-shifted-in bit only). That was wrong -- caught by
  cross-referencing `-bpD`'s own documented range (0-3, "0 = strongly not
  taken ... 3 = strongly taken") against rubric D1's "a PC not in the table
  predicts the -bpD default." If prediction were just the low bit,
  `bpD = 1` ("weakly not taken") would predict *taken* (low bit of `0b01`
  is `1`) while `bpD = 2` ("weakly taken") would predict *not-taken* (low
  bit of `0b10` is `0`) -- inverting the labels' own meaning. That
  inconsistency is what triggered the correction below.
* `predict(pc)` returns the raw 2-bit stored value (0-3), matching
  `bpD`'s own range -- not a value collapsed down to a single bit.
  Untouched rows are seeded with `bpD` directly at construction
  (`branch_target_buffer.resize(bp_rows, default_prediction)`), which is
  also what makes "a PC not in the table predicts the -bpD default" true
  by construction rather than as a separate runtime check.
* `update(pc, outcome)` is a genuine shift: `state = ((state << 1) |
  (outcome & 1)) & 0b11`. `outcome` is trusted to already be a clean `0`
  or `1` (confirmed with the TA this is fine; easy to harden with an
  explicit `& 1` on the caller's side later if that trust turns out to be
  wrong). Verified by hand-trace and by test: seeding `bpD = 2` then
  applying taken/taken/not-taken outcomes produces `1`, `3`, `2` in
  sequence; a long run of all-taken saturates at and holds `3`, a long run
  of all-not-taken saturates at and holds `0`; state never leaves `[0,3]`
  regardless of update sequence length.
* Rationale: the writeup never spells out the exact update rule (only that
  it must be shift-register-implemented), so the mechanism itself was a
  judgment call -- but tying `predict()`'s return range to `bpD`'s own
  documented 0-3 range removes the ambiguity about what "prediction"
  means, rather than inventing a reduction rule the spec doesn't ask for.

### Predictor left unwired from fetch.cpp this checkpoint
* `BranchPredictor` is built as a fully correct, standalone class
  (`predict(pc)` / `update(pc, outcome)`) this checkpoint, but `fetch()`
  does not call either yet -- fetch still just advances PC by 4
  unconditionally.
* Rationale: fetch has no way to know the currently-fetched instruction is
  even a branch (that's decode's job, not built yet) or what target to
  redirect toward (also post-decode), so calling `predict()` now would
  compute a result nothing can act on. Table 5's `Instruction` struct also
  has no field for a predicted-taken flag, and rubric C2 penalizes fetch
  touching fields/state it shouldn't yet. Decode/execute in later parts
  wire in the real predict-then-verify-on-resolution flow. Same
  "don't build ahead of the milestone" reasoning as the OOB-fetch decision
  above.

### "Except where redirected by a branch/jump" (rubric B1) — not implemented yet, by the same reasoning
* `fetch()` unconditionally does `set_pc(get_pc() + 4)`. There is no
  redirect path, and none is implemented this checkpoint.
* Rationale: a redirect requires knowing two things fetch has no way to
  determine on its own -- that the instruction it just fetched IS a
  branch/jump (decode's job, identifying instruction type) and what it
  actually resolved to (execute's job for conditional branches, since
  that's where the writeup says prediction gets verified; decode/execute
  for jump targets via the `disp` field). Neither exists yet, and there is
  no channel for either to feed a redirect back into fetch. Same root
  cause as the predictor-unwired decision directly above -- this is the
  other half of the same "nothing downstream exists yet to drive this"
  reasoning, just for unconditional/resolved redirection rather than
  prediction specifically.
* The writeup's own "Suggested Build Order" backs this up: branch
  resolution/squashing is milestone step 3, and predictor-driven
  speculative redirection is milestone step 4 -- both explicitly listed
  after "Functional core (golden reference)" (step 1) and after Part
  III's own build-order entry ("Fetch (single stage)," step 4 of the
  *build-order table*, not to be confused with the differently-numbered
  *milestone* list). B1's "except where redirected" phrase describes
  fetch's eventual, fully-wired behavior once decode/execute/prediction
  all exist, not something achievable in isolation this checkpoint.
* Revisit once decode/execute exist and can produce a real redirect
  target for `fetch()` (or whatever wraps it) to act on.

## Build Order (Part III)

Sequenced by dependency graph, same principle as Parts I/II -- smallest/
lowest-risk pieces first, the two independent additions to existing classes
next, the standalone predictor before it's wired into `Hart`, and `fetch`
(which depends on everything else) last.

1. **`instruction.hpp`** -- zero dependencies, just the Table 5 struct.
2. **`Csr::increment_instret()` / `Hart::increment_instret()`** (in
   `hart.hpp`/`hart.cpp`) -- small, isolated addition to already-working
   classes.
3. **`Hart::get_memory_size()`** (same files) -- one-line forwarding
   method, same pattern as `read_memory`/`write_memory`.
4. **`branch_predictor.hpp`/`.cpp`** -- the `BranchPredictor` class.
   Depends only on the `bp`/`bpD` primitives (not on `Hart`/`Machine`/
   `instruction.hpp` at all), so it's fully standalone-testable
   (`predict`/`update` against known PC sequences) before it's wired into
   anything.
5. **Wire `BranchPredictor` into `Hart`** as a member (constructor now
   threads `bp`/`bpD` through, same pattern already used for `mmu`).
6. **`fetch.hpp`/`fetch.cpp`** -- the actual fetch stage. Depends on
   `Hart` (`get_pc`/`read_memory`/`set_pc`/`increment_instret`/
   `get_memory_size`) and `instruction.hpp`; pulls everything else
   together, so naturally last.

Open question, not yet resolved: whether `main.cpp` needs any change this
checkpoint. Unlike Part II (where `main.cpp`'s existing per-HART print loop
needed the ELF's entry point), `main.cpp` has no existing loop that would
call `fetch()` -- there's no decode/execute yet to do anything with a
fetched instruction, and the full "golden reference" single-instruction
loop isn't complete until all five stages exist. Rubric Category A only
requires the fetch stage compiles and lives in its own file, not that
`main.cpp` exercises it. Leaning toward: no `main.cpp` change needed this
checkpoint, verify `fetch()` via a standalone test harness instead; revisit
if the user wants a demonstration call anyway.

Habit (same as Parts I/II): exercise each piece standalone before building
the next one on top of it. `BranchPredictor` especially -- its `-bp 0` and
aliasing behavior are worth nailing down with known PC sequences before
`fetch.cpp` ever calls anything.

Reminder: syllabus's one AI exception is generating unit tests (not
implementation code) -- fair game to ask for help with test code at any
point, same as Parts I/II.
