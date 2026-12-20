# 03 — Diagrama General del Entorno Tecnológico Inicial (`Sección 1.5`)

> **Aviso obligatorio:** **Modelo académico, no representa la red real.** El diagrama corresponde a la empresa ficticia **Amazonía Solutions Cía. Ltda.** (caso de estudio académico).
> **Archivo editable:** [diagrama_entorno_amazonia_solutions.drawio](diagrama_entorno_amazonia_solutions.drawio) *(abrir en Draw.io / diagrams.net)*.

---

## 1. Diagrama General en Mermaid

```mermaid
flowchart TB
    %% Externo
    subgraph EXT["🌐 EXTERNO Y NUBE"]
        INTERNET["Internet / Proveedor ISP<br/>(Enrutamiento BGP) 🟣"]
        CLIENTS["Clientes Remotos / Web 🟣+"]
        CLOUD["ACT-20 · Servicios Cloud 🟣+<br/>Correo · Suite Ofimática · Git<br/>(Sin respaldo 3-2-1 inmutable ❌)"]
        MOBILE["ACT-19 · ~25 Smartphones<br/>Corporativos / BYOD 🟣+"]
    end

    %% Perímetro
    subgraph PERIM["🛡️ PERÍMETRO Y ENRUTAMIENTO (ACT-14) 🟣"]
        FW["FW1 (Principal) / FW2 (Respaldo) ✅<br/>Firewalls perimetrales"]
        R1R2["R1 (Principal) / R2 (Respaldo)<br/>OSPF Multiárea · BGP"]
        CORE["Switches de Núcleo (Capa 3)<br/>(Arquitectura 3 capas)"]
    end

    %% Edificio A
    subgraph EDA["🏢 EDIFICIO A — 45 Usuarios 🟣"]
        R3["R3 · Router Edificio A"]
        SW_A["Switches Distribución y Acceso A"]
        V10["VLAN 10 · 10.10.10.0/24<br/>Administración (10) + Dirección (5)"]
        V20["VLAN 20 · 10.10.20.0/24<br/>Finanzas (8)"]
        V30["VLAN 30 · 10.10.30.0/24<br/>RRHH (7)"]
        V40["VLAN 40 · 10.10.40.0/24<br/>Ventas (15)"]
        APA["5 Access Points (Ed. A)<br/>ACT-15 / ACT-16"]
    end

    %% Edificio B
    subgraph EDB["🏢 EDIFICIO B — 55 Usuarios 🟣"]
        R4["R4 · Router Edificio B"]
        SW_B["Switches Distribución y Acceso B"]
        V50["VLAN 50 · 10.10.50.0/24<br/>Tecnología (15) + Operaciones*"]
        V60["VLAN 60 · 10.10.60.0/24<br/>Soporte Técnico (25) + Operaciones*"]
        V70["VLAN 70 · 10.10.70.0/24<br/>VOZ · 20 Teléfonos IP (QoS ✅)"]
        V80["VLAN 80 · 10.10.80.0/24<br/>IoT · 12 Cámaras IP (ACT-18)"]
        APB["5 Access Points (Ed. B)<br/>ACT-15 / ACT-16"]
    end

    %% Wi-Fi y Gestión
    subgraph WL["📶 SEGMENTOS INALÁMBRICOS Y GESTIÓN 🟣"]
        V100["VLAN 100 · 10.10.100.0/24<br/>SSID: AMAZONIA-CORP<br/>WPA2/WPA3 ✅ (Sin 802.1X ❌)"]
        V110["VLAN 110 · 10.10.110.0/24<br/>SSID: AMAZONIA-GUEST<br/>Aislada · Solo Internet ✅"]
        V199["VLAN 199 · 10.10.199.0/24<br/>ADMIN-RED (Gestión)<br/>(Sin MFA ni bóveda PAM ❌)"]
    end

    %% Servidores y BD
    subgraph SRV["🖥️ VLAN 90 · SERVIDORES — 10.10.90.0/24 ⚠️ SIN DMZ DEDICADA ❌"]
        DHCP["ACT-11 · DHCP (.10) 🟣"]
        DNS["ACT-11 · DNS (.11) 🟣"]
        WEB["ACT-07/08 · WEB (.12) 🟣/🟣+<br/>Portal Clientes + ERP Interno"]
        VOIP["ACT-12 · VOIP (.13) 🟣"]
        FILE["ACT-10/06 · FILE (.14) 🟣/🟣+<br/>Archivos y Contratos"]
        MON["ACT-13 · MON (.15) 🟣<br/>Monitoreo Red (Sin SIEM ❌)"]
        AD["ACT-09 · AD / LDAP 🟣+<br/>Identidades (Sin MFA ❌)"]
        DBS["ACT-01/02/03 · Bases de Datos 🟣+<br/>ERP/Finanzas · CRM/Tickets · RRHH"]
    end

    %% Brechas transversales
    GAPS["❌ BRECHAS TRANSVERSALES (NO EXISTEN AÚN)<br/>• Sin MFA generalizado • Sin EDR en 90 PCs/Laptops (ACT-17)<br/>• Sin DMZ dedicada para WEB • Sin respaldo 3-2-1 inmutable<br/>• Sin SIEM/correlación de logs • Sin 802.1X / Port Security completo<br/>• Sin políticas formales ni plan de respuesta ante incidentes"]

    %% Conexiones
    CLIENTS --> INTERNET
    CLOUD <--> INTERNET
    MOBILE --> INTERNET
    INTERNET <--> FW
    FW <--> R1R2
    R1R2 <--> CORE

    CORE <--> R3
    CORE <--> R4
    CORE <--> SRV
    CORE <--> V199

    R3 <--> SW_A
    SW_A --- V10
    SW_A --- V20
    SW_A --- V30
    SW_A --- V40
    SW_A --- APA

    R4 <--> SW_B
    SW_B --- V50
    SW_B --- V60
    SW_B --- V70
    SW_B --- V80
    SW_B --- APB

    APA -.-> V100
    APA -.-> V110
    APB -.-> V100
    APB -.-> V110

    WEB --> DBS
    AD -.-> V10
    AD -.-> V50
    AD -.-> V60
    AD -.-> WEB
    V110 -.->|"Solo salida filtrada"| FW

    SRV -.-> GAPS
```

---

## 2. Resumen de Controles Existentes vs. Controles Ausentes

| Categoría | ✅ Controles existentes en el diseño base | ❌ Controles que NO existen aún (brechas) |
| :--- | :--- | :--- |
| **Perímetro y red** | Firewalls `FW1`/`FW2` en redundancia; routers `R1`–`R4`; 12 VLAN segmentadas; VLAN de gestión `ADMIN-RED` (199); QoS para voz/video | Sin DMZ dedicada para `WEB` (`10.10.90.12`); sin IDS/IPS ni inspección profunda configurada; sin *port security* / IEEE 802.1X documentado en acceso |
| **Inalámbrica** | 10 APs separados por edificio; `AMAZONIA-CORP` (WPA2/WPA3) y `AMAZONIA-GUEST` (solo Internet) | Sin autenticación empresarial 802.1X/RADIUS ni monitoreo de APs falsos (*rogue AP*) |
| **Identidad y acceso** | Segmentación lógica por áreas | Sin MFA generalizado; sin bóveda de credenciales privilegiadas (PAM); sin política formal de contraseñas y revisión de permisos |
| **Endpoints y servidores** | Servidor de monitoreo `MON` (disponibilidad básica) | Sin EDR centralizado en 70 PCs y 20 laptops (`ACT-17`); sin SIEM ni centralización/correlación de logs; sin gestión formal de parches |
| **Continuidad y datos** | Redundancia básica de `R1`/`R2` y `FW1`/`FW2` | Sin respaldo 3-2-1 automatizado, cifrado ni inmutable; sin pruebas de restauración; sin plan formal de respuesta ante incidentes |
| **Gobernanza** | Estructura departamental y roles funcionales claros | Sin políticas formales de seguridad de la información (ISO 27001/27002) ni programa periódico de concienciación contra phishing |

---

## 3. Leyenda de Procedencia de Datos

- 🟣 **Caso base ficticio (PDF):** edificios, 100 usuarios, 12 VLAN, 10 switches, 4 routers, 2 firewalls, 10 APs, 6 servidores base (`DHCP`, `DNS`, `WEB`, `VOIP`, `FILE`, `MON`) y 2 SSIDs.
- 🟣+ **Generado (complemento):** bases de datos (`ACT-01`–`03`), portal/ERP web (`ACT-07`–`08`), AD/LDAP (`ACT-09`), dispositivos móviles (`ACT-19`), servicios cloud (`ACT-20`) y brechas de seguridad iniciales.
- ✅ **Existe** · ❌ **No existe (brecha identificada)**.
- **Aviso:** *Modelo académico, no representa la red real.*
