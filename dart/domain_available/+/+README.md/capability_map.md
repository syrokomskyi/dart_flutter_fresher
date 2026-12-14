## Capability map

| Member | Kind | Description |
| --- | --- | --- |
| `DomainAvailable` | class | Entry point bound to the RDAP checker; construct with a second-level name or a full domain. |
| `registeredStatus` | method | Returns one `CheckedDomain` per TLD in the requested set (defaults to `defaultTlds`). |
| `firstRegisteredStatus` | method | Convenience wrapper returning the first `CheckedDomain` of the result list. |
| `RdapCheck` | class | Checker implementing RFC 7482 through the rdap.org bootstrap service. |
| `BaseDomainChecker` | class | Contract for plugging in alternative checkers. |
| `CheckedDomain` | type | One domain and its `RegisteredStatus`. |
| `RegisteredStatus` | enum | `taken`, `available`, or `unknown` when the registry answer is inconclusive. |
| `defaultTlds` | constant | The default set of top-level domains checked when none is passed. |
| `String.isValidDomain` | getter | Whether the string is a syntactically valid domain. |
| `String.sanitizeDomain` | getter | Strips scheme, `www`, paths, and ports down to the bare domain. |
| `String.splitNameTldDomain` | getter | Splits a domain string into its name and TLD parts. |
