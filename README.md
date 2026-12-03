<div align="center">

# 🔥 Laboratorio de seguridad perimetral con pfSense

**Red segmentada WAN / LAN / DMZ protegida con pfSense: política *deny-all*, rate limiting anti-DoS, VPN de acceso remoto con OpenVPN e IDS/IPS con Suricata que bloquea al atacante de forma automática.**

![pfSense](https://img.shields.io/badge/pfSense-CE-212121?style=flat-square&logo=pfsense&logoColor=white)
![Suricata](https://img.shields.io/badge/Suricata-IDS%2FIPS-EF3B2D?style=flat-square)
![OpenVPN](https://img.shields.io/badge/OpenVPN-UDP%201194-EA7E20?style=flat-square&logo=openvpn&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-Lab-183A61?style=flat-square&logo=virtualbox&logoColor=white)
![Kali](https://img.shields.io/badge/Kali-Red%20Team-557C94?style=flat-square&logo=kalilinux&logoColor=white)

</div>

---

## 📌 Resumen

| | |
|---|---|
| **Escenario** | Red de una plataforma de servicios financieros en línea (`securebank.local`) con un servidor web en la DMZ, expuesta a SYN flood con IP falsas (spoofing), escaneos y servicios en texto plano |
| **Qué monté** | pfSense como único punto de control entre zonas, reglas *deny-all* con límites de conexión por host, OpenVPN para acceso remoto, Suricata (ET Open) en modo IPS y VLANs por departamento |
| **Cómo lo validé** | Ciclo **atacar → proteger → volver a atacar** desde Kali: hping3, nmap, FTP y curl antes y después de cada control |
| **Resultado** | El SYN flood que tumbaba el sitio queda bloqueado en el firewall, la superficie expuesta pasa de 3 servicios a solo web, y Suricata bloquea la IP del atacante en cuanto detecta actividad maliciosa |

---

## 🧱 Topología

```mermaid
flowchart LR
    K1["Kali (atacante externo)<br/>10.0.0.4"] -->|WAN 10.0.0.0/24| PF
    VPN["Cliente OpenVPN<br/>tun0 10.8.0.2"] -.->|UDP 1194| PF
    PF{{"pfSense<br/>WAN 10.0.0.3<br/>LAN 192.168.10.1<br/>DMZ 192.168.20.1<br/>+ Suricata IPS"}}
    PF -->|LAN 192.168.10.0/24| K2["Kali (usuario interno)<br/>192.168.10.100"]
    PF -->|DMZ 192.168.20.0/24| SRV["srv-private · Ubuntu<br/>192.168.20.10<br/>Apache · SSH"]
    PF -->|VLAN 30 / 40| V["Empleados · Invitados"]
```

| Zona | Red | Gateway (pfSense) | Equipo | Función |
|---|---|---|---|---|
| WAN | `10.0.0.0/24` | `10.0.0.3` | Kali `10.0.0.4` | Atacante externo / salida a Internet |
| LAN | `192.168.10.0/24` | `192.168.10.1` | Kali `192.168.10.100` | Usuarios y administración |
| DMZ | `192.168.20.0/24` | `192.168.20.1` | Ubuntu `192.168.20.10` | Servidor web |
| Túnel VPN | `10.8.0.0/24` | servidor UDP 1194 | cliente `10.8.0.2` | Acceso remoto cifrado |
| VLAN 30 / 40 | sobre `em1` (LAN) | — | — | Empleados / Invitados |

Todo corre en VirtualBox: pfSense CE, un Ubuntu Server en la DMZ y Kali Linux como atacante.

![Interfaces](img/01-interfaces-wan-lan-dmz.png)

---

## 1️⃣ Línea base: el ataque sin defensas

Antes de configurar nada, ataqué el servidor para medir el impacto real.

| SYN flood con IP de origen aleatorias (`hping3 --rand-source`) | El sitio deja de responder |
|:---:|:---:|
| ![](img/06-syn-flood-ips-falsas.png) | ![](img/07-servicio-caido.png) |

`nmap -sS -sV -O` mostraba FTP (vsftpd 3.0.5), SSH y Apache abiertos y anunciando su versión:

![nmap antes](img/08-nmap-antes.png)

---

## 2️⃣ Firewall: *deny-all* + rate limiting

Política de la interfaz **LAN** (las reglas se evalúan de arriba hacia abajo):

| # | Acción | Origen | Destino | Puerto | Nota |
|:---:|---|---|---|---|---|
| 1 | ✅ Pass | LAN subnets | DMZ subnets | 80–443 | Con límites de conexión (anti-DoS) |
| 2 | ❌ Block | LAN subnets | DMZ subnets | * | Todo lo demás hacia la DMZ |
| 3 | ✅ Pass | LAN subnets | * | * | Salida a Internet |

Usar `LAN subnets` como origen descarta automáticamente paquetes con IP falsa (anti-spoofing).

| Rate limiting por host | Orden final de reglas |
|:---:|:---:|
| ![](img/04-rate-limiting.png) | ![](img/05-orden-reglas-lan.png) |

| Parámetro | Valor |
|---|---|
| Max. src. states | `100` estados por host |
| Max. src. conn. rate | `50` conexiones nuevas cada `5` s |

Reglas de la **DMZ**: ICMP para conectividad con la LAN, HTTP/HTTPS y DNS de salida; nada más.

![Reglas DMZ](img/02-reglas-dmz.png)

Detalle de todas las reglas en [`docs/reglas-firewall.md`](docs/reglas-firewall.md).

### Resultado

| El log de pfSense descarta el flood de `192.168.10.100` | FTP rechazado, ICMP flood sin efecto y la web sigue respondiendo |
|:---:|:---:|
| ![](img/09-log-firewall-bloqueo.png) | ![](img/10-ataques-mitigados.png) |

Superficie expuesta después del filtrado: **solo 80/tcp**, el resto `filtered`.

![nmap después](img/11-nmap-despues.png)

---

## 3️⃣ VPN de acceso remoto (OpenVPN)

Servidor OpenVPN en pfSense escuchando en **WAN, UDP 1194**, con TLS auth y DH de 2048 bits. El usuario `vpnremoto` se autentica con **certificado + usuario/contraseña** (dos factores).

| Servidor | Reglas automáticas (WAN + túnel) | Usuario con certificado |
|:---:|:---:|:---:|
| ![](img/12-openvpn-servidor.png) | ![](img/13-openvpn-reglas.png) | ![](img/14-openvpn-usuario.png) |

Exporté el perfil con *Client Export Utility* y conecté desde Kali en el lado WAN: el cliente recibe `tun0 10.8.0.2` y alcanza el servidor de la DMZ por el túnel.

![VPN conectada](img/16-openvpn-conectado.png)

---

## 4️⃣ IDS/IPS con Suricata

1. Instalé el paquete Suricata en pfSense y activé las reglas **ET Open** con actualización diaria.
2. Primero en **modo IDS** (solo alertas) para ver qué detectaba al repetir los ataques.
3. Luego **modo IPS**: *Block Offenders* + *Kill States*, y saqué al host atacante de la *Pass List* (de `192.168.10.0/24` a `192.168.10.1/32`).

| ET Open | Alertas en modo IDS | Modo IPS |
|:---:|:---:|:---:|
| ![](img/18-suricata-etopen.png) | ![](img/19-suricata-alertas-ids.png) | ![](img/20-suricata-modo-ips.png) |

### Resultado

Suricata bloquea la IP del atacante (`192.168.10.100`, regla `1:2022973`) y nmap ya no ve el servidor:

| Host bloqueado por Suricata | nmap: `0 hosts up` |
|:---:|:---:|
| ![](img/22-suricata-host-bloqueado.png) | ![](img/21-ips-nmap-bloqueado.png) |

---

## 5️⃣ Segmentación y VLANs

Zonas LAN y DMZ separadas por pfSense y dos VLANs sobre la interfaz LAN: **VLAN 30 (Empleados)** y **VLAN 40 (Invitados)**. Desde la LAN solo se alcanza el servidor por 80/443 — sin movimiento lateral.

| VLANs asignadas | Solo 80/443 visibles desde la LAN |
|:---:|:---:|
| ![](img/23-vlans.png) | ![](img/24-segmentacion-nmap.png) |

---

## 🧪 Pruebas de ataque

Comandos en [`scripts/pruebas-ataque.sh`](scripts/pruebas-ataque.sh). Ejecutar **solo en un laboratorio propio**.

| Prueba | Sin defensas | Con pfSense + Suricata |
|---|---|---|
| SYN flood con IP falsas | Web caída (`curl` timeout) | Descartado por el firewall; web disponible |
| ICMP flood | — | Sin impacto |
| Conexión FTP (21) | Credenciales en texto plano | `Connection timed out` |
| `nmap -sS -sV` | 21, 22, 80 abiertos | Solo 80/443; con IPS activo, `0 hosts up` |

---

## 📁 Estructura

```
pfsense-perimeter-lab/
├── README.md
├── docs/
│   └── reglas-firewall.md     # Reglas por interfaz, OpenVPN y Suricata
├── scripts/
│   └── pruebas-ataque.sh      # Comandos de validación (hping3, nmap, curl)
└── img/                       # Capturas de la configuración y resultados
```

---

## 🚀 Próximos pasos

- [ ] Enviar los logs de pfSense y Suricata (EVE JSON) a un SIEM (Wazuh) para correlación.
- [ ] MFA (TOTP vía RADIUS) también en la VPN.
- [ ] Pasar Suricata a modo *Inline* con netmap para cortar sin fuga de paquetes.
- [ ] Respaldo automático del `config.xml` de pfSense.

<sub>Laboratorio propio en VirtualBox. Todas las direcciones son privadas y el dominio `securebank.local` es interno del laboratorio.</sub>
