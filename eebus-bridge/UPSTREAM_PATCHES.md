# Upstream patch inventory

The bridge currently pins commit `ad71b3c94e11` from the
`github.com/volschin/eebus-go` branch `bridge-integration` because the required
upstream changes have not been merged.

Upstream base: [`enbility/eebus-go v0.8.0`](https://github.com/enbility/eebus-go/releases/tag/v0.8.0)
(`986d623190dc`), together with SHIP v0.7.0 and SPINE v0.8.0.
All 15 heating and hot-water patch commits below are ancestors of the pinned
fork revision. That revision also includes the event filtering, error wrapping,
and scenario concurrency backports from
[volschin/eebus-go#9](https://github.com/volschin/eebus-go/pull/9).

| Patch | Upstream base | Pinned commit | Purpose | Removal condition |
|---|---|---|---|---|
| [enbility/eebus-go#232](https://github.com/enbility/eebus-go/pull/232) | `363db3c5c262` | `165f97dcd85d` | Monitoring of Room Temperature (MRT) client | Remove this patch after #232 is merged into an eebus-go revision used by the bridge. |
| [enbility/eebus-go#233](https://github.com/enbility/eebus-go/pull/233) | `363db3c5c262` | `34acc61a3015` | Monitoring of Outdoor Temperature (MOT) client | Remove this patch after #233 is merged into an eebus-go revision used by the bridge. |
| [enbility/eebus-go#239](https://github.com/enbility/eebus-go/pull/239) | `363db3c5c262` | `237461d19a74` | HVAC and Setpoint client features, including write-operation gates and partial/full-list handling | Remove this patch after #239 is merged into an eebus-go revision used by the bridge. |
| [enbility/eebus-go#240](https://github.com/enbility/eebus-go/pull/240) | `363db3c5c262` + #239 | `c72bfd7684db` | Configuration of Room Heating Temperature (CRHT), including result callbacks and fail-closed entity resolution | Remove this patch after #240 is merged into an eebus-go revision used by the bridge. |
| [enbility/eebus-go#241](https://github.com/enbility/eebus-go/pull/241) | `363db3c5c262` + #239 | `c6415cc1680b` | Configuration of Room Heating System Function (CRHSF), including relation-safe writes and result callbacks | Remove this patch after #241 is merged into an eebus-go revision used by the bridge. |
| [enbility/eebus-go#242](https://github.com/enbility/eebus-go/pull/242) | `363db3c5c262` + #239 | `a5640012fbd6` | Monitoring of Room Heating System Function (MRHSF) client | Remove this patch after #242 is merged into an eebus-go revision used by the bridge. |
| [enbility/eebus-go#246](https://github.com/enbility/eebus-go/pull/246) | `363db3c5c262` | `327bff5d0ac3` | Monitoring of DHW System Function (MDSF) client | Remove this patch after #246 is merged into an eebus-go revision used by the bridge. |
| [enbility/eebus-go#247](https://github.com/enbility/eebus-go/pull/247) | `363db3c5c262` | `7dc3d134d968` | Configuration of DHW System Function (CDSF), including relation-safe writes and result callbacks | Remove this patch after #247 is merged into an eebus-go revision used by the bridge. |
| [enbility/eebus-go#249](https://github.com/enbility/eebus-go/pull/249) | `363db3c5c262` + #239 | `8659252c6d26` | Configuration of DHW Temperature (CDT) contribution with validated full-list writes | Remove this patch after #249 is merged into an eebus-go revision used by the bridge. |
| [volschin/eebus-go#1](https://github.com/volschin/eebus-go/pull/1) | `7dc3d134d968` | `8a29b1ba99f0` | Fail-closed list merges, payload-level write tests, and stricter CDSF/CDT integration | Remove this patch after the corresponding follow-ups are merged upstream. |
| [volschin/eebus-go#2](https://github.com/volschin/eebus-go/pull/2) | `a5640012fbd6` | `8f497bffeeb4` | Structured CDSF write capabilities and post-acceptance list refresh | Remove this patch after equivalent CDSF capability and refresh APIs are merged upstream. |
| [volschin/eebus-go#3](https://github.com/volschin/eebus-go/pull/3) | `8f497bffeeb4` | `2845a153ae11` | Independent fail-closed capability resolution for optional CDSF scenarios | Remove this patch together with #2 after equivalent capability semantics are merged upstream. |
| [volschin/eebus-go#4](https://github.com/volschin/eebus-go/pull/4) | `2845a153ae11` | `b40877d34a63` | Fail-closed MRHSF resolution when an HVAC room exposes multiple heating system functions | Remove this patch after equivalent MRHSF ambiguity handling is merged upstream. |
| [volschin/eebus-go#5](https://github.com/volschin/eebus-go/pull/5) | `b40877d34a63` | `930469d6dd8e` | Complete, presence-safe CRHT room-air setpoint state with shared-ID deduplication and fail-closed ambiguity handling | Remove this patch after an equivalent CRHT state API is merged upstream. |
| [volschin/eebus-go#6](https://github.com/volschin/eebus-go/pull/6) | `930469d6dd8e` | `3c6795b4d157` | Mode-independent, relation-safe CRHT room-air setpoint writes with validation and post-acceptance refresh | Remove this patch after an equivalent CRHT write API is merged upstream. |

The enbility PR rows are unmodified cherry-picks of their feature commits;
#249 is our replacement contribution for the obsolete draft #132. The
volschin rows contain the bridge integration hardening that is still being
prepared for upstream follow-ups. Merge commits that only update a PR branch from `dev` are not
part of the patch queue because the integration branch already contains the
newer `enbility/dev` base. Monitoring of DHW Temperature (#226) is part of
that base and has therefore been removed from the patch inventory. Remove the
`replace` directive and this inventory once all listed patches are available in
the eebus-go revision used by the bridge.

## Known limitations (not yet filed upstream)

- Upstream's full-list cache persistence change
  ([enbility/eebus-go#261](https://github.com/enbility/eebus-go/pull/261))
  restores the entire previous cached list when a write is rejected
  (`features/client/feature.go`, `Feature.writeFullList`). If a newer write or
  authoritative notification has already updated that list, a late rejection
  overwrites the newer cache. A subsequent full-list write can therefore resend
  superseded limit/key values. A focused regression test reproduces this on
  both `0792a9f013a6` and the v0.8.0 fork integration. This affects
  non-partial `LoadControl.WriteLimitData` and
  `DeviceConfiguration.WriteKeyValues`, including the bridge's LPC/failsafe
  writes, which do not wait for the device result. Production use of
  non-partial LPC/failsafe writes requires a cache rollback fix. HVAC/Setpoint
  heating and DHW writes use a separate path.
- [SPINE #111](https://github.com/enbility/spine-go/pull/111) clears the
  superseded SPINE connection's state on SHIP connection replacement. The
  bridge retains the old entity references until the new SHIP connection is
  reported as connected. Its connection health continues to count the old
  heartbeat because the registry sees an already-connected SKI. A test from
  the SHIP hub callbacks through SPINE and the LPC heartbeat handler confirmed
  both gaps. Production acceptance requires proving that the bridge clears
  the old references at replacement and waits for a new remote heartbeat.
- `crhsf.CRHSF.WriteOperationMode` currently selects the first related mode ID
  whose description has the requested type. It does not deduplicate identical
  IDs or fail closed when several distinct IDs share that type. Unlike the
  hardened CDSF writer, it also does not request
  `HvacSystemFunctionListData` again after an accepted result. Room-heating
  mode writes are hardware-accepted on the VR940 (single heating system
  function, so the ambiguity never triggers there), but multi-zone devices
  still need an upstream hardening patch for unambiguous mode resolution and
  post-result refresh.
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
