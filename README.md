# 🏢 LiftGrid Systems - Smart Elevator Control Database Design

## Overview

This project represents the database design for a smart elevator control platform used in large-scale infrastructures such as corporate buildings, malls, airports, hospitals, and residential towers.

The system manages:

- Elevator requests
- Elevator allocation
- Ride execution tracking
- Maintenance monitoring
- Multi-building operations

---

## Features Supported

- Multi-building management
- Multiple elevators per building
- Floor-level request tracking
- Intelligent elevator assignment
- Ride history logging
- Real-time elevator status tracking
- Maintenance history tracking

---

## ERD

![LiftGrid Systems - Smart Elevator Control Database Design](./erd.png)

---

## Why Each Table Exists (Core Understanding)

### BUILDING

**Why it exists:**
To support multiple infrastructures in a single system.

👉 Without this, system cannot scale beyond one building.

---

### FLOOR

**Why it exists:**
To represent floors inside each building.

👉 Needed to:

- Track where requests originate
- Define elevator movement scope

---

### ELEVATOR_SHAFT

**Why it exists:**
Represents the physical shaft in which an elevator operates.

👉 Helps in:

- Real-world modeling
- Future constraints (like shaft maintenance or limits)

---

### ELEVATOR

**Why it exists:**
Stores static configuration of each elevator.

👉 Includes:

- Capacity
- Installation details
- Identification

⚠️ Important:
This table does **NOT store dynamic data** like rides or requests.

---

### ELEVATOR_FLOOR_MAP

**Why it exists:**
Handles **many-to-many relationship** between elevators and floors.

👉 Because:

- One elevator serves multiple floors
- One floor can be served by multiple elevators

---

### FLOOR_REQUEST

**Why it exists:**
Stores user-generated elevator requests.

👉 Represents:

- Which floor requested
- Direction (up/down)
- Current status (pending, assigned, completed)

---

### RIDE_ASSIGNMENT

**Why it exists:**
Stores **which elevator was assigned to a request**.

👉 This represents **system decision-making (planning stage)**

---

### RIDE_LOG

**Why it exists:**
Stores **actual ride execution data**.

👉 Includes:

- Source and destination floors
- Start and end time
- Completed ride history

---

### ELEVATOR_STATUS

**Why it exists:**
Tracks real-time status of elevators.

👉 Examples:

- idle
- moving
- maintenance
- out_of_service

⚠️ Kept separate to avoid mixing:

- static data (ELEVATOR)
- dynamic data (status updates)

---

### MAINTENANCE_LOG

**Why it exists:**
Tracks full maintenance history of elevators.

👉 Important:

- Does NOT overwrite data
- Keeps historical records for analysis

---

## Request → Ride Flow (System Workflow)

1. User generates request → `FLOOR_REQUEST`
2. System assigns elevator → `RIDE_ASSIGNMENT`
3. Elevator executes ride → `RIDE_LOG`

---

## Why RIDE_ASSIGNMENT and RIDE_LOG Are Separate

This is a key design decision.

### RIDE_ASSIGNMENT (Planning)

- Stores which elevator was selected
- Represents system decision
- Can change or fail

### RIDE_LOG (Execution)

- Stores actual ride details
- Created only when ride happens
- Used for analytics

---

### Real-World Scenarios

#### Case 1: Reassignment

- Request assigned to Elevator E1
- E1 goes under maintenance
- Reassigned to E2

👉 Multiple assignments possible
👉 Only one actual ride log

---

#### Case 2: Cancellation

- Request created
- Elevator assigned
- User cancels

👉 Assignment exists
👉 No ride log

---

#### Case 3: Analytics

Without ride logs, you cannot measure:

- Ride duration
- Usage trends
- Peak traffic

---

### Conclusion

> RIDE_ASSIGNMENT tracks **decision**, while RIDE_LOG tracks **execution**.
> Separating them ensures flexibility, failure handling, and accurate analytics.

---

## Relationships Summary

- One Building → Many Floors
- One Building → Many Elevators
- Elevator ↔ Floor → Many-to-Many
- One Request → One Assignment
- One Elevator → Many Ride Logs
- One Elevator → Many Maintenance Records

---

## Questions This Design Can Answer

- How many buildings are connected?
- How many elevators exist per building?
- Which floors are served by an elevator?
- Which elevator handled most requests?
- Which requests are pending?
- How many rides completed today?
- Which elevators are under maintenance?

---

## Design Highlights

- Separation of static and dynamic data
- Scalable multi-building architecture
- Real-world modeling (shaft, zoning)
- Supports analytics and monitoring
- Clean normalization and minimal redundancy

---

## Conclusion

This database design reflects a real-world smart elevator control system and is suitable for large-scale infrastructure platforms.

It is optimized for:

- scalability
- maintainability
- real-time operations
- analytics

---
