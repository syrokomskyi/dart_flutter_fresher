The package is pure Dart and runs wherever the Dart SDK runs with network access.

Availability answers come from live RDAP responses. Registries rate-limit, redact, or occasionally fail to answer; inconclusive responses surface as `RegisteredStatus.unknown` rather than as a guess. Treat the result as a point-in-time signal, not a reservation — a domain reported available can be registered by someone else seconds later.
