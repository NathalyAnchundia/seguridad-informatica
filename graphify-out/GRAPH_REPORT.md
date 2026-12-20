# Graph Report - seguridad-informatica  (2026-12-19)

## Corpus Check
- Corpus is ~20,891 words - fits in a single context window. You may not need a graph.

## Summary
- 38 nodes · 74 edges · 7 communities
- Extraction: 96% EXTRACTED · 4% INFERRED · 0% AMBIGUOUS · INFERRED: 3 edges (avg confidence: 0.5)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Caso Amazonía Solutions y Evidencias
- Riesgos Críticos y Matriz 5x5
- Estructura Incremental y Graphify
- Gobernanza y Contexto (3)
- Propuesta Integral y Cierre Final
- Guía UEA y Laboratorios Técnicos
- Propuesta Integral y Cierre Final (6)

## God Nodes (most connected - your core abstractions)
1. `Entrega 01: Fundamentos y Riesgos` - 16 edges
2. `Guía de Prácticas #01 (PDF oficial UEA)` - 12 edges
3. `Metodología Incremental (entregas/README.md)` - 6 edges
4. `Entrega 04: Redes LAN/Wi-Fi y Propuesta Final` - 6 edges
5. `Herramientas de Laboratorio Controlado` - 6 edges
6. `04_tablas_controles_y_matriz_riesgos.md (15 riesgos 5x5)` - 6 edges
7. `README.md Principal` - 5 edges
8. `Guía Entrega 01 Estudiantes (EVA)` - 5 edges
9. `Sección 2: Fundamentos, Modelos y Estándares` - 5 edges
10. `Amazonía Solutions Cía. Ltda. (100 usuarios, 2 edificios, 12 VLAN)` - 5 edges

## Surprising Connections (you probably didn't know these)
- `Proyecto Seguridad Informática (UEA-L-UFPTI-015)` --governed_by--> `Guía de Prácticas #01 (PDF oficial UEA)`  [EXTRACTED]
  README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `README.md Principal` --enforces--> `Restricciones Éticas, Legales y Formato UEA (APA 7)`  [EXTRACTED]
  README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `README.md Principal` --lists--> `Herramientas de Laboratorio Controlado`  [EXTRACTED]
  README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 02: Seguridad Web` --covers--> `Sección 4: Seguridad para Sistemas Web`  [EXTRACTED]
  entregas/entrega-02-seguridad-web/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 03: Seguridad en Bases de Datos` --covers--> `Sección 5: Seguridad en Bases de Datos`  [EXTRACTED]
  entregas/entrega-03-seguridad-bases-datos/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf

## Communities (7 total, 0 thin omitted)

### Community 0 - "Caso Amazonía Solutions y Evidencias"
Cohesion: 0.36
Nodes (9): Amazonía Solutions Cía. Ltda. (100 usuarios, 2 edificios, 12 VLAN), INFORME_AVANCE_01.md / .pdf (UEA), Entrega 01: Fundamentos y Riesgos, 02_inventario_y_clasificacion_activos_cid.md (20 activos CID), 03_diagrama_general_entorno_inicial.md + .drawio, Sección 1: Entorno Organizacional y Activos CID, Sección 2: Fundamentos, Modelos y Estándares, Sección 3: Gestión del Riesgo y Amenazas (+1 more)

### Community 1 - "Riesgos Críticos y Matriz 5x5"
Cohesion: 0.29
Nodes (7): GUION_EXPOSICION_AVANCE_01.md (6:00 min), DIAPOSITIVAS_AVANCE_01.md / .pdf (10 láminas), 04_tablas_controles_y_matriz_riesgos.md (15 riesgos 5x5), R-01: Ransomware (NR=20 Crítico -> Respaldo 3-2-1 + EDR), R-02: Robo de credenciales (NR=20 Crítico -> MFA + PAM), R-03: Ataque web sin DMZ (NR=16 Crítico -> DMZ FW1/FW2), Estándares ISO/IEC 27001, 27002 y NIST CSF

### Community 2 - "Estructura Incremental y Graphify"
Cohesion: 0.40
Nodes (5): Memoria Persistente Graphify (graphify-out/), Guía Base Estudiantes (Graphify + Estructura), Guía Entrega 01 Estudiantes (EVA), README.md Principal, Convención de Etiquetado de Datos (Público/Generado)

### Community 3 - "Gobernanza y Contexto (3)"
Cohesion: 0.67
Nodes (4): Metodología Incremental (entregas/README.md), Entrega 02: Seguridad Web, Entrega 03: Seguridad en Bases de Datos, Proyecto Seguridad Informática (UEA-L-UFPTI-015)

### Community 4 - "Propuesta Integral y Cierre Final"
Cohesion: 0.83
Nodes (4): Guía de Prácticas #01 (PDF oficial UEA), Sección 8: Propuesta Integral de Seguridad, Sección 9: Presentación Final (Informe UEA y Video), Restricciones Éticas, Legales y Formato UEA (APA 7)

### Community 5 - "Guía UEA y Laboratorios Técnicos"
Cohesion: 0.50
Nodes (4): Sección 4: Seguridad para Sistemas Web, Sección 5: Seguridad en Bases de Datos, Referencias OWASP y Controles de Desarrollo Seguro, Herramientas de Laboratorio Controlado

### Community 6 - "Propuesta Integral y Cierre Final (6)"
Cohesion: 0.67
Nodes (3): Entrega 04: Redes LAN/Wi-Fi y Propuesta Final, Sección 6: Seguridad en Redes LAN e Inalámbricas, Sección 7: Análisis de Tráfico y Monitoreo

## Knowledge Gaps
- **4 isolated node(s):** `Referencias OWASP y Controles de Desarrollo Seguro`, `Memoria Persistente Graphify (graphify-out/)`, `R-02: Robo de credenciales (NR=20 Crítico -> MFA + PAM)`, `R-03: Ataque web sin DMZ (NR=16 Crítico -> DMZ FW1/FW2)`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 4 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Entrega 01: Fundamentos y Riesgos` connect `Caso Amazonía Solutions y Evidencias` to `Riesgos Críticos y Matriz 5x5`, `Estructura Incremental y Graphify`, `Gobernanza y Contexto (3)`?**
  _High betweenness centrality (0.535) - this node is a cross-community bridge._
- **What connects `Referencias OWASP y Controles de Desarrollo Seguro`, `Memoria Persistente Graphify (graphify-out/)`, `R-02: Robo de credenciales (NR=20 Crítico -> MFA + PAM)` to the rest of the system?**
  _4 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Why does `Guía de Prácticas #01 (PDF oficial UEA)` connect `Propuesta Integral y Cierre Final` to `Caso Amazonía Solutions y Evidencias`, `Gobernanza y Contexto (3)`, `Guía UEA y Laboratorios Técnicos`, `Propuesta Integral y Cierre Final (6)`?**
  _High betweenness centrality (0.227) - this node is a cross-community bridge._
- **Why does `04_tablas_controles_y_matriz_riesgos.md (15 riesgos 5x5)` connect `Riesgos Críticos y Matriz 5x5` to `Caso Amazonía Solutions y Evidencias`?**
  _High betweenness centrality (0.142) - this node is a cross-community bridge._