# Changelog

## Unreleased

- feat(chart): optional NetworkPolicy that only admits the Steadybit agent to the extension port (`networkPolicy.create` or `global.networkPolicy.create`, off by default)

## v1.1.30

### Dependency updates

- github.com/cenkalti/backoff/v5 v5.0.3 (removed)
- github.com/klauspost/compress v1.20.5 → v1.21.0
- github.com/steadybit/action-kit/go/action_kit_test v1.4.18 → v1.4.19
- github.com/steadybit/extension-kit v1.13.4 → v1.13.6
- go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp v0.72.0 → v0.73.0
- go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc v1.47.0 → v1.48.0
- go.opentelemetry.io/proto/otlp v1.11.1 → v1.12.0
- golang.org/x/sys v0.50.0 → v0.51.0
- google.golang.org/genproto/* v0.0.0-20261202194610-22e8acf14972 → v0.0.0-20261208174415-ec42e8b014cb (2 modules)

## v1.1.29

### Dependency updates

- github.com/steadybit/action-kit/go/action_kit_test v1.4.17 → v1.4.18
- github.com/steadybit/discovery-kit/go/discovery_kit_api v1.8.0 → v1.9.0
- golang.org/x/net v0.63.0 → v0.64.0
- k8s.io/api v0.37.2 → v0.37.3
- k8s.io/apimachinery v0.37.2 → v0.37.3
- k8s.io/client-go v0.37.2 → v0.37.3
- k8s.io/streaming v0.37.2 → v0.37.3

## v1.1.28

- fix: the "Force cache expiration" error when no keys were modified names the "Max keys" parameter by its label
- fix: the "Stop Sentinel" error for Redis Cluster nodes names "Pause write clients" and "Exhaust connections" by their labels
- fix: check and attack descriptions name the related actions by their labels in double quotes
- fix: texts quote values and labels with double quotes instead of single quotes
- fix: "Stop Sentinel" is in the "State" category instead of its own "Availability" category
- fix: prefill query labels name what the query is filled with, without a leading "By" (e.g. "Prefill query with: Host and database")
- fix: "Limit maxmemory" names the Redis setting as Redis writes it
- fix: sentence case for all user-visible labels, following the [wording guide](https://github.com/steadybit/extension-kit/blob/main/docs/wording.md)

### Dependency updates

- alpine 3.24 → 3.25
- github.com/cenkalti/backoff/v7 v7.0.3 (added)
- github.com/ebitengine/purego v0.11.2 (added)
- github.com/elastic/go-sysinfo v1.15.5 → v1.16.0
- github.com/getkin/kin-openapi v0.153.0 → v0.154.0
- github.com/grpc-ecosystem/grpc-gateway/v2 v2.31.0 → v2.34.0
- github.com/steadybit/action-kit/go/action_kit_sdk v1.4.3 → v1.4.4
- github.com/steadybit/discovery-kit/go/discovery_kit_sdk v1.6.0 → v1.6.1
- github.com/steadybit/extension-kit v1.13.2 → v1.13.4
- go.opentelemetry.io/auto/sdk v1.2.1 → v1.2.2
- go.opentelemetry.io/otel/* v1.47.0 → v1.48.0 (7 modules)
- go.yaml.in/yaml/v3 v3.0.5 → v3.0.6
- golang.org/x/exp v0.0.0-20260908205506-85c1c2202aba → v0.0.0-20261113113407-e3970619a1a4
- golang.org/x/net v0.62.0 → v0.63.0
- golang.org/x/term v0.47.0 → v0.48.0
- google.golang.org/genproto/* v0.0.0-20260928230214-8a89bd6388cc → v0.0.0-20261202194610-22e8acf14972 (2 modules)
- google.golang.org/grpc v1.84.0 → v1.85.0

## v1.1.27

- chore(deps): bump extension-kit to v1.13.1 and discovery-kit SDK to v1.5.1
- chore(deps): bump github.com/alicebob/miniredis/v2 from 2.40.0 to 2.41.0
- chore(deps): bump github.com/redis/go-redis/v9 from 9.23.0 to 9.24.1
- chore(deps): update action_kit_sdk to v1.4.3 and discovery_kit_sdk to v1.5.2
- chore(deps): update discovery_kit_sdk to v1.5.3
- chore(deps): update discovery_kit_sdk to v1.6.0
- chore: stop passing the unused token to ghcr-cleanup (#73)
- fix: targets no longer disappear while the extension runs its first discovery after a restart. Until that discovery has finished, the extension tells the agent that it is not ready yet instead of reporting no targets, and the agent keeps the targets it already had. Needs [agent 2.5.1](https://changelog.steadybit.com/#agent-2.5.1) or later.

## v1.1.26

- chore(deps): bump github.com/KimMachineGun/automemlimit
- chore(deps): bump the steadybit group with 2 updates
- chore: remove invalid artifacthub.io/images annotation
- ci: CLA check with a GitHub App token (#67)
- ci: restart test environments without the deployer token (#70)
- ci: stop passing unused secrets to the shared workflow (#69)

## v1.1.25

- chore(deps): bump the steadybit group with 2 updates

## v1.1.24

- chore(deps): bump golang.org/x/net to v0.62.0
- feat: Redis checks show Fail early and the absolute Max Memory (MB) / Max Connections thresholds with the other check settings; Restore on Stop names its "Additional Settings" group explicitly
- feat: name the Additional Settings group of Restore on Stop
- feat: show Fail early with the other check settings
- feat: show the absolute thresholds with the other check settings

## v1.1.23

- chore(deps): bump github.com/KimMachineGun/automemlimit

## v1.1.22

- chore(deps): bump action_kit_test to v1.4.13 (#62)
- feat: support Redis with self-signed certificates (#61)

## v1.1.21

- chore(deps): bump github.com/alicebob/miniredis/v2 from 2.39.0 to 2.40.0

## v1.1.20

- chore(deps): bump golang.org/x/net to v0.61.0

## v1.1.19

- chore(deps): bump github.com/redis/go-redis/v9 from 9.22.0 to 9.23.0

## v1.1.18

- chore(deps): bump github.com/steadybit/action-kit/go/action_kit_test
- fix(chart): always render the shared extension env (#55)
- fix: authenticate actions on Redis Cluster node targets (#57)
- fix: keep cluster nodes of a plain endpoint on plain TCP (#58)

## v1.1.17

- Add OpenTelemetry tracing support
- Update dependencies

## v1.1.16

- chore(deps): bump github.com/alicebob/miniredis/v2 from 2.38.0 to 2.39.0

## v1.1.15

- chore(deps): bump github.com/steadybit/action-kit/go/action_kit_test

## v1.1.14

- chore(deps): bump github.com/KimMachineGun/automemlimit
- chore(deps): bump github.com/steadybit/action-kit/go/action_kit_test
- chore(deps): bump golang from 1.26-alpine to 1.27-alpine

## v1.1.13

- chore(deps): bump github.com/steadybit/action-kit/go/action_kit_test
- chore(deps): bump github.com/steadybit/discovery-kit/go/discovery_kit_test
- chore(deps): bump github.com/stretchr/testify from 1.11.1 to 1.12.1

## v1.1.12

- chore(deps): bump steadybit kits and drop Go patch pin (#45)

## v1.1.11

- chore(deps): bump github.com/redis/go-redis/v9 from 9.21.0 to 9.22.0

## v1.1.10

- feat: support filtering targets out of discovery
- fix: emit connection/latency/memory/replication metrics on Start

## v1.1.9

- chore(deps): update dependencies

## v1.1.8

- Add a "Fail early" option to the connection count, latency, memory and replication checks. When enabled, the check fails as soon as its threshold is exceeded instead of waiting for the end of the step. Disabled by default, matching the previous behavior of only reporting a threshold breach at the end.
- chore(deps): bump go to 1.26.5 (#40)
- ci: skip build on .trivyignore.yml-only changes [skip ci]
- feat(checks): add fail early option (#39)
- fix(checks): use internal time control so breaches fail at the end (#42)
- fix: the connection count, latency, memory and replication checks now use internal time control so a threshold breach is reliably reported at the end of the step. Previously they used external time control without a stop handler, so the end-of-step failure was never emitted and a breach only produced a warning (the check completed successfully even though its threshold was exceeded).
- refactor: register extension index via exthttp.RegisterRevisionedHandler (#41)

## v1.1.7

- Merge pull request #31 from steadybit/feat/add-claude-workflows
- chore(deps): bump github.com/redis/go-redis/v9 from 9.20.1 to 9.21.0
- chore(deps): bump github.com/steadybit/action-kit/go/action_kit_sdk
- chore(deps): bump github.com/steadybit/discovery-kit/go/discovery_kit_sdk
- chore(deps): bump github.com/steadybit/event-kit/go/event_kit_api
- chore(deps): bump github.com/steadybit/extension-kit
- chore: silence SonarQube finding on secrets: inherit in Claude workflows
- fix: avoid duplicating the node address in cluster restore errors
- fix: report a failed stop for the maxmemory-limit attack when the cluster cannot be reached during restore, instead of silently reporting success while the target's `maxmemory` is left altered
- fix: report failed maxmemory restore when the cluster is unreachable
- fix: stop leaking Redis credentials embedded in endpoint URLs (#32)
- fix: strip credentials from Redis endpoint URLs before publishing them as target attributes/metric labels and before logging them, so a password embedded in a `redis://user:pass@host` URL is no longer exposed to the platform or logs (the full credentials remain in the endpoint configuration and are still used to connect)
- refactor: collapse maxmemory restore onto a single error channel

## v1.1.6

- chore(deps): bump github.com/steadybit/extension-kit
- chore(deps): bump golang.org/x/net to v0.55.0 (CVE-2026-39821) (#27)

## v1.1.5

- chore(deps): bump alpine from 3.23 to 3.24
- chore(deps): bump github.com/redis/go-redis/v9 from 9.19.0 to 9.20.0
- chore(deps): bump github.com/redis/go-redis/v9 from 9.20.0 to 9.20.1
- chore: update to go 1.26.4
- feat: add weekly auto patch-release workflow

## v1.1.4

- breaking: the `Pause Clients` attack now always issues `CLIENT PAUSE ... WRITE` and the `pauseMode` parameter has been removed. `CLIENT PAUSE ALL` could not be aborted early (Redis blocks `CLIENT UNPAUSE` itself under an active ALL pause) and also stalled the extension's own discovery probes for the entire duration. Pausing only writes keeps the attack fully reversible via `CLIENT UNPAUSE` and lets discovery (PING/INFO) keep running. The attack has been relabeled "Pause Write Clients".

## v1.1.3

- Support discovery group attribute via `STEADYBIT_EXTENSION_DISCOVERY_GROUP` env var (or `discovery.group` Helm value) — when set, the extension adds `steadybit.group=<value>` to every discovered target
- Update dependencies

## v1.1.2

- Bump Go to 1.26.3
- Update dependencies
- Improved action descriptions

## v1.1.1

- Bump Go to 1.25.9

- Support if-none-match for the extension list endpoint

## v1.0.1

- fix: no default value for cache key
- fix: reduce CPU and memory usage of BigKey attack
- fix: used memory in MB
- fix: client close unexpectedly
- Update alpine packages in Docker image to address CVEs
- Update dependencies

## v1.0.0

 - Initial release
