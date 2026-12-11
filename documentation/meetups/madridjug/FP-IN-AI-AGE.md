# What value offer FP in the AI Age?

Designed by Juan Antonio Breña Moral

## Agenda (45 Min)

- **Why functional programming matters in the AI age** — deterministic
  behavior, testability, refactoring, and AI-assisted development.
- **Functional semantics, side effects, and structured concurrency** — pure
  computations, explicit effects, immutable data, cancellation, and task
  lifecycles.
- **Improving efficiency in functional programming** — combining FP, data-
  oriented design, and object-oriented infrastructure.
- **From boxing to value objects** — primitive wrappers, allocation costs, Java
  28 value objects, and their relationship with FP and DOP.
- **Measuring instead of guessing** — JOL, JMH, allocation profilers, and CPU,
  allocation, wall-clock, and lock flamegraphs.
- **A practical functional Java example** — composable pricing logic and the
  trade-offs between readability, correctness, and execution efficiency.
- **AI-assisted engineering practices** — `AGENTS.md`, specialized skills,
  generated-code verification, and safe automated refactoring.

## Agenda detail

### 1. Opening: why this topic matters — 3 min

- The impact of AI-assisted development on Java teams.
- The tension between producing code quickly and keeping it predictable,
  testable, and efficient.
- The main question: what practical value can functional programming bring
  to Java development in the AI age?

### 2. Functional programming as an engineering tool — 5 min

- Pure functions, explicit inputs and outputs, and deterministic behavior.
- Immutability, referential transparency, and reduced hidden state.
- Why FP complements rather than replaces object-oriented design.
- How these properties improve testing, review, refactoring, and AI-generated
  code.

#### 2.1. Side effects and structured concurrency

- Treat concurrency, I/O, cancellation, and failure as explicit effects.
- Keep pure computations independent from task coordination and external
  systems.
- Use immutable inputs and results to reduce shared mutable state.
- Give concurrent tasks a clear parent, lifetime, and ownership boundary.
- Propagate cancellation and failures instead of creating unmanaged
  “fire-and-forget” work.
- Key message: functional programming structures the computation and its
  effects; structured concurrency structures the lifetime and coordination of
  concurrent tasks.

### 3. From functional semantics to efficient execution — 5 min

- The distinction between functional semantics and memory-management policy.
- Purity does not imply allocation.
- Immutability does not always require copying.
- Structural sharing, reusable values, and isolated internal mutation.

### 4. Improving efficiency in functional programming — 19 min

- Separate functional semantics from implementation and performance concerns.
- Begin with a correct and readable functional design; optimize only where
  measurements identify a real bottleneck.
- Avoid unnecessary intermediate collections through function fusion and
  single-pass transformations.
- Use primitive-specialized APIs to reduce boxing and unboxing.
- Reuse stateless functions and preallocate storage when ownership is clear.
- Let the JIT help through inlining, escape analysis, and scalar replacement,
  without treating those optimizations as guarantees.
- Use controlled internal mutation when it preserves the external functional
  contract.
- Compare alternatives with JMH and allocation profiling rather than relying
  on assumptions about lambdas or streams.
- Key message: FP does not mean zero allocation; FP can be implemented with
  different efficiency profiles depending on the data representation and
  execution strategy.

#### 4.1. Data-oriented programming and design — 4 min

- Organize code around the data being processed and the transformations it
  undergoes.
- Separate data from behavior where this improves layout, locality, and
  throughput.
- Prefer simple, explicit data representations over unnecessary object graphs
  in performance-sensitive paths.
- Consider memory locality, contiguous storage, batching, and predictable data
  access patterns.
- Combine DOP with FP transformations: pure functions describe the operations,
  while data-oriented design determines how data is represented and traversed.
- DOP is an execution and representation strategy, not a replacement for FP or
  OOP.

#### 4.2. Where allocations come from in Java FP — 4 min

- Intermediate collections and temporary objects.
- Boxing and unboxing in generic APIs.
- Capturing versus non-capturing lambdas.
- Stream and function-pipeline setup costs.
- Dynamic composition and objects that escape through fields, collections, or
  return values.

#### 4.3. Primitive wrappers and value objects in Java 28 — 4 min

- Revisit the cost of boxing: `int` and `Integer` have different representation,
  nullability, identity, and allocation characteristics.
- Explain why primitive-specialized APIs remain important today, even when the
  JVM can optimize some boxing operations.
- Introduce Java 28 value classes and value objects as a preview feature, not
  as a general production guarantee.
- Value objects have no identity, are immutable, and cannot be used for
  synchronization; the JVM may optimize their representation and avoid some
  reference or allocation overhead.
- Distinguish value-based classes such as `Integer` and `LocalDate` from actual
  `value` classes: a value-based class is not automatically a primitive class.
- Connect the feature with FP and DOP: immutable value semantics support
  substitution and reasoning, while the runtime can improve data density and
  locality.
- Use Java Object Layout (JOL) to inspect object headers, field layout,
  alignment, references, arrays, and the practical difference between
  primitive and wrapper representations.
- Clarify that value objects do not make every functional pipeline allocation-
  free; representation, boxing boundaries, generics, arrays, and the JVM still
  matter.

#### 4.4. Java techniques for allocation-aware FP — 4 min

- Primitive-specialized interfaces: `IntUnaryOperator`, `IntPredicate`, and
  related APIs.
- `IntStream`, `LongStream`, and `DoubleStream` to avoid per-element boxing.
- Function fusion and single-pass transformations.
- Inlining, escape analysis, and scalar replacement.
- Reuse and preallocation where the lifetime and ownership are clear.
- Controlled mutation behind a pure public boundary.
- Clarification: these are optimization opportunities, not language guarantees.
- Use JOL to understand memory layout, JMH to measure throughput and latency,
  and allocation profilers to observe runtime allocation behavior.
- Use async-profiler CPU flame graphs to find hot call paths; frame width shows
  sampled CPU time, not memory allocation.
- Use allocation flame graphs (`-e alloc`) to find the call paths responsible
  for heap allocation; use `--live` when investigating objects that remain
  reachable.
- Use wall-clock flame graphs for blocked or waiting work, and lock profiles
  for monitor contention.
- Compare the baseline and optimized implementations under the same warmed-up
  JMH workload; a flame graph explains where cost comes from, while JMH shows
  whether the change improved the result.

Example commands with async-profiler:

```bash
asprof -e cpu -d 30 -f cpu.html <pid>
asprof -e alloc -d 30 -f allocations.html <pid>
asprof -e wall -d 30 -f wall.html <pid>
asprof -e lock -d 30 -f locks.html <pid>
```

### 5. Example: a composable pricing pipeline — 5 min

- Compose discount and tax functions with `LongUnaryOperator`.
- Discuss class-initialization cost versus per-call cost.
- Explain integer overflow, truncation, rounding, and monetary-domain rules.
- Compare a readable functional version with an allocation-conscious loop.
- Emphasize benchmarking instead of relying on intuition.

### 6. AI-assisted development and verification — 5 min

- Why small pure transformations are easier for AI tools to generate and
  explain.
- Use `AGENTS.md` to document repository-level context: architecture,
  conventions, commands, testing expectations, and boundaries for AI agents.
- Use specialized skills to provide reusable instructions for specific tasks,
  such as benchmarking, documentation, testing, refactoring, or code review.
- Explain the difference between general model capability and explicit project
  guidance: agents are more reliable when the repository makes its constraints
  visible.
- Using contracts, property-based tests, and examples to constrain generated
  code.
- Using deterministic functions as safe refactoring units.
- Reviewing generated code for boxing, accidental allocation, side effects,
  concurrency issues, and numerical correctness.
- AI increases development speed; it does not replace profiling or design
  judgment.

### 7. Closing: practical guidance — 3 min

- Start with semantics: clear boundaries, explicit state, and pure core logic.
- Use primitive APIs and data-oriented techniques only where measurements show
  they matter.
- Prefer allocation-aware FP over “zero-allocation” dogma.
- Measure with JMH, allocation profilers, and realistic workloads.
- Takeaway: FP gives Java developers better reasoning tools; the JVM and careful
  data representation make those abstractions efficient when needed.

### Suggested live questions

- Is every lambda allocation-free?
- Are streams slower than loops in every case?
- Can immutable code be efficient in Java?
- When does controlled mutation improve a functional design?
- How can we prove that an AI-generated optimization is actually an
  improvement?
