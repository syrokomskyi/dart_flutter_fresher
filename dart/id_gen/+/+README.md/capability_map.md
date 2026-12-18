## Capability map

The main library `package:id_gen/id_gen.dart` exports the generator classes and the mixin. Shared-instance convenience getters live in the separate `package:id_gen/id_gen_helpers.dart` library, and test matchers in `package:id_gen/id_gen_tests.dart`.

| Member | Kind | Description |
| --- | --- | --- |
| `UuidV4Gen` | class | UUID v4 generator; `next` and `get` return a random UUID string. `UuidGen` is a typedef for it. |
| `HumanIdGen` | class | Converts source text to a Latin slug through `get(source)`; `next` is unsupported because source text is required. `HidGen` is the short typedef. Configured through `HumanIdGenOptions`. |
| `TimeIdGen` | class | Always-increasing integer IDs derived from system time, in milliseconds or microseconds. |
| `TransitIdGen` | class | Integer IDs stepping by a fixed delta from a start value, in either direction. |
| `HasStringIdMix` | mixin | Adds `hid`, `uid`, and a auto-selecting `id` to any class. |
| `genUuid` | getter | Random UUID from a shared generator. Helpers library. |
| `genTimeId` | getter | Millisecond time ID from a shared generator. Helpers library. |
| `genTimeIdMicro` | getter | Microsecond time ID from a shared generator. Helpers library. |
| `genTransitId` | getter | Incrementing integer from a shared generator. Helpers library. |
