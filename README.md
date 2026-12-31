[Completion summary and commands](COMPLETION.md)

# Sandbox lesson 6: Switch Virtual Interface (SVI) Management

_Level: Beginner — BuildTheNet 3D Sandbox_

**Status: Verified.** Completed on 2026-12-31; every requirement was machine-checked against the network built in BuildTheNet and passed.

Snapshot taken 2026-12-31. Built in a simulation — no physical or production equipment was involved.

## Scenario

A Layer 2 switch has no IP address on its ports. To manage it remotely you give an address to a switch virtual interface (SVI) for the management VLAN, here VLAN 1.

## Objective

Deploy 1 Switch and 1 PC. On the switch run "interface vlan 1", "ip address 192.168.1.250 255.255.255.0" and "no shutdown". Address the PC 192.168.1.10/24, cable it to an access port, and ping the switch from the PC.

## Checks

| # | Check | Status | Checked by |
|---|---|---|---|
| 1 | Deploy 1 Switch and 1 PC. On the switch run "interface vlan 1", "ip address 192.168.1.250 255.255.255.0" and "no shutdown". Address the PC 192.168.1.10/24, cable it to an access port, and ping the switch from the PC. | Passed | Sandbox check |

## Result

The lesson's check passed on this snapshot:

> The switch answers on its VLAN 1 SVI and can now be managed remotely.

## What I did

Built from an empty canvas: 2 devices and 1 cable.

- Switch-1 (SWITCH): [running-config](configs/Switch-1.txt)
- PC-1 (PC): 192.168.1.1 255.255.255.0, gateway 192.168.1.2

- Cabled PC-1 Eth0 to Switch-1 Fa0/1

## Topology

![Topology diagram](topology.svg)

## Addressing

| Device | Interface | Address | Mask | Mode | Gateway |
|---|---|---|---|---|---|
| Switch-1 | Vlan1 | 192.168.1.250/24 | 255.255.255.0 | routed |  |
| PC-1 | Eth0 | 192.168.1.1/24 | 255.255.255.0 | VLAN 1 | 192.168.1.2 |

## Device configurations

Running-configs as `show running-config` prints them in the BuildTheNet sandbox. <removed>

- [Switch-1](configs/Switch-1.txt)

---

Built on [BuildTheNet](https://www.buildthenet.io/sandbox)
