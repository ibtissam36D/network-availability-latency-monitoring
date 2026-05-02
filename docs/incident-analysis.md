# Incident Analysis

## 1. Monitoring Targets File

The targets file defines the monitored nodes and services. It includes internal Debian nodes and the external DNS target `8.8.8.8`.

Screenshot: `screenshots/00-target-file.png`

## 2. Lab Architecture

The architecture is based on a monitoring server supervising two Debian nodes and one external DNS target. This structure allows both internal availability monitoring and external connectivity checks.

Screenshot: `screenshots/01-architecture-lab.png`

## 3. Global Dashboard

The global dashboard provides an overview of the monitored elements. It allows the administrator to quickly identify whether nodes are reachable or degraded.

Screenshot: `screenshots/02-dashboard-global.png`

## 4. Node in Normal State

In the normal state, the node responds to monitoring checks. This confirms that the node is reachable and that the network path is functional.

Screenshot: `screenshots/03-dashboard-node-normal-state.png`

## 5. Node Down Incident

During the test, a node became unavailable. The monitoring system detected this change, which confirms that it can identify host outages or connectivity loss.

This incident may be caused by:

- The node being powered off.
- Network interface disconnection.
- Firewall blocking monitoring traffic.
- Routing or local connectivity failure.

Screenshot: `screenshots/04-node-down.png`

## 6. DNS Google Reachability Issue

The Google DNS target became unreachable or degraded. This indicates a problem affecting external connectivity or DNS reachability.

This type of alert helps distinguish between:

- An internal node failure.
- A local network problem.
- A problem reaching external services.

Screenshot: `screenshots/05-dns-google-red.png`

## 7. Technical Interpretation

The project shows that monitoring is not limited to latency values. It also helps detect service unavailability, network degradation, and external reachability issues.

By comparing the normal state with incident states, the monitoring platform becomes useful for troubleshooting and basic NOC operations.
