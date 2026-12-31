# Switch Virtual Interface (SVI) Management

BuildTheNet · Verified

The switch answers on its VLAN 1 SVI and can now be managed remotely.

## Objective

Deploy 1 Switch and 1 PC. On the switch run "interface vlan 1", "ip address 192.168.1.250 255.255.255.0" and "no shutdown". Address the PC 192.168.1.10/24, cable it to an access port, and ping the switch from the PC.

## Starting state

A Layer 2 switch has no IP address on its ports. To manage it remotely you give an address to a switch virtual interface (SVI) for the management VLAN, here VLAN 1.

## Commands and actions

    Switch-1> configure
    Switch-1> enable
    Switch-1# config t
    Switch-1(config)# interface vlan 1
    Switch-1(config-if)# ip address 192.168.1.250 255.255.255.0
    Switch-1(config-if)# no shutdown

## Final verified state

The switch answers on its VLAN 1 SVI and can now be managed remotely.

Skills practiced — Switching, IPv4, Vlan, ICMP, VLAN

2 day streak

https://www.buildthenet.io/sandbox
