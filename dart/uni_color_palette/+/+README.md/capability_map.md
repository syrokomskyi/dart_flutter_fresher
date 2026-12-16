## Capability map

The package is a data package built on `uni_color_model`. Its public surface is a small set of package-provided palette constants plus the re-exported palette/color model API.

| Member | Kind | Description |
| --- | --- | --- |
| `zeplinPalette` | palette constant | Zeplin color names and RGB int8 values with source metadata. |
| `commodore64Palette` | palette constant | The 16 hardware colors with stable indexes `0..15`. |
| `ralPalette` | palette constant | RAL color table with multilingual names where present and source/license metadata. |
| `pantoneFashionDesignPalette` | palette constant | Pantone fashion-design color table with source/license metadata. |
| `pantoneGraphicDesignPalette` | palette constant | Pantone graphic-design color table with source/license metadata. |
| `pantoneProductDesignPalette` | palette constant | Pantone product-design color table with source/license metadata. |
| `UniPalette` | re-exported class | Palette container with `count`, `list`, `name`, `license`, `source`, and lookup by color name. |
| `RgbInt8Color` / `UniColor` | re-exported classes | Typed RGB color values and metadata from `uni_color_model`. |

The package does not perform nearest-color search or color-space conversion; use `uni_color_name` or `uni_color_model` for those operations.
