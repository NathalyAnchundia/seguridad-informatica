# Entrega 01 — Fundamentos, Entorno Organizacional y Gestión de Riesgos

> **Caso de estudio:** **Amazonía Solutions Cía. Ltda.** *(empresa ficticia — modelo académico, no representa una organización ni red real).*
> **Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`) · **Cierre:** Domingo 20 de diciembre de 2026, 23:59 (Ecuador continental) · **Valor:** 10 puntos (PII–APE).
> **Alcance:** Secciones **1, 2 y 3** de la Guía de Prácticas #01 *(entrega documental y de diseño; no se ejecutan pruebas sobre sistemas reales)*.

---

## Enlace al Video (5 a 7 minutos)

- **Video de exposición (Teams / OneDrive con permiso de visualización para el docente):** `[PEGAR ENLACE DE TEAMS/ONEDRIVE AQUÍ]`
- **Duración planificada según guion:** `6:00 minutos` *(rango exigido: 5:00 a 7:00)*.
- *(Antes de enviar en el EVA, reemplaza el marcador por el enlace real y verifica que abra con permiso para el docente).*

---

## Índice de Materiales

| Carpeta | Archivo | Descripción |
| :--- | :--- | :--- |
| **`documento/`** | [INFORME_AVANCE_01.pdf](documento/INFORME_AVANCE_01.pdf) | **Informe formal en PDF** (formato UEA: introducción con citas APA 7, objetivos, desarrollo, resultados Secciones 1–3, conclusiones parciales, bibliografía y anexos) |
| **`documento/`** | [INFORME_AVANCE_01.md](documento/INFORME_AVANCE_01.md) | Fuente editable en Markdown del informe |
| **`presentacion/`** | [DIAPOSITIVAS_AVANCE_01.pdf](presentacion/DIAPOSITIVAS_AVANCE_01.pdf) | **10 diapositivas en PDF** (16:9) que sintetizan el avance |
| **`presentacion/`** | [DIAPOSITIVAS_AVANCE_01.md](presentacion/DIAPOSITIVAS_AVANCE_01.md) | Fuente editable en formato Marp |
| **`guion-video/`** | [GUION_EXPOSICION_AVANCE_01.md](guion-video/GUION_EXPOSICION_AVANCE_01.md) | **Guion cronometrado (6:00 min)** lámina por lámina; explica el caso, el riesgo prioritario `R-01` y su tratamiento |
| **`evidencias/`** | [01_contexto_organizacional.md](evidencias/01_contexto_organizacional.md) | Secciones 1.1 y 1.2: contexto, 2 edificios, 100 usuarios, 12 VLAN y línea base |
| **`evidencias/`** | [02_inventario_y_clasificacion_activos_cid.md](evidencias/02_inventario_y_clasificacion_activos_cid.md) | Secciones 1.3 y 1.4: 20 activos (`ACT-01`–`ACT-20`) en las 9 categorías, clasificados por C, I y D |
| **`evidencias/`** | [03_diagrama_general_entorno_inicial.md](evidencias/03_diagrama_general_entorno_inicial.md) | Sección 1.5: diagrama general en Mermaid + controles existentes vs. brechas |
| **`evidencias/`** | [diagrama_entorno_amazonia_solutions.drawio](evidencias/diagrama_entorno_amazonia_solutions.drawio) | Sección 1.5: diagrama editable en Draw.io (*modelo académico*) |
| **`evidencias/`** | [04_tablas_controles_y_matriz_riesgos.md](evidencias/04_tablas_controles_y_matriz_riesgos.md) | Secciones 2 y 3: 8 fundamentos, ISO 27001/27002:2022, NIST CSF 2.0, CIS v8.1 IG1, 10 medidas, tabla relacional, matriz 5×5 (15 riesgos), mapa de calor y hoja de ruta |
| **`evidencias/`** | [05_registro_procedencia_datos.md](evidencias/05_registro_procedencia_datos.md) | Registro transparente de datos públicos, heredados del caso base PDF y generados |

---

## Convención de Etiquetado de Datos

| Etiqueta | Significado |
| :-: | :--- |
| 🟢 | **Público verificado:** normas, marcos de referencia y legislación citable |
| 🟣 | **Caso base ficticio (PDF):** información tomada del anteproyecto *Escalabilidad de Redes* (`Amazonía Solutions Cía. Ltda.`) |
| 🟣+ | **Generado (complemento):** datos ficticios plausibles creados para completar requisitos faltantes de la guía |
| ⚪ | **Juicio del analista:** valoraciones CID, probabilidades, impactos, niveles de riesgo y prioridades |

---

## Tabla de Cumplimiento de la Rúbrica (10 puntos)

| Criterio | Pts | Dónde se cumple en esta carpeta | Estado |
| :--- | :-: | :--- | :-: |
| Organización, activos y diagrama inicial | **2** | `evidencias/01_...md`, `02_...md` (20 activos, 9 categorías, CID), `03_...md` y `.drawio` | ✅ Listo |
| Fundamentos, estándares y controles | **1** | `documento/INFORME_AVANCE_01.pdf` (§4.2) y `evidencias/04_...md` (§1–1.3) | ✅ Listo |
| Matriz y priorización de riesgos | **3** | `evidencias/04_...md` (§2–5: 15 riesgos 5×5, mapa de calor y hoja de ruta justificada) | ✅ Listo |
| Informe y evidencias | **1** | `documento/INFORME_AVANCE_01.pdf` + 6 evidencias legibles en `evidencias/` | ✅ Listo |
| Diapositivas y guion | **1** | `presentacion/DIAPOSITIVAS_AVANCE_01.pdf` (10 láminas) y `guion-video/GUION_EXPOSICION_AVANCE_01.md` (6:00 min) | ✅ Listo |
| Video grabado (5 a 7 min) | **1** | Enlace pendiente arriba tras grabar la exposición y compartir en Teams/OneDrive | ⏳ Por grabar |
| Repositorio y organización | **1** | Este `README.md`, estructura completa y sin datos sensibles *(verificar visibilidad pública en incógnito)* | ✅ Listo (local) |

---

## Checklist Final Antes de Enviar en el EVA

- [x] Ninguna carpeta contiene solo `.gitkeep`; todas tienen entregables reales.
- [x] No existen contraseñas, tokens, claves de API, correos personales, firmas ni diagramas internos de organizaciones reales.
- [x] Cifras coherentes entre informe, diapositivas, guion y evidencias (**100 usuarios, 2 edificios, 12 VLAN, 20 activos [12 críticos, 6 altos, 2 medios], 15 riesgos [3 críticos, 6 altos, 5 moderados, 1 bajo]**).
- [ ] Grabar el video de **5 a 7 minutos**, subirlo a Teams/OneDrive con permiso para el docente y reemplazar `[PEGAR ENLACE DE TEAMS/ONEDRIVE AQUÍ]`.
- [ ] Hacer `git commit` y `git push` a la rama `main`.
- [ ] Verificar en ventana de incógnito que el repositorio GitHub sea **público** y abra sin iniciar sesión.
- [ ] Pegar **únicamente el enlace de esta carpeta** en el campo *Texto en línea* del EVA y confirmar la entrega. *(En equipo: cada integrante pega el mismo enlace e identifica al equipo solo en el EVA).*
