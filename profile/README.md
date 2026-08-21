<div align="center">

![Fractal Ecosystem Architecture](assets/22.png)

# Fractal Compute Orchestrations
### Decentralized Edge Intelligence, Federated Learning, and Mesh Pipeline Parallelism

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg?style=flat-square)](https://github.com/Fractal-Compute-Orchestrations/FractalWorkspace/blob/master/LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Android_%7C_Python-6E44FF.svg?style=flat-square)](#)
[![Design](https://img.shields.io/badge/Design_Case_Study-Behance-0057ff.svg?logo=behance&style=flat-square)](https://www.behance.net/gallery/221459335/Fractal)
[![Status](https://img.shields.io/badge/Status-Active_Development-success.svg?style=flat-square)](#)
[![Architecture](https://img.shields.io/badge/Architecture-Federated_Learning_%26_Pipeline_Parallelism-orange.svg?style=flat-square)](#)
[![Maintainer](https://img.shields.io/badge/Maintained_by-Ahmad_Hassan_(B--Ted)-red.svg?style=flat-square)](https://github.com/Fractal-Compute-Orchestrations)

**Pioneering the Future of Decentralized Edge Intelligence.**

[FractalWorkspace](https://github.com/Fractal-Compute-Orchestrations/FractalWorkspace) | [FractalCore](https://github.com/Fractal-Compute-Orchestrations/FractalCore) | [FractalAndroid](https://github.com/Fractal-Compute-Orchestrations/FractalAndroid) | [Design Case Study](https://www.behance.net/gallery/221459335/Fractal)

---
</div>

## Executive Overview

Fractal is an enterprise-grade distributed computing ecosystem engineered to harvest fragmented consumer compute across mobile edge devices while strictly preserving user privacy and device health. The framework treats edge devices not merely as remote processors, but as autonomous, resource-constrained nodes operating under human-centric constraints.

By bridging centralized control plane orchestration with on-device machine learning, Fractal resolves the memory and computation walls of modern deep learning across two foundational paradigms:

1. **Federated Learning (On-Device Training)**: Training neural network layers locally on edge hardware via TensorFlow Lite, eliminating raw data transfer to central servers, aggregating model updates with deterministic Federated Averaging (`FedAvg`), and tokenizing compute contributions through liquid data credits (**WiFi Bank**).
2. **Decentralized Pipeline Parallelism (Large Foundation Model Inference)**: Slicing monolithic foundation models (such as Llama 3 8B) into memory-bounded INT4 partitions ($\le$ 150MB `.pte` slices) mapped into device memory (`mmap`) without triggering mobile memory limits, streaming INT8 activation vectors across a distributed mobile mesh.

---

## Core Ecosystem Repositories

| Repository | Role | Technology Stack | Description |
| :--- | :--- | :--- | :--- |
| **[`FractalWorkspace`](https://github.com/Fractal-Compute-Orchestrations/FractalWorkspace)** | Master Ecosystem Nexus | Git Submodules, System Specs | Master umbrella repository coordinating all submodules, architecture blueprints, unified documentation, and multi-repo development workflows. |
| **[`FractalCore`](https://github.com/Fractal-Compute-Orchestrations/FractalCore)** | Control Plane & Slicer | Python 3.10+, Flask, TFLite, PyTorch, Firestore | Central orchestration server, multi-tenant session isolation, data segment dispatching, FedAvg weight aggregator, and offline neural graph compiler. |
| **[`FractalAndroid`](https://github.com/Fractal-Compute-Orchestrations/FractalAndroid)** | Edge Node Execution Engine | Kotlin, Android SDK (API 24+), TFLite, ExecuTorch, MVVM | Native Android edge client application executing on-device training, real-time hardware telemetry gating (SoC temperature, battery SoC, memory pressure), and WiFi Bank rewards. |

---

## Core Architectural Paradigms

```mermaid
graph TD
    subgraph ControlPlane ["Central Server (FractalCore)"]
        direction TB
        Ingress["REST API & Ingress Gateway"]
        TenantMgr["Multi-Tenant Isolation Manager"]
        Scheduler["Task Queue & Data Segment Bins"]
        Aggregator["Deterministic Federated Aggregator (FedAvg)"]
        Compiler["Neural Graph Slicer & INT4 Quantizer"]
    end

    subgraph EdgeNodes ["Distributed Mobile Compute Fleet (FractalAndroid)"]
        direction TB
        NodeA["Node A (Layer 0-7 / Worker)"]
        NodeB["Node B (Layer 8-15 / Worker)"]
        NodeC["Node C (Layer 16-23 / Worker)"]
        NodeD["Node D (Layer 24-31 / Worker)"]
    end

    subgraph Ledger ["Ledger & Persistence"]
        FirestoreDB[("Firestore Token Ledger & Rewards")]
        PhysicalStorage[("Tenant Storage Silos (.ckpt / .pte / .tflite)")]
    end

    Ingress --> TenantMgr
    TenantMgr --> Scheduler
    Aggregator --> PhysicalStorage
    Compiler --> PhysicalStorage
    Ingress --> FirestoreDB

    NodeA & NodeB & NodeC & NodeD <-->|"REST HTTPS (Task Polling & Weight Uploads)"| Ingress
    NodeA -->|"INT8 Activations (<= 4.1KB)"| NodeB
    NodeB -->|"INT8 Activations (<= 4.1KB)"| NodeC
    NodeC -->|"INT8 Activations (<= 4.1KB)"| NodeD
```

---

## Technical Specifications & System Contracts

```text
+------------------------+---------------------------------------+---------------------------------------+
| Contract Name          | Target Subsystem                      | Engineering Specification             |
+------------------------+---------------------------------------+---------------------------------------+
| Partition Weight Limit | Slicer Compiler & Storage Tier        | Binary slice <= 150MB (.pte / .tflite)|
| Activation Size Limit  | Inter-Node Transport Mesh             | Tensor frame <= 4,100 bytes (INT8)    |
| Hardware Telemetry Gate| On-Device Execution (OperationControl)| Battery >= 50% or Charging, Temp <=40C|
| Tenant Sandboxing      | Storage & Route Isolation             | Physical silo: data/tenants/{user}/   |
| Stateless Auth Token   | Ingress Gateway                       | X-Auth-Token (secrets.token_hex(32))  |
+------------------------+---------------------------------------+---------------------------------------+
```

---

## Industry Validation & Accolades

- **Design Presentation**: View the official [Design Case Study on Behance](https://www.behance.net/gallery/221459335/Fractal).
- **Academic & Industry Recognition**: Formally recognized for technical excellence and innovative distributed architecture at the Air University FYP Open House 2026.

---

## Join the Initiative & Contact

Fractal is actively expanding its core research and systems engineering initiatives. For architectural inquiries, academic collaborations, or engineering positions:

- **Lead Architect**: [Ahmad Hassan (B-Ted)](https://github.com/Fractal-Compute-Orchestrations)
- **Email**: `ahmadhassan.bted@gmail.com`
- **Organization**: [Fractal-Compute-Orchestrations](https://github.com/Fractal-Compute-Orchestrations)
