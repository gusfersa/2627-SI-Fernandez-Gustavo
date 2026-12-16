# Seguridad Informática — Guía de Prácticas #01

> **Estado actual del proyecto:** ✅ **Entrega 01 ajustada a la consigna del EVA** (`Secciones 1, 2 y 3`) · ⏳ pendiente pegar el enlace del video y entregar el **20/12/2026 a las 23:59** · ⏭️ *Siguiente etapa: Entrega 02 (Seguridad Web)*.
> **Organización caso de estudio:** **GAD Municipal del Cantón Mera** (Pastaza, Ecuador). Datos 🟢 públicos (LOTAIP, corte **octubre 2026**) y datos internos 🟣 **generados** (ficticios verosímiles), siempre etiquetados.
> **Acceso rápido Entrega 01:** [README y rúbrica](entregas/entrega-01-fundamentos-y-riesgos/README.md) · [Informe UEA](entregas/entrega-01-fundamentos-y-riesgos/documento/INFORME_AVANCE_01_UEA.pdf) · [Diapositivas](entregas/entrega-01-fundamentos-y-riesgos/presentacion/DIAPOSITIVAS_AVANCE_01.pdf) · [Guion de video](entregas/entrega-01-fundamentos-y-riesgos/guion-video/GUION_EXPOSICION_AVANCE_01.md) · [Evidencias](entregas/entrega-01-fundamentos-y-riesgos/evidencias/)
> **Guías para estudiantes:** [1. Configuración base](guia/INSTRUCCIONES_BASE_ESTUDIANTES.md) · [2. Cómo preparar la Entrega 01 con Markdown](guia/INSTRUCCIONES_ENTREGA_01_ESTUDIANTES.md)

---

## 1. Información General

| Campo | Detalle |
| :--- | :--- |
| **Institución** | Universidad Estatal Amazónica (UEA) |
| **Carrera** | Ingeniería en Telecomunicaciones e Informática |
| **Asignatura** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **Unidad** | Unidad N° 4 — Seguridad en Redes LAN e Inalámbricas *(integra las semanas 1 a 15)* |
| **Componente** | Práctico - Experimental (Guía de Prácticas #01) |
| **Título de la práctica** | Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado |
| **Tipo de práctica** | Prácticas experimentales de escritorio |
| **Duración** | 32 horas (desarrollo de la semana 1 a la 15; entrega en la semana 16) |
| **Modalidad** | Individual o grupal (máximo 3 personas) |
| **Documento base** | [Guia_Practicas_01_Seguridad_Informatica.pdf](guia/Guia_Practicas_01_Seguridad_Informatica.pdf) |
| **Guía de configuración base** | [INSTRUCCIONES_BASE_ESTUDIANTES.md](guia/INSTRUCCIONES_BASE_ESTUDIANTES.md) |
| **Guía de la Entrega 01** | [INSTRUCCIONES_ENTREGA_01_ESTUDIANTES.md](guia/INSTRUCCIONES_ENTREGA_01_ESTUDIANTES.md) |

---

## 2. Objetivo y Alcance Ético

### Objetivo General
Desarrollar un esquema integral de seguridad informática aplicado a un entorno organizacional seleccionado, abarcando:
1. Fundamentos, modelos, estándares y componentes de seguridad de la información.
2. Principios de diseño seguro y evaluación de vulnerabilidades en **sistemas web**.
3. Análisis de riesgos, control de accesos y protección avanzada en **bases de datos**.
4. Diseño, segmentación y aseguramiento de **redes LAN e inalámbricas**, apoyado en simuladores, análisis de tráfico y laboratorios controlados.

### Restricción Ética y Legal Obligatoria
Todo análisis técnico, escaneo, captura de tráfico o prueba de seguridad debe ejecutarse **exclusivamente en entornos controlados, simulados, locales o con autorización expresa**. Queda estrictamente prohibido intervenir o escanear sistemas reales de terceros sin permiso.

---

## 3. Análisis de Actividades a Desarrollar (Hoja de Ruta)

La guía estructura el proyecto en **9 bloques progresivos** donde la elección de la organización en el punto 1 condiciona todas las demás fases:

### Fase 1: Caracterización del Entorno y Activos (`Sección 1`) — ✅ *Completada en Entrega 01*
- [x] **1.1 Selección de la organización:** Ficticia o realista (institución educativa, empresa comercial, entidad pública, clínica, cooperativa, oficina administrativa, campus académico o PYME tecnológica).
- [x] **1.2 Contexto general:** Nombre, actividad principal, número aproximado de usuarios, áreas/departamentos, servicios tecnológicos, sistemas principales, conectividad interna/externa y necesidades de protección.
- [x] **1.3 Inventario de activos:** Equipos, servidores, bases de datos, aplicaciones web, sistemas de autenticación, información sensible, redes LAN/Wi-Fi, dispositivos móviles y nube (si aplica).
- [x] **1.4 Clasificación de activos:** Valoración de importancia según **Confidencialidad, Integridad y Disponibilidad (CID)**.
- [x] **1.5 Diagrama general inicial:** Arquitectura tecnológica base (usuarios, áreas, LAN, Wi-Fi, servidores, BD, app web, salida a internet y controles existentes/propuestos).

### Fase 2: Fundamentos, Modelos y Estándares (`Sección 2`) — ✅ *Completada en Entrega 01*
- [x] **2.1 Conceptos aplicados al caso:** Confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad de servicios.
- [x] **2.2 Alineación con estándares:** ISO/IEC 27001, ISO/IEC 27002, Marco NIST, CIS Controls IG1, gestión de riesgos y normativa nacional (EGSI, LOPDP, LOTAIP).
- [x] **2.3 Controles físicos y lógicos:** Acceso físico, protección de equipos, respaldos, antivirus/EDR, parches, gestión de contraseñas, políticas de usuario, logs, segmentación de red y cifrado.
- [x] **2.4 Tabla relacional base:** `Activo` → `Amenaza` → `Vulnerabilidad` → `Impacto` → `Control recomendado`.

### Fase 3: Gestión del Riesgo, Amenazas y Vulnerabilidades (`Sección 3`) — ✅ *Completada en Entrega 01*
- [x] **3.1 Identificación de amenazas (internas y externas):** Malware, phishing, accesos no autorizados, pérdida de información, robo de credenciales, ingeniería social, errores humanos, malas configuraciones, ataques web/BD e interceptación Wi-Fi.
- [x] **3.2 Perfiles de atacantes:** Interno negligente, interno malintencionado, atacante externo, ciberdelincuente, bot automatizado, competidor desleal y actor oportunista.
- [x] **3.3 Matriz básica de riesgos:** Activo afectado, amenaza, vulnerabilidad, probabilidad, impacto, nivel de riesgo y medida de tratamiento.
- [x] **3.4 Priorización de riesgos:** Justificación de atención inmediata vs. controles preventivos, correctivos o de monitoreo.

### Fase 4: Seguridad para Sistemas Web (`Sección 4`)
- [ ] **4.1 Escenario de aplicación web:** Definir el sistema de la organización (portal institucional, matrículas, tienda en línea, citas, intranet, panel admin, API, etc.).
- [ ] **4.2 Arquitectura web propuesta:** Cliente, servidor web, servidor de aplicaciones, BD, autenticación, sesiones, API, HTTPS y roles.
- [ ] **4.3 Superficie de ataque:** Login, registro, panel admin, parámetros URL, carga de archivos, API, cookies, sesiones y conexión a BD.
- [ ] **4.4 Análisis de vulnerabilidades (OWASP):** Inyección, fallas de autenticación, control de acceso roto, exposición de datos sensibles, configuración insegura, XSS, componentes vulnerables y fallas de registro/monitoreo.
- [ ] **4.5 y 4.6 Práctica y revisión básica controlada:** Uso de laboratorio (OWASP Juice Shop, DVWA, WebGoat o app local) y revisión con OWASP ZAP, Burp Suite Community, DevTools o checklist manual, documentando capturas y hallazgos.
- [ ] **4.7 Controles de desarrollo seguro:** Validación de entradas, consultas preparadas, gestión de sesiones y cookies, RBAC, HTTPS, manejo de errores, monitoreo y protección de API.

### Fase 5: Seguridad en Bases de Datos (`Sección 5`)
- [ ] **5.1 Definición de la BD del caso:** Usuarios, clientes, estudiantes, productos, transacciones, historiales o inventario.
- [ ] **5.2 Activos, amenazas y riesgos en BD:** Datos sensibles/personales, credenciales, registros financieros/académicos, transacciones y configuraciones críticas.
- [ ] **5.3 Esquema de control de acceso:** Administradores, operativos y consulta; roles, principio de mínimo privilegio y restricción de permisos innecesarios.
- [ ] **5.4 Controles prácticos/descriptivos en SGBD:** Creación de usuarios, asignación/revocación de privilegios, contraseñas seguras, backup, restauración y auditoría (en MySQL, PostgreSQL, MariaDB, SQLite o phpMyAdmin).
- [ ] **5.5 Prevención de Inyección SQL (SQLi):** Explicación conceptual de la vulnerabilidad y medidas de mitigación (validación, consultas preparadas, procedimientos almacenados, control de errores, mínimo privilegio, monitoreo).
- [ ] **5.6 Controles avanzados:** Cifrado en reposo/campos sensibles, integridad, auditoría/monitoreo, respaldos periódicos, recuperación ante fallos, hardening del motor y separación de ambientes (dev/prod).

### Fase 6: Seguridad en Redes LAN e Inalámbricas (`Sección 6`)
- [ ] **6.1 y 6.2 Diseño/simulación de topología LAN:** En Packet Tracer, GNS3, EVE-NG o Draw.io (router, switch, PCs, servidor, AP inalámbrico, segmentos/VLANs, firewall/filtrado e internet simulado).
- [ ] **6.3 Problemáticas de seguridad LAN:** Accesos no autorizados, puertos inseguros, red plana sin segmentar, falta de monitoreo, claves débiles, sistemas sin actualizar, valores por defecto y propagación de malware.
- [ ] **6.4 Controles en red LAN:** Segmentación por VLAN, ACLs, contraseñas robustas, cierre de servicios innecesarios, port security, monitoreo, logs y hardening.
- [ ] **6.5 Diseño de red inalámbrica segura:** Gestión de SSID, autenticación, WPA2/WPA3, clave robusta, aislamiento de red de invitados, ubicación/potencia de APs, actualización de firmware y baja de protocolos inseguros.
- [ ] **6.6 Comparativa Wi-Fi insegura vs. segura:** Análisis de riesgos en redes abiertas, cifrado obsoleto (WEP/TKIP), claves compartidas, WPS activo y ausencia de segmentación.

### Fase 7: Análisis de Tráfico, Monitoreo y Evidencias (`Sección 7`)
- [ ] **7.1 y 7.2 Captura de tráfico en entorno controlado:** Con Wireshark o herramientas del simulador sobre protocolos `ARP`, `ICMP`, `DNS`, `HTTP`, `HTTPS/TLS`, `DHCP` y tráfico de autenticación.
- [ ] **7.3 Interpretación de paquetes:** IP origen/destino, protocolo, tipo de paquete, puerto utilizado, riesgo asociado y recomendación.
- [ ] **7.4 Monitoreo y logs (complementario):** Wazuh, eventos del sistema operativo, logs de servidor web o logs de base de datos.
- [ ] **7.5 Documentación de evidencias:** Capturas de pantalla legibles con su respectiva explicación técnica.

### Fase 8: Propuesta Integral de Seguridad Informática (`Sección 8`)
- [ ] **8.1 y 8.2 Consolidación de la propuesta:** Escenario, inventario de activos, matriz de riesgos, controles (físicos, lógicos, web, BD, LAN, Wi-Fi), políticas básicas de seguridad, monitoreo, plan de respaldo/recuperación y plan básico de respuesta ante incidentes.
- [ ] **8.3 Diagrama final de arquitectura segura:** Esquema actualizado incorporando todos los controles propuestos (evolución del diagrama 1.5).
- [ ] **8.4 Justificación técnica:** Aporte de la propuesta a la confidencialidad, integridad, disponibilidad, trazabilidad y continuidad operativa.

### Fase 9: Entregables Finales — Semana 16 (`Sección 9`)
- [ ] **9.1 Informe Final (Formato oficial UEA):**
  - **Introducción:** Fundamentación teórica, antecedentes y justificación con citas bibliográficas de **máximo 5 años de antigüedad**.
  - **Desarrollo:** Escenarios utilizados (escritorio, virtual, instalaciones), ubicación y procedimientos paso a paso.
  - **Resultados:** Hallazgos explicados en correspondencia directa con las actividades de la guía.
  - **Conclusiones:** Precisas, concisas y alineadas al objetivo general.
  - **Bibliografía:** **Norma APA 7ma edición** (fuentes ≤ 5 años salvo casos excepcionales justificados).
  - **Anexos:** Diagramas, capturas, matrices de riesgo, tablas de controles, evidencias de simuladores/herramientas y enlace al video con acceso habilitado.
- [ ] **9.2 Video / Exposición Virtual (10 a 15 minutos):** Presentación ejecutiva y técnica cubriendo escenario, activos, matriz de riesgos, seguridad web, seguridad BD, red LAN/Wi-Fi, evidencias prácticas, propuesta integral y conclusiones.

---

## 4. Ecosistema de Herramientas Sugeridas en la Guía

| Dominio | Herramientas admitidas / recomendadas |
| :--- | :--- |
| **Diagramación** | Draw.io (diagrams.net), Lucidchart, Microsoft Visio, Canva, PowerPoint |
| **Seguridad Web y Labs** | OWASP Juice Shop, DVWA, WebGoat, OWASP ZAP, Burp Suite Community, DevTools |
| **Bases de Datos** | MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin |
| **Redes y Simulación** | Cisco Packet Tracer, GNS3, EVE-NG |
| **Tráfico, Logs y SIEM** | Wireshark, Wazuh, Kali Linux (entorno aislado), logs nativos de SO / Web / BD |

---

## 5. Metodología de Trabajo: 4 Entregas Parciales e Incrementales

El proyecto se organiza de forma **incremental en 4 entregas** dentro de [`entregas/`](entregas/README.md). Cada etapa acumula y refina el trabajo anterior, generando siempre cuatro insumos: **documento de avance**, **diapositivas de exposición**, **guion de video** y **evidencias técnicas**:

| Etapa | Carpeta | Secciones de la Guía | Entregables de la Etapa |
| :---: | :--- | :---: | :--- |
| **Entrega 01** | [entrega-01-fundamentos-y-riesgos](entregas/entrega-01-fundamentos-y-riesgos/README.md) | **1, 2 y 3** | Contexto, inventario CID, estándares ISO/NIST y matriz de riesgos + Avance #01, slides y guion. |
| **Entrega 02** | [entrega-02-seguridad-web](entregas/entrega-02-seguridad-web/README.md) | *Acumulado* + **4** | Arquitectura web, vulnerabilidades OWASP y auditoría en laboratorio + Avance #02, slides y guion. |
| **Entrega 03** | [entrega-03-seguridad-bases-datos](entregas/entrega-03-seguridad-bases-datos/README.md) | *Acumulado* + **5** | Control de acceso RBAC en SGBD, prevención SQLi, backup y hardening + Avance #03, slides y guion. |
| **Entrega 04** | [entrega-04-redes-y-propuesta-final](entregas/entrega-04-redes-y-propuesta-final/README.md) | *Acumulado* + **6, 7, 8 y 9** | Red LAN/Wi-Fi, tráfico Wireshark/logs, propuesta integral, Informe Final UEA, slides y guion (10–15 min). |


### Calendario y requisitos de entrega (consigna del EVA)

| Concepto | Detalle |
| :--- | :--- |
| **Avances APE** | Semanas **4, 8 y 13**; entrega final en la semana **17** (la semana 9 es la prueba del Parcial I) |
| **Entrega 01** | Cierre: **domingo 20 de diciembre de 2026, 23:59** (Ecuador continental) · 10 puntos (PII–APE) |
| **Qué se entrega** | **Solo el enlace** de GitHub en el campo *Texto en línea* del EVA, de preferencia a la carpeta de la entrega. No se adjuntan archivos |
| **Estructura obligatoria** | `documento/` (PDF o DOCX), `presentacion/`, `guion-video/`, `evidencias/` y `README.md` con índice y enlace al video |
| **Video** | 5 a 7 minutos, en Teams/OneDrive con permiso de visualización para el docente (no hace falta subir el MP4 a GitHub) |
| **Prohibido incluir** | Contraseñas, datos personales, información reservada o diagramas internos de una organización real |
| **Rúbrica de la Entrega 01** | Activos y diagrama 2 · Estándares y controles 1 · Matriz y priorización 3 · Informe 1 · Diapositivas y guion 1 · Video 1 · Repositorio 1 |

---

## 6. Estructura del Repositorio

```text
2627-SI-Fernandez-Gustavo/
├── README.md                                           # Análisis de la guía y hoja de ruta general
├── guia/
│   ├── Guia_Practicas_01_Seguridad_Informatica.pdf     # Guía oficial UEA (Componente Práctico-Experimental)
│   ├── INSTRUCCIONES_BASE_ESTUDIANTES.md               # Guía 1: replicar esta base del proyecto
│   └── INSTRUCCIONES_ENTREGA_01_ESTUDIANTES.md         # Guía 2: preparar y entregar la Entrega 01
└── entregas/
    ├── README.md                                       # Metodología incremental de las 4 entregas
    ├── entrega-01-fundamentos-y-riesgos/               # Secciones 1, 2 y 3
    │   ├── README.md
    │   ├── documento/                                  # Informe de avance incremental
    │   ├── presentacion/                               # Diapositivas para sustentar
    │   ├── guion-video/                                # Guion estructurado para grabar el video
    │   └── evidencias/                                 # Diagramas, matrices y capturas
    ├── entrega-02-seguridad-web/                       # Entrega 01 + Sección 4
    │   ├── README.md
    │   ├── documento/
    │   ├── presentacion/
    │   ├── guion-video/
    │   └── evidencias/
    ├── entrega-03-seguridad-bases-datos/               # Entregas 01–02 + Sección 5
    │   ├── README.md
    │   ├── documento/
    │   ├── presentacion/
    │   ├── guion-video/
    │   └── evidencias/
    └── entrega-04-redes-y-propuesta-final/             # Entregas 01–03 + Secciones 6, 7, 8 y 9 (Cierre)
        ├── README.md
        ├── documento/
        ├── presentacion/
        ├── guion-video/
        └── evidencias/
```
