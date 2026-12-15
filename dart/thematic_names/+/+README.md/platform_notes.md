The package is pure Dart, offline, dependency-free, and runs wherever the Dart SDK runs.

The curated lists ship in English only; the `SupportedLanguage` enum and the per-language file structure are in place for additional languages, but none are bundled yet. Factory calls with a language that has no bundled data throw `ArgumentError` deliberately. Names are curated strings, not generated speech — they are unique within a theme but carry no trademark or availability guarantee.

Constructor and argument misuse is not converted into stream failure: custom themes must have a non-empty title, non-empty data, and unique non-empty entry titles; negative `skip` counts throw `ArgumentError`. Reading `current` does not consume a name, so the first `next` remains the first name in the current pass order.
