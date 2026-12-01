## ISA Project Notes — Part VII (Writeback, System Calls) and the Final Submission

Sources: `check7/rubric/rubric.html` (Part VII, 10 points: A build 0.5, B register writeback 2.0,
C syscall dispatch 2.0, D core syscalls 2.0, E multi-HART bootstrapping 2.5, F termination and
determinism 1.0) and the writeup's Part VII, System Calls (Table 8), Multi-HART Bootstrapping
(Tables 9–11), Termination, Determinism, Multithreading and Locking, and the -o / -hz switches.
When the rubric and the writeup disagree, the writeup wins (CLAUDE.md), but each conflict below is
also a TA question.

The decisions are split in two so the first section can be turned in on its own:
- **Section 1 — Check 7:** everything rubric VII grades.
- **Section 2 — Rest of the project:** what the writeup still requires for the final submission
  (threads, locks, -o, -hz, cleanup), plus V7, the one Part VI decision that was deferred.

Status key: **PROPOSED** = recommendation written, waiting on the user's decision;
**DECIDED** = agreed (date). All decisions below were agreed on 2026-11-18, as recommended.

---

## Rubric/writeup cross-check (done before any design work)

* **start_hart ABI conflict (TA question Q1; resolved 2026-11-18: the writeup is correct).**
  - Writeup Table 8 and "HART Start/Stop": a0 = target id, **a1 = satp**, **a2 = entry PC**,
    **a3 = opaque value**, written into the target's **a3**. Returns **1** on success, **0** for
    an invalid id. "If HART is already started, this does nothing."
  - Rubric E1: a0 = target id, **a1 = entry PC**, **a2 = argument** into the target's **a0**.
    Returns **0** on success, non-zero on error.
  - The two differ in the register for every argument after a0, in the target register that gets
    the argument, and in the meaning of the return value.
* **stop_hart conflict (TA question Q2; resolved 2026-11-18: no parameters, stops the caller).** The writeup says stop_hart has **no parameters** and
  stops **the calling HART**. Rubric E1 lists "stop on dormant HART" as an edge case, which is only
  possible if stop_hart takes a target id. Table 11 (writeup) has no such row; it only has
  "stop_hart on the caller itself: allowed".
* **"Four base system calls" (rubric D).** D's text names only three: exit, putchar, getchar.
  The fourth is presumably hart_status (Table 8's other non-HART-management call). Implement all
  six from Table 8 either way.
* **Unknown syscall numbers.** Writeup: return **0xdeadbeef** in a0. Rubric C1 just says "defined
  error, no crash", so the writeup's value satisfies both.
* **ECALL must be handled in writeback** (rubric C3 deducts for handling it anywhere else).
* **Writeback "always writes"** (writeup Part VII: rd = 0 for B/S types, "the writeback stage WILL
  ALWAYS WRITE"). Rubric B2 deducts for "relies on rd == 0 alone without going through the
  x0-guarded API". See W1.
* **Debug output is graded** (rubric D2: "debug emits noise on the graded path"). `main.cpp`
  currently prints a per-HART dump to stdout at the end of every run. See W8.
* **getchar does not block** (writeup Table 8): no character available → a0 = -1.
* **-o** (default `-`, i.e. stdout) redirects putchar's output; the switch is parsed but unused.
* **-hz** (default **100**) paces the clock: each tick takes the slower of 1/Hz or the host work.
  At the default, 10,000 ticks take 100 seconds. See T5.
* **Termination** (writeup): exit from any HART ends the whole machine with a0 as the host exit
  code; the machine also ends when every HART is dormant/stopped at once. Rubric F3 also requires
  that shutdown leaves no thread blocked on the barrier.

## TA answers (2026-11-18)

Asked the TA the five questions at the end of this file. Their reply, quoted:

> 1) The writeup takes precedent; the rubric is probably an outdated version. a7 should be 32, a0 = hart id, a1 = satp, a2 = entry pc, a3 = argument passed to target a3, return 1 on success 0 on failure
> 2) Same thing, we'll go with the writeup version. Stop_hart does not need to take a target hart id, should just stop the calling hart
> 3) I don't think it says anywhere, but 0 would be expected if stop_hart is called. Let do this way:
> If anyone calls exit(a0), code = a0
> If every hart calls stop_hart, code = 0
> If every hart is pared with an error/fault, code = 1
> 4) There will be! I expect to have them available sometime next week
> 5) No, you don't have to simulate those

What this settles:
- **Q1:** the writeup's start_hart ABI is correct, and the rubric's E1 wording is outdated. See W7.
- **Q2:** stop_hart takes no parameters and stops the caller. Rubric E1's "stop on dormant HART"
  edge case doesn't apply. See W8.
- **Q3:** exit codes: exit → a0; every HART stopped by stop_hart → 0; every HART parked by a
  fault → 1. A **mix** (some stopped, some faulted) isn't covered; see W10.
- **Q4:** official test ELFs are coming, expected the week of 2026-11-23. Use them as the golden
  diff (T7) when they arrive.
- **Q5 / M5:** cache and RAM latencies don't have to be simulated. The Part VI constants can stay,
  since they're harmless and they exercise the multi-cycle hold logic that rubric VI-H graded.
  Nothing to change.

## Carry-overs from Part VI

* **V7 — squash younger instructions after a satp write or SFENCE.VMA** was deliberately left out
  to make the Part VI deadline. It is decision **V7** in Section 2.
* **L3 and RAM locks** were not built (README.6.md's two TODOs). Also unprotected for threads:
  `-cL 0` / `-cC none` accesses, the `dir` map, dir's shared L3, and the LR/SC reservation table
  under dir. All of this is decision **T3** in Section 2.
* ~~**TA question M5** (expected cache/RAM latencies)~~ **Resolved 2026-11-18:** latencies don't
  have to be simulated (TA answer 5). The constants stay.

---

# Section 1 — Check 7 (graded by rubric VII)

### W1 — Register commit — DECIDED 2026-11-18

**Today:** writeback's rising edge records `rd` and `result` from `mem_wb_current`; the falling
edge calls `hart.write_register` only `if (hpo.wb_register != 0)`.

**Recommendation:** drop the `!= 0` guard and always call `write_register` on the falling edge;
`RegisterFile::write` already discards x0.
- Matches the writeup's "WILL ALWAYS WRITE" and rubric B1 ("writes to x0 are discarded" by the
  API), and avoids B2's "relies on rd == 0 alone".
- Decode already forces rd = 0 for B and S types (`decode.cpp` field extraction), so they commit
  nothing through the API, as B1 requires.
- A syscall's return value (W2) goes through the same falling-edge write, into x10.

### W2 — Where and when a syscall runs — DECIDED 2026-11-18

The constraints:
- ECALL must be handled in writeback (rubric C3).
- Its action happens on the rising edge, and its result is written to a0 on the falling edge
  (writeup Part VII).
- When several HARTs reach writeback in the same tick, their side effects run in **ascending HART
  id order** (writeup Determinism; rubric F2).
- A started HART's new state is applied on the **falling edge**; it begins fetching on the next
  rising edge (writeup Phase Alignment; rubric E1/E2).

**Recommendation: record, then service in one place, then commit.**
1. **Writeback rising edge:** if `mem_wb_current` is an ECALL, read a7 and a0–a6 from the
   register file and record a request in this HART's own slot (no lock needed: one slot per HART).
   Reading the register file here is safe, because every older instruction has already written
   back on an earlier falling edge.
2. **Service step, after all rising edges and before any falling edge:** one thread walks the
   slots in ascending HART id and performs each request (I/O, exit, start/stop bookkeeping,
   hart_status), producing each caller's return value.
   - Today, in the single-threaded loop, this is a few lines between the rising-edge loop and the
     falling-edge loop in `main.cpp`.
   - With threads it becomes the **completion function of the rising-edge `std::barrier`**, which
     the standard library runs exactly once, on one thread, after every thread arrives and before
     any thread continues (T1). That gives the ascending-id order for free, deterministically.
3. **Writeback falling edge:** commit the return value to a0 through `write_register` (W1).
4. **After all falling edges:** apply cross-HART state changes (start_hart's target state,
   stop_hart's park) and check termination (W10). With threads, this is the falling-edge
   barrier's completion function.

Why not let each writeback perform its own syscall directly under a lock? Under threads, which
HART takes the I/O lock first depends on scheduling, so same-tick output order would vary between
runs (rubric F2), and a start_hart would write another HART's state mid-phase (rubric E2/E3).

### W3 — ECALL in the pipeline (hazards and precision) — DECIDED 2026-11-18

Problem: an ECALL's return value only exists once writeback services it, so the existing
forwarding cannot deliver it.
- ECALL's latch has rd = 0, so nothing treats it as a producer of a0. An instruction right after
  `ecall` that reads a0 (the normal pattern: `ecall; mv s0, a0`) would read the stale a0.
- Younger instructions keep flowing: a store fetched after `stop_hart` or `exit` could reach memory
  before the ECALL reaches writeback, so the HART would not stop "at the end of the current
  instruction" (Table 11).

**Recommendation: serialize on ECALL.** Decode holds its instruction (the existing load-use
mechanism: `no_stall = false`, bubble into ID/EX) while an ECALL is in **EX, MEM or WB**.
- Nothing younger than an ECALL gets past decode until the ECALL has written back, so the
  dependent instruction then reads the committed a0 from the register file, and exit/stop_hart
  are precise.
- Cost: three bubbles per syscall.
- Rejected alternative: give ECALL rd = 10 so the forwarding logic sees it. That handles the a0
  read, but not the younger-instruction side effects, and it needs changes in decode's bypass and
  in execute's forwarding.

### W4 — Dispatch and the ABI — DECIDED 2026-11-18 (Q1/Q2 resolved: writeup ABI)

- Number from **a7 (x17)**; arguments from **a0–a6 (x10–x16)**; result in **a0**.
- One `switch` on the number:

| Call | a7 | Arguments | a0 after |
|---|---|---|---|
| exit | 0x00 | a0 = exit code | (machine ends) |
| putchar | 0x10 | a0 low 8 bits | unchanged |
| getchar | 0x11 | — | the character (0–255), or -1 (0xFFFFFFFF) if none |
| start_hart | 0x20 | a0 = id, a1 = satp, a2 = entry PC, a3 = argument | 1 started, 0 refused |
| stop_hart | 0x21 | — | 0 (written before parking; see W8) |
| hart_status | 0x22 | a0 = HART id | Table 10 code, -1 if no such HART |
| anything else | | | **0xdeadbeef** (writeup) |

- The custom range 0x1000–0x1FFF is ours to use. Nothing needs it today; unused numbers in it
  fall into "anything else".
- putchar's a0 is left unchanged (Table 8 defines no return value for it).

### W5 — exit — DECIDED 2026-11-18

- Services in the W2 service step: record the exit code (a0, as a 32-bit value) and set a
  machine-wide `terminate` flag.
- The tick finishes its falling edge (so every HART's latches stay consistent), then the clock
  loop ends (W10).
- Flush the output stream, then return the code from `main`. The host OS only keeps the low 8 bits
  (`exit(256)` reads as 0); that is the OS, not us.
- Other HARTs' in-flight instructions are simply abandoned: exit ends the whole machine.
- **Addendum (DECIDED 2026-11-19): same-tick side effects after an exit.** The service step walks
  HARTs in ascending id; once one HART's exit has been serviced, it stops servicing the rest of
  that tick. So when two HARTs exit in the same tick, the lowest id's code wins, and a putchar or
  start_hart from a higher id in that same tick doesn't happen. Matches "serialized in ascending
  HART id order": in that order, the exit came first and ended the machine.

### W6 — putchar / getchar and the I/O lock — DECIDED 2026-11-18

- **putchar:** write `a0 & 0xFF` as one byte to the output stream (stdout, or the -o file per T6)
  while holding the shared **I/O mutex** (rubric D1). Under W2 the service step is already
  single-threaded and ordered, so the lock is defense in depth, but the rubric and writeup both
  ask for it, so take it anyway.
- **getchar must not block** (Table 8). Standard C++ has no non-blocking read on stdin. Options:
  - (a) **POSIX `poll()` on fd 0 with a 0 timeout, then `read()` one byte** (`<poll.h>`,
    `<unistd.h>`). With input redirected from a file it is fully deterministic: data is always
    there until EOF. From a terminal it returns -1 when nothing is typed. Cost: POSIX system
    headers, so Linux/macOS only. Mixing `read()` on fd 0 with `std::cin` is unsafe, so never use
    `std::cin` anywhere else.
  - (b) **Standard-only:** a background reader thread blocks on `std::cin.get()` and pushes bytes
    into a mutex-protected queue; getchar pops one or returns -1. Portable, but **not
    deterministic**: with piped input, getchar on an early tick can return -1 just because the
    reader thread hasn't run yet, so the same input can give different output between runs.
  - (c) Blocking `std::cin.get()`: violates "does NOT block". Rejected.
  - **Decided: (a).** Determinism is graded (rubric F) and the grader almost certainly feeds
    input from a file or pipe on Linux. Note the POSIX headers in README.7.md.
- EOF and "no data" both return -1.

### W7 — start_hart — DECIDED 2026-11-18 (ABI confirmed by the TA, Q1)

**ABI (writeup, confirmed 2026-11-18):** a7 = 0x20 (32), a0 = target id, a1 = satp,
a2 = entry PC, a3 = opaque value, placed in the target's a3. Returns **1** if the HART starts,
**0** otherwise.

**When a request is refused (returns 0, nothing changes)** (Table 11):
- target id ≥ `-harts` (a negative id read as unsigned is huge, so the same test covers id < 0);
- target is running (not parked). That includes the caller starting itself, and a target that an
  earlier (lower-id) HART already started this same tick: the service step marks a target
  "starting" as soon as it accepts a request, so a second request in the same tick sees it as
  running. Deterministic, because of the ascending-id order.

**Who can be started:** any parked HART: stopped by stop_hart, or parked by a fault
(the writeup's Access-fault text: "The HART can be restarted using the start_hart system call").
That includes a restart after a stop, at the new PC.

**Applied after the falling edges of that tick (W2 step 4), to the target:**
- PC = entry PC.
- satp = a1, written through the normal CSR path, so `-mmu off` still ignores it, and the next
  translation's `last_satp` check flushes the target's TLB.
- a3 = opaque value, through `write_register`.
- Its pipeline object reset to a fresh `HartPipelineObject` (NOP bubbles in every latch, every
  flag and countdown cleared, `drain_ticks_left` reset), so nothing from before it parked
  survives.
- Its LR/SC reservation cleared.
- Unparked: park reason back to Running.

The target fetches from the new PC on the next rising edge (rubric E1). Its caches need nothing:
a parked HART's lines are still legal MESI participants and get snooped normally (writeup:
"your normal MESI transitions handle it").

The caller gets 1 in a0 on its own falling edge of the same tick.

### W8 — stop_hart — DECIDED 2026-11-18 (semantics confirmed by the TA, Q2)

- Stops **the calling HART** (writeup; no parameters; confirmed 2026-11-18).
- In the service step: write a0 = 0 as the return value (harmless, and satisfies rubric E1's
  "return 0 on success"), and mark the caller to park with **ParkReason::System** (hart_status 1).
- Applied with the other cross-HART changes after the falling edges, so the ECALL itself completes
  writeback first. With W3, nothing younger is in flight, so the stop is precise ("re-parks at the
  end of the current instruction").
- If this leaves no HART running, terminate (W10).
- The existing parked behaviour (fetch injects NOPs, PC and counters frozen) is already the
  writeup's "dormant" state (Table 9).

### W9 — hart_status — DECIDED 2026-11-18

- a0 = HART id. Returns 0xFFFFFFFF (-1) if id ≥ `-harts`, otherwise 0 if running, else its park
  reason. `ParkReason`'s values already equal Table 10's codes 1–6.
- A HART asking about itself gets 0.
- Within a tick, a lower-id HART's same-tick start/stop is already visible to a higher-id HART's
  hart_status (the same "starting/stopping" marks as W7), so the answer is deterministic.

### W10 — Termination and end-of-run output — DECIDED 2026-11-18

- The clock loop ends after the current tick when **either**:
  - exit ran (W5), **or**
  - **no HART is running**: every HART is parked, by stop_hart or by a fault, and has finished
    draining (the existing `drain_ticks_left == 0 && mem_wait_current == 0` test). The writeup:
    "If stop_hart brings the running-HART count to zero, trigger the same clean drain-and-shutdown
    path as exit."
- **Exit codes** (TA answer 3, 2026-11-18):
  - any HART calls exit → **a0**;
  - every HART stopped by stop_hart → **0**;
  - every HART parked by an error or fault → **1**.
- **Not covered by the TA's answer: a mix.** For example, HART 0 calls stop_hart and HART 1 has
  parked on a page fault. Decided: **1 if any HART is parked by a fault, otherwise 0.**
  A fault means the program went wrong somewhere, and a nonzero code is how a host script notices.
  Optional follow-up question for the TA (Q6).
- To tell the cases apart, use each HART's park reason: `ParkReason::System` means stop_hart;
  codes 2–6 mean a fault.
- **Remove the 10,000-tick limit.** Real programs run far longer; a program that never exits or
  stops should run until killed, like real hardware.
- **Remove the end-of-run HART dump from stdout** (rubric D2). If you want to keep it for
  debugging, send it to stderr, which graders' output diffs don't see. Don't add a new switch for
  it: the writeup says any switch not in the table is a fatal error.

---

### B7 — Section 1 build order — DECIDED 2026-11-18

Smallest first; each step is testable on its own, and each gets its own test suite in `tests/`.

1. **W1, register commit:** writeback's falling edge always calls `write_register`.
   **Done 2026-11-18.**
2. **W3, ECALL serialization:** decode holds while an ECALL is in EX, MEM or WB, so syscall
   results and stops are correct before any syscall exists. **Done 2026-11-18.**
3. **W2 + W4, the syscall path and dispatch:** record the request on writeback's rising edge,
   service all HARTs in ascending id between the rising and falling edges, write a0 on the falling
   edge. Unknown numbers return 0xdeadbeef. **Done 2026-11-18** (`syscall.cpp`, called from
   `main.cpp` between the rising and falling loops; `syscall.cpp` is now a build input).
4. **W5, W6, W10:** exit, putchar/getchar, and termination with the TA's exit codes. Remove the
   10,000-tick limit and the end-of-run stdout dump. After this, real programs can run end to end. **Done 2026-11-19.**
5. **W7–W9:** start_hart, stop_hart, hart_status. **Done 2026-11-19.** Section 1 complete.

---

# Section 2 — Rest of the project (final submission, from the writeup)

### T1 — Threads and the barrier — DECIDED 2026-11-18

The writeup requires five stage threads per HART ("if you do not multithread the pipeline stages,
you will not earn full credit").
- **5 × `-harts` threads**, each running one stage of one HART in a loop: rising edge →
  `arrive_and_wait` → falling edge → `arrive_and_wait`.
- **One `std::barrier`** with that party count. A dormant HART's threads keep arriving (Table 9),
  so the count never changes.
- **Completion functions** (one `std::barrier` takes one completion callable, which runs after
  *every* phase; keep a phase counter or flag in it to tell rising from falling):
  - after the rising phase: the W2 service step;
  - after the falling phase: apply start/stop (W7/W8), check termination (W10), `drain_ticks_left`
    upkeep, -hz pacing (T5).
- The main thread creates the threads, then joins them; it does not take part in the barrier.
- Everything the single-threaded loop in `main.cpp` does between phases moves into the completion
  function, so `main` loses its loop body but none of its logic.

**Addendum (2026-11-19), found while planning T1:**
- **Park requests (prerequisite, do before T1).** Execute (`execute.cpp:79`) and memory
  (`memory.cpp:37, 51, 123, 137, 155`) call `hart.park()` on their *rising* edges. Fetch
  (`fetch.cpp:27`), decode (`decode.cpp:400`) and execute (`execute.cpp:84`) read `is_parked()` on
  their *rising* edges.
  - Under threads that is a data race. It is also nondeterministic: whether fetch makes one more
    memory access, which changes cache state, depends on scheduling.
  - The park reason already depends on stage order: if execute and memory fault in the same tick,
    the normal order keeps memory's (older) reason, but the reversed order keeps execute's
    (younger) one.
  - **Decision:** execute and memory record a park *request* in the `HartPipelineObject` on their
    rising edges, in two separate per-tick fields (one per stage, reset every tick).
  - The **rising-phase completion step** applies the requests, right after `service_syscalls`.
    Memory's request wins over execute's.
  - The falling edges still see `parked == true` on the faulting tick, so execute's falling edge
    still bubbles `ex_mem_current` and parking stays precise. No rising edge ever sees parked
    status change partway through its phase.
  - Not chosen: making `parked`/`pr` atomic. ThreadSanitizer would stop complaining, but the
    nondeterminism would remain.
- **The completion function must be `noexcept`.** `std::barrier` requires its completion callable
  to be nothrow-invocable, so a lambda without `noexcept` doesn't compile.
- **The falling-phase completion order:** `apply_hart_changes` → `drain_ticks_left` decrement →
  all-finished check → set the stop flag → -hz pacing (T5). Doing the all-finished check at the
  end of tick N is the same as the loop's check at the top of tick N+1.
- **Party count type:** `std::ptrdiff_t`, the API's own type, like `nfds_t` for `poll`.
- **Fill `harts`/`hpos` completely before starting any thread.** The threads hold references into
  those vectors, and a later `push_back` could reallocate them.
- **ThreadSanitizer order:** test with `-cC snoop` first, since every coherent access already holds
  `bus_mutex`. Races under `-cL 0`, `-cC none` and `-cC dir` between HARTs are T3's job, not T1's.

### T2 — Clean shutdown — DECIDED 2026-11-18

- The completion function sets an `std::atomic<bool> terminate`. Every thread checks it right
  after its falling-edge `arrive_and_wait`. Because they all pass that barrier in the same phase,
  they all see the same value and leave the loop at the same tick boundary, so **no thread is left
  blocked on the barrier** (rubric F3).
- `main` joins all threads, flushes output, returns the exit code.

**Addendum (2026-11-19): use a separate stop flag; don't reuse `sys.terminate`.**
- Today the all-finished case `break`s and leaves `sys.terminate` false. That is how `main.cpp:127`
  tells exit (return a0) apart from "everyone parked" (return 0 or 1).
- If the completion function set `sys.terminate` to stop the threads, a faulted run would return
  `exit_code` (0) instead of 1.
- **Decision:**
  - `sys.terminate` keeps meaning only "exit was called".
  - A separate stop-the-clock flag is set when `sys.terminate` is true **or** no HART is active.
    It is the only flag the threads check.
- The flag is checked only after the **falling** barrier, so an exit still lets that tick's falling
  edges run, as today.
- The barrier orders the completion function's write before every thread's release, so a plain
  `bool` is race-free. `std::atomic<bool>` is also fine.

### T3 — Locks, including the deferred L3/RAM locks — DECIDED 2026-11-18

Per HART, the barrier alone protects pipeline state (writeup: "Prefer phase separation"). Shared
across HARTs, and still unprotected:
- **RAM:** `-cL 0`, or any access reaching RAM, from several HARTs at once. Needs a RAM mutex, held
  across an AMO's whole read-modify-write when there is no coherence lock above it (A2).
- **L3:** one mutex (per-set locks are an optional optimization).
- **Per-HART L1/L2 under `-cC dir`:** HART A's own access (holding granule g1's entry lock) and
  HART B's snoop of A for granule g2 (holding g2's lock) can touch A's cache arrays at the same
  time. Needs a per-HART cache mutex. Under snoop, `bus_mutex` already covers this, since every
  coherent access holds it from start to finish.
- **The `dir` map itself:** `dir[base]` can insert, and two threads inserting at once is a data
  race. Needs a map mutex held only while looking an entry up.
- **The reservation table:** under snoop it's covered by `bus_mutex`; under dir and `-cC none`
  it's not. Needs its own mutex.
- **I/O:** the W6 mutex. Never held together with any memory lock.

**Proposed global order** (always acquire top to bottom, never upward):
1. coherence point: `bus_mutex` (snoop) **or** the directory entry locks, ascending granule address
   (dir)
2. per-HART cache locks, ascending HART id: the requester and every HART it will snoop, taken
   together before touching any cache. Ascending id is what prevents A-waits-for-B-waits-for-A.
3. L3
4. RAM
5. reservation table

The dir map mutex is taken and released on its own, only to find an entry, before step 1.

To be documented in README.7.md as the writeup's BUILD.md, replacing README.6.md's TODOs.

**Verification:** extend `tests/atomics_test.cpp`'s threaded section to every `-cC`/`-cL`
combination, and run the whole machine on a multi-HART program, under `-fsanitize=thread`.

**Revision (DECIDED 2026-11-20): non-coherent accesses take `bus_mutex`; the finer locks are
for `dir` only.**

*Baseline, after T1/T2:* a memory-stress section in `tests/machine_e2e_test.cpp`. Four HARTs each
run 50 iterations of: AMOADD on a shared counter, an LR/SC increment, own-slot store and reload,
a read of HART 0's slot, and a plain store to a shared word. HART 0 then checks that both
counters are 200.

| Config | Normal build | ThreadSanitizer |
|---|---|---|
| `-cL 2`/`3 -cC snoop` | correct | clean |
| `-cL 0` | wrong in 10 of 10 runs (lost AMO updates: the read and the write are separate RAM accesses) | RAM races in 3 of 3 runs |
| `-cL 1 -cC none` | correct | `ram_range_read` vs `ram_range_write` |
| `-cL 3 -cC none` | correct | shared L3 (`Cache::hit`/`range_read`/`install`/`range_write`), the reservation loop |
| `-cL 2`/`3 -cC dir` | wrong or crashed in 8 of 10 and 5 of 10 runs | `dir` map insert and rehash (the crash), `dir[…].sharers`, reservations, the shared L3 at `-cL 3` |

*Decision:*
1. **When an access is not coherent (`-cL 0` or `-cC none`), `phys_access` takes `bus_mutex` for
   the whole access, exactly as snoop does.** The condition is the existing `coherent` flag.
   - This makes `-cL 0` AMOs and LR/SC indivisible.
   - It serializes RAM, the shared L3 and the reservation table for both non-coherent modes.
   - It adds no new lock, so it adds no new deadlock risk.
   - `-cC none` results are unchanged: the private L1/L2 still go stale, as intended.
2. **Under `-cC dir` only:** accesses to different granules hold different entry locks and run
   concurrently below them, so they still need these, in this build order:
   1. **`dir` map mutex** (fixes the crash): held only to find or create an entry. Keep a
      pointer or reference to the `DirEntry` afterwards; `unordered_map` rehashing never
      invalidates references to elements.
      - It is a **leaf lock**: nothing else is ever acquired while it is held. The eviction
        lookups (`memory_system.cpp:116`, `:173`) run while the access already holds entry
        locks, so "taken before the coherence point" isn't true there. One helper that only
        locks, looks up and returns `DirEntry&` keeps it a leaf.
      - **`DirEntry::sharers` becomes `std::atomic<uint16_t>`.** Eviction clears the *victim*
        granule's bit while holding only the accessing granule's lock. Taking the victim's lock
        there could deadlock (A holds g1 and wants g2, B holds g2 and wants g1). Atomic
        `|=`/`&=` make every remaining interleaving harmless: at worst a stale bit causes one
        extra snoop that finds no line (and that snoop's cache access is step 6's race).
   2. **L3 mutex**, around each L3 operation.
   3. **RAM mutex**, inside `ram_range_read`/`ram_range_write`.
   4. **Reservation-table mutex.**
   5. **Per-HART cache locks**, ascending HART id. The stress program doesn't trigger this race
      (it needs a snoop of HART A for one granule while A accesses another), so it needs its own
      targeted test.
3. The global order is unchanged: coherence point (`bus_mutex` or the entry locks, ascending
   address) → per-HART caches (ascending id) → L3 → RAM → reservations. The `dir` map mutex is
   taken and released on its own, before the coherence point.
4. **Done when:** the e2e memory-stress section passes on the normal and ThreadSanitizer builds at
   all seven configurations (`-cL 0`; `-cL 1`/`3 -cC none`; `-cL 2`/`3` under snoop and dir).

### T4 — Audit the two-phase discipline for threads — DECIDED 2026-11-18

Single-threaded, a stage reading a value at the wrong phase still works, because the loop runs
stages in order. With threads it becomes a data race.
- Check every per-tick signal (`redirect`, `no_stall`, `mem_stall`, `fetch_stall`,
  `sfence_pending`, `csr_write_pending`) is written only on a rising edge and read only on a
  falling edge.
- Check every persistent value read on a rising edge (`mem_wait_current`, `fetch_valid`,
  `fetch_wait`, the `*_current` latches) changes only on a falling edge.
- **A known suspect:** `fetch_valid` and `fetch_wait` are both read and written by fetch's rising
  edge. That's fine while only fetch's thread touches them, but `fetch_falling_edge` also writes
  them. Same thread, different phase, so OK, but confirm no *other* stage reads them.
- Run every pipeline suite with the stages called from separate threads under
  `-fsanitize=thread` once T1 exists.

**Result (2026-11-20): clean, no code changes needed.**
- **Static audit.** Every `HartPipelineObject` field and `Hart` call in the five stage files was
  listed by stage, phase and read/write. No state is written by one stage and accessed by
  another in the same phase.
  - Per-tick signals: written on rising edges, read on falling edges.
  - `*_current` latches and `mem_wait_current`: written only on falling edges.
  - `fetch_valid`/`fetch_wait`: fetch only.
  - Shared `Hart` state:
    - PC, registers, CSRs and the branch predictor: read on rising edges, written on falling
      edges.
    - `cycle`/`instret`: fetch-only increments.
    - Park state: read-only within a phase since the park requests.
  - Fetch's and memory's rising-edge `hart.access` calls never share a tick. Every memory access
    has `memop != 0`, and fetch skips then (S4), so a HART's TLB is used by one thread at a time.
- **Instead of re-threading every pipeline suite:** a new e2e section drives these paths through
  the real threaded machine: satp write, a load through a 4 KiB page, a PTE rewrite with
  SFENCE.VMA, `cycle`, a mispredicted loop exit, load-use, MUL/DIV, and a page fault that parks
  the HART. It runs at 7 configs (`-cL 0`–`3`, snoop/dir/none, `-tlb 0`/`1`).
  - e2e: 104/104 on the single-threaded Check 7 reference, the threaded build, and two
    ThreadSanitizer runs, with no reports.

### T5 — -hz pacing — DECIDED 2026-11-18

- In the falling-phase completion function: `sleep_until(tick_start + 1/Hz)`, then record the next
  tick's start. If the host took longer than 1/Hz, don't sleep (writeup: "the slower of 1/Hz or
  the instruction speed"; too fast is never an error).
- Use `std::chrono::steady_clock` with a `duration<double>` period, so `-hz 1G` (1 ns) doesn't
  round to zero.
- Default 100 Hz means **100 ticks per second**. A test program that runs 50,000 ticks takes over
  8 minutes at the default; graders will presumably pass -hz. Nothing to decide, but test with a
  high -hz.
- **Done 2026-11-20** (`main.cpp`, `config.cpp`):
  - `period` is computed once as `duration_cast<steady_clock::duration>(duration<double>(1.0 / hz))`.
  - `next_tick` (a `steady_clock::time_point`) is taken before the threads start.
  - At the end of the falling-phase completion, unless `stop_flag` is set: `next_tick += period`,
    then `sleep_until(next_tick)` if that is still ahead, otherwise `next_tick = now()`, so the
    machine doesn't burst to catch up after a slow stretch.
  - Measured on macOS (scratch probe): resyncing loses at most about 1% against pure catch-up,
    up to 100 kHz.
  - Above 1 GHz the period rounds to 0 ns, which means unpaced.
  - `has_valid_suffix_d` (used only by `-hz`) strips one K/M/G, requires 1-10 digits, computes
    the value in `uint64_t` with decimal multipliers (the same 1000s as `change_suffix_d`), and
    rejects 0 and anything above `UINT32_MAX`. Empty values are caught earlier by the CLI and
    config parsers.
  - Bugs found on the way:
    - `-hz 0` (period = infinity, UB in `duration_cast`, caught by UBSan in a probe) and its
      `00`/`0K` forms;
    - `1.5K`/`1x` read as 1;
    - `5KK`;
    - overflow past `uint32_t` (`5G`);
    - a 1024 multiplier in the validator that rejected `4G`;
    - an uncaught `std::out_of_range` for 23 digits.
  - Result: regression clean; e2e 149/149 on the normal and ThreadSanitizer builds.
    - The run helper passes `-hz 1G` by default.
    - The T5 section times a cycle-CSR spin at 100 Hz, 1 kHz, 20 kHz and 1 kHz with 4 HARTs
      (snoop and `-cL 2 -cC dir`): never faster than N/Hz, never much slower.
    - It also checks that `-hz 1G` runs unpaced, 13 bad values give a fatal error, and five
      boundary values are accepted.

### T6 — -o output file — DECIDED 2026-11-18

- `-o -` (the default) → stdout; any other value → open that file for writing at startup (fatal
  error if it can't be opened, like every other bad switch value).
- putchar writes to it under the I/O lock; flush at termination.
- **Done 2026-11-20** (`main.cpp`): an unopened `std::ofstream` at `main`'s top level is opened
  only when `-o` is given and isn't `-`, and `sys.out` points to it; otherwise `sys.out` stays
  `&std::cout`. All three return paths flush `sys.out`, and `main` returns instead of calling
  `std::exit`, so the stream is also closed normally.
  - Bugs found on the way: the first version opened the file unconditionally (no `-o` gave a
    fatal error on every run), then `-o -` created a file literally named `-`.
  - Result: regression clean; e2e 115/115 on the normal and ThreadSanitizer builds, including
    11 `-o` checks (file, `-o -`, truncation, raw bytes, output before a fault, 8-HART order,
    an unopenable path).

### V7 — Squash younger instructions after a satp write or SFENCE.VMA (deferred from Part VI) — DECIDED 2026-11-18

Problem: instructions already fetched before a satp write or SFENCE.VMA reaches memory's falling
edge were fetched (and may have been faulted) under the old translation, and they continue.
Usually harmless, because startup code identity-maps itself before turning on paging, but a
program that changes its own code mapping would run stale instructions.

**Recommendation:**
- On memory's rising edge, when the instruction is a satp write (CSR number 0x180, a write that
  actually happens) or an SFENCE.VMA, also raise a **memory redirect** to that instruction's own
  PC + 4.
- On the falling edges it squashes IF, ID and EX (bubbles), and fetch restarts at PC + 4 under the
  new translation.
- It **outranks execute's redirect** in the same tick: execute's branch is younger, so it is
  squashed too.
- Plumbing: a separate `mem_redirect` / `mem_redirect_pc` pair (reset every tick like
  `redirect`), checked **before** `redirect` in fetch's, decode's and execute's falling edges.
- Cost: three bubbles per satp write or SFENCE.
- Rubric VII doesn't grade it. The final grading is against the writeup ("how closely you matched
  the specification"), which doesn't name it either, so this is the lowest priority item here.
- **Done 2026-11-20** (`pipeline_object.hpp`, `memory.cpp`, `fetch.cpp`, `decode.cpp`,
  `execute.cpp`):
  - `mem_redirect`/`mem_redirect_pc` are reset at the top of memory's rising edge and set (to
    the instruction's own PC + 4) for a satp write that actually happens (`csr_will_write &&
    csr_num == 0x180`, after the writability check) and for every SFENCE.VMA, `-mmu off`
    included (3 bubbles, harmless).
  - Fetch's falling edge checks `mem_redirect` **before** `redirect`: the memory-stage
    instruction is older, so its target wins.
  - Decode bubbles on `redirect || mem_redirect` (ahead of the stall checks).
  - Execute's falling edge bubbles on `is_parked() || mem_redirect` and returns before
    `update_bp`, so the squashed branch updates the predictor only when it re-executes.
  - Addition to the recommendation: `apply_hart_requests` drops `execute_pr` when `mem_redirect`
    is set. Otherwise a younger instruction whose fetch faulted under the old translation (the
    very case V7 exists for) would park the HART between the phases, before the falling edges
    squash it. Memory's own request can't conflict, since a faulting satp write returns before
    setting the redirect.
  - Bug found on the way: fetch first checked `redirect` before `mem_redirect`, so a mispredicted
    branch right behind the satp write sent fetch to the branch target. The branch was squashed
    but never re-executed, so its predictor update was lost and the target was fetched 3 ticks
    early.
  - Result: `tests/pipeline_v7_test.cpp` 200/200 (it fails 52 on the pre-V7 stages); every
    other suite unchanged; e2e 162/162 on the normal and ThreadSanitizer builds, including a
    threaded satp-remaps-the-next-code-page case at 6 configs plus `-mmu off` (the pre-V7
    binary fails all 6).

### T7 — Final submission checklist — DECIDED 2026-11-18

- **Comments:** the writeup requires every function to be explained in comments ("You must fully
  document your code through inline and block comments"). Sweep every file.
- **README.7.md:** build lines, the POSIX-header note (if W6 (a)), and the lock order (T3) as the
  BUILD.md content.
- **RUBRIC.7.md:** template from `check7/rubric/rubric.html`, filled in by you.
- **check_7.zip:** every root `.cpp`/`.hpp`, flat; verified to build and run from a clean
  directory.
- **End-to-end tests:** only `tests/demo.elf` exists today. The official test ELFs are expected the
  week of 2026-11-23 (TA answer 4). When they arrive, build the writeup's "golden-diff harness":
  run each one and diff its output and exit code against the expected results.
- **Started 2026-11-20.** First pass:
  - Comment audit (126 function definitions):
    - 7 have no comment directly above: `BranchPredictor::predict`/`update`, `fetch()`, `main`,
      `MemorySystem::byte_ranges_overlap`, `HartPipelineObject::apply_hart_requests`,
      `sign_extend`.
    - Every file has its Name/Date/Synopsis header.
  - README.7.md: Running section now documents `-o` and `-hz`; the threads/locking section is
    current.
  - RUBRIC.7.md citations against the Section 1 zip: all unchanged except `main.cpp` (88, 88-94,
    106, 118 are gone after the threading rewrite; 127-129 → 196-198, 132-136 → 201-205,
    140-142 → 209-211) and `pipeline_object.hpp` 40-49 → 41-50.
  - Found: `-mem` uses `has_valid_suffix_b`, which has the holes `-hz` had:
    - `1.5M` → 1 MiB;
    - `5MM` → 5 MiB;
    - `6G` wraps to 2 GiB (allocates it);
    - `G` crashes (uncaught `stoul`);
    - `0`/`4G` reach the ELF loader as size 0 ("Out-of-bounds entry point address").
  - `config.cpp` is clean under `-Wall`; the 6 unused-parameter warnings appear only under
    `-Wextra`.
- **Zip verified 2026-11-20** (`check7/check_7.zip`, 22:22; it replaced the Section 1 zip of
  the same name, which is on Canvas):
  - 34 files, flat, byte-identical to the root sources.
  - Builds from a clean directory with g++ and clang++ under `-Wall` with no warnings.
  - Every suite passes against it; e2e 177/177 on the g++, clang++ and ThreadSanitizer builds,
    including the new `-mem` checks (11 bad values rejected, 4 good ones accepted).
  - The `-mem` validator (`has_valid_suffix_b`) is fixed like `-hz`'s, with 1024 multipliers.
  - All 7 uncommented functions are now commented.
  - The comment at `config.cpp:123`/`:147` was fixed ("isn't 0") and the zip rebuilt (22:31).
    It was re-verified: 34 files, flat, identical to the root; clean g++/clang++ `-Wall`
    builds; every suite passes; e2e 177/177 on g++, clang++ and ThreadSanitizer.

- **Official ELFs run 2026-11-24** (17 in `tests/`, no expected-output files):
  - `tests/golden_diff.sh` compares the current machine with the single-threaded Section 1
    build (`0be1971`, the writeup's golden reference) across 10 `-cL`/`-cC`/`-tlb`/`-bp`
    configs: **190/190 identical** (stdout and exit code), no timeouts.
    - Programs without HART-parking start code run at `-harts 1`; `multihart` and
      `pipeline_multihart` at 2 and 4.
  - Results:
    - 12 print `... PASS` / `Hello, world!` with exit 0.
    - `smoke` `A`/7, `branch` `B`/9, `amo` `C`/11: each program's success path, per
      disassembly.
    - `illegal_instruction`: no output, exit 1 (parks on 0xFFFFFFFF).
    - `nothing`: exit 0.
  - At the default `-harts 4`, the single-HART programs run on every HART (none of their
    start code reads `mhartid`; `nothing.elf`'s libtinyc `_start` gives every HART the same
    stack), so output interleaves and `nothing.elf` sometimes exits in about 1 s and sometimes
    runs past 40 s.
    - ThreadSanitizer: no reports in 4 runs.
    - The variation is the same-tick memory order between HARTs, set by lock acquisition. It
      only matters when HARTs share memory without coordinating; the two multihart programs
      are identical at 2 and 4 HARTs.
  - `nothing.elf` needs about 104.6M ticks at `-cL 0` (84 s threaded with 1 HART) and about
    5.8M at the default `-cL 3`.

- **TA expected outputs 2026-11-25** (`tests/elf_outputs.txt`; the TA also edited `amo`,
  `multihart` and `nothing`, and recommends `-hz 1M`). `tests/ta_compare.py [args]` checks 38
  cases (each program at 1-3 HARTs, the pipeline_* ones at 1).
  - Defaults (`-cL 3`): 27/38. Every 1-HART case matches; 11 multi-HART cases differ.
  - `-cL 0`: 38/38.
  - The TA's multi-HART outputs are lockstep: each character repeated N times, `smoke` `AA`/`AAA`.
  - At `-cL 3` the HARTs drift apart. Same-tick accesses to the same line from different HARTs
    see each other's effects in lock-acquisition order: the first fills the shared L3 (latency
    50), and the next gets an L3 hit (12). So one HART runs ahead, and `smoke`/`branch` exit
    before the slower HART's putchar (`A` instead of `AA`).
  - `mmu`/`page` at `-cL 3` also vary between identical runs, which the writeup's determinism
    section ("If output changes between identical runs, you have a race") would flag.
  - `-cL 1`/`-cL 2` still differ for `mmu` (coherence invalidations between lockstep stores).
  - Open: ask the TA which configuration produced the table, or change same-tick latency so it
    doesn't depend on which HART locks first.

### H7 — Bus contention stalls the losing HART, deterministically (Check 6 Category H comment) — DONE 2026-11-30

Grader (Check 6, Category H, -0.5): "Since machine is single-threaded, no stall path exists for busy
bus, bus_mutex can never be found held. contention blocks entire tick loop instead of just stalling
memory stage." Threads didn't fix this: a thread that finds the bus held waits inside the same
rising edge and is served later that tick, with no stall cycle, and it sees the winner's effects.
That is also why multi-HART output at `-cL 3` didn't match `tests/elf_outputs.txt` and why
`mmu`/`page` varied between runs.

Design (validated in a scratch prototype; no code handed over):
- **D1 Fixed order.** Fetch and memory rising edges access the memory system in a fixed order:
  HART 0, then 1, … (within a HART, fetch and memory never both access on one tick, because of
  S4). Turns use C++20 `std::atomic<uint32_t>::wait`/`notify_all`, which blocks (not a spin),
  reset to 0 by the falling-phase completion. Turns are skipped when `-harts 1`. Condition
  variables also worked but were 20-30x slower at 2-3 HARTs.
- **Tick counter.** `MemorySystem` needs the current tick, advanced by the falling-phase
  completion.
- **D2 Uses the bus.** An access needs the bus when it needs a coherence transaction: a read with
  the granule in I, or a write with it in S/I. Under `dir`, the shared thing is the granule's
  directory entry. At `-cL 0` (and `-cC none` accesses that go to RAM), the RAM port.
  L1/L2 hits never contend.
- **D2a Riding along.** A request whose granules all have another HART's fill still in flight
  doesn't need the bus; it joins that fill. Without this, the loser's one-tick retry can land
  behind its own load (S4) and fall a whole RAM trip behind (`-cL 1`: 30/38 TA cases).
- **D3 Refusal.** If the bus (or the directory entry) was already used this tick by another HART,
  the access is refused with a new `busy` flag in `MemorySystemResult` and no side effects.
  - The refusal is checked under the existing locks, after the `is_write` decision and before
    any coherence work.
  - The page walk propagates a refused PTE read as a refused access.
  - Memory: bubble MEM/WB, set `mem_stall`, leave the instruction in `ex_mem_current`, and
    retry next tick. Execute must return early on the retry tick, like S2, or the operands it
    forwarded from MEM/WB on the refused tick are lost.
  - Fetch: don't set `fetch_valid`, so it stalls and retries.
  - The finished-HART check must also wait for a pending retry.
- **D4 Joining an in-flight fill.** A request that reaches L3/RAM, or needs a transaction, for a
  granule another HART is still filling finishes exactly when that fill does: latency = fill
  completion − now, **not** max(own, remaining). With max, `-cL 1` (RAM is the shared level)
  came out one tick late per line.
  - Fills are recorded per granule with their completion tick and HART, only when the access
    reached a shared level.
- **D5 Same-line stores.** These ride along like loads; the data path still runs in the fixed
  order, so the last writer is the highest id. No TA mismatch resulted.

Prototype results (default model D1-D5 + riding along + RAM port):
- `tests/ta_compare.py`: 38/38 at the defaults, `-cL 0`, `-cL 1`, `-cL 3 -cC dir`,
  `-cL 3 -cC none`; 36/38 at `-cL 2` (`malloc` 2/3 HARTs). The current machine has 27/38 at the
  defaults and 35/38 at `-cL 1`/`-cL 2`.
- Repeatability: 0 of 117 multi-HART cases vary over 8-15 runs. These cover the 11 TA programs
  at 2-4 HARTs × defaults/`-cL 2 -cC dir`/`-cL 0`, plus two same-tick store races (same line:
  always `3333`; different lines: always `0123`).
  - Without D1, the same-line race varies (`0000`/`1111`/`2222`/`3333`), as does the current
    machine at `dir` and `-cL 0`.
- The stall is real: different-line same-tick stores give 6 refusals at the defaults and 15 at
  `-cL 0`. Without riding along there are 57.
- Single-HART results identical to the current machine (105 runs: 15 ELFs × 7 configs).
- e2e 177/177 (normal and ThreadSanitizer builds); 60 ThreadSanitizer runs of the TA/race
  programs at 2-4 HARTs: 0 reports.
- Speed vs current (best of 3, 44k ticks): 1 HART same; 2-3 HARTs about 1.6x; 4 HARTs about 4x
  (20 threads on this machine's cores).

**Implemented 2026-11-30** (user):
- API: `Machine::set_tick` → `MemorySystem::set_tick`, called from the falling-phase completion
  every tick; `MemorySystemResult::busy`.
- Turns: `std::atomic<uint32_t>` with `wait`/`notify_all` around the fetch/memory rising-edge
  calls in the worker, skipped at `-harts 1`.
- Fills map `fills_records` under the leaf `fills_mutex`; bus-use fields on `MemorySystem` (snoop
  / `-cL 0` port, under `bus_mutex`) and `DirEntry` (under its `dir_lock`).
- Bugs found on the way:
  - `set_tick` only advanced the tick with more than one HART;
  - the record pass first never created a record, used `tick - latency`, then negated the join
    test with "and" instead of "or";
  - `needs_bus` was overwritten per granule;
  - `riding` was first always true, then inverted;
  - two `-Wshadow` and one `-Wlogical-op-parentheses` warnings.
- Tests:
  - `tests/bus_contention_test.cpp` 91/91, `tests/pipeline_contention_test.cpp` 42/42, e2e H7
    section (store races `3333`/`0123` at 6 configs; 66 official multi-HART cases repeat
    exactly over 5 runs).
  - `tests/ta_compare.py` 38/38 at the defaults (36/38 at `-cL 2`).
  - Golden diff 190/190.
  - Older suites that drive several HARTs now advance the tick:
    - `syscall_*` give each HART its own slot per harness tick, `t*1000 + id*100`, because
      with their 1-cycle RAM HART 0 would otherwise win the `-cL 0` port every tick;
    - `coherency` advances 1000 per helper access;
    - `memory_system` and `mmu` add `set_tick` before the multi-HART accesses.
  - `tests/regress.sh` (new, durable) runs everything.
- Note: fixed-priority arbitration could starve a higher id only if a lower id used the bus
  every tick. With RAM at 50 cycles and L1/L2 hits never contending, that can't happen in the
  real machine.

### B8 — Section 2 build order — DECIDED 2026-11-20

**Step 0: safety first.** Freeze the Section 1 submission before starting:
- build `check_7.zip` from the current sources and verify it;
- commit it;
- do Section 2 on a branch.

A half-finished threading pass must never be the only copy of a working Check 7.

The steps, riskiest first. Every step keeps all suites green before the next one starts.

1. **Park requests** (T1 addendum): the per-HART prerequisite for threads. Includes a both-orders
   test where memory's reason wins. **Done 2026-11-20** (`tests/pipeline_park_test.cpp`).
2. **T1 + T2:** threads, the barrier and its completion function, the stop flag, joins.
   - Verify with end-to-end tests under a ThreadSanitizer build at `-cC snoop`: determinism over
     repeated runs, and exit/all-stopped/faulted runs with timeouts.
   - **Done 2026-11-20.** e2e (39 checks, including 8-HART determinism over 11 runs and every way
     of ending at 16 HARTs) passes on the g++, clang++ and ThreadSanitizer builds.
   - **TSan on macOS needs a test-only barrier.** libc++'s `std::barrier` synchronizes inside the
     uninstrumented `libc++.dylib`, so ThreadSanitizer reports false races on everything the
     barrier orders. This was reproduced with a 15-line program.
     - `tests/tsan_barrier/barrier` is a mutex/condition-variable stand-in, used only with
       `-Itests/tsan_barrier` on TSan builds.
     - A negative control confirms it still reports real races.
3. **T3 locks**, each verified under ThreadSanitizer. Revised 2026-11-20; see "Revision" under T3:
   1. `bus_mutex` for non-coherent accesses (covers `-cL 0` and `-cC none`). **Done 2026-11-20**:
      all `-cL 0` and `-cC none` stress configurations are correct and ThreadSanitizer-clean;
      `-cL 0 -cC dir`/`none` were added to the stress section;
   2. `dir` map mutex. **Done 2026-11-20** (`map_mutex` and the `dir_map_access` helper,
      `sharers` atomic). `dir` no longer crashes or gives wrong counters (66/66 e2e, 5 runs);
      the `__hash_table` races are gone;
   3. L3 mutex;
   4. RAM mutex;
   5. reservation-table mutex. **3–5 done 2026-11-20:**
      - `l3_mutex` is a function-scope `unique_lock` with `std::defer_lock` in `range_read` and
        `range_write`, locked only at level 3.
      - `ram_mutex` is locked inside `ram_range_read`/`ram_range_write`.
      - `reservation_mutex` covers the `is_write` decision, and separately the LR/SC update plus
        the scan of other HARTs.
      - Result: every memory-stress configuration passes on the normal and ThreadSanitizer builds.
      - Bugs hit along the way, as a record for the README locking section:
        - an `if`-scoped `lock_guard` releases immediately;
        - a `unique_lock` built without `defer_lock` locks at every level, so the recursion
          deadlocks on itself.
   6. per-HART cache locks under `-cC dir` (the hardest). **Done 2026-11-20:**
      - `cache_mutexes` has one mutex per HART, sized in the initializer list.
      - Under `dir` + coherent, after both entry locks, the mask = own bit | each granule's
        `sharers`; those HARTs' mutexes are locked in ascending id into a function-scope vector
        of `unique_lock`s.
      - The race it fixes: a snooper writing a target's L1/L2 while the target reads them under
        another granule's lock (`Cache::get_state`/`hit`). It was seen in about 1 in 4 TSan runs
        of the memory-stress section at `-cL 3 -cC dir`; the snoop-while-busy e2e section never
        triggered it.
      - Result: regression clean, e2e 74/74, six ThreadSanitizer e2e runs with no reports.
      - **T3 code complete.** Remaining: replace README.7.md's lock TODOs with the global order.

   Steps 3–6 are needed under `dir` only. Then replace README.7.md's lock TODOs with the global
   order.
4. **T4:** the remaining two-phase audit. Run every pipeline suite and multi-HART end-to-end runs
   under ThreadSanitizer at every `-cL`/`-cC`. **Done 2026-11-20:** clean, no code changes (see T4).
5. **T6, `-o`:** small and independent. **Done 2026-11-20** (see T6).
6. **T5, `-hz`:** goes into the falling-phase completion function, so after T1. **Done 2026-11-20** (see T5).
7. **V7:** optional, lowest priority. Skip it if time is short. **Done 2026-11-20** (see V7).
8. **T7:**
   - comment sweep;
   - README.7.md / RUBRIC.7.md;
   - verify the zip;
   - the golden-diff harness once the official ELFs arrive (week of 2026-11-23).

---

## Questions for the TA / instructor

* ~~**Q1 — start_hart ABI.**~~ **Resolved 2026-11-18:** the writeup's ABI (see "TA answers").
* ~~**Q2 — stop_hart target.**~~ **Resolved 2026-11-18:** no parameters, stops the caller.
* ~~**Q3 — exit code when every HART has stopped.**~~ **Resolved 2026-11-18:** exit → a0; all
  stopped → 0; all faulted → 1.
* ~~**Q4 — test programs.**~~ **Resolved 2026-11-18:** coming the week of 2026-11-23.
* ~~**M5 / Q5 — cache and RAM latencies.**~~ **Resolved 2026-11-18:** not required to simulate.
* **Q6 (optional) — mixed termination.** If some HARTs stopped with stop_hart and the rest parked
  on faults, what exit code? Proposed in W10: 1 if any HART faulted, otherwise 0.
