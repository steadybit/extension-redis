# Steadybit extension-redis

A [Steadybit](https://www.steadybit.com/) extension for Redis chaos engineering.

Learn about the capabilities of this extension in our [Reliability Hub](https://hub.steadybit.com/).

## Configuration

| Environment Variable | Required | Description |
|---------------------|----------|-------------|
| `STEADYBIT_EXTENSION_ENDPOINTS_JSON` | Yes | JSON array of Redis endpoint configurations |
| `STEADYBIT_EXTENSION_DISCOVERY_INTERVAL_INSTANCE_SECONDS` | No | Interval for instance discovery (default: 30) |
| `STEADYBIT_EXTENSION_DISCOVERY_INTERVAL_DATABASE_SECONDS` | No | Interval for database discovery (default: 60) |
| `STEADYBIT_EXTENSION_INSECURE_SKIP_VERIFY` | No | Skip TLS certificate verification for all `rediss://` endpoints (Helm: `redis.insecureSkipVerify`, default: false). See [Importing your own certificates](#importing-your-own-certificates) |

### Endpoint configuration

The `STEADYBIT_EXTENSION_ENDPOINTS_JSON` environment variable should contain a JSON array of Redis endpoint configurations:

```json
[
  {
    "url": "redis://localhost:6379",
    "password": "optional-password",
    "username": "optional-username",
    "db": 0,
    "name": "my-redis-instance",
    "insecureSkipVerify": false
  }
]
```

### TLS configuration

For TLS connections, use the `rediss://` URL scheme:

```json
[
  {
    "url": "rediss://redis.example.com:6379",
    "password": "secret",
    "insecureSkipVerify": true
  }
]
```

### Importing your own certificates

If your Redis serves TLS with a self-signed certificate, or one issued by a private CA, either trust the CA
(recommended) or skip certificate verification.

#### Option 1: Mounting custom certificates

Store the CA certificate (`*.crt`) in a config map:

```shell
kubectl create configmap -n steadybit-agent redis-self-signed-ca --from-file=./self-signed-ca.crt
```

Then mount it and add it to the trusted certificate directories:

```yaml
extraVolumeMounts:
  - name: extra-certs
    mountPath: /etc/ssl/extra-certs
    readOnly: true
extraVolumes:
  - name: extra-certs
    configMap:
      name: redis-self-signed-ca
extraEnv:
  - name: SSL_CERT_DIR
    value: /etc/ssl/extra-certs:/etc/ssl/certs
```

#### Option 2: Skipping certificate verification

Disables TLS certificate verification. Suitable for testing, not recommended for production. Set it per
endpoint with `"insecureSkipVerify": true` (see above), or for all endpoints:

```yaml
redis:
  insecureSkipVerify: true
```

Beyond the settings above, this extension supports the configuration common to all Steadybit
extensions:

- [extension-kit](https://github.com/steadybit/extension-kit#environment-variables) — HTTP and
  health ports, TLS and mutual TLS, unix domain socket, logging, and pprof.
- [Target Filtering](https://github.com/steadybit/discovery-kit/blob/main/docs/target-filtering.md) —
  stop the extension reporting targets you do not want.
- [Group Matching](https://github.com/steadybit/discovery-kit/blob/main/docs/target-enrichment.md#group-matching) —
  tag discovered targets with a group, so enrichment rules only match within it.

## Supported targets

### Redis instance

Discovers Redis instances and exposes attributes like:
- `redis.host` - Redis host
- `redis.port` - Redis port
- `redis.version` - Redis version
- `redis.role` - Instance role (master/replica)
- `redis.cluster.enabled` - Cluster mode status

### Redis database

Discovers Redis databases (db0-db15) and exposes:
- `redis.database.index` - Database index
- `redis.database.keys` - Key count in database
- `redis.database.name` - Database name (e.g., "db0")

## Supported actions

### Attacks

#### Exhaust connections
- **ID**: `com.steadybit.extension_redis.instance.connection-exhaustion`
- **Target**: Instance
- **Description**: Opens many connections to test connection limit handling
- **Parameters**:
  - `duration` - How long to hold connections
  - `numConnections` - Number of connections to open (default: 100)

#### Pause write clients
- **ID**: `com.steadybit.extension_redis.instance.client-pause`
- **Target**: Instance
- **Description**: Suspends write command processing using `CLIENT PAUSE ... WRITE`. Reads (including the extension's discovery probes) keep flowing, so this attack is fully reversible — `CLIENT UNPAUSE` works because Redis only stalls data-writing commands during a WRITE pause.
- **Parameters**:
  - `duration` - How long to pause write commands
- **Reversibility**: Stop sends `CLIENT UNPAUSE`; pause also auto-expires after the configured duration.
- **Why writes only**: `CLIENT PAUSE ALL` cannot be aborted early — Redis applies the pause check to every non-master command, including `CLIENT UNPAUSE` itself, so the attack would run for its full duration with no way to roll back. WRITE mode avoids that trap.

#### Limit maxmemory
- **ID**: `com.steadybit.extension_redis.instance.maxmemory-limit`
- **Target**: Instance
- **Description**: Reduces Redis maxmemory to force evictions or OOM errors
- **Parameters**:
  - `duration` - How long to apply the limit
  - `maxmemory` - Memory limit (e.g., "10mb", "1gb")
  - `evictionPolicy` - noeviction, allkeys-lru, allkeys-lfu, volatile-lru, volatile-ttl, or keep original
- **Reversibility**: Fully reversible - restores original settings on stop

#### Force cache expiration
- **ID**: `com.steadybit.extension_redis.database.cache-expiration`
- **Target**: Database
- **Description**: Sets TTL on string keys matching a pattern to force expiration (non-string keys are skipped)
- **Parameters**:
  - `duration` - Attack duration (for tracking)
  - `pattern` - Key pattern to match (only string keys are affected)
  - `ttl` - TTL in seconds before keys expire (default: 5)
  - `maxKeys` - Maximum keys to affect (default: 100)
  - `restoreOnStop` - Restore keys with original values and TTLs when attack stops (default: false)
- **Reversibility**: Reversible when `restoreOnStop` is enabled - recreates expired keys with original values and TTLs

#### Stop Sentinel
- **ID**: `com.steadybit.extension_redis.instance.sentinel-stop`
- **Target**: Instance
- **Description**: Stops a Redis Sentinel server using DEBUG SLEEP, making it unresponsive to all clients and other Sentinels
- **Parameters**:
  - `duration` - How long the Sentinel should be unresponsive (default: 30s)
- **Reversibility**: Auto-recovers after the sleep duration

### Checks

#### Memory usage check
- **ID**: `com.steadybit.extension_redis.instance.check-memory`
- **Target**: Instance
- **Description**: Monitors Redis memory usage and fails if threshold exceeded
- **Parameters**:
  - `duration` - Monitoring duration
  - `maxMemoryPercent` - Max memory as % of maxmemory (default: 80%)
  - `maxMemoryBytes` - Max memory in MB (optional)

#### Latency check
- **ID**: `com.steadybit.extension_redis.instance.check-latency`
- **Target**: Instance
- **Description**: Monitors Redis response latency
- **Parameters**:
  - `duration` - Monitoring duration
  - `maxLatencyMs` - Maximum allowed latency in ms (default: 100)

#### Connection count check
- **ID**: `com.steadybit.extension_redis.instance.check-connections`
- **Target**: Instance
- **Description**: Monitors connected clients and fails if threshold exceeded
- **Parameters**:
  - `duration` - Monitoring duration
  - `maxConnectionsPct` - Max connections as % of maxclients (default: 80%)
  - `maxConnections` - Absolute max connections (optional)

#### Replication lag check
- **ID**: `com.steadybit.extension_redis.instance.check-replication`
- **Target**: Instance
- **Description**: Monitors Redis replication status and lag for replicas
- **Parameters**:
  - `duration` - Monitoring duration
  - `maxLagSeconds` - Maximum allowed replication lag (default: 10s)
  - `requireLinkUp` - Fail if master link is down (default: true)

## Demo environment & chaos experiments

A complete demo environment with a sample application and chaos engineering experiments is available in the `demo/` directory.

### Quick start

```bash
cd demo
docker-compose up -d
```

This starts:
- **redis-master**: Primary Redis (port 6379)
- **redis-replica**: Replica for HA testing (port 6380)
- **demo-app**: Sample app with caching (port 3400)
- **load-generator**: Continuous traffic generator

### Chaos experiments

See [demo/CHAOS_EXPERIMENTS.md](demo/CHAOS_EXPERIMENTS.md) for detailed chaos engineering scenarios including:

**User-Facing Scenarios:**
- Cache unavailability impact
- Session loss handling
- Slow cache response
- Cache stampede (thundering herd)

**SRE/Platform Scenarios:**
- Connection pool exhaustion
- Memory pressure & eviction
- Replication lag
- Redis failover

## Installation

### Helm

```bash
helm repo add steadybit https://steadybit.github.io/helm-charts
helm repo update
helm install steadybit-extension-redis steadybit/steadybit-extension-redis \
  --set redis.auth.managementEndpoints='[{"url":"redis://redis:6379"}]'
```

#### Restricting access to the extension

The extension executes every request it receives on its port. To only admit the Steadybit agent, enable the
NetworkPolicy of the Helm chart with `--set networkPolicy.create=true` (requires a network plugin that enforces
network policies), or configure mutual TLS. See
[Extension Network Policy](https://github.com/steadybit/helm-charts/blob/main/docs/extension/network-policy.md).

### Docker

```bash
docker run -d \
  -e STEADYBIT_EXTENSION_ENDPOINTS_JSON='[{"url":"redis://redis:6379"}]' \
  -p 8083:8083 \
  ghcr.io/steadybit/extension-redis:latest
```

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for build prerequisites, Makefile targets, and the local development workflow.

## License

MIT License - see [LICENSE](LICENSE) for details.
