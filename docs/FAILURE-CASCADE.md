# SwiftEats World Cup Scale Simulation: Phase 2 Failure Cascade

This document analyzes how our legacy infrastructure behaves under the peak World Cup notification burst. It identifies the capacity limit of each component, details the math behind the failures, maps the propagation of the collapse, and provides a chronological timeline of the incident.

---

## 1. Traffic Simulation Math

At peak load ($RPS_{peak} = 720,000\text{ RPS}$), the requests are divided into non-payment ($70\%$) and payment ($30\%$) workloads. We analyze the queue backlog and connection holding math below.

### 1.1 DB Connection Exhaustion Threshold
The relationship between incoming Requests Per Second ($RPS$) and the number of active database connections held ($C_{held}$) is modeled using Little's Law:

$$C_{held} = (non\_payment\_rps \times t_{query}) + (payment\_rps \times t_{payment})$$

Where:
* $non\_payment\_rps = 0.70 \times RPS$
* $payment\_rps = 0.30 \times RPS$
* $t_{query} = 20\text{ ms} = 0.02\text{ seconds}$
* $t_{payment} = 800\text{ ms} = 0.8\text{ seconds}$

Substituting these variables:

$$C_{held} = (0.70 \times RPS \times 0.02) + (0.30 \times RPS \times 0.8)$$
$$C_{held} = 0.014 \times RPS + 0.24 \times RPS$$
$$C_{held} = 0.254 \times RPS$$

The legacy database has a hard connection limit of **500 connections** ($C_{max} = 500$). To find the exact trigger RPS ($RPS_{trigger\_db}$) that exhausts the pool:

$$500 = 0.254 \times RPS_{trigger\_db}$$
$$RPS_{trigger\_db} = \frac{500}{0.254} \approx \mathbf{1,968.5\text{ RPS}}$$

Thus, the database pool exhausts at just **1,969 RPS** under a normal mixed workload.

### 1.2 Payment Response Time Amplification
If the third-party payment gateway is overloaded (limit: 500 TPS) and response time degrades from $800\text{ ms}$ to $15\text{ seconds}$ ($t_{payment} = 15.0\text{ s}$):

$$C_{held} = (0.70 \times RPS \times 0.02) + (0.30 \times RPS \times 15.0)$$
$$C_{held} = 0.014 \times RPS + 4.5 \times RPS$$
$$C_{held} = 4.514 \times RPS$$

To find the new database connection pool exhaustion limit:

$$500 = 4.514 \times RPS_{trigger\_amplified}$$
$$RPS_{trigger\_amplified} = \frac{500}{4.514} \approx \mathbf{110.7\text{ RPS}}$$

With slow payments, the database connection pool exhausts at just **111 RPS**.

---

## 2. Legacy Component Capacity Numbers

The table below contrasts the legacy infrastructure capacity against the actual peak World Cup traffic demands.

| Infrastructure Component | Metric | Legacy Capacity | Peak Event Demand | Factor Exceeded |
| :--- | :--- | :---: | :---: | :---: |
| **Static Asset Server (Nginx)** | Throughput (RPS) | $15,000$ | $720,000$ | **48x** |
| **Load Balancer (Single VM)** | Concurrent Conns | $50,000$ | $14,400,000$ | **288x** |
| **Node.js App Server Fleet (10 VMs)** | Request Rate (RPS) | $20,000$ | $720,000$ | **36x** |
| **PostgreSQL Database** | Active Connections | $500$ | $182,880$ | **365x** |
| **Redis Cache (Promo Codes)** | Lock Timeout / QPS | $10,000$ | $720,000$ | **72x** |
| **Third-Party Payment Gateway** | Transaction Rate (TPS) | $500$ | $216,000$ | **432x** |

---

## 3. Failure Cascade Propagation

When the notification goes out, the system fails in a series of predictable steps as shown in the diagram below:

```
+------------------------------+
| T+0s: Notification Dispatched|
+------------------------------+
               |
               v
+------------------------------+
| T+2s: Static Asset Overload  | ----> Broken UI/Static Assets Hang
+------------------------------+
               |
               v
+------------------------------+
| T+5s: Promo Code Row Locks   | ----> Database Row Contention
+------------------------------+
               |
               v
+------------------------------+
| T+10s: DB Conn Exhaustion    | ----> Pool Exhausted at 1,969 RPS
+------------------------------+
               |
               v
+------------------------------+
| T+15s: Payment Gateway Delay | ----> Hold time increases to 15s
+------------------------------+
               |
               v
+------------------------------+
| T+30s: Event Loop Saturation | ----> Health Checks Fail, 502/504
+------------------------------+
```

---

## 4. Failure Modes Detail

### 4.1 Static Asset Saturation
* **Severity**: High
* **Trigger RPS**: $15,000\text{ RPS}$
* **User Impact**: Images, styling sheets, and JavaScript files fail to load. Users see a raw, unstyled HTML page or a blank screen.
* **Mechanism**: The single Nginx static server runs out of file descriptors and network bandwidth.
* **Next Cascading Failure**: Clients repeatedly reload their browsers, causing a **retry storm** that amplifies traffic to the Load Balancer.

### 4.2 Promo Code Race Condition
* **Severity**: Critical (Financial & DB Lockup)
* **Trigger RPS**: $5,000\text{ RPS}$
* **User Impact**: Transactions fail with 500 errors. Some users get duplicate discounts; others are blocked from applying valid codes.
* **Mechanism**: Legacy code checks and updates promo code availability using:
  `SELECT usage_count FROM promos WHERE code = 'CUP80' FOR UPDATE;`
  This causes severe lock contention on a single row in the database, blocking all checkout queries.
* **Next Cascading Failure**: The waiting database queries hold connections open, accelerating PostgreSQL connection pool starvation.

### 4.3 PostgreSQL Connection Exhaustion
* **Severity**: Catastrophic
* **Trigger RPS**: $1,969\text{ RPS}$
* **User Impact**: All database operations fail. Users get "Internal Server Error" messages. New logins, cart additions, and order checking are completely blocked.
* **Mechanism**: Every incoming request attempts to acquire a raw TCP connection to PostgreSQL. Once the limit of 500 is reached, PostgreSQL rejects further connections:
  `FATAL: remaining connection slots are reserved for non-replication superuser connections`
* **Next Cascading Failure**: Node.js backpressure builds. Unhandled promise rejections accumulate in memory.

### 4.4 Synchronous Payment Amplification
* **Severity**: Catastrophic
* **Trigger RPS**: $500\text{ TPS}$ (Third-party gateway rate limit)
* **User Impact**: Checkout hangs on a spinner for up to 15 seconds, eventually failing. Users repeatedly click "Pay," triggering duplicate credit card transactions.
* **Mechanism**: The backend blocks the database transaction during:
  `const gatewayResponse = await paymentGateway.charge(payload);`
  The external gateway rate-limits SwiftEats, queuing requests and stretching execution times to 15 seconds.
* **Next Cascading Failure**: The connection hold time increases by 18.75x (from $800\text{ms}$ to $15,000\text{ms}$). The DB connection exhaustion threshold drops to just **111 RPS**, locking out all other traffic.

### 4.5 Node.js Event Loop Saturation
* **Severity**: Catastrophic
* **Trigger RPS**: $20,000\text{ RPS}$ (normal) / $2,000\text{ RPS}$ (under database block)
* **User Impact**: Complete site blackout. Users receive `502 Bad Gateway` or `504 Gateway Timeout`.
* **Mechanism**: As database queries block, the Node.js event queue swells. Memory consumption spikes due to open HTTP socket objects, triggering garbage collection cycles that block the single-threaded CPU.
* **Next Cascading Failure**: Application instances stop responding to load balancer health checks (`/health`). The load balancer marks all instances as unhealthy and removes them, leaving zero servers to handle traffic.

---

## 5. Incident Timeline ($T+0\text{s}$ to $T+2\text{h}$)

| Time | Event | System State | SRE / User Impact |
| :--- | :--- | :--- | :--- |
| **$T+0\text{s}$** | Match Ends | Notifications sent to 180M users. | System is quiet ($200\text{ RPS}$). |
| **$T+2\text{s}$** | Traffic Wave 1 | $14.4\text{M}$ users click; traffic reaches $100,000\text{ RPS}$. | Nginx static asset server crashes. App UI appears unstyled. |
| **$T+5\text{s}$** | Promo Wave | Promo code requests hit $50,000\text{ RPS}$. | Database row locks on `promos` row create a query queue. |
| **$T+10\text{s}$**| DB Exhaustion | Total mixed RPS reaches $150,000\text{ RPS}$. | PostgreSQL exhausts its 500 connections. 99% of requests fail with DB connection errors. |
| **$T+15\text{s}$**| Payment Backlog | Checkout requests hit payment gateway at $45,000\text{ RPS}$. | Payment gateway rate-limits SwiftEats. Response times spike to 15s. |
| **$T+30\text{s}$**| Complete Collapse| Node.js servers process massive backlogs. | Node.js CPU utilization hits 100% (garbage collection loop). Health checks fail. ALB returns `502 Bad Gateway`. |
| **$T+5\text{m}$** | Auto-Scaling Fail | ALB marks all 10 Node.js servers unhealthy. | 100% of users are offline. SRE gets PagerDuty alert: *Service Critical - 100% Error Rate*. |
| **$T+15\text{m}$**| Manual Failover | SRE attempts manual restart of application servers. | Restarter script hangs as new servers instantly saturate upon startup due to incoming traffic backlog. |
| **$T+45\text{m}$**| DB Lock Cleanup | SRE blocks traffic at the root domain and restarts PostgreSQL. | DB locks are released. Financial team reports major data anomalies (duplicate charges, missing orders). |
| **$T+1\text{h}$** | Rate Limiting | SRE deploys emergency Cloudflare page to rate-limit 90% of traffic. | 10% of users can access the app. Recovery is slow. |
| **$T+2\text{h}$** | Post-Incident | Traffic drops to baseline ($500\text{ RPS}$). DB connection pool returns to normal. | Post-mortem initialized. Total estimated revenue loss: **$1,200,000**. |

---

## 6. Phase 2 Verification

We have validated all requirements for the failure cascade:
- **Five required failures** simulated: Yes (PostgreSQL connection exhaustion, Node.js event loop saturation, Synchronous payment amplification, Promo code race condition, Static asset saturation).
- **Triggers, Severities, Impacts, and Cascades** defined: Yes, fully specified.
- **Formulas and math** incorporated: Yes (derived Database trigger of 1,969 RPS and payment delay degradation threshold of 111 RPS).
- **Incident Timeline** created ($T+0\text{s}$ to $T+2\text{h}$): Yes, formatted in a markdown table.

This concludes Phase 2. Ready for Phase 3.
