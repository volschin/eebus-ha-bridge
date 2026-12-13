# evcc integration and patch inventory

The bridge imports [evcc-io/eebus-go](https://github.com/evcc-io/eebus-go)
from `rollup` at [e39be9c975ce](https://github.com/evcc-io/eebus-go/commit/e39be9c975ce).
The Go replacement selects the tested [bridge-integration revision](https://github.com/volschin/eebus-go/commit/b5da2f558df7)
`b5da2f558df7` from [volschin/eebus-go#10](https://github.com/volschin/eebus-go/pull/10).
The library keeps the evcc module path. SHIP (`465cecb4bca6`), SPINE
(`eb4f485f35df`) and zeroconf (`7a9cc31f7b82`) also come from evcc-io.

## Updating the stack

Fetch evcc's `rollup` into the library checkout. Compare the current base
with the effective replacement using `git diff e39be9c975ce b5da2f558df7 -- features usecases go.mod`.
Keep the fork's own CI. Check the behavior below against the new base,
then update both eebus-go versions in the bridge and run `go mod tidy`.
Renovate skips both eebus-go pins. Check the selected transport modules
with `go list -m all`.

Run the library and bridge race suites and the bridge gRPC integration
tests. The library's separate `interop` module exercises local SHIP peers.
Run `go test -race -count=1 -run 'Test(LPC|LPP|MPC|MGCP|Stress)/^fork-/^fork-' .`
there to exercise the patched stack on both sides. The full matrix also
includes legacy Enbility peers. In the initial comparison a legacy Energy
Guard could send a wrong-sign limit that the receiving system applied.
The evcc Energy Guard rejects those writes locally.

## What evcc supplies

The [previous inventory](https://github.com/volschin/eebus-ha-bridge/blob/b9cd98f/eebus-bridge/UPSTREAM_PATCHES.md)
records the original 15 commits. All remain in history. The integration
takes the following implementations directly from evcc.

| Previous contribution | evcc-io/eebus-go implementation |
|---|---|
| MRT and MOT (Enbility #232, #233) | #25, #24 and shared temperature handling in #174 |
| HVAC and Setpoint clients (#239) | #23, with write safeguards below |
| CRHT and CRHSF (#240, #241) | #22 and #21, including shared actors, setpoint IDs and unit conversion |
| MRHSF (#242 and volschin #4) | #20 and unique system function resolution in #97 |
| MDSF and CDSF (#246, #247) | #16 and #15 with shared system function handling |
| Runtime backports (volschin #9) | #5, #6, #12, #116 and #144 cover scenario concurrency, error wrapping and key filtering |

## Remaining differences

| Fork commit | Behavior required before retiring the change |
|---|---|
| `1579c15` | Match electrical characteristic IDs when present and deliver measurement invalidations carrying only a value state. |
| `9609fcd` | An Energy Guard read with missing watts returns unavailable. An explicit zero remains valid. With evcc #2 alone, Home Assistant could activate an inactive limit with a fabricated 0 W. |
| `9ac81be` | Expose HVAC and Setpoint write permissions. Abort on a failed full-list merge and preserve unrelated entries (volschin #1). Keep evcc's partial writes and guarded cache rollback (#117). |
| `b854361` | Retain CDT (Enbility #249 and volschin #1) pending [evcc #185](https://github.com/evcc-io/eebus-go/pull/185). Verify unique relations, complete constraints, step validation and accepted-result refresh before replacing it. The bridge still owns its existing DHW setpoint path. |
| `f954655` | Preserve independent CDSF mode and boost capabilities, unique mode IDs and refresh after acceptance (volschin #1–3). Preserve complete CRHT room-air state and mode-independent writes with range, step and presence checks (#5–6). Heating and DHW tolerate an omitted mode-change flag and reject explicit false. |
| `b5da2f5` | Use SPINE with [event snapshot isolation](https://github.com/evcc-io/spine-go/pull/92). The older pin races when an LPC notify updates a list while an event handler reads it. Retire this override once the evcc base includes the fix. |

## Known limitations

- The previous stack retained old entity references and heartbeat health on
  SHIP connection replacement ([SPINE #111](https://github.com/enbility/spine-go/pull/111)).
  The local interop tests exercise disconnect and reconnect. Simultaneous
  connection replacement still needs a separate check on the new stack
  for stale entities and a fresh remote heartbeat.
- `crhsf.CRHSF` exposes no public `WriteCapabilities` equivalent, so the bridge
  cannot ask upstream whether an operation-mode write is permitted. Room
  heating therefore keeps a read-only bridge inspector
  (`bridgeRoomHeatingSystemFunctionCapabilityInspector`,
  `internal/usecases/roomheatingsysfn_configuration.go`) that reads
  `HvacSystemFunctionDescriptionListData`/`HvacSystemFunctionListData` directly
  and fails closed on ambiguity. The inspector can be dropped once upstream
  offers a fail-closed capability API.
- `cdsf.CDSF.WriteCapabilities` deliberately returns zero capabilities with a
  nil error whenever required CDSF metadata is missing, ambiguous, or the
  device genuinely doesn't support the write (`usecases/ca/cdsf/public.go`).
  The bridge (`upstreamDHWSystemFunctionCapabilityInspector.State`,
  `internal/usecases/dhwsysfn_configuration.go`) has no way to tell these
  cases apart, so a DHW boost/mode write attempted in the narrow window right
  after connect — before CDSF's cache has populated — now surfaces as
  `FAILED_PRECONDITION` ("not writable") instead of the pre-migration
  `UNAVAILABLE` ("try again"). Fixing this needs an upstream API change
  (e.g. a distinguishable "not yet negotiated" return) — no bridge-side fix
  is possible without re-implementing the cache-population tracking this
  migration was designed to remove.
- `features/client.NewFeature` returns plain, unwrapped `errors.New(...)`
  values (e.g. `"local feature not found"`, `"remote feature not found"`) when
  a feature binding disappears mid-write (a disconnect race). These reach
  `mapUpstreamDHWWriteError` (`internal/usecases/dhwsysfn_upstream_boost.go`,
  `dhwsysfn_upstream_mode.go`) with no matchable sentinel, so they fall
  through to `codes.Internal` instead of `codes.Unavailable`. A bridge-side
  fix would require string-matching the error text, which is fragile across
  upstream revisions; the correct fix is an exported sentinel error from
  upstream's `NewFeature`.
