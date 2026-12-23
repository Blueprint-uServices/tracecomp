# TraceComp

TraceComp generates distributed trace datasets for evaluating trace comparison tools. 
To generate the trace dataset, TraceComp executes the same workload against two versions
of a microservice application, one baseline and one with a known modification in the application structure.

TraceComp uses [Blueprint](https://github.com/Blueprint-uServices/blueprint) to generate the different versions of the microservice application and workload generator. 
TraceComp configures the application with OpenTelemetry to instrument the services and export spans to Jaeger. 
The download scripts save each trace as a separate JSON file.

## Specifying Modifications

The modifications need to be specified in a JSON file.
The location to the JSON file must be passed as a parameter to the `-modify_config` option. 
Following is an example modification from an existing JSON file for the HotelReservation application: [failure_geo.json](applications/hotel_reservation/wiring/configs/failure_geo.json).

```json
{
  "targets": [
    { "name": "geo_service", "mtype": "prob_fail", "prob_fail": 90 }
  ]
}
```

Each entry in `targets` names a service and a modification. 
The name field must match a valid service name that is defined in the application's corresponding file.
In the above example, TraceComp injects failures into the geo service with 90% probability.

### Supported Modifications

The [modifier](tracemodifier/modify.go) supports three modification types.

| `mtype` | Parameters | Effect |
| --- | --- | --- |
| `delay` | `max_delay` in milliseconds | Adds a random delay up to the configured maximum |
| `prob_fail` | `prob_fail` as a percentage | Causes a fraction of calls to fail |
| `retry_spans` | `max_retries` and a `timeout` such as `"100ms"` | Enables retries with a timeout, which can add spans to a trace |

See the [example configurations](applications/hotel_reservation/wiring/configs/) for use of different modifications for the Hotel Reservation application.

## Example Usage

In this example usage, we generate a Hotel Reservation trace dataset.
To generate the dataset, we will run the same workload against two different versions of the application. 

### Requirements

+ Go 1.26
+ Docker-Compose
+ Python3 available as `python`

### 1. Generate both versions

Run the following commands from the repository root in a single Bash session.
The first command creates a temporary directory for the generated files.
The two `go run` commands generate the two versions of the Hotel Reservation application and its workload generator in separate subdirectories.

```bash
build=$(mktemp -d)
(
  set -e
  cd applications/hotel_reservation/wiring
  go run . -w original -o "$build/baseline"
  go run . -w modify -o "$build/search-delay" \
    -modify_config configs/temporal_search_10ms.json
)
```

The baseline provides the ground truth traces.
The [search-delay configuration](applications/hotel_reservation/wiring/configs/temporal_search_10ms.json)
adds a random delay of up to 10ms to calls to `search_service` which generates traces that have
delays of upto 10ms in every request on the APIs executed by search service.

### 2. Start Hotel Reservation

Set `run` to the directory name of the version you want to deploy. Start with `baseline`.

```bash
run=baseline
deployment="$build/$run"
(
  set -e
  cd "$deployment/docker"
  docker compose --env-file ../.env up -d --build --wait
  docker compose --env-file ../.env ps
)
```

Check the `PORTS` column for Jaeger's mapping to container port `16686`.
For example, `0.0.0.0:12349->16686/tcp` means the query API is available on host port `12349`.
Use that host port in the following command and in the `url` assignment in
[download_traces.sh](scripts/download_traces.sh). Changing `JAEGER_ADDR` alone has no effect.

```bash
curl -fsS http://localhost:12349/api/services
```

The download script queries the last hour of traces and uses `$run` only to name the output directory.

### 3. Run the workload

Load the service addresses from the deployment's `.local.env` and run the workload generator
for one minute at a target rate of 1,000 requests per second.

```bash
(
  set -e
  cd "$deployment"
  set -a
  source .local.env
  set +a
  ./wlgen/wlgen_proc/wlgen_proc/wlgen_proc -duration 1m -tput 1000 -outfile stats.csv
)
```

The default request mix is 60% Search, 38% Recommend, 1% User, and 1% Reservation.
The generator prints a summary when it finishes and writes per-request statistics to `$deployment/stats.csv`.

### 4. Download the traces

The download script uses `curl` and overwrites and deletes `tmp.json` in the repository root.

```bash
./scripts/download_hotel_reservation.sh "$run"
```

The script downloads up to 10,000 traces per operation and saves each trace as
`applications/hotel_reservation/traces/<operation>/<run>/<traceID>.json`.
Count the files for each operation before shutting down Jaeger.

```bash
for api in Search Recommend User Reservation
do
  dir="applications/hotel_reservation/traces/FrontEndServiceServer_${api}Handler/$run"
  printf '%s ' "$api"
  find "$dir" -type f -name '*.json' | wc -l
done
```

### 5. Stop the deployment and repeat with the other version

```bash
(cd "$deployment/docker" && docker compose --env-file ../.env down)
```

Repeat steps 2–4 with `run=search-delay` in place of `run=baseline`, then run the shutdown command above.
Each operation directory should now contain two subdirectories, `baseline/` and `search-delay/`.
