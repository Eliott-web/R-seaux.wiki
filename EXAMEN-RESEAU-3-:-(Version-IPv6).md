## RT-01 :
```js
Router> enable
Router# configure terminal

RT-01(config)# hostname RT-01
RT-01(config)# ipv6 unicast-routing
RT-01(config)# ip domain-name formation.lab

RT-01(config)# line con 0
RT-01(config-line)# no logging console
RT-01(config-line)# exit

RT-01(config)# interface g0/1
RT-01(config-if)# ipv6 address 2001:DB8:0:100::2/64
RT-01(config-if)# no shutdown
RT-01(config-if)# exit

RT-01(config)# interface range f0/0/1 - 2
RT-01(config-if-range)# switchport mode access
RT-01(config-if-range)# switchport access vlan 1
RT-01(config-if-range)# no shutdown
RT-01(config-if-range)# exit

RT-01(config)# interface vlan 1
RT-01(config-if)# ipv6 address 2001:DB8:0:1::FE/64
RT-01(config-if)# ipv6 ospf 1 area 0
RT-01(config-if)# no shutdown
RT-01(config-if)# exit

RT-01(config)# ipv6 route ::/0 2001:DB8:0:100::1

RT-01(config)# ipv6 router ospf 1
RT-01(config-rtr)# router-id 1.1.1.1
RT-01(config-rtr)# default-information originate
RT-01(config-rtr)# exit
```

## Vérifications RT-01
```js
RT-01# show ipv6 interface brief
RT-01# show ipv6 route
RT-01# show ipv6 ospf neighbor
RT-01# show ipv6 ospf interface brief
```


## CSW-01 :
```js
Switch> enable
Switch# configure terminal

CSW-01(config)# hostname CSW-01
CSW-01(config)# ipv6 unicast-routing
CSW-01(config)# ip domain-name formation.lab

CSW-01(config)# line con 0
CSW-01(config-line)# no logging console
CSW-01(config-line)# exit

CSW-01(config)# vtp domain formation.lab
CSW-01(config)# vtp version 2
CSW-01(config)# vtp password cisco
CSW-01(config)# vtp mode server

CSW-01(config)# vlan 10
CSW-01(config-vlan)# name IT
CSW-01(config-vlan)# exit

CSW-01(config)# vlan 20
CSW-01(config-vlan)# name SERVER
CSW-01(config-vlan)# exit

CSW-01(config)# vlan 30
CSW-01(config-vlan)# name PRINTER
CSW-01(config-vlan)# exit

CSW-01(config)# vlan 40
CSW-01(config-vlan)# name PROD
CSW-01(config-vlan)# exit

CSW-01(config)# interface g1/0/24
CSW-01(config-if)# no switchport
CSW-01(config-if)# ipv6 address 2001:DB8:0:1::251/64
CSW-01(config-if)# ipv6 ospf 1 area 0
CSW-01(config-if)# no shutdown
CSW-01(config-if)# exit

CSW-01(config)# interface g1/0/24
CSW-01(config-if)# no switchport
CSW-01(config-if)# ipv6 address 2001:DB8:0:1::251/64
CSW-01(config-if)# ipv6 ospf 1 area 0
CSW-01(config-if)# no shutdown
CSW-01(config-if)# exit

CSW-01(config)# interface range g1/0/1-2, g1/0/9
CSW-01(config-if-range)# switchport mode trunk
CSW-01(config-if-range)# switchport trunk native vlan 10
CSW-01(config-if-range)# exit

CSW-01(config)# interface range g1/0/11-12
CSW-01(config-if-range)# channel-protocol lacp
CSW-01(config-if-range)# channel-group 1 mode active
CSW-01(config-if-range)# exit

CSW-01(config)# interface port-channel 1
CSW-01(config-if)# switchport mode trunk
CSW-01(config-if)# switchport trunk native vlan 10
CSW-01(config-if)# exit

CSW-01(config)# spanning-tree mode rapid-pvst

CSW-01(config)# spanning-tree vlan 1,10,20 root primary

CSW-01(config)# spanning-tree vlan 30,40 root secondary

CSW-01(config)# ipv6 router ospf 1
CSW-01(config-rtr)# router-id 2.2.2.2
CSW-01(config-rtr)# exit

CSW-01(config)# interface vlan 10
CSW-01(config-if)# ipv6 address 2001:DB8:0:10::251/64
CSW-01(config-if)# ipv6 ospf 1 area 0
CSW-01(config-if)# standby version 2
CSW-01(config-if)# standby 10 ipv6 2001:DB8:0:10::254
CSW-01(config-if)# standby 10 priority 105
CSW-01(config-if)# standby 10 preempt
CSW-01(config-if)# standby 10 track g1/0/24
CSW-01(config-if)# no shutdown
CSW-01(config-if)# exit

CSW-01(config)# interface vlan 20
CSW-01(config-if)# ipv6 address 2001:DB8:0:20::251/64
CSW-01(config-if)# ipv6 ospf 1 area 0
CSW-01(config-if)# standby version 2
CSW-01(config-if)# standby 20 ipv6 2001:DB8:0:20::254
CSW-01(config-if)# standby 20 priority 105
CSW-01(config-if)# standby 20 preempt
CSW-01(config-if)# standby 20 track g1/0/24
CSW-01(config-if)# no shutdown
CSW-01(config-if)# exit

CSW-01(config)# interface vlan 30
CSW-01(config-if)# ipv6 address 2001:DB8:0:30::251/64
CSW-01(config-if)# ipv6 ospf 1 area 0
CSW-01(config-if)# standby version 2
CSW-01(config-if)# standby 30 ipv6 2001:DB8:0:30::254
CSW-01(config-if)# standby 30 priority 100
CSW-01(config-if)# no shutdown
CSW-01(config-if)# exit

CSW-01(config)# interface vlan 40
CSW-01(config-if)# ipv6 address 2001:DB8:0:40::251/64
CSW-01(config-if)# ipv6 ospf 1 area 0
CSW-01(config-if)# standby version 2
CSW-01(config-if)# standby 40 ipv6 2001:DB8:0:40::254
CSW-01(config-if)# standby 40 priority 100
CSW-01(config-if)# no shutdown
CSW-01(config-if)# exit
```

## Vérifications CSW-01
```js
CSW-01# show ipv6 interface brief
CSW-01# show ipv6 route
CSW-01# show ipv6 ospf neighbor
CSW-01# show standby
CSW-01# show etherchannel summary
CSW-01# show interfaces trunk
CSW-01# show spanning-tree
```


## CSW-02 :
```js
Switch> enable
Switch# configure terminal

CSW-02(config)# hostname CSW-02
CSW-02(config)# ipv6 unicast-routing
CSW-02(config)# ip domain-name formation.lab

CSW-02(config)# line con 0
CSW-02(config-line)# no logging console
CSW-02(config-line)# exit

CSW-02(config)# vtp domain formation.lab
CSW-02(config)# vtp version 2
CSW-02(config)# vtp password cisco
CSW-02(config)# vtp mode client

CSW-02(config)# interface g1/0/24
CSW-02(config-if)# no switchport
CSW-02(config-if)# ipv6 address 2001:DB8:0:1::252/64
CSW-02(config-if)# ipv6 ospf 1 area 0
CSW-02(config-if)# no shutdown
CSW-02(config-if)# exit

CSW-02(config)# interface range g1/0/1-2, g1/0/9
CSW-02(config-if-range)# switchport mode trunk
CSW-02(config-if-range)# switchport trunk native vlan 10
CSW-02(config-if-range)# exit

CSW-02(config)# interface range g1/0/11-12
CSW-02(config-if-range)# channel-protocol lacp
CSW-02(config-if-range)# channel-group 1 mode active
CSW-02(config-if-range)# exit

CSW-02(config)# interface port-channel 1
CSW-02(config-if)# switchport mode trunk
CSW-02(config-if)# switchport trunk native vlan 10
CSW-02(config-if)# exit

CSW-02(config)# spanning-tree mode rapid-pvst

CSW-02(config)# spanning-tree vlan 1,10,20 root secondary

CSW-02(config)# spanning-tree vlan 30,40 root primary

CSW-02(config)# ipv6 router ospf 1
CSW-02(config-rtr)# router-id 3.3.3.3
CSW-02(config-rtr)# exit

CSW-02(config)# interface vlan 10
CSW-02(config-if)# ipv6 address 2001:DB8:0:10::252/64
CSW-02(config-if)# ipv6 ospf 1 area 0
CSW-02(config-if)# standby version 2
CSW-02(config-if)# standby 10 ipv6 2001:DB8:0:10::254
CSW-02(config-if)# standby 10 priority 100
CSW-02(config-if)# no shutdown
CSW-02(config-if)# exit

CSW-02(config)# interface vlan 20
CSW-02(config-if)# ipv6 address 2001:DB8:0:20::252/64
CSW-02(config-if)# ipv6 ospf 1 area 0
CSW-02(config-if)# standby version 2
CSW-02(config-if)# standby 20 ipv6 2001:DB8:0:20::254
CSW-02(config-if)# standby 20 priority 100
CSW-02(config-if)# no shutdown
CSW-02(config-if)# exit

CSW-02(config)# interface vlan 30
CSW-02(config-if)# ipv6 address 2001:DB8:0:30::252/64
CSW-02(config-if)# ipv6 ospf 1 area 0
CSW-02(config-if)# standby version 2
CSW-02(config-if)# standby 30 ipv6 2001:DB8:0:30::254
CSW-02(config-if)# standby 30 priority 105
CSW-02(config-if)# standby 30 preempt
CSW-02(config-if)# standby 30 track g1/0/24
CSW-02(config-if)# no shutdown
CSW-02(config-if)# exit

CSW-02(config)# interface vlan 40
CSW-02(config-if)# ipv6 address 2001:DB8:0:40::252/64
CSW-02(config-if)# ipv6 ospf 1 area 0
CSW-02(config-if)# standby version 2
CSW-02(config-if)# standby 40 ipv6 2001:DB8:0:40::254
CSW-02(config-if)# standby 40 priority 105
CSW-02(config-if)# standby 40 preempt
CSW-02(config-if)# standby 40 track g1/0/24
CSW-02(config-if)# no shutdown
CSW-02(config-if)# exit
```

## Vérifications CSW-02
```js
CSW-02# show ipv6 interface brief
CSW-02# show ipv6 route
CSW-02# show ipv6 ospf neighbor
CSW-02# show standby
CSW-02# show etherchannel summary
CSW-02# show interfaces trunk
CSW-02# show spanning-tree
```


## SW-01 :
```js
Switch> enable
Switch# configure terminal

SW-01(config)# hostname SW-01
SW-01(config)# ip domain-name formation.lab

SW-01(config)# line con 0
SW-01(config-line)# no logging console
SW-01(config-line)# exit

SW-01(config)# vtp domain formation.lab
SW-01(config)# vtp version 2
SW-01(config)# vtp password cisco
SW-01(config)# vtp mode client

SW-01(config)# interface range g0/1-2
SW-01(config-if-range)# switchport mode trunk
SW-01(config-if-range)# switchport trunk native vlan 10
SW-01(config-if-range)# exit

SW-01(config)# interface f0/23
SW-01(config-if)# switchport mode access
SW-01(config-if)# switchport access vlan 30
SW-01(config-if)# exit

SW-01(config)# interface f0/2
SW-01(config-if)# switchport mode access
SW-01(config-if)# switchport access vlan 40
SW-01(config-if)# exit

SW-01(config)# interface f0/24
SW-01(config-if)# switchport mode trunk
SW-01(config-if)# switchport trunk native vlan 10
SW-01(config-if)# exit

SW-01(config)# interface vlan 10
SW-01(config-if)# ipv6 address 2001:DB8:0:10::241/64
SW-01(config-if)# no shutdown
SW-01(config-if)# exit

SW-01(config)# ipv6 default-gateway 2001:DB8:0:10::254
```

## Vérifications SW-01
```js
SW-01# show vlan brief
SW-01# show interfaces trunk
SW-01# show vtp status
SW-01# show ipv6 interface brief
```


## SW-02 :
```js
Switch> enable
Switch# configure terminal

SW-02(config)# hostname SW-02
SW-02(config)# ip domain-name formation.lab

SW-02(config)# line con 0
SW-02(config-line)# no logging console
SW-02(config-line)# exit

SW-02(config)# vtp domain formation.lab
SW-02(config)# vtp version 2
SW-02(config)# vtp password cisco
SW-02(config)# vtp mode client

SW-02(config)# interface range g0/1-2
SW-02(config-if-range)# switchport mode trunk
SW-02(config-if-range)# switchport trunk native vlan 10
SW-02(config-if-range)# exit

SW-02(config)# interface f0/2
SW-02(config-if)# switchport mode access
SW-02(config-if)# switchport access vlan 40
SW-02(config-if)# exit

SW-02(config)# interface f0/23
SW-02(config-if)# switchport mode access
SW-02(config-if)# switchport access vlan 30
SW-02(config-if)# exit

SW-02(config)# interface f0/24
SW-02(config-if)# switchport mode trunk
SW-02(config-if)# switchport trunk native vlan 10
SW-02(config-if)# exit

SW-02(config)# interface vlan 10
SW-02(config-if)# ipv6 address 2001:DB8:0:10::242/64
SW-02(config-if)# no shutdown
SW-02(config-if)# exit

SW-02(config)# ipv6 default-gateway 2001:DB8:0:10::254
```

## Vérifications SW-02
```js
SW-02# show vlan brief
SW-02# show interfaces trunk
SW-02# show vtp status
SW-02# show ipv6 interface brief
```


## SW-09 :
```js
Switch> enable
Switch# configure terminal

SW-09(config)# hostname SW-09
SW-09(config)# ip domain-name formation.lab

SW-09(config)# line con 0
SW-09(config-line)# no logging console
SW-09(config-line)# exit

SW-09(config)# vtp domain formation.lab
SW-09(config)# vtp version 2
SW-09(config)# vtp password cisco
SW-09(config)# vtp mode client

SW-09(config)# interface range g0/1-2
SW-09(config-if-range)# switchport mode trunk
SW-09(config-if-range)# switchport trunk native vlan 10
SW-09(config-if-range)# exit

SW-09(config)# interface f0/11
SW-09(config-if)# switchport mode access
SW-09(config-if)# switchport access vlan 20
SW-09(config-if)# exit

SW-09(config)# interface f0/1
SW-09(config-if)# switchport mode access
SW-09(config-if)# switchport access vlan 10
SW-09(config-if)# exit

SW-09(config)# interface f0/24
SW-09(config-if)# switchport mode access
SW-09(config-if)# switchport access vlan 10
SW-09(config-if)# exit

SW-09(config)# interface vlan 10
SW-09(config-if)# ipv6 address 2001:DB8:0:10::249/64
SW-09(config-if)# no shutdown
SW-09(config-if)# exit

SW-09(config)# ipv6 default-gateway 2001:DB8:0:10::254
```

## Vérifications SW-09
```js
SW-09# show vlan brief
SW-09# show interfaces trunk
SW-09# show vtp status
SW-09# show ipv6 interface brief
```


## SRV-01 :
```js
SRV-01 --> Desktop --> IP Configuration

IPv6 Address:
2001:DB8:0:20::11

Prefix Length:
64

Default Gateway:
2001:DB8:0:20::254

DNS Server:
2001:DB8:0:20::11


Services --> DNS --> ON

Name:
www.formation.lab

Address:
2001:DB8:0:20::11
```