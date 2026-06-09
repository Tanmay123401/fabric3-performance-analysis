# Queueing Theory Analysis

## Input
- Source data: real Hyperledger Fabric benchmark results.
- `benchmark_summary.csv` is normalized from the bottleneck stage summary.
- Maximum observed throughput across available experiment CSVs: 249.283 TPS.
- Service rate with 5% safety margin: 261.747 TPS.

## Formulas
- Arrival rate: `lambda = measured throughput_tps`.
- Service rate: `mu = max_observed_throughput * 1.05`.
- Utilization: `rho = lambda / mu`.
- Average queue length: `Lq = rho^2 / (1 - rho)`.
- Average system length: `L = rho / (1 - rho)`.
- Average waiting time: `Wq = Lq / lambda`.
- Average response time: `W = 1 / (mu - lambda)`.
- Queue delay percentage: `queue_delay_pct = (Wq / W) * 100`.

## Computed Metrics
- Utilization first exceeds 0.8 at target 250 TPS (rho=0.952).
- Utilization first exceeds 0.9 at target 250 TPS (rho=0.952).
- Maximum queue length occurs at target 250 TPS: Lq=19.048.
- Maximum waiting time occurs at target 250 TPS: Wq=0.0764 s.

## Interpretation
- The M/M/1 model treats the Fabric transaction pipeline as a single service station.
- As utilization approaches 1.0, queue length and waiting time rise nonlinearly.
- The warning threshold is rho > 0.8; saturation pressure is rho > 0.9.
- Queueing delay percentage estimates how much response time is caused by waiting rather than service capacity.

## Saturation Point
- Modeled saturation begins at target 250 TPS, where rho=0.952.

## Bottleneck Observations
- The queueing model predicts the heaviest backlog at target 250 TPS.
- At that point, the observed benchmark p95 total latency was 603.1 ms.
- This links the empirical latency growth to utilization-driven queue buildup.

## Artifacts
- `benchmark_summary.csv`: normalized real benchmark input.
- `queueing_analysis.csv`: M/M/1 queueing metrics.
- `utilization_vs_offered_load.png`.
- `queue_length_vs_offered_load.png`.
- `waiting_time_vs_offered_load.png`.
- `response_time_vs_offered_load.png`.
- `queue_delay_percentage_vs_offered_load.png`.
