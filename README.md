# Network Availability and Latency Monitoring

## Overview

This project presents a network supervision lab focused on monitoring **host availability**, **latency**, **packet loss**, and **external DNS reachability**.

The goal is to detect connectivity issues, visualize node states through a monitoring dashboard, and interpret incidents such as a node outage or a DNS reachability problem.

## Project Objectives

- Define and monitor network targets.
- Supervise the availability of Debian nodes.
- Monitor an external DNS target: Google DNS `8.8.8.8`.
- Observe latency and packet loss behavior.
- Simulate incidents such as node shutdown or DNS reachability degradation.
- Document the results with screenshots and technical interpretation.

## Lab Architecture

```text
Monitoring Server / SmokePing
          |
          | ICMP / latency checks
          |
Virtual Lab Network
   |---------------------------|
   |                           |
Debian Node 1             Debian Node 2

External target: Google DNS 8.8.8.8
```

## Screenshots

| Step | Screenshot |
|---|---|
| Monitoring targets file | `screenshots/00-target-file.png` |
| Lab architecture | `screenshots/01-architecture-lab.png` |
| Global dashboard | `screenshots/02-dashboard-global.png` |
| Node in normal state | `screenshots/03-dashboard-node-normal-state.png` |
| Node down incident | `screenshots/04-node-down.png` |
| DNS Google reachability issue | `screenshots/05-dns-google-red.png` |

## Incident Scenarios

### 1. Normal Monitoring State

The monitored node is reachable and the dashboard displays a normal state. This baseline is used to compare future incidents and detect abnormal behavior.

### 2. Node Down Incident

A monitored node was intentionally stopped or disconnected. The monitoring system detected the unavailability, which confirms that the platform can identify host-level outages.

### 3. DNS Google Reachability Issue

The Google DNS target became unreachable or degraded during the test. This situation indicates a possible external connectivity issue or DNS reachability problem.

## Skills Demonstrated

- Network supervision
- Availability monitoring
- Latency analysis
- Packet loss interpretation
- Incident simulation
- Dashboard analysis
- Technical reporting
- Basic NOC-oriented troubleshooting

## Repository Structure

```text
network-availability-latency-monitoring/
│
├── README.md
├── docs/
│   ├── report.md
│   ├── incident-analysis.md
│   └── architecture.png
│
├── screenshots/
│   ├── 00-target-file.png
│   ├── 01-architecture-lab.png
│   ├── 02-dashboard-global.png
│   ├── 03-dashboard-node-normal-state.png
│   ├── 04-node-down.png
│   └── 05-dns-google-red.png
│
├── configs/
│   └── monitoring-targets.txt
│
├── LICENSE
└── .gitignore
```

## Conclusion

This project demonstrates how a simple network monitoring environment can be used to supervise node availability, latency, packet loss, and DNS reachability. By analyzing dashboard states and incident screenshots, the project shows practical skills related to network operations, monitoring, and infrastructure troubleshooting.
