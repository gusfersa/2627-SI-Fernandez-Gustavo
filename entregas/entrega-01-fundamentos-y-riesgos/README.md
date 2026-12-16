# Entrega 01 — Fundamentos, Entorno Organizacional y Gestión de Riesgos

> **Estado:** ✅ Alineada con la consigna del EVA · **Cierre:** domingo **20 de diciembre de 2026, 23:59** (Ecuador continental) · **Valor:** 10 puntos (PII–APE).
> **Caso de estudio:** **GAD Municipal del Cantón Mera** (Pastaza, Ecuador). Datos públicos verificados (LOTAIP octubre 2026) y datos internos **generados** (ficticios verosímiles), siempre etiquetados.
> **Cubre:** Secciones **1, 2 y 3** de la Guía de Prácticas #01. **No incluye pruebas sobre sistemas**, como pide la consigna.

---

## 🎥 Video del avance (5 a 7 minutos)

| Dato | Detalle |
| :--- | :--- |
| **Enlace al video** | 👉 **[PEGAR AQUÍ EL ENLACE DE TEAMS / ONEDRIVE]** *(con permiso de visualización para el docente)* |
| **Duración** | 5 min 56 s |
| **Qué explica** | El caso (láminas 2–6), un riesgo prioritario (`R-01` ransomware, `NR = 20`, lámina 8) y su tratamiento (lámina 9) |
| **Copia local** | [`guion-video/VIDEO_AVANCE_01.mp4`](./guion-video/VIDEO_AVANCE_01.mp4) *(no es obligatorio subir el MP4 a GitHub)* |

> ⚠️ **Antes de enviar:** abre el enlace en una ventana de incógnito y confirma que se reproduce sin iniciar sesión con tu cuenta. Comparte el permiso con el correo del docente.

---

## 1. Índice de materiales

| Carpeta | Archivo | Descripción |
| :--- | :--- | :--- |
| 📄 `documento/` | [`INFORME_AVANCE_01_UEA.pdf`](./documento/INFORME_AVANCE_01_UEA.pdf) · [`.md`](./documento/INFORME_AVANCE_01_UEA.md) | Informe con introducción, objetivos, desarrollo, resultados, conclusiones parciales, referencias (APA 7) y anexos. |
| 📊 `presentacion/` | [`DIAPOSITIVAS_AVANCE_01.pdf`](./presentacion/DIAPOSITIVAS_AVANCE_01.pdf) · [`.md`](./presentacion/DIAPOSITIVAS_AVANCE_01.md) | 10 diapositivas del avance (PDF listo para proyectar y fuente Marp editable). |
| 🎬 `guion-video/` | [`GUION_EXPOSICION_AVANCE_01.md`](./guion-video/GUION_EXPOSICION_AVANCE_01.md) | Guion cronometrado lámina por lámina, con los tiempos del video final. |
| 🔎 `evidencias/` | [`01_fuentes_primarias_web_y_lotaip_oct2026.md`](./evidencias/01_fuentes_primarias_web_y_lotaip_oct2026.md) | Levantamiento pasivo de fuentes públicas 🟢. |
| 🗂️ `evidencias/` | [`02_inventario_y_clasificacion_activos_cid.md`](./evidencias/02_inventario_y_clasificacion_activos_cid.md) | **18 activos** clasificados por Confidencialidad, Integridad y Disponibilidad. |
| 🗺️ `evidencias/` | [`03_diagrama_general_entorno_inicial.md`](./evidencias/03_diagrama_general_entorno_inicial.md) · [`.drawio`](./evidencias/diagrama_entorno_inicial_gad_mera.drawio) | Diagrama inicial (Mermaid y Draw.io editable) con leyenda de procedencia. |
| 🛡️ `evidencias/` | [`04_tablas_controles_y_matriz_riesgos.md`](./evidencias/04_tablas_controles_y_matriz_riesgos.md) | Controles ISO/NIST/CIS, **matriz de riesgos 5×5 (15 escenarios)**, mapa de calor y priorización justificada. |
| 🏷️ `evidencias/` | [`05_registro_procedencia_datos.md`](./evidencias/05_registro_procedencia_datos.md) | **Qué es público y qué es generado**, con las reglas de generación. |

Documentos de apoyo: [`PROPUESTA_ENTREGABLE_01.md`](./PROPUESTA_ENTREGABLE_01.md) (diseño inicial del entregable).

---

## 2. Cumplimiento de la rúbrica (10 puntos)

| Criterio | Pts | Dónde se cumple | Estado |
| :--- | :-: | :--- | :---: |
| **Organización, activos y diagrama inicial** | 2 | Contexto del GAD en el informe §4.1.1; 18 activos con CID en [Evidencia 02](./evidencias/02_inventario_y_clasificacion_activos_cid.md); diagrama en [Evidencia 03](./evidencias/03_diagrama_general_entorno_inicial.md) y `.drawio` | ✅ |
| **Fundamentos, estándares y controles** | 1 | 8 fundamentos aplicados (§4.2.1); ISO/IEC 27001/27002, NIST CSF 2.0 y CIS IG1 (§4.2.2); **justificación de controles** en [Evidencia 04 §1.1](./evidencias/04_tablas_controles_y_matriz_riesgos.md) | ✅ |
| **Matriz y priorización de riesgos** | 3 | Activo, amenaza, vulnerabilidad, `P`, `I`, `NR`, nivel y **estrategia de tratamiento con plazo** (informe §4.3.2 y [Evidencia 04 §3](./evidencias/04_tablas_controles_y_matriz_riesgos.md)); **criterios de priorización** en §4 | ✅ |
| **Informe y evidencias** | 1 | PDF estructurado con referencias, resultados, conclusiones parciales y anexos | ✅ |
| **Diapositivas y guion** | 1 | PDF de 10 láminas y guion cronometrado coherente con el video | ✅ |
| **Video grabado (5–7 min)** | 1 | 5:56 min; explica el caso, un riesgo prioritario y su tratamiento | ⏳ *Falta pegar el enlace* |
| **Repositorio y organización** | 1 | Estructura `documento/`, `presentacion/`, `guion-video/`, `evidencias/` y este README | ⏳ *Verificar acceso sin sesión* |

---

## 3. Convención de datos: público vs. generado

Este caso usa una institución real. Para no inventar nada como si fuera real, **cada dato lleva su procedencia**:

| Etiqueta | Significado |
| :---: | :--- |
| 🟢 | **Público verificado** (LOTAIP octubre 2026, portal institucional) |
| 🟣 | **Generado**: ficticio verosímil, creado para completar lo que no es público; **no describe la infraestructura real** |
| 🟢🟣 | **Mixto**: la existencia es pública, la configuración interna es generada |
| ⚪ | **Juicio del analista**: valoración CID, probabilidad e impacto |

Detalle completo en [`05_registro_procedencia_datos.md`](./evidencias/05_registro_procedencia_datos.md). **No se ejecutó ningún escaneo ni prueba** sobre sistemas reales, y se omitieron datos personales (nombres de autoridades y remuneraciones individuales).

---

## 4. Checklist de cumplimiento con la Guía UEA

### Sección 1: Caracterización del entorno organizacional y activos
- [x] **1.1** Selección del entorno organizacional (*GAD Municipal del Cantón Mera*).
- [x] **1.2** Contexto general (~210 trabajadores, 40 unidades, 1 técnico de TICs, 1,101 trámites/mes 100 % presenciales).
- [x] **1.3** Inventario de 18 activos en las 9 categorías de la guía.
- [x] **1.4** Clasificación CID (13 críticos [72.2 %], 5 altos [27.8 %]).
- [x] **1.5** Diagrama general inicial (Mermaid + Draw.io).

### Sección 2: Fundamentos, modelos y estándares de seguridad
- [x] **2.1** Conceptos fundamentales aplicados al caso.
- [x] **2.2** Alineación con ISO/IEC 27001/27002, NIST CSF 2.0, CIS IG1 y marco ecuatoriano (EGSI, LOPDP, LOTAIP).
- [x] **2.3** Diez medidas de seguridad física y lógica.
- [x] **2.4** Tabla `Activo → Amenaza → Vulnerabilidad → Impacto → Control` con subcategoría NIST.

### Sección 3: Gestión del riesgo, amenazas y vulnerabilidades
- [x] **3.1** Once categorías de amenazas internas y externas.
- [x] **3.2** Siete perfiles de atacantes.
- [x] **3.3** Matriz `5 × 5` (4 críticos, 9 altos, 2 moderados) con mapa de calor.
- [x] **3.4** Priorización justificada en tres horizontes (0–30 días, 1–3 meses, 3–6 meses).

---

## 5. Lista final antes de entregar en el EVA

- [ ] Pegué el **enlace del video** en la sección superior de este README.
- [ ] El repositorio **abre sin iniciar sesión** (probado en ventana de incógnito).
- [ ] El docente tiene **permiso de visualización** del video.
- [ ] No hay contraseñas, datos personales ni información reservada en ningún archivo.
- [ ] Pegué en el EVA (campo **Texto en línea**) el enlace a esta carpeta: `https://github.com/gusfersa/2627-SI-Fernandez-Gustavo/tree/main/entregas/entrega-01-fundamentos-y-riesgos`
- [ ] **Guardé y confirmé** la entrega en el EVA (sin adjuntar archivos).
