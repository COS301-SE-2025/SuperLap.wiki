# 🏁 SuperLap Racing Line Optimization System – Wiki

> **Team:** Quintessential  
> **Client:** EPI-USE  
> **Course:** COS 301 – Software Engineering Capstone Project  
> **Year:** 2025

---

## 📚 Table of Contents
1. [Project Overview](#project-overview)
2. [Architecture Overview](#architecture-overview)
3. [Technology Stack](#technology-stack)
4. [Setup & Installation](#setup--installation)
5. [API Documentation](#api-documentation)
6. [Use Cases](#use-cases)
7. [Team & Responsibilities](#team--responsibilities)
8. [Meeting Logs](#meeting-logs)
9. [Development Guidelines](#development-guidelines)
10. [Future Enhancements](#future-enhancements)

---

## 📝 Project Overview

The **SuperLap Racing Line Optimization System** uses reinforcement learning and computer vision to generate optimal racing lines for superbikes on a given track image. Riders and students can visualize AI-learned paths and performance insights through a custom Unity interface.

Key features:
- Track image upload and binary processing
- Reinforcement Learning simulation
- Racing line visualization in Unity (2D/3D)
- MongoDB storage for track and AI data

---

## 🏗️ Architecture Overview

- **Unity**: Visual interface to upload tracks and display optimized racing lines.
- **Express.js**: Backend REST API that serves data and communicates with the AI engine.
- **MongoDB**: Stores track metadata, racing lines, and user data.

---

## 🧰 Technology Stack

| Layer         | Technology            | Purpose                             |
|---------------|------------------------|-------------------------------------|
| Frontend      | Unity (C#)            | Visual interface and 3D rendering   |
| Backend       | Node.js + Express     | REST API server                     |
| Database      | MongoDB               | Track and AI data storage           |
| AI/ML         | Python (PyTorch, OpenCV) | RL training and image processing    |
| DevOps        | GitHub Actions        | CI/CD pipeline                      |
| Testing       | Mocha (backend) | Unit & integration testing          |

---

## ⚙️ Setup & Installation

### 🔧 API
```bash
cd Backend/API
npm install
npm start
```

### 🔧 Racing line optimizer
1. **CD to this directory** (if you haven't already):

    ```bash
    cd Backend/RacelineOptimizer
    ```
---

## 🧩 Use Cases

|Use Case|Description|
|--------|-----------|
| Upload Track Image | User uploads a top-down image of a race track for processing |
| View Optimized Racing Line | Retrieve and display the optimal line for a given track |
| Simulate New Racing Line | Initiate Reinforcement Learning training process |

## 👥 Team Members & Responsibilities

## Meeting Logs


