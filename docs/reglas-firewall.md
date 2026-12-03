# Configuración de pfSense

## Interfaces

| Interfaz | Puerto | IP | Red |
|---|---|---|---|
| WAN | `em0` | `10.0.0.3` | `10.0.0.0/24` |
| LAN | `em1` | `192.168.10.1` | `192.168.10.0/24` |
| DMZ | `em2` | `192.168.20.1` | `192.168.20.0/24` |
| Empleados | VLAN 30 sobre `em1` | — | — |
| Invitados | VLAN 40 sobre `em1` | — | — |
| OpenVPN | `ovpns1` (SRV-VPN) | — | `10.8.0.0/24` |

## Reglas · LAN

| # | Acción | Proto | Origen | Destino | Puerto | Opciones / descripción |
|:---:|---|---|---|---|---|---|
| 0 | Pass | * | * | LAN Address | 80, 443 | Anti-Lockout Rule (gestión del firewall) |
| 1 | Pass | IPv4 TCP | LAN subnets | DMZ subnets | 80–443 | Max. src. states `100` · Max. src. conn. rate `50 / 5 s` |
| 2 | Pass | IPv4 TCP | LAN subnets | * | 22 | SSH de administración, con *Log* activo |
| 3 | Block | IPv4 TCP | LAN subnets | DMZ subnets | * | Todo lo demás hacia la DMZ |
| 4 | Pass | IPv4 * | LAN subnets | * | * | Salida a Internet |

![Regla LAN → DMZ web](../img/03-regla-lan-a-dmz-web.png)

## Reglas · DMZ

| Acción | Proto | Origen | Destino | Puerto | Descripción |
|---|---|---|---|---|---|
| Pass | IPv4 ICMP | DMZ subnets | * | * | Conectividad con la LAN |
| Pass | IPv4 TCP | WAN subnets | * | 80–443 | DMZ a Internet HTTP/HTTPS |
| Pass | IPv4 UDP | DMZ address | * | 53 | DNS |

## Reglas · WAN (creadas por el asistente de OpenVPN)

| Acción | Proto | Destino | Puerto | Descripción |
|---|---|---|---|---|
| Pass | UDP | WAN address | 1194 | Conexión de clientes OpenVPN |
| Pass | * | * | * | Tráfico de clientes dentro del túnel (interfaz OpenVPN) |

## OpenVPN · servidor `SRV-VPN`

| Parámetro | Valor |
|---|---|
| Modo | Remote Access (SSL/TLS + User Auth) |
| Interfaz / protocolo / puerto | WAN · UDP on IPv4 · 1194 |
| TLS authentication | Activado, clave generada automáticamente |
| DH | 2048 bit |
| Red del túnel | `10.8.0.0/24` |
| Usuario | `vpnremoto` con certificado de usuario |
| Exportación | Paquete `openvpn-client-export`, perfil `.ovpn` |

![Client Export](../img/15-openvpn-export.png)

## Suricata

| Parámetro | Valor |
|---|---|
| Paquete | `pfSense-pkg-suricata` (Suricata 8.0.7) |
| Reglas | ET Open Emerging Threats, todas las categorías |
| Actualización | Cada 1 día |
| Interfaz | LAN |
| Block Offenders | ✅ |
| IPS Mode | Legacy Mode |
| Kill States | ✅ |
| Which IP to Block | BOTH |
| Pass List | `default`, ajustada para que la red del atacante no quede excluida (`192.168.10.1/32`) |

![Instalación de Suricata](../img/17-suricata-instalacion.png)
