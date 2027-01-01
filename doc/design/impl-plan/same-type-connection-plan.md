# Same-Type Parameter Connection — Implementation Plan

> Design document: [doc/design/completed/same-type-connection.md](../completed/same-type-connection.md)
> Issue: #107
> Created 2027-01-01. The design document is final. This plan does not revisit its decisions.
> "Design: <section>" below points to a section of the design document's Design Considerations.

## Scope

All Functional Requirements (FR-1 to FR-6) and the resolved Design Considerations of the design document:

- A new pure-function module `client/ecs/component-handlers/internal/isDataTypeConnectable.js` whose main export `isDataTypeConnectable(outputType, inputType)` is the only definition of the compatibility rule: same type, `integer`→`real`, `real`→`integer` (FR-1, Design: "Where the compatibility function lives").
- `EntryConnectionHandler.addConnection()` returns `null` for an incompatible pair, with no `console.warn` and no UI notice (FR-2, Design: "Feedback when the model rejects a mismatched connection").
- `RecipeDeserializer._restoreConnections()` drops connections whose **current** types are incompatible with a "Dropped connection: …" warning and no longer emits the "Connection dataType differs from the current definition … — kept" warning (FR-5, Design: "Recipe-load warning for compatible connections whose saved type differs").
- `EntryExecutionService._resolveInputParams()` truncates a finite-number value toward zero for `real`→`integer` connections, written inline (FR-6, Design: "Execution-time conversion", "What counts as a 'finite number' for truncation").
- `useSystemState.isConnectingTarget()` only highlights entries with at least one type-compatible parameter in the opposite category (FR-3, Design: "How `isConnectingTarget()` determines compatible parameters").
- New query `useSystemState.isIncompatibleTarget(entryId, paramCategory, paramType)` and its use in `EntryParamBadge` (greyed-out class, clicks blocked) (FR-4, Design: "How a badge decides it is incompatible, and how clicks are blocked").
- Updating existing tests that rely on mismatched-type connections (none found, see "Current code check") and adding the tests listed in the design document's Acceptance Criteria.

## Out of scope

Taken from the design document's "Out of Scope". This plan does not implement:

- Re-checking or removing live connections in open tabs when a block definition's parameter type is edited in the settings screen. Only recipe loading (FR-5) re-validates persisted connections.
- Any execution-time type conversion other than `real`→`integer` truncation (FR-6): no string↔number or boolean coercion, and no run-time rejection of values that don't match the declared type.
- Marking `real`→`integer` (truncating) connections in `ConnectionView` / `ConnectionListView`.
- A user-configurable compatibility table.

Also not done (rejected options in the design document): a new `EntryHandlerFacade` API for the target check (Design: "How `isConnectingTarget()` determines compatible parameters", option B), a new prop on `EntryParamBadge` or a change to `EntryParamsRow` for FR-4, a `console.warn` or UI notice on model rejection, a separate "needs truncation" helper, string→number coercion of numeric strings, and keeping the "dataType differs … — kept" warning.

No new e2e tests are added; the design document does not ask for them.

## Current code check

The design document's Background matches the current code. Additional facts that affect the plan:

- `client/ecs/component-handlers/internal/` holds `EntryConnectionHandler.js`, `EntryHierarchyHandler.js`, `EntryParamHandler.js`. `isDataTypeConnectable.js` is new. `BlockDefinitionManager.DATA_TYPE_OPTIONS` lists `integer`, `real`, `boolean`, `string`. `EntryParamBadge` `PARAM_TYPE_LABELS` also lists `image` (see Notes for reviewer N1).
- `EntryConnectionHandler.addConnection(output, input, preferredId)` runs, in order: `_isValidEndpoint()` on both endpoints (`console.error` + `null`), `_endpointsMatch()` (`console.warn` + `null`), `_connectionExists()` (`console.warn` + `null`), then spawns the entity and increments `_connectionsTick`. It compares only the `dataType` strings carried by the endpoints; it does not look up the parameter definitions. `EntryHandlerFacade.addConnection()` delegates to it unchanged.
- `useSystemState.js` keeps `connectingSource` (`{ entryId, paramName, paramCategory, paramType }`) as **module-level** state shared by all callers, and gets `entryManager` through `inject('entryManager')`. `isConnectingTarget(entryId)` returns a `computed` that uses `entryManager.hasOutputParam()` / `hasInputParam()` and `hierarchyHandler.getSequenceNumber()`. `EntryHandlerFacade.getInputParamTypes()` / `getOutputParamTypes()` return `{ name: dataType }` (empty object when the entry has no params).
- `BlockItem.vue` and `ContainerItem.vue` render `EntryParamsRow` only when `(isSelected || isConnectingTargetValue) && hasParamsValue` and pass `isConnectingTargetValue` as `is-connecting-tgt`. So FR-3's "parameter row is not shown as a target" follows from `isConnectingTarget()` returning `false`; neither component needs a change.
- `EntryParamBadge.vue` root `div` handles `@click.stop="isParamLinkVisible && onConnect()"`; `onConnect()` branches `cancelConnection()` / `endConnection()` / `startConnection()`. The link button gets the classes `connected`, `connecting-src`, `connecting-tgt`.
- `RecipeDeserializer._restoreConnections()` checks, in order: entry alive, output param exists, input param exists, execution order; then reads the current types with `getOutputParam(...)?.dataType` / `getInputParam(...)?.dataType`, emits the "dataType differs … — kept" warning if either differs from the saved one, and calls `addConnection()` with the current types and `conn.id`.
- `EntryExecutionService._resolveInputParams()` copies `outputParam.value` for every connection whose input is the entry. `executeEntry()` passes the resolved params to both `executionLogService.addLog()` and `_executeBlock()` / `_executeContainer()`, so the log and the script see the same (truncated) value.
- `EntryParamHandler.setOutputParam()` stores `convertValue(value, dataType)` (`client/utils/common.js`). For a `real` output, `''`, `'abc'` and `NaN` become `0` and `'2.7'` becomes `2.7`; only `null` / `undefined` are kept as-is. So the non-finite pass-through cases of FR-6 cannot be produced through `setOutputParam()`; tests must inject them (see Phase 4 and Notes for reviewer N4).
- Existing tests that create connections use only same-type pairs (`integer`→`integer` in `EntryHandlerFacade.test.js`, `ConnectionView.test.js`, `EntryPersistanceService.test.js`; `boolean`→`boolean` in `EntryExecutionService.test.js`). No existing test relies on a mismatched connection, and no test asserts the "dataType differs … — kept" warning (checked by grep). No existing test covers `useSystemState` or `EntryParamBadge`.
- Bundled definitions (`appdata/settings/BlockDefinitions.json`): `Add`/`Sub`/`Mul`/`DivMod` are `integer`→`integer`; `Cos`/`Sin` take `Radians: real` and output `Result: real`; `Compare` takes `Operator: string`, `ValueA`/`ValueB: real` and outputs `Result: boolean`. The built-in `if-container` has input `Execute: boolean`. No bundled block has a `string` output, so the `string`→`boolean` tests use a test-local definition (see Phase 2).

## Phase overview

Phase 1 adds the rule without using it (no behavior change). The model/persistence changes come next, with recipe loading (FR-5) landing **before** the model guard (FR-2) so that there is no intermediate commit in which recipe loading silently loses an incompatible connection while still printing "— kept". Execution (FR-6) is independent. The UI comes last: first the View Model (`useSystemState`, FR-3 and the FR-4 query), then the badge (FR-4).

```mermaid
graph TD
  P1["Phase 1<br/>isDataTypeConnectable() module (FR-1)"]
  P2["Phase 2<br/>RecipeDeserializer drops incompatible connections (FR-5)"]
  P3["Phase 3<br/>addConnection() rejects incompatible pairs (FR-2)"]
  P4["Phase 4<br/>real→integer truncation in _resolveInputParams() (FR-6)"]
  P5["Phase 5<br/>useSystemState: isConnectingTarget() + isIncompatibleTarget() (FR-3, FR-4 query)"]
  P6["Phase 6<br/>EntryParamBadge greyed out / clicks blocked (FR-4)"]
  P1 --> P2 --> P3
  P1 --> P4
  P1 --> P5 --> P6
```

Phases 2–5 only depend on Phase 1 and may be done in any order that respects the arrows; the numbering is the recommended order.

---

## [Open] Phase 1: Add the `isDataTypeConnectable()` rule module

**Goal:** One pure definition of the FR-1 compatibility rule, unused by the rest of the code yet (behavior-preserving).

**Files to change:**

- `client/ecs/component-handlers/internal/isDataTypeConnectable.js` (new)
  - Default export (main export, file name matches it, per the naming convention) `isDataTypeConnectable(outputType, inputType)` returning `true` iff `outputType === inputType`, or `outputType === 'integer' && inputType === 'real'`, or `outputType === 'real' && inputType === 'integer'`.
  - JSDoc: arguments are in output→input order; this is the only definition of the rule (FR-1); extend it here if new compatible pairs are added.
  - Whether a named export is also provided is an implementation choice; all importers in later phases use the same form.

**Behavior that must not change:** everything — no existing module imports the new file in this phase.

**Tests to add / update:**

- `client/ecs/component-handlers/internal/__tests__/isDataTypeConnectable.test.js` (new), `describe('isDataTypeConnectable')`:
  - `it.each` over all 16 ordered pairs of `integer`/`real`/`boolean`/`string`, asserting `true` for exactly `integer→integer`, `real→real`, `boolean→boolean`, `string→string`, `integer→real`, `real→integer`, and `false` for the other 10 (AC FR-1).

**Completion criteria:**

- `npm test` passes.
- `npm run lint` passes.

---

## [Open] Phase 2: Recipe loading drops incompatible connections

**Goal:** `RecipeDeserializer._restoreConnections()` validates the current types with `isDataTypeConnectable()`, drops incompatible connections with a "Dropped connection: …" warning, and restores compatible ones silently (FR-5).

**Files to change:**

- `client/services/entry_persistance/RecipeDeserializer.js`
  - Import `isDataTypeConnectable` from `../../ecs/component-handlers/internal/isDataTypeConnectable.js`.
  - In `_restoreConnections()`, after the existing execution-order check (where `currentOutputType` / `currentInputType` are already read), replace the "Connection dataType differs from the current definition … — kept" block with: if `!isDataTypeConnectable(currentOutputType, currentInputType)`, push a warning starting with `Dropped connection: ` that names the connection (both endpoints' entry id and param name, and the two current types, e.g. `Dropped connection: incompatible data types (<outId>.<outParam> [<outType>] -> <inId>.<inParam> [<inType>])`) and `return`.
  - Keep calling `addConnection()` with the current `dataType`s and `conn.id` for compatible connections.
  - Update the method's JSDoc (mention type compatibility among the semantic checks).

**Behavior that must not change:**

- The existing drop cases and their warning texts (entry not found, output/input param no longer exists, execution order) and their order of evaluation.
- Restored endpoints take the **current** `dataType`s.
- Same-type connections restore exactly as today, with the same ids.
- `restoreRecipe()` return shape `{ entryCount, connectionCount, warnings }`.

**Tests to add / update:**

- `client/services/entry_persistance/__tests__/EntryPersistanceService.test.js`, new `describe('EntryPersistanceService connection type compatibility')`:
  - A context whose definitions are `blockDefinitionsRaw` plus a test-local category (built in the test file, not in `appdata/`) containing a block with a `string` output (e.g. `StrOut` → `Text: string`). Recipe: `StrOut` followed by an `if-container`; a connection `StrOut.Text` → `if-container.Execute` is pushed into `recipe.connections` of a recipe built with `buildRecipe()` (it cannot be created through `addConnection()` once Phase 3 lands). After `restoreRecipe()`, `getConnections(root)` does not contain it and `warnings` contains exactly one entry starting with `Dropped connection:` that names `Text` and `Execute` (AC FR-5, first sentence).
  - Recipe with `Cos` → `Add` (`Result: real` → `NumberA: integer`) and `Add` → `Cos` (`Result: integer` → `Radians: real`) at valid execution order: both connections are restored, `warnings` is `[]` (AC FR-5, second sentence).
  - Recipe with a `Cos.Result` → `Add.NumberA` connection whose saved endpoints say `integer`→`integer`: restored with no warning, and the restored endpoints carry the current types `real` / `integer` (AC FR-5, third sentence).
- Existing tests in the file stay unchanged (all are `integer`→`integer`).

**Completion criteria:**

- `npm test` passes.
- `npm run lint` passes.
- Manual check with `npm run electron:start`: load a recipe file hand-edited to contain a `Compare.Result` (boolean) → `Cos.Radians` (real) connection → the connection is not shown and the load reports a "Dropped connection: …" warning; a recipe with `Cos` → `Add` loads with its connection and no warning.

---

## [Open] Phase 3: `addConnection()` rejects incompatible pairs

**Goal:** The model refuses incompatible connections for every caller (FR-2).

**Files to change:**

- `client/ecs/component-handlers/internal/EntryConnectionHandler.js`
  - Import `isDataTypeConnectable` from `./isDataTypeConnectable.js`.
  - In `addConnection()`, after both `_isValidEndpoint()` checks (so both `dataType`s are non-empty strings) and before spawning, `return null` when `!isDataTypeConnectable(output.dataType, input.dataType)`. No `console.warn`, no `console.error` (Design: "Feedback when the model rejects a mismatched connection"). Placement relative to the self-connection / duplicate checks is an implementation choice; it must run before `_world.spawn()`.
  - Update the JSDoc of `addConnection()` (returns `null` on an incompatible type pair) and the class comment (connections only link compatible types, see `isDataTypeConnectable()`).
- `client/ecs/component-handlers/EntryHandlerFacade.js`: JSDoc of `addConnection()` only (mention the type rule). No code change.

**Behavior that must not change:**

- Existing validation failures and their `console.error` / `console.warn` calls.
- Successful connections: returned id, `preferredId` handling, copied endpoints, one `connectionsTick` increment.
- `useSystemState.endConnection()` still ignores the return value and calls `cancelConnection()`.

**Tests to add / update:**

- `client/ecs/component-handlers/__tests__/EntryHandlerFacade.test.js`, new `describe('EntryHandlerFacade.addConnection type compatibility')`:
  - `string` output → `boolean` input returns `null`; `getConnections(root)` is unchanged; `connectionsTick.value` is unchanged; `console.warn` is not called (spy) (AC FR-2).
  - `integer`→`real`, `real`→`integer`, and each of the four same-type pairs return a string id and add one connection each (AC FR-2).
- Existing `connect()` helpers in `EntryHandlerFacade.test.js` and `ConnectionView.test.js` use `integer`→`integer` and stay unchanged.

**Completion criteria:**

- `npm test` passes.
- `npm run lint` passes.
- No UI change is expected in this phase (the UI still offers incompatible badges until Phase 5/6; clicking one now silently creates nothing). No manual check is required.

---

## [Open] Phase 4: `real`→`integer` truncation at execution time

**Goal:** `_resolveInputParams()` truncates a finite-number upstream value toward zero for a `real` output connected to an `integer` input; everything else passes through unchanged (FR-6).

**Files to change:**

- `client/services/entry_execution/EntryExecutionService.js`
  - In `_resolveInputParams()`, inside the loop, after reading `outputParam`: let `value = outputParam.value`; if `conn.output.dataType === 'real' && conn.input.dataType === 'integer' && typeof value === 'number' && Number.isFinite(value)`, set `value = Math.trunc(value)`; assign `result[conn.input.paramName] = value`. Written inline, no helper (Design: "Where the compatibility function lives"). The types are read from the connection endpoints; see Notes for reviewer N3.
  - Update the JSDoc of `_resolveInputParams()` to describe the truncation.
  - The design document lists `EntryExecutionService` among the importers of `isDataTypeConnectable()`, but FR-6 as specified needs only the inline `real`/`integer` check. See Notes for reviewer N2; the plan does not add an unused import.

**Behavior that must not change:**

- Static input params when no connection exists; same-type and `integer`→`real` connections pass the value unchanged.
- `EntryParamHandler` values are never mutated by resolution (the upstream output param keeps `2.7`).
- `executeEntry()` passes the same resolved object to `addLog()` and to the block/container execution.

**Tests to add / update:**

- `client/services/entry_execution/__tests__/EntryExecutionService.test.js`, new `describe('EntryExecutionService real to integer truncation')`, using a test-local `entryDefinitionService` (like `buildEntryDefinitionService()`) with a `RealOut` block (`Value: real` output), an `IntIn` block (`N: integer` input), an `IntOut` block (`Value: integer` output) and a `RealIn` block (`X: real` input), and a real `ExecutionLogService` (or a spy on `addLog`):
  - `RealOut.Value = 2.7` → `IntIn.N`: `executeScript` is called with `{ N: 2 }`; the log entry's input params show `N: 2`; `getOutputParam(RealOut, 'Value').value` is still `2.7` (AC FR-6).
  - `-2.7` → `-2` (AC FR-6).
  - `IntOut.Value = 3` → `RealIn.X`: `executeScript` receives `{ X: 3 }` (AC FR-6).
  - `it.each([null, '', NaN, 'abc', '2.7'])` for `RealOut` → `IntIn`: the value reaches `executeScript` unchanged (`Object.is` for `NaN`). Because `setOutputParam()` converts values for a `real` param (see "Current code check"), these cases inject the value with `vi.spyOn(entryManager, 'getOutputParam')` returning `{ value, dataType: 'real' }` for the upstream entry (AC FR-6). See Notes for reviewer N4.
- The existing `boolean`→`boolean` if-container test stays unchanged.

**Completion criteria:**

- `npm test` passes.
- `npm run lint` passes.
- Manual check with `npm run electron:start`: connect `Cos.Result` → `Add.NumberA`, run with a `Radians` value giving a non-integer cosine (e.g. `0.5` → `0.877…`) → the execution log shows `NumberA: 0` for `Add` while `Cos`'s output stays `0.877…`. (Bundled `Cos`/`Sin` outputs are always in `[-1, 1]`, so the negative case `-2.7` → `-2` is covered by the unit test only.)

---

## [Open] Phase 5: Type-aware connection targets in `useSystemState`

**Goal:** While connecting, only entries with at least one compatible parameter in the opposite category are targets (FR-3), and the View Model exposes `isIncompatibleTarget()` for FR-4.

**Files to change:**

- `client/composables/useSystemState.js`
  - Import `isDataTypeConnectable` from `../ecs/component-handlers/internal/isDataTypeConnectable.js`.
  - `isConnectingTarget(entryId)`: replace the `hasOutputParam()` / `hasInputParam()` guards. When the source category is `input`, iterate `Object.values(entryManager.getOutputParamTypes(entryId))` and require at least one `candidateType` with `isDataTypeConnectable(candidateType, connectingSource.value.paramType)`, then `dstSeq < srcSeq`. When the source is `output`, iterate `getInputParamTypes(entryId)` with `isDataTypeConnectable(connectingSource.value.paramType, candidateType)`, then `dstSeq > srcSeq`. An empty map means not a target (Design: "How `isConnectingTarget()` determines compatible parameters").
  - New `isIncompatibleTarget(entryId, paramCategory, paramType)` returning a `computed` that is `true` only if `connectingSource.value !== null`, `isConnectingTarget(entryId).value` is `true`, `paramCategory !== connectingSource.value.paramCategory`, and `isDataTypeConnectable()` returns `false` for the pair in output→input order (source `output`: `(connectingSource.paramType, paramType)`; source `input`: `(paramType, connectingSource.paramType)`). It does not compare types itself (Design: "How a badge decides it is incompatible…").
  - Add `isIncompatibleTarget` to the returned object in the `// connection` group.

**Behavior that must not change:**

- `isConnectingTarget()` still returns `false` with no connection in progress, when either sequence number is `null`, and when the execution order is wrong.
- Entries with a compatible parameter are highlighted as today; `EntryParamsRow` still lists all opposite-category params of a target (FR-4 first sentence).
- `isConnectingSource()`, `isConnectedEndPoint()`, `startConnection()`, `cancelConnection()`, `endConnection()`, `resetState()` and the drag & drop / selection / log APIs.
- `BlockItem.vue`, `ContainerItem.vue`, `EntryParamsRow.vue` are not changed.

**Tests to add / update:**

- `client/composables/__tests__/useSystemState.test.js` (new). The composable calls `inject('entryManager')`, so the tests obtain it by mounting a minimal host component with `provide: { entryManager }` (real `EntryHandlerFacade` with a test-local `entryDefinitionService`). `connectingSource` is module-level, so `afterEach` calls `cancelConnection()`.
  - `describe('useSystemState.isConnectingTarget')`:
    - Source `string` output on entry S; a later entry with only `integer`/`real`/`boolean` inputs → `false`; a later entry with at least one `string` input → `true` (AC FR-3).
    - Source `integer` output → later entries with an `integer` input and with a `real` input → `true`; source `real` output → later entry with an `integer` input → `true` (AC FR-3).
    - Source `integer` **input** on entry D → an earlier entry with a `real` output → `true`; an earlier entry with only a `boolean` output → `false` (input-side order of arguments).
    - Unchanged conditions: wrong execution order → `false` even with a compatible param; entry with no params in the opposite category → `false`; no connection in progress → `false`.
  - `describe('useSystemState.isIncompatibleTarget')`:
    - Source `string` output; on a target entry that has a `string` and a `boolean` input: `(entry, 'input', 'boolean')` → `true`, `(entry, 'input', 'string')` → `false` (AC FR-4).
    - Same-category param (`'output'`) → `false`; entry that is not a target (wrong order) → `false`; no connection in progress → `false`.
    - Source `input` side: a `boolean` output on an earlier target entry that also has a compatible output → `true`.

**Completion criteria:**

- `npm test` passes.
- `npm run lint` passes.
- Manual check with `npm run electron:start`: start a connection from `Compare.Result` (boolean) → later `Add`/`Cos` blocks are not highlighted and show no parameter row; a later `if-container` is highlighted and its row lists `Execute`. Start from `Cos.Result` (real) → later `Add` and `Cos` blocks are highlighted (AC FR-3).

---

## [Open] Phase 6: Greyed-out, non-clickable incompatible badges

**Goal:** On a highlighted target, incompatible badges are greyed out and ignore clicks; compatible badges behave as today (FR-4).

**Files to change:**

- `client/components/EntryParamBadge.vue`
  - Take `isIncompatibleTarget` from `useSystemState()`; add `const isIncompatibleTgt = computed(() => isIncompatibleTarget(props.entryId, props.paramCategory, props.paramType).value)`.
  - Add an `incompatible` class to the root `.entry-param-badge` when `isIncompatibleTgt` is `true` (combined with the existing `paramTypeClass` binding).
  - `onConnect()`: `return` first when `isIncompatibleTgt.value` is `true`, so neither `endConnection()` nor the fallback `startConnection()` runs. The `cancelConnection()` branch is never reached for an incompatible badge because the connecting source itself is never incompatible.
  - CSS: `.entry-param-badge.incompatible` is visibly greyed out (e.g. reduced `opacity`, `cursor: not-allowed` on the badge and its clickable children), consistent with the existing disabled styling in other components. See Notes for reviewer N5 for the link-button blink.
  - Return `isIncompatibleTgt` from `setup()`.
  - No new prop; `EntryParamsRow.vue` unchanged.

**Behavior that must not change:**

- With no connection in progress, the badge renders and behaves exactly as today (no `incompatible` class; click starts a connection).
- Compatible badges on a target call `endConnection()` as today; clicking the source badge cancels.
- Display modes: type label (mode 1), link button (modes 1, 2), name (modes 2, 3); `ConnectionListView` hover list.

**Tests to add / update:**

- `client/components/__tests__/EntryParamBadge.test.js` (new), `describe('EntryParamBadge incompatible target')`. Mount with `provide: { entryManager }` (real `EntryHandlerFacade`, test-local definitions), `displayMode: 2`, `ConnectionListView` stubbed; start a connection through `useSystemState().startConnection()` obtained from a host component with the same `provide`; `afterEach` cancels the connection.
  - With a `string` output source, a badge for a `boolean` input on a target entry (that also has a `string` input) has the `incompatible` class; the `string` badge does not (AC FR-4).
  - Clicking the incompatible badge: `getConnections(root)` is unchanged, `connectionsTick` is unchanged, and `getConnectingSource` still equals the original source (no new connection started, not cancelled) (AC FR-4).
  - Clicking the compatible badge creates exactly one connection with the expected endpoints and ends the connecting state (AC FR-4).
  - With no connection in progress, no badge has the `incompatible` class.

**Completion criteria:**

- `npm test` passes.
- `npm run lint` passes.
- Manual check with `npm run electron:start`: start a connection from `Cos.Result` (real) → a later `Compare` block is highlighted; its `ValueA`/`ValueB` badges are normal and `Operator` (string) is greyed out. Clicking `Operator` does nothing and the connection stays in progress; clicking `ValueA` creates the connection. Start a connection from an `Add` input → earlier blocks' badges are greyed out or normal according to FR-1 (AC FR-4).

---

## Acceptance Criteria

| # | Criterion (from the design document) | FR | Phase | Covered by |
|---|---|---|---|---|
| AC1 | A unit test of the compatibility function covers all 16 pairs; exactly the 4 same-type pairs, `integer`→`real` and `real`→`integer` are compatible. | FR-1 | 1 | `isDataTypeConnectable.test.js` `isDataTypeConnectable` |
| AC2 | `addConnection()` with `string`→`boolean` returns `null`, `getConnections()` unchanged, no `connectionsTick` increment; `integer`→`real`, `real`→`integer` and same-type pairs return an id. | FR-2 | 3 | `EntryHandlerFacade.test.js` `EntryHandlerFacade.addConnection type compatibility` |
| AC3 | Connecting from a `string` output: a later entry with only `integer`/`real`/`boolean` inputs is not highlighted and its row is not shown as a target; an entry with a `string` input is highlighted. From an `integer`/`real` source, entries with `integer`/`real` params in the opposite category are highlighted. | FR-3 | 5 | `useSystemState.test.js` `useSystemState.isConnectingTarget`; row visibility: Phase 5 manual check (see N6) |
| AC4 | On a highlighted target, incompatible badges are greyed out; clicking one creates no connection and leaves the connection in progress unchanged; clicking a compatible badge creates the connection. | FR-4 | 5, 6 | `useSystemState.test.js` `useSystemState.isIncompatibleTarget`; `EntryParamBadge.test.js` `EntryParamBadge incompatible target`; Phase 6 manual check |
| AC5 | A recipe with a `string`→`boolean` connection (current definitions) restores without it and returns a "Dropped connection: …" warning naming it; `integer`→`real` and `real`→`integer` restore; a compatible connection whose saved types differ restores with no warning. | FR-5 | 2 | `EntryPersistanceService.test.js` `EntryPersistanceService connection type compatibility` |
| AC6 | `real` `2.7` → `integer` gives `2`, `-2.7` gives `-2`, the log shows the truncated value; `integer`→`real` passes `3` as `3`; `null`, `''`, `NaN`, `'abc'`, `'2.7'` pass through unchanged. | FR-6 | 4 | `EntryExecutionService.test.js` `EntryExecutionService real to integer truncation`; Phase 4 manual check |
| AC7 | `npm test` and `npm run lint` pass; existing connection, recipe and execution tests are updated where they relied on mismatched types. | all | 1–6 | Completion criteria of every phase (no existing test relies on mismatched types, see "Current code check") |

## Notes for reviewer

- **N1: `image` type.** `EntryParamBadge` `PARAM_TYPE_LABELS` has an `image` entry although `BlockDefinitionManager.DATA_TYPE_OPTIONS` does not. FR-1 as written makes `image` compatible only with `image` (the `O === I` clause). The plan implements FR-1 literally and tests only the 16 pairs of the four documented types. Please confirm no other behavior is expected for `image` (or for unknown / empty types, which are rejected unless identical; `_isValidEndpoint()` already rejects empty `dataType`).
- **N2: `EntryExecutionService` importing `isDataTypeConnectable()`.** Design: "Where the compatibility function lives" lists `EntryExecutionService` as an importer, but FR-6 only needs the inline `real`→`integer` check and no other use of the rule in `_resolveInputParams()` is specified (e.g. no skipping of incompatible connections at run time — that would be a run-time rejection, which is out of scope). The plan does not add an unused import, which would also fail `npm run lint` if `no-unused-vars` is enabled. Please say if a specific use was intended.
- **N3: Which types `_resolveInputParams()` reads.** FR-6 says "when a connection's output is `real`, its input is `integer`". The plan uses the connection endpoints' stored `conn.output.dataType` / `conn.input.dataType`. They equal the current definitions for connections made in the UI or restored from a recipe (restore writes the current types). They can differ only after a parameter type is edited in the settings screen with the recipe open, which is out of scope. Reading the current param types (`getOutputParam().dataType` / `getInputParamTypes()`) instead would be an equally valid reading; please confirm the choice.
- **N4: Non-finite values cannot reach `_resolveInputParams()` through `setOutputParam()`.** `EntryParamHandler.setOutputParam()` applies `convertValue()`, which turns `''`/`'abc'`/`NaN` into `0` and `'2.7'` into `2.7` for a `real` output, so in the running app only `null`/`undefined` (and `±Infinity` via `parseFloat`) reach the truncation check as non-finite. The pass-through rule is still implemented as specified, and the AC6 pass-through tests inject the values with a spy on `getOutputParam()`. Please confirm that testing with an injected value is acceptable, and that changing `convertValue()` is not expected (the plan does not change it).
- **N5: Link-button look on a greyed-out badge.** A greyed-out badge is on a target entry, so its link button still gets the `connecting-tgt` class and blinks. The design document only says "greyed out (visually distinct from compatible badges)". The plan greys out the whole badge and leaves the `connecting-tgt` class logic unchanged; whether the blink should be suppressed for incompatible badges (e.g. `.entry-param-badge.incompatible .link-button.connecting-tgt { animation: none }`) is left to the reviewer.
- **N6: Test for "its parameter row is not shown as a target".** This follows from `isConnectingTarget()` returning `false`, because `BlockItem.vue` / `ContainerItem.vue` gate `EntryParamsRow` on it and are unchanged. The plan tests `isConnectingTarget()` directly and checks the row in the Phase 5 manual check; there is no existing `BlockItem` component test to extend. If a component-level test is wanted, it would be a new `BlockItem.test.js`. Note that a **selected** non-target entry still shows its row in the normal (non-target) mode, as today.
- **N7: Connecting source with no `paramType`.** `EntryParamBadge` `paramType` defaults to `null`, and `startConnection()` stores it as-is. With a `null` source type, `isDataTypeConnectable()` returns `false` for every candidate, so no entry is a target. Definitions always carry a type in practice; the plan adds no special handling.
- **N8: Position and wording of the FR-5 warning.** The design document requires a "Dropped connection: …" warning that names the connection. The plan places the type check after the existing execution-order check (where the current types are already read) and proposes the wording shown in Phase 2; please adjust if a different order or text is preferred.
