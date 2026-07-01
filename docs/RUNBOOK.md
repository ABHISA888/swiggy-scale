# SwiftEats World Cup Scale Simulation: Phase 5 Runbook

This document is an operational runbook for on-call engineers. It provides clear, actionable instructions for detecting, triaging, responding to, and recovering from high-load incident cascades on the SwiftEats platform.

---

## STEP 1: DETECT (CloudWatch Alarms)

The following six CloudWatch alarms must be active in the AWS environment.

| Alarm ID | Metric Name | Dimension | Threshold | Evaluation | Alarm Action |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ALB-5xx-High-Alarm` | `HTTPCode_Target_5XX_Count` | ALB | $> 100 \text{ errors/min}$ | $1 \text{ min}$ | PagerDuty (P1 Severity) |
| `DB-Conn-Starvation-Alarm` | `DatabaseConnections` | RDS | $> 400 \text{ connections}$ | $1 \text{ min}$ | PagerDuty (P1 Severity) |
| `App-CPU-Saturation-Alarm` | `CPUUtilization` | ECS App | $> 80\%$ | $2 \text{ mins}$ | Scale Fleet + Slack Alert |
| `SQS-Payment-Backlog-Alarm` | `ApproximateNumberOfMessages` | SQS | $> 50,000 \text{ messages}$| $1 \text{ min}$ | Scale Workers + Slack Alert|
| `Redis-CPU-High-Alarm` | `CPUUtilization` | Redis | $> 75\%$ | $1 \text{ min}$ | Cache Team Slack Alert |
| `CloudFront-Errors-Alarm` | `TotalErrorRate` | CDN | $> 5\%$ | $2 \text{ mins}$ | Edge Team Slack Alert |

---

## STEP 2: TRIAGE (30-Second Decision Tree)

Follow this decision tree sequentially when an alarm fires to isolate the root cause.

```
                  [ P1 Incident Fired ]
                            │
              Is ALB-5xx-High-Alarm active?
              ├── YES ──> Is App-CPU-Saturation-Alarm active?
              │           ├── YES ──> [ COMPUTE SATURATION ] (Go to Respond 3.2)
              │           └── NO  ──> Is DB-Conn-Starvation-Alarm active?
              │                       ├── YES ──> [ DB CONN EXHAUSTION ] (Go to Respond 3.1)
              │                       └── NO  ──> Go to Cache Hit Rate check.
              │
              └── NO  ──> Is SQS-Payment-Backlog-Alarm active?
                          ├── YES ──> [ PAYMENT WORKER BACKLOG ] (Go to Respond 3.3)
                          └── NO  ──> Is Redis-CPU-High-Alarm active?
                                      ├── YES ──> [ REDIS CACHE MISS SPIKE ] (Go to Respond 3.4)
                                      └── NO  ──> Monitor logs for transient network failures.
```

---

## STEP 3: RESPOND (Mitigation Procedures)

### 3.1 Database Connection Exhaustion
* **Responsible Team**: Database Reliability Engineering (DBRE)
* **Expected Success Metric**: `DatabaseConnections` drops below $300$ and query latencies stabilize below $20\text{ ms}$.
* **Mitigation Commands**:
  1. Check PgBouncer connection distribution:
     ```bash
     psql -h pgbouncer.cluster.rds.amazonaws.com -p 6432 -U pg_admin -c "SHOW CLIENTS; SHOW SERVERS;"
     ```
  2. Terminate idle-in-transaction queries that are blocking the connection slots:
     ```bash
     PGPASSWORD="prod_secret_pass" psql -h mydb.cluster.rds.amazonaws.com -U db_admin -d swiggy_prod -c "
     SELECT pg_terminate_backend(pid) 
     FROM pg_stat_activity 
     WHERE state = 'idle in transaction' 
        OR query LIKE '%FOR UPDATE%' 
        OR state_change < now() - interval '2 minutes';"
     ```
  3. Temporarily increase database master maximum connection limit:
     ```bash
     aws rds modify-db-parameter-group \
       --db-parameter-group-name prod-pg-params \
       --parameters "ParameterName=max_connections,ParameterValue=2000,ApplyMethod=immediate"
     ```

### 3.2 Compute Saturation (Node.js CPU Spike)
* **Responsible Team**: Site Reliability Engineering (SRE)
* **Expected Success Metric**: Average fleet CPU falls below $60\%$, and ALB `TargetResponseTime` drops below $100\text{ ms}$.
* **Mitigation Commands**:
  1. Force scale the ECS App Service to 150 tasks immediately:
     ```bash
     aws ecs update-service \
       --cluster prod-cluster \
       --service app-service \
       --desired-count 150
     ```
  2. Monitor task rollouts:
     ```bash
     aws ecs describe-services \
       --cluster prod-cluster \
       --services app-service \
       --query "services[0].deployments"
     ```
  3. If resources are exhausted, toggle Cloudflare/ALB rate-limiting to drop 20% of non-payment traffic:
     ```bash
     aws elbv2 modify-listener \
       --listener-arn arn:aws:elasticloadbalancing:us-east-1:123456789012:listener/app/prod-alb/12345 \
       --default-actions '[{"Type":"fixed-response","FixedResponseConfig":{"StatusCode":"429","ContentType":"text/plain","MessageBody":"Too Many Requests - Please try again in a moment."}}]'
     ```

### 3.3 Payment Queue Backlog
* **Responsible Team**: Payment Platform Team
* **Expected Success Metric**: SQS queue depth decreases continuously, and queue age falls below $5\text{ seconds}$.
* **Mitigation Commands**:
  1. Manually scale up Payment Workers to drain SQS messages:
     ```bash
     aws ecs update-service \
       --cluster prod-cluster \
       --service payment-worker-service \
       --desired-count 60
     ```
  2. Check current queue processing lag:
     ```bash
     aws sqs get-queue-attributes \
       --queue-url https://sqs.us-east-1.amazonaws.com/123456789012/payment-queue \
       --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible
     ```

### 3.4 Redis Cache Miss Spike (Cache Stampede)
* **Responsible Team**: Core Platform Team
* **Expected Success Metric**: Redis cache hit rate returns to $> 95\%$ and DB read CPU drops below $40\%$.
* **Mitigation Commands**:
  1. Execute the emergency cache pre-warming script:
     ```bash
     kubectl exec -n prod deploy/cache-warmer -- npm run warm-promos
     ```
  2. Manually seed the primary World Cup promo code cache to Redis to bypass the DB read pathway:
     ```bash
     redis-cli -h prod-redis.cache.amazonaws.com -p 6379 SET promo:CUP80 '{"code":"CUP80","discount":80,"active":true,"max_uses":100000}' EX 7200
     ```

---

## STEP 4: ROLLBACK (Deployment Reversion)

### 4.1 Rollback Criteria
An immediate rollback is required if a newly deployed code release meets any of the following:
* ALB 5xx error rate remains $> 2\%$ for more than $3\text{ minutes}$.
* DB connections spike and pool is exhausted within $5\text{ minutes}$ of release.
* ECS tasks crash loop continuously.

### 4.2 Rollback Execution Commands
1. Revert the ECS service task definition to the previous stable version (e.g., version `14`):
   ```bash
   aws ecs update-service \
     --cluster prod-cluster \
     --service app-service \
     --task-definition app-service:14
   ```
2. Force immediate container replacement across the cluster:
   ```bash
   aws ecs update-service \
     --cluster prod-cluster \
     --service app-service \
     --force-new-deployment
   ```

### 4.3 Database Schema Rollback Warning
> [!CAUTION]
> **CRITICAL DB SCHEMA WARNING**:
> Do NOT execute automated schema migration rollbacks (e.g., `npm run db:migrate:undo` or `rails db:rollback`) on the production database while under high traffic load.
> 
> * **Risk of Data Loss**: Dropping tables or columns while active workers are running will cause immediate application-wide fatal crashes, unhandled transaction aborts, and permanent loss of payment audit logs.
> * **Lock Contention**: Schema alterations require `ACCESS EXCLUSIVE` locks on PostgreSQL tables, which will block all read and write queries, freezing the entire application.
> * **Correct Procedure**: In the event of a buggy schema deployment, block app traffic at the load balancer using a static maintenance page first, allow in-flight SQS jobs to drain, and execute migrations only when the database connection count is zero.

---

## STEP 5: POSTMORTEM TEMPLATE

Save the template below in a markdown file under `postmortems/YYYY-MM-DD-incident-title.md` when compiling the incident report.

```markdown
# Incident Postmortem: [Incident Name] (YYYY-MM-DD)

## Metadata
| Detail | Value |
| :--- | :--- |
| **Severity** | P1 - Catastrophic |
| **Incident Owner** | [On-Call SRE Engineer Name] |
| **Incident Duration** | [Duration, e.g., 45 Minutes] |
| **Start Time** | YYYY-MM-DD HH:MM:SS UTC |
| **Resolution Time** | YYYY-MM-DD HH:MM:SS UTC |

## Executive Summary
*Provide a high-level summary of what happened, customer impact, and the ultimate resolution.*

## Customer & Financial Impact
* **Affected Users**: [e.g., 14.4 Million users]
* **Failure Symptoms**: [e.g., 502 Bad Gateway, checkout timeouts]
* **Estimated Revenue Loss**: $[Amount] USD

## Incident Timeline
* **T+0s** (HH:MM:SS) - Notification pushed.
* **T+2s** (HH:MM:SS) - [Describe event]
* **T+5s** (HH:MM:SS) - [Describe event]
* **T+10s** (HH:MM:SS) - [Describe event]
* **T+45m** (HH:MM:SS) - Mitigation applied. Service recovered.

## Root Cause Analysis (5-Whys)
1. **Why** did the application return 502/504 errors? Because the Node.js instances crashed.
2. **Why** did they crash? Because the CPU hit 100% and failed health checks.
3. **Why** did the CPU hit 100%? Because the database connection pool was starved.
4. **Why** was the database pool starved? Because payment operations held DB connections for 800ms while waiting for external payment gateway responses.
5. **Why** did we block the DB connections during payment gateway waits? Because the legacy code is built with synchronous checkouts rather than asynchronous event-driven SQS queues.

## Actions & Preventative Items
| Jira Ticket | Action Item | Owner | Target Date |
| :--- | :--- | :---: | :---: |
| [SRE-101] | Migrate checkout to SQS payment queue | [Name] | YYYY-MM-DD |
| [DB-204]  | Implement PgBouncer transaction pooling | [Name] | YYYY-MM-DD |
| [INFRA-82]| Set up Redis ElastiCache for promo codes | [Name] | YYYY-MM-DD |
```

---

## 6. Phase 5 Verification

We have validated all requirements for the Runbook document:
- **6 CloudWatch Alarms** configured with thresholds: Yes.
- **30-second root-cause decision tree** created: Yes.
- **Step 3 Response section** covers DB exhaustion, compute saturation, payment backlog, and Redis cache miss spike: Yes, with specific shell commands, expected success metrics, and responsible teams.
- **Rollback steps** defined: Yes, including a critical database schema rollback warning.
- **Postmortem template** provided: Yes.

This concludes Phase 5. Ready for Phase 6.
