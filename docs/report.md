# Network Availability and Latency Monitoring - Report

## 1. Introduction

Network supervision is an essential activity in infrastructure administration. It allows administrators to detect failures, observe performance degradation, and react quickly when a node or service becomes unavailable.

This project focuses on monitoring a small virtual network composed of Debian nodes and an external DNS target. The monitored indicators are availability, latency, packet loss, and DNS reachability.

## 2. Lab Environment

The lab is composed of:

| Component | Role |
|---|---|
| Monitoring server | Collects latency and availability data |
| Debian Node 1 | Internal monitored node |
| Debian Node 2 | Internal monitored node |
| Google DNS `8.8.8.8` | External connectivity and DNS reachability target |

## 3. Monitoring Targets

The monitored targets are defined in `configs/monitoring-targets.txt`.

The objective is to monitor both internal and external connectivity:

- Internal node availability.
- Latency between the monitoring server and nodes.
- Packet loss during connectivity tests.
- External reachability through Google DNS.

## 4. Screenshots and Evidence

| Evidence | File |
|---|---|
| Target file | `screenshots/00-target-file.png` |
| Architecture | `screenshots/01-architecture-lab.png` |
| Global dashboard | `screenshots/02-dashboard-global.png` |
| Normal node state | `screenshots/03-dashboard-node-normal-state.png` |
| Node down incident | `screenshots/04-node-down.png` |
| DNS Google issue | `screenshots/05-dns-google-red.png` |

## 5. Results

The monitoring dashboard successfully displayed the availability state of the monitored nodes. During the incident simulation, the platform detected node unavailability and external DNS degradation.

The screenshots show the difference between a normal state and an incident state. This confirms the usefulness of supervision in detecting connectivity problems and supporting basic troubleshooting.

## 6. Conclusion

This project validates the implementation of a basic network monitoring lab. It demonstrates the ability to define monitoring targets, observe dashboard results, simulate network incidents, and interpret availability and latency indicators.
