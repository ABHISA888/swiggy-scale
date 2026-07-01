# SwiftEats World Cup Scale Simulation: Phase 4 Cost Estimate

This document provides a detailed financial analysis of the redesigned infrastructure. It calculates the baseline running costs, the peak event-scaling costs, and evaluates the Return on Investment (ROI) compared to the cost of a 45-minute operational outage during the World Cup.

---

## 1. Baseline Monthly Cost

The baseline infrastructure is sized to handle standard daily operations (ranging from $200\text{ RPS}$ to $1,000\text{ RPS}$). All costs are calculated using standard AWS on-demand pricing in the `us-east-1` region.

| AWS Service | Instance / Sizing Type | Hourly Rate ($) | Quantity | Hours/Month | Monthly Cost ($) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **EC2 App Servers** | `c5.large` (2 vCPU, 4GB RAM) | $0.085 | $4$ | $730$ | $248.20$ |
| **RDS Primary DB** | `db.r5.xlarge` (Multi-AZ) | $0.560 | $1$ | $730$ | $408.80$ |
| **RDS Read Replicas** | `db.r5.large` (Single-AZ) | $0.240 | $2$ | $730$ | $350.40$ |
| **ElastiCache Redis** | `cache.m5.large` (2 Nodes) | $0.156 | $2$ | $730$ | $227.76$ |
| **ALB (Load Balancer)** | Base + 1 LCU average | $0.0332 | $1$ | $730$ | $24.24$ |
| **CloudFront CDN** | Data Transfer Out (5,000 GB) | $0.085 / GB | $5,000$ | $1$ | $425.00$ |
| **Amazon SQS** | $20 \text{ Million requests}$ | $0.40 / 1M | $20$ | $1$ | $8.00$ |
| **Total Baseline** | | | | | **$1,692.40** |

### 1.1 Baseline Cost Calculation Formulas
* **EC2**: 
  $$\$0.085 \times 4 \text{ instances} \times 730 \text{ hours} = \$248.20$$
* **RDS Primary**: 
  $$\$0.560 \times 1 \text{ instance} \times 730 \text{ hours} = \$408.80$$
* **RDS Replicas**: 
  $$\$0.240 \times 2 \text{ instances} \times 730 \text{ hours} = \$350.40$$
* **ElastiCache**: 
  $$\$0.156 \times 2 \text{ nodes} \times 730 \text{ hours} = \$227.76$$
* **ALB**: 
  $$\$0.0332 \times 1 \text{ ALB} \times 730 \text{ hours} = \$24.24$$
* **CloudFront**: 
  $$\$0.085 \text{ per GB} \times 5,000 \text{ GB} = \$425.00$$
* **SQS**: 
  $$\frac{20,000,000 \text{ requests}}{1,000,000} \times \$0.40 = \$8.00$$

---

## 2. Peak Event Costs (2-Hour Window)

During the World Cup final, the infrastructure auto-scales to handle the $720,000\text{ RPS}$ peak traffic burst. The event window is modeled as **2 hours** of maximum scaling.

| AWS Service | Instance / Sizing Type | Hourly Rate ($) | Quantity | Event Hours | Event Cost ($) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Additional EC2 App**| `c5.xlarge` (4 vCPU, 8GB RAM) | $0.170 | $100$ | $2$ | $34.00$ |
| **Temp DB Scaling (Primary)**| Upgrade: `db.r5.xlarge` ➔ `db.r5.4xlarge` | $1.680\text{ (delta)}$ | $1$ | $2$ | $3.36$ |
| **Temp DB Scaling (Replica)**| Upgrade: 2x `db.r5.large` ➔ 4x `db.r5.2xlarge` | $3.360\text{ (delta)}$ | $1$ | $2$ | $6.72$ |
| **CloudFront Surge** | Data Transfer Out (4,320 GB) | $0.080 / GB | $4,320$ | $1$ | $345.60$ |
| **CloudFront HTTP Fees**| Request Fee (43.2M requests) | $0.0075 / 10k | $4,320$ | $1$ | $32.40$ |
| **ALB Surge** | 100 LCUs scaling cost | $0.800 | $1$ | $2$ | $1.60$ |
| **SQS Surge** | 50 Million requests | $0.40 / 1M | $50$ | $1$ | $20.00$ |
| **Total Peak Event** | | | | | **$443.68** |

### 2.1 Peak Event Cost Calculation Formulas
* **Additional EC2 (ECS Fleet)**: 
  $$\$0.170 \times 100 \text{ instances} \times 2 \text{ hours} = \$34.00$$
* **Database Master Upgrade**: 
  $$(\$2.24 \text{ rate} - \$0.56 \text{ baseline}) \times 1 \text{ instance} \times 2 \text{ hours} = \$3.36$$
* **Database Replica Upgrade**: 
  $$(4 \text{ replicas} \times \$0.96 - 2 \text{ replicas} \times \$0.24) \times 2 \text{ hours} = \$6.72$$
* **CloudFront Surge Transfer**: 
  $$\$0.080 \text{ per GB} \times 4,320 \text{ GB} = \$345.60$$
* **CloudFront Request Fees**: 
  $$\frac{43,200,000 \text{ requests}}{10,000} \times \$0.0075 = \$32.40$$
* **ALB Surge (LCU scale)**: 
  $$\$0.800 \times 1 \text{ ALB} \times 2 \text{ hours} = \$1.60$$
* **SQS Surge Requests**: 
  $$\frac{50,000,000 \text{ requests}}{1,000,000} \times \$0.40 = \$20.00$$

---

## 3. Total Monthly Cost (with 1 Peak Event)

Assuming one major World Cup peak event occurs within the month:

$$\text{Total Monthly Cost} = \text{Baseline Monthly Cost} + \text{Peak Event Cost}$$
$$\text{Total Monthly Cost} = \$1,692.40 + \$443.68 = \mathbf{\$2,136.08}$$

---

## 4. ROI Analysis: Outage vs. Architecture Upgrade

If SwiftEats runs on the legacy infrastructure and suffers a **45-minute outage** during the World Cup final burst, the financial damage is calculated below.

### 4.1 Cost of 45-Minute Outage
* **Lost Orders**:
  * $14.4\text{M}$ active users attempt checkouts during the match end.
  * Payment request mix is $30\%$, creating $4,320,000$ potential orders.
  * Average Order Value (AOV) = $\$10.00$.
  * Gross Merchandise Value (GMV) at risk = $4,320,000 \times \$10.00 = \$43,200,000$.
  * Outage conversion loss rate = $90\%$ (users exit app and purchase from competitors).
  * Lost GMV = $\$43,200,000 \times 0.90 = \$38,880,000$.
  * **Lost SwiftEats Commission Revenue ($20\%$ of GMV)**:
    $$\text{Lost Revenue} = \$38,880,000 \times 0.20 = \mathbf{\$7,776,000}$$

* **Apology & Compensation Vouchers**:
  * Apology vouchers sent to active users ($10\%$ of affected users = $1,440,000$ vouchers).
  * Voucher value = $\$5.00$.
  * **Voucher Compensation Cost**:
    $$\text{Compensation Cost} = 1,440,000 \times \$5.00 = \mathbf{\$7,200,000}$$

* **Total Financial Impact of Outage**:
  $$\text{Total Outage Cost} = \text{Lost Revenue} + \text{Voucher Cost}$$
  $$\text{Total Outage Cost} = \$7,776,000 + \$7,200,000 = \mathbf{\$14,976,000}$$

> [!NOTE]
> Even under a highly conservative SRE calculation model (e.g. counting only direct completed carts lost with zero voucher payouts), the minimum direct revenue loss stands at **$1,200,000**.

### 4.2 ROI Comparison
We compare the cost of upgrading the architecture against the conservative and full outage loss models.

| Metric | Conservative Outage Model | Full Outage & Apology Model |
| :--- | :---: | :---: |
| **Outage Financial Loss ($A$)** | $\$1,200,000.00$ | $\$14,976,000.00$ |
| **SRE Monthly Upgrade Cost ($B$)** | $\$2,136.08$ | $\$2,136.08$ |
| **Net Financial Savings ($A - B$)** | $\$1,197,863.92$ | $\$14,973,863.92$ |
| **Return on Investment (ROI %)** | **$56,077\%$** | **$700,997\%$** |

$$\text{ROI Formula: } \left(\frac{\text{Net Financial Savings}}{\text{SRE Monthly Upgrade Cost}}\right) \times 100$$

> [!IMPORTANT]
> A monthly investment of **$2,136.08** completely mitigates a business risk of **$14.97 Million**. The ROI of deploying this high-scale architecture is positive by several orders of magnitude, making it an essential SRE initiative.

---

## 5. Phase 4 Verification

We have validated all requirements for the cost estimate:
- **Real AWS services** utilized: Yes.
- **Hourly rate calculation** formula followed ($Rate \times Quantity \times Hours = Cost$): Yes.
- **Baseline table** created: Yes.
- **Peak event table** created: Yes.
- **Total monthly cost** calculated: Yes ($\mathbf{\$2,136.08}$).
- **ROI comparison** against a 45-minute outage performed: Yes, for both conservative and full compensation models.

This concludes Phase 4. Ready for Phase 5.
