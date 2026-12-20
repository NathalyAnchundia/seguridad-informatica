# 04 — Fundamentos, Estándares, Controles y Matriz de Riesgos (`Secciones 2 y 3`)

> **Organización:** **Amazonía Solutions Cía. Ltda.** *(modelo académico ficticio)*.
> **Leyenda:** 🟢 Público verificado (estándares) · 🟣 Caso base PDF · 🟣+ Generado (complemento) · ⚪ Juicio del analista.

---

## 1. Fundamentos de Seguridad Aplicados al Caso (`Sección 2.1`)

| Principio | Aplicación concreta en Amazonía Solutions Cía. Ltda. | Activos clave | Origen |
| :--- | :--- | :--- | :-: |
| **Confidencialidad** | Garantizar que contratos, código fuente, nómina y credenciales de clientes solo sean accesibles para roles autorizados (cifrado en tránsito TLS/WPA2-WPA3 y en reposo). | `ACT-01`, `ACT-03`, `ACT-04`, `ACT-05`, `ACT-06` | ⚪ |
| **Integridad** | Evitar alteraciones no autorizadas en facturas del ERP, tickets de soporte, código fuente en Git y reglas de firewalls/routers (`FW1`/`FW2`, `R1`–`R4`). | `ACT-01`, `ACT-05`, `ACT-08`, `ACT-14` | ⚪ |
| **Disponibilidad** | Mantener operativos el portal de clientes, los servidores (`DHCP`, `DNS`, `WEB`, `VOIP`, `FILE`), el acceso LAN/Wi-Fi entre Edificios A y B y el soporte ante incidentes. | `ACT-07`, `ACT-10`, `ACT-11`, `ACT-12`, `ACT-14` | ⚪ |
| **Autenticación** | Verificar la identidad de los 100 empleados antes de acceder al directorio AD/LDAP, ERP, portal administrativo, VLAN 199 (`ADMIN-RED`) y servicios cloud mediante credenciales robustas y MFA. | `ACT-04`, `ACT-09`, `ACT-15`, `ACT-20` | ⚪ |
| **Autorización** | Aplicar el principio de mínimo privilegio: Ventas no accede a BD de RRHH ni a VLAN 199; visitantes de `AMAZONIA-GUEST` (VLAN 110) solo salen a Internet sin alcanzar VLAN 90. | `ACT-01`–`03`, `ACT-09`, `ACT-16` | ⚪ |
| **Trazabilidad** | Registrar accesos, cambios de configuración en red, consultas críticas de BD e intentos fallidos de inicio de sesión centralizados en un servidor de logs/SIEM (evolución de `MON`). | `ACT-01`, `ACT-09`, `ACT-13`, `ACT-14` | ⚪ |
| **No repudio** | Asegurar mediante registros firmados, cuentas nominales (prohibir cuentas compartidas) y control de versiones Git quién aprobó un pago, cambió una ACL o subió código. | `ACT-01`, `ACT-04`, `ACT-05`, `ACT-08` | ⚪ |
| **Continuidad de servicios** | Disponer de respaldos 3-2-1 verificados, redundancia `R1`/`R2` y `FW1`/`FW2`, y un procedimiento de recuperación ante desastres o ransomware para cumplir SLA con clientes. | `ACT-01`, `ACT-07`, `ACT-10`, `ACT-14`, `ACT-20` | ⚪ |

---

## 1.1 Relación con Modelos y Estándares (`Sección 2.2`)

| Estándar / Marco (🟢) | Cláusulas / Controles aplicables | Relación con Amazonía Solutions Cía. Ltda. |
| :--- | :--- | :--- |
| **ISO/IEC 27001:2022** | Cláusulas `4.1`–`4.2` (contexto y partes interesadas), `5.1` (liderazgo), `6.1.2`–`6.1.3` (evaluación y tratamiento de riesgos), `8.2`–`8.3` (ejecución), `9.1` (seguimiento), `10.2` (mejora continua). | Permite formalizar un SGSI proporcional para 100 empleados, alineando los riesgos de TI con las obligaciones contractuales de clientes y la LOPDP. |
| **ISO/IEC 27002:2022** | Controles `5.1`, `5.9`, `5.15`, `5.17`, `5.23`, `5.24`, `6.3`, `7.2`, `7.4`, `8.1`, `8.2`, `8.5`, `8.7`, `8.8`, `8.9`, `8.13`, `8.15`, `8.16`, `8.20`, `8.22`, `8.24`, `8.28`. | Provee la guía práctica de implementación para políticas, respaldo, MFA, segmentación, registro de eventos, EDR, gestión de parches y desarrollo seguro. |
| **NIST CSF 2.0 (2024)** | Funciones **GV** (`GV.PO-01`, `GV.OC-03`), **ID** (`ID.AM-01`, `ID.RA-01`), **PR** (`PR.AA-01/03/05/06`, `PR.AT-01`, `PR.DS-01/02/11`, `PR.IR-01`, `PR.PS-01/02/06`), **DE** (`DE.CM-01`, `DE.AE-02`), **RS** (`RS.MA-01`), **RC** (`RC.RP-01`). | Estructura la postura de ciberseguridad desde la gobernanza hasta la respuesta y recuperación ante ransomware o indisponibilidad. |
| **CIS Controls v8.1 (IG1)** | Controles `CIS 1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `14`, `17`. | Aterriza controles priorizados de bajo costo y alto impacto adecuados para una PYME tecnológica sin CISO dedicado. |

---

## 1.2 Diez Medidas de Seguridad Física y Lógica (`Sección 2.3`)

| # | Tipo | Medida propuesta (ajustada a PYME de 100 usuarios) | Brecha que cierra | ISO 27002:2022 | NIST CSF 2.0 |
| :-: | :-: | :--- | :--- | :-: | :-: |
| 1 | Física | **Control de acceso al cuarto de servidores y racks** (cerradura con tarjeta/registro, bitácora y CCTV existente de VLAN 80). | Acceso físico no controlado a `R1`–`R4`, `FW1`/`FW2` y servidores | `7.2`, `7.4` | `PR.AA-06` |
| 2 | Física | **Protección eléctrica y ambiental** (UPS dimensionados, aire acondicionado redundante y etiquetado de cableado). | Caídas de disponibilidad por cortes eléctricos o sobrecalentamiento | `7.2` *(y `7.11`)* | `PR.IR-01` |
| 3 | Lógica | **Respaldo 3-2-1 automatizado, cifrado e inmutable** (copia local + nube con *object lock* + pruebas trimestrales de restauración). | Sin copias fuera de sitio ni protección ante ransomware | `8.13`, `8.24` | `PR.DS-11` |
| 4 | Lógica | **MFA obligatorio y bóveda de contraseñas privilegiadas (PAM)** para VLAN 199, AD/LDAP, Git, correo y nube. | Credenciales expuestas y ausencia de segundo factor | `5.17`, `8.2`, `8.5` | `PR.AA-03`, `PR.AA-05` |
| 5 | Lógica | **EDR/Antivirus centralizado** en las 70 PCs, 20 laptops y 6 servidores con bloqueo automático de amenazas. | Falta de visibilidad y contención de malware en endpoints | `8.7`, `8.1` | `DE.CM-01` |
| 6 | Lógica | **Gestión mensual de parches y endurecimiento (*hardening*)** de SO, SGBD, servidores web, APs, cámaras IP y firewalls. | Configuraciones por defecto y vulnerabilidades conocidas sin parchear | `8.8`, `8.9` | `PR.PS-01`, `PR.PS-02` |
| 7 | Lógica | **Segregación avanzada con DMZ dedicada** para `WEB` (`10.10.90.12`), ACL estrictas entre VLAN y separación de Gestión (`VLAN 199`). | Exposición directa de `WEB` dentro de VLAN 90 junto a BD y `FILE` | `8.20`, `8.22` | `PR.IR-01` |
| 8 | Lógica | **Seguridad en acceso LAN/Wi-Fi** (*port security*, desactivación de puertos libres y migración de `AMAZONIA-CORP` a 802.1X/WPA3). | Conexión de equipos no autorizados o ataques inalámbricos | `8.20`, `8.5` | `PR.AA-03`, `PR.IR-01` |
| 9 | Lógica | **Registro centralizado de eventos (SIEM ligero / Wazuh)** integrando `MON`, firewalls, AD, web y BD. | `MON` solo revisa disponibilidad; sin detección de intrusiones | `8.15`, `8.16` | `DE.CM-01`, `DE.AE-02` |
| 10 | Lógica | **Políticas formales, capacitación trimestral contra phishing y plan de respuesta ante incidentes.** | Error humano, phishing y ausencia de protocolos de actuación | `5.1`, `6.3`, `5.24` | `GV.PO-01`, `PR.AT-01`, `RS.MA-01` |

---

## 1.3 Tabla Relacional: Activo → Amenaza → Vulnerabilidad → Impacto → Control (`Sección 2.4`)

| Activo | Amenaza | Vulnerabilidad | Impacto | Control recomendado (ISO 27002 / CIS) | NIST CSF 2.0 | Origen |
| :--- | :--- | :--- | :--- | :--- | :-: | :-: |
| `ACT-01`, `ACT-10` | Ransomware | Sin respaldo 3-2-1 inmutable ni EDR centralizado | Cifrado de BD/archivos y parálisis operativa/financiera | Respaldo 3-2-1 inmutable (`8.13` / `CIS 11`) + EDR (`8.7` / `CIS 10`) | `PR.DS-11`, `RC.RP-01` | 🟣+ / ⚪ |
| `ACT-04`, `ACT-09` | Robo de credenciales | Sin MFA ni bóveda PAM; posibles claves reutilizadas | Toma de control de red propia y de clientes | MFA (`8.5` / `CIS 6`) + bóveda PAM (`8.2` / `CIS 5`) | `PR.AA-01`, `PR.AA-03` | 🟣+ / ⚪ |
| `ACT-07`, `ACT-08` | Ataque web (SQLi / XSS / acceso roto) | Servidor `WEB` en VLAN 90 sin DMZ ni WAF/auditoría | Exposición de datos de clientes e indisponibilidad del portal | DMZ dedicada (`8.22` / `CIS 12`) + desarrollo seguro (`8.28` / `CIS 7`) | `PR.PS-06`, `PR.IR-01` | 🟣 / 🟣+ |
| `ACT-17`, `ACT-20` | Phishing e ingeniería social | Sin formación continua ni filtros avanzados de correo | Robo de cuentas cloud o entrada inicial de malware | Capacitación phishing (`6.3` / `CIS 14`) + protección correo (`CIS 9`) | `PR.AT-01` | 🟣+ / ⚪ |
| `ACT-14` | Acceso no autorizado / fallo de red | Sin *port security* / 802.1X ni revisión de ACL | Movimiento lateral entre VLAN o caída de enlaces | Hardening + ACL + 802.1X (`8.20`, `8.22` / `CIS 12`) | `PR.IR-01` | 🟣 / ⚪ |
| `ACT-15` | Interceptación Wi-Fi / *rogue AP* | Clave compartida PSK en lugar de autenticación individual | Captura o suplantación de tráfico corporativo | WPA3-Enterprise / 802.1X (`8.5`, `8.24` / `CIS 12`) | `PR.DS-02` | 🟣 / ⚪ |
| `ACT-05`, `ACT-06` | Fuga de información (interno/externo) | Permisos amplios en `FILE`/Git sin DLP ni cifrado | Pérdida de propiedad intelectual y sanciones LOPDP | Mínimo privilegio (`5.15` / `CIS 6`) + cifrado (`8.24` / `CIS 3`) | `PR.DS-01` | 🟣+ / ⚪ |
| `ACT-18` | Explotación de cámaras IP / impresoras | Firmware desactualizado y claves por defecto en VLAN 80 | Punto de pivoteo hacia red interna o sabotaje CCTV | Gestión de parches y hardening IoT (`8.8`, `8.9` / `CIS 4`, `7`) | `PR.PS-02` | 🟣 / ⚪ |
| `ACT-13` | Evasión / detección tardía de intrusiones | Monitoreo limitado a ping/disponibilidad sin SIEM | Permanencia prolongada del atacante sin alertas | Registro centralizado y SIEM (`8.15`, `8.16` / `CIS 8`) | `DE.CM-01`, `DE.AE-02` | 🟣 / ⚪ |
| `ACT-19` | Robo o pérdida de móvil/laptop | Sin MDM, cifrado de disco ni borrado remoto | Exposición de correo, tickets y documentos locales | Cifrado + MDM (`8.1`, `8.24` / `CIS 3`, `4`) | `PR.DS-01` | 🟣+ / ⚪ |

### Justificación de Controles Prioritarios

- **Para `R-01` (Ransomware) → Respaldo 3-2-1 inmutable + EDR:** se elige antes que una solución XDR/SOC 24×7 gestionado porque el respaldo inmutable es el único control de **recuperación garantizada** ante un cifrado masivo, con costo mensual predecible y bajo esfuerzo de mantenimiento para un equipo TI de 15 personas.
- **Para `R-02` (Robo de credenciales privilegiadas) → MFA + bóveda PAM:** el MFA ofrece la mejor relación costo-beneficio para bloquear el acceso aun si se filtra una contraseña; una bóveda PAM básica evita compartir claves de clientes en hojas de cálculo o notas locales.
- **Para `R-03` (Explotación web sin DMZ) → Segmentación DMZ + validación/consultas preparadas:** mover `WEB` fuera de VLAN 90 aprovecha los firewalls `FW1`/`FW2` ya existentes (baja inversión de hardware) y contiene de inmediato el movimiento lateral hacia las bases de datos (`ACT-01`–`03`).

---

## 2. Amenazas y Perfiles de Atacantes (`Secciones 3.1 y 3.2`)

### 2.1 Amenazas Internas y Externas Aplicadas

| Tipo | Amenazas relevantes en Amazonía Solutions Cía. Ltda. |
| :-: | :--- |
| **Externas** | Ransomware y malware vía correo/descargas; campañas de phishing contra Ventas/Finanzas; bots automatizados escaneando el portal `WEB`; ataques web (SQLi, XSS) y de fuerza bruta; interceptación inalámbrica o *evil twin* cerca de Edificios A/B; pérdida o robo físico de laptops/móviles en campo. |
| **Internas** | Errores humanos (borrado accidental, mala configuración de ACL/VLAN); usuario interno negligente (compartir credenciales de clientes, USB no autorizado); usuario interno malintencionado (exfiltración de código fuente o datos de RRHH); fallas de configuración en `FW1`/`FW2`, `R1`–`R4` o SGBD; acceso físico no autorizado al cuarto de servidores. |

### 2.2 Perfiles de Posibles Atacantes

| Perfil | Motivación | Capacidad | Amenaza principal en el caso |
| :--- | :--- | :-: | :--- |
| **Usuario interno negligente** | Sin intención (descuido o prisa) | Media (acceso legítimo) | Caer en phishing, subir claves a Git, mala configuración |
| **Usuario interno malintencionado** | Venganza o beneficio económico | Alta (conoce VLAN y sistemas) | Robo de código fuente (`ACT-05`), datos de nómina (`ACT-03`) o sabotaje |
| **Ciberdelincuente (externo)** | Extorsión financiera (ransomware) | Alta | Cifrado de `FILE` y BD (`R-01`), robo de credenciales (`R-02`) |
| **Bot automatizado** | Explotación masiva oportunista | Baja–Media (persistente) | Escaneo de portal `WEB`, fuerza bruta y vulnerabilidades conocidas |
| **Atacante externo / oportunista** | Curiosidad, fraude o salto a clientes | Media | Abuso de `AMAZONIA-CORP` o portal web expuesto |
| **Competidor desleal** | Ventaja comercial | Media–Alta | Obtención indebida de contratos, precios o código fuente |

---

## 3. Matriz de Riesgos 5×5 (`Sección 3.3`)

**Escala Probabilidad (P):** `1` Muy baja · `2` Baja · `3` Media · `4` Alta · `5` Muy alta.
**Escala Impacto (I):** `1` Insignificante · `2` Menor · `3` Moderado · `4` Mayor · `5` Catastrófico.
**Nivel de Riesgo (`NR = P × I`):**
- 🔴 **Crítico:** `16–25` · 🟠 **Alto:** `10–15` · 🟡 **Moderado:** `5–9` · 🟢 **Bajo:** `1–4`.

| ID | Activo | Amenaza | Vulnerabilidad | P | I | NR | Nivel | Justificación breve de P e I (⚪) | Tratamiento | Plazo | Origen |
| :-: | :--- | :--- | :--- | :-: | :-: | :-: | :-: | :--- | :--- | :-: | :-: |
| **R-01** | `ACT-01`, `ACT-10` | Ransomware / malware destructivo | Sin respaldo 3-2-1 inmutable ni EDR centralizado | 4 | 5 | **20** | 🔴 Crítico | Alta frecuencia en PYMEs TI (P=4); paralizaría facturación, archivos y SLA (I=5). | **Mitigar:** respaldo 3-2-1 inmutable + EDR + pruebas de restauración | 0–30 d | 🟣+ / ⚪ |
| **R-02** | `ACT-04`, `ACT-09` | Robo de credenciales privilegiadas | Sin MFA generalizado ni bóveda PAM; riesgo de claves compartidas | 4 | 5 | **20** | 🔴 Crítico | Phishing/reuso de claves es vector #1 (P=4); compromete toda la red y clientes (I=5). | **Mitigar:** MFA obligatorio + bóveda PAM + rotación de claves | 0–30 d | 🟣+ / ⚪ |
| **R-03** | `ACT-07`, `ACT-08` | Ataque web (SQLi / XSS / acceso roto) | `WEB` en VLAN 90 sin DMZ dedicada, WAF ni revisión OWASP | 4 | 4 | **16** | 🔴 Crítico | Portal expuesto a bots/internet (P=4); permite acceso a BD y daño de reputación (I=4). | **Mitigar:** crear DMZ en `FW1`/`FW2` + consultas preparadas + auditoría OWASP | 1–3 m | 🟣 / 🟣+ |
| **R-04** | `ACT-01`, `ACT-02`, `ACT-03` | Inyección SQL / acceso indebido a BD | Cuentas de aplicación con permisos excesivos y sin auditoría BD | 3 | 5 | **15** | 🟠 Alto | Requiere hallazgo previo o credencial (P=3); expone datos financieros y personales LOPDP (I=5). | **Mitigar:** mínimo privilegio en SGBD + consultas preparadas + auditoría | 1–3 m | 🟣+ / ⚪ |
| **R-05** | `ACT-17`, `ACT-20` | Phishing e ingeniería social | Sin formación periódica ni filtrado avanzado de correo | 4 | 3 | **12** | 🟠 Alto | Usuarios de Ventas/Soporte reciben alto volumen de correos (P=4); suele ser fase inicial (I=3). | **Mitigar:** capacitación trimestral + simulaciones phishing + DMARC/SPF/DKIM | 0–30 d | 🟣+ / ⚪ |
| **R-06** | `ACT-05`, `ACT-06` | Fuga de código fuente o contratos | Permisos amplios en `FILE`/Git sin DLP ni cifrado en reposo | 3 | 4 | **12** | 🟠 Alto | Riesgo interno real en equipos de desarrollo (P=3); impacto legal/competitivo severo (I=4). | **Mitigar:** mínimo privilegio, revisión de permisos, cifrado y acuerdo NDA | 1–3 m | 🟣+ / ⚪ |
| **R-07** | `ACT-14` | Mala configuración / caída de red | Sin gestión de cambios, copias de config. ni *port security* | 3 | 4 | **12** | 🟠 Alto | Topología compleja (12 VLAN, OSPF/BGP) propensa a error (P=3); afecta a los 100 usuarios (I=4). | **Mitigar:** respaldo de configs, control de cambios, *port security* y pruebas HA | 1–3 m | 🟣 / ⚪ |
| **R-08** | `ACT-13` | Detección tardía de intrusiones | `MON` solo verifica disponibilidad, sin correlación SIEM | 4 | 3 | **12** | 🟠 Alto | Sin logs centralizados es probable no ver ataques (P=4); eleva tiempo de permanencia (I=3). | **Mitigar:** desplegar SIEM ligero (p. ej. Wazuh) integrando FW, AD, WEB y BD | 3–6 m | 🟣 / ⚪ |
| **R-09** | `ACT-20` | Compromiso de cuenta cloud / Git | Sin MFA en SaaS ni respaldo independiente de nube | 3 | 4 | **12** | 🟠 Alto | Cuentas expuestas a *credential stuffing* (P=3); pérdida de correo/código crítico (I=4). | **Mitigar:** MFA obligatorio SaaS + SSO + copias locales/secundarias | 0–30 d | 🟣+ / ⚪ |
| **R-10** | `ACT-15` | Interceptación Wi-Fi / *rogue AP* | Uso de PSK compartida en `AMAZONIA-CORP` sin 802.1X | 3 | 3 | **9** | 🟡 Moderado | Requiere cercanía física a Ed. A/B (P=3); expone tráfico interno o acceso no autorizado (I=3). | **Mitigar:** migrar a WPA3-Enterprise (802.1X/RADIUS) y detección de APs falsos | 3–6 m | 🟣 / ⚪ |
| **R-11** | `ACT-19` | Robo o pérdida de smartphone/laptop | Sin MDM, cifrado completo ni borrado remoto | 3 | 3 | **9** | 🟡 Moderado | Personal comercial y soporte se moviliza frecuentemente (P=3); fuga acotada de sesión (I=3). | **Mitigar:** cifrado BitLocker/FileVault + MDM básico + bloqueo remoto | 1–3 m | 🟣+ / ⚪ |
| **R-12** | `ACT-18` | Explotación de cámaras IP / impresoras | Firmware desactualizado y claves por defecto en VLAN 80 | 3 | 3 | **9** | 🟡 Moderado | Dispositivos IoT rara vez se actualizan (P=3); VLAN 80 ya limita alcance pero permite pivote (I=3). | **Mitigar:** cambio de claves, actualización firmware y ACL estricta desde VLAN 80 | 1–3 m | 🟣 / ⚪ |
| **R-13** | `ACT-11`, `ACT-12` | Caída de `DHCP`, `DNS` o `VOIP` | Servidores únicos sin alta disponibilidad ni respaldo rápido | 2 | 4 | **8** | 🟡 Moderado | Menor probabilidad que malware (P=2), pero detiene conectividad IP y atención telefónica (I=4). | **Mitigar:** snapshots/respaldo rápido, DHCP failover y monitoreo activo | 3–6 m | 🟣 / ⚪ |
| **R-14** | `ACT-14`, `ACT-10` | Falla eléctrica / acceso físico no autorizado | Falta de verificación formal de UPS y bitácora de rack | 2 | 4 | **8** | 🟡 Moderado | Entorno físico controlado parcialmente por CCTV (P=2); daño a equipos detiene operación (I=4). | **Mitigar:** control de acceso con registro al cuarto de servidores y mantenimiento UPS | 3–6 m | 🟣+ / ⚪ |
| **R-15** | `ACT-16` | Abuso de ancho de banda en `WIFI-GUEST` | Sin límites de velocidad (QoS invitados) ni portal cautivo | 3 | 1 | **3** | 🟢 Bajo | Visitantes pueden saturar enlace (P=3), pero sin acceso interno ni daño confidencial (I=1). | **Aceptar / Mitigar leve:** aplicar límite de ancho de banda y mantener aislamiento VLAN 110 | 3–6 m | 🟣 / ⚪ |

---

## 4. Mapa de Calor 5×5

| P \ I | **1 · Insignificante** | **2 · Menor** | **3 · Moderado** | **4 · Mayor** | **5 · Catastrófico** |
| :-: | :-: | :-: | :-: | :-: | :-: |
| **5 · Muy alta** | — | — | — | — | — |
| **4 · Alta** | — | — | 🟠 `R-05`, `R-08` *(12)* | 🔴 `R-03` *(16)* | 🔴 **`R-01`, `R-02`** *(20)* |
| **3 · Media** | 🟢 `R-15` *(3)* | — | 🟡 `R-10`, `R-11`, `R-12` *(9)* | 🟠 `R-06`, `R-07`, `R-09` *(12)* | 🟠 `R-04` *(15)* |
| **2 · Baja** | — | — | — | 🟡 `R-13`, `R-14` *(8)* | — |
| **1 · Muy baja** | — | — | — | — | — |

**Resumen de riesgos:** **3 Críticos (20%)** · **6 Altos (40%)** · **5 Moderados (33%)** · **1 Bajo (7%)** → **Total: 15 riesgos**.

---

## 5. Priorización y Hoja de Ruta (`Sección 3.4`)

**Criterios de priorización (⚪):**
1. **Nivel de riesgo (`P × I`):** atención inmediata a todos los riesgos **Críticos (16–25)**.
2. **Impacto legal y continuidad:** riesgos que comprometen facturación, SLA de clientes o datos personales (LOPDP).
3. **Relación costo / esfuerzo (*quick wins*):** controles que aprovechan infraestructura existente (`FW1`/`FW2`, `MON`) o tienen bajo costo de despliegue (MFA, capacitación, respaldo cloud).

| Horizonte | Tipo de control | Riesgos atendidos | Acciones principales |
| :-: | :--- | :--- | :--- |
| **0–30 días** *(Inmediato)* | Preventivo y recuperación | **`R-01` (20)**, **`R-02` (20)**, `R-05` (12), `R-09` (12) | Implementar respaldo 3-2-1 inmutable; activar MFA en AD/nube/Git/VLAN 199; desplegar bóveda PAM y EDR inicial; lanzar primera capacitación contra phishing y aprobar política base de contraseñas. |
| **1–3 meses** *(Corto plazo)* | Preventivo y correctivo | **`R-03` (16)**, `R-04` (15), `R-06` (12), `R-07` (12), `R-11` (9), `R-12` (9) | Crear DMZ dedicada para `WEB` en `FW1`/`FW2`; aplicar mínimo privilegio en BD y `FILE`; endurecer cámaras IP/VLAN 80; habilitar *port security* y control de cambios de red; cifrado de laptops/móviles. *(Alinea con Entregas 02 y 03).* |
| **3–6 meses** *(Mediano plazo)* | Detección y mejora continua | `R-08` (12), `R-10` (9), `R-13` (8), `R-14` (8), `R-15` (3) | Evolucionar `MON` hacia SIEM ligero (p. ej. Wazuh); migrar `AMAZONIA-CORP` a 802.1X/WPA3-Enterprise; probar failover DHCP/DNS/VOIP; formalizar acceso físico al cuarto de servidores y plan de respuesta ante incidentes. *(Alinea con Entrega 04).* |
