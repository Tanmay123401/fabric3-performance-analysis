# Resource Efficiency Analysis

## Source Data
- Reused existing bottleneck analysis inputs from `/Users/tanmay/fabric-3-research/paper-results/bottleneck-analysis/paper-initial`.
- No benchmark, Caliper, or Fabric rerun was performed.

## Metrics
- `CPU Efficiency = throughput_tps / avg_cpu_percent`.
- `Memory Efficiency = throughput_tps / avg_memory_used_mib`.
- `Scalability Efficiency = throughput_tps / target_tps`.
- `CPU Cost per Transaction = avg_cpu_percent / success_tx`.
- `Memory Cost per Transaction = avg_memory_used_mib / success_tx`.

## Key Findings
- Best system CPU efficiency occurs at 250 TPS: 1.4450 TPS per CPU percent.
- Best system memory efficiency occurs at 250 TPS: 0.3923 TPS per MiB.
- Best scalability efficiency occurs at 50 TPS: 0.9988.
- Lowest system CPU cost per transaction occurs at 250 TPS: 0.086260 CPU percent per successful transaction.
- Lowest system memory cost per transaction occurs at 250 TPS: 0.317733 MiB per successful transaction.
- Highest per-container CPU cost is `peer0.org1.example.com` at 50 TPS: 0.067250 CPU percent per successful transaction.

## Artifacts
- `stage_summary.csv`: copied source stage summary used for throughput and success counts.
- `resource_summary.csv`: copied source resource summary used for CPU and memory.
- `resource_efficiency_by_container.csv`: per-container efficiency and cost metrics.
- `resource_efficiency_system.csv`: system-total efficiency and cost metrics.
- `cpu_efficiency_vs_tps.png`: CPU efficiency across load levels.
- `memory_efficiency_vs_tps.png`: memory efficiency across load levels.
- `scalability_efficiency_vs_tps.png`: achieved throughput relative to target load.
- `resource_cost_per_tx.png`: system CPU and memory cost per successful transaction.
