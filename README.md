# GigShield AI🚀
### Predictive Parametric Income Protection for Gig Delivery Workers

---

## Problem Statement

India’s gig delivery workers depend on **daily working hours to earn income**. When external disruptions occur, they lose income immediately.

### Common disruptions include:
- Heavy rainfall  
- Urban flooding  
- Extreme heat  
- Severe air pollution  
- Road blockages  
- Platform outages  

These disruptions can **stop deliveries for several hours**, causing direct income loss.

---

## Real Example

A Zepto delivery partner in Chennai earns around **₹700–₹900 per day**.

During heavy rainfall:

- Deliveries stop for **3–5 hours**
- The worker loses **₹400–₹700 income**

If this happens multiple times per month, workers may lose **20–30% of their income**.

Currently, **no insurance system protects gig workers from short-term income loss** caused by such disruptions.

---

## Our Solution — GigShield AI

GigShield AI is an **AI-powered parametric insurance platform** that automatically compensates gig workers when disruption events occur.

Instead of manual claims, the system uses **data-driven triggers**.

**Core Idea**

```
Disruption detected → Automatic claim → Instant payout
```

Workers subscribe to a **weekly micro-insurance plan** that protects their income when disruption thresholds are reached.

---

## Target Persona

We focus on **Quick Commerce Delivery Workers**.

Platforms:
- Zepto  
- Blinkit  
- Swiggy Instamart  

Why this segment?

- Operates in **dense urban areas**
- Extremely **sensitive to weather disruptions**
- Income depends on **continuous order flow**

Example worker profile:

| Attribute | Value |
|----------|------|
| Platform | Zepto |
| City | Chennai |
| Daily Earnings | ₹700–₹900 |
| Major Risk | Rain & flooding |

---

## Core Innovations

GigShield AI goes beyond basic parametric insurance.

### 1️⃣ Predictive Disruption Intelligence

AI analyzes weather forecasts and historical data to **predict disruption risk before it happens**.

Example:

```
Rain predicted in 2 hours → worker receives risk alert
```

---

### 2️⃣ Hyperlocal Risk Map

The system generates a **zone-level disruption risk map** using historical datasets.

Workers can see:

- Flood-prone areas  
- Pollution hotspots  
- Traffic congestion zones  

This helps workers choose safer delivery zones.

---

### 3️⃣ Dynamic Coverage

Coverage adjusts based on risk levels.

| Risk Level | Coverage |
|-----------|----------|
| Low Risk | ₹500 |
| Moderate Risk | ₹800 |
| High Risk | ₹1200 |

Workers get **better protection during high-risk conditions**.

---

## Parametric Triggers

The system monitors disruption conditions using external APIs.

| Trigger | Condition | Impact |
|-------|----------|--------|
| Heavy Rain | Rainfall > threshold | Deliveries paused |
| Extreme Heat | Temperature > 45°C | Unsafe outdoor work |
| Air Pollution | AQI > 350 | Reduced delivery activity |
| Flood Detection | Waterlogging in delivery zone | Roads blocked |
| Traffic Disruption | Major road closures | Delivery routes unavailable |

When these thresholds are reached, **claims trigger automatically**.

---

## Weekly Pricing Model

GigShield AI uses **weekly micro-insurance**, matching gig worker income cycles.

Example plan:

| Component | Value |
|----------|-------|
| Weekly Premium | ₹25 |
| Max Weekly Coverage | ₹1200 |
| Trigger Condition | External disruptions |

Premium depends on:

- City risk level  
- Disruption frequency  
- Environmental conditions  

---

## System Workflow

1. Worker registers on the platform  
2. AI calculates **risk score** based on location  
3. Worker subscribes to **weekly insurance plan**  
4. System continuously monitors disruption APIs  
5. If trigger threshold reached → **claim activated**  
6. Fraud checks run automatically  
7. Worker receives **instant payout**

---

## AI Integration

AI powers three main components.

### Risk Scoring
Predicts disruption probability using:
- Weather history  
- Flood zones  
- Pollution data  
- Traffic patterns  

### Dynamic Premium
Premium adjusts based on **risk score**.

### Fraud Detection
Prevents system abuse by detecting:
- GPS spoofing  
- Duplicate claims  
- Inactive worker claims  
- Anomaly patterns  

---

## 🛠️Technology Stack

| Layer | Technology |
|------|-------------|
| Frontend | React / Next.js |
| Backend | Node.js / FastAPI |
| Database | PostgreSQL |
| AI Models | Random Forest,Regression Model,Anomaly Detection |
| APIs | Weather API, Traffic API |
| Payments | Razorpay Sandbox |

---

## System Architecture

```
                +----------------------+
                |   Worker Application |
                +----------+-----------+
                           |
                           v
                +----------------------+
                |      Backend API     |
                | Policy & Claim Logic |
                +----------+-----------+
                           |
           +---------------+----------------+
           |                                |
           v                                v
+--------------------+            +--------------------+
|   AI Risk Engine   |            | Fraud Detection AI |
| Risk Score Model   |            | Anomaly Detection  |
+---------+----------+            +---------+----------+
          |                                 |
          +-------------+-------------------+
                        |
                        v
             +----------------------+
             | Disruption Detection |
             | Weather / Traffic   |
             +----------+-----------+
                        |
                        v
             +----------------------+
             |   Parametric Trigger |
             | Claim Automation     |
             +----------+-----------+
                        |
                        v
             +----------------------+
             |  Payment Simulation  |
             |   Instant Payout     |
             +----------------------+
```

---

## Why GigShield AI Matters?

GigShield AI creates a **financial safety net for gig workers** by:

- Protecting income during disruptions  
- Reducing financial instability  
- Enabling automated insurance payouts  
- Providing data-driven risk insights
