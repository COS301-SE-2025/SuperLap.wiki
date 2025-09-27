# 🏁 SuperLap Racing Line Optimization System – Wiki

> **Team:** Quintessential  
> **Client:** EPI-USE  
> **Course:** COS301 – Software Engineering Capstone Project  
> **Year:** 2025

---
               
## 📚 Table of Contents
1. [Project Overview](#-project-overview)
2. [Architecture Overview](#%EF%B8%8F-architecture-overview)
3. [Technology Stack](#-technology-stack)
4. [Setup & Installation](#%EF%B8%8F-setup--installation)
5. [API Documentation](#-api)
6. [Use Cases](#-use-cases)
7. [Team & Responsibilities](#-team-members--responsibilities)
8. [Meeting Logs](#-meeting-logs)
9. [Development Guidelines](#-development-guidelines)
10. [Future Enhancements](#-future-enhancements)

---

## 📝 Project Overview

![WireFrame](docs/images/Wireframe.png)

The **SuperLap Racing Line Optimization System** uses reinforcement learning and computer vision to generate optimal racing lines for superbikes on a given track image. Riders and students can visualize AI-learned paths and performance insights through a custom Unity interface.

Key features:
- Track image upload and binary processing
- Reinforcement Learning simulation
- Racing line visualization in Unity (2D/3D)
- MongoDB storage for track and AI data

---

## 🏗️ Architecture Overview

### System Architecture Philosophy

The SuperLap system employs a **quallllllllllity-driven architectural design** strategy that prioritizes performance, scalability, and maintainability. The architecture combines multiple patterns including microservices, event-driven architecture, and layered design to meet diverse non-functional requirements ranging from real-time performance to security and cost constraints.

### High-Level Architecture

#### Deployment Model
The system follows a **hybrid client-server architecture** where:
- **Client Tier**: Desktop application (SuperLap.exe) installed locally on Windows PCs
- **Processing Tier**: External API services hosted on cloud infrastructure
- **Data Tier**: Remote MongoDB database for user data and system persistence

This separation allows computationally intensive tasks to be offloaded while maintaining local responsiveness and reducing hardware requirements on client machines.

### Core Architectural Patterns

#### 1. Microservices Architecture
The backend is decomposed into autonomous, independently deployable services:

##### **Track Image Processing Service**
- **Technology**: Python with OpenCV
- **Responsibilities**: 
  - Binary image conversion and normalization
  - Track boundary detection and validation
  - Image preprocessing for AI analysis
- **Input**: JPEG/PNG track images (≤10MB)
- **Output**: Standardized track layout data

##### **Racing Line Optimization Service** 
- **Technology**: C# with Unity integration
- **Responsibilities**:
  - Particle Swarm Optimization (current implementation)
  - Physics-based racing line simulation
  - Performance metrics calculation
- **Input**: Processed track data, simulation parameters
- **Output**: Optimal racing line coordinates, estimated lap times

##### **API Gateway Service**
- **Technology**: Node.js
- **Responsibilities**:
  - Request routing and orchestration
  - Authentication and authorization
  - Rate limiting and security enforcement
- **Patterns**: Centralized entry point for all external requests

##### **Visualization Service**
- **Technology**: Unity with C# backend
- **Responsibilities**:
  - 3D track rendering and simulation
  - Racing line overlay generation
  - Real-time performance visualization
- **Output**: Interactive 3D visualizations, performance dashboards

#### 2. Event-Driven Architecture (EDA)
Asynchronous processing handles computationally intensive operations:
- **Message Queuing**: Training jobs and simulation requests
- **Event Notifications**: Real-time updates to frontend when processing completes
- **Parallel Processing**: Multiple racing line scenarios can be evaluated simultaneously

#### 3. Layered Architecture
Applied within individual services for maintainability:
- **Presentation Layer**: Unity UI components, web interfaces
- **Business Logic Layer**: Racing physics, optimization algorithms
- **Data Access Layer**: Repository pattern abstracting database operations
- **Infrastructure Layer**: External integrations, file systems

### Data Architecture

#### Database Design
- **Primary Database**: MongoDB (schema-less, flexible data model)
- **User Data**: Profiles, authentication, session management
- **Track Data**: Uploaded images, processed layouts, optimization results
- **Model Storage**: AI training states, cached results

#### Data Flow
1. **Image Upload**: Client → API Gateway → Image Processing Service
2. **Processing**: Image Processing → Racing Line Optimization → Results Storage
3. **Visualization**: Results → Visualization Service → Unity Client
4. **Persistence**: All intermediate results stored in MongoDB for caching

### Architectural Trade-offs and Constraints

#### Benefits
- **Modularity**: Independent development and deployment of services
- **Scalability**: Services scale independently based on demand
- **Maintainability**: Clear separation of concerns and responsibilities
- **Performance**: Optimized resource allocation and caching strategies

#### Constraints
- **Complexity**: Distributed system complexity requires sophisticated monitoring
- **Network Dependency**: Core features require stable internet connectivity
- **Resource Requirements**: AI processing demands GPU-capable infrastructure
- **Data Consistency**: Eventual consistency model across distributed services

#### Design Decisions
- **Hybrid Deployment**: Balances performance with accessibility
- **Technology Diversity**: Each service uses optimal technology for its domain
- **Quality-First**: Architecture driven by non-functional requirements
- **Future-Proofing**: Modular design supports algorithm upgrades and feature additions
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
However, our system has now been deployed and can be found on our website.

---
### 🔧 Racing line optimizer
1. **CD to this directory** (if you haven't already):

    ```bash
    cd Backend/RacelineOptimizer
    ```\
2. **Restore dependencies**:

    ```bash
    dotnet restore
    ```

3. **Prepare the project**:

    - Create a folder to take input.
        ```bash
        mkdir Input
        ```
    - Place a .bin file generated by the image generator in the Input folder and rename it to edge_data.bin. (This is temporary)

4. **Run the project**:

    ```bash
    dotnet run
    ```
---

## 🧩 Use Cases

|Use Case|Description|
|--------|-----------|
| Upload Track Image | User uploads a top-down image of a race track for processing |
| View Optimized Racing Line | Retrieve and display the optimal line for a given track |
| Simulate New Racing Line | Initiate Reinforcement Learning training process |

## 👥 Team Members & Responsibilities

### Amber Werner
- Documentation
- System Diagrams
- Testing
- Created Website Landing Page
- Convolutional Neural Network (CNN) development
- Organizing meetings

### Milan Kruger
- Documentation
- UI design
- UI development
- Integration 

### Qwinton Knocklein
- Documentation
- API
- Image Processor Development
- Testing
- UI development
- Centre-line drawing tool and mask creation
- CNN training

### Simon van der Merwe
- Documentation
- UI design
- CI/CD (DevOps)
- Integration
- Genetic algorithm and motorcycle physics

### Sean van der Merwe
- Documentation
- API and Swager set up
- Particle Swarm Optimization (Race line Optimization)
- Integration
- Game Integration
- Deployment of System
