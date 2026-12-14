## Capability map

The concept: wrap data into a typed pipe with `.o` and chain conversions with the `|` operator. Unimplemented direction combinations throw `UnimplementedError` — the implemented directions are exactly the rows of this table.

| Source | Target | Pump | Notes |
| --- | --- | --- | --- |
| `File` | `List<int>` | `FileToListIntPump` | Reads the file bytes synchronously. |
| `File` | `DartConstListInt` | `FileToDartConstListIntPump` | Generates `const data = <int>[...];` source; the variable name is configurable. |
| `List<int>` | `File` | `ListIntToFilePump` | Writes bytes to the target file. |
| `List<int>` | `Base64String` | `ListIntToBase64StringPump` | Standard Base64 encoding. |
| `Directory` | `DartConstTagsBytes` | `DirectoryToDartConstTagsBytePump` | Generates a `List<(tags, bytes)>` constant for embedding assets; tags derive from underscore-separated file names. Configurable header, footer, variable name, extension filter, comments. |
| any | `String` | `AnyToStringPump` | Fallback string conversion. |

Helper types: `Pipe` (typedef `O`) pairs data with optional `PipeOptions`; `.o` wraps a value, `.oo(options)` wraps with options. Pumps are ordinary classes pairing one source type with one target type.
