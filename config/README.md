# Device Configurations

This folder contains the raw running configurations and a command cheatsheet used to build the enterprise network.

## 1. Switch Configuration (2960)
### VLAN Creation & Port Assignment
```cisco
vlan 10
 name ADMIN
vlan 20
 name FINANCE
vlan 30
 name IT

interface range fastEthernet 0/1 - 2
 switchport mode access
 switchport access vlan 10
interface range fastEthernet 0/3 - 4
 switchport mode access
 switchport access vlan 20
interface range fastEthernet 0/5 - 6
 switchport mode access
 switchport access vlan 30
```

### Trunking to Router
```cisco
interface gigabitEthernet 0/1
 switchport mode trunk
```

## 2. Router Configuration (2911)
### Inter-VLAN Routing (Router-on-a-Stick)
```cisco
interface gigabitEthernet 0/0
 no shutdown
interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
interface gigabitEthernet 0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
```

### DHCP Pools
```cisco
ip dhcp excluded-address 192.168.10.1
ip dhcp excluded-address 192.168.20.1
ip dhcp excluded-address 192.168.30.1

ip dhcp pool ADMIN_POOL
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
ip dhcp pool FINANCE_POOL
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1
ip dhcp pool IT_POOL
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
```

### Security (ACL)
```cisco
access-list 100 deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
access-list 100 permit ip any any
interface gigabitEthernet 0/0.10
 ip access-group 100 in
```
