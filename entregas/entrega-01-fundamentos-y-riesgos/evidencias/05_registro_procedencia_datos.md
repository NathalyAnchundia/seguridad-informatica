# 05 — Registro de Procedencia de Datos y Reglas de Generación

> **Propósito:** Garantizar transparencia total ante el docente sobre qué datos provienen de fuentes públicas verificables, cuáles provienen del anteproyecto ficticio previo (`Amazonía Solutions Cía. Ltda.`) y cuáles fueron generados para completar los requisitos de la Guía de Prácticas #01 de Seguridad Informática.

---

## 1. Convención de Etiquetado Utilizada

| Etiqueta | Significado | Aplicación en la Entrega 01 |
| :-: | :--- | :--- |
| 🟢 | **Público verificado** | Estándares, marcos normativos, guías académicas y normativa citable |
| 🟣 | **Caso base ficticio (PDF)** | Datos heredados del informe previo de *Escalabilidad de Redes* (`Amazonía Solutions Cía. Ltda.`) |
| 🟣+ | **Generado (complemento)** | Datos ficticios creados para completar secciones no cubiertas en el PDF base (BD, apps web, autenticación, nube, móviles, brechas) |
| ⚪ | **Juicio del analista** | Valoraciones CID, probabilidades, impactos, niveles de riesgo, priorización y plazos |

---

## 2. Tabla de Fuentes y Estándares Públicos Verificados (🟢)

| Código | Dato / Referencia | Fuente pública | Uso en la Entrega 01 |
| :-: | :--- | :--- | :--- |
| **F-01** | Estructura y requisitos de las Secciones 1, 2 y 3, restricciones éticas y formato UEA | *Guía de Prácticas #01 — Seguridad Informática (`UEA-L-UFPTI-015`)*, Universidad Estatal Amazónica | Alcance, checklist y formato del informe |
| **F-02** | Cláusulas y controles de gestión de seguridad de la información | ISO/IEC 27001:2022 e ISO/IEC 27002:2022 (ISO/IEC) | Mapeo de controles en Sección 2 |
| **F-03** | Funciones y subcategorías de ciberseguridad (GV, ID, PR, DE, RS, RC) | *NIST Cybersecurity Framework (CSF) 2.0* (NIST, 2024) | Mapeo de funciones y controles en Sección 2 |
| **F-04** | Controles base para PYMEs (Implementation Group 1) | *CIS Critical Security Controls v8.1* (Center for Internet Security, 2024) | Priorización práctica de controles |
| **F-05** | Referencia de riesgos y vulnerabilidades web | *OWASP Top 10:2021* (OWASP Foundation) | Base conceptual de amenazas web (`R-03`, `R-07`) |
| **F-06** | Contexto de protección de datos personales en Ecuador | *Ley Orgánica de Protección de Datos Personales (LOPDP)*, Ecuador (2021) | Justificación de impacto legal en `ACT-03` y `ACT-06` |

---

## 3. Tabla de Datos del Caso Base Ficticio (🟣) y Complementos Generados (🟣+)

| Elemento | Etiqueta | Razón de plausibilidad / origen |
| :--- | :-: | :--- |
| Nombre (`Amazonía Solutions Cía. Ltda.`), actividad, 2 edificios, 8 departamentos, 100 usuarios | 🟣 | Tomados directamente del anteproyecto académico *Escalabilidad de Redes* |
| Parque de red: 70 PCs, 20 laptops, 20 teléfonos IP, 8 impresoras, 12 cámaras IP, 6 servidores, 10 APs, 10 switches, 4 routers (`R1`–`R4`), 2 firewalls (`FW1`/`FW2`) | 🟣 | Tomados del anteproyecto base; coherentes con una PYME tecnológica de 100 usuarios |
| Plan de 12 VLAN (`10`–`199`), subredes `10.10.X.0/24`, servidores `.90.10`–`.90.15`, SSIDs `AMAZONIA-CORP` y `AMAZONIA-GUEST` | 🟣 | Tomados del anteproyecto base |
| Ubicación de **Operaciones** en el Edificio B (55 usuarios en B, 45 en A) | 🟣 / ⚪ | Se resuelve la pequeña discrepancia textual entre la pág. 4 y la tabla 1.1.2 (pág. 5) del PDF base adoptando la tabla formal |
| Asignación provisional de Dirección a VLAN 10 y Operaciones a VLAN 50/60 | 🟣+ | El PDF base no declaraba VLAN separadas para esas dos áreas |
| Bases de datos (`ACT-01` ERP/facturación, `ACT-02` CRM/tickets, `ACT-03` RRHH/nómina) | 🟣+ | Necesarias para cubrir la categoría «Bases de datos» de la guía; coherentes con una empresa de desarrollo y soporte |
| Aplicaciones web (`ACT-07` portal de clientes/tickets, `ACT-08` ERP interno) | 🟣+ | Detallan la función genérica del servidor `WEB` (`10.10.90.12`) del PDF base |
| Sistema de autenticación interno AD/LDAP (`ACT-09`) y ausencia inicial de MFA | 🟣+ | Necesario para cubrir la categoría «Sistemas de autenticación»; típico en PYMEs sin madurez de seguridad |
| Información sensible: credenciales de clientes (`ACT-04`), código fuente (`ACT-05`), contratos/datos personales (`ACT-06`) | 🟣+ | Derivan directamente de las actividades declaradas (desarrollo de software, soporte y administración de redes) |
| ~25 smartphones corporativos/BYOD (`ACT-19`) | 🟣+ | Estimación conservadora para Dirección, Ventas y Soporte Técnico en campo |
| Servicios en la nube (`ACT-20`: correo, suite ofimática, Git y respaldo cloud) | 🟣+ | Estándar en empresas tecnológicas actuales de 100 empleados |
| Brechas de seguridad (sin DMZ dedicada, sin respaldos 3-2-1 inmutables, sin EDR, sin SIEM, sin 802.1X, sin políticas formales) | 🟣+ / ⚪ | Representan un estado realista inicial para justificar el análisis de riesgos y la hoja de ruta de las Entregas 02–04 |

---

## 4. Reglas de Generación y Privacidad Aplicadas

1. **Coherencia con el tamaño real del caso:** todos los controles propuestos y brechas corresponden a una PYME tecnológica de 100 usuarios, evitando soluciones desproporcionadas.
2. **Cero datos personales o secretos:** no se incluyeron nombres de personas reales, firmas, direcciones de correo personal, contraseñas, frases de paso (se omitieron expresamente las claves de laboratorio del documento base), tokens, RUC ni direcciones IP públicas reales.
3. **Cero afectación a sistemas reales:** el análisis es 100% documental y de diseño en un modelo académico ficticio.
