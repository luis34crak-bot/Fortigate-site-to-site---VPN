# 🔐 VPN Site-to-Site con FortiGate en GNS3

## 📌 Objetivo

En esta práctica implementé una **VPN Site-to-Site** utilizando dispositivos **FortiGate** en GNS3, con el objetivo de permitir la comunicación segura entre dos redes LAN remotas a través de un enlace simulado de Internet.

Con esta configuración logré:

- Conectar dos redes privadas
- Proteger la comunicación mediante IPsec
- Verificar conectividad con `ping` y `traceroute`

---

## 🧩 Topología

```
PC1  ---  FG1  ---  ISP  ---  FG2  ---  PC2
```

- El router ISP simula Internet
- Cada FortiGate protege una red LAN

---

## 🌐 Direccionamiento IP

```
                        [ISP]
        e0/0            e0/1
   100.0.0.1/30    100.0.0.5/30
        │                 │
    port2 (WAN)       port2 (WAN)
  100.0.0.2/30       100.0.0.6/30
     [FG1]              [FG2]
   port1 (LAN)       port1 (LAN)
   7.84.0.1/24       7.84.1.1/24
      │                 │
   LAN 1 (Sitio A)   LAN 2 (Sitio B)
  7.84.0.0/24       7.84.1.0/24
```

### 🔹 LAN 1 (Sitio A)

| Elemento | Valor |
|----------|-------|
| Red | `7.84.0.0/24` |
| PC1 | `7.84.0.10` |
| Gateway | `7.84.0.1` |

### 🔹 LAN 2 (Sitio B)

| Elemento | Valor |
|----------|-------|
| Red | `7.84.1.0/24` |
| PC2 | `7.84.1.10` |
| Gateway | `7.84.1.1` |

### 🔹 FortiGate 1 (FG1)

| Puerto | Rol | IP |
|--------|-----|-----|
| port1 | LAN | `7.84.0.1/24` |
| port2 | WAN | `100.0.0.2/30` |

### 🔹 FortiGate 2 (FG2)

| Puerto | Rol | IP |
|--------|-----|-----|
| port1 | LAN | `7.84.1.1/24` |
| port2 | WAN | `100.0.0.6/30` |

### 🔹 Router ISP

| Interfaz | IP |
|----------|-----|
| e0/0 | `100.0.0.1/30` |
| e0/1 | `100.0.0.5/30` |

---

## ⚙️ Configuración

### 🔹 Router ISP

```
enable
configure terminal

interface e0/0
ip address 100.0.0.1 255.255.255.252
no shutdown

interface e0/1
ip address 100.0.0.5 255.255.255.252
no shutdown

ip route 7.84.0.0 255.255.255.0 100.0.0.2
ip route 7.84.1.0 255.255.255.0 100.0.0.6

end
```

---

### 🖥️ FortiGate 1 (FG1)

**Interfaces**
```
config system interface

edit port1
set mode static
set ip 7.84.0.1/24
set allowaccess ping https ssh
next

edit port2
set mode static
set ip 100.0.0.2/30
set allowaccess ping https ssh
next

end
```

**Ruta por defecto**
```
config router static
edit 1
set dst 0.0.0.0/0
set gateway 100.0.0.1
set device port2
next
end
```

**Ruta hacia la VPN** *(importante)*
```
config router static
edit 2
set dst 7.84.1.0/24
set device "VPN-SITE"
next
end
```
> 📌 Esta ruta permite enviar el tráfico hacia la red remota a través del túnel VPN.

**VPN Fase 1**
```
config vpn ipsec phase1-interface
edit "VPN-SITE"
set interface "port2"
set remote-gw 100.0.0.6
set psksecret vpn123
set net-device enable
next
end
```

**VPN Fase 2**
```
config vpn ipsec phase2-interface
edit "VPN-SITE-P2"
set phase1name "VPN-SITE"
set src-subnet 7.84.0.0 255.255.255.0
set dst-subnet 7.84.1.0 255.255.255.0
next
end
```

**Políticas**
```
config firewall policy

edit 1
set name "LAN_to_VPN"
set srcintf "port1"
set dstintf "VPN-SITE"
set srcaddr "all"
set dstaddr "all"
set action accept
set schedule always
set service ALL
set nat disable
next

edit 2
set name "VPN_to_LAN"
set srcintf "VPN-SITE"
set dstintf "port1"
set srcaddr "all"
set dstaddr "all"
set action accept
set schedule always
set service ALL
set nat disable
next

end
```

---

### 🖥️ FortiGate 2 (FG2)

**Interfaces**
```
config system interface

edit port1
set mode static
set ip 7.84.1.1/24
set allowaccess ping https ssh
next

edit port2
set mode static
set ip 100.0.0.6/30
set allowaccess ping https ssh
next

end
```

**Ruta por defecto**
```
config router static
edit 1
set dst 0.0.0.0/0
set gateway 100.0.0.5
set device port2
next
end
```

**Ruta hacia la VPN**
```
config router static
edit 2
set dst 7.84.0.0/24
set device "VPN-SITE"
next
end
```

**VPN Fase 1**
```
config vpn ipsec phase1-interface
edit "VPN-SITE"
set interface "port2"
set remote-gw 100.0.0.2
set psksecret vpn123
set net-device enable
next
end
```

**VPN Fase 2**
```
config vpn ipsec phase2-interface
edit "VPN-SITE-P2"
set phase1name "VPN-SITE"
set src-subnet 7.84.1.0 255.255.255.0
set dst-subnet 7.84.0.0 255.255.255.0
next
end
```

**Políticas**
```
config firewall policy

edit 1
set name "LAN_to_VPN"
set srcintf "port1"
set dstintf "VPN-SITE"
set srcaddr "all"
set dstaddr "all"
set action accept
set schedule always
set service ALL
set nat disable
next

edit 2
set name "VPN_to_LAN"
set srcintf "VPN-SITE"
set dstintf "port1"
set srcaddr "all"
set dstaddr "all"
set action accept
set schedule always
set service ALL
set nat disable
next

end
```

---

## 🧪 Pruebas

### Antes de la VPN

| Prueba | Resultado |
|--------|-----------|
| Ping entre WANs | ✅ |
| Ping entre LANs | ❌ |

### Después de la VPN

```
ping 7.84.1.10
```
✔️ Comunicación exitosa

### Traceroute

```
tracert 7.84.1.10
```

**Ruta:**
```
PC1 → FG1 → VPN → FG2 → PC2
```

---

## 📸 Evidencia

Incluí capturas de:

- Topología en GNS3
- Interfaces configuradas
- Fase 1 y Fase 2
- Políticas
- Ping exitoso
- Traceroute
- Estado del túnel:
```
diagnose vpn tunnel list
```

---

## ⚠️ Problemas y Solución

Durante la práctica, la VPN no establecía la Fase 2.

Esto se solucionó:

- Agregando rutas estáticas hacia la VPN
- Habilitando `net-device enable`

---

## ✅ Conclusión

Logré implementar una VPN Site-to-Site funcional utilizando FortiGate, permitiendo la comunicación segura entre dos redes remotas.

Aprendí la importancia de:

- Configurar correctamente las fases de la VPN
- Crear políticas en ambos sentidos
- Definir rutas hacia el túnel
- Verificar el estado del túnel para asegurar la conectividad
