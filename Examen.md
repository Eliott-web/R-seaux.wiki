# EXAMEN RESEAU 3 :

## RT-01 :
```js
	Router> enable
	Router# conf t
	RT-01(config)# hostname RT-01
	RT-01(config)# ip domain-name formation.lab
	RT-01(config)# int g0/1
	RT-01(config-if)# ip add dhcp
	RT-01(config-if)# no shutdown
	RT-01(config-if)# ip nat outside
	RT-01(config-if)# exit
	RT-01(config)# int vlan 1
	RT-01(config-if)# ip add 10.1.0.254 255.255.255.248
	RT-01(config-if)# ip nat inside
	RT-01(config-if)# no shutdown
	RT-01(config-if)# exit
	RT-01(config)# ip access-list standard nat_acl
	RT-01(config-std-nacl)# permit 10.1.0.0 0.0.255.255
	RT-01(config-std-nacl)# exit
	RT-01(config)# ip nat inside source list nat_acl interface g0/1 overload
	RT-01(config)# router ospf 1
	RT-01(config-router)# network 10.1.0.248 0.0.0.7 area 0
	RT-01(config-router)# default-information originate
	RT-01(config-router)# exit
```

TEST DE CONNECTION :  
<img width="655" height="423" alt="capture1" src="https://github.com/user-attachments/assets/a89b58d9-97f8-4d69-9266-9c3eefe16965" />

## CSW-01 :
```js
	Switch> enable
	Switch# conf t
	CSW-01(config)# hostname CSW-01
	CSW-01(config)# ip domain-name formation.lab
	CSW-01(config)# ip routing
	CSW-01(config)# vtp domain formation
	CSW-01(config)# vtp version 2
	CSW-01(config)# vtp password cisco
	CSW-01(config)# vlan 10
	CSW-01(config-vlan)# name IT
	CSW-01(config-vlan)# exit
	CSW-01(config)# vlan 20
	CSW-01(config-vlan)# name SERVER
	CSW-01(config-vlan)# vlan 30
	CSW-01(config-vlan)# name PRINTER
	CSW-01(config-vlan)# vlan 40
	CSW-01(config-vlan)# name PROD
	CSW-01(config-vlan)# exit
	CSW-01(config)# int g1/0/24
	CSW-01(config-if)# no switchport
	CSW-01(config-if)# ip add 10.1.0.251 255.255.255.248
	CSW-01(config-if)# no shutdown
	CSW-01(config-if)# exit
	CSW-01(config)# int range g1/0/1-2
	CSW-01(config-if-range)# switchport mode trunk
	CSW-01(config-if-range)# exit
	CSW-01(config)# int g1/0/9
	CSW-01(config-if)# switchport mode trunk
	CSW-01(config-if)# exit
	CSW-01(config)# int range g1/0/11-12
	CSW-01(config-if-range)# channel-protocol lacp
	CSW-01(config-if-range)# channel-group 1 mode active
	CSW-01(config-if-range)# exit
	CSW-01(config)# int port-channel 1
	CSW-01(config-if)# switchport mode trunk
	CSW-01(config-if)# switchport trunk native vlan 1
	CSW-01(config-if)# exit
	CSW-01(config)# spanning-tree vlan 1,10,20 root primary
	CSW-01(config)# spanning-tree vlan 30,40 root secondary
	CSW-01(config)# spanning-tree mode rapid-pvst
	CSW-01(config)# router ospf 1
	CSW-01(config-router)# network 10.1.0.0 0.0.255.255 area 0
	CSW-01(config-router)# exit
	CSW-01(config)# int vlan 10
	CSW-01(config-if)# ip add 10.1.10.251 255.255.255.0
	CSW-01(config-if)# ip helper-address 10.1.20.11
	CSW-01(config-if)# standby version 2
	CSW-01(config-if)# standby 10 ip 10.1.10.254
	CSW-01(config-if)# standby 10 priority 105
	CSW-01(config-if)# standby 10 preempt
	CSW-01(config-if)# standby 10 track g1/0/24
	CSW-01(config-if)# exit
	CSW-01(config)# int vlan 20
	CSW-01(config-if)# ip add 10.1.20.251 255.255.255.0
	CSW-01(config-if)# ip helper-address 10.1.20.11
	CSW-01(config-if)# standby version 2
	CSW-01(config-if)# standby 20 ip 10.1.20.254
	CSW-01(config-if)# standby 20 priority 105
	CSW-01(config-if)# standby 20 preempt
	CSW-01(config-if)# standby 20 track g1/0/24
	CSW-01(config-if)# exit
	CSW-01(config)# int vlan 30
	CSW-01(config-if)# ip add 10.1.30.251 255.255.255.0
	CSW-01(config-if)# ip helper-address 10.1.20.11
	CSW-01(config-if)# standby version 2
	CSW-01(config-if)# standby 30 ip 10.1.30.254
	CSW-01(config-if)# standby 30 priority 100
	CSW-01(config-if)# exit
	CSW-01(config)# int vlan 40
	CSW-01(config-if)# ip add 10.1.40.251 255.255.255.0
	CSW-01(config-if)# ip helper-address 10.1.20.11
	CSW-01(config-if)# standby version 2
	CSW-01(config-if)# standby 40 ip 10.1.40.254
	CSW-01(config-if)# standby 40 priority 100
	CSW-01(config-if)# exit
```

	TEST DE CONNECTION :
		ping 1.1.1.1
	
## CSW-02 :
```js
	Switch> enable
	Switch# conf t
	CSW-02(config)# hostname CSW-02
	CSW-02(config)# ip domain-name formation.lab
	CSW-02(config)# ip routing
	CSW-02(config)# vtp domain formation
	CSW-02(config)# vtp version 2
	CSW-02(config)# vtp password cisco
	CSW-02(config)# vtp mode client
	CSW-02(config)# int g1/0/24
	CSW-02(config-if)# no switchport
	CSW-02(config-if)# ip add 10.1.0.252 255.255.255.248
	CSW-02(config-if)# no shutdown
	CSW-02(config-if)# exit
	CSW-02(config-if)# int range g1/0/1-2
	CSW-02(config-if-range)# switchport mode trunk
	CSW-02(config-if-range)# int g1/0/9
	CSW-02(config-if-range)# switchport mode trunk
	CSW-02(config-if-range)# exit
	CSW-02(config)# int range g1/0/11-12
	CSW-02(config-if-range)# channel-protocol lacp
	CSW-02(config-if-range)# channel-group 1 mode active
	CSW-02(config-if-range)# exit
	CSW-02(config)# int port-channel 1
	CSW-02(config-if)# switchport mode trunk
	CSW-02(config-if)# switchport trunk native vlan 1
	CSW-02(config-if)# exit
	CSW-02(config)# spanning-tree vlan 1,10,20 root secondary
	CSW-02(config)# spanning-tree vlan 30,40 root primary
	CSW-02(config)# spanning-tree mode rapid-pvst
	CSW-02(config)# router ospf 1
	CSW-02(config-router)# network 10.1.0.0 0.0.255.255 area 0
	CSW-02(config-router)# exit
	CSW-02(config)# int vlan 10
	CSW-02(config-if)# ip add 10.1.10.252 255.255.255.0
	CSW-02(config-if)# ip helper-address 10.1.20.11
	CSW-02(config-if)# standby version 2
	CSW-02(config-if)# standby 10 ip 10.1.10.254
	CSW-02(config-if)# standby 10 priority 100
	CSW-02(config-if)# exit
	CSW-02(config)# int vlan 20
	CSW-02(config-if)# ip add 10.1.20.252 255.255.255.0
	CSW-02(config-if)# ip helper-address 10.1.20.11
	CSW-02(config-if)# standby version 2
	CSW-02(config-if)# standby 20 ip 10.1.20.254
	CSW-02(config-if)# standby 20 priority 100
	CSW-02(config-if)# exit
	CSW-02(config)# int vlan 30
	CSW-02(config-if)# ip add 10.1.30.252 255.255.255.0
	CSW-02(config-if)# ip helper-address 10.1.20.11
	CSW-02(config-if)# standby version 2
	CSW-02(config-if)# standby 30 ip 10.1.30.254
	CSW-02(config-if)# standby 30 priority 105
	CSW-02(config-if)# standby 30 preempt
	CSW-02(config-if)# standby 30 track g1/0/24
	CSW-02(config-if)# exit
	CSW-02(config)# int vlan 40
	CSW-02(config-if)# ip add 10.1.40.252 255.255.255.0
	CSW-02(config-if)# ip helper-address 10.1.20.11
	CSW-02(config-if)# standby version 2
	CSW-02(config-if)# standby 40 ip 10.1.40.254
	CSW-02(config-if)# standby 40 priority 105
	CSW-02(config-if)# standby 40 preempt
	CSW-02(config-if)# standby 40 track g1/0/24
```
	
	TEST DE CONNECTION :
		ping 1.1.1.1

## SW-01 :
```js
	Switch> enable
	Switch# conf t
	SW-01(config)# hostname SW-01
	SW-01(config)# ip domain-name formation.lab
	SW-01(config)# vtp domain formation
	SW-01(config)# vtp version 2
	SW-01(config)# vtp password cisco
	SW-01(config)# vtp mode client
	SW-01(config)# int range g0/1-2
	SW-01(config-if-range)# switchport mode trunk
	SW-01(config-if-range)# exit
	SW-01(config)# int f0/23
	SW-01(config-if)# switchport mode access
	SW-01(config-if)# switchport access vlan 30
	SW-01(config-if)# exit
	SW-01(config)# int f0/2
	SW-01(config-if)# switchport mode access
	SW-01(config-if)# switchport access vlan 40
	SW-01(config-if)# exit
	SW-01(config)# int f0/24
	SW-01(config-if)# switchport mode trunk
	SW-01(config-if)# switchport trunk native vlan 10
	SW-01(config-if)# exit
	SW-01(config)# int vlan 10
	SW-01(config-if)# ip add 10.1.10.241 255.255.255.0
	SW-01(config-if)# exit
	SW-01(config)# ip default-gateway 10.1.10.254
```
	
## SW-02 :
```js
	Switch> enable
	Switch# conf t
	SW-02(config)# hostname SW-02
	SW-02(config)# ip domain-name formation.lab
	SW-02(config)# vtp domain formation
	SW-02(config)# vtp version 2
	SW-02(config)# vtp password cisco
	SW-02(config)# vtp mode client
	SW-02(config)# int range g0/1-2
	SW-02(config-if-range)# switchport mode trunk
	SW-02(config-if-range)# exit
	SW-02(config)# int f0/2
	SW-02(config-if)# switchport mode access
	SW-02(config-if)# switchport access vlan 40
	SW-02(config-if)# exit
	SW-02(config)# int f0/23
	SW-02(config-if)# switchport mode access
	SW-02(config-if)# switchport access vlan 30
	SW-02(config-if)# exit
	SW-02(config)# int f0/24
	SW-02(config-if)# switchport mode trunk
	SW-02(config-if)# switchport trunk native vlan 10
	SW-02(config-if)# exit
	SW-02(config)# int vlan 10
	SW-02(config-if)# ip add 10.1.10.242 255.255.255.0
	SW-02(config-if)# exit
	SW-02(config)# ip default-gateway 10.1.10.254
```
	
## SW-09 :
```js
	Switch> enable
	Switch# conf t
	SW-09(config)# hostname SW-09
	SW-09(config)# ip domain-name formation-lab
	SW-09(config)# vtp domain formation
	SW-09(config)# vtp version 2
	SW-09(config)# vtp password cisco
	SW-09(config)# vtp mode client
	SW-09(config)# int range g0/1-2
	SW-09(config-if-range)# switchport mode trunk
	SW-09(config-if-range)# exit
	SW-09(config)# int f0/11
	SW-09(config-if)# switchport mode access
	SW-09(config-if)# switchport access vlan 20
	SW-09(config-if)# exit
	SW-09(config)# int f0/1
	SW-09(config-if)# switchport mode access
	SW-09(config-if)# switchport access vlan 10
	SW-09(config-if)# exit
	SW-09(config)# int f0/24
	SW-09(config-if)# switchport mode access
	SW-09(config-if)# switchport access vlan 10
	SW-09(config-if)# exit
```