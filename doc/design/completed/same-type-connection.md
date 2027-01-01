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

So `boolean` and `string` connect only to the same type. The rule is defined in exactly one place, `isDataTypeConnectable()` in `client/ecs/component-handlers/internal/isDataTypeConnectable.js`, so it can be extended later.

**FR-2 Model-level enforcement.**
`EntryConnectionHandler.addConnection()` (and so `EntryHandlerFacade.addConnection()`) rejects an incompatible output/input pair. It returns `null` and creates no connection, the same way it handles other validation failures, but without a `console.warn` and with no UI notice (see Design Considerations). This applies to every caller: the UI, recipe loading, and tests.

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

Compatible badges behave as they do today. The incompatible state is exposed by `useSystemState.isIncompatibleTarget()` and its value is decided by `isDataTypeConnectable()` (see Design Considerations).

**FR-5 Recipe loading drops incompatible connections.**
`RecipeDeserializer._restoreConnections()` checks the **current** definitions' types of both endpoints against FR-1. It drops an incompatible connection and adds a warning, in the same way as the existing "Dropped connection: …" cases. A connection whose current types are compatible (including `integer`↔`real`) is restored with no warning, even if its saved types differ from the current definitions. The existing "Connection dataType differs from the current definition … — kept" warning is removed (see Design Considerations).

**FR-6 `real`→`integer` truncation at execution time.**
In `EntryExecutionService._resolveInputParams()` (where this check is written inline), when a connection's output is `real`, its input is `integer`, and the upstream value is a finite number, the value passed to the input is truncated toward zero (`Math.trunc`): `2.7`→`2`, `-2.7`→`-2`.
- `integer`→`real` and same-type connections pass the value through unchanged.
- If the upstream value is not a finite number (empty, `null`/`undefined`, `NaN`, any string returned by a script, including numeric strings such as `'2.7'`), it is passed through unchanged with no conversion. "Finite number" means `typeof value === 'number' && Number.isFinite(value)`.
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
| FR-5 | Loading a recipe that contains a `string`→`boolean` connection (according to current definitions) restores the recipe without that connection and returns a "Dropped connection: …" warning naming it. A recipe with `integer`→`real` and `real`→`integer` connections restores both. A compatible connection whose saved types differ from the current definitions (e.g. saved `integer`→`integer`, now `real`→`integer`) is restored with no warning. |
| FR-6 | With a `real` output whose value is `2.7` connected to an `integer` input, the script receives `2`. A value of `-2.7` gives `-2`. The execution log shows the truncated value. An `integer`→`real` connection passes `3` as `3`. A `real` output with value `null`, `''`, `NaN`, `'abc'` or the numeric string `'2.7'` is passed through unchanged. |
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

### [Resolved] Where the compatibility function lives
Decision: a small standalone pure-function module, `client/ecs/component-handlers/internal/isDataTypeConnectable.js`, whose main export is the function `isDataTypeConnectable(outputType, inputType)` (file name matches the function, per the naming convention). It implements FR-1 and is the only definition of the rule. `EntryConnectionHandler`, `useSystemState`, `RecipeDeserializer` and `EntryExecutionService` import it. (`EntryParamBadge` does not import it: it reads the result through `useSystemState.isIncompatibleTarget()`, see "How a badge decides it is incompatible".) The `real`→`integer` "needs truncation" check (FR-6) is **not** a separate helper: it is written inline in `EntryExecutionService._resolveInputParams()`.
Reason: the user chose B and asked for the truncation rule to live in `_resolveInputParams()`. A pure module gives one shared definition with no layering inversion (the ECS layer does not import a service-layer class) and directly covers the FR-1 16-pair unit test. Keeping truncation inline keeps the conversion concern next to the only place that converts values.

### [Resolved] How `isConnectingTarget()` determines compatible parameters
Decision: A. The check stays inside `useSystemState.isConnectingTarget()`; no new `EntryHandlerFacade` API is added. The existing `hasInputParam()` / `hasOutputParam()` guards are replaced by a loop over the values of `entryManager.getOutputParamTypes(entryId)` (when the source is an input) or `entryManager.getInputParamTypes(entryId)` (when the source is an output). Each type is tested with `isDataTypeConnectable()`, with the arguments in output→input order:
- source is `input`: `isDataTypeConnectable(candidateType, connectingSource.paramType)`
- source is `output`: `isDataTypeConnectable(connectingSource.paramType, candidateType)`

The entry is a target only if at least one parameter passes and the existing execution-order condition (`dstSeq < srcSeq` / `dstSeq > srcSeq`) holds. An entry with no parameters in the opposite category yields an empty map, so it is still not a target. FR-3 acceptance tests exercise this through the `useSystemState` composable.
Reason: the user chose A for the reason given in the recommendation: it is a small, local change that reuses the getters `EntryParamsRow` already uses. If another caller later needs the same query, it can be moved into the facade (option B) then.

### [Resolved] How a badge decides it is incompatible, and how clicks are blocked
Decision: A, with the incompatible state held in `useSystemState` as View Model state and its value decided on the Model side.
- `useSystemState` exposes a new query `isIncompatibleTarget(entryId, paramCategory, paramType)` that returns a `computed`, following the pattern of `isConnectingSource()` / `isConnectingTarget()`. It is `true` only if all of these hold:
  - a connection is in progress (`connectingSource` is not `null`)
  - `isConnectingTarget(entryId)` is `true`
  - `paramCategory` is opposite to `connectingSource.paramCategory`
  - `isDataTypeConnectable()` returns `false` for the pair, with the arguments in output→input order (source `output`: `isDataTypeConnectable(connectingSource.paramType, paramType)`; source `input`: `isDataTypeConnectable(paramType, connectingSource.paramType)`)
- The compatibility value comes only from the Model-side rule `isDataTypeConnectable()` (`client/ecs/component-handlers/internal/isDataTypeConnectable.js`). `useSystemState` only puts the connecting source and the candidate parameter into output→input order and passes them on. It does not compare types itself.
- `EntryParamBadge` makes no type decision and does not import `isDataTypeConnectable()`. It reads `isIncompatibleTarget(props.entryId, props.paramCategory, props.paramType)` into a local `isIncompatibleTgt`, adds a CSS class (e.g. `incompatible`) to show the badge greyed out, and returns early from `onConnect()` when it is `true`. The guard blocks both `endConnection()` and the fallback `startConnection()` branch, so clicking a greyed-out badge does not silently start a new connection. The `cancelConnection()` branch is unaffected, because the connecting source itself is never incompatible.
- No prop is added to `EntryParamBadge`, and `EntryParamsRow` is unchanged for FR-4. The query depends only on the connecting state and the badge's own props, so it gives the same result in every display mode. When no connection is in progress it is `false`, and the badge behaves as today.
- FR-4 tests: unit tests of `isIncompatibleTarget()` through the `useSystemState` composable, and component tests of `EntryParamBadge` for the greyed-out class and the blocked clicks.

Reason: the user chose A and asked that the incompatible state live in `useSystemState` as a View Model, while its value is decided on the Model side. Keeping the query in `useSystemState` matches how the badge already reads connecting state, and leaving the rule in `isDataTypeConnectable()` keeps one definition of FR-1 that the UI and `addConnection()` (FR-2) share.

### [Resolved] Feedback when the model rejects a mismatched connection
Decision: `EntryConnectionHandler.addConnection()` returns `null` for a type mismatch (FR-2). It does **not** call `console.warn`, and there is no notice in the UI. `useSystemState.endConnection()` stays as it is (it ignores the return value and calls `cancelConnection()`).
Reason: the `null` return is the contract that matters. No caller needs more:
- UI: FR-3/FR-4 stop the user from clicking an incompatible badge, so `endConnection()` never sends a mismatched pair.
- Recipe loading: `RecipeDeserializer._restoreConnections()` checks compatibility (FR-5) *before* calling `addConnection()` and adds its own "Dropped connection: …" warning, so the user is already told.
- Tests: they assert the `null` return directly.

A mismatch can therefore reach `addConnection()` only through a bug, and the user confirmed that a console warning is not needed for that case.

### [Resolved] What counts as a "finite number" for truncation
Decision: A. In `EntryExecutionService._resolveInputParams()`, a `real`→`integer` value is truncated only when `typeof value === 'number' && Number.isFinite(value)`. Every other value passes through unchanged, including numeric strings such as `'2.7'` (FR-6).
Reason: the user chose A. It is strict and predictable, matches the Out of Scope rule that there is no conversion other than `real`→`integer` truncation (no string→number coercion), and avoids `Number('')` / `Number(' ')` turning into `0`.

### [Resolved] Recipe-load warning for compatible connections whose saved type differs
Decision: B. `RecipeDeserializer._restoreConnections()` no longer adds the "Connection dataType differs from the current definition … — kept" warning. A connection whose current types are compatible (FR-1) is restored silently, even if its saved `dataType`s differ from the current definitions (e.g. saved `integer`→`integer`, now `real`→`integer`). As today, the restored endpoints take the **current** `dataType`s. Only incompatible connections produce a warning ("Dropped connection: …", FR-5).
Reason: the user chose B: fewer warnings, and only real problems are reported. A compatible connection is valid, so the warning is removed.
