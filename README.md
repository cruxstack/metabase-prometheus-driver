# metabase-prometheus-driver

A Metabase community driver that runs native PromQL queries against Grafana
Mimir and Prometheus.

## Features

- Runs PromQL from Metabase as instant, range or label-values queries.
- Works with Prometheus and Grafana Mimir, including multitenant Mimir.
- Fills Metabase parameters and date ranges into PromQL with correct escaping.
- Returns native histograms as rows with their count, sum and buckets.
- Connects with no authentication, Basic or a Bearer token.
- Caps query range, data points, rows and response size.
- Never logs credentials or raw PromQL, and never skips TLS verification.
- Ships as one JAR with a checksum, SBOM, Sigstore bundle and build provenance.

## How it works

The driver is read-only and runs native queries only: it does not translate
visual queries into PromQL. A small Clojure adapter registers it with Metabase;
query, HTTP, parsing and result logic is in Kotlin. It calls the standard
Prometheus HTTP API and bundles no HTTP or JSON library.

The JAR runs inside the Metabase process, so treat it as trusted code. It
takes the backend URL from the database settings, uses the JVM trust store,
follows only redirects that keep the scheme, host and port, and allows no
custom headers.

## Usage

Community drivers work only on self-hosted Metabase, not Metabase Cloud.

1. Download `prometheus.metabase-driver.jar` and its `.sha256` file from the
   [latest release](https://github.com/cruxstack/metabase-prometheus-driver/releases/latest).
2. Verify the checksum and, for production, the Sigstore bundle and build
   provenance; see [Releasing](docs/releasing.md) for the commands.
3. Copy the JAR into the Metabase plugins directory: by default a `plugins`
   folder beside the Metabase JAR, or the one `MB_PLUGINS_DIR` points at.
4. Restart Metabase and add a database of type `Mimir / Prometheus`.

## Configuration

| Setting                        | Description                                                                | Default    |
| ------------------------------ | -------------------------------------------------------------------------- | ---------- |
| Base URL                       | Such as `https://mimir.example.com/prometheus` or `http://prometheus:9090` | required   |
| Mimir Tenant ID                | Sent as `X-Scope-OrgID`, for multitenant Mimir                             |            |
| Authentication mode            | None, Basic or Bearer token                                                | None       |
| Username, Password             | Basic credentials                                                          |            |
| Bearer token                   | Bearer credentials                                                         |            |
| Connect timeout                | Advanced                                                                   | `10s`      |
| Query timeout                  | Advanced                                                                   | `120s`     |
| Maximum query range            | Advanced                                                                   | `31d`      |
| Maximum data points per series | Advanced; also sets the automatic step                                     | `1100`     |
| Minimum range step             | Advanced                                                                   | `15s`      |
| Maximum returned rows          | Advanced                                                                   | `100000`   |
| Maximum response size in bytes | Advanced                                                                   | `33554432` |

Path prefixes in the base URL, such as Mimir's `/prometheus`, are kept.

## Querying

A plain query is an instant query at the time the question runs. An optional
first line starting with `# metabase-mimir` picks the mode, step and time
range:

```promql
# metabase-mimir mode=range step=auto time={{when}}
sum by (service) (rate(http_requests_total{service=~{{service}}}[$__interval]))
```

| Key     | Values                              | Default                       |
| ------- | ----------------------------------- | ----------------------------- |
| `mode`  | `instant`, `range`, `label-values`  | `instant`                     |
| `step`  | Prometheus duration or `auto`       | `auto` in range mode          |
| `time`  | One Metabase date or date-range tag | Previous hour                 |
| `label` | Prometheus label name               | Required in label-values mode |

`$__start`, `$__end`, `$__range` and `$__interval` are replaced with the
query's range and step. See [Querying](docs/querying.md) for parameters, result
columns, limits and troubleshooting.

## Compatibility

The same packaged JAR is tested against Metabase `v0.60.3.8` and `v0.65.9.4`,
each with Grafana Mimir `3.2.7` and Prometheus `3.17.0`. See
[Compatibility](docs/compatibility.md) for the support policy and
[Architecture](docs/architecture.md) for the Metabase internals the driver
depends on.

## Development

You need only Git, Docker with Compose and [Atmos](https://atmos.tools). Builds
and tests run in pinned containers, the same locally and in CI; don't install
Java, Gradle, Kotlin or Clojure on the host for this repository.

```bash
atmos project doctor            # check the Atmos and Docker toolchain
atmos test unit                 # Kotlin unit and contract tests
atmos workflow verify -f verify # lint, unit tests, package and security scan, as CI runs
atmos test mimir                # live contract suite against Mimir
atmos test prometheus           # live contract suite against Prometheus
atmos test metabase             # packaged JAR through Metabase and Mimir
atmos test metabase-synthetic   # packaged JAR through Metabase and a built-in fixture
atmos workflow compatibility -f compatibility  # every Metabase and backend pairing
atmos package                   # writes build/plugin/prometheus.metabase-driver.jar
atmos project lock              # after changing Gradle dependencies; commit the results
```

Keep the Clojure adapter small: query, transport, parsing and result behavior
belong in Kotlin with fast tests. Add a live backend or packaged-JAR test for
anything specific to a backend or Metabase version.

`atmos demo up` starts Mimir, a process that feeds it test metrics, and
Metabase with the packaged driver, then creates the Mimir connection and a
dashboard. Sign in at <http://localhost:3000> as `admin@example.test` with
`MetabaseLocal123!`. `atmos demo logs`, `atmos demo down` and
`atmos demo reset` follow, stop and wipe it.

![Local Mimir dashboard in Metabase](docs/images/demo-dashboard.png)

## License

Apache-2.0. See [LICENSE](LICENSE).
