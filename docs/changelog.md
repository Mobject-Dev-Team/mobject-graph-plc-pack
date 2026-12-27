# Changelog

## v0.21.7-alpha

- mobject-core and mobject-graph are placeholders now, not fixed references. A project gets core v0.10.4 and graph v0.20.6 unless it chooses other versions. Core below v0.11.0 and graph below v0.21.0 work without rebuilding this library. `TcLibRequires` stops the build with C0032 when a project picks a version outside those ranges. No node changes
- available as a TcPkg package (`Mobject.TwinCAT.Lib.Graph.PlcPack`)
- new constants `TcLibVersion` (MAJOR, MINOR, PATCH, NUMBER, TEXT) holding the library version
- libTest uses the newest installed mobject libraries, through placeholders

## v0.21.6-alpha

- references mobject-core v0.10.3 (small collection values no longer need their own allocation, enum types share one name list) and mobject-graph v0.20.5 (links are read in place and dependencies built once, so building a graph from a request is about three times faster). No node changes. libTest moves with it.

## v0.21.5-alpha

- references mobject-core v0.10.2 (expired sessions are checked once a second, and collections no longer allocate change events no one listens to) and mobject-graph v0.20.4 (alarm, extension and node checks no longer allocate, so a status poll is much cheaper; GetStatus lists nodes in execution order). No node changes. libTest moves with it.

## v0.21.4-alpha

- references mobject-core v0.10.1 (chunked requests are stored under 'req:' + Request-Id, so a large request's follow-up no longer fails with RESPONSE_NOT_FOUND when its Request-Id equals a Response-Id) and mobject-graph v0.20.3. No node changes. libTest moves with it.

## v0.21.3-alpha

- references mobject-graph v0.20.2 (alarm severity: a warning alarm is reported but doesn't fault a graph function block). No node changes. libTest moves with it.

## v0.21.2-alpha

- `Node_TwinCATStatus` is now an async node, so it gives real figures in a single-pass run. PlcPack doesn't register it (`PLC/TwinCAT/TwinCAT Status` is commented out), so users see no change. This makes it right if it's registered again after the editor's Run moves from 10 passes to 1. Before this:
  - the router memory figures were copied a pass after `FB_GetRouterStatusInfo` was started, so 1 pass gave 0.
  - `averageCycleTime` divided a 10-slot ring by 10, so 1 pass gave a tenth of the cycle time.

  Now it starts the read when reached, finishes when the answer arrives, and averages only the samples taken. A failed read fails the node. It gains `timeoutMs` and `error`.
- libTest references 0.21.2.

## v0.21.1-alpha

- references mobject-graph v0.20.1 (node and graph cycle times from the CPU counter instead of DC time, which stands still within a cycle on UmRT). No node changes. libTest moves with it.

## v0.21.0-alpha

- added support for mobject-graph v0.20.0 (async nodes and node outcomes; event ports retired, so graphs are data only)
- added `Node_Delay`, the first async node, as a reference for writing an `AsyncNode`. PlcPack deliberately does not register it (no `PLC/Flow/Delay` in Vision Studio, so users cannot add waits which hold a run open); a project can register it itself. It waits `delayMs`, then passes `value` through to its `value` output, so the nodes wired to it wait on it through that data link; a delay of 0 finishes at once. Its `timeoutMs` defaults to 0 (no limit). It times with mobject-graph's `AsyncTimer` (CPU counter), because task time falls behind wall time when the task runs late.
- added `PLC/Flow/Gate` (`Node_Gate`): passes `value` through when `condition` equals the `passWhen` parameter (default TRUE); otherwise it ends the run skipped, and so does everything it feeds. An if/else is two gates on the same condition, one with `passWhen` FALSE.
- added `PLC/Flow/Merge` (`Node_Merge`): joins two paths; `out` is whichever of `a` and `b` arrived in the run (`a` if both did). It runs when either arrived (`RunsOnAnyInput`) and is skipped when neither did.
- added `PLC/Flow/Select` (`Node_Select`): `out` is `whenTrue` or `whenFalse` depending on `condition`; nothing is skipped.
- removed `Node_IF`, `Node_IF_Merge` and `Node_ForNext` (`PLC/Flow/IF`, `IF_Merge`, `For`): they were built on event ports, which mobject-graph 0.20.0 removes. They were always development nodes and no released graph used them. Use Gate and Merge instead; loops come later as a loop node whose body is a graph function block.
- libTest references the current library set (mobject-core 0.10.0, mobject-graph 0.20.0, plc-pack 0.21.0) and adds `Node_Delay_TestSuite` and `Flow_TestSuite`, which runs Gate, Merge, Select and Delay in small graphs through a graph function block (Delay through a test-only `TestDelayPack`).

## v0.20.1-alpha

- `_Array0To7OfByte`: `TryDeserializeArrayValues` never returned TRUE, so every array deserialization reported failure even though the elements were read (Literal values still arrived, verified on hardware). It now returns TRUE when every element was read and stops at the first element that fails.

## v0.20.0-alpha

- added support for mobject-graph v0.19.0 (graph function blocks)

## v0.19.0-alpha

- added support for mobject-graph v0.18.0
- updated to support mobject-core v0.10.0

## v0.18.0-alpha

- updated to TwinCAT 4026.22
- added string nodes
- added support for mobject-graph v0.17.0
- updated to support mobject-core v0.9.0

## v0.17.0-alpha

- added support for mobject-graph v0.16.0
- updated to support mobject-core v0.7.0

## v0.16.0-alpha

- added support for mobject-graph v0.15.0
- updated to support mobject-core v0.6.0

## v0.15.0-alpha

- added support for mobject-core v0.5.0
- added support for mobject-graph v0.14.0

## v0.14.0-alpha

- added support for mobject-core v0.4.0
- added support for mobject-graph v0.12.0

## v0.12.0-alpha

- added support for mobject-graph v0.11.0

## v0.11.0-alpha

- added support for mobject-graph v0.10.0

## v0.10.0-alpha

- added support for mobject-graph v0.9.0
- new style of installation using I_GraphPack
- updated to support mobject-core v0.3.0

## v0.9.0-alpha

- added support for mobject-core v0.2.0
- added support for mobject-graph v0.8.0

## v0.8.0-alpha

- name change to mobject-graph-plc-pack

## v0.7.0-alpha

- added support for mobject-core v0.1.0, removed all others
- merged with mobject-basic-datatypes

## v0.6.0-alpha

- added support for mobject-basic-datatypes v0.6.0
- added support for mobject-datatypes v0.10.0
- added support for mobject-graph v0.6.0

## v0.5.0-alpha

- added support for mobject-basic-datatypes v0.5.0
- added support for mobject-datatypes v0.9.0
- added support for mobject-graph v0.5.0

## v0.4.0-alpha

- added support for mobject-basic-datatypes v0.4.0
- added support for mobject-datatypes v0.7.0
- added support for mobject-graph v0.4.0

## v0.3.0-alpha

- added support for mobject-graph v0.3.0
- added support for mobject-datatypes v0.6.0
- removed literal and display nodes as these are now automatically created by mobject-graph.

## v0.2.0-alpha

- added REAL literal and display
- updated to support mobject-graph v0.2.0
- updated to support mobject-basic-datatypes v0.2.0
- updated to support mobject-datatypes v0.5.0

## v0.1.0-alpha

- initial code

# History

## mobject-basic-datatypes v0.6.0-alpha

- updated to support mobject-datatypes v0.10.0

## mobject-basic-datatypes v0.5.0-alpha

- updated to support mobject-datatypes v0.9.0
- updated to support mobject-deserialization v0.3.0
- updated to support mobject-enumerable v1.2.0
- updated to support mobject-serialization v0.5.0
- changed to support by reference for Value, this allows use in functions

## mobject-basic-datatypes v0.4.0-alpha

- updated to support mobject-datatypes v0.7.0
- updated to support mobject-deserialization v0.2.0

## mobject-basic-datatypes v0.3.0-alpha

- updated to support mobject-datatypes v0.6.0

## mobject-basic-datatypes v0.2.0-alpha

- Added \_E_TcEventClass to the pack.
- Added support for mobject-datatypes v0.5.0
- Moved primitives back to mobject-datatypes to prevent coupling

## mobject-basic-datatypes v0.1.1-alpha

- Bugfix, Uint incorrectly serializing as udint.

## mobject-basic-datatypes v0.1.0-alpha

- Initial code taken from -datatypes v0.3.0-alpha and split in to it's own library.
