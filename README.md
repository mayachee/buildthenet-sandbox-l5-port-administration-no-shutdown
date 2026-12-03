# Sandbox lesson 5: Port Administration & No Shutdown

_Level: Beginner — BuildTheNet 3D Sandbox_

**Status: Verified.** Completed on 2026-12-03; every requirement was machine-checked against the network built in BuildTheNet and passed.

Snapshot taken 2026-12-03. Built in a simulation — no physical or production equipment was involved.

## Scenario

Cisco ports can be administratively shut down. Learn to check port status in the 3D panel and bring interfaces UP with "no shutdown".

## Objective

Deploy 1 Switch and 2 PCs. Ensure all connected ports are in "no shutdown" (UP) state and establish a successful ping.

## Checks

| # | Check | Status | Checked by |
|---|---|---|---|
| 1 | Deploy 1 Switch and 2 PCs. Ensure all connected ports are in "no shutdown" (UP) state and establish a successful ping. | Passed | Sandbox check |

## Result

The lesson's check passed on this snapshot:

> All active links are operational.

## What I did

Built from an empty canvas: 3 devices and 2 cables.

- PC-1 (PC): 192.168.1.11 255.255.255.0
- PC-2 (PC): 192.168.1.10 255.255.255.0
- Switch-1 (SWITCH): [running-config](configs/Switch-1.txt)

- Cabled PC-2 Eth0 to Switch-1 Fa0/1
- Cabled PC-1 Eth0 to Switch-1 Fa0/2

## Topology

![Topology diagram](topology.svg)

## Addressing

| Device | Interface | Address | Mask | Mode | Gateway |
|---|---|---|---|---|---|
| PC-1 | Eth0 | 192.168.1.11/24 | 255.255.255.0 | VLAN 1 |  |
| PC-2 | Eth0 | 192.168.1.10/24 | 255.255.255.0 | VLAN 1 |  |

## Device configurations

Running-configs as `show running-config` prints them in the BuildTheNet sandbox. Passwords, secrets, keys and SNMP communities are replaced with `<removed>`.

- [Switch-1](configs/Switch-1.txt)

---

Built on [BuildTheNet](https://www.buildthenet.io/sandbox)
