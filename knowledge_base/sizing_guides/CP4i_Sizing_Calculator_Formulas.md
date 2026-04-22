# CP4i Sales Configurator - Sizing Calculation Formulas

## Document Purpose
This document contains the formulas and calculation methodology used in the IBM Cloud Pak for Integration (CP4i) sales configurator for sizing calculations. It serves as a reference for RAG systems and technical teams.

---

## Table of Contents
1. [Compute Utilization Calculation](#1-compute-utilization-calculation)
2. [Service Entitlement Calculation](#2-service-entitlement-calculation)
3. [Total Entitlement Summation](#3-total-entitlement-summation)
4. [Largest Ratio Determination](#4-largest-ratio-determination)
5. [Entitlement Capping Logic](#5-entitlement-capping-logic)
6. [Memory Calculation](#memory-calculation)
7. [Storage Calculation](#storage-calculation)

---

## 1. Compute Utilization Calculation

### Formula
```
Compute Utilization (vCPUs) = Number of Worker Nodes × vCPUs per Worker Node
```

### Example - Main Resource Pool
```
Compute utilization = 80 vCPUs
• 5 worker nodes × 16 vCPUs per worker node = 80 vCPUs
```

### Example - EA Resource Pool
```
Compute utilization = 48 vCPUs
• 3 worker nodes × 16 vCPUs per worker node = 48 vCPUs
```

---

## 2. Service Entitlement Calculation

### Formula
For each service, apply ceiling function to the service requirement:
```
Service VPCs = ceil(Service Requirement Value)
```

Then sum all services by environment type (Production/Non-Production).

### Example - Main Resource Pool (Production)
```
Production subtotal = 30 VPCs

Breakdown:
• ceil(4) = 4 VPCs of High Speed Data Transfer
• ceil(0) = 0 VPCs of CPI Cloud Pak Foundational Services
• ceil(0.25) = 1 VPC of MQ
• ceil(0) = 0 VPCs of CPI Operators
• ceil(0.5) = 1 VPC of MQ Advanced
• ceil(0) = 0 VPCs of App Connect Dashboard
• ceil(0) = 0 VPCs of App Connect Designer
• ceil(1.5) = 2 VPCs of App Connect Runtime
• ceil(7) = 7 VPCs of API Connect
• ceil(1) = 1 VPC of DataPower
• ceil(7) = 7 VPCs of CP4i Event Processing Add On
• ceil(4) = 4 VPCs of Event Endpoint Management
• ceil(3) = 3 VPCs of Event Streams
• ceil(0) = 0 VPCs of Automation Asset Repository
• ceil(0) = 0 VPCs of Platform UI

Total = 4+0+1+0+1+0+0+2+7+1+7+4+3+0+0 = 30 VPCs
```

### Example - EA Resource Pool (Production)
```
Production subtotal = 14 VPCs

Breakdown:
• ceil(4) = 4 VPCs of Event Endpoint Management (Event Automation)
• ceil(7) = 7 VPCs of Event Processing (Event Automation)
• ceil(3) = 3 VPCs of Event Streams (Event Automation)

Total = 4+7+3 = 14 VPCs
```

---

## 3. Total Entitlement Summation

### Formula
```
Entitlement Total = Production Subtotal + Non-Production Subtotal
```

### Example - Main Resource Pool
```
Entitlement total = 30 VPCs
• Production subtotal = 30 VPCs
• Non-Production subtotal = 0 VPCs (not shown in example)
```

### Example - EA Resource Pool
```
Entitlement total = 14 VPCs
• Production subtotal = 14 VPCs
• Non-Production subtotal = 0 VPCs (not shown in example)
```

---

## 4. Largest Ratio Determination

### Formula
```
Largest Ratio = MAX(Service Ratio₁, Service Ratio₂, ..., Service Ratioₙ)
```

Find the maximum ratio value among all configured services.

### Example - Main Resource Pool
```
Largest ratio = 3

Service Ratios:
• API Connect production ratio = 1
• App Connect Dashboard production ratio = 0
• App Connect Designer production ratio = 0
• App Connect Runtime production ratio = 3  ← MAXIMUM
• Automation Asset Repository production ratio = 0
• CP4i Event Processing Add On production ratio = 1
• Cloud Pak Foundational Services production ratio = 1
• DataPower production ratio = 1
• Event Endpoint Management production ratio = 1
• Event Streams production ratio = 1
• High Speed Data Transfer production ratio = 1
• MQ production ratio = 0.25
• MQ Advanced production ratio = 0.5
• Operators production ratio = 1
• Platform UI production ratio = 0
```

### Example - EA Resource Pool
```
Largest ratio = 1

Service Ratios:
• Event Endpoint Management production ratio = 1
• Event Processing production ratio = 1
• Event Streams production ratio = 1
```

---

## 5. Entitlement Capping Logic

### Formula
```
Maximum Allowed Entitlement = Compute Utilization × Largest Ratio

IF (Uncapped Entitlement Sum > Maximum Allowed Entitlement) THEN
    Entitlement to Deploy = Maximum Allowed Entitlement
ELSE
    Entitlement to Deploy = Uncapped Entitlement Sum
END IF
```

### Example - Main Resource Pool
```
Entitlement to deploy = 30 VPCs

Calculation:
• Step 1 result = compute utilization = 80 vCPUs
• Step 3 result = uncapped entitlement sum = 30 VPCs
• Step 4 result = largest ratio = 3
• Maximum allowed = 80 × 3 = 240 VPCs
• 30 ≤ 240, so capping is NOT required
• Final entitlement = 30 VPCs
```

### Example - EA Resource Pool
```
Entitlement to deploy = 14 VPCs

Calculation:
• Step 1 result = compute utilization = 48 vCPUs
• Step 3 result = uncapped entitlement sum = 14 VPCs
• Step 4 result = largest ratio = 1
• Maximum allowed = 48 × 1 = 48 VPCs
• 14 ≤ 48, so capping is NOT required
• Final entitlement = 14 VPCs
```

---

## Memory Calculation

### Step 1: Sum Service Memory Requirements

#### Formula
```
Memory Sum = Σ(Service Memory Requirements)
```

#### Example - Main Resource Pool
```
Memory sum = 254 GB memory

Breakdown:
• 76.7 GB memory for API Connect
• 1 GB memory for App Connect Dashboard
• 2.05 GB memory for App Connect Designer
• 0.5 GB memory for App Connect Runtime
• 1 GB memory for Automation Asset Repository
• 20 GB memory for CP4i Event Processing Add On
• 1.5 GB memory for Cloud Pak Foundational Services
• 4 GB memory for DataPower
• 5 GB memory for Event Endpoint Management
• 42 GB memory for Event Streams
• 15 GB memory for High Speed Data Transfer
• 1 GB memory for MQ
• 1 GB memory for MQ Advanced
• 14 GB memory for Operators
• 1 GB memory for Platform UI

Total = 254 GB
```

#### Example - EA Resource Pool
```
Memory sum = 254 GB memory

Breakdown:
• 5.25 GB memory for Event Endpoint Management
• 20 GB memory for Event Processing
• 43 GB memory for Event Streams

Total = 68.25 GB (Note: Document shows 254 GB, may be an error in source)
```

### Step 2: Apply OpenShift Overhead (Optional)

#### Formula
```
IF (10% OpenShift Overhead Enabled) THEN
    Total Memory = ceil(Memory Sum × 1.1)
ELSE
    Total Memory = Memory Sum
END IF
```

#### Example - Main Resource Pool
```
Total memory = 280 GB memory

Calculation:
• Step 1 result = memory sum = 254 GB memory
• 10% OpenShift overhead enabled? YES
• ceil(254 × 1.1) = ceil(279.4) = 280 GB
```

#### Example - EA Resource Pool
```
Total memory = 254 GB memory

Calculation:
• Step 1 result = memory sum = 254 GB memory
• 10% OpenShift overhead enabled? NO
• Total = 254 GB (no overhead applied)
```

---

## Storage Calculation

### Formula
```
Storage Sum = Σ(Service Storage Requirements)
```

### Example - Main Resource Pool
```
Storage sum = 892.5 GB storage

Breakdown:
• 631 GB storage for API Connect
• 20 GB storage for App Connect Dashboard
• 10 GB storage for App Connect Designer
• 5 GB storage for App Connect Runtime
• 2.5 GB storage for Automation Asset Repository
• 40 GB storage for CP4i Event Processing Add On
• 0 GB storage for Cloud Pak Foundational Services
• 0 GB storage for DataPower
• 10 GB storage for Event Endpoint Management (instance 1)
• 10 GB storage for Event Endpoint Management (instance 2)
• 40 GB storage for Event Processing
• 60 GB storage for Event Streams (instance 1)
• 60 GB storage for Event Streams (instance 2)
• 0 GB storage for High Speed Data Transfer
• 2 GB storage for MQ
• 2 GB storage for MQ Advanced
• 0 GB storage for Operators
• 0 GB storage for Platform UI

Total = 892.5 GB
```

### Example - EA Resource Pool
```
Storage sum = 892.5 GB storage

Note: The document shows the same breakdown as Main Resource Pool.
This appears to be an error in the source document, as EA pool 
should only include Event Automation services.
```

---

## Summary of Calculation Steps

### Complete Workflow

1. **Calculate Compute Utilization**
   - Worker Nodes × vCPUs per Node

2. **Calculate Service Entitlements**
   - Apply ceiling function to each service
   - Sum by environment (Production/Non-Production)

3. **Sum Total Entitlements**
   - Add Production + Non-Production subtotals

4. **Determine Largest Ratio**
   - Find maximum ratio among all services

5. **Apply Entitlement Capping**
   - Compare against (Compute Utilization × Largest Ratio)
   - Cap if necessary

6. **Calculate Memory Requirements**
   - Sum all service memory requirements
   - Apply 10% OpenShift overhead if enabled

7. **Calculate Storage Requirements**
   - Sum all service storage requirements

---

## Key Concepts

### VPC (Virtual Processor Core)
A unit of measurement for IBM Cloud Pak licensing based on compute capacity.

### Resource Pools
- **Main Resource Pool**: Primary CP4i services
- **EA Resource Pool**: Event Automation specific services

### Service Ratios
Multiplier values that determine the relationship between compute resources and service entitlements. Higher ratios indicate services that require more compute resources per VPC.

### Ceiling Function
Always rounds up to the nearest integer, ensuring sufficient resources are allocated even for fractional requirements.

---

## Document Version
- **Created**: 2026-04-21
- **Source**: CP4i Sales Configurator
- **Purpose**: RAG System Reference

---

## Notes
- All calculations use ceiling functions to ensure adequate resource allocation
- OpenShift overhead is optional and adds 10% to memory calculations
- Storage calculations do not include overhead multipliers
- Service ratios vary by service type and deployment configuration
- Some values in the source document may contain inconsistencies (noted in examples)
