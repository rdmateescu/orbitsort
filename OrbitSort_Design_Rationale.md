# OrbitSort: Design Rationale and Development History

**Working document**  
**Project:** OrbitSort  
**Document purpose:** Preserve the algorithm's motivation, design decisions, technical reasoning, experimental evidence, mathematical investigation, and development history for a future technical article.

---

## 1. Why OrbitSort was conceived

The original motivation behind OrbitSort was a dissatisfaction with the way conventional linear sorting algorithms treat the beginning and end of a vector.

In a conventional linear arrangement, the first and last elements are not considered neighbours. An element located at the end of the vector cannot be compared directly with the element at the beginning, even though these are the two endpoints of the same sequence.

This creates an artificial boundary in the comparison topology.

The design question was straightforward:

**Why should the first and last elements be excluded from direct comparison when the objective is to sort the entire vector?**

The circular structure was introduced to eliminate that artificial boundary.

The last element becomes a neighbour of the first for comparison purposes. This allows the algorithm to include the wraparound pair `(last, first)` in its comparison schedule.

There was also a practical motivation: an element positioned at one end of a linear vector may need to travel through successive exchanges to reach its correct position near the other end. Circular pairing introduces another route for elements to move through the sequence.

It does not eliminate all element movement through intermediate positions, but it changes the available comparison paths.

The important distinction is:

- The **comparison topology** is circular.
- The **sorting objective** remains a conventional ascending linear vector.

OrbitSort does not attempt to produce a circularly sorted sequence. It uses circular connectivity to sort an ordinary linear sequence.

This distinction is central to the algorithm's identity.

## 2. The central design concept

OrbitSort is a circular compare-exchange sorting algorithm based on rotating adjacent pairings.

Its principal characteristics are:

1. The elements are considered to form a circular arrangement.
2. Each phase groups neighbouring elements into disjoint pairs.
3. Each pair undergoes a compare-exchange operation.
4. The pairing orientation rotates between phases.
5. The last and first elements can form a comparison pair.
6. Odd-length vectors leave one element unpaired in each phase.
7. The unpaired position changes as the pairing rotates.
8. Termination depends on consecutive phases without exchanges.

The algorithm retains the familiar compare-exchange principle associated with bubble sorting and odd-even transposition sorting, but applies it through a rotating circular pairing schedule.

The design should therefore be discussed in the context of existing compare-exchange sorting methods rather than presented as an entirely unrelated sorting paradigm.

## 3. Pairing and rotation

### 3.1 Even-length vectors

For an even number of elements, every element participates in every phase.

The pairing orientation alternates.

For example, with six elements:

**Phase A**

`(0,1)  (2,3)  (4,5)`

**Phase B**

`(1,2)  (3,4)  (5,0)`

The second phase includes the wraparound pair `(5,0)`.

Together, the two pairing orientations cover every neighbouring edge of the circle.

The pairing then returns to the first orientation after another rotation.

### 3.2 Odd-length vectors

Odd-length vectors require a different treatment.

Since an odd number of elements cannot be divided entirely into pairs, one element remains unpaired in each phase.

For a vector of length five:

**Phase 1**

`(0,1)  (2,3)  (4)` 

**Phase 2**

`(0)  (1,2)  (3,4)`

**Phase 3**

`(0,4)  (1)  (2,3)`

The unpaired element changes position as the pairing orientation rotates.

This is not an auxiliary element added to the vector. It is an existing vector element that simply does not participate in that particular phase.

The rotation ensures that the element is included in subsequent comparisons.

This rotating-orphan mechanism is one of the important features to examine when comparing OrbitSort with existing circular sorting methods.

## 4. Compare-exchange behaviour

Each selected pair is processed using compare-exchange.

The smaller value is placed at the lower vector index and the larger value at the higher vector index.

For ordinary neighbouring elements, this corresponds to the usual ascending compare-exchange operation.

For the wraparound pair, the smaller value is placed at index zero and the larger value at the final index.

This is important.

Although the pairing topology is circular, the comparison direction preserves the conventional ascending order of the original vector.

The wraparound comparison is therefore not an instruction to sort the values in circular order. It is an additional comparison between the two endpoints.

The implementation also canonicalizes the index order in `compare_exchange()` so that the lower index receives the smaller value.

## 5. Termination strategy

OrbitSort uses different stopping conditions depending on vector length.

| Vector length | Required consecutive phases without exchanges |
|---|---:|
| Even | 2 |
| Odd | 3 |

The reasoning is based on the pairing rotation.

For an even vector, two consecutive phases cover all circular neighbouring edges.

For an odd vector, three consecutive phases cover all circular neighbouring edges because the unpaired position must rotate.

If all required phases complete without an exchange, every ordinary adjacent pair has already been examined and found to be in ascending order.

Consequently, the vector is sorted.

The wraparound pair is also checked, but the final sorting objective remains linear ascending order.

The stopping counter is therefore not simply a performance optimization. It is connected to the structure of the pairing schedule.

## 6. Mathematical investigation: inversion count

On 12 November 2026, a mathematical investigation into OrbitSort's termination was started.

The proposed approach uses the number of inversions in the vector.

An inversion is a pair of elements appearing in the wrong ascending order.

For example:

`[4, 1, 3, 2]`

The inversions are:

- `(4,1)`
- `(4,3)`
- `(4,2)`
- `(3,2)`

Therefore, the inversion count is:

`I = 4`

For a vector of length `n`, the inversion count is a non-negative integer bounded by:

`0 <= I <= n(n-1)/2`

A sorted vector has an inversion count of zero.

### 6.1 The proposed first lemma

The first lemma to establish is:

**A phase containing compare-exchange operations cannot increase the inversion count. A phase containing at least one exchange must strictly decrease it.**

For ordinary adjacent pairs, exchanging an inverted pair removes exactly one inversion.

For the wraparound pair, consider:

`[a, x1, x2, ..., xk, b]`

where `a > b`.

After the endpoint exchange:

`[b, x1, x2, ..., xk, a]`

The inversion between `a` and `b` disappears.

For each interior value strictly between `b` and `a`, two additional inversions disappear. Interior values outside that interval do not change their total inversion contribution involving the endpoints.

If there are `m` interior values strictly between `b` and `a`, the reduction caused by the wraparound exchange is:

`1 + 2m`

This gives a useful mathematical basis for examining the wraparound operation.

The remaining detail is to demonstrate formally that the simultaneous exchanges in a phase can be treated together without introducing compensating inversions.

Because the selected pairs form a matching, their positions are disjoint. The contribution of each ordinary adjacent exchange and the endpoint exchange can be analysed separately, taking care to account for their combined effect.

**Status:** Promising mathematical argument. A complete formal derivation should be included in the eventual article.

### 6.2 The proposed second lemma

The second lemma concerns the pairing schedule.

**If the required number of consecutive phases contains no exchanges, the vector must be sorted.**

For even vectors, two consecutive pairing orientations cover all neighbouring edges.

For odd vectors, three consecutive orientations cover all neighbouring edges because the orphan rotates.

If no exchange occurs in any of those phases, every ordinary adjacent pair satisfies:

`a[i] <= a[i+1]`

for all valid adjacent indices.

That is precisely the ascending-order condition for the linear vector.

**Status:** The pairing argument has been examined using the actual rotation pattern. It should be formalized for arbitrary even and odd vector lengths, including the smallest cases.

### 6.3 The proposed termination argument

If the first two lemmas are established rigorously, the termination proof follows.

1. The inversion count is a non-negative integer.
2. Every phase containing exchanges strictly decreases that count.
3. Therefore, infinitely many exchange-containing phases are impossible.
4. If the algorithm continues without terminating, it must eventually accumulate the required consecutive exchange-free phases.
5. Those phases establish that the vector is sorted.

The resulting conclusion would be:

**OrbitSort terminates for every finite input vector.**

This is the intended mathematical proof, not yet a formally completed proof.

The experimental cycle-detection results described later provide additional evidence, but they do not replace this proof.

## 7. Experimental validation

The implementation has undergone several test campaigns using `qsort()` as an independent reference implementation.

The comparison function uses relational comparisons rather than subtraction:

`(x > y) - (x < y)`

This avoids integer overflow in the reference comparator, including when testing `INT_MIN` and `INT_MAX`.

### 7.1 Existing randomized correctness tests

A randomized test group performs:

- Vector lengths from 1 through 64.
- 50 randomized rounds per length.
- 3,200 total vectors.
- Mostly values between -10 and 10.
- A 25% chance of introducing `INT_MIN` or `INT_MAX`.
- Comparisons against `qsort()`.

Additional patterns include:

- Ascending vectors.
- Descending vectors.
- All-equal vectors.
- Organ-pipe vectors.

These tests passed.

### 7.2 Five-part test campaign

The planned test campaign was completed on 12 November 2026.

| Test | Description | Result |
|---|---|---|
| 1 | Exhaustive small vectors | PASS |
| 2 | Integer boundary combinations | PASS |
| 3 | Small vector boundary cases | PASS |
| 4 | Thread-count consistency | PASS |
| 5 | Termination and cycle detection | PASS |

#### Test 1: Exhaustive small vectors

Every possible vector of lengths 1 through 8 was generated using the alphabet:

`{-1, 0, 1}`

The total number of vectors was:

`3^1 + 3^2 + ... + 3^8 = 9,840`

Results:

- Tested: 9,840
- Passed: 9,840
- Failed: 0

This test covers duplicates, all small arrangements, odd and even lengths, and the rotating orphan mechanism.

#### Test 2: Integer boundary combinations

The test alphabet was:

`{INT_MIN, -1, 0, 1, INT_MAX}`

All vectors of lengths 1 through 6 were generated.

Total:

`5^1 + 5^2 + ... + 5^6 = 19,530`

Results:

- Tested: 19,530
- Passed: 19,530
- Failed: 0

This specifically examines comparison correctness at the integer boundaries.

#### Test 3: Small vector boundary cases

Explicit cases cover lengths 1 through 6.

The test campaign includes the special behaviour of very short vectors, odd-length orphan handling, wraparound comparisons and termination phase counts.

The existing fixed-case and phase-count groups were accepted as covering this test.

#### Test 4: Thread-count consistency

The implementation was tested with different OpenMP thread counts:

- 1 thread
- 2 threads
- 4 threads
- 8 threads

The purpose was to examine whether parallel execution changes the sorting result.

The thread-count consistency tests were accepted as complete.

#### Test 5: Termination and cycle detection

A separate test-only function, `run_until_sorted_test()`, was used.

The original production function, `run_until_sorted()`, was not replaced or modified for this test.

The test-only implementation tracked the complete relevant state:

- Vector contents.
- Pairing rotation offset.
- Consecutive zero-swap counter.

It also included a maximum-phase watchdog.

A separate test group generated the same 9,840 ternary vectors used in Test 1.

Results:

- Tested: 9,840
- Passed: 9,840
- Failed: 0
- Repeated non-terminal states detected: 0
- Process exit code: 0

This is experimental evidence that no repeated non-terminal state occurred in the tested vectors.

It does not establish universal termination for every possible vector. That remains the purpose of the mathematical investigation.

## 8. Performance observations

OrbitSort has been benchmarked on both a virtual machine and the physical development computer.

The principal performance observations so far are:

- Ascending and all-equal vectors terminate very quickly.
- Descending and organ-pipe vectors require substantially more phases.
- Increasing the OpenMP thread count improves execution time in many cases.
- Parallel execution does not change the underlying asymptotic amount of sorting work.

### 8.1 Virtual machine: n = 1,000

Median execution times in milliseconds:

| Pattern | 1 thread | 2 threads | 4 threads | 8 threads |
|---|---:|---:|---:|---:|
| Ascending | 0.0618 | 0.0343 | 0.0207 | 0.0290 |
| Descending | 79.6190 | 48.9604 | 26.0290 | 33.0696 |
| All equal | 0.0619 | 0.0345 | 0.0350 | 0.0299 |
| Organ pipe | 54.9529 | 34.3988 | 25.3710 | 28.0161 |

### 8.2 Physical computer: n = 1,000

The physical computer reported:

- Motherboard: ASUS Prime B550-Plus
- Processor: AMD Ryzen 7 5700X
- Graphics card: AMD Radeon HD 6570
- Available logical processors: 16

At 16 OpenMP threads:

| Pattern | Phases | Median time |
|---|---:|---:|
| Ascending | 2 | 0.0341 ms |
| Descending | 1,001 | 16.0884 ms |
| All equal | 2 | 0.0207 ms |
| Organ pipe | 999 | 15.0812 ms |

### 8.3 Virtual machine: n = 10,000

Median execution times in milliseconds:

| Pattern | 1 thread | 2 threads | 4 threads | 8 threads |
|---|---:|---:|---:|---:|
| Ascending | 0.6264 | 0.3303 | 0.1582 | 0.1774 |
| Descending | 7,580.6830 | 4,038.8864 | 2,159.5720 | 1,763.8815 |
| All equal | 0.6240 | 0.3896 | 0.1575 | 0.1501 |
| Organ pipe | 5,386.5739 | 3,316.4929 | 1,873.6253 | 1,526.1324 |

### 8.4 Virtual machine: n = 50,000

At four threads:

| Pattern | Phases | Median time |
|---|---:|---:|
| Ascending | 2 | 0.8247 ms |
| Descending | 50,001 | 55,981.3138 ms |
| All equal | 2 | 0.7915 ms |
| Organ pipe | 49,999 | 48,319.2989 ms |

### 8.5 Preliminary complexity observation

Increasing the vector length from 10,000 to 50,000 at four threads increased the measured execution time approximately:

- 25.92 times for descending vectors.
- 25.80 times for organ-pipe vectors.

The vector length increased by a factor of five.

This is consistent with quadratic work for these input patterns.

It is important not to confuse the number of phases with total computational complexity.

A phase can involve approximately `n/2` compare-exchange operations. Consequently, a linear number of phases can still produce quadratic total work.

The fast completion of already sorted and all-equal vectors demonstrates adaptive behaviour: the algorithm does not always perform the maximum number of phases.

These measurements are preliminary experimental observations, not a complete complexity analysis or a comparison establishing superiority over established sorting algorithms.

## 9. Relationship to existing algorithms and prior art

OrbitSort should be discussed in the context of bubble sort, odd-even transposition sorting and circular compare-exchange networks.

### 9.1 Bubble sort and odd-even transposition sorting

OrbitSort uses the compare-exchange principle familiar from bubble sorting.

Its alternating pairing structure also has a close relationship with odd-even transposition sorting.

The circular pairing schedule is not, by itself, sufficient to establish algorithmic novelty.

In particular, the even-length circular pairing schedule resembles the ring-based odd-even transposition arrangement described in:

Grama et al., *Introduction to Parallel Computing*, 2nd edition, 2003, Algorithm 9.4.

The odd-length rotating-orphan behaviour and the termination strategy require separate examination.

### 9.2 Ukrainian patent UA 63366 A

A relevant prior-art document identified during the investigation is:

**UA 63366 A, Спосіб сортування чисел**  
English translation: *Method for Sorting Numbers*.

Relevant bibliographic details:

- Application: 2003043089
- Filing date: 8 April 2003
- Publication date: 15 January 2004
- Classification: G06F 7/06

The patent describes linear-strip and circular-ring variants.

The circular variant uses alternating adjacent compare-exchange phases and includes a wraparound pair for even vector lengths.

For odd lengths, the patent describes an auxiliary zero-position element.

Its termination procedure excludes the first cycle and subsequently stops at the first control cycle without element movement.

OrbitSort has several procedural differences identified during the comparison:

1. OrbitSort leaves one existing vector element unpaired during each odd-length phase.
2. The unpaired position rotates between phases.
3. OrbitSort uses two consecutive exchange-free phases for even vectors and three for odd vectors.
4. The patent uses an auxiliary zero-position element for odd lengths.
5. The termination procedures are different.

These differences establish that the described procedures are not identical.

They do not, by themselves, establish worldwide novelty or patentability.

A broader prior-art investigation and a formal comparison of the complete procedures would be necessary before making stronger claims.

## 10. Positioning and description of OrbitSort

A reasonable way to introduce OrbitSort is:

**An evolution of bubble-style compare-exchange sorting using a rotating circular pairing topology.**

This acknowledges the algorithm's lineage without claiming that compare-exchange sorting or circular pairing originated with OrbitSort.

The distinctive elements to investigate and explain are:

- The circular treatment of the vector endpoints.
- The rotating pairing schedule.
- The rotating unpaired element for odd vector lengths.
- The parity-dependent termination counter.
- The parallel implementation.

The article should distinguish three separate questions:

1. Does the implementation work correctly?
2. Can termination be established mathematically?
3. What is the algorithm's relationship to existing published methods?

Passing tests answers the first question for the tested cases. A formal proof addresses the second. Prior-art research addresses the third.

They should not be conflated.

## 11. Development philosophy and original reasoning

The original circular design decision should remain part of the historical record.

The motivation was not simply to create another variation of bubble sort.

It came from questioning the artificial separation between the first and last elements of a linear vector.

The circle was introduced as a comparison structure, not as a change to the final sorting objective.

The rotating orphan was the natural way to handle odd-length vectors without introducing an artificial element.

The stopping counters were chosen to reflect how many pairing orientations were required to cover the relevant neighbouring positions.

These decisions form the design rationale behind OrbitSort.

The eventual article should preserve the development process, including the questions that led to each decision, rather than presenting the final algorithm as though it appeared fully formed.

## 12. Remaining work and open questions

The following items remain relevant before publication:

- Complete a formal proof that a phase of simultaneous exchanges strictly reduces the inversion count whenever at least one exchange occurs.
- Formalize the pairing-coverage argument for arbitrary even and odd vector lengths.
- Combine the lemmas into a complete termination proof.
- Verify that the proof describes the actual implementation, including the wraparound comparison and rotation offset.
- Complete a careful comparison with the Ukrainian patent and other circular odd-even transposition literature.
- Document the exact implementation and compiler/build configuration used for reproducible benchmarks.
- Expand performance comparisons against established sorting algorithms where meaningful.
- Separate the performance of the sorting algorithm from OpenMP scheduling and synchronization overhead.

## 13. Proposed article title and structure

**Proposed title:**

*OrbitSort: An Experimental Study of Circular Compare-Exchange Sorting*

Possible article structure:

1. Introduction and original motivation.
2. The circular comparison topology.
3. Pairing schedules for even and odd vectors.
4. Compare-exchange operations and wraparound handling.
5. Termination strategy.
6. Mathematical correctness and termination analysis.
7. Implementation and OpenMP parallelization.
8. Experimental validation.
9. Performance measurements.
10. Related work and prior-art comparison.
11. Conclusions and limitations.

---

## Document status

This is a living design-history document.

It is intended to preserve the reasoning and technical decisions behind OrbitSort independently of the source code repository.

The source code records the implementation. This document records why the implementation took its present form, what has been established, what has been observed experimentally, and what remains to be demonstrated.

**The central idea to preserve:**

OrbitSort uses a circular comparison topology to remove the artificial boundary between the beginning and end of a linear vector, while retaining ordinary ascending order as its final objective.

# Formal Correctness, Termination and Implementation Verification

**Status: 12 November 2026**

This section records the mathematical verification of OrbitSort and the review of its current C implementation. It distinguishes between the mathematical proof, the correspondence between the proof and the implementation, and the empirical results obtained through testing.

## 1. Definitions and assumptions

OrbitSort operates on a finite vector:

\[
A[0], A[1], \ldots, A[n-1]
\]

The vector remains a conventional linear array. Its sorting objective is ordinary ascending order:

\[
A[0]\leq A[1]\leq\cdots\leq A[n-1]
\]

Circularity applies to the comparison topology: the first and last elements are also considered neighbours.

Each phase compares disjoint neighbouring pairs. The pairing pattern rotates by one position between phases.

For even \(n\), each phase contains \(n/2\) pairs. Two consecutive pairing offsets cover all circular edges.

For odd \(n\), each phase contains \(\lfloor n/2\rfloor\) pairs, leaving one existing element unpaired. Three consecutive pairing offsets cover all circular edges.

A compare-exchange operation places the smaller value at the lower numerical array index and the larger value at the higher numerical array index. Consequently, the wrap pair \((n-1,0)\) is also ordered according to the linear array indices: the smaller value goes to index 0.

Only strict inversions are exchanged. Equal values are not swapped.

The proof assumes a valid finite input array, successful execution, and faithful implementation of these pairing and compare-exchange rules.

## 2. Lemma 1: Every active phase strictly decreases the inversion count

Define the inversion count of the vector as:

\[
I(A)=
\left|\{(i,j):i<j,\ A[i]>A[j]\}\right|
\]

The vector is in ascending order if and only if:

\[
I(A)=0
\]

### 2.1 Ordinary adjacent exchanges

Consider an ordinary adjacent pair \((i,i+1)\) for which:

\[
A[i]>A[i+1]
\]

Exchanging these two values removes exactly one inversion.

Their relative order with every element outside the pair is unchanged: any outside element is either before both positions or after both positions. Therefore, the exchange cannot create or remove any additional inversions involving outside elements.

Because the pairs within a phase are disjoint, their exchanges can be considered independently.

If \(k\) ordinary inverted pairs are exchanged, they collectively reduce the inversion count by exactly \(k\).

### 2.2 The wrap-pair exchange

The wrap pair requires separate consideration because its endpoints are not adjacent in the linear array.

Let:

- \(a=A[0]\)
- \(b=A[n-1]\)
- \(a>b\)

The compare-exchange operation transforms:

\[
[a,x_1,x_2,\ldots,x_{n-2},b]
\]

into:

\[
[b,x_1,x_2,\ldots,x_{n-2},a]
\]

The endpoint inversion \((a,b)\) disappears, reducing the inversion count by one.

Now consider each interior value \(x\). Its contribution to the inversion count involving the two endpoints is:

| Interior value | Before exchange | After exchange | Reduction |
|---|---:|---:|---:|
| \(x<b\) | 1 | 1 | 0 |
| \(x=b\) | 1 | 0 | 1 |
| \(b<x<a\) | 2 | 0 | 2 |
| \(x=a\) | 1 | 0 | 1 |
| \(x>a\) | 1 | 1 | 0 |

Let:

- \(m\) be the number of interior values strictly between \(b\) and \(a\);
- \(q\) be the number of interior values equal to either \(a\) or \(b\).

The reduction in endpoint-related inversions is therefore:

\[
1+2m+q
\]

The remaining ordinary pairs in this phase are disjoint interior pairs. Their exchanges preserve the multiset of interior values, so they do not change the endpoint-related contribution calculated above.

If \(k\) ordinary inverted pairs are also exchanged during the phase, the total reduction is:

\[
\boxed{I_{\text{before}}-I_{\text{after}}=1+2m+q+k}
\]

This quantity is strictly positive.

### 2.3 Conclusion of Lemma 1

There are two possible cases:

- If the wrap pair is not exchanged, every active phase reduces the inversion count by \(k>0\).
- If the wrap pair is exchanged, the reduction is \(1+2m+q+k>0\).

Therefore:

\[
\boxed{\text{Every phase containing at least one exchange strictly decreases } I(A).}
\]

No active phase can increase or preserve the inversion count.

This result also covers duplicate values because only strict inversions are exchanged.

## 3. Lemma 2: The rotating schedule checks every circular edge

A circular array of \(n\) elements has \(n\) neighbouring edges:

\[
(0,1),(1,2),\ldots,(n-2,n-1),(n-1,0)
\]

### 3.1 Even number of elements

For even \(n\), one pairing offset checks one alternating set of edges. The next offset checks the complementary set.

Together, two consecutive offsets cover all \(n\) circular edges.

### 3.2 Odd number of elements

For odd \(n\), each phase leaves one element unpaired.

Three consecutive offsets are sufficient to cover every circular edge.

For example, with seven elements:

- Offset 0: (0,1), (2,3), (4,5); element 6 is unpaired.
- Offset 1: (1,2), (3,4), (5,6); element 0 is unpaired.
- Offset 2: (2,3), (4,5), (6,0); element 1 is unpaired.

The general schedule can be expressed by observing that a phase with offset \(r\) pairs elements whose starting indices are:

\[
(r+2j)\bmod n
\]

where:

\[
j=0,\ldots,\left\lfloor\frac n2\right\rfloor-1
\]

For odd \(n\), the three consecutive offsets \(r\), \(r+1\), and \(r+2\) collectively cover all \(n\) circular edges. The alternating pair starts cover the edges of the corresponding parity, and the third offset completes the remaining edge coverage.

### 3.3 Conclusion of Lemma 2

The stopping condition requires:

- two consecutive phases without exchanges for even \(n\);
- three consecutive phases without exchanges for odd \(n\).

Consequently, before termination, every circular edge has been checked during a consecutive sequence of quiet phases.

In particular, every ordinary linear adjacent pair has been checked and found to be in ascending order.

Therefore:

\[
\boxed{A[0]\leq A[1]\leq\cdots\leq A[n-1]}
\]

The final vector is linearly sorted.

The special cases are straightforward: \(n=1\) is already sorted, and \(n=2\) is checked by the same pair in the two required phases.

## 4. Lemma 3: OrbitSort terminates in a finite number of phases

For a vector of \(n\) elements, the inversion count is an integer satisfying:

\[
0\leq I(A)\leq\frac{n(n-1)}2
\]

From Lemma 1, every active phase strictly decreases this non-negative integer.

Thus, there can be no more than \(I(A_{\text{initial}})\) active phases.

Suppose, for contradiction, that the algorithm never terminates.

Since every run of sufficiently many consecutive quiet phases triggers the stopping condition, an algorithm that never terminates would have to contain infinitely many active phases.

But every active phase strictly decreases the inversion count. An integer bounded below by zero cannot decrease indefinitely.

This is a contradiction.

Therefore:

\[
\boxed{\text{OrbitSort terminates after a finite number of phases.}}
\]

Once active phases cease, the required number of consecutive quiet phases is eventually reached. By Lemma 2, the vector is then sorted.

## 5. Combined correctness theorem

From the three lemmas:

1. Every active phase strictly decreases the inversion count.
2. The rotating pairing schedule covers every circular edge within the required number of consecutive phases.
3. The inversion count cannot decrease indefinitely.

It follows that:

\[
\boxed{\text{For every finite, non-empty input vector, OrbitSort terminates and produces ascending linear order.}}
\]

This conclusion assumes valid input storage, successful execution, and an implementation that follows the specified pairing, comparison, and stopping rules.

Termination and sorting correctness are separate properties. The inversion-count argument establishes finite termination; the rotating-coverage argument establishes that the stopping condition can only be reached with a sorted vector.

## 6. Correspondence with the C implementation

The current C implementation was reviewed against the mathematical model.

### 6.1 Compare-exchange

The `compare_exchange()` function:

- validates the input pointer and indices;
- canonicalizes the two indices into lower and higher numerical indices;
- exchanges values only when the lower-indexed value is strictly greater;
- places the smaller value at the lower numerical index;
- reports whether an exchange occurred.

This is particularly important for the wrap pair. Even when the pair is supplied in the order \((n-1,0)\), the operation places the smaller value at index 0 and the larger value at index \(n-1\), as required by the inversion-count proof.

### 6.2 Pair generation and rotation

The `run_until_sorted()` function generates disjoint pairs within each phase and advances the rotation offset between phases.

The even/odd phase requirement is implemented as two phases for even lengths and three for odd lengths.

The sequential and OpenMP paths implement the same pairing and rotation logic.

### 6.3 OpenMP synchronization

The OpenMP implementation uses a work-sharing loop with a reduction for the number of exchanges in the current phase.

The phase counters, quiet-phase counter, termination flag, and rotation offset are updated after the work-sharing loop, with synchronization provided by OpenMP barriers and the `single` construct.

The reviewed synchronization structure prevents the next phase from starting before the current phase has completed and its shared state has been updated.

The additional explicit barriers following constructs that already provide implicit barriers are redundant, but do not invalidate the synchronization.

### 6.4 Stopping condition

The implementation resets the consecutive quiet-phase counter after any phase containing an exchange.

It terminates only after the required number of consecutive zero-exchange phases has been reached.

This corresponds to the coverage argument in Lemma 2.

### 6.5 Special cases

The reviewed implementation handles the following cases consistently with the mathematical model:

- \(n=1\): no pairs are generated; the required quiet phases are completed.
- \(n=2\): the same circular edge is checked in consecutive phases.
- Duplicate values: equality does not trigger an exchange.
- Wrap pair: comparison is performed according to numerical array indices.

No discrepancy was identified between the reviewed production phase logic and the mathematical proof.

## 7. Experimental validation

The following tests were completed on 12 November 2026.

| Test group | Test scope | Result |
|---|---|---|
| Exhaustive small vectors | All vectors over \(\{-1,0,1\}\), lengths 1 through 8 | 9,840 passed; 0 failed |
| Integer boundary values | All vectors over \(\{INT\_MIN,-1,0,1,INT\_MAX\}\), lengths 1 through 6 | 19,530 passed; 0 failed |
| Boundary and phase-count cases | Fixed cases and phase-count checks, lengths 1 through 16 | Passed |
| Thread-count consistency | Tests and benchmarks with 1, 2, 4 and 8 threads | Passed |
| Termination cycle detection | Independent test helper, all 9,840 ternary vectors of lengths 1 through 8 | 9,840 passed; 0 failed |
| Existing randomized tests | 3,200 comparisons against `qsort()` | Passed |

The exhaustive tests provide strong empirical validation for small input spaces. The cycle-detection tests provide additional evidence that no repeated non-terminal states occurred in the tested cases.

These results are experimental evidence, not a replacement for the mathematical proof.

## 8. Test-helper observations

The separate `run_until_sorted_test()` helper maintains a history of previously encountered states, including the vector values, rotation offset, and consecutive quiet-phase counter.

One improvement was identified: the initial state is not recorded before the first phase. Consequently, a return to the initial state is detected only if the same state is encountered again later. Recording the initial state before entering the test loop would make cycle detection more complete.

The helper also allocates a fixed history capacity of 100,000 states for each invocation. A dynamically growing history would be more memory-efficient for small test vectors.

These are test-helper improvements. They do not alter the production algorithm or invalidate the mathematical proof.

The pasted source excerpt also appeared to use `malloc`, `free`, `memcpy`, and `memcmp` without showing the corresponding `<stdlib.h>` and `<string.h>` headers. Their inclusion should be verified in the actual translation unit.

## 9. Performance observations

The measurements show that OrbitSort is adaptive in the sense that already sorted and all-equal vectors terminate after the minimum required number of phases: two for even lengths and three for odd lengths.

For larger inputs, descending and organ-pipe patterns require substantially more phases.

Each phase processes a number of pairs proportional to \(n\). Since the inversion count can initially be proportional to \(n^2\), the worst-case total work remains quadratic:

\[
O(n^2)
\]

OpenMP can reduce execution time through parallel processing, but it does not change this asymptotic work complexity.

The benchmark results are therefore useful for evaluating practical parallel performance, but they do not establish a better asymptotic complexity.

## 10. Verification conclusion

The current mathematical model and the reviewed C implementation are consistent.

The central correctness argument rests on two independent properties:

- **Monotonic progress:** every active phase strictly reduces the linear inversion count, including phases that exchange the circular wrap pair.
- **Complete comparison coverage:** the rotating schedule checks every circular edge within two consecutive phases for even lengths and three for odd lengths.

Together, these properties establish finite termination and ascending linear output for every finite, non-empty input vector under the stated assumptions.

The exhaustive and randomized tests completed so far agree with this conclusion.

This verification establishes correctness of the specified algorithm. It does not establish that the algorithm is novel, asymptotically superior to established sorting algorithms, or the fastest choice for any particular workload. Those are separate questions requiring separate investigation.



