# segflaunt

Infrastructure and edge-security engineer. Most of my upstream work is on the Envoy WAF stack, at every layer from the rule set to Envoy core. Each change starts with an issue and a measurement, and ships with tests: 17 pull requests merged since October 2026, in four projects.

## Merged

**Rule set — OWASP Core Rule Set**
- [coreruleset#4935](https://github.com/coreruleset/coreruleset/pull/4935) — 901181: strip XML attribute targets by the tags the rules carry (4.25 LTS)

**WAF engine — [Coraza](https://github.com/corazawaf/coraza)**
- [#1873](https://github.com/corazawaf/coraza/pull/1873) — apply SecRuleUpdateActionById/TargetById to every listed id and range (shipped in [v3.9.0](https://github.com/corazawaf/coraza/releases/tag/v3.9.0))

**Envoy integration — Coraza WAF module for Envoy ([tetratelabs/built-on-envoy](https://github.com/tetratelabs/built-on-envoy))**
- [#786](https://github.com/tetratelabs/built-on-envoy/pull/786) — `SecAuditLogType envoy` and an opt-in `log_to_envoy` setting: the WAF audit log through Envoy's own logging
- [#784](https://github.com/tetratelabs/built-on-envoy/pull/784) — count refused filter configurations by reason
- [#695](https://github.com/tetratelabs/built-on-envoy/pull/695), [#701](https://github.com/tetratelabs/built-on-envoy/pull/701) — bounded metric labels: drop the authority tag, or tag by route or virtual host
- [#744](https://github.com/tetratelabs/built-on-envoy/pull/744), [#745](https://github.com/tetratelabs/built-on-envoy/pull/745) — per-request matched-rule metadata and a matched-rule counter
- [#766](https://github.com/tetratelabs/built-on-envoy/pull/766) — set grpc-status when the WAF blocks a gRPC request
- [#757](https://github.com/tetratelabs/built-on-envoy/pull/757) — release SSE transactions early in REQUEST_ONLY mode and with the rule engine off
- [#710](https://github.com/tetratelabs/built-on-envoy/pull/710) — update the embedded CRS to 4.30.0
- [#711](https://github.com/tetratelabs/built-on-envoy/pull/711), [#771](https://github.com/tetratelabs/built-on-envoy/pull/771) — logging: no stack traces on rule matches; Coraza's debug log through the WAF logger
- [#767](https://github.com/tetratelabs/built-on-envoy/pull/767), [#759](https://github.com/tetratelabs/built-on-envoy/pull/759) — Envoy 1.39 / Go SDK bump; test-coverage build fix

**Envoy core — dynamic modules ([envoyproxy/envoy](https://github.com/envoyproxy/envoy))**
- [#50027](https://github.com/envoyproxy/envoy/pull/50027) — let an HTTP filter module set a rejection message for its configuration
- [#50025](https://github.com/envoyproxy/envoy/pull/50025) — keep the Rust SDK test mocks' state per thread

## Measurements in Coraza's design records

- [ADR-0071](https://github.com/corazawaf/coraza/blob/main/docs/adr/0071-empty-transformation-cache-at-phase-end.md) (accepted) — empty the transformation cache when a phase ends; cites my measurements of [#1865](https://github.com/corazawaf/coraza/pull/1865) running in Envoy with CRS
- [ADR-0072](https://github.com/corazawaf/coraza/blob/main/docs/adr/0072-rx-prefilter-matcher-sizing.md) (proposed) — rx prefilter matcher sizing; cites my load test of [#1806](https://github.com/corazawaf/coraza/pull/1806) on Envoy

## In review

- [coraza#1881](https://github.com/corazawaf/coraza/pull/1881) — read a key with a slash at one end as a literal name, and warn

All of my pull requests: [search](https://github.com/search?q=author%3Asegflaunt+is%3Apr&type=pullrequests) · Issues I filed: [search](https://github.com/search?q=author%3Asegflaunt+is%3Aissue&type=issues)
