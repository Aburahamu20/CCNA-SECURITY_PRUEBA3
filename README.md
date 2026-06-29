# 🔒 Configuración de Cisco ASA como Firewall — Packet Tracer

![Cisco](https://img.shields.io/badge/Cisco-ASA%205506--X-1BA0D7?logo=cisco&logoColor=white)
![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-Lab-005073)
![IOS](https://img.shields.io/badge/IOS-15.1(4)M4-blue)
![Estado](https://img.shields.io/badge/Estado-Completo-success)

Laboratorio de firewall con **Cisco ASA 5506-X**: NAT/PAT, DHCP, VLANs con trunking, VPN site-to-site IPsec y endurecimiento (MPF, NAT estático, Telnet).

> **Integrantes del grupo**
> - Integrante 1: _______________________
> - Integrante 2: _______________________
> - Integrante 3: _______________________

---

## 📋 Tabla de contenidos

- [Topología](#-topología)
- [Direccionamiento](#-direccionamiento)
- [A. NAT y DHCP en el ASA](#a-nat-y-dhcp-en-el-asa)
- [B. Trunk, VLANs y DHCP](#b-trunk-vlans-y-dhcp)
- [C. VPN site-to-site R1↔R2](#c-vpn-site-to-site-r1r2)
- [D. Seguridad en el ASA](#d-seguridad-en-el-asa)
- [Verificación](#-verificación)
- [Limitaciones del simulador](#-limitaciones-del-simulador)

---

## 🗺️ Topología

```
            209.168.200.224/29 (OUTSIDE)        209.168.200.232/30 (wan-r2)
   ┌──────┐      Gig0/1   Gig1/1 ┌─────────┐ Gig1/2   Gig0/1      ┌──────┐
   │  R1  ●──────────────────────●  ASA0   ●──────────────────────●  R2  │
   │ 1941 │                      │ 5506-X  │                      │ 1941 │
   └──┬───┘                      └──┬───┬──┘                      └──┬───┘
  Lo0 │192.168.10.1            Gig1/8   Gig1/7                  G0/0 │10.10.40.1
      │                           │       │                         │
                            ┌─────┴──┐ ┌──┴─────┐              ┌─────┴────┐
                            │   S1   │ │   S2   │              │   PC     │
                            │ 2960   │ │ 2960   │              │10.10.40.10│
                            └───┬────┘ └───┬────┘              └──────────┘
                          Server-PT      PC-B (192.168.1.10)
                          192.168.2.3
                            (DMZ)         (INSIDE)
                                  S1 ●──── Gig0/1 trunk ────● S2
                                       (VLAN 100,200,300)
```

**Zonas de seguridad del ASA**

| Interfaz | nameif | Nivel | Conecta con |
|---|---|---|---|
| Gig1/1 | `outside` | 0 | R1 |
| Gig1/2 | `wan-r2` | 50 | R2 |
| Gig1/7 | `inside` | 100 | S2 → PC-B |
| Gig1/8 | `dmz` | 50 | S1 → Server |

> ℹ️ La interfaz hacia R2 se llama **`wan-r2`** (no `outside2`) porque esta imagen de PT confunde el NAT cuando dos interfaces tienen nombres con el mismo prefijo (`outside`/`outside2`). Además se le asignó **nivel 50** (distinto de `outside`=0) porque el comando `same-security-traffic` no existe en esta imagen, y así el tráfico R1↔R2 puede cruzar el ASA mediante una ACL.

---

## 🌐 Direccionamiento

| Segmento | Red | Dispositivo | Interfaz | IP |
|---|---|---|---|---|
| OUTSIDE | 209.168.200.224/29 | R1 | G0/1 | 209.168.200.225 |
| | | ASA | G1/1 `outside` | 209.168.200.226 |
| Enlace R2 | 209.168.200.232/30 | ASA | G1/2 `wan-r2` | 209.168.200.233 |
| | | R2 | G0/1 | 209.168.200.234 |
| INSIDE | 192.168.1.0/24 | ASA | G1/7 `inside` | 192.168.1.1 |
| | | PC-B | Fa0 | 192.168.1.10 (fija) |
| DMZ | 192.168.2.0/24 | ASA | G1/8 `dmz` | 192.168.2.1 |
| | | Server | Fa0 | 192.168.2.3 |
| LAN R1 (VPN) | 192.168.10.0/24 | R1 | Lo0 | 192.168.10.1 |
| LAN R2 (VPN) | 10.10.40.0/24 | R2 | G0/0 | 10.10.40.1 |
| | | PC (R2) | — | 10.10.40.10 |
| VLAN 100 | 192.168.100.0/24 | S2 | SVI Vlan100 | 192.168.100.1 |
| VLAN 200 | 192.168.200.0/24 | S2 | SVI Vlan200 | 192.168.200.1 |
| VLAN 300 | 192.168.30.0/24 | S2 | SVI Vlan300 | 192.168.30.1 |

**IP pública libre usada para el NAT estático de la DMZ:** `209.168.200.228`

---

## Configuración base del ASA

```cisco
hostname ASA0
!
interface GigabitEthernet1/1
 nameif outside
 security-level 0
 ip address 209.168.200.226 255.255.255.248
 no shutdown
!
interface GigabitEthernet1/2
 nameif wan-r2
 security-level 50
 ip address 209.168.200.233 255.255.255.252
 no shutdown
!
interface GigabitEthernet1/7
 nameif inside
 security-level 100
 ip address 192.168.1.1 255.255.255.0
 no shutdown
!
interface GigabitEthernet1/8
 nameif dmz
 security-level 50
 ip address 192.168.2.1 255.255.255.0
 no shutdown
!
route outside 0.0.0.0 0.0.0.0 209.168.200.225
route outside 192.168.10.0 255.255.255.0 209.168.200.225
route wan-r2 10.10.40.0 255.255.255.0 209.168.200.234
```

> ⚠️ En el ASA de esta versión de PT, `exit` dentro de un sub-modo te saca hasta EXEC (y dos seguidos te desloguean). Pega los bloques **sin `exit`** y cierra con `end`.

---

## A. NAT y DHCP en el ASA

### A.2 / D.1 — PAT de la red inside

```cisco
object network INSIDE-NAT
 subnet 192.168.1.0 255.255.255.0
 nat (inside,outside) dynamic interface
```

### A.4 — DHCP para PC-B

```cisco
dhcpd address 192.168.1.5-192.168.1.36 inside
dhcpd dns 8.8.8.8 interface inside
```

> ❗ **`dhcpd enable inside` no funciona en el ASA 5506-X de esta versión de PT** (devuelve `need to define address pool range first` incluso con el equipo reseteado). La config queda como evidencia y **PC-B se configura con IP fija `192.168.1.10`**. Ver [Limitaciones](#-limitaciones-del-simulador).

---

## B. Trunk, VLANs y DHCP

> Requiere un cable extra: **S1 Gig0/1 ↔ S2 Gig0/1** (los Gig0/2 ya van al ASA).

### B.1 — VLANs y trunk (en S1 **y** S2)

```cisco
vlan 100
vlan 200
vlan 300
!
interface GigabitEthernet0/1
 switchport mode trunk
 switchport trunk allowed vlan 100,200,300
 no shutdown
```

### B.2 — Interfaces VLAN (SVIs) en S2

```cisco
interface vlan 100
 ip address 192.168.100.1 255.255.255.0
 no shutdown
interface vlan 200
 ip address 192.168.200.1 255.255.255.0
 no shutdown
interface vlan 300
 ip address 192.168.30.1 255.255.255.0
 no shutdown
```

### B.3 — Servidor DHCP para VLAN100 (`.100`–`.131`) en S2

```cisco
ip dhcp excluded-address 192.168.100.1 192.168.100.99
ip dhcp excluded-address 192.168.100.132 192.168.100.254
!
ip dhcp pool VLAN100
 network 192.168.100.0 255.255.255.0
 default-router 192.168.100.1
 dns-server 8.8.8.8
```

---

## C. VPN site-to-site R1↔R2

### C.0 — Activar licencia de seguridad (en R1 **y** R2)

Los comandos `crypto` requieren el paquete `securityk9`:

```cisco
license boot module c1900 technology-package securityk9
! aceptar EULA con: yes
end
write memory
reload
```

### C.1 — Permitir el cruce R1↔R2 en el ASA

Como `same-security-traffic` no existe en esta imagen, se usa **nivel de seguridad distinto + ACL**:

```cisco
! (wan-r2 ya está en nivel 50)
access-list OUTSIDE-IN extended permit ip host 209.168.200.225 host 209.168.200.234
access-group OUTSIDE-IN in interface outside
```

### C.2 — IPsec en R1

```cisco
crypto isakmp policy 10
 encryption aes
 hash sha
 authentication pre-share
 group 2
 lifetime 86400
exit
crypto isakmp key VPNKEY123 address 209.168.200.234
access-list 110 permit ip 192.168.10.0 0.0.0.255 10.10.40.0 0.0.0.255
crypto ipsec transform-set TS esp-aes esp-sha-hmac
crypto map VPNMAP 10 ipsec-isakmp
 set peer 209.168.200.234
 set transform-set TS
 match address 110
exit
interface GigabitEthernet0/1
 crypto map VPNMAP
```

### C.2 — IPsec en R2 (espejo)

```cisco
crypto isakmp policy 10
 encryption aes
 hash sha
 authentication pre-share
 group 2
 lifetime 86400
exit
crypto isakmp key VPNKEY123 address 209.168.200.225
access-list 110 permit ip 10.10.40.0 0.0.0.255 192.168.10.0 0.0.0.255
crypto ipsec transform-set TS esp-aes esp-sha-hmac
crypto map VPNMAP 10 ipsec-isakmp
 set peer 209.168.200.225
 set transform-set TS
 match address 110
exit
interface GigabitEthernet0/1
 crypto map VPNMAP
```

> 🔑 La **clave debe ser idéntica** en ambos (`VPNKEY123`). En esta versión de IOS, `crypto ipsec transform-set` **no** entra a sub-modo: no pongas `exit` después.

### C.3 — MPF para ICMP (en el ASA)

```cisco
policy-map global_policy
 class inspection_default
  inspect icmp
```

### C.4 — Verificación

Ping extendido desde R1 (no soporta `ping ... source` en línea; usar el interactivo):

```
R1# ping
  Target IP address: 10.10.40.1
  Extended commands [n]: y
  Source address or interface: 192.168.10.1
```

```cisco
R1# show crypto isakmp sa     ! → estado QM_IDLE / ACTIVE
R1# show crypto ipsec sa      ! → #pkts encaps > 0
```

> ⚠️ El túnel **negocia correctamente** (Fase 1 y 2 en `QM_IDLE`, R1 cifra: `encaps>0`), pero el **ping de datos no completa** porque el ASA de Packet Tracer **no transita ESP** en pass-through (`inspect ipsec-pass-thru` no disponible). Ver [Limitaciones](#-limitaciones-del-simulador).

---

## D. Seguridad en el ASA

### D.1 — PAT de inside por la IP de outside
✅ Ya cubierto por `INSIDE-NAT` (sección A.2).

### D.2 — MPF inspección ICMP
✅ Ya cubierto por `inspect icmp` (sección C.3).

### D.3 — NAT estático del servidor DMZ

```cisco
object network DMZ-SERVER
 host 192.168.2.3
 nat (dmz,outside) static 209.168.200.228
!
access-list OUTSIDE-IN extended permit ip any host 192.168.2.3
access-group OUTSIDE-IN in interface outside
```

### D.4 — Telnet al ASA desde 10.10.40.0/24

```cisco
passwd cisco123
telnet 10.10.40.0 255.255.255.0 wan-r2
telnet timeout 10
```

Prueba desde el PC `10.10.40.10` (detrás de R2):
```
C:\> telnet 209.168.200.233      ! Password: cisco123  →  ASA0>
```

---

## ✅ Verificación

| # | Comando | Resultado esperado | Estado |
|---|---|---|---|
| A | `show nat` / `show xlate` | PAT `192.168.1.10 → 209.168.200.226` | ✅ |
| A | PC-B IP | `192.168.1.10` (fija) | ⚠️ ver nota |
| B | `show interfaces trunk` | Gig0/1 trunk, VLAN 100/200/300 | ✅ |
| B | `show ip dhcp pool` (S2) | Pool VLAN100 activo | ✅ |
| C | `show crypto isakmp sa` | `QM_IDLE / ACTIVE` (R1 y R2) | ✅ |
| C | `show crypto ipsec sa` | `#pkts encaps > 0` | ✅ |
| D.3 | `ping 209.168.200.228` (R1) | 100% (5/5) | ✅ |
| D.4 | `telnet 209.168.200.233` (PC) | Acceso `ASA0>` | ✅ |

---

## ⚠️ Limitaciones del simulador

Dos puntos no completan al 100% por límites del **ASA 5506-X en Packet Tracer**, no por error de configuración. Ambos quedan **configurados y demostrados parcialmente**:

| # | Limitación | Evidencia / workaround |
|---|---|---|
| 1 | **`dhcpd enable` no funciona** en el ASA 5506-X de PT (`need to define address pool range first`, incluso tras `write erase` + `reload`). | Config DHCP dejada como evidencia; **PC-B con IP fija** `192.168.1.10`. |
| 2 | **El ASA no transita ESP** (protocolo 50) en pass-through; `inspect ipsec-pass-thru` no existe en la imagen. | VPN **negociada**: `show crypto isakmp sa` = `QM_IDLE`, `show crypto ipsec sa` con `encaps>0`. IKE (UDP 500) sí cruza. |

---

## 📝 Notas

- ASA: `Cisco Adaptive Security Appliance Software Version 9.6(1)`, modelo `ASA5506` (Security Plus).
- Routers: `Cisco 1941`, IOS `15.1(4)M4` con `securityk9`.
- VLAN300 usa la red `192.168.30.0/24` porque `300` no es un octeto IP válido.
- Recuerda hacer `write memory` en **ASA, R1, R2, S1 y S2** antes de guardar el `.pkt`.
