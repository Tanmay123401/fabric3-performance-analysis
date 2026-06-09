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
