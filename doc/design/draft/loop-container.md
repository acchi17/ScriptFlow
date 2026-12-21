# Loop Container — Requirements Draft

Source: Issue #102 "[add-loop-container] Adding loop container" (hearing held in the issue comments).

## Background and Purpose

ScriptFlow has two built-in container kinds today: the plain `Container`, which runs its children once in order, and `if-container`, which runs its children once only when its `Execute` input is true. A recipe cannot repeat a group of entries. The user has to duplicate the entries by hand.

This feature adds a new built-in container kind, `loop-container`. It runs its children repeatedly, a set number of times. The container exposes the current iteration index, so children can act on it. The execution log shows which iteration each child run belongs to.

The feature follows the existing container pattern:
- Definition: `EntryDefinitionService` `CONTAINER_DEFINITIONS`
- Execution: `ContainerExecutionFactory.createStrategy()` selects an `IContainerExecutionStrategy` subclass, for example `IfContainerExecutionStrategy`
- Menu: a draggable icon in `MenuArea.vue`

## Functional Requirements

- **FR-1 New container kind.** A built-in container kind `loop-container` is added to `CONTAINER_DEFINITIONS` in `EntryDefinitionService`. The user can drag it from `MenuArea.vue` into a recipe, the same way as `Container` and `if-container`. The icon is visually distinct from the existing containers. It can be nested in other containers, and other containers (including another `loop-container`) can be nested in it.
- **FR-2 `Count` input param.** `loop-container` has an integer input param `Count` (`dataType: 'integer'`, `ctrlType: 'spinner'`). It can be edited in `EntryView.vue` like any other container input param. It can also be fed through a connection from an upstream entry's output param. `EntryExecutionService._resolveInputParams()` resolves it once, when the loop container starts.
- **FR-3 Repeat execution.** When executed, `loop-container` runs all its children sequentially, in order, `Count` times. This is done by a new strategy, for example `LoopContainerExecutionStrategy`, which `ContainerExecutionFactory.createStrategy()` returns for `'loop-container'`. Child input params are resolved again for each child run, so children see the latest upstream output values in each iteration.
- **FR-4 Zero or negative count.** If the resolved `Count` is 0 or less, no child runs and the loop container reports success.
- **FR-5 `Index` output param.** `loop-container` has an integer output param `Index`. It is set through `setOutputParam()` before each iteration starts, so it holds the current iteration number during that iteration. Children (and later entries) can connect to it like any other output param. This works because the container comes before its children in `EntryHierarchyHandler.rebuildSequenceNumbers()` order. The numbering base is decided under Design Considerations.
- **FR-6 Failure handling.** If any child fails in an iteration, the remaining children of that iteration still run. This matches `IContainerExecutionStrategy.runChildrenSequentially()`. After that iteration, the loop stops, no further iterations run, and the loop container reports failure (`success: false`). If every child succeeds in every iteration, the loop container reports success.
- **FR-7 `Index` shown in the property panel.** When a `loop-container` is selected, `EntryView.vue` shows its output params, which is `Index`. The value updates during execution, driven by `outputParamsTick`, the same as block output params. Today `outputParamDefs` in `EntryView.vue` returns block output params only, so it must also return container output params.
- **FR-8 Iteration separators in the execution log.** In `ExecutionLogView.vue`, inside a loop container's group, a separator row (for example `── Iteration 2 ──`) is shown before each iteration's child rows. Nested loops show their own separators inside their own groups. Existing columns are unchanged. Apart from the separators, each child run is logged as it is today: one record per child run, under the loop container's record (`ExecutionLogService.addLog()` with the loop container's execution ID as parent).
- **FR-9 The log cap never evicts the running run.** When the per-tree cap in `ExecutionLogService` (`_maxLogs`, currently 1000) is exceeded, `_cleanupExecutions()` must evict the oldest *completed* records and never a record of the run in progress. Completed records include completed child records inside the running run. Today it removes the oldest top-level runs, which, during a first long run, is the running run itself, so that run's entire log disappears.

## Out of Scope

- A stop/cancel button for a running recipe (hearing Q4 = A). Cancellation affects every entry type and the script runner, so it should be a separate issue.
- Other loop kinds (while / for-each / break / continue).
- Changes to the existing log columns, or to the log layout for non-loop containers.
- Raising `_maxLogs`.

## Acceptance Criteria

| FR | Acceptance criteria |
|----|---------------------|
| FR-1 | AC-1a: A `loop-container` icon appears in `MenuArea.vue`. Dragging it into a recipe creates a `loop-container` entry. AC-1b: A recipe that contains a `loop-container` (including nested loops) survives save, reload and restore with its `Count` value and connections intact. |
| FR-2 | AC-2a: Selecting a loop container shows a `Count` spinner in `EntryView.vue`, and edits are kept. AC-2b: When `Count` is connected to an upstream integer output, the loop runs the number of times given by that upstream value at the moment the loop starts. |
| FR-3 | AC-3a: With `Count` = 3 and children A, B, the execution order is A, B, A, B, A, B. AC-3b: A child whose input is connected to the output of an earlier sibling receives the value produced in the same iteration. |
| FR-4 | AC-4: With `Count` = 0 or `Count` = -1, no child runs, the loop container's log record shows success, and the following entries keep running. |
| FR-5 | AC-5: A child connected to `Index` receives 0, 1, … Count-1 in successive iterations if the base is 0, or 1 … Count if the base is 1 (see the open point below). After the loop finishes, `Index` keeps the value from the last iteration. |
| FR-6 | AC-6a: With `Count` = 5, children A, B, C, and B failing in iteration 2, the order is A, B, C (iteration 1), then A, B(fail), C (iteration 2), and then the loop stops. The loop container's record shows failure. AC-6b: With no failures, the loop container shows success. |
| FR-7 | AC-7: While a loop runs and the loop container is selected, `EntryView.vue` shows the `Index` value updating each iteration. Block output display is unchanged. |
| FR-8 | AC-8a: The log for a `Count` = 3 loop shows three separator rows inside the loop container's group, each followed by that iteration's child rows. AC-8b: For nested loops, the inner loop's separators appear inside the inner loop's group, and its numbering restarts for each outer iteration. AC-8c: Logs of plain containers and `if-container` look exactly as they do today. |
| FR-9 | AC-9: On an empty log, running a recipe with a loop that produces more than `_maxLogs` child records leaves the running root record and its most recent child records visible. Unit tests in `client/services/log/__tests__` cover the new eviction order, and existing cap tests are updated as needed. |

## Design Considerations

### [Resolved] Source of the repeat count
Decision: an integer input param `Count` that can also be fed by a connection (hearing Q1 = A).
Reason: it reuses the existing param/connection mechanism, like `if-container`'s `Execute`, at no extra cost.

### [Resolved] Behaviour for `Count` ≤ 0
Decision: no child runs, and the loop container reports success (hearing round 2, answer 1: "yes, no execution if the count is 0 or less").
Reason: a loop that runs zero times is a valid, non-error outcome.

### [Resolved] Exposing the iteration index
Decision: the loop container has an `Index` output param, updated before each iteration (hearing Q2 = A).
Reason: it makes loops useful (file names, offsets and so on) and reuses the existing output → input connection mechanism.

### [Resolved] Failure handling
Decision: finish the current iteration, then stop the loop and report failure (hearing Q3 = A).
Reason: it is consistent with `runChildrenSequentially()` semantics and avoids repeating a broken step N times.

### [Resolved] Stop/cancel button
Decision: out of scope (hearing Q4 = A). It will be a separate issue.

### [Resolved] Log presentation of iterations
Decision: keep one record per child run, and add a separator row per iteration inside the loop container's group (hearing round 1 Q5 = yes plus showing the count; round 2 Q2 = B).
Reason: it is easy to read for long loops and does not change existing columns or the fixed 600px panel width.

### [Resolved] Log cap eviction during long loops
Decision: evict the oldest completed records and never the running run (hearing round 2 Q3 = A).
Reason: loops make long runs common, and raising the cap only pushes the problem further out.

### [Resolved] Showing `Index` in the property panel
Decision: yes. `EntryView.vue` shows the output params of a selected loop container (hearing round 2 Q4 = yes).

### [Open] Upper limit for `Count`
The hearing did not answer this sub-question. The answer "1: yes" covered only the zero/negative case.
- A: Max 10000, enforced by the spinner `max` in the definition and clamped at execution time for connected values. Pro: it guards against runaway loops while there is no cancel button. Con: an arbitrary limit.
- B: No limit. Pro: no artificial restriction. Con: a mistyped or connected huge value can lock the recipe with no way to stop it, because cancellation is out of scope.
- C: A different value, for example 1000 or 100000.

Recommendation: **A (10000)**. Without a cancel button, a limit is the only safety net. Also to decide: when a connected value is above the limit, clamp it silently, or fail the loop container with an error message? Recommended: fail with an `errorMessage`, so that the problem is visible.

### [Open] `Index` numbering base, and the number shown in the separator
The hearing did not answer this sub-question either.
- A: 0-based (0 … Count-1). Pro: it matches JavaScript and Python array indexing, which is typical for script arguments. Con: less natural for non-programmers.
- B: 1-based (1 … Count). Pro: a natural "iteration 1, 2, 3" for humans. Con: scripts that index arrays must subtract 1.

Recommendation: **A (0-based)**, and the separator shows the same number as `Index`, for consistency between the log and the connected values.

### [Open] How the iteration number reaches the log
Today `ExecutionLogService.addLog()` records nothing about iterations, and `ExecutionLogView.vue` `addChildExecutions()` only flattens parent → children. Options:
- A: Give child records an optional `iteration` field. The strategy's `runChild` callback (in `EntryExecutionService._executeContainer()`) receives the iteration number and passes it to `addLog()`. The view inserts a separator whenever `iteration` changes within a parent. Pro: little code, and the existing tree shape is kept. Con: extends the `runChild` and `addLog()` signatures.
- B: Add a log record per iteration, a pseudo-container record, as a parent of that iteration's child records. Pro: the tree mirrors the structure. Con: it counts toward the cap, adds a new record kind, and changes how `executionsByParent` is walked.
- C: The view derives iteration boundaries by detecting when the first child's `entryId` repeats. Pro: no service change. Con: fragile (empty iterations, evicted records).

Recommendation: **A**.

### [Open] Eviction granularity for the log cap (FR-9)
- A: Evict the oldest completed records one level at a time. Completed top-level runs go first. If the only remaining top-level run is the running one, evict its oldest completed descendant records, along with their subtrees, in batches of `_cleanupBatchSize`. The ancestors of the currently executing entry are never evicted.
- B: Same as A, but in the view, replace evicted records with a single "N older records omitted" marker per container.

Recommendation: **A** for this issue. B is a possible later improvement. Note that `updateLog()` already ignores unknown execution IDs, so evicting a completed child is safe.

### [Open] Type handling of a connected `Count`
An upstream output connected to `Count` may be a real or a string value. `_resolveInputParams()` does not convert types.
- A: The strategy converts the value with `convertValue(value, 'integer')` (`client/utils/common.js`). A non-numeric value becomes 0, so nothing runs.
- B: A non-integer value makes the loop container fail with an `errorMessage`.

Recommendation: **B**. A silent zero-iteration loop would hide wiring mistakes. Truncate a real value (for example 3.7 → 3) or reject it? Recommended: truncate with `parseInt` semantics, the same as `convertValue`.

### [Open] Menu icon appearance
The `if-container` style is defined by `.rect-icon.if-container` in `MenuArea.vue`. The loop container needs its own colour or label. Recommendation: a new `.rect-icon.loop-container` style with a distinct colour, decided during implementation.
