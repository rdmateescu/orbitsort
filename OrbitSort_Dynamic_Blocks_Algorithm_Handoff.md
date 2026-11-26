# OrbitSort Dynamic Blocks
## Algorithm Understanding and Next-Session Handoff

**Date:** 26 November 2026  
**Purpose:** Preserve the agreed algorithm rules, completed implementation, and next steps so work can resume without re-deriving the design.

---

## 1. Core model

- The outer collection is the **vectorlist** (the `BlockVector` in the current implementation).
- Each block is a **blocklist** containing integer nodes.
- Each blocklist is internally sorted in ascending order.
- Every integer node belongs to exactly one blocklist.
- `minDiff` defines the membership constraint for integers within a block. Its origin is irrelevant to the merge operation: the value currently supplied by the user is the value that governs eligibility.

## 2. Pair-processing rules

For each assigned pair of blocks:

1. Attempt a merge first.
2. The larger block is the destination and survives.
3. If both blocks have equal size, the first pair member is the destination and survives.
4. The surviving block remains in its original `BlockVector` slot.
5. If the merge succeeds, the source block is empty. Remove and free that source block.
6. If no merge occurs and both blocks remain, compare their post-merge order and exchange their `BlockVector` slots when required.

### Atomic merge invariant

For valid blocks, the membership invariant guarantees an all-or-nothing result:

- either every integer in the source block is eligible and the entire source block is transferred;
- or no integer in the source block is eligible and nothing is transferred.

A partial merge cannot occur for a valid pair.

`merge_blocklists()` currently checks eligibility node by node. That implementation is acceptable because the algorithm guarantees the all-or-nothing invariant for valid blocks. **Do not add preflight or rollback logic merely to handle a state that valid blocks cannot produce.**

## 3. Responsibilities and concurrency

### Worker: `process_one_pair()`

- Processes only its assigned pair.
- Attempts merge before compare-exchange.
- Selects the larger block as the destination; on equal sizes, retains the first pair member.
- Keeps the surviving block in its original `BlockVector` slot.
- Removes and frees the source block after a successful merge.
- Reports whether a merge or swap occurred.
- Reports execution success or failure.
- **Must not update `active_count`.**

### Coordinator

- Resets phase results before starting a phase.
- Preserves pair assignments while resetting results.
- Assigns pairs and starts processing.
- Collects worker results after workers finish.
- Updates `active_count` centrally when source blocks have been removed.
- Manages the rotation cursor.
- Evaluates the stopping conditions.
- Reconstructs the final sorted output.

Pairs must remain independent during worker processing.

### Phase result functions

- `reset_phase_results()` clears previous swap, merge, and execution-status results while preserving pair assignments.
- `collect_phase_results()` gathers worker outcomes after processing, counts successful merges and swaps, reports worker failures, and updates the coordinator-owned `active_count`.

## 4. Phase coordination and termination

The following implementation work has been completed:

1. **`process_one_pair()`**
   - Processes one assigned pair.
   - Attempts merge first.
   - If both blocks remain, compares their post-merge order and swaps their `BlockVector` slots if needed.
   - Does not update `active_count`.

2. **`reset_phase_results()`**
   - Clears swap, merge, and execution-status results before each phase.
   - Preserves pair assignments.

3. **`collect_phase_results()`**
   - Collects worker outcomes after processing finishes.
   - Counts successful merges and swaps.
   - Updates `active_count` centrally when source blocks have been removed.
   - Keeps successful no-swap execution distinct from worker failure.

4. **`evaluate_termination()`**
   - Evaluates sorting completion using the number of active blocks at the beginning of the phase.
   - If a phase starts with exactly two active blocks, that phase is the final phase. Sorting is complete after it has been processed, regardless of whether a swap occurred.
   - If a phase starts with more than two active blocks, apply the consecutive-no-swap rule:
     - Odd active-block count: stop after three consecutive phases without swaps.
     - Even active-block count: stop after two consecutive phases without swaps.
   - A merge without a swap counts as a no-swap phase.
   - Any swap resets the consecutive-no-swap counter.
   - The two-block final-phase rule takes precedence over the parity rule.

5. **`run_dynamic_until_sorted()`**
   - Acts as the main sorting coordinator.
   - Initializes resources and prepares each phase.
   - Resets phase results, assigns pairs, and starts worker processing.
   - Collects phase outcomes and updates coordinator-owned state.
   - Manages cursor relocation and rotation policy.
   - Evaluates termination after each processed phase.
   - Reconstructs the final sorted output.
   - Performs resource cleanup and reports the final execution status.

## 5. Rotation cursor rules

Cursor handling consists of two separate decisions, applied in this order.

### 5.1 Keep the cursor with the surviving block

- `assign_phase_pairs()` assigns the pair containing the current rotation cursor first.
- Therefore, `thread_results[0]` represents the cursor pair.
- If that pair merges, the cursor is relocated to the surviving block's original `BlockVector` slot.
- This relocation is mandatory and independent of the selected rotation policy.
- The surviving block stays in its original slot; the cursor follows it.

### 5.2 Apply the rotation policy

After any required survivor relocation, apply the independent rotation policy:

- If at least one merge occurred during the phase:
  - Policy `0`: stay at the current cursor position.
  - Policy `1`: advance to the next active block.
- If no merge occurred, advance to the next active block normally.

If the cursor pair merges and policy `1` is selected, first relocate the cursor to the survivor, then advance from that survivor.

## 6. Important implementation boundaries

- `merge_blocklists()`, `compare_exchange_blocks()`, `assign_phase_pairs()`, and `reconstruct_sorted_output()` were already implemented before the current phase-coordination work.
- `compare_exchange_blocks()` exchanges slots when the first block's first value is greater than the second block's last value. It handles wholly reversed/disjoint block ranges; merge-first processing is therefore important for overlapping ranges.
- `minDiff` is a user-supplied operational constraint. Do not assume it is the mathematically correct minimum gap, and do not silently replace it with a recalculated value.
- The worker must not change the coordinator-owned `active_count`.
- A successful phase with no swap is not an error.
- Do not repeat validations whose guarantees have already been established by an earlier function or step. Validate new inputs and risks that belong to the current function; trust documented preconditions and validated outputs.
- Parameter logs must be concise and safe: log pointer addresses rather than dereferencing potentially invalid pointers, and log useful sizes/counts rather than dumping entire collections.
- Function-entry logging identifies entry only. Parameter logging occurs after the relevant pointer validation and before the operation. Function-exit logging reports the actual outcome.
- Immediately before each `validate_required_pointers()` call, log the exact pointers being validated. That helper accepts exactly two pointers; validate additional pointers individually.

## 7. Build status and next work

- The main Dynamic Blocks coordinator and phase-processing implementation are in place.
- The code compiled successfully after correcting the OpenMP loop index to use a signed integral type, as required by the MSVC OpenMP implementation.
- **Compilation is confirmed. Sorting correctness across the full set of scenarios has not yet been confirmed.**

### Next stage: testing and validation

Exercise the implementation against the agreed scenarios, including:

- both rotation policies;
- odd and even active-block counts;
- successful merges and phases with no merges;
- phases with swaps and phases without swaps;
- cursor-pair merges, including both rotation policies;
- the final phase that starts with exactly two active blocks;
- the odd/even consecutive-no-swap termination thresholds;
- single-block input and other boundary cases already supported by the public interface.

When a test exposes a failure, investigate that specific behavior before making unrelated changes.

## 8. Working protocol

- Review the existing implementation before proposing changes.
- Work on **one function or issue at a time**.
- Before editing a function, show the complete proposed function, including comments.
- Wait for explicit approval before making the edit.
- Do not introduce unrelated refactoring or architecture changes.
- Do not run tests unless explicitly requested.
- Keep explanations precise and distinguish confirmed behavior from assumptions or unverified behavior.

---

## Immediate next step

Begin the testing and validation stage. Do not assume the algorithm is correct merely because the implementation compiles. Record each test scenario, its expected result, its actual result, and any discrepancy before proposing a fix.
