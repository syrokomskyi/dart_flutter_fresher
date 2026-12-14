## Capability map

| Member | Kind | Description |
| --- | --- | --- |
| `Images` | abstract class | Common generator contract: keywords, width, height, key, and the `next` getter. |
| `NetworkImages` | class | Searches the documented [Openverse API](https://api.openverse.org/v1/) — no API key required — downloads a random candidate, and fits it to the requested size. |
| `LocalImages` | class | Offline generator drawing from the dataset bundled into the package. |
| `next` | getter | The next image; never throws — failures yield an empty image. |
| `emptyImage` | member | The fallback returned on failure; test for it before trusting output. |
| `keywords` | parameter | Search terms for the network generator. |
| `width` / `height` | parameters | Output dimensions, defaulting to 512. |
| `key` | parameter | Deterministic selection key; random when omitted. |
