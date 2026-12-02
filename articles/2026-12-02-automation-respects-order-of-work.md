# Automation That Respects the Order of Work

A month-end report fails at 8:05 a.m. because it started before the ledger import finished. The import itself succeeded, and the report script is fine. The problem is simpler: the workflow did not express which task depends on which. Automating tasks is not enough. Reliable automation must also preserve the order in which those tasks can safely run.

The selected section of *Python for Accounting: The Comprehensive Guide*, Chapter 4, presents automation as a way to reduce repetitive effort and support consistent processing. It discusses data validation, reporting, transformation, invoicing, testing, error handling, monitoring, audit trails, and scheduled execution. These themes point to an important engineering question: once a process has several automated steps, how do we ensure they run in a valid order?

A dependency graph is one practical answer. It represents tasks as nodes and prerequisites as directed edges. A topological ordering is a sequence that places every prerequisite before the task that needs it. The book section motivates the larger workflow problem; the graph model and worked example below are general engineering explanations, not claims about a specific method prescribed by the book.

## From repetitive tasks to a workflow

Imagine a routine that imports transactions, checks them, converts currencies, aggregates totals, and creates a report. The steps are not interchangeable. Validation needs imported data. Conversion needs validated amounts and an applicable exchange rate. Aggregation needs the converted records. The report needs the aggregate.

Write an edge from a prerequisite to its dependent task. If `validate` requires `import`, the edge is `import → validate`. A directed graph describes these relationships without forcing us to hard-code one long sequence. That matters when a workflow grows or changes: a new task can be added along with its prerequisites, then the ordering can be recalculated.

A **directed acyclic graph**, or DAG, is a directed graph with no directed cycle. A cycle means that a chain of prerequisites eventually leads back to a task that is already waiting in that chain. For example, if `report` depends on `aggregate`, `aggregate` depends on `validate`, and `validate` depends on `report`, none of those tasks can be the first one in that cycle. The specification is inconsistent until someone changes it.

A topological order exists if and only if the graph is acyclic. There may be many valid orders. If two tasks do not depend on one another, either can appear first, provided both still precede their own dependents. This is a useful distinction: a valid order is not necessarily the only valid order, and a chosen order does not prove that the underlying business rules are correct.

## A complete worked example

Suppose a research group receives instrument readings and prepares a daily summary. The workflow has these tasks:

- `fetch`: retrieve the day's readings.
- `check`: validate timestamps and units.
- `calibrate`: apply the approved calibration values.
- `summarize`: calculate daily totals and means.
- `publish`: write the summary file.

The dependencies are:

- `check` needs `fetch`.
- `calibrate` needs `check`.
- `summarize` needs both `calibrate` and `check`.
- `publish` needs `summarize`.

One JSON representation is:

```json
{
  "fetch": [],
  "check": ["fetch"],
  "calibrate": ["check"],
  "summarize": ["calibrate", "check"],
  "publish": ["summarize"]
}
```

Here, each key names a task, and its list names that task's prerequisites. This orientation is worth checking carefully. The entry for `summarize` lists `calibrate` and `check`, rather than listing `summarize` as a prerequisite of those tasks.

A valid order is:

```text
fetch, check, calibrate, summarize, publish
```

Check it against the constraints. `fetch` is before `check`; `check` is before `calibrate`; both `check` and `calibrate` are before `summarize`; and `summarize` is before `publish`. Every dependency is satisfied.

There is also a subtle ordering choice. If the `calibrate` prerequisite were omitted, both `calibrate` and `summarize` would be eligible after `check` finishes. A deterministic ordering rule might choose `calibrate` first because its name sorts before `summarize`. But the graph allows `summarize` to run before `calibrate`, which would be wrong if the intended summary must use calibrated values. The graph must encode that rule explicitly. For that intended workflow, `summarize` should depend on `calibrate`; the example does include that dependency, so it cannot become eligible until calibration is complete. This small review catches a common mistake: a scheduler can obey a graph perfectly while the graph itself omits a real requirement.

The example also offers a simple arithmetic check for the downstream calculation. Suppose the validated, calibrated readings for one day are 12, 15, and 18 units. Their total is $12 + 15 + 18 = 45$ units, and their arithmetic mean is $45 / 3 = 15$ units. These calculations are descriptive summaries of those three readings. They do not, by themselves, establish measurement accuracy or explain why values changed.

## How a deterministic topological sort works

A common approach is Kahn's algorithm. Count, for each task, how many prerequisites remain. Put all tasks with zero remaining prerequisites into a ready queue. Repeatedly remove a ready task, add it to the output order, and remove it as a prerequisite from its dependents. Whenever a dependent has no remaining prerequisites, add it to the queue.

If the algorithm outputs every node, the ordering is complete. If some nodes remain blocked, the graph contains a cycle somewhere among them. The blocked set can include tasks in a cycle and tasks downstream of that cycle, because they also cannot become ready. Therefore, “blocked” does not mean every listed task is itself a member of a cycle.

To make the choice reproducible when several tasks are ready, use a priority queue that selects the lexicographically smallest task name. This gives a deterministic topological order for a fixed graph and string-comparison environment. It does not make the order uniquely meaningful. It is a tie-breaking convention, not a prioritization policy based on cost, urgency, or business value.

For a graph with $V$ nodes and $E$ dependency edges, a heap-based implementation is commonly described as taking $O((V+E)\log V)$ time, with $O(V+E)$ storage. Sorting adjacency sets can add sorting work, bounded by $O(E\log V)$ overall, so the same asymptotic upper bound applies. A simpler queue-based variant can run in $O(V+E)$ time when any valid order is acceptable and deterministic tie-breaking is not required.

## Where dependency graphs help

In accounting, a close workflow might require transaction ingestion before reconciliation, reconciliation before balance checks, and validated balances before report generation. A graph can make those prerequisites visible and help detect circular specifications before a scheduled run starts.

In scientific computing, a pipeline might fetch source files, validate metadata, calibrate measurements, compute derived values, and produce figures. Dependencies help ensure that a figure is not generated from stale intermediate data. They can also expose independent tasks that could be run concurrently, although a topological ordering alone does not execute tasks in parallel or manage resources.

The same structure appears in software builds, data migrations, laboratory automation, and document production. Any process with explicit prerequisites can be modeled this way. The useful habit is to treat dependencies as part of the process specification, not as informal knowledge held by the person who usually runs it.

## Assumptions and practical pitfalls

A dependency graph records ordering constraints. It does not specify how to execute a task, how to retry it, how to store its output, or how to recover after a failure. Those concerns belong to an orchestration or workflow system around the ordering logic.

Be precise about what an edge means. If a report needs both validated raw data and calibrated data, write both prerequisites down. Do not assume that a task's position in a hand-written list will remain correct after someone inserts a new step.

Check identifiers and input data before relying on an automated result. Some implementations infer a node when it appears only as a dependency, while others require every node to be declared. Some treat duplicate dependency entries as one relationship; others may reject or count them. Those details affect how malformed or incomplete specifications behave.

Finally, distinguish a cycle from a failed task. A cycle is a structural problem in the dependency specification. A task failure is an execution problem. A good production workflow should report these separately, retain enough logs for diagnosis, and be tested against both valid and invalid graphs. This aligns with the chapter's broader emphasis on testing, error handling, and ongoing maintenance, while extending those ideas to workflow structure.

## Exercises with short answers

1. If task `export` depends on `format`, and `format` depends on `validate`, what order must those three tasks follow?

   **Answer:** `validate` must precede `format`, which must precede `export`.

2. If `alpha` and `beta` have no prerequisites and neither depends on the other, is `alpha, beta` the only valid order?

   **Answer:** No. Both `alpha, beta` and `beta, alpha` satisfy the graph. A deterministic tie-breaker may select one consistently.

3. A graph contains `A` depending on `B` and `B` depending on `A`. Can a topological ordering include both?

   **Answer:** No. Each task waits for the other, so the graph has a cycle.

4. A workflow tool reports blocked tasks `C` and `D`. Does that prove both are in the cycle?

   **Answer:** No. One may be downstream of a cyclic task and therefore unable to become ready.

Automation earns trust when the instructions are explicit, the ordering is checked, and the output can be reviewed. A dependency graph is a compact way to express one crucial part of that contract. It will not replace testing, monitoring, or sound domain judgment, but it can prevent a very ordinary mistake: asking a task to use results that do not exist yet.

---

Published 2026-12-02.

**Source:** Python for Accounting- The comprehensive guide, section **Chapter 4: Automation and Efficiency**.

This is an original explanatory note; the source book is not redistributed.
