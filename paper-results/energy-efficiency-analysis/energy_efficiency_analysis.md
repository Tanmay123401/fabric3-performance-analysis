# Energy Efficiency Analysis

## Input Data
- Benchmark summary: `/Users/tanmay/fabric-3-research/paper-results/queueing-analysis/benchmark_summary.csv`.
- Resource summary: `/Users/tanmay/fabric-3-research/paper-results/bottleneck-analysis/paper-initial/resource_summary.csv`.
- Values are derived from existing benchmark results; no synthetic measurements are used.

## Metrics
- CPU Energy Efficiency: `throughput_tps / cpu_percent`.
- Memory Energy Efficiency: `throughput_tps / memory_mib`.
- Composite Resource Score: `cpu_percent + (memory_mib / 100)`.
- Composite Efficiency: `throughput_tps / resource_score`.
- CPU Cost per Transaction: `cpu_percent / throughput_tps`.
- Memory Cost per Transaction: `memory_mib / throughput_tps`.

## Key Findings
- Peak energy-efficient operating point: 250 TPS with composite efficiency 1.3936.
- Least efficient operating point: 50 TPS with composite efficiency 0.7153.
- Efficiency drop after peak/saturation: 0.00% by 250 TPS.
- Resource utilization trend: CPU rises from 64.35% to 172.52% (168.1% change), while memory rises from 546.3 MiB to 635.5 MiB (16.3% change).

## Interpretation
- Efficiency improves initially because fixed network and container overhead is amortized across more successful transactions as offered load increases.
- Efficiency decreases near saturation when extra CPU and memory pressure no longer produce proportional throughput gains.
- Latency, throughput, and efficiency are coupled: rising throughput can improve efficiency until latency spikes indicate queueing and scheduling pressure, after which resource cost per transaction grows.
- At the peak efficiency point (250 TPS), p95 latency is 603.1 ms.
- At the highest offered load (250 TPS), p95 latency is 603.1 ms.

## Bottleneck Observations
- A falling composite-efficiency curve alongside rising p95 latency suggests resource saturation rather than useful scaling.
- CPU pressure is weighted directly in the composite score; memory pressure contributes as `memory_mib / 100` to keep units comparable for this analysis.

## Artifacts
- `energy_efficiency_analysis.csv`.
- `cpu_energy_efficiency_vs_offered_load.png`.
- `memory_energy_efficiency_vs_offered_load.png`.
- `composite_efficiency_vs_offered_load.png`.
- `cpu_cost_per_transaction_vs_offered_load.png`.
- `memory_cost_per_transaction_vs_offered_load.png`.
- `composite_efficiency_vs_latency.png`.

## Figures
![CPU Energy Efficiency](cpu_energy_efficiency_vs_offered_load.png)
![Memory Energy Efficiency](memory_energy_efficiency_vs_offered_load.png)
![Composite Efficiency](composite_efficiency_vs_offered_load.png)
![CPU Cost per Transaction](cpu_cost_per_transaction_vs_offered_load.png)
![Memory Cost per Transaction](memory_cost_per_transaction_vs_offered_load.png)
![Composite Efficiency vs Latency](composite_efficiency_vs_latency.png)
