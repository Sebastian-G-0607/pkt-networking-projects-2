# Manual Técnico de Red

## Proyecto 2: Conectividad XXI

**Nombre:** Eduardo Sebastian Gutierrez Felipe

**Carné:** 202300694

**Curso:** Redes de Computadoras 2

---

## Contenido

1. Introducción
2. Descripción general de la solución
3. Diagrama de topología general
4. Interconexión BGP entre los ISPs
5. ISP 1: FibraNet GT
6. ISP 2: AndinaCom
7. ISP 3: MoonLink
8. Configuración de servidores y dispositivos finales
9. Justificación de las ACLs implementadas
10. Pruebas de comunicación
11. Conclusiones

---

## 1. Introducción

Este manual documenta el diseño, la implementación y la validación de una red compuesta por tres proveedores de servicio de Internet interconectados mediante fibra óptica. Cada ISP opera como un sistema autónomo independiente y se comunica con los demás a través de eBGP. Internamente, FibraNet GT y AndinaCom utilizan OSPF como protocolo de enrutamiento, mientras que MoonLink utiliza EIGRP.

El direccionamiento se resolvió con VLSM, de modo que cada departamento y cada enlace punto a punto recibiera un prefijo ajustado a su necesidad real. El documento reúne los diagramas de topología, las tablas de subneteo y direccionamiento, las configuraciones aplicadas en cada dispositivo, la justificación de las listas de control de acceso y los espacios destinados a las capturas de pantalla de las pruebas.

## 2. Descripción general de la solución

La red se compone de tres sistemas autónomos con las siguientes características.

| ISP | Topología interna | IGP | Bloque asignado |
|:---|:---|:---:|:---:|
| FibraNet GT | Árbol  | OSPF 1 | `172.16.14.0/24` |
| AndinaCom | Jerárquica | OSPF 1 | `172.16.24.0/24` |
| MoonLink | Hub and Spoke | EIGRP 10 | `172.16.32.0/24` |

Las decisiones de diseño principales son las siguientes.

- **BGP:** cada borde anuncia su bloque `/24` completo. Para que el comando `network` encuentre la ruta en la tabla de enrutamiento, cada borde mantiene una ruta estática hacia `Null0` que cubre ese bloque.
- **Redistribución en OSPF:** en FibraNet y AndinaCom el borde redistribuye BGP dentro de OSPF mediante `redistribute bgp` con la palabra clave `subnets`, de modo que los equipos internos aprendan los bloques de los otros ISPs.
- **Redistribución en EIGRP:** en MoonLink el hub inyecta una ruta por defecto hacia los spokes mediante `redistribute static`.
- **DHCP centralizado:** el servidor `SRV_AC_DHCP_1`, ubicado en AndinaCom, atiende a toda la topología. Cada gateway incluye `ip helper-address 172.16.24.150` para reenviar las solicitudes.
- **DNS y web:** el servidor `SRV_FN_Administracion_1`, ubicado en FibraNet, ofrece DNS, HTTP y HTTPS.
- **Alta disponibilidad:** AndinaCom implementa HSRP entre `SW_AC_1` y `SW_AC_2`, con Rapid PVST y balanceo de carga por VLAN.
- **Agregación de enlaces:** los enlaces entre switches utilizan LACP mediante port-channels.
- **Seguridad:** el control de tráfico entre departamentos se aplica con ACLs extendidas en sentido inbound sobre cada gateway.

## 3. Diagrama de topología general

La topología general muestra los tres ISPs y los tres enlaces de fibra óptica que forman el núcleo BGP.

![Diagrama de topología general de la red](imagenes/topologia_general.png)

*Figura 1. Topología general de los tres ISPs interconectados por eBGP.*

## 4. Interconexión BGP entre los ISPs

### 4.1 Subneteo de la red de interconexión

El bloque `192.168.94.0/24` se divide en tres subredes `/30`, una por cada enlace de fibra, porque cada enlace punto a punto requiere únicamente dos direcciones utilizables.

| Enlace | Subred | Máscara | Rango utilizable | Broadcast |
|:---|:---:|:---:|:---:|:---:|
| FibraNet y AndinaCom | `192.168.94.0/30` | `255.255.255.252` | `192.168.94.1` al `192.168.94.2` | `192.168.94.3` |
| FibraNet y MoonLink | `192.168.94.4/30` | `255.255.255.252` | `192.168.94.5` al `192.168.94.6` | `192.168.94.7` |
| AndinaCom y MoonLink | `192.168.94.8/30` | `255.255.255.252` | `192.168.94.9` al `192.168.94.10` | `192.168.94.11` |

### 4.2 Direccionamiento de los enlaces BGP

| Origen | Interfaz | IP | Destino | Interfaz | IP | Medio |
|:---|:---:|:---:|:---|:---:|:---:|:---:|
| FibraNet | Gig1/1/1 | `192.168.94.1` | AndinaCom | Gig1/1/1 | `192.168.94.2` | Fibra |
| FibraNet | Gig1/1/2 | `192.168.94.5` | MoonLink | Gig1/1/1 | `192.168.94.6` | Fibra |
| AndinaCom | Gig1/1/2 | `192.168.94.9` | MoonLink | Gig1/1/2 | `192.168.94.10` | Fibra |

## 5. ISP 1: FibraNet GT

### 5.1 Descripción de la topología

FibraNet GT utiliza una topología de árbol puro con un router agregador. El switch multicapa `FibraNet` actúa como raíz del árbol y como borde BGP. De él depende `R_FN_Distribucion`, que reparte la conectividad hacia dos switches multicapa de distribución, `SW_FN_1` y `SW_FN_2`. Cada uno de ellos conecta mediante un EtherChannel LACP a un switch de acceso, `SW_FN_Administracion_1` y `SW_FN_Atencion_1` respectivamente. Todos los enlaces del árbol son de capa 3 y participan en OSPF 1 dentro del área 0.

![Diagrama de topología de FibraNet GT](imagenes/topologia_fibranet.png)

*Figura 2. Topología del ISP FibraNet GT.*

### 5.2 Tabla de subneteo

El bloque asignado es `172.16.14.0/24`. Se asignaron primero los prefijos más grandes y después los enlaces punto a punto, siguiendo el criterio de VLSM.

| Departamento o enlace | Subred | Máscara | Rango utilizable | Broadcast |
|:---|:---:|:---:|:---:|:---:|
| Atención al Cliente, VLAN 20 | `172.16.14.0/25` | `255.255.255.128` | `172.16.14.1` al `172.16.14.126` | `172.16.14.127` |
| Administración, VLAN 10 | `172.16.14.128/26` | `255.255.255.192` | `172.16.14.129` al `172.16.14.190` | `172.16.14.191` |
| Enlace 1: FibraNet y R_FN_Distribucion | `172.16.14.192/30` | `255.255.255.252` | `172.16.14.193` al `172.16.14.194` | `172.16.14.195` |
| Enlace 2: R_FN_Distribucion y SW_FN_1 | `172.16.14.196/30` | `255.255.255.252` | `172.16.14.197` al `172.16.14.198` | `172.16.14.199` |
| Enlace 3: R_FN_Distribucion y SW_FN_2 | `172.16.14.200/30` | `255.255.255.252` | `172.16.14.201` al `172.16.14.202` | `172.16.14.203` |
| Enlace 4: SW_FN_1 y SW_FN_Administracion_1 | `172.16.14.204/30` | `255.255.255.252` | `172.16.14.205` al `172.16.14.206` | `172.16.14.207` |
| Enlace 5: SW_FN_2 y SW_FN_Atencion_1 | `172.16.14.208/30` | `255.255.255.252` | `172.16.14.209` al `172.16.14.210` | `172.16.14.211` |

**Justificación del subneteo.** Los cinco enlaces punto a punto del árbol consumen veinte direcciones del bloque, cuatro por cada `/30`. Por esa limitación física del `/24`, se asignó a Atención al Cliente un prefijo `/25`, que ofrece 126 hosts utilizables y satisface el requerimiento de 75 hosts. Administración recibió un prefijo `/26`, con 62 hosts utilizables. Las subredes se colocaron de mayor a menor tamaño para evitar solapamientos y mantener los límites de bloque alineados.

### 5.3 Tabla de direccionamiento

| Dispositivo | Interfaz | Dirección IP | Máscara | Descripción |
|:---|:---:|:---:|:---:|:---|
| FibraNet | Gig1/0/1 | `172.16.14.193` | `255.255.255.252` | Enlace hacia R_FN_Distribucion |
| FibraNet | Gig1/1/1 | `192.168.94.1` | `255.255.255.252` | eBGP hacia AndinaCom |
| FibraNet | Gig1/1/2 | `192.168.94.5` | `255.255.255.252` | eBGP hacia MoonLink |
| R_FN_Distribucion | Gig0/0 | `172.16.14.194` | `255.255.255.252` | Enlace hacia FibraNet |
| R_FN_Distribucion | Gig0/1 | `172.16.14.197` | `255.255.255.252` | Enlace hacia SW_FN_1 |
| R_FN_Distribucion | Gig0/2 | `172.16.14.201` | `255.255.255.252` | Enlace hacia SW_FN_2 |
| SW_FN_1 | Gig1/0/1 | `172.16.14.198` | `255.255.255.252` | Enlace hacia R_FN_Distribucion |
| SW_FN_1 | Port-channel 1 | `172.16.14.205` | `255.255.255.252` | Enlace hacia SW_FN_Administracion_1 |
| SW_FN_2 | Gig1/0/1 | `172.16.14.202` | `255.255.255.252` | Enlace hacia R_FN_Distribucion |
| SW_FN_2 | Port-channel 2 | `172.16.14.209` | `255.255.255.252` | Enlace hacia SW_FN_Atencion_1 |
| SW_FN_Administracion_1 | Port-channel 1 | `172.16.14.206` | `255.255.255.252` | Enlace hacia SW_FN_1 |
| SW_FN_Administracion_1 | VLAN 10 | `172.16.14.129` | `255.255.255.192` | Gateway de Administración |
| SW_FN_Atencion_1 | Port-channel 2 | `172.16.14.210` | `255.255.255.252` | Enlace hacia SW_FN_2 |
| SW_FN_Atencion_1 | VLAN 20 | `172.16.14.1` | `255.255.255.128` | Gateway de Atención al Cliente |
| SRV_FN_Administracion_1 | Fa0 | `172.16.14.130` | `255.255.255.192` | Servidor DNS, HTTP y HTTPS, gateway `172.16.14.129` |
| PC_FN_Administracion_1 y 2 | Fa0 | DHCP | `255.255.255.192` | Hosts de la VLAN 10 |
| PC_FN_Atencion_1 y 2 | Fa0 | DHCP | `255.255.255.128` | Hosts de la VLAN 20 |

### 5.4 Configuraciones aplicadas

#### FibraNet

Switch multicapa 3650, borde BGP del AS 100 y raíz del árbol OSPF.

```
enable
configure terminal
hostname FibraNet
no ip domain-lookup
ip routing

interface gigabitEthernet 1/0/1
no switchport
ip address 172.16.14.193 255.255.255.252
no shutdown
exit

interface gigabitEthernet 1/1/1
no switchport
ip address 192.168.94.1 255.255.255.252
no shutdown
exit
interface gigabitEthernet 1/1/2
no switchport
ip address 192.168.94.5 255.255.255.252
no shutdown
exit

router ospf 1
router-id 1.1.1.1
network 172.16.14.192 0.0.0.3 area 0
redistribute bgp 100 subnets
exit

ip route 172.16.14.0 255.255.255.0 Null0

router bgp 100
bgp router-id 1.1.1.1
neighbor 192.168.94.2 remote-as 200
neighbor 192.168.94.6 remote-as 300
network 172.16.14.0 mask 255.255.255.0
exit
end
write memory
```

#### R_FN_Distribucion

Router agregador del árbol.

```
enable
configure terminal
hostname R_FN_Distribucion
no ip domain-lookup

interface gigabitEthernet 0/0
description Hacia FibraNet
ip address 172.16.14.194 255.255.255.252
no shutdown
exit
interface gigabitEthernet 0/1
description Hacia SW_FN_1
ip address 172.16.14.197 255.255.255.252
no shutdown
exit
interface gigabitEthernet 0/2
description Hacia SW_FN_2
ip address 172.16.14.201 255.255.255.252
no shutdown
exit

router ospf 1
router-id 1.1.1.2
network 172.16.14.192 0.0.0.3 area 0
network 172.16.14.196 0.0.0.3 area 0
network 172.16.14.200 0.0.0.3 area 0
exit
end
write memory
```

#### SW_FN_1

```
enable
configure terminal
hostname SW_FN_1
no ip domain-lookup
ip routing

interface gigabitEthernet 1/0/1
description Hacia R_FN_Distribucion
no switchport
ip address 172.16.14.198 255.255.255.252
no shutdown
exit

interface range gigabitEthernet 1/0/2-3
no switchport
channel-group 1 mode active
no shutdown
exit
interface port-channel 1
no switchport
ip address 172.16.14.205 255.255.255.252
no shutdown
exit

router ospf 1
router-id 1.1.1.3
network 172.16.14.196 0.0.0.3 area 0
network 172.16.14.204 0.0.0.3 area 0
exit
end
write memory
```

#### SW_FN_2

```
enable
configure terminal
hostname SW_FN_2
no ip domain-lookup
ip routing

interface gigabitEthernet 1/0/1
description Hacia R_FN_Distribucion
no switchport
ip address 172.16.14.202 255.255.255.252
no shutdown
exit

interface range gigabitEthernet 1/0/2-3
no switchport
channel-group 2 mode active
no shutdown
exit
interface port-channel 2
no switchport
ip address 172.16.14.209 255.255.255.252
no shutdown
exit

router ospf 1
router-id 1.1.1.4
network 172.16.14.200 0.0.0.3 area 0
network 172.16.14.208 0.0.0.3 area 0
exit
end
write memory
```

#### SW_FN_Administracion_1

Switch de acceso de la VLAN 10, con gateway `172.16.14.129` y ACL inbound sobre la SVI.

```
enable
configure terminal
hostname SW_FN_Administracion_1
no ip domain-lookup
ip routing

vlan 10
name ADMINISTRACION
exit

interface range gigabitEthernet 1/0/2-3
no switchport
channel-group 1 mode active
no shutdown
exit
interface port-channel 1
no switchport
ip address 172.16.14.206 255.255.255.252
no shutdown
exit

interface range gigabitEthernet 1/0/10-12
switchport mode access
switchport access vlan 10
spanning-tree portfast
no shutdown
exit

ip access-list extended ACL_ADMIN_IN

permit udp any any eq 67

permit icmp 172.16.14.128 0.0.0.63 172.16.14.128 0.0.0.63

permit udp host 172.16.14.130 eq 53 any

permit icmp 172.16.14.128 0.0.0.63 172.16.32.64 0.0.0.63 echo-reply
permit icmp 172.16.14.128 0.0.0.63 172.16.32.176 0.0.0.15 echo-reply
permit tcp 172.16.14.128 0.0.0.63 172.16.32.64 0.0.0.63 established
permit tcp 172.16.14.128 0.0.0.63 172.16.32.176 0.0.0.15 established

deny ip 172.16.14.128 0.0.0.63 172.16.32.64 0.0.0.63
deny ip 172.16.14.128 0.0.0.63 172.16.32.176 0.0.0.15

permit icmp 172.16.14.128 0.0.0.63 any
permit tcp 172.16.14.128 0.0.0.63 any eq 80
permit tcp 172.16.14.128 0.0.0.63 any eq 443
permit tcp 172.16.14.128 0.0.0.63 any established
deny ip any any
exit

interface vlan 10
description Gateway Administracion
ip address 172.16.14.129 255.255.255.192
ip helper-address 172.16.24.150
ip access-group ACL_ADMIN_IN in
no shutdown
exit

router ospf 1
router-id 1.1.1.5
passive-interface vlan 10
network 172.16.14.204 0.0.0.3 area 0
network 172.16.14.128 0.0.0.63 area 0
exit
end
write memory
```

#### SW_FN_Atencion_1

Switch de acceso de la VLAN 20, con gateway `172.16.14.1` y ACL inbound sobre la SVI.

```
enable
configure terminal
hostname SW_FN_Atencion_1
no ip domain-lookup
ip routing

vlan 20
name ATENCION_CLIENTE
exit

interface range gigabitEthernet 1/0/2-3
no switchport
channel-group 2 mode active
no shutdown
exit
interface port-channel 2
no switchport
ip address 172.16.14.210 255.255.255.252
no shutdown
exit

interface range gigabitEthernet 1/0/10-12
switchport mode access
switchport access vlan 20
spanning-tree portfast
no shutdown
exit

ip access-list extended ACL_ATENCION_IN
permit udp any any eq 67
permit icmp 172.16.14.0 0.0.0.127 172.16.14.0 0.0.0.127
permit udp 172.16.14.0 0.0.0.127 host 172.16.14.130 eq 53

permit icmp 172.16.14.0 0.0.0.127 172.16.32.64 0.0.0.63 echo-reply
permit icmp 172.16.14.0 0.0.0.127 172.16.32.176 0.0.0.15 echo-reply
permit tcp 172.16.14.0 0.0.0.127 172.16.32.64 0.0.0.63 established
permit tcp 172.16.14.0 0.0.0.127 172.16.32.176 0.0.0.15 established

deny ip 172.16.14.0 0.0.0.127 172.16.32.64 0.0.0.63
deny ip 172.16.14.0 0.0.0.127 172.16.32.176 0.0.0.15
deny ip 172.16.14.0 0.0.0.127 172.16.24.64 0.0.0.63

permit icmp 172.16.14.0 0.0.0.127 172.16.24.0 0.0.0.63
permit tcp 172.16.14.0 0.0.0.127 172.16.24.0 0.0.0.63 eq 80

permit icmp 172.16.14.0 0.0.0.127 172.16.14.128 0.0.0.63
permit tcp 172.16.14.0 0.0.0.127 172.16.14.128 0.0.0.63 eq 80
permit tcp 172.16.14.0 0.0.0.127 172.16.14.128 0.0.0.63 eq 443

permit icmp 172.16.14.0 0.0.0.127 172.16.32.0 0.0.0.63
permit tcp 172.16.14.0 0.0.0.127 172.16.32.0 0.0.0.63 eq 80
permit tcp 172.16.14.0 0.0.0.127 172.16.32.0 0.0.0.63 eq 443
permit icmp 172.16.14.0 0.0.0.127 172.16.32.160 0.0.0.15
permit tcp 172.16.14.0 0.0.0.127 172.16.32.160 0.0.0.15 eq 80
permit tcp 172.16.14.0 0.0.0.127 172.16.32.160 0.0.0.15 eq 443
permit tcp 172.16.14.0 0.0.0.127 any established
deny ip any any
exit

interface vlan 20
description Gateway Atencion al Cliente
ip address 172.16.14.1 255.255.255.128
ip helper-address 172.16.24.150
ip access-group ACL_ATENCION_IN in
no shutdown
exit

router ospf 1
router-id 1.1.1.6
passive-interface vlan 20
network 172.16.14.208 0.0.0.3 area 0
network 172.16.14.0 0.0.0.127 area 0
exit
end
write memory
```

## 6. ISP 2: AndinaCom

### 6.1 Descripción de la topología

AndinaCom implementa una topología jerárquica empresarial. El switch multicapa `AndinaCom` funciona como core y como borde BGP. Debajo de él se encuentran `SW_AC_1` y `SW_AC_2`, que forman la capa de distribución y ejecutan HSRP. Los switches de acceso `SW_AC_Ventas_1`, `SW_AC_Facturacion_1` y `SW_AC_Servicios_1` se conectan a ambos switches de distribución mediante trunks, de manera que la caída de cualquiera de ellos no interrumpe el servicio.

El reparto de roles es el siguiente. `SW_AC_1` es el gateway activo de las VLAN 30 y 70 y raíz de Spanning Tree para esas VLANs. `SW_AC_2` es el gateway activo de la VLAN 40 y raíz de Spanning Tree para esa VLAN. El servidor DHCP central reside en la VLAN 70 de Servicios.

![Diagrama de topología de AndinaCom](imagenes/topologia_andinacom.png)

*Figura 3. Topología del ISP AndinaCom.*

### 6.2 Tabla de subneteo

El bloque asignado es `172.16.24.0/24`.

| Departamento o enlace | Subred | Máscara | Rango utilizable | Broadcast |
|:---|:---:|:---:|:---:|:---:|
| Ventas, VLAN 30 | `172.16.24.0/26` | `255.255.255.192` | `172.16.24.1` al `172.16.24.62` | `172.16.24.63` |
| Facturación, VLAN 40 | `172.16.24.64/26` | `255.255.255.192` | `172.16.24.65` al `172.16.24.126` | `172.16.24.127` |
| Enlace 1: AndinaCom y SW_AC_1 | `172.16.24.128/30` | `255.255.255.252` | `172.16.24.129` al `172.16.24.130` | `172.16.24.131` |
| Enlace 2: AndinaCom y SW_AC_2 | `172.16.24.132/30` | `255.255.255.252` | `172.16.24.133` al `172.16.24.134` | `172.16.24.135` |
| Servicios y DHCP, VLAN 70 | `172.16.24.144/28` | `255.255.255.240` | `172.16.24.145` al `172.16.24.158` | `172.16.24.159` |

**Justificación del subneteo.** Ventas y Facturación necesitan capacidad para decenas de hosts, por lo que reciben un `/26` cada una, con 62 hosts utilizables. La VLAN 70 aloja pocos equipos, el servidor DHCP y las direcciones de gateway, y un `/28` con 14 hosts utilizables es suficiente. Los dos enlaces punto a punto hacia los switches de distribución usan `/30`, y el rango `172.16.24.136` al `172.16.24.143` queda libre como reserva de crecimiento.

### 6.3 Tabla de direccionamiento

| Dispositivo | Interfaz | Dirección IP | Máscara | Descripción |
|:---|:---:|:---:|:---:|:---|
| AndinaCom | Gig1/0/1 | `172.16.24.129` | `255.255.255.252` | Enlace hacia SW_AC_1 |
| AndinaCom | Gig1/0/2 | `172.16.24.133` | `255.255.255.252` | Enlace hacia SW_AC_2 |
| AndinaCom | Gig1/1/1 | `192.168.94.2` | `255.255.255.252` | eBGP hacia FibraNet |
| AndinaCom | Gig1/1/2 | `192.168.94.9` | `255.255.255.252` | eBGP hacia MoonLink |
| SW_AC_1 | Gig1/0/5 | `172.16.24.130` | `255.255.255.252` | Enlace hacia AndinaCom |
| SW_AC_1 | VLAN 30 | `172.16.24.2` | `255.255.255.192` | Ventas, IP virtual HSRP `172.16.24.1` |
| SW_AC_1 | VLAN 40 | `172.16.24.66` | `255.255.255.192` | Facturación, IP virtual HSRP `172.16.24.65` |
| SW_AC_1 | VLAN 70 | `172.16.24.146` | `255.255.255.240` | Servicios, IP virtual HSRP `172.16.24.145` |
| SW_AC_2 | Gig1/0/5 | `172.16.24.134` | `255.255.255.252` | Enlace hacia AndinaCom |
| SW_AC_2 | VLAN 30 | `172.16.24.3` | `255.255.255.192` | Ventas, IP virtual HSRP `172.16.24.1` |
| SW_AC_2 | VLAN 40 | `172.16.24.67` | `255.255.255.192` | Facturación, IP virtual HSRP `172.16.24.65` |
| SW_AC_2 | VLAN 70 | `172.16.24.147` | `255.255.255.240` | Servicios, IP virtual HSRP `172.16.24.145` |
| SRV_AC_DHCP_1 | Fa0 | `172.16.24.150` | `255.255.255.240` | Servidor DHCP, gateway `172.16.24.145`, DNS `172.16.14.130` |
| PC_AC_Ventas_1 y 2 | Fa0 | DHCP | `255.255.255.192` | Hosts de la VLAN 30 |
| PC_AC_Facturacion_1 y 2 | Fa0 | DHCP | `255.255.255.192` | Hosts de la VLAN 40 |

### 6.4 Configuraciones aplicadas

#### AndinaCom

Switch multicapa 3650, core jerárquico y borde BGP del AS 200.

```
enable
configure terminal
hostname AndinaCom
no ip domain-lookup
ip routing

interface gigabitEthernet 1/0/1
description Hacia SW_AC_1
no switchport
ip address 172.16.24.129 255.255.255.252
no shutdown
exit
interface gigabitEthernet 1/0/2
description Hacia SW_AC_2
no switchport
ip address 172.16.24.133 255.255.255.252
no shutdown
exit

interface gigabitEthernet 1/1/1
description eBGP hacia FibraNet
no switchport
ip address 192.168.94.2 255.255.255.252
no shutdown
exit
interface gigabitEthernet 1/1/2
description eBGP hacia MoonLink
no switchport
ip address 192.168.94.9 255.255.255.252
no shutdown
exit

router ospf 1
router-id 2.2.2.1
network 172.16.24.128 0.0.0.7 area 0
redistribute bgp 200 subnets
exit

ip route 172.16.24.0 255.255.255.0 Null0

router bgp 200
bgp router-id 2.2.2.1
neighbor 192.168.94.1 remote-as 100
neighbor 192.168.94.10 remote-as 300
network 172.16.24.0 mask 255.255.255.0
exit
end
write memory
```

#### SW_AC_1

Switch de distribución con HSRP activo en las VLAN 30 y 70, y raíz de Spanning Tree para esas VLANs.

```
enable
configure terminal
hostname SW_AC_1
no ip domain-lookup
ip routing
spanning-tree mode rapid-pvst

vlan 30
name VENTAS
vlan 40
name FACTURACION
vlan 70
name SERVICIOS
exit

spanning-tree vlan 30,70 priority 4096
spanning-tree vlan 40 priority 8192

interface gigabitEthernet 1/0/5
description Hacia AndinaCom
no switchport
ip address 172.16.24.130 255.255.255.252
no shutdown
exit

interface range gigabitEthernet 1/0/1-2
switchport mode trunk
switchport trunk allowed vlan 30,40,70
channel-group 1 mode active
no shutdown
exit
interface port-channel 1
switchport mode trunk
switchport trunk allowed vlan 30,40,70
exit

interface gigabitEthernet 1/0/6
switchport mode trunk
switchport trunk allowed vlan 30,40,70
no shutdown
exit

interface gigabitEthernet 1/0/7
switchport mode trunk
switchport trunk allowed vlan 30,40,70
no shutdown
exit

ip access-list extended ACL_VENTAS_IN

permit udp any host 224.0.0.2 eq 1985
permit udp any any eq 67
permit icmp 172.16.24.0 0.0.0.63 172.16.24.0 0.0.0.63
permit udp 172.16.24.0 0.0.0.63 host 172.16.14.130 eq 53

permit icmp 172.16.24.0 0.0.0.63 172.16.32.64 0.0.0.63 echo-reply
permit icmp 172.16.24.0 0.0.0.63 172.16.32.176 0.0.0.15 echo-reply
permit tcp 172.16.24.0 0.0.0.63 172.16.32.64 0.0.0.63 established
permit tcp 172.16.24.0 0.0.0.63 172.16.32.176 0.0.0.15 established

deny ip 172.16.24.0 0.0.0.63 172.16.32.64 0.0.0.63
deny ip 172.16.24.0 0.0.0.63 172.16.32.176 0.0.0.15

permit icmp 172.16.24.0 0.0.0.63 172.16.24.64 0.0.0.63
permit tcp 172.16.24.0 0.0.0.63 172.16.24.64 0.0.0.63 eq 80
permit icmp 172.16.24.0 0.0.0.63 172.16.14.0 0.0.0.127
permit tcp 172.16.24.0 0.0.0.63 172.16.14.0 0.0.0.127 eq 80

permit icmp 172.16.24.0 0.0.0.63 172.16.14.128 0.0.0.63
permit tcp 172.16.24.0 0.0.0.63 172.16.14.128 0.0.0.63 eq 80
permit tcp 172.16.24.0 0.0.0.63 172.16.14.128 0.0.0.63 eq 443
permit icmp 172.16.24.0 0.0.0.63 172.16.32.0 0.0.0.63
permit tcp 172.16.24.0 0.0.0.63 172.16.32.0 0.0.0.63 eq 80
permit tcp 172.16.24.0 0.0.0.63 172.16.32.0 0.0.0.63 eq 443
permit icmp 172.16.24.0 0.0.0.63 172.16.32.160 0.0.0.15
permit tcp 172.16.24.0 0.0.0.63 172.16.32.160 0.0.0.15 eq 80
permit tcp 172.16.24.0 0.0.0.63 172.16.32.160 0.0.0.15 eq 443
permit tcp 172.16.24.0 0.0.0.63 any established
deny ip any any
exit

ip access-list extended ACL_FACTURACION_IN
permit udp any host 224.0.0.2 eq 1985
permit udp any any eq 67
permit icmp 172.16.24.64 0.0.0.63 172.16.24.64 0.0.0.63
permit udp 172.16.24.64 0.0.0.63 host 172.16.14.130 eq 53

permit icmp 172.16.24.64 0.0.0.63 172.16.32.64 0.0.0.63 echo-reply
permit icmp 172.16.24.64 0.0.0.63 172.16.32.176 0.0.0.15 echo-reply
permit tcp 172.16.24.64 0.0.0.63 172.16.32.64 0.0.0.63 established
permit tcp 172.16.24.64 0.0.0.63 172.16.32.176 0.0.0.15 established

deny ip 172.16.24.64 0.0.0.63 172.16.32.64 0.0.0.63
deny ip 172.16.24.64 0.0.0.63 172.16.32.176 0.0.0.15
deny ip 172.16.24.64 0.0.0.63 172.16.14.0 0.0.0.127

permit icmp 172.16.24.64 0.0.0.63 172.16.24.0 0.0.0.63
permit tcp 172.16.24.64 0.0.0.63 172.16.24.0 0.0.0.63 eq 80

permit icmp 172.16.24.64 0.0.0.63 172.16.14.128 0.0.0.63
permit tcp 172.16.24.64 0.0.0.63 172.16.14.128 0.0.0.63 eq 80
permit tcp 172.16.24.64 0.0.0.63 172.16.14.128 0.0.0.63 eq 443
permit icmp 172.16.24.64 0.0.0.63 172.16.32.0 0.0.0.63
permit tcp 172.16.24.64 0.0.0.63 172.16.32.0 0.0.0.63 eq 80
permit tcp 172.16.24.64 0.0.0.63 172.16.32.0 0.0.0.63 eq 443
permit icmp 172.16.24.64 0.0.0.63 172.16.32.160 0.0.0.15
permit tcp 172.16.24.64 0.0.0.63 172.16.32.160 0.0.0.15 eq 80
permit tcp 172.16.24.64 0.0.0.63 172.16.32.160 0.0.0.15 eq 443
permit tcp 172.16.24.64 0.0.0.63 any established
deny ip any any
exit

ip access-list extended ACL_SERVICIOS_IN
permit udp any host 224.0.0.2 eq 1985
permit udp host 172.16.24.150 any
permit icmp 172.16.24.144 0.0.0.15 172.16.24.144 0.0.0.15
deny ip any any
exit

interface vlan 30
description Gateway Ventas
ip address 172.16.24.2 255.255.255.192
ip helper-address 172.16.24.150
ip access-group ACL_VENTAS_IN in
standby 30 ip 172.16.24.1
standby 30 priority 110
standby 30 preempt
standby 30 track gigabitEthernet 1/0/5 20
no shutdown
exit
interface vlan 40
description Gateway Facturacion
ip address 172.16.24.66 255.255.255.192
ip helper-address 172.16.24.150
ip access-group ACL_FACTURACION_IN in
standby 40 ip 172.16.24.65
standby 40 priority 100
standby 40 preempt
standby 40 track gigabitEthernet 1/0/5 20
no shutdown
exit
interface vlan 70
description Gateway Servicios
ip address 172.16.24.146 255.255.255.240
ip access-group ACL_SERVICIOS_IN in
standby 70 ip 172.16.24.145
standby 70 priority 110
standby 70 preempt
standby 70 track gigabitEthernet 1/0/5 20
no shutdown
exit

router ospf 1
router-id 2.2.2.2
passive-interface vlan 30
passive-interface vlan 40
passive-interface vlan 70
network 172.16.24.128 0.0.0.3 area 0
network 172.16.24.0 0.0.0.63 area 0
network 172.16.24.64 0.0.0.63 area 0
network 172.16.24.144 0.0.0.15 area 0
exit
end
write memory
```

#### SW_AC_2

Switch de distribución con HSRP activo en la VLAN 40, y raíz de Spanning Tree para esa VLAN.

```
enable
configure terminal
hostname SW_AC_2
no ip domain-lookup
ip routing
spanning-tree mode rapid-pvst

vlan 30
name VENTAS
vlan 40
name FACTURACION
vlan 70
name SERVICIOS
exit

spanning-tree vlan 40 priority 4096
spanning-tree vlan 30,70 priority 8192

interface gigabitEthernet 1/0/5
description Hacia AndinaCom
no switchport
ip address 172.16.24.134 255.255.255.252
no shutdown
exit

interface range gigabitEthernet 1/0/3-4
switchport mode trunk
switchport trunk allowed vlan 30,40,70
channel-group 2 mode active
no shutdown
exit
interface port-channel 2
switchport mode trunk
switchport trunk allowed vlan 30,40,70
exit

interface gigabitEthernet 1/0/6
switchport mode trunk
switchport trunk allowed vlan 30,40,70
no shutdown
exit

interface gigabitEthernet 1/0/8
switchport mode trunk
switchport trunk allowed vlan 30,40,70
no shutdown
exit

ip access-list extended ACL_VENTAS_IN
permit udp any host 224.0.0.2 eq 1985
permit udp any any eq 67
permit icmp 172.16.24.0 0.0.0.63 172.16.24.0 0.0.0.63
permit udp 172.16.24.0 0.0.0.63 host 172.16.14.130 eq 53
permit icmp 172.16.24.0 0.0.0.63 172.16.32.64 0.0.0.63 echo-reply
permit icmp 172.16.24.0 0.0.0.63 172.16.32.176 0.0.0.15 echo-reply
permit tcp 172.16.24.0 0.0.0.63 172.16.32.64 0.0.0.63 established
permit tcp 172.16.24.0 0.0.0.63 172.16.32.176 0.0.0.15 established
deny ip 172.16.24.0 0.0.0.63 172.16.32.64 0.0.0.63
deny ip 172.16.24.0 0.0.0.63 172.16.32.176 0.0.0.15
permit icmp 172.16.24.0 0.0.0.63 172.16.24.64 0.0.0.63
permit tcp 172.16.24.0 0.0.0.63 172.16.24.64 0.0.0.63 eq 80
permit icmp 172.16.24.0 0.0.0.63 172.16.14.0 0.0.0.127
permit tcp 172.16.24.0 0.0.0.63 172.16.14.0 0.0.0.127 eq 80
permit icmp 172.16.24.0 0.0.0.63 172.16.14.128 0.0.0.63
permit tcp 172.16.24.0 0.0.0.63 172.16.14.128 0.0.0.63 eq 80
permit tcp 172.16.24.0 0.0.0.63 172.16.14.128 0.0.0.63 eq 443
permit icmp 172.16.24.0 0.0.0.63 172.16.32.0 0.0.0.63
permit tcp 172.16.24.0 0.0.0.63 172.16.32.0 0.0.0.63 eq 80
permit tcp 172.16.24.0 0.0.0.63 172.16.32.0 0.0.0.63 eq 443
permit icmp 172.16.24.0 0.0.0.63 172.16.32.160 0.0.0.15
permit tcp 172.16.24.0 0.0.0.63 172.16.32.160 0.0.0.15 eq 80
permit tcp 172.16.24.0 0.0.0.63 172.16.32.160 0.0.0.15 eq 443
permit tcp 172.16.24.0 0.0.0.63 any established
deny ip any any
exit

ip access-list extended ACL_FACTURACION_IN
permit udp any host 224.0.0.2 eq 1985
permit udp any any eq 67
permit icmp 172.16.24.64 0.0.0.63 172.16.24.64 0.0.0.63
permit udp 172.16.24.64 0.0.0.63 host 172.16.14.130 eq 53
permit icmp 172.16.24.64 0.0.0.63 172.16.32.64 0.0.0.63 echo-reply
permit icmp 172.16.24.64 0.0.0.63 172.16.32.176 0.0.0.15 echo-reply
permit tcp 172.16.24.64 0.0.0.63 172.16.32.64 0.0.0.63 established
permit tcp 172.16.24.64 0.0.0.63 172.16.32.176 0.0.0.15 established
deny ip 172.16.24.64 0.0.0.63 172.16.32.64 0.0.0.63
deny ip 172.16.24.64 0.0.0.63 172.16.32.176 0.0.0.15
deny ip 172.16.24.64 0.0.0.63 172.16.14.0 0.0.0.127
permit icmp 172.16.24.64 0.0.0.63 172.16.24.0 0.0.0.63
permit tcp 172.16.24.64 0.0.0.63 172.16.24.0 0.0.0.63 eq 80
permit icmp 172.16.24.64 0.0.0.63 172.16.14.128 0.0.0.63
permit tcp 172.16.24.64 0.0.0.63 172.16.14.128 0.0.0.63 eq 80
permit tcp 172.16.24.64 0.0.0.63 172.16.14.128 0.0.0.63 eq 443
permit icmp 172.16.24.64 0.0.0.63 172.16.32.0 0.0.0.63
permit tcp 172.16.24.64 0.0.0.63 172.16.32.0 0.0.0.63 eq 80
permit tcp 172.16.24.64 0.0.0.63 172.16.32.0 0.0.0.63 eq 443
permit icmp 172.16.24.64 0.0.0.63 172.16.32.160 0.0.0.15
permit tcp 172.16.24.64 0.0.0.63 172.16.32.160 0.0.0.15 eq 80
permit tcp 172.16.24.64 0.0.0.63 172.16.32.160 0.0.0.15 eq 443
permit tcp 172.16.24.64 0.0.0.63 any established
deny ip any any
exit

ip access-list extended ACL_SERVICIOS_IN
permit udp any host 224.0.0.2 eq 1985
permit udp host 172.16.24.150 any
permit icmp 172.16.24.144 0.0.0.15 172.16.24.144 0.0.0.15
deny ip any any
exit

interface vlan 30
description Gateway Ventas
ip address 172.16.24.3 255.255.255.192
ip helper-address 172.16.24.150
ip access-group ACL_VENTAS_IN in
standby 30 ip 172.16.24.1
standby 30 priority 100
standby 30 preempt
standby 30 track gigabitEthernet 1/0/5 20
no shutdown
exit
interface vlan 40
description Gateway Facturacion
ip address 172.16.24.67 255.255.255.192
ip helper-address 172.16.24.150
ip access-group ACL_FACTURACION_IN in
standby 40 ip 172.16.24.65
standby 40 priority 110
standby 40 preempt
standby 40 track gigabitEthernet 1/0/5 20
no shutdown
exit
interface vlan 70
description Gateway Servicios
ip address 172.16.24.147 255.255.255.240
ip access-group ACL_SERVICIOS_IN in
standby 70 ip 172.16.24.145
standby 70 priority 100
standby 70 preempt
standby 70 track gigabitEthernet 1/0/5 20
no shutdown
exit

router ospf 1
router-id 2.2.2.3
passive-interface vlan 30
passive-interface vlan 40
passive-interface vlan 70
network 172.16.24.132 0.0.0.3 area 0
network 172.16.24.0 0.0.0.63 area 0
network 172.16.24.64 0.0.0.63 area 0
network 172.16.24.144 0.0.0.15 area 0
exit
end
write memory
```

#### SW_AC_Ventas_1

Switch de acceso de capa 2 para la VLAN 30, con trunk LACP hacia `SW_AC_1` y trunk redundante hacia `SW_AC_2`.

```
enable
configure terminal
hostname SW_AC_Ventas_1
no ip domain-lookup
spanning-tree mode rapid-pvst

vlan 30
name VENTAS
vlan 40
name FACTURACION
vlan 70
name SERVICIOS
exit

interface range gigabitEthernet 1/0/1-2
switchport mode trunk
switchport trunk allowed vlan 30,40,70
channel-group 1 mode active
no shutdown
exit
interface port-channel 1
switchport mode trunk
switchport trunk allowed vlan 30,40,70
exit

interface gigabitEthernet 1/0/6
switchport mode trunk
switchport trunk allowed vlan 30,40,70
no shutdown
exit

interface range gigabitEthernet 1/0/11-12
switchport mode access
switchport access vlan 30
spanning-tree portfast
no shutdown
exit
end
write memory
```

#### SW_AC_Facturacion_1

Switch de acceso de capa 2 para la VLAN 40, con trunk LACP hacia `SW_AC_2` y trunk redundante hacia `SW_AC_1`.

```
enable
configure terminal
hostname SW_AC_Facturacion_1
no ip domain-lookup
spanning-tree mode rapid-pvst

vlan 30
name VENTAS
vlan 40
name FACTURACION
vlan 70
name SERVICIOS
exit

interface range gigabitEthernet 1/0/3-4
switchport mode trunk
switchport trunk allowed vlan 30,40,70
channel-group 2 mode active
no shutdown
exit
interface port-channel 2
switchport mode trunk
switchport trunk allowed vlan 30,40,70
exit

interface gigabitEthernet 1/0/6
switchport mode trunk
switchport trunk allowed vlan 30,40,70
no shutdown
exit

interface range gigabitEthernet 1/0/11-12
switchport mode access
switchport access vlan 40
spanning-tree portfast
no shutdown
exit
end
write memory
```

#### SW_AC_Servicios_1

Switch de acceso de capa 2 para la VLAN 70, donde reside el servidor DHCP.

```
enable
configure terminal
hostname SW_AC_Servicios_1
no ip domain-lookup
spanning-tree mode rapid-pvst

vlan 30
name VENTAS
vlan 40
name FACTURACION
vlan 70
name SERVICIOS
exit

interface gigabitEthernet 1/0/7
switchport mode trunk
switchport trunk allowed vlan 30,40,70
no shutdown
exit

interface gigabitEthernet 1/0/8
switchport mode trunk
switchport trunk allowed vlan 30,40,70
no shutdown
exit

interface gigabitEthernet 1/0/10
switchport mode access
switchport access vlan 70
spanning-tree portfast
no shutdown
exit
end
write memory
```

## 7. ISP 3: MoonLink

### 7.1 Descripción de la topología

MoonLink utiliza una topología Hub and Spoke con cuatro spokes y una red inalámbrica. El switch multicapa `MoonLink` es el hub y el borde BGP. Los dos primeros spokes son switches multicapa de la sede central, `SW_ML_Soporte_Central` y `SW_ML_Seguridad_Central`, enlazados al hub mediante EtherChannels LACP. Los spokes 3 y 4 son routers de sucursal, `R_ML_Soporte_Sucursal` y `R_ML_Seguridad_Sucursal`, conectados con enlaces directos de capa 3. El protocolo de enrutamiento es EIGRP 10 y el hub entrega una ruta por defecto a todos los spokes.

La red inalámbrica se implementa con el router inalámbrico `WR_ML_Soporte_1`, que opera como punto de acceso transparente dentro de la VLAN 50. La laptop `LAP_ML_Soporte_1` se conecta al SSID `MoonLink_WiFi` mediante el módulo WPC300N con seguridad WPA2 PSK.

![Diagrama de topología de MoonLink](imagenes/topologia_moonlink.png)

*Figura 4. Topología del ISP MoonLink.*

### 7.2 Tabla de subneteo

El bloque asignado es `172.16.32.0/24`.

| Departamento o enlace | Subred | Máscara | Rango utilizable | Broadcast |
|:---|:---:|:---:|:---:|:---:|
| Soporte Central, VLAN 50 | `172.16.32.0/26` | `255.255.255.192` | `172.16.32.1` al `172.16.32.62` | `172.16.32.63` |
| Seguridad Central, VLAN 60 | `172.16.32.64/26` | `255.255.255.192` | `172.16.32.65` al `172.16.32.126` | `172.16.32.127` |
| Spoke 1: MoonLink y SW_ML_Soporte_Central | `172.16.32.128/30` | `255.255.255.252` | `172.16.32.129` al `172.16.32.130` | `172.16.32.131` |
| Spoke 2: MoonLink y SW_ML_Seguridad_Central | `172.16.32.132/30` | `255.255.255.252` | `172.16.32.133` al `172.16.32.134` | `172.16.32.135` |
| Spoke 3: MoonLink y R_ML_Soporte_Sucursal | `172.16.32.136/30` | `255.255.255.252` | `172.16.32.137` al `172.16.32.138` | `172.16.32.139` |
| Spoke 4: MoonLink y R_ML_Seguridad_Sucursal | `172.16.32.140/30` | `255.255.255.252` | `172.16.32.141` al `172.16.32.142` | `172.16.32.143` |
| LAN Sucursal Soporte | `172.16.32.160/28` | `255.255.255.240` | `172.16.32.161` al `172.16.32.174` | `172.16.32.175` |
| LAN Sucursal Seguridad | `172.16.32.176/28` | `255.255.255.240` | `172.16.32.177` al `172.16.32.190` | `172.16.32.191` |

**Justificación del subneteo.** Las dos sedes centrales requieren más hosts, por lo que reciben un `/26` cada una. Las LAN de las sucursales tienen pocos equipos y se resolvieron con un `/28`, que ofrece 14 hosts utilizables. Los cuatro enlaces spoke usan `/30` consecutivos, desde `172.16.32.128` hasta `172.16.32.143`, y el rango `172.16.32.144` al `172.16.32.159` permanece libre como reserva.

### 7.3 Tabla de direccionamiento

| Dispositivo | Interfaz | Dirección IP | Máscara | Descripción |
|:---|:---:|:---:|:---:|:---|
| MoonLink | Port-channel 1 | `172.16.32.129` | `255.255.255.252` | Spoke 1 hacia SW_ML_Soporte_Central |
| MoonLink | Port-channel 2 | `172.16.32.133` | `255.255.255.252` | Spoke 2 hacia SW_ML_Seguridad_Central |
| MoonLink | Gig1/0/5 | `172.16.32.137` | `255.255.255.252` | Spoke 3 hacia R_ML_Soporte_Sucursal |
| MoonLink | Gig1/0/6 | `172.16.32.141` | `255.255.255.252` | Spoke 4 hacia R_ML_Seguridad_Sucursal |
| MoonLink | Gig1/1/1 | `192.168.94.6` | `255.255.255.252` | eBGP hacia FibraNet |
| MoonLink | Gig1/1/2 | `192.168.94.10` | `255.255.255.252` | eBGP hacia AndinaCom |
| SW_ML_Soporte_Central | Port-channel 1 | `172.16.32.130` | `255.255.255.252` | Enlace hacia MoonLink |
| SW_ML_Soporte_Central | VLAN 50 | `172.16.32.1` | `255.255.255.192` | Gateway de Soporte Central |
| SW_ML_Seguridad_Central | Port-channel 2 | `172.16.32.134` | `255.255.255.252` | Enlace hacia MoonLink |
| SW_ML_Seguridad_Central | VLAN 60 | `172.16.32.65` | `255.255.255.192` | Gateway de Seguridad Central |
| R_ML_Soporte_Sucursal | Gig0/0 | `172.16.32.138` | `255.255.255.252` | Enlace hacia MoonLink |
| R_ML_Soporte_Sucursal | Gig0/1 | `172.16.32.161` | `255.255.255.240` | Gateway de la LAN de Soporte Sucursal |
| R_ML_Seguridad_Sucursal | Gig0/0 | `172.16.32.142` | `255.255.255.252` | Enlace hacia MoonLink |
| R_ML_Seguridad_Sucursal | Gig0/1 | `172.16.32.177` | `255.255.255.240` | Gateway de la LAN de Seguridad Sucursal |
| WR_ML_Soporte_1 | Router IP | `172.16.32.62` | `255.255.255.192` | Punto de acceso transparente en la VLAN 50 |
| PC_ML_Soporte_Central | Fa0 | DHCP | `255.255.255.192` | Host de la VLAN 50 |
| PC_ML_Seguridad_Central | Fa0 | DHCP | `255.255.255.192` | Host de la VLAN 60 |
| PC_ML_Soporte_Sucursal | Fa0 | DHCP | `255.255.255.240` | Host de la LAN Soporte Sucursal |
| PC_ML_Seguridad_Sucursal | Fa0 | DHCP | `255.255.255.240` | Host de la LAN Seguridad Sucursal |
| LAP_ML_Soporte_1 | Wireless0 | DHCP | `255.255.255.192` | Cliente inalámbrico de la VLAN 50 |

### 7.4 Configuraciones aplicadas

#### MoonLink

Switch multicapa 3650, hub de la topología y borde BGP del AS 300.

```
enable
configure terminal
hostname MoonLink
no ip domain-lookup
ip routing

interface range gigabitEthernet 1/0/1-2
no switchport
channel-group 1 mode active
no shutdown
exit
interface port-channel 1
no switchport
ip address 172.16.32.129 255.255.255.252
no shutdown
exit

interface range gigabitEthernet 1/0/3-4
no switchport
channel-group 2 mode active
no shutdown
exit
interface port-channel 2
no switchport
ip address 172.16.32.133 255.255.255.252
no shutdown
exit

interface gigabitEthernet 1/0/5
no switchport
ip address 172.16.32.137 255.255.255.252
no shutdown
exit

interface gigabitEthernet 1/0/6
no switchport
ip address 172.16.32.141 255.255.255.252
no shutdown
exit

interface gigabitEthernet 1/1/1
description eBGP hacia FibraNet
no switchport
ip address 192.168.94.6 255.255.255.252
no shutdown
exit
interface gigabitEthernet 1/1/2
description eBGP hacia AndinaCom
no switchport
ip address 192.168.94.10 255.255.255.252
no shutdown
exit

ip route 0.0.0.0 0.0.0.0 Null0
router eigrp 10
eigrp router-id 3.3.3.1
network 172.16.32.128 0.0.0.15
redistribute static metric 1000000 10 255 1 1500
no auto-summary
exit

ip route 172.16.32.0 255.255.255.0 Null0

router bgp 300
bgp router-id 3.3.3.1
neighbor 192.168.94.5 remote-as 100
neighbor 192.168.94.9 remote-as 200
network 172.16.32.0 mask 255.255.255.0
exit
end
write memory
```

#### SW_ML_Soporte_Central

Spoke 1, VLAN 50, con gateway `172.16.32.1` y puerto para el punto de acceso `WR_ML_Soporte_1`.

```
enable
configure terminal
hostname SW_ML_Soporte_Central
no ip domain-lookup
ip routing

vlan 50
name SOPORTE
exit

interface range gigabitEthernet 1/0/1-2
no switchport
channel-group 1 mode active
no shutdown
exit
interface port-channel 1
no switchport
ip address 172.16.32.130 255.255.255.252
no shutdown
exit

interface range gigabitEthernet 1/0/10-11
switchport mode access
switchport access vlan 50
spanning-tree portfast
no shutdown
exit

ip access-list extended ACL_SOPORTE_CENTRAL_IN
permit udp any any eq 67
permit icmp 172.16.32.0 0.0.0.63 172.16.32.0 0.0.0.63
permit udp 172.16.32.0 0.0.0.63 host 172.16.14.130 eq 53
permit icmp 172.16.32.0 0.0.0.63 172.16.32.64 0.0.0.63 echo-reply
permit icmp 172.16.32.0 0.0.0.63 172.16.32.176 0.0.0.15 echo-reply
permit tcp 172.16.32.0 0.0.0.63 172.16.32.64 0.0.0.63 established
permit tcp 172.16.32.0 0.0.0.63 172.16.32.176 0.0.0.15 established
deny ip 172.16.32.0 0.0.0.63 172.16.32.64 0.0.0.63
deny ip 172.16.32.0 0.0.0.63 172.16.32.176 0.0.0.15
permit icmp 172.16.32.0 0.0.0.63 any
permit tcp 172.16.32.0 0.0.0.63 any eq 80
permit tcp 172.16.32.0 0.0.0.63 any eq 443
permit tcp 172.16.32.0 0.0.0.63 any established
deny ip any any
exit

interface vlan 50
description Gateway Soporte Central
ip address 172.16.32.1 255.255.255.192
ip helper-address 172.16.24.150
ip access-group ACL_SOPORTE_CENTRAL_IN in
no shutdown
exit

router eigrp 10
eigrp router-id 3.3.3.2
passive-interface vlan 50
network 172.16.32.128 0.0.0.3
network 172.16.32.0 0.0.0.63
no auto-summary
exit
end
write memory
```

#### SW_ML_Seguridad_Central

Spoke 2, VLAN 60, con gateway `172.16.32.65`.

```
enable
configure terminal
hostname SW_ML_Seguridad_Central
no ip domain-lookup
ip routing

vlan 60
name SEGURIDAD
exit

interface range gigabitEthernet 1/0/3-4
no switchport
channel-group 2 mode active
no shutdown
exit
interface port-channel 2
no switchport
ip address 172.16.32.134 255.255.255.252
no shutdown
exit

interface range gigabitEthernet 1/0/10-12
switchport mode access
switchport access vlan 60
spanning-tree portfast
no shutdown
exit

ip access-list extended ACL_SEGURIDAD_CENTRAL_IN
permit udp any any eq 67
permit icmp 172.16.32.64 0.0.0.63 172.16.32.64 0.0.0.63
permit udp 172.16.32.64 0.0.0.63 host 172.16.14.130 eq 53
permit icmp 172.16.32.64 0.0.0.63 any
permit tcp 172.16.32.64 0.0.0.63 any eq 80
permit tcp 172.16.32.64 0.0.0.63 any eq 443
permit tcp 172.16.32.64 0.0.0.63 any established
deny ip any any
exit

interface vlan 60
description Gateway Seguridad Central
ip address 172.16.32.65 255.255.255.192
ip helper-address 172.16.24.150
ip access-group ACL_SEGURIDAD_CENTRAL_IN in
no shutdown
exit

router eigrp 10
eigrp router-id 3.3.3.3
passive-interface vlan 60
network 172.16.32.132 0.0.0.3
network 172.16.32.64 0.0.0.63
no auto-summary
exit
end
write memory
```

#### R_ML_Soporte_Sucursal

Spoke 3, router de la sucursal de Soporte, con LAN `172.16.32.160/28` y gateway `172.16.32.161`.

```
enable
configure terminal
hostname R_ML_Soporte_Sucursal
no ip domain-lookup

interface gigabitEthernet 0/0
description Hacia MoonLink Spoke 3
ip address 172.16.32.138 255.255.255.252
no shutdown
exit

ip access-list extended ACL_SOPORTE_SUC_IN
permit udp any any eq 67
permit icmp 172.16.32.160 0.0.0.15 172.16.32.160 0.0.0.15
permit udp 172.16.32.160 0.0.0.15 host 172.16.14.130 eq 53
permit icmp 172.16.32.160 0.0.0.15 172.16.32.64 0.0.0.63 echo-reply
permit icmp 172.16.32.160 0.0.0.15 172.16.32.176 0.0.0.15 echo-reply
permit tcp 172.16.32.160 0.0.0.15 172.16.32.64 0.0.0.63 established
permit tcp 172.16.32.160 0.0.0.15 172.16.32.176 0.0.0.15 established
deny ip 172.16.32.160 0.0.0.15 172.16.32.64 0.0.0.63
deny ip 172.16.32.160 0.0.0.15 172.16.32.176 0.0.0.15
permit icmp 172.16.32.160 0.0.0.15 any
permit tcp 172.16.32.160 0.0.0.15 any eq 80
permit tcp 172.16.32.160 0.0.0.15 any eq 443
permit tcp 172.16.32.160 0.0.0.15 any established
deny ip any any
exit

interface gigabitEthernet 0/1
description LAN Sucursal Soporte
ip address 172.16.32.161 255.255.255.240
ip helper-address 172.16.24.150
ip access-group ACL_SOPORTE_SUC_IN in
no shutdown
exit

router eigrp 10
eigrp router-id 3.3.3.4
passive-interface gigabitEthernet 0/1
network 172.16.32.136 0.0.0.3
network 172.16.32.160 0.0.0.15
no auto-summary
exit
end
write memory
```

#### R_ML_Seguridad_Sucursal

Spoke 4, router de la sucursal de Seguridad, con LAN `172.16.32.176/28` y gateway `172.16.32.177`.

```
enable
configure terminal
hostname R_ML_Seguridad_Sucursal
no ip domain-lookup

interface gigabitEthernet 0/0
description Hacia MoonLink Spoke 4
ip address 172.16.32.142 255.255.255.252
no shutdown
exit

ip access-list extended ACL_SEGURIDAD_SUC_IN
permit udp any any eq 67
permit icmp 172.16.32.176 0.0.0.15 172.16.32.176 0.0.0.15
permit udp 172.16.32.176 0.0.0.15 host 172.16.14.130 eq 53
permit icmp 172.16.32.176 0.0.0.15 any
permit tcp 172.16.32.176 0.0.0.15 any eq 80
permit tcp 172.16.32.176 0.0.0.15 any eq 443
permit tcp 172.16.32.176 0.0.0.15 any established
deny ip any any
exit

interface gigabitEthernet 0/1
description LAN Sucursal Seguridad
ip address 172.16.32.177 255.255.255.240
ip helper-address 172.16.24.150
ip access-group ACL_SEGURIDAD_SUC_IN in
no shutdown
exit

router eigrp 10
eigrp router-id 3.3.3.5
passive-interface gigabitEthernet 0/1
network 172.16.32.140 0.0.0.3
network 172.16.32.176 0.0.0.15
no auto-summary
exit
end
write memory
```

## 8. Configuración de servidores y dispositivos finales

### 8.1 SRV_AC_DHCP_1: servidor DHCP central

Este servidor está ubicado en la VLAN 70 de AndinaCom y atiende las solicitudes de todos los departamentos de la topología, que llegan a través de los `ip helper-address` configurados en cada gateway.

**Configuración IP estática en Desktop, IP Configuration.**

| Campo | Valor |
|:---|:---|
| IPv4 | `172.16.24.150` |
| Máscara | `255.255.255.240` |
| Gateway | `172.16.24.145` |
| DNS | `172.16.14.130` |

**Pools DHCP en Services, DHCP, con el servicio en On.** Todos los pools usan como servidor DNS la dirección `172.16.14.130`.

| Pool | Default Gateway | Start IP | Máscara | Max Users |
|:---|:---|:---|:---|:---:|
| FN_ADMIN | `172.16.14.129` | `172.16.14.131` | `255.255.255.192` | 60 |
| FN_ATENCION | `172.16.14.1` | `172.16.14.2` | `255.255.255.128` | 120 |
| AC_VENTAS | `172.16.24.1` | `172.16.24.4` | `255.255.255.192` | 58 |
| AC_FACTURACION | `172.16.24.65` | `172.16.24.68` | `255.255.255.192` | 58 |
| ML_SOPORTE | `172.16.32.1` | `172.16.32.2` | `255.255.255.192` | 58 |
| ML_SEGURIDAD | `172.16.32.65` | `172.16.32.66` | `255.255.255.192` | 58 |
| ML_SOP_SUCURSAL | `172.16.32.161` | `172.16.32.162` | `255.255.255.240` | 13 |
| ML_SEG_SUCURSAL | `172.16.32.177` | `172.16.32.178` | `255.255.255.240` | 13 |

El servidor selecciona el pool según la dirección del gateway que reenvía la solicitud. Por esa razón, el gateway de cada pool coincide con la IP de la SVI o de la interfaz LAN correspondiente. Los rangos de inicio se eligieron de forma que no se asignen las direcciones reservadas a los gateways, a las IP físicas de los switches de distribución, a la IP virtual de HSRP ni al servidor DNS.

![Configuración IP del servidor DHCP](imagenes/srv_dhcp_ip.png)

*Figura 5. Configuración IP estática del servidor SRV_AC_DHCP_1.*

![Pools DHCP configurados en el servidor](imagenes/srv_dhcp_pools.png)

*Figura 6. Pools DHCP configurados en el servidor SRV_AC_DHCP_1.*

### 8.2 SRV_FN_Administracion_1: servidor DNS, HTTP y HTTPS

Este servidor está ubicado en la VLAN 10 de FibraNet.

**Configuración IP estática en Desktop, IP Configuration.**

| Campo | Valor |
|:---|:---|
| IPv4 | `172.16.14.130` |
| Máscara | `255.255.255.192` |
| Gateway | `172.16.14.129` |
| DNS | `172.16.14.130` |

**Servicio DNS.** En Services, DNS, con el servicio en On, se agregó el siguiente registro.

| Campo | Valor |
|:---|:---|
| Name | `www.proyecto2_202300694.com` |
| Type | A Record |
| Address | `172.16.14.130` |

**Servicio web.** En Services, HTTP se activaron tanto HTTP como HTTPS, y se editó el archivo `index.html` con el siguiente contenido.

```
<html>
<head><title>Proyecto 2 - Redes de Computadoras 2</title></head>
<body>
<h1>Proyecto Conectividad XXI</h1>
<p>Nombre: Eduardo Sebastian Gutierrez Felipe</p>
<p>Carné: 202300694</p>
<p>Curso: Redes de Computadoras 2 - Segundo Semestre 2026</p>
<p>Universidad San Carlos de Guatemala - Facultad de Ingeniería</p>
</body>
</html>
```

El servicio DHCP permanece en Off en este servidor, porque la asignación de direcciones está centralizada en `SRV_AC_DHCP_1`.

![Registro DNS configurado en el servidor](imagenes/srv_dns_registro.png)

*Figura 7. Registro A del dominio www.proyecto2_202300694.com.*

![Página web alojada en el servidor](imagenes/srv_http_index.png)

*Figura 8. Página index.html publicada en el servidor HTTP y HTTPS.*

### 8.3 PCs cableadas

Todas las PCs obtienen su configuración por DHCP. El procedimiento es el mismo para `PC_FN_Administracion_1`, `PC_FN_Administracion_2`, `PC_FN_Atencion_1`, `PC_FN_Atencion_2`, `PC_AC_Ventas_1`, `PC_AC_Ventas_2`, `PC_AC_Facturacion_1`, `PC_AC_Facturacion_2`, `PC_ML_Soporte_Central`, `PC_ML_Seguridad_Central`, `PC_ML_Soporte_Sucursal` y `PC_ML_Seguridad_Sucursal`.

1. En Desktop, IP Configuration, se selecciona la opción DHCP.
2. Se verifica que el equipo reciba dirección IP, máscara, gateway y DNS `172.16.14.130` correspondientes a su subred. Si no los recibe, se ejecuta `ipconfig /renew` desde Command Prompt.
3. Se prueba el sitio web desde Desktop, Web Browser, ingresando `http://www.proyecto2_202300694.com` y `https://www.proyecto2_202300694.com`.

### 8.4 WR_ML_Soporte_1: router inalámbrico como punto de acceso transparente

El router inalámbrico se conecta con un cable de cobre cruzado desde `SW_ML_Soporte_Central` Gig1/0/11 hacia el puerto Ethernet 1 del equipo. No se utiliza el puerto Internet.

En la pestaña GUI se aplicó la siguiente configuración.

| Sección | Parámetro | Valor |
|:---|:---|:---|
| Setup, Basic Setup | Internet Connection Type | Static IP con valores dummy que no se utilizan |
| Setup, Basic Setup | Router IP | `172.16.32.62` |
| Setup, Basic Setup | Subnet Mask | `255.255.255.192` |
| Setup, Basic Setup | DHCP Server | Disabled |
| Wireless, Basic Wireless Settings | Network Mode | Mixed |
| Wireless, Basic Wireless Settings | SSID | `MoonLink_WiFi` |
| Wireless, Wireless Security | Security Mode | WPA2 Personal |
| Wireless, Wireless Security | Encryption | AES |
| Wireless, Wireless Security | Passphrase | `202300694` |

El servidor DHCP del router permanece deshabilitado porque las direcciones las entrega `SRV_AC_DHCP_1` mediante el relay configurado en la SVI de la VLAN 50.

![Configuración básica del router inalámbrico](imagenes/wr_basic_setup.png)

*Figura 9. Configuración Basic Setup de WR_ML_Soporte_1.*

![Seguridad inalámbrica del router](imagenes/wr_wireless_security.png)

*Figura 10. Configuración de seguridad WPA2 Personal de WR_ML_Soporte_1.*

### 8.5 LAP_ML_Soporte_1: laptop inalámbrica

1. Se apagó la laptop, se instaló el módulo WPC300N en el slot libre y se volvió a encender.
2. En Desktop, PC Wireless, se configuró el SSID `MoonLink_WiFi`, autenticación WPA2 PSK, cifrado AES y la passphrase `202300694`.
3. En Config, Wireless0, se seleccionó DHCP. La laptop recibe una dirección del pool `ML_SOPORTE`, comprendida entre `172.16.32.2` y `172.16.32.59`.

## 9. Justificación de las ACLs implementadas

### 9.1 Criterios generales de diseño

**Ubicación.** Todas las ACLs son extendidas y se aplican en sentido inbound sobre la SVI o la interfaz LAN de cada departamento. De esta forma se filtra el tráfico que cada departamento envía, lo más cerca posible de su origen, lo que evita que paquetes no autorizados consuman ancho de banda en el resto de la red.

**Tráfico sin estado.** Las ACLs de Cisco no mantienen estado de sesión. Por eso cada ACL incluye entradas `established` para TCP y `echo-reply` para ICMP, que permiten el regreso de las respuestas a conexiones iniciadas desde otros departamentos.

**Servicios de infraestructura.** Toda ACL permite el tráfico imprescindible para que la red funcione.

- UDP puerto 67, para que las solicitudes DHCP lleguen al servidor a través del relay.
- UDP puerto 53 hacia `172.16.14.130`, para la resolución de nombres.
- UDP puerto 1985 hacia `224.0.0.2`, en AndinaCom, para los mensajes hello de HSRP entre `SW_AC_1` y `SW_AC_2`.

**Denegación implícita.** Cada ACL termina con `deny ip any any` de manera explícita, para que los contadores de `show access-lists` registren el tráfico descartado y facilitar la verificación.

### 9.2 Política de comunicación entre departamentos

La política que se implementó es la siguiente.

| Origen | Destino | Resultado |
|:---|:---|:---:|
| Seguridad, central y sucursal | Cualquier departamento | Permitido |
| Cualquier departamento | Seguridad, central y sucursal | Bloqueado |
| Soporte, central y sucursal | Administración, Atención, Ventas y Facturación | Permitido |
| Administración | Soporte, Atención, Ventas y Facturación | Permitido |
| Atención | Ventas | Permitido |
| Atención | Facturación | Bloqueado |
| Facturación | Ventas | Permitido |
| Facturación | Atención | Bloqueado |
| Ventas | Facturación y Atención | Permitido |
| Cualquier dispositivo | Sitio web del servidor de FibraNet | Permitido |

**Regla especial hacia Seguridad.** Ningún departamento puede iniciar tráfico hacia Seguridad, ni siquiera Soporte o Administración, aun cuando para el resto de destinos tengan comunicación bidireccional. Seguridad sí puede iniciar tráfico hacia todos los departamentos y las respuestas regresan sin problema. Esta regla es más específica que la comunicación bidireccional de Soporte y Administración, por lo que prevalece sobre ella. Técnicamente se logra colocando, antes de cualquier permiso general, las entradas `echo-reply` y `established` hacia las subredes de Seguridad, seguidas de las entradas `deny ip` hacia esas mismas subredes. Así se permite únicamente el retorno de tráfico iniciado desde Seguridad y se bloquea cualquier intento de inicio.

### 9.3 Justificación por ACL

**ACL_ADMIN_IN, SW_FN_Administracion_1.** Permite la comunicación interna de la VLAN 10, las respuestas DNS del servidor, y todo el tráfico ICMP, HTTP y HTTPS hacia el resto de la red, salvo hacia Seguridad. Administración es un departamento con privilegios amplios y su única restricción es no iniciar conexiones hacia Seguridad.

**ACL_ATENCION_IN, SW_FN_Atencion_1.** Es la más restrictiva de las ACLs departamentales. Bloquea hacia Seguridad y hacia Facturación, y permite alcanzar únicamente a Ventas, Administración y Soporte, tanto de la sede central como de la sucursal. Para Ventas se permiten ICMP y HTTP, mientras que para Administración y Soporte se permiten ICMP, HTTP y HTTPS. Atención al Cliente es el departamento con mayor contacto externo, por lo que se limita su alcance lateral dentro de la red.

**ACL_VENTAS_IN, SW_AC_1 y SW_AC_2.** Permite que Ventas alcance a Facturación, Atención, Administración y Soporte, y bloquea el tráfico iniciado hacia Seguridad. Incluye además la entrada de HSRP, porque la ACL se aplica sobre una interfaz en la que los dos switches intercambian mensajes hello, y sin ella el protocolo no funcionaría. La ACL es idéntica en ambos switches para que el comportamiento no cambie cuando ocurre una conmutación de gateway.

**ACL_FACTURACION_IN, SW_AC_1 y SW_AC_2.** Permite que Facturación alcance a Ventas, Administración y Soporte, y bloquea el tráfico iniciado hacia Atención y hacia Seguridad. Se mantiene idéntica en los dos switches por la misma razón que la ACL de Ventas.

**ACL_SERVICIOS_IN, SW_AC_1 y SW_AC_2.** La VLAN 70 alberga únicamente al servidor DHCP, por lo que su ACL es mínima. Permite los hello de HSRP, todo el tráfico originado por el servidor `172.16.24.150`, que corresponde a las respuestas DHCP, y la comunicación interna de la VLAN. Cualquier otro tráfico se descarta, lo que protege al servidor de accesos no autorizados.

**ACL_SOPORTE_CENTRAL_IN y ACL_SOPORTE_SUC_IN.** Soporte técnico necesita visibilidad sobre toda la red para diagnosticar incidentes. Por eso ambas ACLs permiten ICMP, HTTP y HTTPS hacia cualquier destino, con la única excepción de Seguridad, hacia donde solo se admite el retorno de tráfico establecido. Ambas incluyen las mismas reglas para que la sede central y la sucursal tengan idéntico nivel de acceso.

**ACL_SEGURIDAD_CENTRAL_IN y ACL_SEGURIDAD_SUC_IN.** Seguridad es el departamento con mayor privilegio, por lo que sus ACLs permiten ICMP, HTTP y HTTPS hacia cualquier destino, sin ninguna entrada de bloqueo. Esto le permite auditar y verificar todos los segmentos, mientras que el resto de la red no puede iniciar tráfico hacia ella.

### 9.4 Evidencia de las ACLs aplicadas

![Salida de show access-lists en SW_FN_Administracion_1](imagenes/acl_fn_admin.png)

*Figura 12. Contadores de ACL_ADMIN_IN en SW_FN_Administracion_1.*

![Salida de show access-lists en SW_FN_Atencion_1](imagenes/acl_fn_atencion.png)

*Figura 13. Contadores de ACL_ATENCION_IN en SW_FN_Atencion_1.*

![Salida de show access-lists en SW_AC_1](imagenes/acl_ac_1.png)

*Figura 14. Contadores de las ACLs de AndinaCom en SW_AC_1.*

![Salida de show access-lists en SW_AC_2](imagenes/acl_ac_2.png)

*Figura 15. Contadores de las ACLs de AndinaCom en SW_AC_2.*

![Salida de show access-lists en los equipos de MoonLink](imagenes/acl_moonlink.png)

*Figura 16. Contadores de las ACLs de MoonLink.*

## 10. Pruebas de comunicación

### 10.1 Verificación de protocolos de enrutamiento

#### BGP

Se ejecutó el comando `show ip bgp summary` en `FibraNet`, `AndinaCom` y `MoonLink`. En los tres equipos se comprobó que existen dos vecinos en estado Established, correspondientes a los otros dos sistemas autónomos. Posteriormente se ejecutó `show ip route bgp` y se verificó que cada borde aprende los bloques `/24` de los otros dos ISPs. FibraNet aprende `172.16.24.0/24` y `172.16.32.0/24`, AndinaCom aprende `172.16.14.0/24` y `172.16.32.0/24`, y MoonLink aprende `172.16.14.0/24` y `172.16.24.0/24`.

#### OSPF

En `FibraNet` y `AndinaCom` se ejecutó `show ip ospf neighbor` y se confirmó que todas las adyacencias se encuentran en estado FULL. Después se revisó la tabla de enrutamiento con `show ip route` en los equipos internos de ambos ISPs y se comprobó la presencia de rutas de tipo O E2 hacia los bloques de los otros ISPs. Estas rutas existen porque el borde de cada sistema autónomo redistribuye BGP dentro de OSPF.

#### EIGRP

En el hub `MoonLink` se ejecutó `show ip eigrp neighbors` y se verificó que aparecen los cuatro vecinos correspondientes a los spokes. En `SW_ML_Soporte_Central`, `SW_ML_Seguridad_Central`, `R_ML_Soporte_Sucursal` y `R_ML_Seguridad_Sucursal` se ejecutó `show ip route` y se comprobó que cada uno recibe la ruta por defecto `D*EX 0.0.0.0/0` inyectada por el hub.

### 10.2 Verificación de capa 2 y alta disponibilidad

#### LACP

En todos los switches que utilizan port-channels se ejecutó `show etherchannel summary`. Se verificó que los port-channels `Po1` y `Po2` aparecen en estado RU, y que los puertos miembros están marcados con la bandera P, lo que confirma que se encuentran agrupados y activos. Se revisaron los equipos de FibraNet, AndinaCom y MoonLink.

#### VLANs y trunks

En AndinaCom se ejecutó `show vlan brief` para confirmar que las VLAN 30, 40 y 70 existen en todos los switches, y `show interfaces trunk` para comprobar que los enlaces troncales permiten únicamente esas tres VLANs. Se verificó además el estado de Spanning Tree con `show spanning-tree summary`, confirmando que `SW_AC_1` es raíz para las VLAN 30 y 70, y que `SW_AC_2` es raíz para la VLAN 40.

#### HSRP

Se ejecutó `show standby brief` en `SW_AC_1` y `SW_AC_2`. Se comprobó que `SW_AC_1` se encuentra en estado Active para las VLAN 30 y 70, y en estado Standby para la VLAN 40. En `SW_AC_2` se comprobó el comportamiento complementario, con estado Active para la VLAN 40 y Standby para las VLAN 30 y 70.

### 10.3 Prueba de conmutación HSRP

La prueba de conmutación se realizó siguiendo estos pasos.

1. Desde `PC_AC_Ventas_1` se inició un ping continuo hacia el servidor `172.16.14.130` con el comando `ping -t 172.16.14.130`. Se confirmó que las respuestas llegaban de forma estable.
2. En `SW_AC_1`, que es el gateway activo de la VLAN 30, se deshabilitó la interfaz hacia el core con los comandos `configure terminal`, `interface gigabitEthernet 1/0/5` y `shutdown`.
3. Durante la falla se observó una pérdida momentánea de paquetes en el ping continuo, que se recuperó automáticamente a los pocos segundos.
4. En `SW_AC_2` se ejecutó `show standby brief` y se confirmó que asumió el rol Active para la VLAN 30.
5. Se restauró la interfaz en `SW_AC_1` con el comando `no shutdown`. Después de unos segundos, y gracias a `preempt`, `SW_AC_1` recuperó el rol Active en la VLAN 30, lo cual se confirmó con `show standby brief`.

### 10.4 Verificación de DHCP, DNS y servicio web

**DHCP.** Se configuró una PC de cada departamento en modo DHCP y se verificó con `ipconfig /all` que recibiera dirección IP, máscara, gateway y servidor DNS correctos para su subred. Se comprobó en FibraNet con los hosts de Administración y Atención, en AndinaCom con los hosts de Ventas y Facturación, y en MoonLink con los hosts de Soporte Central, Seguridad Central y ambas sucursales. Se verificó también que la laptop inalámbrica `LAP_ML_Soporte_1` obtiene una dirección del pool `ML_SOPORTE`. En todos los casos el servidor DNS asignado fue `172.16.14.130`.

**DNS y servicio web.** Desde las PCs de cada ISP se abrió el navegador web y se accedió a `http://www.proyecto2_202300694.com` y a `https://www.proyecto2_202300694.com`. En ambos casos la página se mostró correctamente con el nombre y el carné del estudiante, lo que confirma que la resolución DNS, el enrutamiento entre ISPs y los servicios HTTP y HTTPS funcionan correctamente. Esta prueba también valida que las ACLs permiten el tráfico DNS y web esperado.

### 10.5 Matriz de pruebas de ping

La siguiente matriz resume el resultado esperado de cada prueba, de acuerdo con la política de ACLs.

| Desde | Hacia | Resultado esperado |
|:---|:---|:---:|
| Seguridad, central y sucursal | Cualquier departamento | Exitoso |
| Cualquier departamento | Seguridad | Bloqueado |
| Soporte, central y sucursal | Administración, Atención, Ventas y Facturación | Exitoso |
| Administración | Soporte, Atención, Ventas y Facturación | Exitoso |
| Atención | Ventas | Exitoso |
| Atención | Facturación | Bloqueado |
| Facturación | Ventas | Exitoso |
| Facturación | Atención | Bloqueado |
| Ventas | Facturación y Atención | Exitoso |
| Cualquier dispositivo | www.proyecto2_202300694.com por HTTP y HTTPS | Página web |

#### Pruebas desde Seguridad

Desde `PC_ML_Seguridad_Central` y `PC_ML_Seguridad_Sucursal` se ejecutó ping hacia un host de cada uno de los demás departamentos, que son Administración, Atención, Ventas, Facturación y Soporte, tanto central como de sucursal. Todas las pruebas fueron exitosas, lo que confirma que Seguridad puede iniciar tráfico hacia cualquier destino y que las respuestas regresan gracias a las entradas `echo-reply` de las ACLs de los demás departamentos.

#### Pruebas hacia Seguridad

Se ejecutó ping hacia los hosts de Seguridad Central y Seguridad Sucursal desde `PC_FN_Administracion_1`, `PC_FN_Atencion_1`, `PC_AC_Ventas_1`, `PC_AC_Facturacion_1` y `PC_ML_Soporte_Central`. En todos los casos la prueba falló con el mensaje de destino inalcanzable o de tiempo de espera agotado. Esto confirma que ningún departamento, incluidos Soporte y Administración, puede iniciar tráfico hacia Seguridad. Se revisó además `show access-lists` en los gateways de origen y se observó el incremento de los contadores de las entradas `deny ip` hacia las subredes de Seguridad.

#### Pruebas desde Soporte

Desde `PC_ML_Soporte_Central`, `PC_ML_Soporte_Sucursal` y la laptop inalámbrica `LAP_ML_Soporte_1` se ejecutó ping hacia hosts de Administración, Atención, Ventas y Facturación. Todas las pruebas fueron exitosas, lo que confirma que Soporte tiene comunicación con los demás departamentos, excepto hacia Seguridad, donde la prueba fue bloqueada como se documentó anteriormente. Se verificó que la laptop, aun estando conectada por Wi-Fi, recibe el mismo tratamiento que los equipos cableados de la VLAN 50.

#### Pruebas desde Administración

Desde `PC_FN_Administracion_1` se ejecutó ping hacia hosts de Soporte, Atención, Ventas y Facturación. Todas las pruebas fueron exitosas, mientras que la prueba hacia Seguridad resultó bloqueada.

#### Pruebas desde Atención

Desde `PC_FN_Atencion_1` se ejecutó ping hacia un host de Ventas, con resultado exitoso, y hacia un host de Facturación, con resultado bloqueado. Esto confirma que la ACL de Atención al Cliente restringe correctamente su alcance lateral en la red.

#### Pruebas desde Facturación

Desde `PC_AC_Facturacion_1` se ejecutó ping hacia un host de Ventas, con resultado exitoso, y hacia un host de Atención, con resultado bloqueado, lo que valida que la restricción entre Facturación y Atención se aplica en ese sentido.

#### Pruebas desde Ventas

Desde `PC_AC_Ventas_1` se ejecutó ping hacia hosts de Facturación y de Atención. Ambas pruebas fueron exitosas, lo que confirma que Ventas puede alcanzar a ambos departamentos y que las respuestas regresan correctamente gracias a las entradas `echo-reply` de sus ACLs.

### 10.6 Simulación en Packet Tracer

Se cambió Packet Tracer a Simulation Mode y se filtró por protocolo para observar el funcionamiento de cada servicio. En cada caso se abrió la PDU correspondiente y se analizaron las capas del modelo OSI involucradas.

- **DHCP:** se observó el proceso DORA completo, que consiste en Discover, Offer, Request y Acknowledge. Se identificó cómo el gateway reenvía la solicitud como unicast hacia `172.16.24.150` mediante `ip helper-address`, y cómo el servidor elige el pool según la dirección del gateway que la reenvía.
- **DNS:** se observó la consulta enviada desde la PC hacia `172.16.14.130` por UDP puerto 53 y la respuesta con el registro A del dominio.
- **HTTP y HTTPS:** se observó el establecimiento de la conexión TCP hacia el servidor de FibraNet, el envío de la solicitud web y la respuesta con la página `index.html`.
- **OSPF:** se observaron los paquetes Hello y de intercambio de rutas entre los dispositivos de FibraNet y de AndinaCom.
- **EIGRP:** se observaron los paquetes Hello y de actualización entre el hub y los spokes de MoonLink.
- **BGP:** se observaron los mensajes entre los tres bordes, incluyendo el establecimiento de las sesiones y el intercambio de las rutas de cada sistema autónomo.

## 11. Análisis del tráfico con Wireshark

### 11.1 Entorno de captura

La captura se realizó dentro de una máquina virtual con Lubuntu, con la red en modo NAT, de modo que el tráfico corresponde únicamente al generado por la VM y no por el equipo anfitrión. Se realizó una única captura que contiene los cuatro escenarios solicitados y se guardó como `Proyecto_2/Wireshark/captura_wireshark_202300694.pcapng`.

Comandos utilizados para generar el tráfico:

```
curl -v http://example.com
dig @8.8.8.8 google.com
nslookup google.com 1.1.1.1
curl -v https://example.com
ping -c 4 8.8.8.8
```

![Archivo .pcapng abierto en Wireshark](imagenes/00_archivo_pcapng.png)


---

### 11.2 Three-way handshake TCP

Se generó con `curl -v http://example.com` y se filtró con `tcp.port == 80`.

**Lista de paquetes del handshake.** Se observan los tres primeros paquetes de la conexión: `[SYN]` enviado por el cliente, `[SYN, ACK]` enviado por el servidor y `[ACK]` enviado por el cliente. Después aparecen la petición `GET / HTTP/1.1`, la respuesta del servidor y el cierre de la conexión con `FIN`.

**Detalle del paquete SYN.** Se muestran desplegadas todas las capas del paquete:
- **Ethernet II (capa 2):** MAC de origen y MAC de destino. La MAC de destino corresponde al gateway, porque el servidor está fuera de la red local.
- **IPv4 (capa 3):** direcciones IP de origen y destino, TTL y el campo de protocolo con valor 6 (TCP).
- **TCP (capa 4):** puerto de origen efímero, puerto de destino 80, flags con el bit SYN activo, número de secuencia relativo 0 y número de confirmación 0.

**Detalle del paquete SYN-ACK.** El servidor responde con los bits SYN y ACK activos. Su número de confirmación es 1, es decir, el número de secuencia del cliente más uno, y elige su propio número de secuencia inicial.

**Detalle del paquete ACK.** El cliente confirma con el bit ACK activo. Su número de secuencia es 1 y su número de confirmación es el del servidor más uno. Con este paquete la conexión queda establecida y el cliente ya puede enviar la petición HTTP.

![Lista de paquetes: SYN, SYN-ACK, ACK](imagenes/01_tcp_lista.png)

---

### 11.3 Resolución DNS

Se generó con `dig @8.8.8.8 google.com` y `nslookup google.com 1.1.1.1`, y se filtró con `dns`.

**Lista de paquetes DNS.** Se observan las consultas `Standard query` y sus respuestas `Standard query response`, enviadas al servidor público indicado en cada comando.

**Detalle de la consulta DNS.** Se muestran desplegadas las capas del paquete:
- **Ethernet II (capa 2):** MAC de origen y MAC de destino (el gateway).
- **IPv4 (capa 3):** direcciones IP de origen y destino, con el protocolo 17 (UDP).
- **UDP (capa 4):** puerto de origen efímero y puerto de destino 53. Al ser UDP, no hay handshake; la consulta es un único datagrama.
- **DNS (capa 7):** identificador de transacción, el nombre consultado (`google.com`) y el tipo de registro solicitado (`A`).

![Lista de paquetes DNS](imagenes/02_dns_lista.png)

---

### 11.4 HTTP frente a HTTPS

#### 11.4.1 HTTP

Se generó con `curl -v http://example.com` y se filtró con `http`.

**Petición y respuesta HTTP.** Se observan la petición `GET / HTTP/1.1` y la respuesta `HTTP/1.1 200 OK`, ambas en texto plano.

![Petición y respuesta HTTP](imagenes/01_tcp_lista.png)

**Follow TCP Stream de HTTP.** Al seguir el flujo TCP se puede leer el contenido completo de la comunicación: las cabeceras de la petición, las de la respuesta y el HTML de la página. Esto demuestra que HTTP no protege la información.

#### 11.4.2 HTTPS

Se generó con `curl -v https://example.com` y se filtró con `tls`.

**Handshake TLS.** Se observan los mensajes del establecimiento de la sesión segura: `Client Hello`, `Server Hello`, `Certificate` y el cambio a cifrado (`Change Cipher Spec`).


**Detalle del Client Hello.** Se muestran desplegados `Transport Layer Security` y `Handshake Protocol`, donde aparecen la versión de TLS soportada por el cliente y la lista de suites de cifrado que ofrece al servidor.

**Detalle del Server Hello y del certificado.** Se observan la suite de cifrado elegida por el servidor y el certificado que presenta para autenticarse.

**Application Data.** Después del handshake, los paquetes aparecen como `Application Data`, cuyo contenido es ilegible.

**Follow TCP Stream de HTTPS.** Al seguir el flujo TCP solo se obtiene texto ilegible, a diferencia de HTTP.

**¿Por qué el contenido aparece cifrado?** Durante el handshake TLS, cliente y servidor acuerdan una suite de cifrado y derivan claves de sesión. Los datos posteriores viajan cifrados con esas claves, que solo conocen ambos extremos. Quien captura el tráfico puede ver los paquetes, pero no leer la petición ni la respuesta.

![Handshake TLS 1](imagenes/03_tls_handshake.png)
![Handshake TLS 2](imagenes/04_tls_handshake.png)
![Handshake TLS 3](imagenes/05_tls_handshake.png)

---

### 11.5 ICMP

Se generó con `ping -c 4 8.8.8.8` y se filtró con `icmp`.

**Echo Request y Echo Reply.** Se observan cuatro pares de paquetes: cada `Echo (ping) request` enviado por la VM y su `Echo (ping) reply` recibido desde `8.8.8.8`.


**Detalle de un Echo Request.** Se muestran desplegadas las capas del paquete:
- **Ethernet II (capa 2):** MAC de origen y MAC de destino (el gateway).
- **IPv4 (capa 3):** direcciones IP de origen y destino, TTL y protocolo 1 (ICMP). ICMP viaja directamente sobre IP, sin capa de transporte.
- **ICMP:** tipo 8 (Echo request), código 0, identificador y número de secuencia.

**Detalle de un Echo Reply.** Se muestra el tipo 0 (Echo reply) y los mismos identificador y número de secuencia de la petición, que permiten asociar cada respuesta con su petición.

![Echo Request y Echo Reply](imagenes/06_icmp_lista.png)

---

### 11.6 Conclusiones

- El **handshake TCP** establece la conexión con tres paquetes (SYN, SYN-ACK y ACK) y sincroniza los números de secuencia de ambos extremos.
- **DNS** utiliza UDP en el puerto 53, con una consulta y una respuesta que devuelve el registro solicitado junto con su TTL.
- **HTTP** expone el contenido en texto plano, mientras que **HTTPS** lo protege mediante un handshake TLS previo.
- **ICMP** opera directamente sobre IP y permite verificar la conectividad mediante Echo Request y Echo Reply.
- Los cuatro escenarios se encuentran en el archivo `captura_wireshark_202300694.pcapng`.

## 12. Conclusiones

La red implementada integra tres sistemas autónomos con topologías y protocolos de enrutamiento distintos, y logra conectividad completa entre ellos mediante eBGP. El uso de VLSM permitió aprovechar de manera eficiente cada bloque `/24`, ajustando el tamaño de cada subred a las necesidades reales de hosts y enlaces.

Las ACLs extendidas, aplicadas en sentido inbound sobre cada gateway, implementan la política de comunicación entre departamentos, y la regla que impide iniciar tráfico hacia Seguridad se resolvió de forma precisa combinando entradas established, echo-reply y deny. HSRP, junto con Rapid PVST y los EtherChannels LACP, ofrece alta disponibilidad en AndinaCom, y la centralización de DHCP, DNS y web simplifica la administración de la red completa.

Las pruebas de conectividad, de enrutamiento, de alta disponibilidad y de servicios documentadas en este manual validan que la solución cumple con los requerimientos del proyecto.