# evcc integration and patch inventory

The bridge imports [evcc-io/eebus-go](https://github.com/evcc-io/eebus-go)
from `rollup` at [2c2e996bf1fd](https://github.com/evcc-io/eebus-go/commit/2c2e996bf1fd).
The Go replacement selects [d51d56f2653d](https://github.com/volschin/eebus-go/commit/d51d56f2653d)
from [volschin/eebus-go#11](https://github.com/volschin/eebus-go/pull/11).
It includes [evcc-io/eebus-go#207](https://github.com/evcc-io/eebus-go/pull/207)
at `dc4226201346`. The library keeps the evcc module path and selects
SHIP `v1.0.0`, SPINE `d993f03f0a8b` and zeroconf `v3.1.0`.

## Updating the stack

Fetch evcc's `rollup` into the library checkout. Compare the current base
with the effective replacement using `git diff dc4226201346 d51d56f2653d -- features usecases go.mod`.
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
| Electrical characteristic filters and measurement invalidations | #203 matches characteristic and connection IDs when present and delivers invalidations carrying only a value state |
| SPINE event snapshot isolation | The selected SPINE revision includes [evcc-io/spine-go#92](https://github.com/evcc-io/spine-go/pull/92) |

## Remaining differences

| Fork commit | Behavior required before retiring the change |
|---|---|
| `9609fcd` | An Energy Guard read with missing watts returns unavailable. An explicit zero remains valid. With evcc #2 alone, Home Assistant could activate an inactive limit with a fabricated 0 W. |
| `9ac81be` | Expose HVAC and Setpoint write permissions and preserve the HVAC merge-error classification used by the bridge. Full-list merge safeguards use evcc #224 and #207. |
| `b854361` | Retain the fork CDT with complete constraint and step validation. [evcc #185](https://github.com/evcc-io/eebus-go/pull/185) is in the base and #207 adds shared write checks. The bridge continues to use its own DHW setpoint path. |
| `f954655` | Preserve independent CDSF mode and boost capabilities, unique mode IDs and refresh after acceptance (volschin #1–3). Preserve complete CRHT room-air state and mode-independent writes with range, step and presence checks (#5–6). Heating and DHW tolerate an omitted mode-change flag and reject explicit false. |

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
