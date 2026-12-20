<<<<<<< HEAD
# Seguridad Informática — Guía de Prácticas #01 (`UEA-L-UFPTI-015`)

Proyecto académico de la asignatura **Seguridad Informática** de la carrera de **Ingeniería en Telecomunicaciones e Informática** de la **Universidad Estatal Amazónica (UEA)**.

> [!IMPORTANT]
> **Estado actual del proyecto:** Caso de estudio definido (**Amazonía Solutions Cía. Ltda.**, empresa ficticia — modelo académico). La **Entrega 01 (`Secciones 1, 2 y 3`)** está completa en el repositorio local; solo falta **grabar el video (5–7 min)**, pegar su enlace en el `README.md` de la entrega y hacer `commit`/`push` a GitHub.

---

## 1. Ficha General de la Práctica

| Campo | Detalle |
| --- | --- |
| **Asignatura** | Seguridad Informática |
| **Código** | `UEA-L-UFPTI-015` |
| **Unidad de Organización Curricular** | Profesional |
| **Unidad** | Unidad N° 4 — Seguridad en Redes LAN e Inalámbricas *(integra todas las unidades)* |
| **N° de Práctica** | 1 (`Guía de Prácticas #01`) |
| **Título** | Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado |
| **Tipo de práctica** | Prácticas experimentales de escritorio |
| **Duración** | 32 horas |
| **Modalidad** | Individual o grupal (máximo 3 personas) |
| **Periodo de desarrollo** | Semanas 1 a 15 |
| **Entrega final** | Semana 16 — Informe en formato UEA + Video (10–15 min) en Aula Virtual (Moodle) |
| **Repositorio** | [`NathalyAnchundia/seguridad-informatica`](https://github.com/NathalyAnchundia/seguridad-informatica) |

---

## 2. Documentación Base del Proyecto

- [Guia_Practicas_01_Seguridad_Informatica.pdf](guia/Guia_Practicas_01_Seguridad_Informatica.pdf) — Guía oficial de la UEA.
- [INSTRUCCIONES_BASE_ESTUDIANTES.md](guia/INSTRUCCIONES_BASE_ESTUDIANTES.md) — Instructivo de configuración base del proyecto.
- [INSTRUCCIONES_ENTREGA_01_ESTUDIANTES.md](guia/INSTRUCCIONES_ENTREGA_01_ESTUDIANTES.md) — Instructivo para desarrollar la Entrega 01.
- [entregas/README.md](entregas/README.md) — Metodología incremental de las 4 entregas parciales.

---

## 3. Restricciones Éticas, Académicas y Legales

- Todo análisis, prueba, simulación o auditoría debe ejecutarse **exclusivamente en entornos controlados, académicos, propios o expresamente autorizados**.
- **Prohibido** realizar escaneos, pruebas de intrusión, accesos o intervenciones sobre sistemas reales sin autorización expresa.
- El informe final debe seguir el **Formato de la UEA** para el Componente de Aplicación y Experimentación:
  - **Introducción:** fundamentación teórica, antecedentes y justificación con citas de **no más de 5 años** de publicación.
  - **Desarrollo:** escenarios, ubicación/características y procedimientos ejecutados.
  - **Resultados:** hallazgos y productos obtenidos según las actividades de la guía.
  - **Conclusiones:** hallazgos relevantes, redactados de forma precisa, concisa y clara en relación con el objetivo.
  - **Bibliografía:** **Norma APA 7ma. Edición** (preferiblemente fuentes ≤ 5 años).
  - **Anexos:** fotografías, capturas de pantalla, diagramas, matrices, scripts y enlace al video con permisos habilitados.

---

## 4. Hoja de Ruta Incremental (4 Entregas)

El proyecto se organiza en **4 entregas parciales y acumulativas** dentro de `entregas/`. Cada entrega cuenta con sus propias subcarpetas: `documento/`, `presentacion/`, `guion-video/` y `evidencias/`.

| Entrega | Carpeta | Secciones de la Guía | Enfoque Principal | Estado |
| --- | --- | --- | --- | --- |
| **Entrega 01** | [`entregas/entrega-01-fundamentos-y-riesgos/`](entregas/entrega-01-fundamentos-y-riesgos/) | Secciones 1, 2 y 3 | Caracterización organizacional (`Amazonía Solutions Cía. Ltda.`), 20 activos CID, estándares y matriz 5×5 (15 riesgos) | ✅ Listo (falta enlace video) |
| **Entrega 02** | [`entregas/entrega-02-seguridad-web/`](entregas/entrega-02-seguridad-web/) | Acumulado + Sección 4 | Seguridad para sistemas web, arquitectura, superficie de ataque y OWASP | Pendiente |
| **Entrega 03** | [`entregas/entrega-03-seguridad-bases-datos/`](entregas/entrega-03-seguridad-bases-datos/) | Acumulado + Sección 5 | Seguridad en SGBD, control de acceso, prevención de SQLi y hardening | Pendiente |
| **Entrega 04** | [`entregas/entrega-04-redes-y-propuesta-final/`](entregas/entrega-04-redes-y-propuesta-final/) | Acumulado + Secciones 6, 7, 8 y 9 | Redes LAN/Wi-Fi, análisis de tráfico/logs, propuesta integral, informe UEA y video final | Pendiente |

---

## 5. Checklist de Actividades (9 Secciones de la Guía)

### Bloque 1 — Fundamentos y Riesgos (`Entrega 01`)
- [x] **1. Caracterización del entorno organizacional y activos de información**
  - [x] 1.1 Seleccionar un entorno organizacional ficticio o realista (`Amazonía Solutions Cía. Ltda.`).
  - [x] 1.2 Describir contexto general (nombre, actividad, usuarios, áreas, servicios, sistemas, conectividad, necesidades de protección).
  - [x] 1.3 Identificar activos de información (20 activos en las 9 categorías requeridas).
  - [x] 1.4 Clasificar activos según criticidad (Confidencialidad, Integridad, Disponibilidad).
  - [x] 1.5 Elaborar diagrama general del entorno tecnológico (Mermaid y Draw.io).
- [x] **2. Análisis de fundamentos, modelos y estándares de seguridad informática**
  - [x] 2.1 Aplicar conceptos básicos (CID, autenticación, autorización, trazabilidad, no repudio, continuidad).
  - [x] 2.2 Relacionar el escenario con estándares (ISO/IEC 27001/27002:2022, NIST CSF 2.0, CIS v8.1 IG1).
  - [x] 2.3 Identificar medidas de seguridad física y lógica (10 medidas priorizadas).
  - [x] 2.4 Elaborar tabla: activo, amenaza, vulnerabilidad, impacto y control recomendado.
- [x] **3. Gestión del riesgo, amenazas y vulnerabilidades**
  - [x] 3.1 Identificar amenazas internas y externas.
  - [x] 3.2 Caracterizar perfiles de posibles atacantes.
  - [x] 3.3 Elaborar matriz básica de riesgos 5×5 (15 riesgos y mapa de calor).
  - [x] 3.4 Priorizar riesgos y justificar controles (0–30 d, 1–3 m, 3–6 m).

### Bloque 2 — Seguridad Web (`Entrega 02`)
- [ ] **4. Seguridad para sistemas web**
  - [ ] 4.1 Definir escenario de aplicación web de la organización.
  - [ ] 4.2 Describir arquitectura web propuesta (cliente, servidor web/app, BD, autenticación, sesiones, API, HTTPS, roles).
  - [ ] 4.3 Identificar superficie de ataque.
  - [ ] 4.4 Analizar vulnerabilidades críticas con referencia a OWASP.
  - [ ] 4.5 Usar entorno de práctica controlado (OWASP Juice Shop, DVWA, WebGoat o equivalente), si está disponible.
  - [ ] 4.6 Aplicar revisión básica de seguridad (OWASP ZAP, Burp Suite Community, DevTools o checklist manual) con capturas.
  - [ ] 4.7 Proponer controles de desarrollo seguro.

### Bloque 3 — Seguridad en Bases de Datos (`Entrega 03`)
- [ ] **5. Seguridad en bases de datos**
  - [ ] 5.1 Definir base de datos relacionada con el escenario.
  - [ ] 5.2 Identificar activos, amenazas y riesgos asociados a la BD.
  - [ ] 5.3 Diseñar esquema básico de control de acceso y mínimo privilegio.
  - [ ] 5.4 Implementar o describir controles básicos (usuarios, privilegios, revocación, contraseñas, backups, restauración, auditoría).
  - [ ] 5.5 Analizar riesgo de inyección SQL (enfoque preventivo y mitigación).
  - [ ] 5.6 Proponer controles avanzados (cifrado, integridad, auditoría, monitoreo, respaldo, recuperación, hardening, separación dev/prod).

### Bloque 4 — Redes LAN/Wi-Fi, Monitoreo y Propuesta Final (`Entrega 04`)
- [ ] **6. Seguridad en redes LAN e inalámbricas**
  - [ ] 6.1 Diseñar o simular red LAN básica (Packet Tracer, GNS3, EVE-NG, Draw.io o equivalente).
  - [ ] 6.2 Incluir router, switch, equipos finales, servidor, AP inalámbrico, segmentos/VLAN, firewall y salida a internet simulada.
  - [ ] 6.3 Identificar amenazas y problemáticas en redes LAN.
  - [ ] 6.4 Proponer o aplicar controles en red LAN (VLAN, ACL, contraseñas, servicios, port security, monitoreo, logs, hardening).
  - [ ] 6.5 Diseñar o analizar red inalámbrica segura (SSID, autenticación, WPA2/WPA3, red invitados, ubicación AP, cobertura, firmware).
  - [ ] 6.6 Comparar configuraciones inalámbricas inseguras vs. seguras.
- [ ] **7. Análisis de tráfico, monitoreo y evidencias técnicas**
  - [ ] 7.1 Utilizar Wireshark, simulador o logs en entorno propio/autorizado.
  - [ ] 7.2 Capturar o analizar tráfico básico (ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP, autenticación).
  - [ ] 7.3 Interpretar resultados (origen, destino, protocolo, tipo, puerto, riesgo, recomendación).
  - [ ] 7.4 Complementar con monitoreo/logs (Wazuh, SO, servidor web, BD), cuando sea posible.
  - [ ] 7.5 Presentar capturas claras y explicación técnica.
- [ ] **8. Propuesta integral de seguridad informática**
  - [ ] 8.1 Integrar resultados de todas las actividades.
  - [ ] 8.2 Incluir escenario, activos, matriz de riesgos, controles (físicos, lógicos, web, BD, LAN, Wi-Fi), políticas, monitoreo, respaldo/recuperación y plan de respuesta ante incidentes.
  - [ ] 8.3 Elaborar diagrama final de la solución con los controles incorporados.
  - [ ] 8.4 Justificar contribución a confidencialidad, integridad, disponibilidad, trazabilidad y continuidad.
- [ ] **9. Presentación final del proyecto**
  - [ ] 9.1 Redactar informe final en formato UEA.
  - [ ] 9.2 Preparar video o exposición virtual de 10 a 15 minutos.
  - [ ] 9.3 Incluir anexos (diagramas, capturas, matrices, tablas, evidencias y enlace al video con permisos habilitados).

---

## 6. Herramientas Recomendadas

| Categoría | Herramientas |
| --- | --- |
| **Diagramación y presentación** | Draw.io, Lucidchart, Visio, PowerPoint, Canva |
| **Simulación de redes** | Cisco Packet Tracer, GNS3, EVE-NG |
| **Laboratorios y auditoría web** | OWASP Juice Shop, DVWA, WebGoat, OWASP ZAP, Burp Suite Community, DevTools |
| **Bases de datos** | MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin |
| **Análisis de tráfico y monitoreo** | Wireshark, Wazuh, logs de SO / servidor web / SGBD |
| **Entorno de auditoría (laboratorio)** | Kali Linux *(únicamente en entornos controlados y autorizados)* |

---

## 7. Estructura del Repositorio

```text
seguridad-informatica/
├── .agents/                                        # Reglas y workflow de Graphify para Antigravity
├── .gitattributes                                  # Merge driver para graph.json
├── .gitignore                                      # Exclusiones de caché local y archivos temporales
├── README.md                                       # Este archivo
├── guia/
│   ├── Guia_Practicas_01_Seguridad_Informatica.pdf # Guía oficial UEA
│   ├── INSTRUCCIONES_BASE_ESTUDIANTES.md           # Guía de configuración base
│   └── INSTRUCCIONES_ENTREGA_01_ESTUDIANTES.md     # Guía para la Entrega 01
├── entregas/
│   ├── README.md
│   ├── entrega-01-fundamentos-y-riesgos/
│   ├── entrega-02-seguridad-web/
│   ├── entrega-03-seguridad-bases-datos/
│   └── entrega-04-redes-y-propuesta-final/
└── graphify-out/                                   # Memoria persistente del proyecto (Graphify)
```

---

## 8. Próximos Pasos

1. Grabar el video de **5 a 7 minutos** de la **Entrega 01** usando [`DIAPOSITIVAS_AVANCE_01.pdf`](entregas/entrega-01-fundamentos-y-riesgos/presentacion/DIAPOSITIVAS_AVANCE_01.pdf) y [`GUION_EXPOSICION_AVANCE_01.md`](entregas/entrega-01-fundamentos-y-riesgos/guion-video/GUION_EXPOSICION_AVANCE_01.md), subirlo a Teams/OneDrive con permiso para el docente y pegar el enlace en [`entregas/entrega-01-fundamentos-y-riesgos/README.md`](entregas/entrega-01-fundamentos-y-riesgos/README.md).
2. Hacer `commit`/`push` a GitHub, verificar que el repositorio público abra en incógnito y pegar en el EVA únicamente el enlace directo a `entregas/entrega-01-fundamentos-y-riesgos/`.
3. Continuar luego con la **Entrega 02 (`Sección 4 — Seguridad Web`)**.
=======
# seguridad-informatica
Proyecto académico de Seguridad Informática: fundamentos, activos y análisis de riesgos.
Video de presentación

En el siguiente enlace se encuentra el video explicativo de la Entrega 01 del proyecto de Seguridad Informática.
https://youtu.be/j6ubKTQi1mg?si=UZCAjOu7uHixN3BK 
>>>>>>> 71674abb72257300615e2ff9c1b0f8929d076002
