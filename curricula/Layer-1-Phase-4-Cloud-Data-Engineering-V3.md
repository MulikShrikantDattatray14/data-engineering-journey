# Phase 4 — Cloud Data Engineering, Layer 1 V3.0
Approved by learner. 60 gross hours, 10 six-hour equivalents; provisional Feb 3–13 2027 conditional on Phase 3 readiness. Absolute-zero, prerequisite-first, independent labs. AWS primary, Snowflake additional warehouse. INR 20 LPA+ opportunity target, no guarantee. Preserve prior learning.

## Approved modules
1. Cloud fundamentals (6h): on-prem/cloud, public/private/hybrid, IaaS/PaaS/SaaS, regions/AZs, VM/container/serverless compute, object/block/file storage, IP/DNS/ports/protocols, VPC/subnets/public-private networks, scale/elasticity/availability, RPO/RTO, pricing/data transfer, shared responsibility, AWS ecosystem, Azure/GCP awareness.
2. AWS security and IAM (6h): account/root security/MFA, authentication/authorization, users/groups/roles, JSON policies Effect/Action/Resource/Condition, least privilege/explicit deny/resource policies, STS temporary credentials, CLI authentication, encryption at rest/in transit, KMS, Secrets Manager, VPC/security groups, CloudTrail/CloudWatch, AWS Budgets. Prefer temporary credentials and secure human access.
3. AWS DE (30h):
- S3 (6h): buckets/objects/keys/prefixes/URIs, create/upload/download, versioning/storage classes/lifecycle, Block Public Access/policies/encryption, partitioned organization/events, Python/Spark access, data lake/cost.
- Glue (9h): serverless ETL, Data Catalog/databases/tables/crawlers/schema discovery, ETL jobs/Studio/PySpark/DynamicFrames vs DataFrames, source/target connections, parameters/bookmarks/incremental processing, schedules/triggers/monitoring/CloudWatch/errors, workers/DPU/cost.
- Athena (4h): serverless SQL, Catalog/external tables/S3, CSV/Parquet, partitions/pruning, CTAS, workgroups/result location/history/troubleshooting/scan cost and optimization.
- Lambda (3h): serverless/events/handlers/context/env vars/execution roles/S3 triggers/Boto3/timeouts/memory/retries/logs/Lambda vs Glue.
- EventBridge and Step Functions (2h): events/schedules/routing/Scheduler, state machines/Task/Choice/Retry/Catch/service integration/orchestration.
- EMR (2h): managed Spark, primary/core/task nodes, Serverless, S3, EMR vs Glue vs Databricks/cost.
- Supporting services (2h): EC2/RDS/DynamoDB/DMS/Kinesis Data Streams/Data Firehose/SQS/SNS/Lake Formation architecture awareness.
- CLI/Boto3/integration (2h): secure authentication, S3 commands, clients/sessions, reading/uploading, service calls/pagination/errors/configuration.
4. Redshift (6h): MPP/columnar, provisioned/serverless, schemas/tables, COPY/UNLOAD S3, AUTO/KEY/ALL/EVEN distribution, sort keys/compression, dimensional models/materialized views/basic EXPLAIN/Spectrum/IAM and database roles/cost.
5. Snowflake (12h): storage/compute/cloud services, virtual warehouses/sizing/auto suspend-resume/scaling/micro-partitions/pruning; Snowsight/database/schema/table/view, permanent/transient/temp, RBAC/privileges; internal/external stages/file formats/storage integration/COPY INTO CSV JSON Parquet/S3/validation/errors/Snowpipe/unload; SQL/QUALIFY/MERGE/VARIANT/ARRAY/OBJECT/PARSE_JSON/FLATTEN/dimensional models; Time Travel/Fail-safe/zero-copy clone/Streams/Tasks/incremental/SCD1/2/Query Profile/cost/pruning.

## Provisional daily plan
Feb3 cloud6; Feb4 IAM6; Feb5 S3 6; Feb6 Glue6; Feb7 Glue3; Feb8 Athena4/Lambda2; Feb9 Lambda1/orchestration2/EMR2/support1; Feb10 support1/CLI-Boto3 2/Redshift3; Feb11 Redshift3/Snowflake3; Feb12 Snowflake6; Feb13 Snowflake3/final assessment embedded. Total 60 gross hours. Daily 90m theory,180m labs,60m prior recall,30m assessment, Sunday half. Actual cloud-specific time lower; dates conditional.

## Eight labs
Secure account/environment and role; S3 data lake; Glue raw-to-Parquet; Athena partition comparison; Lambda event workflow; CLI/Boto3 integration; Redshift loading/analytical model; Snowflake staging/Streams/Tasks. Integrated architecture S3→Glue/Catalog→processed S3→Athena or Redshift or Snowflake, with IAM/monitoring/orchestration. No new learning credit. No account deployment or spending authorized by curriculum approval. Verify trial eligibility/quotas/regions/access/prices before labs; MFA/private storage/temporary creds/least privilege/no secrets in GitHub/budget alerts and cleanup; alerts not hard caps. Use small datasets or local alternatives; label conceptual/guided vs actual hands-on.

## Exit gates
Independent cloud/network/service model explanation, least privilege IAM, secure S3, Glue/Catalog/crawler/ETL, Athena partitions, bookmarks/incremental, Lambda events, Glue vs EMR vs Databricks, Redshift loading, Snowflake storage-compute/loading/transforms/Streams Tasks, architecture/security/cost/performance choices; existing medium>=90%, selected hard>=80%, delayed retention and no critical gaps standards. Adaptive 15–20 cloud,10–15 IAM,25–35 AWS,8–12 architecture,15–20 warehouse SQL,8 labs,2 mocks; integrate without double-counting. Actual execution only credited when performed.
## Later layers
L2 advanced Glue/workflows/warehouse tuning/CDC/streaming/IAM; L3 multi-account/private networks/monitoring/DR/automation/sizing/cost; L4 enterprise/cross-region/security/multi-cloud/internals. Source concepts retained across all layers; atomic reconciliation pending. Study budget ambitious, not mastery deadline.
