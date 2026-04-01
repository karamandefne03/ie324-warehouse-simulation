# IE324 Warehouse Operations Simulation

## Overview
This project models and analyzes warehouse operations of a distribution center using discrete-event simulation in Arena.

The system represents a logistics facility handling inbound supplier shipments and outbound customer order fulfillment.

---

## Objective
To evaluate system performance and identify bottlenecks in warehouse operations, focusing on:
- Delivery delays
- Inventory levels
- Resource utilization

---

## System Description

### Inbound Flow
- Four suppliers deliver different item types
- Shipments are unloaded by inbound robots
- Inventory is updated dynamically

### Inventory System
- Four item types tracked separately
- Orders wait if inventory is insufficient

### Outbound Flow
- Orders retrieved by robots
- Packaged by workers
- Assigned to couriers for delivery

### Delivery Logic
- Orders classified as:
  - On-time
  - Late (if delivery > 12 hours)

---

## Key Results
- ~39.6% of orders are delayed
- Inventory levels remain high for all item types
- Supplier waiting times are very low

These results indicate that system delays mainly originate from downstream processes such as packaging and transportation.

---

## Technologies Used
- Arena Simulation (Discrete-event simulation)
- Statistical performance analysis

---

## Performance Metrics
- Ratio of delayed deliveries
- Average inventory levels
- Supplier waiting times
- Resource utilization (robots, packers)

---

## Industrial Engineering Perspective
This project demonstrates:
- Discrete-event simulation modeling
- System performance evaluation
- Bottleneck identification
- Resource allocation analysis
- Logistics and supply chain operations

---

## 📌 Notes
The simulation was run over a 10-day horizon and includes both operational logic and statistical performance outputs.
