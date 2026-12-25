# Same-Type Parameter Connection — Requirements Draft

Source: Issue #107 "[same-type-connection] Connection between same type parameters"

## Background and Purpose

Every block/container parameter has a `dataType` (`integer` / `real` / `boolean` / `string`, see `BlockDefinitionManager.DATA_TYPE_OPTIONS`), and every connection endpoint stores it as well (`EntryConnectionHandler` endpoint `{ entryId, category, dataType, paramName }`). However, the type is never checked:

- `EntryConnectionHandler.addConnection()` validates the endpoints and rejects self-connections and duplicates only. It does not compare `dataType`.
- While a connection is in progress, `useSystemState.isConnectingTarget()` highlights every entry that has a parameter in the opposite category and the correct execution order. `EntryParamsRow` then shows all of that entry's parameters as clickable `EntryParamBadge`s, whatever their type.
- `RecipeDeserializer._restoreConnections()` warns about, but keeps, a connection whose saved type differs from the current definition.
- `EntryExecutionService._resolveInputParams()` copies the upstream `outputParam.value` across unchanged.

As a result, the user can wire, for example, a `string` output into a `boolean` input. The script then gets a value of the wrong type.

The purpose of this feature is to only allow connections between compatible parameter types. "Compatible" means the same type, plus numeric conversion between `integer` and `real`. A `real` value fed into an `integer` input has its decimal fraction truncated at execution time.

## Functional Requirements

**FR-1 Type compatibility rule.**
An output parameter of type `O` may be connected to an input parameter of type `I` only if one of these holds:
- `O === I`
- `O === 'integer'` and `I === 'real'`
- `O === 'real'` and `I === 'integer'`

So `boolean` and `string` connect only to the same type. The rule is defined in exactly one place, so it can be extended later.

**FR-2 Model-level enforcement.**
`EntryConnectionHandler.addConnection()` (and so `EntryHandlerFacade.addConnection()`) rejects an incompatible output/input pair. It returns `null` and creates no connection, the same way it handles other validation failures. This applies to every caller: the UI, recipe loading, and tests.

**FR-3 Connection-target highlighting.**
While a connection is in progress, `useSystemState.isConnectingTarget(entryId)` returns `true` only if the entry has at least one parameter that meets all of these conditions:
- it is in the opposite category
- it is type-compatible (FR-1) with the connecting source
- the execution order is correct

An entry that has parameters in the opposite category but none of them compatible is not highlighted. Its parameter row is not expanded as a target.

**FR-4 Incompatible badges are greyed out and not clickable.**
On a highlighted target entry, `EntryParamsRow` still lists all parameters of the opposite category. However, each `EntryParamBadge` whose type is incompatible with the connecting source:
- is shown greyed out (visually distinct from compatible badges)
- does not react to clicks: no `endConnection()` and no `startConnection()`

Compatible badges behave as they do today.

**FR-5 Recipe loading drops incompatible connections.**
`RecipeDeserializer._restoreConnections()` checks the **current** definitions' types of both endpoints against FR-1. It drops an incompatible connection and adds a warning, in the same way as the existing "Dropped connection: …" cases. A connection whose current types are compatible (including `integer`↔`real`) is restored.

**FR-6 `real`→`integer` truncation at execution time.**
In `EntryExecutionService._resolveInputParams()`, when a connection's output is `real`, its input is `integer`, and the upstream value is a finite number, the value passed to the input is truncated toward zero (`Math.trunc`): `2.7`→`2`, `-2.7`→`-2`.
- `integer`→`real` and same-type connections pass the value through unchanged.
- If the upstream value is not a finite number (empty, `null`/`undefined`, `NaN`, a non-numeric value returned by a script), it is passed through unchanged with no conversion.
- Because the execution log records the resolved input params (`executionLogService.addLog(entryId, inputParams, …)`), the log shows the truncated value as the entry's input.

## Out of Scope

- Re-checking or removing live connections in open tabs when a block definition's parameter type is edited in the settings screen. Only recipe loading (FR-5) re-validates persisted connections.
- Any execution-time type conversion other than `real`→`integer` truncation (FR-6). For example, there is no string↔number or boolean coercion, and no run-time rejection of values that don't match the declared type.
- Marking `real`→`integer` (truncating) connections in `ConnectionView` / `ConnectionListView`.
- A user-configurable compatibility table.

## Acceptance Criteria

| FR | Acceptance criterion |
|----|----------------------|
| FR-1 | A unit test of the compatibility function covers all 16 `integer`/`real`/`boolean`/`string` pairs. Exactly the 4 same-type pairs, `integer`→`real` and `real`→`integer` are compatible. |
| FR-2 | `addConnection()` with e.g. `string` output → `boolean` input returns `null`, and `getConnections()` is unchanged (no `connectionsTick` increment). With `integer`→`real`, `real`→`integer` or a same-type pair it returns an id. |
| FR-3 | When connecting from a `string` output, an entry later in execution order that has only `integer`/`real`/`boolean` inputs is not highlighted (`isConnectingTarget` is `false`), and its parameter row is not shown as a target. An entry that has at least one `string` input is highlighted. When connecting from an `integer`/`real` source, entries with `integer` or `real` params in the opposite category are highlighted. |
| FR-4 | On a highlighted target entry, incompatible badges are rendered greyed out. Clicking one creates no connection and leaves the connection in progress unchanged. Clicking a compatible badge creates the connection as today. |
| FR-5 | Loading a recipe that contains a `string`→`boolean` connection (according to current definitions) restores the recipe without that connection and returns a "Dropped connection: …" warning naming it. A recipe with `integer`→`real` and `real`→`integer` connections restores both. |
| FR-6 | With a `real` output whose value is `2.7` connected to an `integer` input, the script receives `2`. A value of `-2.7` gives `-2`. The execution log shows the truncated value. An `integer`→`real` connection passes `3` as `3`. A `real` output with value `null`, `''`, `NaN` or `'abc'` is passed through unchanged. |
| All | `npm test` and `npm run lint` pass. Existing connection, recipe and execution tests are updated where they relied on mismatched-type connections. |

## Design Considerations

### [Resolved] Type-matching rule
Decision: identical types, plus `integer`→`real` and `real`→`integer` (FR-1).
Reason: the user asked for numeric widening and also wants `real`→`integer` allowed, with truncation. `boolean`/`string` stay strict.

### [Resolved] Where the rule is enforced
Decision: both UI and model (FR-2, FR-3, FR-4).
Reason: the user corrected their earlier answer to "C". The UI prevents the mistake, and the model guarantees the rule for every caller, including recipe loading and tests.

### [Resolved] Display of incompatible parameters while connecting
Decision: greyed out and not clickable. An entry with no compatible parameter is not highlighted as a target (FR-3, FR-4).
Reason: the user's final answer was B (greyed out), and "yes" to removing highlighting from entries with no compatible parameter. Greyed-out badges show why a parameter can't be connected.

### [Resolved] Saved recipes with incompatible connections
Decision: drop them on load with a warning (FR-5).
Reason: this keeps the guarantee that only compatible connections exist, and reuses the existing warning path in `RecipeDeserializer._restoreConnections()`.

### [Resolved] Execution-time conversion
Decision: in scope only for `real`→`integer` truncation in `EntryExecutionService._resolveInputParams()`. Truncation is toward zero (`Math.trunc`). Non-finite values pass through unchanged. The log records the truncated value (FR-6).
Reason: `real`→`integer` connections need it. Toward-zero is the usual meaning of "truncate the decimal fraction". Passing non-numeric values through keeps type checking at connection time rather than at run time.

### [Resolved] Live connections when a definition's type changes; UI marking of truncating connections
Decision: both out of scope.
Reason: the user answered "yes" (out of scope) and "no" (no UI marking) in the hearing.

### [Open] Where the compatibility function lives
Options:
- A: A static method on `BlockDefinitionManager` next to `DATA_TYPE_OPTIONS` (e.g. `BlockDefinitionManager.isConnectable(outputType, inputType)`).
  - Pro: the type list and the rule sit together.
  - Con: the ECS layer (`EntryConnectionHandler`) would import a service-layer class.
- B: A small standalone module (e.g. `client/ecs/component-handlers/internal/isDataTypeConnectable.js`, a function export named after the file per the naming convention), imported by `EntryConnectionHandler`, `useSystemState`, `EntryParamBadge`, `RecipeDeserializer` and `EntryExecutionService`.
  - Pro: no layering concerns, and it is trivially unit-testable.
  - Con: one more file.
- C: A method on `EntryConnectionHandler`, exposed through `EntryHandlerFacade`.
  - Pro: callers already hold `entryManager`.
  - Con: `EntryExecutionService` would also need the "needs truncation" rule, which is a different concern.

Recommendation: **B**. A single pure function, plus a sibling helper for "requires truncation" or inline logic in `_resolveInputParams()`. All layers share one definition with no layering inversion.

### [Open] How `isConnectingTarget()` determines compatible parameters
Today it uses `entryManager.hasInputParam()` / `hasOutputParam()`, which only answer whether any parameter exists.
Options:
- A: Inside `isConnectingTarget()`, iterate `entryManager.getInputParamTypes(entryId)` / `getOutputParamTypes(entryId)` and test each against `connectingSource.paramType`.
  - Pro: no new facade API.
- B: Add a facade query such as `EntryHandlerFacade.hasCompatibleParam(entryId, category, dataType)`.
  - Pro: reusable and testable without Vue.
  - Con: a wider API.

Recommendation: **A** for now. It is a local change that uses existing APIs.

### [Open] How a badge decides it is incompatible, and how clicks are blocked
Options:
- A: `EntryParamBadge` computes `isIncompatibleTgt` itself: the connection is in progress, the badge is on a target entry, its category is opposite to the source, and its `paramType` is not compatible with `getConnectingSource.paramType`. It adds a CSS class (e.g. `incompatible`) and guards `onConnect()`.
  - Pro: self-contained.
- B: `EntryParamsRow` computes compatibility per item and passes a `disabled` prop to `EntryParamBadge`.
  - Pro: the badge stays dumb.
  - Con: the badge is also used elsewhere (display mode 1), where the prop would always be `false`.

Recommendation: **A**. `EntryParamBadge` already derives connecting state from `useSystemState`. The click guard must stop both `endConnection()` and the fallback `startConnection()` branch in `onConnect()`, so that clicking a greyed-out badge does not silently start a new connection.

### [Open] Feedback when the model rejects a mismatched connection
`useSystemState.endConnection()` ignores the return value of `addConnection()` and always calls `cancelConnection()`. With the UI guard in place, a rejection should only happen for non-UI callers.
Options:
- A: `addConnection()` logs `console.warn` (as for duplicates) and returns `null`. There is no UI notice.
- B: Additionally surface a notice to the user.

Recommendation: **A**. The UI already prevents the case, so a notice would only show up for programming errors.

### [Open] Recipe-load warning for compatible connections whose saved type differs
Today, `_restoreConnections()` adds "Connection dataType differs from the current definition … — kept" when a saved type differs from the current one. After this change, connections that are still compatible (e.g. saved `integer`→`integer`, now `real`→`integer`) are kept.
Options:
- A: Keep the existing "differs — kept" warning for these.
  - Pro: tells the user that truncation may now apply.
- B: Drop the warning, since the connection is valid.

Recommendation: **A**. It is informative and unchanged behaviour.

### [Open] What counts as a "finite number" for truncation
The hearing decided that non-finite values pass through unchanged. It did not decide about numeric strings such as `'2.7'` returned by a script.
Options:
- A: Truncate only when `typeof value === 'number' && Number.isFinite(value)`. Strings pass through unchanged.
  - Pro: strict and predictable.
- B: Also coerce numeric strings (`Number(value)`) and truncate them.
  - Pro: more forgiving toward scripts that output strings.
  - Con: string coercion edge cases (`''` → `0`, `' '` → `0`).

Recommendation: **A**. It matches the "no other conversion" scope and avoids `Number('')` pitfalls.
