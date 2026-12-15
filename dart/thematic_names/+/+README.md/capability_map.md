## Capability map

| Member | Kind | Description |
| --- | --- | --- |
| `Names.agis` | factory | One thousand names for artificial general intelligences. |
| `Names.bakeries` | factory | One thousand bakery names. |
| `Names.fantasyCountries` | factory | One thousand fantasy country names, with synopses. |
| `Names.planets` | factory | One thousand planet names. |
| `Names.stars` | factory | One thousand star names. |
| `Names.volcanos` | factory | One thousand volcano names. |
| `Names` | constructor | Custom endless stream over caller-supplied entries; empty titles/data and duplicate entry titles throw `ArgumentError`, and the input set is copied. |
| `next` | getter | The next name; restarts the loop at the end of the set, so the stream is endless. |
| `current` | getter | The current name without advancing the stream; before the first `next` it is the first name, with the loop number appended when `withLoopNumber` is on and the first pass is over. |
| `all` | getter | The unmodifiable set of every name in the current pass order. |
| `count` | getter | Number of names in the theme — exactly 1000 for bundled themes, pinned by tests. |
| `skip` | method | Advances the stream by a non-negative number of names; negative counts throw `ArgumentError`. |
| `loop` | getter | How many times the stream has restarted. |
| `NameR` | record type | One entry: a `title` and an optional `synopsis`. |
| `randomizeOnInit` | option | Shuffles the order on creation; on by default. |
| `preserveOrderAfterEnd` | option | Keeps the initial order across loop restarts instead of reshuffling. |
| `withLoopNumber` | option | Appends the loop number to titles after the first pass. |
| `SupportedLanguage` | enum | `english` is the language shipping today; the structure is open to more. |
