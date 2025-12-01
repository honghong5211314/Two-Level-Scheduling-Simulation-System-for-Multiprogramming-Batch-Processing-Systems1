# Two-Level Scheduling Simulation System for Multiprogramming Batch Processing
<!-- 标题区域：清晰的项目名称与徽章 -->
[![JavaScript](https://img.shields.io/badge/Language-JavaScript%20ES6+-yellow)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![HTML5](https://img.shields.io/badge/Web-HTML5%20%2F%20CSS3-orange)](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/HTML5)
[![OS Concept](https://img.shields.io/badge/CS-Operating%20System-blue)](https://en.wikipedia.org/wiki/Scheduling_(computing))
[![License](https://img.shields.io/badge/License-MIT-green)](./LICENSE)

> **A visual simulation tool bridging the gap between theoretical OS scheduling concepts and practical implementation.**

---

## 📖 Project Overview 

This project implements a robust simulation of a **Two-Level Scheduling Mechanism** within a multiprogrammed batch processing environment. It addresses the complexity of coordinating **Job Scheduling** (Macro-level) and **Process Scheduling** (Micro-level) through an interactive HTML-based visual interface.

Unlike simple single-level CPU schedulers, this system simulates the complete lifecycle of a task: from submitting a Job to the external storage (Input Well) to its execution as a Process in the CPU.

### 🌟 Key Features
*   **Visual Integration:** Real-time visualization of the interaction between the *Job Backup Queue* and the *Process Ready Queue*.
*   **Resource Management:** Simulates memory allocation and peripheral device (Tape Drive) constraints.
*   **Dynamic State Tracking:** Live updates of PCB (Process Control Block) and JCB (Job Control Block) statuses.
*   **Algorithm Flexibility:** Supports various priority-based and time-slice-based algorithms.

---

## 🧠 System Architecture & Logic 

The core logic simulates the "Two-Level" hierarchy found in classic mainframe operating systems.

```mermaid  
graph TD  
    subgraph "Level 1: Job Scheduling (Long-term)"  
    A[User Job Submission] -->|JCB Created| B[Input Well / Backup Queue]  
    B -->|Criteria: Memory & Device Avail| C{Job Scheduler}  
    C -->|Admit to Memory| D[Create Process / PCB]  
    end  

    subgraph "Level 2: Process Scheduling (Short-term)"  
    D -->|Insert into| E[Ready Queue]  
    E -->|Context Switch| F{Process Scheduler}  
    F -->|Dispatch| G[CPU Execution]  
    G -->|Time Slice Expire| E  
    G -->|IO Request| H[Blocked State]  
    H -->|IO Complete| E  
    G -->|Finish| I[Terminated]  
    end  

    I -->|Release Resources| J[Update Memory Map]  
    J -.->|Trigger| C  
