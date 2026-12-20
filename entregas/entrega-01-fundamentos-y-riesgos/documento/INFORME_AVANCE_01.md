# UNIVERSIDAD ESTATAL AMAZÓNICA
## Unidad de Organización Curricular: Profesional · Campo de Estudio: Profesionalizante
### INFORME DE PRÁCTICAS DEL COMPONENTE PRÁCTICO-EXPERIMENTAL — AVANCE 01

| Campo | Detalle |
| :--- | :--- |
| **Asignatura** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **Unidad** | Unidad 1 — Fundamentos de Seguridad Informática y Gestión de Riesgos |
| **N.º de Práctica** | Guía de Prácticas #01 — **Entrega 01 (Secciones 1, 2 y 3)** |
| **Título de la Práctica** | Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado |
| **Caso de estudio** | **Amazonía Solutions Cía. Ltda.** *(organización ficticia — modelo académico)* |
| **Modalidad** | Equipo académico *(identificación de integrantes registrada únicamente en el EVA)* |
| **Fecha del informe** | Diciembre de 2026 |
| **Repositorio público** | `https://github.com/NathalyAnchundia/seguridad-informatica` |

> **Aviso de privacidad y alcance:** Esta entrega es estrictamente **documental y de diseño** (no incluye escaneos ni pruebas sobre sistemas reales). No contiene contraseñas, tokens, claves de API, correos personales, nombres completos, firmas ni diagramas internos de organizaciones reales.

---

## 1. INTRODUCCIÓN

### 1.1 Fundamentación teórica

La transformación digital ha incrementado la dependencia de las pequeñas y medianas empresas (PYME) tecnológicas respecto a sus redes, servicios web, bases de datos y plataformas en la nube. En este contexto, la seguridad informática deja de ser un componente aislado para convertirse en una capacidad estratégica orientada a preservar la confidencialidad, integridad, disponibilidad, trazabilidad y continuidad operativa (ISO/IEC, 2022a).

La adopción de marcos de referencia reconocidos permite gestionar los riesgos de forma sistemática y proporcional al tamaño organizacional. La norma **ISO/IEC 27001:2022** define los requisitos de un Sistema de Gestión de Seguridad de la Información (SGSI) basado en riesgos, mientras que **ISO/IEC 27002:2022** detalla 93 controles organizados en cuatro dominios (organizacionales, personas, físicos y tecnológicos) para mitigar amenazas reales (ISO/IEC, 2022b). De forma complementaria, el **NIST Cybersecurity Framework (CSF) 2.0** incorpora la función transversal de gobernanza (*Govern*) junto a *Identify, Protect, Detect, Respond y Recover*, facilitando la priorización ejecutiva de controles (NIST, 2024). Para organizaciones con recursos limitados, los **CIS Critical Security Controls v8.1** —en particular su Grupo de Implementación 1 (IG1)— ofrecen una línea base priorizada de ciberhigiene esencial (Center for Internet Security, 2024).

En el plano regulatorio ecuatoriano, las organizaciones que tratan datos personales de clientes o colaboradores deben considerar los principios de confidencialidad, seguridad y responsabilidad proactiva establecidos en la **Ley Orgánica de Protección de Datos Personales (LOPDP)** (Asamblea Nacional del Ecuador, 2021).

### 1.2 Antecedentes y justificación

En una etapa académica previa de la asignatura *Escalabilidad de Redes*, se diseñó la arquitectura de red empresarial para la empresa ficticia **Amazonía Solutions Cía. Ltda.** (dos edificios, 100 usuarios, 12 VLAN, arquitectura de tres capas, 4 routers, 2 firewalls y 10 puntos de acceso). Dicho antecedente aporta una base técnica sólida de conectividad, pero carecía de un inventario formal de activos de información, clasificación por criticidad, mapeo a estándares de ciberseguridad y matriz priorizada de riesgos.

Este **Avance 01** cubre esa brecha abordando las **Secciones 1, 2 y 3** de la Guía de Prácticas #01, estableciendo los cimientos metodológicos sobre los cuales se construirán la seguridad web (Entrega 02), la seguridad en bases de datos (Entrega 03) y el endurecimiento de redes LAN/Wi-Fi junto con la propuesta integral (Entrega 04).

---

## 2. OBJETIVOS

### Objetivo general
Realizar la caracterización organizacional, clasificación de activos de información, análisis de fundamentos y estándares de seguridad, y gestión priorizada de riesgos de la empresa ficticia **Amazonía Solutions Cía. Ltda.**, como base documental de la Guía de Prácticas #01.

### Objetivos específicos
1. Caracterizar el contexto operativo y tecnológico de la organización e inventariar al menos 12 activos de información (en este avance: **20 activos**) en las 9 categorías requeridas, clasificándolos según Confidencialidad, Integridad y Disponibilidad (CID).
2. Elaborar el diagrama general inicial del entorno tecnológico diferenciando controles existentes y brechas, bajo la convención de etiquetado de procedencia de datos.
3. Aplicar los fundamentos de seguridad informática y relacionar el caso con **ISO/IEC 27001:2022**, **ISO/IEC 27002:2022**, **NIST CSF 2.0** y **CIS Controls v8.1 IG1**, justificando 10 medidas físicas y lógicas.
4. Construir una matriz de riesgos 5×5 con 15 escenarios justificados, mapa de calor y hoja de ruta priorizada en horizontes de 0–30 días, 1–3 meses y 3–6 meses.

---

## 3. DESARROLLO (ESCENARIO Y PROCEDIMIENTO)

- **Escenario de aprendizaje:** práctica experimental de escritorio (entorno documental y de modelado académico).
- **Procedimiento ejecutado:**
  1. **Extracción y depuración del caso base:** se recuperaron los datos estructurales de *Amazonía Solutions Cía. Ltda.* (usuarios, edificios, VLAN, switches, routers, firewalls, APs y servidores base), omitiendo cualquier dato personal, firma o credencial de laboratorio.
  2. **Complemento plausible y etiquetado de procedencia:** los elementos ausentes en el documento base (bases de datos, aplicaciones web, AD/LDAP, información sensible, dispositivos móviles, servicios cloud y brechas de seguridad) se generaron de forma coherente con una PYME tecnológica de 100 empleados y se documentaron en el [registro de procedencia](../evidencias/05_registro_procedencia_datos.md).
  3. **Valoración CID (escala 1–3):** cada uno de los 20 activos recibió puntuación en C, I y D (`Total = C + I + D`: Crítico 8–9, Alto 6–7, Medio 4–5, Bajo 3).
  4. **Modelado arquitectónico inicial:** se construyó el diagrama general en Mermaid y en formato editable `.drawio`, rotulado explícitamente como *modelo académico, no representa la red real*.
  5. **Mapeo normativo y matriz de riesgos 5×5:** se aplicaron los 8 principios de seguridad, se vincularon controles verificados de ISO/IEC 27001/27002:2022, NIST CSF 2.0 y CIS v8.1 IG1, y se evaluaron 15 riesgos (`NR = P × I`) con su mapa de calor y hoja de ruta.

### Convención de etiquetado de datos

| Etiqueta | Significado |
| :-: | :--- |
| 🟢 | **Público verificado:** normas, marcos de referencia y legislación citable |
| 🟣 | **Caso base ficticio (PDF):** información heredada del anteproyecto *Escalabilidad de Redes* |
| 🟣+ | **Generado (complemento):** información ficticia plausible creada para completar la guía |
| ⚪ | **Juicio del analista:** valoraciones CID, probabilidades, impactos y prioridades |

---

## 4. RESULTADOS

### 4.1 Sección 1 — Caracterización Organizacional, Activos CID y Diagrama Inicial

**Contexto resumido:** **Amazonía Solutions Cía. Ltda.** (🟣) es una empresa ficticia dedicada al desarrollo de software, soporte técnico, administración de redes y servicios tecnológicos, ubicada referencialmente en Shushufindi, Sucumbíos (Ecuador). Cuenta con **100 usuarios** en **2 edificios**: Edificio A (Administración 10, Finanzas 8, RRHH 7, Ventas 15, Dirección 5 = **45 usuarios**) y Edificio B (Tecnología 15, Soporte Técnico 25, Operaciones 15 = **55 usuarios**). *(Nota: se adopta la distribución formal de la tabla 1.1.2 del documento base, que ubica Operaciones en el Edificio B).*

La infraestructura base comprende 70 PCs, 20 laptops, 20 teléfonos IP, 8 impresoras, 12 cámaras IP, 6 servidores (`DHCP`, `DNS`, `WEB`, `VOIP`, `FILE`, `MON`), 10 APs (`AMAZONIA-CORP` y `AMAZONIA-GUEST`), 10 switches en tres capas, 4 routers (`R1`–`R4`), 2 firewalls (`FW1`/`FW2`) y **12 VLAN** (`10`–`199`).

#### Inventario resumido de activos y clasificación CID (`ACT-01` a `ACT-20`)

| ID | Categoría | Activo | C | I | D | Total | Criticidad | Origen |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :-: |
| `ACT-01` | Bases de datos | BD ERP, facturación y finanzas | 3 | 3 | 3 | 9 | 🔴 Crítico | 🟣+ |
| `ACT-02` | Bases de datos | BD CRM, proyectos y tickets | 3 | 3 | 3 | 9 | 🔴 Crítico | 🟣+ |
| `ACT-03` | Bases de datos | BD RRHH y nómina | 3 | 3 | 2 | 8 | 🔴 Crítico | 🟣+ |
| `ACT-04` | Información sensible | Credenciales privilegiadas (red/clientes) | 3 | 3 | 3 | 9 | 🔴 Crítico | 🟣+ |
| `ACT-05` | Información sensible | Código fuente propietario y docs técnicos | 3 | 3 | 2 | 8 | 🔴 Crítico | 🟣+ |
| `ACT-06` | Información sensible | Contratos y datos personales de clientes | 3 | 3 | 2 | 8 | 🔴 Crítico | 🟣+ |
| `ACT-07` | Aplicaciones web | Portal de clientes y mesa de ayuda (`WEB`) | 2 | 3 | 3 | 8 | 🔴 Crítico | 🟣 / 🟣+ |
| `ACT-08` | Aplicaciones web | Sistema ERP interno (`WEB`) | 3 | 3 | 2 | 8 | 🔴 Crítico | 🟣 / 🟣+ |
| `ACT-09` | Autenticación | Directorio de identidades AD / LDAP | 3 | 3 | 3 | 9 | 🔴 Crítico | 🟣+ |
| `ACT-10` | Servidores | Servidor de archivos `FILE` (`.90.14`) | 3 | 3 | 3 | 9 | 🔴 Crítico | 🟣 |
| `ACT-11` | Servidores | Servidores `DHCP` (`.10`) y `DNS` (`.11`) | 1 | 3 | 3 | 7 | 🟠 Alto | 🟣 |
| `ACT-12` | Servidores | Servidor de telefonía `VOIP` (`.13`) | 2 | 2 | 3 | 7 | 🟠 Alto | 🟣 |
| `ACT-13` | Servidores | Servidor de monitoreo `MON` (`.15`) | 2 | 2 | 2 | 6 | 🟠 Alto | 🟣 |
| `ACT-14` | Redes LAN/Wi-Fi | Perímetro y núcleo (`FW1/2`, `R1–R4`, switches) | 2 | 3 | 3 | 8 | 🔴 Crítico | 🟣 |
| `ACT-15` | Redes LAN/Wi-Fi | Red Wi-Fi corporativa (`AMAZONIA-CORP`, 10 AP) | 2 | 2 | 3 | 7 | 🟠 Alto | 🟣 |
| `ACT-16` | Redes LAN/Wi-Fi | Red Wi-Fi de invitados (`AMAZONIA-GUEST`) | 1 | 2 | 2 | 5 | 🟡 Medio | 🟣 |
| `ACT-17` | Equipos informáticos | Estaciones (70 PCs) y laptops (20) | 2 | 2 | 3 | 7 | 🟠 Alto | 🟣 |
| `ACT-18` | Equipos informáticos | Impresoras (8), tel. IP (20), cámaras IP (12) | 1 | 2 | 2 | 5 | 🟡 Medio | 🟣 |
| `ACT-19` | Dispositivos móviles | Smartphones corporativos / BYOD (~25) | 2 | 2 | 2 | 6 | 🟠 Alto | 🟣+ |
| `ACT-20` | Servicios en la nube | Correo, suite ofimática, Git y respaldo cloud | 3 | 3 | 3 | 9 | 🔴 Crítico | 🟣+ |

**Distribución de criticidad:** **12 Críticos (60%)**, **6 Altos (30%)**, **2 Medios (10%)** y **0 Bajos (0%)**. El detalle completo con propietarios y justificaciones se encuentra en [02_inventario_y_clasificacion_activos_cid.md](../evidencias/02_inventario_y_clasificacion_activos_cid.md).

**Diagrama general inicial (1.5):** Disponible en formato Mermaid ([03_diagrama_general_entorno_inicial.md](../evidencias/03_diagrama_general_entorno_inicial.md)) y editable en Draw.io ([diagrama_entorno_amazonia_solutions.drawio](../evidencias/diagrama_entorno_amazonia_solutions.drawio)). Evidencia la segmentación por edificios y VLAN, así como las brechas críticas iniciales: ausencia de DMZ dedicada para `WEB`, ausencia de MFA/PAM, sin respaldo 3-2-1 inmutable, sin EDR ni SIEM centralizado.

---

### 4.2 Sección 2 — Fundamentos, Modelos, Estándares y Controles

Los **8 conceptos clave** (confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad) se aterrizaron a escenarios concretos de la organización y se relacionaron con cuatro marcos vigentes:
- **ISO/IEC 27001:2022:** cláusulas `4.1`–`4.2`, `5.1`, `6.1.2`–`6.1.3`, `8.2`–`8.3`, `9.1` y `10.2` para estructurar el SGSI basado en riesgos.
- **ISO/IEC 27002:2022:** controles verificados `5.1`, `5.9`, `5.15`, `5.17`, `5.23`, `5.24`, `6.3`, `7.2`, `7.4`, `8.1`, `8.2`, `8.5`, `8.7`, `8.8`, `8.9`, `8.13`, `8.15`, `8.16`, `8.20`, `8.22`, `8.24` y `8.28`.
- **NIST CSF 2.0:** funciones `GV` (`GV.PO-01`, `GV.OC-03`), `ID` (`ID.AM-01`, `ID.RA-01`), `PR` (`PR.AA-01/03/05/06`, `PR.AT-01`, `PR.DS-01/02/11`, `PR.IR-01`, `PR.PS-01/02/06`), `DE` (`DE.CM-01`, `DE.AE-02`), `RS` (`RS.MA-01`) y `RC` (`RC.RP-01`).
- **CIS Controls v8.1 (IG1):** `CIS 1–12`, `CIS 14` y `CIS 17`.

Se definieron **10 medidas de seguridad física y lógica** ajustadas al presupuesto de una PYME de 100 usuarios, destacando: control de acceso físico y UPS en el cuarto de servidores, respaldo **3-2-1 inmutable** (`8.13` / `PR.DS-11`), **MFA + bóveda PAM** (`8.2`, `8.5` / `PR.AA-03`), **EDR** en endpoints (`8.7`), gestión de parches/hardening (`8.8`, `8.9`), **DMZ dedicada** para `WEB` (`8.22`), 802.1X/*port security* (`8.20`), **SIEM ligero** sobre `MON` (`8.15`, `8.16`), y políticas/capacitación contra phishing (`5.1`, `6.3`, `5.24`). La tabla relacional completa y la justificación costo-esfuerzo constan en [04_tablas_controles_y_matriz_riesgos.md](../evidencias/04_tablas_controles_y_matriz_riesgos.md).

---

### 4.3 Sección 3 — Gestión del Riesgo, Amenazas y Priorización

Se identificaron **15 riesgos** (`R-01` a `R-15`) evaluados en escala 5×5 (`NR = P × I`; Crítico 16–25, Alto 10–15, Moderado 5–9, Bajo 1–4):

| ID | Activo | Amenaza principal | P | I | NR | Nivel | Tratamiento | Plazo |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: | :--- | :-: |
| **`R-01`** | `ACT-01`, `ACT-10` | Ransomware sin respaldo 3-2-1 ni EDR | 4 | 5 | **20** | 🔴 Crítico | Respaldo 3-2-1 inmutable + EDR | 0–30 d |
| **`R-02`** | `ACT-04`, `ACT-09` | Robo de credenciales privilegiadas (sin MFA/PAM) | 4 | 5 | **20** | 🔴 Crítico | MFA obligatorio + bóveda PAM | 0–30 d |
| **`R-03`** | `ACT-07`, `ACT-08` | Ataque web sin DMZ dedicada ni WAF | 4 | 4 | **16** | 🔴 Crítico | DMZ en `FW1/2` + auditoría OWASP | 1–3 m |
| `R-04` | `ACT-01`–`03` | Inyección SQL / acceso indebido a BD | 3 | 5 | **15** | 🟠 Alto | Mínimo privilegio + consultas preparadas | 1–3 m |
| `R-05` | `ACT-17`, `ACT-20` | Phishing e ingeniería social | 4 | 3 | **12** | 🟠 Alto | Formación + DMARC/SPF/DKIM | 0–30 d |
| `R-06` | `ACT-05`, `ACT-06` | Fuga de código fuente o contratos | 3 | 4 | **12** | 🟠 Alto | Permisos, cifrado y NDA | 1–3 m |
| `R-07` | `ACT-14` | Mala configuración / caída de red | 3 | 4 | **12** | 🟠 Alto | Respaldo config. + *port security* | 1–3 m |
| `R-08` | `ACT-13` | Detección tardía (sin SIEM) | 4 | 3 | **12** | 🟠 Alto | SIEM ligero (Wazuh) | 3–6 m |
| `R-09` | `ACT-20` | Compromiso de cuenta cloud / Git | 3 | 4 | **12** | 🟠 Alto | MFA SaaS + copias secundarias | 0–30 d |
| `R-10` | `ACT-15` | Interceptación Wi-Fi / *rogue AP* | 3 | 3 | **9** | 🟡 Moderado | WPA3-Enterprise (802.1X) | 3–6 m |
| `R-11` | `ACT-19` | Robo/pérdida de móvil o laptop | 3 | 3 | **9** | 🟡 Moderado | Cifrado + MDM básico | 1–3 m |
| `R-12` | `ACT-18` | Explotación IoT / cámaras IP | 3 | 3 | **9** | 🟡 Moderado | Firmware + claves + ACL VLAN 80 | 1–3 m |
| `R-13` | `ACT-11`, `ACT-12` | Caída de `DHCP`, `DNS` o `VOIP` | 2 | 4 | **8** | 🟡 Moderado | Failover + snapshots | 3–6 m |
| `R-14` | `ACT-14`, `ACT-10` | Falla eléctrica / acceso físico | 2 | 4 | **8** | 🟡 Moderado | Control acceso rack + UPS | 3–6 m |
| `R-15` | `ACT-16` | Abuso de ancho de banda `WIFI-GUEST` | 3 | 1 | **3** | 🟢 Bajo | Límite de velocidad + aislamiento | 3–6 m |

**Resumen:** **3 Críticos (20%)**, **6 Altos (40%)**, **5 Moderados (33%)**, **1 Bajo (7%)**. La hoja de ruta prioriza primero los riesgos con mayor combinación de probabilidad, impacto legal/operativo y retorno costo-esfuerzo (**0–30 días:** `R-01`, `R-02`, `R-05`, `R-09`; **1–3 meses:** `R-03`, `R-04`, `R-06`, `R-07`, `R-11`, `R-12`; **3–6 meses:** `R-08`, `R-10`, `R-13`, `R-14`, `R-15`).

---

## 5. CONCLUSIONES PARCIALES

1. Aunque **Amazonía Solutions Cía. Ltda.** parte de una base sólida de segmentación lógica (12 VLAN, redundancia de routers/firewalls y aislamiento de invitados), **el 60% de sus activos (12 de 20) tiene criticidad alta-crítica**, lo que exige controles más allá de la conectividad básica.
2. Los tres riesgos críticos identificados —**ransomware sin respaldo inmutable (`R-01`, NR=20)**, **robo de credenciales sin MFA/PAM (`R-02`, NR=20)** y **exposición del servidor `WEB` sin DMZ (`R-03`, NR=16)**— representan puntos únicos de impacto capaces de comprometer simultáneamente la operación, la confidencialidad de clientes y el cumplimiento legal.
3. La alineación con **ISO/IEC 27001/27002:2022**, **NIST CSF 2.0** y **CIS Controls v8.1 IG1** permitió priorizar controles realistas y de alto retorno (*quick wins* en 0–30 días) sin sobredimensionar costos para una PYME de 100 empleados.
4. Este avance deja trazabilidad completa entre activos, estándares, brechas y riesgos, preparando directamente el terreno técnico para la **Entrega 02 (Seguridad Web — `R-03`)**, la **Entrega 03 (Seguridad en Bases de Datos — `R-04`)** y la **Entrega 04 (Redes LAN/Wi-Fi, monitoreo y propuesta final)**.

---

## 6. BIBLIOGRAFÍA (APA 7.ª Edición)

Asamblea Nacional del Ecuador. (2021). *Ley Orgánica de Protección de Datos Personales*. Registro Oficial Quinto Suplemento N.º 459.

Center for Internet Security. (2024). *CIS Critical Security Controls Version 8.1*. Center for Internet Security. https://www.cisecurity.org/controls

International Organization for Standardization & International Electrotechnical Commission. (2022a). *Information security, cybersecurity and privacy protection — Information security management systems — Requirements* (ISO/IEC Standard No. 27001:2022). https://www.iso.org/standard/27001

International Organization for Standardization & International Electrotechnical Commission. (2022b). *Information security, cybersecurity and privacy protection — Information security controls* (ISO/IEC Standard No. 27002:2022). https://www.iso.org/standard/75652.html

National Institute of Standards and Technology. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29). U.S. Department of Commerce. https://doi.org/10.6028/NIST.CSWP.29

OWASP Foundation. (2021). *OWASP Top 10:2021 — The ten most critical web application security risks*. https://owasp.org/Top10/

Universidad Estatal Amazónica. (2026). *Guía de Prácticas #01: Seguridad Informática (`UEA-L-UFPTI-015`)*. Documento interno de asignatura.

---

## 7. ANEXOS

- **Anexo A:** [01_contexto_organizacional.md](../evidencias/01_contexto_organizacional.md) — Caracterización completa, departamentos, VLAN y línea base.
- **Anexo B:** [02_inventario_y_clasificacion_activos_cid.md](../evidencias/02_inventario_y_clasificacion_activos_cid.md) — Inventario de 20 activos (`ACT-01`–`ACT-20`) clasificados por CID.
- **Anexo C:** [03_diagrama_general_entorno_inicial.md](../evidencias/03_diagrama_general_entorno_inicial.md) y [diagrama_entorno_amazonia_solutions.drawio](../evidencias/diagrama_entorno_amazonia_solutions.drawio) — Diagrama general inicial (modelo académico).
- **Anexo D:** [04_tablas_controles_y_matriz_riesgos.md](../evidencias/04_tablas_controles_y_matriz_riesgos.md) — Fundamentos, estándares, 10 medidas, tabla relacional, matriz 5×5, mapa de calor y hoja de ruta.
- **Anexo E:** [05_registro_procedencia_datos.md](../evidencias/05_registro_procedencia_datos.md) — Registro transparente de procedencia de datos (🟢 / 🟣 / 🟣+ / ⚪).
