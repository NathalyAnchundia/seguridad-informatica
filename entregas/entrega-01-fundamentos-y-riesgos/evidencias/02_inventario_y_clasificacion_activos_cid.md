# 02 — Inventario y Clasificación de Activos de Información (`Secciones 1.3 y 1.4`)

> **Organización:** **Amazonía Solutions Cía. Ltda.** *(modelo académico ficticio)*.
> **Cobertura:** **20 activos** (`ACT-01` a `ACT-20`) cubriendo las **9 categorías exigidas** por la Guía de Prácticas #01.

---

## 1. Metodología de Clasificación CID

Cada activo se valora en **Confidencialidad (C)**, **Integridad (I)** y **Disponibilidad (D)** en escala **1–3**:

| Nivel | Criterios C (Confidencialidad) | Criterios I (Integridad) | Criterios D (Disponibilidad) |
| :-: | :--- | :--- | :--- |
| **3 (Alto)** | Información crítica, personal, financiera o credenciales cuya divulgación causa daño grave o legal | Una alteración afecta facturación, nómina, código en producción o acceso privilegiado | Su caída paraliza la operación principal o incumple acuerdos con clientes (SLA) |
| **2 (Medio)** | Información interna de negocio con exposición moderada si se filtra | Alteración detectable/corregible con impacto operativo moderado | Interrupción tolerable por algunas horas con alternativas manuales |
| **1 (Bajo)** | Información pública o de bajo impacto ante divulgación | Alteración menor de fácil restauración | Baja afectación operativa si queda temporalmente indisponible |

**Cálculo de criticidad:** `Total = C + I + D`
- 🔴 **Crítico:** `8–9`
- 🟠 **Alto:** `6–7`
- 🟡 **Medio:** `4–5`
- 🟢 **Bajo:** `3`

**Leyenda de origen:**
- 🟣 Caso base ficticio (PDF *Amazonía Solutions Cía. Ltda.*)
- 🟣+ Generado (complemento verosímil para completar categorías faltantes)
- ⚪ Juicio del analista (valoraciones C, I, D y criticidad)

---

## 2. Inventario Maestro de Activos y Clasificación CID

| ID | Categoría | Activo | Cantidad / Ubicación | Propietario | C | I | D | Total | Criticidad | Justificación breve (⚪) | Origen |
| :-: | :--- | :--- | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :--- | :-: |
| **ACT-01** | Bases de datos | **BD ERP, facturación y finanzas** *(PostgreSQL en clúster/VM interna)* | 1 instancia · VLAN 90 | Dir. Financiera | 3 | 3 | 3 | **9** | 🔴 Crítico | Sostiene la contabilidad, facturación y registros fiscales obligatorios de la empresa. | 🟣+ |
| **ACT-02** | Bases de datos | **BD CRM, proyectos y tickets de soporte** | 1 instancia · VLAN 90 | Jefatura de Soporte / Operaciones | 3 | 3 | 3 | **9** | 🔴 Crítico | Almacena incidentes, acuerdos de servicio (SLA) y datos operativos de clientes. | 🟣+ |
| **ACT-03** | Bases de datos | **BD de Recursos Humanos y nómina** | 1 instancia · VLAN 90 | Jefatura de RRHH | 3 | 3 | 2 | **8** | 🔴 Crítico | Contiene datos personales sensibles, contratos y nómina de los 100 empleados. | 🟣+ |
| **ACT-04** | Información sensible | **Credenciales privilegiadas de red y clientes administrados** | Bóveda pendiente · VLAN 50/199 | Jefatura de Tecnología | 3 | 3 | 3 | **9** | 🔴 Crítico | Su robo permite tomar control total de la red propia y de clientes atendidos. | 🟣+ |
| **ACT-05** | Información sensible | **Código fuente propietario y documentación técnica** | Repositorios internos/nube | Jefatura de Desarrollo (TI) | 3 | 3 | 2 | **8** | 🔴 Crítico | Constituye la propiedad intelectual central y ventaja competitiva del negocio. | 🟣+ |
| **ACT-06** | Información sensible | **Contratos, expedientes financieros y datos personales de clientes** | Servidor `FILE` (`10.10.90.14`) | Dirección / Finanzas | 3 | 3 | 2 | **8** | 🔴 Crítico | Una filtración o cifrado genera daño reputacional, contractual y legal (LOPDP). | 🟣+ |
| **ACT-07** | Aplicaciones web | **Portal de clientes y mesa de ayuda (tickets web)** | Servidor `WEB` (`10.10.90.12`) | Jefatura de Soporte / TI | 2 | 3 | 3 | **8** | 🔴 Crítico | Canal principal expuesto para clientes; su caída o intrusión afecta la imagen y SLA. | 🟣 / 🟣+ |
| **ACT-08** | Aplicaciones web | **Sistema ERP administrativo-financiero interno** | Servidor `WEB` (`10.10.90.12`) | Administración / Finanzas | 3 | 3 | 2 | **8** | 🔴 Crítico | Procesa compras, pagos, facturación y reportes de dirección interna. | 🟣 / 🟣+ |
| **ACT-09** | Sistemas de autenticación | **Directorio de identidades interno (AD / LDAP) y cuentas admin** | Infraestructura VLAN 90 | Jefatura de Tecnología | 3 | 3 | 3 | **9** | 🔴 Crítico | Gobierna el acceso lógico de los 100 usuarios y privilegios de administración. | 🟣+ |
| **ACT-10** | Servidores | **Servidor de archivos `FILE`** (`10.10.90.14`) | 1 servidor · VLAN 90 | Jefatura de Tecnología | 3 | 3 | 3 | **9** | 🔴 Crítico | Concentra documentos compartidos críticos y es blanco directo de ransomware. | 🟣 |
| **ACT-11** | Servidores | **Servidores de red base `DHCP` (`.10`) y `DNS` (`.11`)** | 2 servidores · VLAN 90 | Jefatura de Tecnología | 1 | 3 | 3 | **7** | 🟠 Alto | Sin DHCP/DNS la red interna pierde conectividad y resolución hacia servicios y nube. | 🟣 |
| **ACT-12** | Servidores | **Servidor de telefonía IP `VOIP`** (`10.10.90.13`) | 1 servidor · VLAN 90 | Soporte / Operaciones | 2 | 2 | 3 | **7** | 🟠 Alto | Mantiene la atención telefónica de ventas y soporte técnico (20 teléfonos IP). | 🟣 |
| **ACT-13** | Servidores | **Servidor de monitoreo de red `MON`** (`10.10.90.15`) | 1 servidor · VLAN 90 | Jefatura de Tecnología | 2 | 2 | 2 | **6** | 🟠 Alto | Permite detectar caídas e incidentes; su manipulación oculta intrusiones. | 🟣 |
| **ACT-14** | Redes LAN e inalámbricas | **Perímetro y núcleo de red (`FW1`/`FW2`, `R1`–`R4`, switches de núcleo/distribución)** | 2 FW, 4 R, 10 SW · VLAN 199 | Jefatura de Tecnología | 2 | 3 | 3 | **8** | 🔴 Crítico | Sostiene toda la comunicación entre edificios, segmentación VLAN y salida a Internet. | 🟣 |
| **ACT-15** | Redes LAN e inalámbricas | **Red inalámbrica corporativa (`AMAZONIA-CORP`) y 10 APs** | 10 APs (5 Ed. A, 5 Ed. B) · VLAN 100 | Jefatura de Tecnología | 2 | 2 | 3 | **7** | 🟠 Alto | Provee movilidad corporativa; vulnerable a interceptación o APs falsos si no se endurece. | 🟣 |
| **ACT-16** | Redes LAN e inalámbricas | **Red inalámbrica de invitados (`AMAZONIA-GUEST`)** | VLAN 110 | Jefatura de Tecnología | 1 | 2 | 2 | **5** | 🟡 Medio | Aislada hacia Internet; riesgo acotado si se mantienen reglas de filtrado estrictas. | 🟣 |
| **ACT-17** | Equipos informáticos | **Estaciones de escritorio (70 PCs) y laptops corporativas (20)** | 90 equipos · Edificios A y B | Todas las áreas / TI | 2 | 2 | 3 | **7** | 🟠 Alto | Principal vector de entrada para malware y phishing; las laptops añaden riesgo de robo físico. | 🟣 |
| **ACT-18** | Equipos informáticos | **Periféricos: impresoras (8), teléfonos IP (20) y cámaras IP (12)** | 40 dispositivos · VLAN 70/80 | Operaciones / Seguridad física | 1 | 2 | 2 | **5** | 🟡 Medio | Equipos IoT/periféricos suelen tener firmware desactualizado y contraseñas por defecto. | 🟣 |
| **ACT-19** | Dispositivos móviles | **Smartphones corporativos y BYOD (Ventas, Dirección, Soporte)** | ~25 equipos (estimado) | Ventas / Dirección / Soporte | 2 | 2 | 2 | **6** | 🟠 Alto | Acceden a correo, mensajería y tickets desde fuera del perímetro corporativo. | 🟣+ |
| **ACT-20** | Servicios en la nube | **Correo corporativo, suite ofimática, repositorios Git y respaldo cloud** | Servicios SaaS externos | Jefatura de Tecnología / Dirección | 3 | 3 | 3 | **9** | 🔴 Crítico | Concentra comunicaciones externas, copias de código y posible respaldo fuera de sitio. | 🟣+ |

---

## 3. Resumen Estadístico del Inventario

| Nivel de Criticidad | Rango (C+I+D) | Cantidad | Porcentaje | IDs incluidos |
| :--- | :-: | :-: | :-: | :--- |
| 🔴 **Crítico** | 8–9 | **12** | 60% | `ACT-01`, `ACT-02`, `ACT-03`, `ACT-04`, `ACT-05`, `ACT-06`, `ACT-07`, `ACT-08`, `ACT-09`, `ACT-10`, `ACT-14`, `ACT-20` |
| 🟠 **Alto** | 6–7 | **6** | 30% | `ACT-11`, `ACT-12`, `ACT-13`, `ACT-15`, `ACT-17`, `ACT-19` |
| 🟡 **Medio** | 4–5 | **2** | 10% | `ACT-16`, `ACT-18` |
| 🟢 **Bajo** | 3 | **0** | 0% | — |
| **Total** | — | **20** | **100%** | — |

### Cobertura de las 9 categorías de la guía

| # | Categoría exigida por la guía | Activos asignados |
| :-: | :--- | :--- |
| 1 | Equipos informáticos | `ACT-17`, `ACT-18` |
| 2 | Servidores | `ACT-10`, `ACT-11`, `ACT-12`, `ACT-13` |
| 3 | Bases de datos | `ACT-01`, `ACT-02`, `ACT-03` |
| 4 | Aplicaciones web | `ACT-07`, `ACT-08` |
| 5 | Sistemas de autenticación | `ACT-09` |
| 6 | Información sensible | `ACT-04`, `ACT-05`, `ACT-06` |
| 7 | Redes LAN e inalámbricas | `ACT-14`, `ACT-15`, `ACT-16` |
| 8 | Dispositivos móviles | `ACT-19` |
| 9 | Servicios en la nube | `ACT-20` |
