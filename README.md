# segflaunt

Infrastructure and edge-security engineer. Most of my upstream work is on the Envoy WAF stack, at every layer from the rule set to Envoy itself. Each change starts with an issue and a measurement, and ships with tests.

## Merged

**Rule set — OWASP Core Rule Set**
- [coreruleset#4935](https://github.com/coreruleset/coreruleset/pull/4935) — 901181: strip XML attribute targets by the tags the rules carry (4.25 LTS)

**Envoy integration — Coraza WAF module for Envoy ([tetratelabs/built-on-envoy](https://github.com/tetratelabs/built-on-envoy))**
- [#695](https://github.com/tetratelabs/built-on-envoy/pull/695), [#701](https://github.com/tetratelabs/built-on-envoy/pull/701) — bounded metric labels: drop the authority tag, or tag by route or virtual host
- [#744](https://github.com/tetratelabs/built-on-envoy/pull/744), [#745](https://github.com/tetratelabs/built-on-envoy/pull/745) — per-request matched-rule metadata and a matched-rule counter
- [#766](https://github.com/tetratelabs/built-on-envoy/pull/766) — set grpc-status when the WAF blocks a gRPC request
- [#757](https://github.com/tetratelabs/built-on-envoy/pull/757) — release SSE transactions early in REQUEST_ONLY mode and with the rule engine off
- [#710](https://github.com/tetratelabs/built-on-envoy/pull/710) — update the embedded CRS to 4.30.0
- [#711](https://github.com/tetratelabs/built-on-envoy/pull/711), [#771](https://github.com/tetratelabs/built-on-envoy/pull/771) — logging: no stack traces on rule matches; Coraza's debug log through the WAF logger
- [#767](https://github.com/tetratelabs/built-on-envoy/pull/767), [#759](https://github.com/tetratelabs/built-on-envoy/pull/759) — Envoy 1.39 / Go SDK bump; test-coverage build fix

## In review

**WAF engine — [Coraza](https://github.com/corazawaf/coraza)**
- [#1873](https://github.com/corazawaf/coraza/pull/1873) — apply SecRuleUpdateActionById/TargetById to every listed id
- [#1881](https://github.com/corazawaf/coraza/pull/1881) — read a variable key without a closing slash as a literal key

**Envoy core — dynamic modules ([envoyproxy/envoy](https://github.com/envoyproxy/envoy))**
- [#50027](https://github.com/envoyproxy/envoy/pull/50027) — let an HTTP filter module set a rejection message for its configuration
- [#50025](https://github.com/envoyproxy/envoy/pull/50025) — keep the Rust SDK test mocks' state per thread

All of my pull requests: [search](https://github.com/search?q=author%3Asegflaunt+is%3Apr&type=pullrequests) · Issues I filed: [search](https://github.com/search?q=author%3Asegflaunt+is%3Aissue&type=issues)
