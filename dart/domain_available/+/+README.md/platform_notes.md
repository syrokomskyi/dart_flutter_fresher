The package is pure Dart and runs wherever the Dart SDK runs with network access.

Availability answers come from live RDAP responses. Registries rate-limit, redact, or occasionally fail to answer; inconclusive responses surface as `RegisteredStatus.unknown` rather than as a guess. Treat the result as a point-in-time signal, not a reservation — a domain reported available can be registered by someone else seconds later.

Domain splitting recognizes the common multi-label public suffixes listed in the capability map. It does not embed the complete Public Suffix List; for an unknown multi-label suffix, the final label is treated as the TLD. Input that does not sanitize to a valid dotted hostname is rejected instead of being guessed. Internationalized names must already be punycode-encoded; Unicode-to-ASCII conversion is outside this package.

Unit tests use a fake RDAP transport and do not require network access. Live network access is exercised by the example and by production use of the default `RdapCheck` transport.
