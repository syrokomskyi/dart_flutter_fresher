## Capability map

| Member | Kind | Description |
| --- | --- | --- |
| `Images` | abstract class | Common generator contract: keywords, width, height, key, and the `next` getter. |
| `NetworkImages` | class | Searches the documented [Openverse API](https://api.openverse.org/v1/) — no API key required — downloads a random candidate, and fits it to the requested size. |
| `LocalImages` | class | Offline generator drawing from the dataset bundled into the package. |
| `next` | getter | The next image; operational failures yield an empty image. |
| `emptyImage` | member | The fallback returned on failure; test for it before trusting output. |
| `keywords` | parameter | Search terms for the network generator. |
| `width` / `height` | parameters | Positive integral output dimensions, defaulting to 512; invalid values throw `ArgumentError` at construction. |
| `key` | parameter | Deterministic source selection for `LocalImages`; for `NetworkImages` it selects the Openverse result page while live output remains random and catalog-dependent. Random when omitted. |
| `dio` | parameter | Optional caller-owned `Dio` for tests or custom network configuration; internally created clients use bounded timeouts and are closed after each request. |
