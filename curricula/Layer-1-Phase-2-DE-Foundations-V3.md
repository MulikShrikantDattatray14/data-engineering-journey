# Phase 2 — Data Engineering Foundations, Layer 1 V3.0
Approved by learner. 36 gross study hours, six six-hour equivalents; provisional Jan 11–16 2027, conditional on Phase 1 readiness. Initial career target INR 20 LPA+ opportunities, not guaranteed. Absolute zero for new concepts; diagnose existing Git experience. One primary module at a time, prerequisite-first. All earlier learning preserved.

## Approved modules
1. Linux and Shell Scripting (6h): OS/terminal/shell/filesystem; pwd/ls/cd, paths; mkdir/touch/cp/mv/rm; cat/head/tail/less/wc; grep/find; sort/uniq/cut/awk/sed basics; permissions/ownership/chmod; pipes/stdin/stdout/stderr/redirection; PATH/export; ps/top/kill/exit codes; shell variables/arguments/conditions/loops/functions; tar/gzip/zip; SSH/secure transfer; cron; logs/disk usage/troubleshooting. Use safe test files, never expose credentials.
2. Git and GitHub (3h): version control, working/staging/local/remote; init/clone/status/add/commit/fetch/pull/push; branch/switch/checkout/merge/conflicts; log/diff/restore/revert; PRs/reviews/issues; gitignore/README/requirements; secrets hygiene.
3. DE fundamentals and architecture (6h): lifecycle/responsibilities; databases/APIs/files/logs/events; batch/microbatch/streaming; operational/lake/warehouse/lakehouse storage; cleaning/enrichment/aggregation; consumption; scheduling/dependencies/orchestration; volume/velocity/throughput/latency; fault tolerance/retries/recovery/idempotency; completeness/validity/uniqueness/consistency; metadata/lineage; cost/performance/correctness/complexity tradeoffs.
4. Storage and file formats (6h): files/blocks/objects, filesystem, buckets/keys/prefixes; CSV/JSON/JSONL practical, Avro/ORC conceptual, Parquet practical; row vs columnar; gzip/Snappy, schema evolution, partitioned datasets, small-file problem, format selection.
5. ETL/ELT and integration (6h): extraction from files/APIs/databases; full/incremental loads, CDC insert/update/delete, watermarks; filtering/cleaning/enrichment/aggregation/schema mapping; append/overwrite/upsert; idempotency/dedup; retry/reject/quarantine, late data, reconciliation and dependencies.
6. Distributed Computing (6h): CPU/RAM/disk limits, clusters/coordinators/workers, parallelism/concurrency, partitions/task distribution, serialization/network overhead, shuffle/locality, fault tolerance/skew, scale-up/out, communication and coordination tradeoffs.
7. Hadoop Ecosystem (3h): Big Data volume/velocity/variety; Hadoop role, HDFS/NameNode/DataNode/blocks/replication; MapReduce map/shuffle/sort/reduce; YARN, Hive, HBase/Sqoop/Flume awareness; Hadoop vs Spark and HDFS vs object storage. No deep legacy administration.

## Provisional daily plan
Jan 11 Linux 6h; Jan 12 Git3/architecture3; Jan 13 architecture3/storage3; Jan 14 storage3/ETL3; Jan 15 ETL3/distributed3; Jan 16 distributed3/Hadoop3. Total 36 gross hours inclusive of revision and assessments. Regular day illustrative 270m primary labs/learning, 20m SQL recall,20m Python recall,20m modelling recall,30m assessment/revision. Actual phase-specific time lower; extend for readiness.

## Six small independent labs
Linux file automation/archive/error logging; Git branch/commit/conflict/PR; CSV/JSON to Parquet and schema checks; incremental rerunnable ETL; e-commerce architecture design; distributed partition/shuffle/skew/failure reasoning. No full portfolio projects credited.

## Exit gates
Independently navigate/process files/script, use Git safely, explain end-to-end architecture, choose format/storage, explain ETL/ELT/full/incremental, implement idempotent pipeline, explain partitions/parallelism/shuffle/skew/fault tolerance and HDFS/MapReduce/YARN. Existing independent assessment and spaced-retention standards apply. Actual execution only credited when performed. No new learning credit. Phase 3 Spark-first next, conditional on prerequisites.

## Later layers
Advanced shell/Git/formats/integration/distributed techniques L2; production automation/resilience/scale/performance L3; storage internals/distributed algorithms/resource management L4. Source materials remain coverage benchmarks not primary teaching sources; reconcile new material and all remaining source concepts across layers. Original atomic source audits pending. Dates/budget provisional, not mastery deadlines.
