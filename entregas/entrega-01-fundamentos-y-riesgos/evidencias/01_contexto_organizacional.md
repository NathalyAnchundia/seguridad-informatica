# 01 — Caracterización del Entorno Organizacional (`Secciones 1.1 y 1.2`)

> **Caso de estudio:** **Amazonía Solutions Cía. Ltda.** *(organización ficticia — modelo académico, no representa una organización ni red real).*
> **Convención de procedencia de datos:**
> - 🟣 **Generado / Caso base ficticio (PDF):** dato tomado del anteproyecto académico previo de *Escalabilidad de Redes* (`Amazonía Solutions Cía. Ltda.`).
> - 🟣+ **Generado (complemento):** dato ficticio verosímil añadido para cubrir los requisitos faltantes de la Guía de Prácticas #01 de Seguridad Informática.
> - 🟢 **Público verificado:** referencia externa o estándar público citado.
> - ⚪ **Juicio del analista:** valoraciones CID, probabilidades, impactos y prioridades.

---

## 1.1 Selección del Entorno Organizacional

Se selecciona una **organización ficticia** denominada **Amazonía Solutions Cía. Ltda.**, cuyo diseño base de red y estructura departamental proviene de un anteproyecto académico previo de la asignatura *Escalabilidad de Redes*. Esta organización resulta idónea para la **Guía de Prácticas #01** porque integra:
- Una infraestructura física distribuida en dos edificios con **100 usuarios** y **8 departamentos**.
- Una arquitectura de red empresarial de **tres capas** (acceso, distribución y núcleo) con **12 VLAN**, **4 routers**, **2 firewalls** y **10 puntos de acceso inalámbricos**.
- Servicios críticos de TI (DHCP, DNS, Web, VoIP, archivos y monitoreo), desarrollo de software, soporte técnico y administración de redes para clientes.

La información que no figuraba en el documento base (bases de datos, aplicaciones web específicas, sistema de autenticación, información sensible, dispositivos móviles, servicios en la nube y estado actual de controles de seguridad) se ha **generado de forma coherente y realista** para una PYME tecnológica de 100 empleados, dejándola claramente etiquetada como **🟣+**.

> **Nota de privacidad:** En cumplimiento de las reglas de la entrega, no se incluyen contraseñas, claves de API, tokens, correos personales, nombres completos, firmas ni diagramas internos de organizaciones reales.

---

## 1.2 Contexto General de la Organización

| Aspecto | Descripción | Origen |
| :--- | :--- | :-: |
| **Nombre ficticio** | **Amazonía Solutions Cía. Ltda.** | 🟣 |
| **Ubicación de referencia** | Cantón Shushufindi, provincia de Sucumbíos, Ecuador *(escenario académico de referencia)* | 🟣 |
| **Actividad principal** | Desarrollo de software, soporte técnico, administración de redes y prestación de servicios tecnológicos | 🟣 |
| **Tamaño / usuarios** | **100 usuarios internos** distribuidos en 8 departamentos | 🟣 |
| **Infraestructura física** | **2 edificios:** Edificio A (área administrativa y comercial) y Edificio B (área técnica y operativa) | 🟣 |
| **Servicios tecnológicos utilizados** | Conectividad de datos LAN/Wi-Fi, telefonía IP (VoIP), videoconferencias, almacenamiento de archivos, monitoreo de red, impresión, videovigilancia IP (CCTV), correo y colaboración en la nube | 🟣 / 🟣+ |
| **Sistemas de información principales** | Portal de clientes y mesa de ayuda (tickets), sistema ERP administrativo-financiero y de facturación, sistema de RRHH y nómina, plataforma de repositorio de código fuente (Git), monitoreo de red (`MON`) | 🟣+ |
| **Conectividad interna** | Arquitectura de 3 capas con 10 switches, **12 VLAN** (`10.10.10.0/24` a `10.10.199.0/24`), 4 routers (`R1`–`R4`) con OSPF multiárea y QoS para voz/video; 10 APs con 2 SSID (`AMAZONIA-CORP` en VLAN 100 y `AMAZONIA-GUEST` en VLAN 110) | 🟣 |
| **Conectividad externa** | Salida a Internet mediante par de firewalls (`FW1` principal, `FW2` respaldo) y enrutamiento BGP hacia proveedor(es) de Internet (ISP); acceso remoto ocasional de soporte/ventas a servicios en la nube | 🟣 / 🟣+ |
| **Personal de TI** | Unidad interna de Tecnología (15 personas entre desarrollo, redes/infraestructura y seguridad básica) y Soporte Técnico (25 técnicos), sin un oficial de seguridad (CISO) dedicado a tiempo completo | 🟣 / 🟣+ |
| **Necesidades de protección** | Proteger el código fuente propietario, los datos financieros/facturación, la información personal de empleados y clientes, las credenciales de administración de redes/clientes, la continuidad de los servicios web/VoIP y la disponibilidad de la conectividad entre edificios | 🟣+ / ⚪ |

---

## 1.3 Distribución de Usuarios y Departamentos

| Departamento | Edificio | Usuarios | VLAN Asignada | Subred | Origen |
| :--- | :-: | :-: | :-: | :---: | :-: |
| Administración | A | 10 | VLAN 10 (`ADMINISTRACION`) | `10.10.10.0/24` | 🟣 |
| Finanzas | A | 8 | VLAN 20 (`FINANZAS`) | `10.10.20.0/24` | 🟣 |
| Recursos Humanos | A | 7 | VLAN 30 (`RRHH`) | `10.10.30.0/24` | 🟣 |
| Ventas | A | 15 | VLAN 40 (`VENTAS`) | `10.10.40.0/24` | 🟣 |
| Dirección | A | 5 | VLAN 10 (`ADMINISTRACION`)* | `10.10.10.0/24` | 🟣 / 🟣+ |
| Tecnología | B | 15 | VLAN 50 (`TECNOLOGIA`) | `10.10.50.0/24` | 🟣 |
| Soporte Técnico | B | 25 | VLAN 60 (`SOPORTE`) | `10.10.60.0/24` | 🟣 |
| Operaciones | B | 15 | VLAN 50/60 (compartida)* | — | 🟣 / 🟣+ |
| **Total** | **2 edificios** | **100** | **12 VLAN totales** | `10.10.0.0/16` | 🟣 |

> **Notas de coherencia sobre el documento base:**
> 1. El documento base menciona brevemente «Edificio A: Administración y Operaciones», pero su tabla formal de departamentos (sección 1.1.2) ubica **Operaciones en el Edificio B** (junto a Tecnología y Soporte Técnico). Se adopta la tabla formal: **Edificio A = 45 usuarios** y **Edificio B = 55 usuarios** (total = **100**).
> 2. En la tabla de VLAN del documento base no existían VLAN exclusivas para Dirección ni Operaciones; por plausibilidad técnica se asigna Dirección a la VLAN 10 (con política de acceso diferenciada propuesta en la Etapa 04) y Operaciones compartiendo segmentos de Edificio B (VLAN 50/60 según función).

### VLAN adicionales de infraestructura y servicios

| VLAN | Nombre | Subred | Propósito | Origen |
| :-: | :--- | :---: | :--- | :-: |
| 70 | `VOZ` | `10.10.70.0/24` | Telefonía IP (20 teléfonos IP, prioridad QoS) | 🟣 |
| 80 | `IOT` | `10.10.80.0/24` | 12 cámaras IP y dispositivos IoT | 🟣 |
| 90 | `SERVIDORES` | `10.10.90.0/24` | 6 servidores internos (`DHCP`, `DNS`, `WEB`, `VOIP`, `FILE`, `MON`) | 🟣 |
| 100 | `WIFI-CORP` | `10.10.100.0/24` | SSID `AMAZONIA-CORP` (WPA2/WPA3, acceso corporativo) | 🟣 |
| 110 | `WIFI-GUEST` | `10.10.110.0/24` | SSID `AMAZONIA-GUEST` (solo Internet, sin acceso interno) | 🟣 |
| 199 | `ADMIN-RED` | `10.10.199.0/24` | Gestión exclusiva de routers, switches, firewalls y APs | 🟣 |

---

## 1.4 Resumen de Parque Tecnológico Base

| Componente | Cantidad | Detalle principal | Origen |
| :--- | :-: | :--- | :-: |
| Computadoras de escritorio | 70 | Estaciones de trabajo cableadas en Edificios A y B | 🟣 |
| Laptops corporativas | 20 | Movilidad para Dirección, Ventas, Tecnología y Soporte | 🟣 |
| Teléfonos IP | 20 | Comunicaciones VoIP en VLAN 70 (`VOZ`) | 🟣 |
| Impresoras de red | 8 | Distribuidas en ambos edificios | 🟣 |
| Cámaras IP (CCTV) | 12 | Videovigilancia física en VLAN 80 (`IOT`) | 🟣 |
| Servidores principales | 6 | `DHCP` (`.10`), `DNS` (`.11`), `WEB` (`.12`), `VOIP` (`.13`), `FILE` (`.14`), `MON` (`.15`) | 🟣 |
| Access Points (AP) | 10 | 5 en Edificio A y 5 en Edificio B | 🟣 |
| Switches | 10 | Arquitectura jerárquica de 3 capas (acceso, distribución, núcleo) | 🟣 |
| Routers | 4 | `R1` principal, `R2` secundario, `R3` Edificio A, `R4` Edificio B | 🟣 |
| Firewalls | 2 | `FW1` principal, `FW2` respaldo | 🟣 |
| Dispositivos móviles | 25 *(estimado)* | Smartphones corporativos/BYOD para Dirección, Ventas y Soporte en campo | 🟣+ |

---

## 1.5 Línea Base de Seguridad (Estado Inicial antes de la Intervención)

Para evaluar riesgos de forma realista, se distingue qué controles **ya existen** en el diseño de referencia y qué brechas **no están implementadas todavía**:

| Estado | Controles / Brechas | Origen |
| :-: | :--- | :-: |
| ✅ **Existentes** | Segmentación lógica en 12 VLAN; red de invitados `AMAZONIA-GUEST` aislada de servidores internos; cifrado WPA2/WPA3 en `AMAZONIA-CORP`; redundancia de routers (`R1`/`R2`) y firewalls (`FW1`/`FW2`); servidor de monitoreo de red (`MON`); VLAN dedicada de gestión (`ADMIN-RED`); QoS para voz y video | 🟣 |
| ⚠️ **Parciales / Débiles** | Copias de seguridad manuales/locales sin verificación periódica ni copia fuera de sitio; monitoreo limitado a disponibilidad de enlaces sin correlación de eventos de seguridad (SIEM); control de accesos por contraseña sin política formal de complejidad/rotación | 🟣+ |
| ❌ **Ausentes (brechas)** | Autenticación multifactor (MFA) generalizada; servidor `WEB` ubicado en VLAN 90 sin DMZ dedicada; esquema de respaldo 3-2-1 inmutable; EDR centralizado en endpoints; NAC / IEEE 802.1X y *port security* completo en switches de acceso; políticas formales de seguridad de la información y plan documentado de respuesta ante incidentes; pruebas periódicas de vulnerabilidades web/BD | 🟣+ |
