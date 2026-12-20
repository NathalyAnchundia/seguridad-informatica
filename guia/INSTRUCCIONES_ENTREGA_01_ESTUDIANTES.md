# Guía 2: Cómo Preparar y Entregar la Entrega 01 con Markdown y un Agente de IA

Esta guía continúa la [Guía 1 (configuración base)](./INSTRUCCIONES_BASE_ESTUDIANTES.md). Explica, paso a paso, cómo producir los materiales de la **Entrega 01 (Secciones 1, 2 y 3)** exigidos por el EVA, trabajando con archivos **Markdown (`.md`)** y un agente de IA (Google Antigravity, Claude Code, Cursor o similar).

> **Regla de oro:** el agente **redacta y organiza**; tú **decides, verificas y respondes por el contenido**. Lee todo lo que genere antes de entregarlo.

---

## 1. Qué pide la consigna del EVA

**Aprendizaje práctico-experimental · Entrega 01 — Fundamentos, entorno organizacional y gestión de riesgos**

| Dato | Detalle |
| :--- | :--- |
| **Cierre** | Domingo **20 de diciembre de 2026, 23:59** (Ecuador continental) |
| **Modalidad** | Individual o equipos de hasta 3 personas |
| **Valor** | 10 puntos (categoría PII–APE) |
| **Alcance** | Secciones **1, 2 y 3** de la Guía de Práctica 1. **No se piden pruebas sobre sistemas** |
| **Qué entregas en el EVA** | **Solo un enlace de GitHub** en el campo *Texto en línea*, de preferencia a la carpeta de la Entrega 01. **No adjuntes archivos** |
| **En equipo** | Cada integrante pega el mismo enlace e identifica a su equipo únicamente en el EVA |

### Rúbrica (10 puntos)

| Criterio | Pts | Qué debe verse en tu repositorio |
| :--- | :-: | :--- |
| Organización, activos y diagrama inicial | 2 | Descripción de la organización, activos clasificados por **C**onfidencialidad, **I**ntegridad y **D**isponibilidad, y un diagrama coherente |
| Fundamentos, estándares y controles | 1 | Fundamentos aplicados; relación con **ISO/IEC 27001/27002 y NIST**; controles **justificados** |
| Matriz y priorización de riesgos | 3 | Matriz con **activo, amenaza, vulnerabilidad, probabilidad, impacto, nivel y tratamiento**; **justificación** de los riesgos prioritarios |
| Informe y evidencias | 1 | Informe **PDF o DOCX** con introducción, desarrollo, resultados, conclusiones parciales, referencias y anexos; evidencias legibles |
| Diapositivas y guion | 1 | Diapositivas que sintetizan el avance y **guion cronometrado** coherente con la exposición |
| Video grabado | 1 | **5 a 7 minutos**, accesible para el docente; explica **el caso, un riesgo prioritario y su tratamiento** |
| Repositorio y organización | 1 | Repositorio **público** que abre **sin iniciar sesión**; README que permite ubicar materiales y video |

### Estructura obligatoria del repositorio

```text
entregas/entrega-01-fundamentos-y-riesgos/
├── README.md        # índice de materiales + enlace al video
├── documento/       # informe en PDF o DOCX
├── presentacion/    # diapositivas del avance
├── guion-video/     # guion cronometrado
└── evidencias/      # diagrama, inventario de activos y matriz de riesgos legibles
```

> ⚠️ **Crear el repositorio y las carpetas no basta: deben contener el trabajo.**

### Lo que NO puedes incluir

- Contraseñas, claves de API o tokens.
- Datos personales (nombres de personas, correos personales, sueldos individuales).
- Información reservada.
- **Diagramas internos de una organización real.**

---

## 2. Antes de empezar

- [ ] Completaste la **Guía 1**: repositorio creado, carpetas de las 4 entregas y Graphify instalado.
- [ ] Tienes el **PDF de la Guía de Práctica 1** en `guia/` y el **Anexo 2** del bloque.
- [ ] Abriste el proyecto en tu agente de IA como espacio de trabajo.
- [ ] Sabes si trabajas solo o en equipo (máximo 3).

**Trabaja siempre con el agente leyendo la memoria del proyecto.** Si instalaste Graphify, empieza cada sesión con:

```text
Lee graphify-out/GRAPH_REPORT.md y el README.md del proyecto antes de continuar.
```

---

## 3. Decisión clave: tu organización y cómo tratar los datos

La consigna acepta **una organización ficticia** o **un caso real anonimizado**. Elige una:

| Opción | Cuándo conviene | Riesgo |
| :--- | :--- | :--- |
| **A. Organización ficticia** *(la más segura)* | No tienes acceso a información de una organización real | Ninguno si inventas todo con coherencia |
| **B. Caso real anonimizado** | Conoces una organización y puedes ocultar su nombre y datos | Debes quitar nombre, direcciones, correos, RUC y personas |
| **C. Institución real con datos públicos** *(solo si el docente lo acepta)* | Existe información pública oficial verificable (por ejemplo, portales de transparencia) | Debes **etiquetar** qué es público y qué es generado, y **no incluir datos personales ni diagramas internos reales** |

### Método de etiquetado de datos (úsalo siempre)

Sea cual sea tu opción, **marca de dónde sale cada dato**. Así el docente sabe qué es verificable y qué inventaste:

| Etiqueta | Significado |
| :---: | :--- |
| 🟢 | **Público verificado**: observado en una fuente abierta que puedes citar |
| 🟣 | **Generado**: ficticio pero verosímil, creado para completar lo que no sabes |
| 🟢🟣 | **Mixto**: la existencia es pública; la configuración interna es generada |
| ⚪ | **Juicio del analista**: valoración CID, probabilidad, impacto |

**Reglas para generar datos ficticios:**
1. Genera **solo lo que no es público**; lo público se cita tal cual.
2. Mantén la **coherencia** con lo público (si no hay inversión en seguridad, no inventes un firewall costoso).
3. Hazlos **realistas y conservadores**, propios de una organización pequeña.
4. **Nunca** incluyas contraseñas, IP reales, nombres de personas ni configuraciones de sistemas reales.
5. Pon una columna **Origen** en toda tabla con datos mixtos y crea un **registro de procedencia** (ver Paso 2).

### Prompt 1 — Definir la organización y la convención de datos

```text
Vamos a preparar la Entrega 01 (Secciones 1, 2 y 3) de la Guía de Práctica 1.
Organización: [describe aquí tu organización ficticia o tu caso anonimizado: tipo, tamaño, servicios, número de usuarios, cantidad de personal de TI].

Antes de generar nada:
1. Propón el nombre (ficticio o anonimizado) y un resumen de 5 líneas.
2. Define la convención de etiquetas de datos: 🟢 público verificado, 🟣 generado, 🟢🟣 mixto, ⚪ juicio del analista.
3. No incluyas contraseñas, datos personales, información reservada ni diagramas internos de una organización real.
4. No ejecutes escaneos ni pruebas: la entrega es solo documental.
Espera mi aprobación antes de continuar.
```

---

## 4. Paso a paso con prompts

Para cada paso: **copia el prompt**, revisa el resultado, corrige y recién entonces pasa al siguiente. Los archivos van en las carpetas indicadas.

### Paso 1 — Sección 1: contexto, activos y clasificación CID
**Archivos:** `evidencias/01_...md` (fuentes o contexto), `evidencias/02_inventario_y_clasificacion_activos_cid.md`, `evidencias/05_registro_procedencia_datos.md`.

```text
Genera la Sección 1 de la guía:
1. Contexto general (1.2): nombre, actividad, número aproximado de usuarios, áreas, servicios tecnológicos, sistemas principales, conectividad interna y externa, necesidades de protección.
2. Inventario de activos (1.3) cubriendo estas 9 categorías: equipos, servidores, bases de datos, aplicaciones web, sistemas de autenticación, información sensible, redes LAN/Wi-Fi, dispositivos móviles y nube. Mínimo 12 activos con ID (ACT-01...).
3. Clasificación CID (1.4): cada activo con C, I y D en escala 1–3, total y criticidad (Crítico/Alto/Medio/Bajo) con una justificación de una frase.
4. En la tabla del inventario agrega la columna "Origen del dato" con 🟢, 🟣 o 🟢🟣.
5. Crea evidencias/05_registro_procedencia_datos.md con dos tablas: datos públicos (con fuente) y datos generados (con razón de plausibilidad), más las reglas de generación.
Usa tablas Markdown.
```

**Plantilla de inventario:**

| ID | Categoría | Activo | Propietario | C | I | D | Total | Criticidad | Justificación | Origen |
| :-: | :--- | :--- | :--- | :-: | :-: | :-: | :-: | :-: | :--- | :-: |
| ACT-01 | Bases de datos | Base de datos de facturación | Dir. Financiera | 3 | 3 | 3 | 9 | 🔴 Crítico | Sostiene la operación diaria | 🟣 |

**Escala sugerida:** `Suma = C + I + D` → 🔴 Crítico `8–9` · 🟠 Alto `6–7` · 🟡 Medio `4–5` · 🟢 Bajo `3`.

### Paso 2 — Diagrama general inicial (1.5)
**Archivos:** `evidencias/03_diagrama_general_entorno_inicial.md` y `evidencias/diagrama_...drawio`.

```text
Crea el diagrama general inicial (1.5) en Mermaid dentro de evidencias/03_diagrama_general_entorno_inicial.md. Debe mostrar: usuarios y áreas, red LAN, Wi-Fi, servidores, bases de datos, aplicación web, salida a Internet y los controles existentes (indica los que NO existen).
Agrega una leyenda de procedencia (🟢/🟣) y la frase "modelo académico, no representa la red real".
Después genera el mismo diagrama como archivo .drawio editable.
```

> **Importante:** si tu caso es real, el diagrama interno debe ser **generado** (🟣) y estar rotulado como modelo académico. **No dibujes la red real de una organización real.**

### Paso 3 — Sección 2: fundamentos, estándares y controles
**Archivos:** informe §4.2 y `evidencias/04_tablas_controles_y_matriz_riesgos.md` (secciones 1 y 1.1).

```text
Genera la Sección 2 de la guía:
1. Aplica los 8 conceptos (confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad) a mi organización con un ejemplo concreto de cada uno.
2. Relaciona el caso con ISO/IEC 27001 (cláusulas), ISO/IEC 27002:2022 (controles con su número), NIST CSF 2.0 (función y subcategoría) y CIS Controls v8 IG1.
3. Define 10 medidas de seguridad física y lógica adecuadas al presupuesto de la organización.
4. Construye la tabla relacional: Activo → Amenaza → Vulnerabilidad → Impacto → Control (ISO 27002 / CIS) → NIST CSF 2.0 → Origen.
5. Agrega una sección "Justificación de controles prioritarios" que explique, para cada riesgo crítico, por qué ese control y no otro (costo, esfuerzo, brecha que cierra).
Verifica que los números de control existan realmente en cada estándar.
```

> **Verifica tú mismo** los códigos de control (por ejemplo, ISO/IEC 27002:2022 control 8.13 *Respaldo de la información*; NIST CSF 2.0 `PR.DS-11`). Un código inventado resta credibilidad.

### Paso 4 — Sección 3: matriz de riesgos y priorización
**Archivo:** `evidencias/04_tablas_controles_y_matriz_riesgos.md`.

```text
Genera la Sección 3:
1. Amenazas internas y externas (malware, phishing, accesos no autorizados, pérdida de información, robo de credenciales, ingeniería social, errores humanos, malas configuraciones, ataques web/BD, interceptación Wi-Fi) aplicadas a mi organización.
2. Perfiles de atacantes (interno negligente, interno malintencionado, externo, ciberdelincuente, bot automatizado, competidor desleal, oportunista).
3. Matriz de riesgos 5×5 con estas columnas obligatorias: ID, Activo, Amenaza, Vulnerabilidad, Probabilidad (1–5), Impacto (1–5), Nivel (P×I), Clasificación, Tratamiento (Mitigar/Transferir/Aceptar/Evitar + medida), Plazo y Origen.
4. Mapa de calor 5×5 con los ID ubicados.
5. Priorización justificada: criterios usados (nivel, impacto en la operación, costo/esfuerzo) y hoja de ruta en horizontes 0–30 días, 1–3 meses y 3–6 meses.
Mínimo 12 riesgos. Nivel: Crítico 16–25, Alto 10–15, Moderado 5–9, Bajo 1–4.
```

**Plantilla de la matriz:**

| ID | Activo | Amenaza | Vulnerabilidad | P | I | NR | Nivel | Tratamiento | Plazo | Origen |
| :-: | :--- | :--- | :--- | :-: | :-: | :-: | :-: | :--- | :-: | :-: |
| R-01 | ACT-01 | Ransomware | Sin copia de respaldo fuera de sitio | 4 | 5 | 20 | 🔴 Crítico | Mitigar: respaldo 3-2-1 | 0–30 d | 🟣 |

> **Cómo se gana el puntaje más alto (3 pts):** que las **probabilidades e impactos estén justificados** (no al azar) y que **expliques por qué priorizas unos riesgos sobre otros**.

### Paso 5 — Informe en PDF o DOCX
**Archivo:** `documento/INFORME_AVANCE_01.md` → `documento/INFORME_AVANCE_01.pdf`.

```text
Redacta el informe formal en documento/INFORME_AVANCE_01.md con la estructura oficial de la UEA: datos informativos, introducción (con citas APA 7 de máximo 5 años), objetivos, desarrollo (escenario y procedimiento, incluyendo el etiquetado de datos), resultados (Secciones 1, 2 y 3 con las tablas), conclusiones parciales, bibliografía y anexos con enlaces a las evidencias.
Usa solo referencias reales que puedas verificar.
```

**Convertir el Markdown a PDF** (elige una forma):
- **VS Code:** extensión *Markdown PDF* → clic derecho → *Export (pdf)*.
- **Chrome:** abre una vista previa del Markdown y usa *Imprimir → Guardar como PDF*.
- **Pandoc:** `pandoc INFORME_AVANCE_01.md -o INFORME_AVANCE_01.pdf`.
- **Word:** pega o importa el contenido y guarda como `.docx`.

> Revisa el PDF página por página: que las tablas no se corten, que el diagrama se vea y que no queden enlaces rotos.

### Paso 6 — Diapositivas
**Archivos:** `presentacion/DIAPOSITIVAS_AVANCE_01.md` y su PDF.

```text
Crea 10 diapositivas en formato Marp (16:9) en presentacion/DIAPOSITIVAS_AVANCE_01.md: portada, contexto, hallazgos, activos CID, arquitectura, estándares, matriz de riesgos, plan de tratamiento y conclusiones. Una idea por diapositiva, con tablas cortas. Incluye en el contexto el aviso de qué datos son públicos y cuáles generados.
```

Para exportar: extensión **Marp for VS Code** → *Export Slide Deck* → **PDF**. Guarda el PDF en la misma carpeta.

### Paso 7 — Guion cronometrado
**Archivo:** `guion-video/GUION_EXPOSICION_AVANCE_01.md`.

```text
Crea un guion cronometrado para un video de 5 a 7 minutos, lámina por lámina, con: tiempo de inicio y fin, qué se ve en pantalla y el texto que debo decir. El video debe explicar el caso, UN riesgo prioritario (elige el de mayor nivel) y su tratamiento. Ritmo de 30 a 40 segundos por lámina.
```

**Regla de tiempo:** unas **130 palabras por minuto** al hablar. Un guion de 5 a 7 minutos tiene entre **650 y 900 palabras**.

### Paso 8 — Video (5 a 7 minutos)

1. **Graba** la exposición con tus diapositivas (Teams, OBS, PowerPoint o Zoom). Se recomienda mostrar tu rostro o un avatar.
2. **Verifica** que dure entre 5:00 y 7:00.
3. **Súbelo a Teams o OneDrive** y comparte con **permiso de visualización para el docente**.
4. **No hace falta** subir el MP4 a GitHub (pesa mucho).
5. Copia el enlace y pégalo en el README de la entrega.

> Si usas **voz o avatar generados con IA**, indícalo en pantalla o en la descripción (por ejemplo, «narración con voz sintética»). Nunca guardes claves de API dentro del repositorio.

### Paso 9 — README de la entrega

```text
Actualiza entregas/entrega-01-fundamentos-y-riesgos/README.md con: enlace al video (con marcador [PEGAR ENLACE] si aún no lo tengo), índice de todos los archivos con descripción, una tabla de cumplimiento de la rúbrica de 10 puntos que indique dónde se cumple cada criterio, la convención de etiquetas de datos y una lista final de verificación antes de entregar.
```

### Paso 10 — Auditoría contra la rúbrica

Antes de entregar, pídele al agente que actúe como revisor y **tú comprueba sus hallazgos**:

```text
Actúa como docente evaluador. Revisa la carpeta entregas/entrega-01-fundamentos-y-riesgos/ contra esta rúbrica y dame un puntaje estimado por criterio con evidencia (archivo y sección):
- Organización, activos y diagrama inicial (2)
- Fundamentos, estándares y controles (1)
- Matriz y priorización de riesgos (3)
- Informe y evidencias (1)
- Diapositivas y guion (1)
- Video (1)
- Repositorio y organización (1)
Además detecta: datos personales, contraseñas, información reservada, diagramas internos de una organización real, enlaces rotos, cifras que no coincidan entre archivos y códigos de control inexistentes. Lista los problemas por prioridad. No modifiques nada todavía.
```

Corrige lo que encuentres y repite hasta que no queden problemas graves.

---

## 5. Subir a GitHub y entregar en el EVA

```bash
git add README.md entregas guia
git commit -m "feat(entrega-01): completar entregable 1 alineado a la rubrica"
git push origin main
```

### Verificación final (no te saltes nada)

- [ ] Abre tu repositorio en una **ventana de incógnito**: debe verse **sin iniciar sesión**.
- [ ] Las cuatro carpetas **contienen archivos** (no solo `.gitkeep`).
- [ ] El **README de la entrega** tiene el enlace al video y funciona.
- [ ] Abriste el enlace del video en incógnito y se reproduce; el docente tiene permiso.
- [ ] Buscaste en el repositorio palabras como `password`, `clave`, `token`, `@gmail`, `RUC` y no hay datos sensibles.
- [ ] Todas las cifras coinciden entre informe, diapositivas, guion y video.

### Entrega en el EVA

1. Copia el enlace **directo a la carpeta** de la entrega, por ejemplo:
   `https://github.com/<tu-usuario>/<tu-repositorio>/tree/main/entregas/entrega-01-fundamentos-y-riesgos`
2. Pégalo en el campo **Texto en línea**.
3. **No adjuntes archivos.**
4. **Guarda y confirma** la entrega. Verifica que aparezca como *Enviado*.
5. **En equipo:** cada integrante pega el mismo enlace e identifica a su equipo únicamente en el EVA.

---

## 6. Errores frecuentes

| Error | Cómo evitarlo |
| :--- | :--- |
| Carpetas vacías con `.gitkeep` | Revisa que cada carpeta tenga contenido real |
| Repositorio privado | Cámbialo a público y pruébalo en incógnito |
| Video sin permiso para el docente | Comparte con permiso de visualización y prueba el enlace |
| Video de menos de 5 o más de 7 minutos | Ajusta el guion (130 palabras por minuto) |
| Matriz sin tratamiento o sin justificación | Usa todas las columnas obligatorias y explica la prioridad |
| Códigos ISO o NIST inventados | Verifícalos en el estándar |
| Datos reales sensibles o diagrama interno real | Anonimiza o genera datos y **etiquétalos** |
| Cifras distintas entre archivos | Revisa informe, diapositivas, guion y video al final |
| Adjuntar archivos al EVA | Solo se entrega el enlace |
| Dejar la entrega sin confirmar en el EVA | Guarda y confirma, y verifica el estado |

---

## 7. Resumen: de la rúbrica al archivo

| Criterio | Archivo principal | Paso |
| :--- | :--- | :-: |
| Organización, activos y diagrama | `evidencias/02_...md`, `evidencias/03_...md`, `.drawio` | 1 y 2 |
| Fundamentos, estándares y controles | Informe §4.2 y `evidencias/04_...md` (§1 y §1.1) | 3 |
| Matriz y priorización | `evidencias/04_...md` (§3 y §4) | 4 |
| Informe y evidencias | `documento/INFORME_AVANCE_01.pdf` | 5 |
| Diapositivas y guion | `presentacion/` y `guion-video/` | 6 y 7 |
| Video | Enlace en el README | 8 |
| Repositorio y organización | `README.md` de la entrega | 9 y 10 |

Cuando termines, **actualiza la memoria del proyecto** para que el agente recuerde lo avanzado en la Entrega 02:

```text
/graphify update
```
