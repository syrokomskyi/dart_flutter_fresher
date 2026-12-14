## Capability map

One `WFile` instance anchors a root path; every accessor takes a relative path below it. Constructors accept a string, a `File`, a `Directory`, or a list of path segments.

| Member | Kind | Description |
| --- | --- | --- |
| `readAsText` / `readAsTextLines` | methods | Text content, whole or line-by-line, with configurable encoding. |
| `readAsBytes` | method | Raw file bytes. |
| `readAsJsonMap` / `readAsJsonMapT` / `readAsJsonMapString` | methods | JSON object decoded into a map, typed or string-valued. |
| `readAsJsonList` / `readAsJsonListT` / `readAsJsonListString` / `readAsJsonListListT` | methods | JSON array decoded into typed lists. |
| `readAsImage` | method | Decoded image; optional `numChannels`/`alpha` guarantee an alpha channel. |
| `readAsXml` | method | Parsed XML document. |
| `writeAsText` / `writeAsBytes` / `writeAsImage` / `writeAsXml` | methods | Write content back; image encoding follows the file extension. |
| `copy` | method | Copies a file, creating the destination path when needed. |
| `mime` | method | MIME type by extension lookup, falling back to a printable-characters heuristic. |
| `application` / `audio` / `binary` / `font` / `image` / `text` / `video` | methods | Type predicates derived from `mime`. |
| `existsAny` / `existsFile` / `existsDir` | methods | Existence probes. |
| `Broker` abstraction | classes | Key-value storage over the filesystem for text, image, and XML content. |

Read accessors return `null` for missing files unless `exceptionWhenFileNotExists` is set. JSON writing is not part of the current API surface: encode with `jsonEncode` and write through `writeAsText`.
