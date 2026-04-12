# Commande pour examen : 


## Router : 
 ```console 
```

## SwL3_1 : 
```console 
enable
conf t
  hostname SWL3_1

  vlan 10
      name Pc1

  vlan 20
      name Pc2

  interface fa0/23
      switchport mode trunk

  interface fa0/24
      switchport mode trunk

  interface vlan 10
  ip address 192.168.10.1 255.255.255.0
  standby version 2
  standby 10 ip 192.168.10.254
  standby 10 priority 105
  standby 10 preempt
  standby 10 track g0/1 (interface connecter directement du SwL3_1 au router)
  ip helper-address 192.168.1.1

  interface vlan 20
  ip address 192.168.20.1 255.255.255.0
  standby version 2
  standby 20 ip 192.168.20.254
  standby 20 preempt
  ip helper-address 192.168.1.1 ( ip routeur)

  spanning-tree vlan 10 root primary
  spanning-tree vlan 20 root secondary
```


## SwL3_2 : 
```console 
enable
conf t
  hostname SWL3_2

  vlan 10
      name Pc1

  vlan 20
      name Pc2

  interface fa0/23
      switchport mode trunk

  interface fa0/24
      switchport mode trunk

interface vlan 10
  ip address 192.168.10.1 255.255.255.0
  standby version 2
  standby 10 ip 192.168.10.254
  standby 10 preempt
  ip helper-address 192.168.1.1 ( ip routeur)

interface vlan 20
  ip address 192.168.20.1 255.255.255.0
  standby version 2
  standby 20 ip 192.168.20.254
  standby 20 priority 105
  standby 20 preempt
  standby 20 track g0/1 (interface connecter directement du SwL3_2 au router)
  ip helper-address 192.168.1.1
```


## SwL2 : 
```console
enable
conf t
  hostname SWL2

  vlan 10
      name Pc1

  vlan 20
      name Pc2

  interface fa0/1
      switchport mode access
      switchport access vlan 10
      spanning-tree portfast

  interface fa0/2
      switchport mode access
      switchport access vlan 20
      spanning-tree portfast

  interface fa0/3
      switchport mode trunk

  interface fa0/4
      switchport mode trunk
```