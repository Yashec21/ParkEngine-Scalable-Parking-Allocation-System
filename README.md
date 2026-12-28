<div align="center">

# 🚗 ParkEngine

### Scalable Parking Allocation System

**Smart Allocation • Flexible Pricing • Object-Oriented Design**

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![OOP](https://img.shields.io/badge/OOP-Object_Oriented-blue?style=for-the-badge)
![LLD](https://img.shields.io/badge/System_Design-LLD-7C3AED?style=for-the-badge)
![Patterns](https://img.shields.io/badge/Design_Patterns-4-2EA44F?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

A Java-based parking management system demonstrating
low-level design, efficient parking allocation and extensible architecture.

[![Source Code](https://img.shields.io/badge/Explore-Source_Code-181717?style=for-the-badge&logo=github)](./src/ParkEngine.java)

[Features](#features) •
[Architecture](#system-architecture) •
[Design Patterns](#design-patterns) •
[Workflow](#application-workflow) •
[Installation](#getting-started)

</div>

---

## 📖 Overview

**ParkEngine** is a Java-based parking management application that
simulates a multi-floor parking facility.

It manages vehicle entry, compatible parking spot allocation,
ticket generation, vehicle lookup, dynamic parking fee calculation,
payment simulation and vehicle exit.

The project demonstrates how **Object-Oriented Programming (OOP)**,
**Low-Level Design (LLD)** and **Design Patterns** can be applied
to solve a real-world software engineering problem.

---

## Features

> Click on any feature to explore its functionality.

<details>
<summary><b>🏢 Multi-Floor Parking Management</b></summary>

<br>

- Manage multiple parking floors.
- Organize parking spots across floors.
- Track occupied and available parking spaces.

</details>

<details>
<summary><b>🚘 Vehicle Management & Allocation</b></summary>

<br>

Supports three vehicle categories:

| Vehicle | Parking Requirement |
| :--- | :--- |
| 🏍️ Bike | Compatible bike parking spot |
| 🚗 Car | Compatible car parking spot |
| 🚚 Truck | Compatible truck parking spot |

- Allocate available and compatible parking spots.
- Prevent duplicate active parking entries.
- Release parking spots after vehicle exit.

</details>

<details>
<summary><b>🎫 Ticket Management & Vehicle Search</b></summary>

<br>

- Generate parking tickets.
- Maintain active parking records.
- Search vehicles using registration numbers.
- Track vehicle entry and exit operations.

</details>

<details>
<summary><b>💰 Flexible Pricing & Payment</b></summary>

<br>

### Pricing Strategies

- Normal Pricing
- Weekend Pricing

### Simulated Payment Methods

- Cash
- UPI
- Card

Parking charges are calculated according to parking duration
and the configured pricing strategy.

</details>

<details>
<summary><b>📊 Parking Availability Updates</b></summary>

<br>

- Track parking spot availability.
- Update display boards when availability changes.
- Use the Observer pattern to notify registered observers.

</details>

---

## System Architecture

```mermaid
flowchart TD
    A[Console Interface] --> B[Parking Management]

    B --> C[Vehicle Management]
    B --> D[Parking Allocation]
    B --> E[Ticket Management]
    B --> F[Pricing and Payment]

    C --> G[Vehicle Factory]
    D --> H[Parking Floors and Spots]
    D --> I[Allocation Strategy]

    E --> J[Active Parking Records]

    F --> K[Pricing Strategy]
    F --> L[Payment Strategy]

    H --> M[Availability Notifications]
    M --> N[Display Boards]

    style A fill:#2563eb,color:#fff
    style B fill:#7c3aed,color:#fff
    style H fill:#0891b2,color:#fff
    style F fill:#d97706,color:#fff
    style N fill:#16a34a,color:#fff
```

The application separates vehicle management, parking allocation,
ticket management, pricing and payment into distinct responsibilities.

---

## Design Patterns

| Pattern | Category | Purpose |
| :--- | :--- | :--- |
| Singleton | Creational | Centralized parking-lot instance |
| Factory | Creational | Vehicle object creation |
| Strategy | Behavioral | Flexible allocation, pricing and payment |
| Observer | Behavioral | Parking availability notifications |

### Explore Design Pattern Implementation

<details>
<summary><b>🔹 Singleton Pattern</b></summary>

<br>

Maintains a centralized parking-lot instance and provides
a common point for managing parking operations.

**Why:** Maintains shared parking management state.

</details>

<details>
<summary><b>🔹 Factory Pattern</b></summary>

<br>

Creates vehicle objects according to their vehicle type,
without exposing object creation logic to the caller.

**Why:** Simplifies vehicle creation and separates responsibilities.

</details>

<details>
<summary><b>🔹 Strategy Pattern</b></summary>

<br>

Defines interchangeable behaviours for:

- Parking Spot Allocation
- Pricing Calculation
- Payment Methods

**Why:** Allows new strategies to be introduced without
unnecessarily modifying existing business logic.

</details>

<details>
<summary><b>🔹 Observer Pattern</b></summary>

<br>

Notifies registered display boards whenever parking spot
availability changes.

**Why:** Reduces coupling between parking management and
availability displays.

</details>

---

## Application Workflow

### Vehicle Entry

```mermaid
flowchart TD
    A[Vehicle Arrives] --> B[Enter Vehicle Details]
    B --> C{Already Parked?}
    C -->|Yes| D[Reject Duplicate Entry]
    C -->|No| E[Find Compatible Spot]
    E --> F{Spot Available?}
    F -->|No| G[Parking Unavailable]
    F -->|Yes| H[Allocate Parking Spot]
    H --> I[Generate Ticket]
    I --> J[Update Availability]

    style A fill:#2563eb,color:#fff
    style D fill:#dc2626,color:#fff
    style G fill:#dc2626,color:#fff
    style J fill:#16a34a,color:#fff
```

### Vehicle Exit

```mermaid
sequenceDiagram
    actor Driver
    participant Parking as Parking System
    participant Pricing as Pricing Strategy
    participant Payment as Payment Strategy
    participant Display as Display Board

    Driver->>Parking: Request vehicle exit
    Parking->>Parking: Find active ticket
    Parking->>Pricing: Calculate parking charges
    Pricing-->>Parking: Return parking fee
    Parking->>Payment: Process simulated payment
    Payment-->>Parking: Payment result
    Parking->>Parking: Release parking spot
    Parking->>Display: Update availability
    Parking-->>Driver: Complete vehicle exit
```

---

## 🧠 Object-Oriented Programming

<details>
<summary><b>Explore OOP Concepts Used in ParkEngine</b></summary>

<br>

| Concept | Application |
| :--- | :--- |
| Encapsulation | Protecting internal parking and ticket data |
| Abstraction | Defining allocation, pricing and payment behaviour |
| Inheritance | Representing different vehicle types |
| Polymorphism | Executing interchangeable strategies through common interfaces |

</details>

---

## 🛠️ Technology Stack

<div align="center">

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github)

</div>

| Technology | Purpose |
| :--- | :--- |
| Java | Core application development |
| Java Collections | Managing parking spots and active records |
| Java Date and Time API | Parking duration calculation |
| Design Patterns | Modular and extensible architecture |
| Console Interface | User interaction |
| Git & GitHub | Version control |

---

## 📂 Project Structure

```text
ParkEngine/
│
├── src/
│   └── ParkEngine.java
│
├── README.md
├── .gitignore
└── LICENSE
```

| File | Description |
| :--- | :--- |
| [ParkEngine.java](./src/ParkEngine.java) | Application source code |
| [.gitignore](./.gitignore) | Git exclusion rules |
| [LICENSE](./LICENSE) | MIT License |

---

## Getting Started

<details open>
<summary><b>📥 Installation & Execution Guide</b></summary>

### 1. Prerequisites

- Java Development Kit (JDK)
- Terminal or Java-compatible IDE

### 2. Clone the repository

```bash
git clone https://github.com/Yashec21/ParkEngine-Scalable-Parking-Allocation-System.git
```

### 3. Navigate to the project

```bash
cd ParkEngine-Scalable-Parking-Allocation-System
```

### 4. Compile the application

```bash
javac -d out src/ParkEngine.java
```

### 5. Run the application

```bash
java -cp out program1017
```

> The current entry-point class is `program1017`.
> Update the command if the main class is renamed.

</details>

---

## 🎯 Key Learning Outcomes

- Object-Oriented Programming
- Low-Level System Design
- Software Design Patterns
- Separation of Responsibilities
- Java Collections Framework
- Real-world Problem Solving
- Extensible Application Architecture

---

## 🚀 Future Roadmap

<details>
<summary><b>Explore Planned Enhancements</b></summary>

<br>

| Enhancement | Status |
| :--- | :---: |
| Console-Based Application | 🟢 Implemented |
| Parking Allocation | 🟢 Implemented |
| Design Patterns | 🟢 Implemented |
| Package-Based Architecture | 🟡 Planned |
| JUnit Testing | 🟡 Planned |
| PostgreSQL Integration | 🟡 Planned |
| Spring Boot REST APIs | 🟡 Planned |
| Concurrency-Safe Allocation | 🟡 Planned |
| Web-Based Dashboard | 🟡 Planned |

</details>

---

## 👨‍💻 Author

<div align="center">

### Yash Patil

**Computer Engineering Student | Aspiring Software Engineer**

Java • Backend Development • System Design • DSA

[![GitHub](https://img.shields.io/badge/GitHub-View_Profile-181717?style=for-the-badge&logo=github)](https://github.com/Yashec21)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/yashpatilec/)

</div>

---

## 📜 License

This project is licensed under the [MIT License](./LICENSE).

---

<div align="center">

**ParkEngine — Applying Software Engineering Principles to Real-World Problems.**

⭐ If you find this project useful, consider giving it a star.

[⬆ Back to Features](#features)

</div>
