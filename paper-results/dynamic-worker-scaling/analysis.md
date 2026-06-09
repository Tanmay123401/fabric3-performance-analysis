# Dynamic Worker Scaling Analysis

## Experiment Setup
- Hyperledger Fabric version: 3.1.4.
- Target TPS: 200.
- Transaction count per run: 1000.
- Payload size: 1 KB.
- Worker counts: 1, 5, 10, 20, 40.
- Chaincode/network: same `basic` chaincode on `mychannel` using the existing Fabric test network.

## Key Findings
- Highest throughput occurs at 5 workers: 172.98 TPS.
- Lowest p95 latency occurs at 5 workers: 1842.0 ms.
- Best success behavior occurs at 5 workers with 100.00% success.
- Saturation begins around 10 workers because throughput gain over the previous point falls below 5% of 1-worker throughput.
- Recommended worker count for this run: 5 workers.
- Client-side bottleneck assessment: A single worker under-generates the fixed 200 TPS workload, so client-side load generation is a bottleneck at 1 worker. Even the best worker count remains below 90% of target TPS, indicating that client/network coordination limits this setup before the requested 200 TPS is reached.
- Highest observed average container CPU is `peer0.org1.example.com` at 40 workers: 60.8%.

## Interpretation
- Throughput scaling shows whether Caliper's client-side worker pool can drive the fixed 200 TPS workload without under-generating load.
- Latency trends show the cost of increasing client-side concurrency while the offered TPS stays constant.
- If throughput is low at small worker counts and approaches the target as workers increase, the load generator is the bottleneck at low worker counts.
- If throughput stays near target while latency and peer CPU rise, the Fabric network is absorbing the offered load but paying more scheduling and commit overhead.

## Artifacts
- `worker_scaling_summary.csv`: throughput, success/failure, and latency percentiles by worker count.
- `resource_summary.csv`: average and max CPU/memory by container and worker count.
- `docker_stats_raw.csv`: raw Docker stats samples captured during every run.
- `throughput_vs_worker_count.png`.
- `average_latency_vs_worker_count.png`.
- `p95_p99_latency_vs_worker_count.png`.
- `success_rate_vs_worker_count.png`.
- `peer_cpu_usage_vs_worker_count.png`.
- `memory_usage_vs_worker_count.png`.
- `scalability_efficiency_vs_worker_count.png`.
- `resource_cost_per_successful_tx_vs_worker_count.png`.
- `resource_cost_per_tx_vs_worker_count.png`.

# Adaptive Dynamic Worker Scaling Analysis

## Configuration
- Initial workers: 5.
- Worker range: 1 to 50.
- Worker step: 5.
- Target TPS: 250.
- Payload size: 1 KB.
- Control interval: 10 seconds.
- Control intervals executed: 5.

## Scaling Decisions
- `hold`: 4 interval(s).
- `scale_down`: 1 interval(s).

## Worker Count Evolution
- 5 -> 1 -> 1 -> 1 -> 1

## Key Findings
- Maximum sustainable worker count under policy thresholds: 1.
- Best throughput observed at interval 3 with 1 workers: 206.88 TPS.
- Throughput improvement over the initial fixed-worker window: 24.96%.
- Adaptive scaling reduced p95 latency from 10165.6 ms to 207.0 ms.

## Interpretation
- The policy scales down when p95 latency crosses 500 ms or success rate falls below 95%.
- The policy scales up only when p95 latency is below 150 ms and success rate is above 99%.
- If the worker count quickly falls to the minimum and remains there, the workload is already above the stable latency target for this Fabric setup.

## Artifacts
- `dynamic_scaling_log.csv`: one row per control interval.
- `worker_count_vs_time.png`.
- `throughput_vs_time.png`.
- `p95_latency_vs_time.png`.
- `worker_count_vs_throughput.png`.
- `worker_count_vs_p95_latency.png`.
