## Capability map

| Member | Kind | Description |
| --- | --- | --- |
| `Dresser` | class | Entry point; constructed with the color-distance strategy. |
| `dress` | method | Recolors a decoded `Image`, frame by frame and pixel by pixel. |
| `dressBytes` | method | Decodes image bytes and recolors them. |
| `dressFile` | method | Reads an image file and recolors it. |
| `distance` | parameter | The color-distance strategy; `RgbColorSquareDistance` by default. |
| `UniPalette` | dependency | Palette type supplied by `uni_color_name`; loaded from JSON arrays of color triplets. |

Internals worth knowing: nearest colors are resolved through `uni_color_name`, every resolved color is cached, and the loop yields to the event queue every 8192 pixels so Flutter UI stays responsive.
