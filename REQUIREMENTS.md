# SwiftEats World Cup Scale Simulation: Phase 1 Requirements

This document establishes the traffic model, database capacity limits, architectural requirements, and task breakdown for the SwiftEats World Cup scale event. During a high-profile World Cup match, a push notification campaign triggers massive concurrent traffic that threatens to collapse our current unscaled infrastructure.

---

## 1. Deliverables Checklist

The following table tracks the required deliverables for the SwiftEats World Cup Scale Simulation project across all phases.

| Phase | Deliverable File Path | Status | Focus Area / Description |
| :--- | :--- | :---: | :--- |
| **Phase 1** | `REQUIREMENTS.md` | 🔄 In Progress | Requirements checklist, capacity assumptions, peak RPS traffic calculations, and DB connection exhaustion calculations. |
| **Phase 2** | `docs/FAILURE-CASCADE.md` | ⏳ Pending | Math-backed failure simulation of PostgreSQL connection pool exhaustion, Node.js event saturation, payment amplification, promo code races, and static asset overload. |
| **Phase 3** | `docs/ARCHITECTURE.md` | ⏳ Pending | ASCII current vs. target architecture, mapping structural mitigations (CloudFront, ALB, Redis, PgBouncer, SQS, Replicas) to specific failure modes. |
| **Phase 4** | `docs/COST-ESTIMATE.md` | ⏳ Pending | Realistic AWS resource sizing, itemized baseline vs. peak monthly costs, and ROI analysis of preventing a 45-minute outage. |
| **Phase 5** | `docs/RUNBOOK.md` | ⏳ Pending | Junior-executable CloudWatch detection alarms, a 30-second triage decision tree, operational response commands, and rollback procedures. |
| **Phase 6** | `README.md` | ⏳ Pending | Executive summary, key findings, scenario recap, and high-level architectural overview. |

---

## 2. Complete Project Task Breakdown

To ensure zero outages and high SRE reliability, the project will follow this execution strategy:

```mermaid
graph TD
    P1[Phase 1: Requirements & Calculations] --> P2[Phase 2: Failure Cascade Simulation]
    P2 --> P3[Phase 3: Architectural Redesign]
    P3 --> P4[Phase 4: Cost Estimation & ROI]
    P4 --> P5[Phase 5: Operational Runbook]
    P5 --> P6[Phase 6: Executive README]
```

### Phase 1: Requirements Planning & Math Foundation (Current)
* [x] Define capacity and traffic assumptions.
* [x] Calculate peak Request Per Second (RPS) for the World Cup notification burst.
* [x] Formulate and calculate the database connection exhaustion threshold.
* [x] Establish the deliverables checklist.

### Phase 2: Failure Cascade Mapping (Next Phase)
* [ ] Define the traffic simulation math down to the component level.
* [ ] Analyze the capacity limit of each legacy tier (Load Balancer, Node.js App Server, PostgreSQL DB, Redis cache, Payment gateway).
* [ ] Write out the step-by-step failure propagation logic for PostgreSQL, Node.js event loops, payment APIs, Redis locks, and static assets.
* [ ] Build a timeline starting at $T+0\text{s}$ (notification push) to $T+2\text{h}$ (cleanup and recovery).

### Phase 3: Distributed Systems Architectural Redesign
* [ ] Map out the current, single-point-of-failure (SPOF) architecture in ASCII.
* [ ] Redesign the architecture using AWS components (ALB, CloudFront, ECS Node.js fleet, PgBouncer, PostgreSQL primary/replica setup, Redis caching layer, SQS payment queues, and background workers).
* [ ] Create a component justification table mapping every new component to a failure mode it mitigates.

### Phase 4: AWS Cost & ROI Modeling
* [ ] Size baseline infrastructure and estimate monthly running costs.
* [ ] Size peak event autoscaled infrastructure for the 2-hour World Cup match window.
* [ ] Perform financial modeling (cost calculations showing $Rate \times Quantity \times Hours = Total$).
* [ ] Compare the SRE upgrade costs against the financial impact of a 45-minute transaction outage.

### Phase 5: Production Runbook & Incident Response
* [ ] Formulate 6 critical CloudWatch alarms with precise thresholds.
* [ ] Create a 30-second triaging flow for on-call engineers.
* [ ] Provide exact shell commands (AWS CLI, kubectl, pg_terminate_backend) for mitigating database overload, payment backlogs, CPU spikes, and Redis cache stampedes.
* [ ] Outline schema-safe database and code rollback procedures.

### Phase 6: Executive README
* [ ] Summarize findings and system specifications.
* [ ] Consolidate a table of documents for easy navigation.
* [ ] Provide high-level diagrams of the final system behavior.

---

## 3. Capacity & Traffic Assumptions

The following constants and assumptions form the basis of all load and system sizing calculations:

| Constant / Metric | Value | Description |
| :--- | :--- | :--- |
| **Notifications Sent ($N$)** | $180,000,000$ | Total push notifications dispatched to user mobile devices at match end. |
| **Click-Through Rate ($CTR$)**| $8.0\%$ | The percentage of notified users who tap the notification and open the app. |
| **Active Users ($U_{active}$)**| $14,400,000$ | The volume of concurrent users arriving immediately on the platform. |
| **API Calls per User ($C$)** | $3.0$ | Number of downstream requests initiated by a single user session during the burst. |
| **Burst Window ($T$)** | $60\text{ seconds}$ | The time window in which all concurrent user requests hit the backend. |
| **Non-Payment Request Mix** | $70.0\%$ | General browsing, cart operations, menu searches, and status checks. |
| **Payment Request Mix** | $30.0\%$ | Checkout, payment processing, and transaction initialization requests. |
| **DB Query Latency ($t_{query}$)** | $20\text{ ms}$ ($0.020\text{ s}$) | Average execution time for non-payment queries on PostgreSQL. |
| **Payment Hold Latency ($t_{payment}$)**| $800\text{ ms}$ ($0.800\text{ s}$) | Time a DB connection is held open while waiting for third-party payment gateway callbacks. |

---

## 4. Traffic Calculations & Model

### 4.1 Total Active Users
The volume of users entering the app within the burst window is derived from the total notification volume and the expected click-through rate.

$$\text{Active Users } (U_{active}) = N \times CTR$$

Substituting the assumptions:

$$U_{active} = 180,000,000 \times 0.08$$

$$\mathbf{U_{active} = 14,400,000\text{ active users}}$$

### 4.2 Total Downstream API Requests
Every user session executing within the application triggers multiple API calls (e.g., fetching catalog, verifying discount, placing order).

$$\text{Total API Requests } (A) = U_{active} \times C$$

Substituting the assumptions:

$$A = 14,400,000 \text{ users} \times 3 \text{ API calls/user}$$

$$\mathbf{A = 43,200,000\text{ total API requests}}$$

### 4.3 Peak Requests Per Second (RPS)
Assuming an aggressive, uniform burst distribution where all active users arrive within a 60-second window:

$$\text{Peak RPS } (RPS_{peak}) = \frac{A}{T}$$

Substituting the calculations:

$$RPS_{peak} = \frac{43,200,000 \text{ requests}}{60 \text{ seconds}}$$

$$\mathbf{RPS_{peak} = 720,000\text{ Requests Per Second (RPS)}}$$

---

## 5. Database Capacity Model & Exhaustion Threshold

A critical constraint in the SwiftEats stack is the synchronous handling of database transactions. Because payment processing holds a database connection open while waiting for external gateway APIs to respond, the database connection pool is highly sensitive to payment request volume.

### 5.1 Request Mix Breakdown
At peak load ($RPS_{peak} = 720,000\text{ RPS}$):

* **Non-Payment RPS ($RPS_{non\_payment}$)**:
  $$RPS_{non\_payment} = RPS_{peak} \times 70\%$$
  $$RPS_{non\_payment} = 720,000 \times 0.70 = \mathbf{504,000\text{ RPS}}$$

* **Payment RPS ($RPS_{payment}$)**:
  $$RPS_{payment} = RPS_{peak} \times 30\%$$
  $$RPS_{payment} = 720,000 \times 0.30 = \mathbf{216,000\text{ RPS}}$$

### 5.2 Connection Exhaustion Math
Using Little's Law, the number of database connections held concurrently ($Connections\ Held$) is a function of the request rate and the average transaction holding time.

$$\text{Connections Held} = (RPS_{non\_payment} \times t_{query}) + (RPS_{payment} \times t_{payment})$$

Where:
* $t_{query} = 20\text{ ms} = 0.020\text{ seconds}$
* $t_{payment} = 800\text{ ms} = 0.800\text{ seconds}$

Substituting the calculated rates and durations:

$$\text{Connections Held} = (504,000 \text{ req/sec} \times 0.020 \text{ sec}) + (216,000 \text{ req/sec} \times 0.800 \text{ sec})$$

$$\text{Connections Held} = 10,080 \text{ connections} + 172,800 \text{ connections}$$

$$\mathbf{Connections\ Held = 182,880\text{ concurrent DB connections}}$$

> [!IMPORTANT]
> **Database Exhaustion Analysis**:
> Standard production PostgreSQL setups are typically optimized to support $500 \text{ to } 2,000$ concurrent connections. Attempting to support $\mathbf{182,880}$ active connections directly on PostgreSQL will instantly cause:
> 1. DB connection pool starvation.
> 2. Severe kernel context switching overhead due to lock contention.
> 3. Out-Of-Memory (OOM) termination of the database process.
> 
> This calculation demonstrates that the payment transaction hold time ($800\text{ms}$) is the primary driver of database connection starvation, accounting for **$94.5\%$** of all held connections ($172,800 / 182,880$). De-coupling payments from database connection life cycles is a top-priority architectural requirement.

---

## 6. Phase 1 Verification

We have extracted and calculated all values specified in the Phase 1 requirements:

- **180M notifications** processed: Yes.
- **8% CTR** processed: Yes.
- **14.4M active users** modeled: Yes.
- **3 API calls/user** modeled: Yes.
- **60-second burst window** modeled: Yes.
- **Peak RPS** calculated: Yes ($\mathbf{720,000\text{ RPS}}$).
- **Database connections held** calculated: Yes ($\mathbf{182,880\text{ connections}}$).
- **Request Mix** (70% non-payment, 30% payment): Yes.
- **Query / Transaction hold times** (20ms query, 800ms payment hold): Yes.
- **Formulas shown**: Yes, detailed step-by-step and formatted in LaTeX.

This concludes Phase 1. Ready for Phase 2.
