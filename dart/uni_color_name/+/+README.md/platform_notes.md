The package is pure Dart and offline.

Exact name lookup depends on the names stored in the selected palette. Duplicate palette names can only resolve to the first matching entry. Exact reverse lookup compares channel equality in the same color model; comparing different models currently raises `UnimplementedError`.

Nearest-color search is linear in the palette size. Large palettes are therefore convenient but not indexed for high-volume low-latency search.

RGB channel distance is mathematically simple and stable, but it is not perceptually uniform. Do not use it when a colorimetric Delta-E contract is required.

The re-exported Pantone- and RAL-derived palette data retains the source/license constraints documented by `uni_color_palette`.
