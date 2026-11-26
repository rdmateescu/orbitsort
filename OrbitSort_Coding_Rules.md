# OrbitSort Refactoring Rules

Use this note when continuing the OrbitSort code refactoring.

## 1. Goal and scope

- This is a readability refactor, not an algorithm redesign.
- Preserve the original OrbitSort idea, circular pairing, and rotating adjacent-pair comparisons.
- Preserve the existing phase logic, stopping conditions, error codes, and output behavior.
- Keep the sequential and OpenMP implementations functionally equivalent.
- Do not add a new sorting strategy, architecture, or unnecessary abstractions.

## 2. C style and control flow

- Follow the straightforward C style and formatting already used in the source. Do not introduce C++ features, clever expressions, or unnecessary helpers.
- Keep the existing validation and error-checking order.
- Store failures in `error_code`; only continue a step or loop while the error code is `ORBITSORT_SUCCESS`.
- Do not use early exits. On failure, stop further sorting or validation work, but still flow through the function's exit log and its single return at the end.
- Keep the code easy to follow. Reduce nesting only when it does not obscure the established step-by-step structure.

## 3. KISS and SEC

**KISS** means **Keep It Simple, Stupid**. Use direct, familiar C control flow. Avoid clever shortcuts, unnecessary abstractions, and changes that make the algorithm harder to explain.

**SEC** means **Self-Explanatory Code**. Use clear names and explicit steps so the code communicates what it does. Comments should explain the algorithm and non-obvious decisions, and the complete source should be usable to present OrbitSort.

### Algorithm integrity

- Do not change an agreed algorithm rule without discussing it first.
- Do not introduce assumptions to resolve ambiguities. Identify them and ask for clarification.
- Distinguish between an implementation detail and an algorithmic decision.
- The code must implement the agreed algorithm, not silently redefine it for convenience.

## 4. Validation and avoiding redundant checks

- Validate each input or condition at the function responsible for establishing its validity.
- Do not repeat checks whose guarantees have already been established by an earlier function or processing step.
- Trust documented preconditions and validated outputs.
- Do not add defensive checks merely because a pointer, index, capacity, or invariant could theoretically be invalid.
- Before adding a check, identify the specific risk it protects against and determine whether that risk has already been eliminated.
- Keep checks that protect against genuinely new risks introduced by the current operation.
- Do not revalidate an invariant that the algorithm and preceding operations guarantee.
- Document important preconditions and inter-function guarantees so that subsequent functions can rely on them.
- A check is justified when the current function receives an input it is responsible for validating, or when its operation introduces a new possibility of failure.
- Do not confuse thorough validation with repeatedly checking the same condition. The objective is to validate correctly, not to maximize the number of checks.

### Existing validation during refactoring

- Preserve the existing validation logic during a readability refactor.
- Do not introduce additional redundant checks.
- If an existing check is identified as redundant, discuss its removal before changing it.
- Any change to validation order or responsibility must have a clear justification.

## 5. Logging and comments

- Keep each function's entry log near the beginning and its matching exit log immediately before the return.
- Pass a plain-language exit reason to every `log_function_exit()` call. State the successful stopping condition or the failure that stopped the function; do not use a generic message such as "Function exited."
- Preserve existing log levels, function names, and non-exit messages. Exit messages must explain the successful stopping condition or the failure reason.
- Cast intentionally ignored logging results to `(void)`, as in the source.
- Comments must be "stupid-proof": use plain, explicit language that a beginner can understand without relying on prior conversations or unstated context.
- Make the complete source readable as a presentation of the OrbitSort algorithm. Explain what each stage does, why it is needed, and how it relates to the algorithm.
- Preserve and improve the function documentation blocks and numbered `STEP` comments. Explain non-obvious details such as circular pair selection, wrap-around handling, phase updates, stopping conditions, error handling, and OpenMP synchronization where they occur.
- Keep comments accurate and aligned with the code. Do not remove useful explanation just to shorten the code.

### Function logging sequence

**Entry log**
- Identifies only that execution has entered the function.
- Must not inspect or dereference received parameters.

**Parameter log**
- Occurs after the relevant pointer validation and before performing the operation.
- Records the received parameters using safe representations.
- Must not be omitted merely because the entry log already identifies the function.

**Exit log**
- Immediately before the single return.
- Reports the actual outcome.

### Parameter logging rules

- Log pointer addresses, not the contents of potentially invalid pointers.
- Log array capacities, collection sizes and element counts rather than dumping entire collections.
- For structures, log only fields relevant to the function.
- Never dereference a pointer solely to produce a diagnostic message.
- Keep parameter logs concise and useful.
- Logging must not introduce a new risk or overwrite the original operation error when reporting a diagnostic failure.

### Pointer validation conventions

- Immediately before every `validate_required_pointers()` call, log the validation operation and list exactly the pointers being checked.
- `validate_required_pointers()` accepts exactly two pointers.
- Validate any additional required pointers individually using `validate_required_pointer()`.
- Do not repeat pointer validation when validity is already guaranteed by a documented precondition.

## 6. Refactoring workflow

- Preserve the original OrbitSort algorithm and behavior. Small interface changes are allowed when needed to share support functions with `orbitsort_refactored.c`.
- Put shared error codes, log-level types, and helper declarations in `orbitsort_internal.h`. Implement logging in `orbitsort_logging.c`. Do not include one `.c` file from another.
- Keep helpers private with `static` unless another source file must call them. Declare shared functions in the appropriate internal header.
- Put the six refactored functions in `orbitsort_refactored.c`.
- Work one function at a time: show the proposed revision, explain its changes, and wait for approval before moving to the next function.
- Finish the six-function refactor before reorganizing other code.

### Testing

- Keep the original OrbitSort tests as regression tests.
- Add tests for each new algorithmic rule before optimizing it.
- Test sequential and OpenMP implementations independently.
- Include boundary cases, duplicates, negative values, extreme integer values, and odd/even active-vector lengths.
- Test memory allocation failures where practical.
- Performance comparisons must use identical input data and conditions.
- Test both the expected output and preservation of all original values.

### Incremental development

- Discuss the proposed design before implementation.
- Work incrementally, one function at a time.
- Explain each proposed change and its consequences.
- Wait for approval before proceeding.
- Do not optimize code until its correctness has been established.

## 7. Algorithm and implementation integrity

### Data integrity

- Preserve all original values. No operation, including a merge, may lose, duplicate or alter a value.
- Every operation that changes the structure of the active vector must preserve the correspondence between its elements and their original values.
- Keep the distinction between the number of active elements and the total number of original values.

### Sequential and OpenMP equivalence

- Sequential and OpenMP implementations must follow the same algorithmic rules and produce equivalent results.
- A phase must finish completely before its results are applied and the next phase begins.
- No thread may access an element through an index made invalid by a merge or compaction.
- Shared data must have clearly defined ownership and synchronization.
- Avoid unnecessary critical sections and synchronization, but never at the expense of correctness.
- Variables modified by parallel workers must have clearly defined ownership and appropriate scope. Do not accidentally share loop-local or worker-specific state.

## 8. Memory management

### Allocation and memory safety

- Every allocation must have a clearly defined owner and lifetime.
- Check allocation failures and handle them through the established error-handling pattern.
- Avoid unnecessary copying and memory movement.
- Release all allocated memory on both success and failure paths.
- Check size calculations for integer overflow before allocating memory, including multiplication and addition used to calculate allocation sizes.
