# Práctica 1: Red jerárquica Chapin Red en Cisco Packet Tracer

**Curso:** Redes 2
**Nombre:** Eduardo Sebastian Gutierrez Felipe
**Carné:** 202300694  
**Archivo de la práctica:** [Proyecto1_202300694.pkt](Proyecto1/Proyecto1_202300694.pkt)

## 1. Objetivo y alcance

Se implementó una red jerárquica con switches multicapa, segmentación por VLAN, VLSM, EtherChannel, VTP, Rapid-PVST, enrutamiento OSPF, DHCP Relay y ACLs. La topología está organizada en un núcleo, un edificio izquierdo, un edificio derecho y un edificio de administración.

## 2. Captura y topología

El archivo editable de Packet Tracer contiene la captura gráfica real de la topología: [Proyecto1_202300694.pkt](Proyecto1/Proyecto1_202300694.pkt). La siguiente representación documenta visualmente los dispositivos y enlaces implementados.

![Topología de la red](img/topologia.png)


### Enlaces físicos

| Enlace | Interfaces | Tecnología |
|---|---|---|
| MS7-MS1 | MS7 Gi1/1/1 - MS1 Gi1/1/1 | Capa 3 |
| MS7-MS2 | MS7 Gi1/1/2 - MS2 Gi1/1/1 | Capa 3 |
| MS7-MS6 | MS7 Gi1/1/3 - MS6 Gi1/1/1 | Capa 3 |
| MS1-MS2 | MS1 Gi1/1/2 - MS2 Gi1/1/2 | Capa 3 |
| MS2-MS6 | MS2 Gi1/1/3 - MS6 Gi1/1/3 | Capa 3 |
| MS7-MS9 | Gi1/0/1-3 en ambos | Po1, LACP |
| MS7-MS8 | MS7 Gi1/0/4-6 - MS8 Gi1/0/1-3 | Po2, LACP |
| MS8-MS9 | Gi1/0/4-6 en ambos | Po3, LACP |
| MS8-SW2-IZQ | MS8 Gi1/0/7-8 - SW2 Fa0/1-2 | Po4, LACP |
| MS9-SW1-IZQ | MS9 Gi1/0/7-8 - SW1 Fa0/1-2 | Po5, LACP |
| MS2-MS3 | Gi1/0/1-3 en ambos | Po6, PAgP |
| MS3-MS4 | MS3 Gi1/0/4-6 - MS4 Gi1/0/1-3 | Po7, PAgP |
| MS4-MS5 | MS4 Gi1/0/4-5 - MS5 Gi1/0/1-2 | Po8, PAgP |
| MS5-SW1/SW2-DER | MS5 Gi1/0/3-4 - Fa0/1 | Troncal |

## 3. Direccionamiento y VLSM

### VLANs: `192.188.94.0/24`

| VLAN | Nombre | Subred | Hosts | Gateway | Broadcast | Máscara |
|---:|---|---|---|---|---|---|
| 10 | `VLAN_Naranja_EdificioIZQ_202300694` | `192.188.94.0/27` | `.1-.30` | `.1` | `.31` | `255.255.255.224` |
| 20 | `VLAN_Verde_EdificioIZQ_202300694` | `192.188.94.32/27` | `.33-.62` | `.33` | `.63` | `255.255.255.224` |
| 30 | `VLAN_Naranja_EdificioDER_202300694` | `192.188.94.64/27` | `.65-.94` | `.65` | `.95` | `255.255.255.224` |
| 40 | `VLAN_Verde_EdificioDER_202300694` | `192.188.94.96/27` | `.97-.126` | `.97` | `.127` | `255.255.255.224` |
| 99 | `VLAN_ADMIN_EdificioADMIN_202300694` | `192.188.94.128/28` | `.129-.142` | `.129` | `.143` | `255.255.255.240` |

### Enlaces del núcleo: `10.4.94.0/24`

| Enlace | Subred `/30` | IP 1 | IP 2 |
|---|---|---|---|
| MS1-MS7 | `10.4.94.0/30` | MS1 `.1` | MS7 `.2` |
| MS1-MS2 | `10.4.94.4/30` | MS1 `.5` | MS2 `.6` |
| MS7-MS2 | `10.4.94.8/30` | MS7 `.9` | MS2 `.10` |
| MS7-MS6 | `10.4.94.12/30` | MS7 `.13` | MS6 `.14` |
| MS2-MS6 | `10.4.94.16/30` | MS2 `.17` | MS6 `.18` |
| MS1-DHCP1 | `10.4.94.20/30` | MS1 `.21` | DHCP1 `.22` |
| MS1-DHCP2 | `10.4.94.24/30` | MS1 `.25` | DHCP2 `.26` |

## 4. VTP, STP y puertos de acceso

MS1 se configuró como VTP Server y el resto como clientes. Se utilizó el dominio `CHAPINRED`, contraseña `cisco123` y Rapid-PVST.

```text
! En MS1
enable
configure terminal
vtp domain CHAPINRED
vtp password cisco123
vtp mode server
vlan 10
 name VLAN_Naranja_EdificioIZQ_202300694
vlan 20
 name VLAN_Verde_EdificioIZQ_202300694
vlan 30
 name VLAN_Naranja_EdificioDER_202300694
vlan 40
 name VLAN_Verde_EdificioDER_202300694
vlan 99
 name VLAN_ADMIN_EdificioADMIN_202300694
exit
spanning-tree mode rapid-pvst
exit
write memory

! En MS2-MS9 y SW1/SW2 de ambos edificios
enable
configure terminal
vtp domain CHAPINRED
vtp password cisco123
vtp mode client
spanning-tree mode rapid-pvst
exit
write memory
```

```text
! MS6: PC-ADMIN
interface GigabitEthernet 1/0/1
 switchport mode access
 switchport access vlan 99
 spanning-tree portfast
exit

! SW1-IZQ y SW2-IZQ: Fa0/3 en VLAN 10, Fa0/4 en VLAN 20
interface FastEthernet 0/3
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
interface FastEthernet 0/4
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
exit

! SW1-DER y SW2-DER: Fa0/2 en VLAN 40, Fa0/3 en VLAN 30
interface FastEthernet 0/2
 switchport mode access
 switchport access vlan 40
 spanning-tree portfast
interface FastEthernet 0/3
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
exit
```

## 5. EtherChannel y troncales

Antes de convertir los enlaces del núcleo en interfaces de Capa 3, se configuraron temporalmente como troncales para permitir la sincronización de VTP:

```text
! MS1
interface range GigabitEthernet 1/1/1 - 2
 switchport mode trunk
exit

! MS6
interface range GigabitEthernet 1/1/1 , GigabitEthernet 1/1/3
 switchport mode trunk
exit
```

```text
! LACP: MS7
interface range GigabitEthernet 1/0/1 - 3
 channel-group 1 mode active
interface range GigabitEthernet 1/0/4 - 6
 channel-group 2 mode active
interface Port-channel 1
 switchport mode trunk
interface Port-channel 2
 switchport mode trunk
interface GigabitEthernet 1/1/1
 switchport mode trunk
interface range GigabitEthernet 1/1/2 - 3
 switchport mode trunk
exit

! LACP: MS8
interface range GigabitEthernet 1/0/1 - 3
 channel-group 2 mode active
interface range GigabitEthernet 1/0/4 - 6
 channel-group 3 mode active
interface range GigabitEthernet 1/0/7 - 8
 channel-group 4 mode active
interface Port-channel 2
 switchport mode trunk
interface Port-channel 3
 switchport mode trunk
interface Port-channel 4
 switchport mode trunk
exit

! LACP: MS9
interface range GigabitEthernet 1/0/1 - 3
 channel-group 1 mode active
interface range GigabitEthernet 1/0/4 - 6
 channel-group 3 mode active
interface range GigabitEthernet 1/0/7 - 8
 channel-group 5 mode active
interface Port-channel 1
 switchport mode trunk
interface Port-channel 3
 switchport mode trunk
interface Port-channel 5
 switchport mode trunk
exit

! LACP: SW1-IZQ y SW2-IZQ
interface range FastEthernet 0/1 - 2
 channel-group 5 mode active
interface Port-channel 5
 switchport mode trunk
exit
interface range FastEthernet 0/1 - 2
 channel-group 4 mode active
interface Port-channel 4
 switchport mode trunk
exit
```

```text
! PAgP: MS2
interface range GigabitEthernet 1/0/1 - 3
 channel-group 6 mode desirable
interface Port-channel 6
 switchport mode trunk
interface range GigabitEthernet 1/1/1 - 3
 switchport mode trunk
exit

! PAgP: MS3
interface range GigabitEthernet 1/0/1 - 3
 channel-group 6 mode desirable
interface range GigabitEthernet 1/0/4 - 6
 channel-group 7 mode desirable
interface Port-channel 6
 switchport mode trunk
interface Port-channel 7
 switchport mode trunk
exit

! PAgP: MS4
interface range GigabitEthernet 1/0/1 - 3
 channel-group 7 mode desirable
interface range GigabitEthernet 1/0/4 - 5
 channel-group 8 mode desirable
interface Port-channel 7
 switchport mode trunk
interface Port-channel 8
 switchport mode trunk
exit

! PAgP: MS5
interface range GigabitEthernet 1/0/1 - 2
 channel-group 8 mode desirable
interface Port-channel 8
 switchport mode trunk
interface range GigabitEthernet 1/0/3 - 4
 switchport mode trunk
exit

! SW1-DER y SW2-DER
interface FastEthernet 0/1
 switchport mode trunk
exit
```

## 6. Capa 3, SVIs y OSPF

Se habilitó `ip routing`, se convirtieron los enlaces del núcleo en interfaces de Capa 3 con `no switchport` y se configuró OSPF proceso 1 en área 0.

```text
! MS1
ip routing
interface GigabitEthernet 1/1/1
 no switchport
 ip address 10.4.94.1 255.255.255.252
 no shutdown
interface GigabitEthernet 1/1/2
 no switchport
 ip address 10.4.94.5 255.255.255.252
 no shutdown
router ospf 1
 network 10.4.94.0 0.0.0.3 area 0
 network 10.4.94.4 0.0.0.3 area 0
exit

! MS7
ip routing
interface GigabitEthernet 1/1/1
 no switchport
 ip address 10.4.94.2 255.255.255.252
interface GigabitEthernet 1/1/2
 no switchport
 ip address 10.4.94.9 255.255.255.252
interface GigabitEthernet 1/1/3
 no switchport
 ip address 10.4.94.13 255.255.255.252
interface vlan 10
 ip address 192.188.94.1 255.255.255.224
 no shutdown
interface vlan 20
 ip address 192.188.94.33 255.255.255.224
 no shutdown
router ospf 1
 network 10.4.94.0 0.0.0.3 area 0
 network 10.4.94.8 0.0.0.3 area 0
 network 10.4.94.12 0.0.0.3 area 0
 network 192.188.94.0 0.0.0.31 area 0
 network 192.188.94.32 0.0.0.31 area 0
exit

! MS2
ip routing
interface GigabitEthernet 1/1/1
 no switchport
 ip address 10.4.94.10 255.255.255.252
interface GigabitEthernet 1/1/2
 no switchport
 ip address 10.4.94.6 255.255.255.252
interface GigabitEthernet 1/1/3
 no switchport
 ip address 10.4.94.17 255.255.255.252
interface vlan 30
 ip address 192.188.94.65 255.255.255.224
 no shutdown
interface vlan 40
 ip address 192.188.94.97 255.255.255.224
 no shutdown
router ospf 1
 network 10.4.94.4 0.0.0.3 area 0
 network 10.4.94.8 0.0.0.3 area 0
 network 10.4.94.16 0.0.0.3 area 0
 network 192.188.94.64 0.0.0.31 area 0
 network 192.188.94.96 0.0.0.31 area 0
exit

! MS6
ip routing
interface GigabitEthernet 1/1/1
 no switchport
 ip address 10.4.94.14 255.255.255.252
interface GigabitEthernet 1/1/3
 no switchport
 ip address 10.4.94.18 255.255.255.252
interface vlan 99
 ip address 192.188.94.129 255.255.255.240
 no shutdown
router ospf 1
 network 10.4.94.12 0.0.0.3 area 0
 network 10.4.94.16 0.0.0.3 area 0
 network 192.188.94.128 0.0.0.15 area 0
exit
write memory
```

En MS1 también se configuraron los enlaces enrutados a los servidores:

```text
interface GigabitEthernet 1/0/1
 no switchport
 ip address 10.4.94.21 255.255.255.252
 no shutdown
interface GigabitEthernet 1/0/2
 no switchport
 ip address 10.4.94.25 255.255.255.252
 no shutdown
router ospf 1
 network 10.4.94.20 0.0.0.3 area 0
 network 10.4.94.24 0.0.0.3 area 0
exit
write memory
```

## 7. DHCP y DHCP Relay

La configuración gráfica de los servidores fue:

| Servidor | IP | Máscara | Gateway |
|---|---|---|---|
| DHCP1 | `10.4.94.22` | `255.255.255.252` | `10.4.94.21` |
| DHCP2 | `10.4.94.26` | `255.255.255.252` | `10.4.94.25` |

En **Desktop > IP Configuration** se asignaron esas direcciones. En **Services > DHCP** se activó el servicio y se crearon estos pools:

| Servidor | Pool | Gateway | Start IP | Máscara | Usuarios |
|---|---|---|---|---|---:|
| DHCP1 | `POOL_NARANJA_IZQ` | `192.188.94.1` | `192.188.94.2` | `/27` | 29 |
| DHCP1 | `POOL_VERDE_IZQ` | `192.188.94.33` | `192.188.94.34` | `/27` | 29 |
| DHCP1 | `POOL_ADMIN` | `192.188.94.129` | `192.188.94.130` | `/28` | 13 |
| DHCP2 | `POOL_NARANJA_DER` | `192.188.94.65` | `192.188.94.66` | `/27` | 29 |
| DHCP2 | `POOL_VERDE_DER` | `192.188.94.97` | `192.188.94.98` | `/27` | 29 |

```text
! MS7
interface vlan 10
 ip helper-address 10.4.94.22
interface vlan 20
 ip helper-address 10.4.94.22
exit

! MS2
interface vlan 30
 ip helper-address 10.4.94.26
interface vlan 40
 ip helper-address 10.4.94.26
exit

! MS6
interface vlan 99
 ip helper-address 10.4.94.22
exit
write memory
```

La prueba se realizó cambiando cada equipo final a **Desktop > IP Configuration > DHCP**. La dirección asignada debía pertenecer al rango de su VLAN y usar como gateway la SVI correspondiente.

## 8. ACLs y política de seguridad

Las VLANs Naranja no pueden iniciar tráfico hacia las VLANs Verdes, ni las VLANs Verdes hacia las Naranja. La VLAN de Administración puede iniciar conexiones hacia las demás; las demás VLANs solo pueden enviar respuestas TCP establecidas o respuestas ICMP hacia Administración.

```text
! Aplicar en MS7 y MS2
ip access-list extended ACL_NARANJA
 remark Permitir respuestas hacia VLAN ADMIN
 permit tcp any 192.188.94.128 0.0.0.15 established
 permit icmp any 192.188.94.128 0.0.0.15 echo-reply
 deny ip any 192.188.94.128 0.0.0.15
 deny ip any 192.188.94.32 0.0.0.31
 deny ip any 192.188.94.96 0.0.0.31
 permit ip any any
exit

ip access-list extended ACL_VERDE
 remark Permitir respuestas hacia VLAN ADMIN
 permit tcp any 192.188.94.128 0.0.0.15 established
 permit icmp any 192.188.94.128 0.0.0.15 echo-reply
 deny ip any 192.188.94.128 0.0.0.15
 deny ip any 192.188.94.0 0.0.0.31
 deny ip any 192.188.94.64 0.0.0.31
 permit ip any any
exit

! En MS7
interface vlan 10
 ip access-group ACL_NARANJA in
interface vlan 20
 ip access-group ACL_VERDE in
exit

! En MS2
interface vlan 30
 ip access-group ACL_NARANJA in
interface vlan 40
 ip access-group ACL_VERDE in
exit
write memory
```

## 9. Verificación

```text
show vlan brief
show vtp status
show interfaces trunk
show etherchannel summary
show spanning-tree
show ip interface brief
show ip route
show ip ospf neighbor
show ip ospf interface brief
show access-lists
show running-config
```

La práctica queda validada cuando las VLANs están activas, los Port-channels aparecen en estado `P`, los vecinos OSPF alcanzan estado `FULL`, las redes aparecen en la tabla de rutas, los hosts reciben DHCP y las ACLs permiten o bloquean el tráfico según la política definida.