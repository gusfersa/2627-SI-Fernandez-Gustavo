# Graph Report - 2627-SI-Fernandez-Gustavo  (2026-12-01)

## Corpus Check
- Corpus is ~4,594 words - fits in a single context window. You may not need a graph.

## Summary
- 52 nodes · 81 edges · 7 communities
- Extraction: 91% EXTRACTED · 9% INFERRED · 0% AMBIGUOUS · INFERRED: 7 edges (avg confidence: 0.81)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Seguridad Web y Bases de Datos
- Redes LAN/Wi-Fi y Monitoreo
- Entorno Organizacional y Riesgos
- Guía UEA y Memoria Graphify
- Metodología y Entregables UEA
- Estándares ISO/NIST y Propuesta Integral
- Laboratorios y Auditoría Web OWASP

## God Nodes (most connected - your core abstractions)
1. `Guía de Prácticas #01: Seguridad Informática (UEA-L-UFPTI-015)` - 13 edges
2. `Metodología de 4 Entregas Parciales e Incrementales` - 10 edges
3. `Entrega 04: Redes LAN/Wi-Fi, Análisis de Tráfico, Propuesta Integral y Cierre Final` - 10 edges
4. `Entrega 01: Fundamentos, Entorno Organizacional y Gestión de Riesgos` - 9 edges
5. `Hoja de Ruta General — Seguridad Informática Guía #01` - 8 edges
6. `Sección 4: Seguridad para Sistemas Web` - 7 edges
7. `Entrega 02: Seguridad para Sistemas Web` - 7 edges
8. `Entrega 03: Seguridad en Bases de Datos` - 7 edges
9. `Sección 1: Caracterización del Entorno Organizacional y Activos` - 5 edges
10. `Sección 2: Fundamentos, Modelos y Estándares de Seguridad` - 5 edges

## Surprising Connections (you probably didn't know these)
- `Metodología de 4 Entregas Parciales e Incrementales` --implements--> `Guía de Prácticas #01: Seguridad Informática (UEA-L-UFPTI-015)`  [EXTRACTED]
  entregas/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Hoja de Ruta General — Seguridad Informática Guía #01` --references--> `Universidad Estatal Amazónica (UEA)`  [EXTRACTED]
  README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Draw.io (diagrams.net)` --implements--> `Sección 1: Caracterización del Entorno Organizacional y Activos`  [EXTRACTED]
  README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Selección de Organización Caso de Estudio` --rationale_for--> `Sección 1: Caracterización del Entorno Organizacional y Activos`  [EXTRACTED]
  README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 01: Fundamentos, Entorno Organizacional y Gestión de Riesgos` --implements--> `Sección 2: Fundamentos, Modelos y Estándares de Seguridad`  [EXTRACTED]
  entregas/entrega-01-fundamentos-y-riesgos/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf

## Hyperedges (group relationships)
- **Flujo Acumulativo de las 4 Entregas Parciales** — entregas_entrega_01_fundamentos_y_riesgos_readme_entrega_01, entregas_entrega_02_seguridad_web_readme_entrega_02, entregas_entrega_03_seguridad_bases_datos_readme_entrega_03, entregas_entrega_04_redes_y_propuesta_final_readme_entrega_04 [EXTRACTED 1.00]
- **Capas Técnicas de Defensa en Profundidad para la Propuesta Integral** — guia_guia_practicas_01_seguridad_informatica_seccion_3_gestion_riesgos, guia_guia_practicas_01_seguridad_informatica_seccion_4_seguridad_web, guia_guia_practicas_01_seguridad_informatica_seccion_5_seguridad_bd, guia_guia_practicas_01_seguridad_informatica_seccion_6_redes_lan_wifi, guia_guia_practicas_01_seguridad_informatica_seccion_7_analisis_trafico, guia_guia_practicas_01_seguridad_informatica_seccion_8_propuesta_integral [EXTRACTED 1.00]
- **Cuatro Componentes Estandarizados por Entrega Parcial** — entregas_readme_insumo_documento, entregas_readme_insumo_presentacion, entregas_readme_insumo_guion_video, entregas_readme_insumo_evidencias [EXTRACTED 1.00]

## Communities (7 total, 0 thin omitted)

### Community 0 - "Seguridad Web y Bases de Datos"
Cohesion: 0.24
Nodes (10): Arquitectura Web Propuesta y Superficie de Ataque, Controles de Desarrollo Seguro Web (OWASP), Entrega 02: Seguridad para Sistemas Web, Entrega 03: Seguridad en Bases de Datos, Hardening, Cifrado, Auditoría y Respaldos en SGBD, Principio de Mínimo Privilegio y Control de Acceso Basado en Roles (RBAC), Buenas Prácticas y Vulnerabilidades Críticas OWASP, Prevención de Inyección SQL (SQLi) (+2 more)

### Community 1 - "Redes LAN/Wi-Fi y Monitoreo"
Cohesion: 0.22
Nodes (10): Entrega 04: Redes LAN/Wi-Fi, Análisis de Tráfico, Propuesta Integral y Cierre Final, Informe Final Oficial UEA y Video de Sustentación (10-15 min), Plan Básico de Respuesta ante Incidentes y Respaldo, Sección 6: Seguridad en Redes LAN e Inalámbricas, Sección 7: Análisis de Tráfico, Monitoreo y Evidencias Técnicas, Segmentación VLAN, ACLs y Seguridad Inalámbrica WPA2/WPA3, Cisco Packet Tracer, GNS3 y EVE-NG (+2 more)

### Community 2 - "Entorno Organizacional y Riesgos"
Cohesion: 0.29
Nodes (8): Diagrama General Inicial del Entorno Tecnológico (1.5), Entrega 01: Fundamentos, Entorno Organizacional y Gestión de Riesgos, Matriz Básica de Riesgos y Priorización, Diagrama Final de Arquitectura Segura (8.3), Sección 1: Caracterización del Entorno Organizacional y Activos, Sección 3: Gestión del Riesgo, Amenazas y Vulnerabilidades, Draw.io (diagrams.net), Selección de Organización Caso de Estudio

### Community 3 - "Guía UEA y Memoria Graphify"
Cohesion: 0.33
Nodes (7): Graphify CLI and MCP Query Tools, Graphify Knowledge Graph Rule, Graphify Workflow Pipeline, Guía de Prácticas #01: Seguridad Informática (UEA-L-UFPTI-015), Restricción Ética y Legal de Entornos Controlados, Universidad Estatal Amazónica (UEA), Hoja de Ruta General — Seguridad Informática Guía #01

### Community 4 - "Metodología y Entregables UEA"
Cohesion: 0.29
Nodes (7): Componente Estandarizado: Documento de Avance (documento/), Componente Estandarizado: Evidencias Técnicas (evidencias/), Componente Estandarizado: Guion de Video (guion-video/), Componente Estandarizado: Diapositivas de Apoyo (presentacion/), Metodología de 4 Entregas Parciales e Incrementales, Formato Oficial de Informe UEA y Norma APA 7ma Edición, Sección 9: Presentación Final del Proyecto (Semana 16)

### Community 5 - "Estándares ISO/NIST y Propuesta Integral"
Cohesion: 0.50
Nodes (5): Estándares ISO/IEC 27001 e ISO/IEC 27002, Marco de Ciberseguridad NIST, Sección 2: Fundamentos, Modelos y Estándares de Seguridad, Sección 8: Propuesta Integral de Seguridad Informática, Tríada CID y Principios de Seguridad (Autenticación, Trazabilidad, Continuidad)

### Community 6 - "Laboratorios y Auditoría Web OWASP"
Cohesion: 0.60
Nodes (5): Sección 4: Seguridad para Sistemas Web, Burp Suite Community, DVWA (Damn Vulnerable Web Application), OWASP Juice Shop, OWASP ZAP

## Knowledge Gaps
- **12 isolated node(s):** `Graphify Workflow Pipeline`, `Motores SGBD (MySQL, PostgreSQL, MariaDB, SQLite)`, `Wireshark`, `Wazuh SIEM`, `Draw.io (diagrams.net)` (+7 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 16 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Guía de Prácticas #01: Seguridad Informática (UEA-L-UFPTI-015)` connect `Guía UEA y Memoria Graphify` to `Seguridad Web y Bases de Datos`, `Redes LAN/Wi-Fi y Monitoreo`, `Entorno Organizacional y Riesgos`, `Metodología y Entregables UEA`, `Estándares ISO/NIST y Propuesta Integral`, `Laboratorios y Auditoría Web OWASP`?**
  _High betweenness centrality (0.424) - this node is a cross-community bridge._
- **Why does `Entrega 04: Redes LAN/Wi-Fi, Análisis de Tráfico, Propuesta Integral y Cierre Final` connect `Redes LAN/Wi-Fi y Monitoreo` to `Seguridad Web y Bases de Datos`, `Entorno Organizacional y Riesgos`, `Guía UEA y Memoria Graphify`, `Metodología y Entregables UEA`, `Estándares ISO/NIST y Propuesta Integral`?**
  _High betweenness centrality (0.198) - this node is a cross-community bridge._
- **Why does `Metodología de 4 Entregas Parciales e Incrementales` connect `Metodología y Entregables UEA` to `Seguridad Web y Bases de Datos`, `Redes LAN/Wi-Fi y Monitoreo`, `Entorno Organizacional y Riesgos`, `Guía UEA y Memoria Graphify`?**
  _High betweenness centrality (0.193) - this node is a cross-community bridge._
- **What connects `Graphify Workflow Pipeline`, `Motores SGBD (MySQL, PostgreSQL, MariaDB, SQLite)`, `Wireshark` to the rest of the system?**
  _12 weakly-connected nodes found - possible documentation gaps or missing edges._