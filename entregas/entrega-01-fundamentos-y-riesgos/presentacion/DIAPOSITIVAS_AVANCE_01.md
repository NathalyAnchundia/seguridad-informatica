---
marp: true
theme: default
paginate: true
size: 16:9
style: |
  section {
    font-family: 'Segoe UI', Arial, sans-serif;
    padding: 40px 56px;
    background-color: #f8fafc;
    color: #0f172a;
  }
  h1, h2 {
    color: #0f172a;
  }
  h2 {
    border-bottom: 3px solid #2563eb;
    padding-bottom: 8px;
    font-size: 1.5em;
  }
  table {
    font-size: 0.72em;
    width: 100%;
  }
  th {
    background-color: #1e3a8a;
    color: #ffffff;
  }
  .tag {
    display: inline-block;
    padding: 2px 10px;
    border-radius: 12px;
    font-size: 0.7em;
    background: #dbeafe;
    color: #1e3a8a;
    font-weight: 600;
  }
  .crit {
    background: #fee2e2;
    color: #991b1b;
    font-weight: bold;
  }
  section.lead {
    background: linear-gradient(135deg, #0f172a 0%, #1e3a8a 100%);
    color: #f8fafc;
    justify-content: center;
  }
  section.lead h1, section.lead h2, section.lead p {
    color: #f8fafc;
    border: none;
  }
---

<!-- _class: lead -->

# Seguridad Informática · Avance 01
## Amazonía Solutions Cía. Ltda.
**Fundamentos, entorno organizacional, activos CID y gestión de riesgos**

Universidad Estatal Amazónica · `UEA-L-UFPTI-015` · Diciembre 2026
*Modelo académico ficticio · Secciones 1, 2 y 3 de la Guía de Prácticas #01*

---

## 1. Contexto Organizacional y Procedencia de Datos

- **Empresa ficticia:** **Amazonía Solutions Cía. Ltda.** *(desarrollo de software, soporte y redes).*
- **Ubicación de referencia:** Shushufindi, Sucumbíos (Ecuador) · **2 edificios · 100 usuarios · 8 áreas**.
  - **Edificio A (45):** Administración (10), Finanzas (8), RRHH (7), Ventas (15), Dirección (5).
  - **Edificio B (55):** Tecnología (15), Soporte Técnico (25), Operaciones (15).

| Etiqueta | Significado |
| :-: | :--- |
| 🟢 **Público verificado** | Estándares (ISO 27001/27002, NIST CSF 2.0, CIS v8.1, OWASP, LOPDP) |
| 🟣 **Caso base PDF** | Infraestructura del anteproyecto *Escalabilidad de Redes* |
| 🟣+ **Generado** | BD, apps web, AD/LDAP, móviles, nube y brechas iniciales |
| ⚪ **Juicio analista** | Valoraciones CID, P×I, priorización y plazos |

> *Solo documental: sin pruebas sobre sistemas ni datos personales reales.*

---

## 2. Hallazgos de la Línea Base Inicial

**¿Qué SÍ existe en la arquitectura base? ✅**
- Segmentación lógica en **12 VLAN** (`10`–`199`) y 3 capas de switching.
- Redundancia de **routers (`R1`/`R2`)** y **firewalls (`FW1`/`FW2`)** + QoS voz/video.
- Wi-Fi separado: `AMAZONIA-CORP` (WPA2/WPA3) y `AMAZONIA-GUEST` (solo Internet).
- Servidor de monitoreo de red (`MON`) y VLAN de gestión (`ADMIN-RED`).

**Principales brechas detectadas ❌**
- Sin **respaldos 3-2-1 inmutables** ni pruebas periódicas de restauración.
- Sin **MFA generalizado** ni **bóveda PAM** para credenciales privilegiadas.
- Servidor **`WEB` sin DMZ dedicada** (convive en VLAN 90 con BD y `FILE`).
- Sin **EDR** en 90 PCs/laptops, sin **SIEM** ni **802.1X** completo.

---

## 3. Inventario de Activos y Clasificación CID

**20 activos (`ACT-01`–`ACT-20`)** en las **9 categorías** requeridas · Escala `C + I + D` (3–9):

| Criticidad | Cant. | % | Activos destacados |
| :--- | :-: | :-: | :--- |
| 🔴 **Crítico (8–9)** | **12** | 60% | BD ERP/CRM/RRHH, credenciales, código fuente, `FILE`, `WEB`, AD/LDAP, red núcleo, cloud |
| 🟠 **Alto (6–7)** | **6** | 30% | `DHCP`/`DNS`, `VOIP`, `MON`, Wi-Fi corp, 90 PCs/laptops, móviles BYOD |
| 🟡 **Medio (4–5)** | **2** | 10% | `AMAZONIA-GUEST`, impresoras/teléfonos/cámaras IP (VLAN 70/80) |
| 🟢 **Bajo (3)** | **0** | 0% | — |

> *El 60% de los activos sostiene facturación, clientes, propiedad intelectual o el núcleo de red.*

---

## 4. Arquitectura Inicial (Modelo Académico)

- **Perímetro:** Internet (BGP) ↔ `FW1`/`FW2` ↔ `R1`/`R2` ↔ Switches Núcleo.
- **Edificio A (`R3`):** VLAN 10 (Admin/Dir), 20 (Finanzas), 30 (RRHH), 40 (Ventas) + 5 APs.
- **Edificio B (`R4`):** VLAN 50 (TI), 60 (Soporte), 70 (Voz), 80 (IoT/CCTV) + 5 APs.
- **VLAN 90 (Servidores — ⚠️ sin DMZ):** `DHCP`, `DNS`, `WEB`, `VOIP`, `FILE`, `MON`, AD/LDAP y BDs.
- **VLAN 100 / 110 / 199:** `AMAZONIA-CORP`, `AMAZONIA-GUEST` (aislada) y `ADMIN-RED`.

> *Archivo editable completo: `evidencias/diagrama_entorno_amazonia_solutions.drawio`.*
> **Modelo académico, no representa la red real.**

---

## 5. Fundamentos y Alineación con Estándares

- **8 principios aplicados:** Confidencialidad, Integridad, Disponibilidad, Autenticación, Autorización, Trazabilidad, No repudio y Continuidad.

| Marco (🟢) | Referencias clave aplicadas al caso |
| :--- | :--- |
| **ISO/IEC 27001:2022** | Cláusulas `4.1–4.2`, `5.1`, `6.1.2–6.1.3`, `8.2–8.3`, `9.1`, `10.2` |
| **ISO/IEC 27002:2022** | `5.1`, `5.15`, `5.17`, `5.24`, `6.3`, `7.2`, `7.4`, `8.2`, `8.5`, `8.7`, `8.8`, `8.13`, `8.15`, `8.16`, `8.20`, `8.22`, `8.24`, `8.28` |
| **NIST CSF 2.0** | `GV.PO-01`, `ID.AM-01`, `PR.AA-03/05`, `PR.DS-11`, `PR.IR-01`, `DE.CM-01`, `RS.MA-01`, `RC.RP-01` |
| **CIS Controls v8.1** | Controles base IG1 (`CIS 1–12`, `14`, `17`) adaptados a PYME |

---

## 6. Matriz de Riesgos 5×5 (Top 6 Riesgos)

**15 riesgos evaluados:** **3 Críticos (20%)** · **6 Altos (40%)** · **5 Moderados (33%)** · **1 Bajo (7%)**

| ID | Activo | Amenaza | P | I | NR | Nivel |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: |
| **`R-01`** | `ACT-01`, `ACT-10` | **Ransomware sin respaldo 3-2-1 ni EDR** | 4 | 5 | **20** | 🔴 Crítico |
| **`R-02`** | `ACT-04`, `ACT-09` | **Robo de credenciales sin MFA / PAM** | 4 | 5 | **20** | 🔴 Crítico |
| **`R-03`** | `ACT-07`, `ACT-08` | **Ataque web (`WEB` sin DMZ dedicada)** | 4 | 4 | **16** | 🔴 Crítico |
| `R-04` | `ACT-01`–`03` | Inyección SQL / privilegios excesivos BD | 3 | 5 | **15** | 🟠 Alto |
| `R-05` | `ACT-17`, `ACT-20` | Phishing e ingeniería social | 4 | 3 | **12** | 🟠 Alto |
| `R-06` | `ACT-05`, `ACT-06` | Fuga de código fuente o contratos | 3 | 4 | **12** | 🟠 Alto |

---

## 7. Riesgo Prioritario: `R-01` Ransomware (`NR = 20`)

- **Escenario:** Un correo de phishing (`R-05`) o endpoint sin protección ejecuta ransomware que cifra `FILE` (`ACT-10`) y las bases de datos ERP/CRM/RRHH (`ACT-01`–`03`).
- **¿Por qué es P=4 e I=5?** Ataque muy frecuente en PYMEs TI; sin respaldo inmutable paraliza facturación, SLA y operación de los 100 usuarios.
- **Tratamiento elegido (Mitigar — 0 a 30 días):**
  1. **Respaldo 3-2-1 cifrado e inmutable** (*object lock* en nube + copia local) — `ISO 8.13` / `PR.DS-11`.
  2. **EDR centralizado** en las 70 PCs, 20 laptops y 6 servidores — `ISO 8.7` / `DE.CM-01`.
  3. **Pruebas trimestrales de restauración** — `RC.RP-01`.
- **Justificación:** único control que garantiza recuperación con costo predecible para una PYME.

---

## 8. Plan de Tratamiento por Horizontes

| Horizonte | Riesgos atendidos | Acciones clave |
| :-: | :--- | :--- |
| **0–30 días** *(Inmediato)* | **`R-01`**, **`R-02`**, `R-05`, `R-09` | Respaldo 3-2-1 inmutable, MFA obligatorio, bóveda PAM, EDR inicial y capacitación anti-phishing |
| **1–3 meses** *(Corto plazo)* | **`R-03`**, `R-04`, `R-06`, `R-07`, `R-11`, `R-12` | DMZ dedicada para `WEB` en `FW1`/`FW2`, mínimo privilegio en BD, cifrado/MDM y hardening IoT |
| **3–6 meses** *(Mediano plazo)* | `R-08`, `R-10`, `R-13`, `R-14`, `R-15` | SIEM ligero (Wazuh), Wi-Fi 802.1X/WPA3-Enterprise, failover `DHCP`/`DNS`/`VOIP` y plan de incidentes |

---

## 9. Conclusiones Parciales y Siguientes Pasos

1. **Amazonía Solutions Cía. Ltda.** tiene buena segmentación base (12 VLAN), pero el **60% de sus activos es crítico** y carece de controles clave de prevención, detección y recuperación.
2. Atender **`R-01` (ransomware)**, **`R-02` (MFA/PAM)** y **`R-03` (DMZ web)** reduce drásticamente el riesgo operativo y legal (LOPDP) con inversión realista.
3. **Próximas etapas del proyecto:**
   - **Entrega 02:** Seguridad web (`R-03`, OWASP).
   - **Entrega 03:** Seguridad en bases de datos (`R-04`, SQLi, mínimo privilegio).
   - **Entrega 04:** Redes LAN/Wi-Fi, monitoreo y propuesta integral final.

*Gracias por su atención.*
