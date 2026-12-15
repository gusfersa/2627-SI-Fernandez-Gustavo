# Propuesta Consolidada de Trabajo — Entregable No. 1
## Caso de Estudio: GAD Municipal del Cantón Mera (Pastaza, Ecuador)

> **Estado:** ✅ **Fuentes públicas Octubre 2026 verificadas y propuesta lista para ejecución**.
> **Alcance de la Entrega 01:** Secciones **1, 2 y 3** de la *Guía de Prácticas #01* (`UEA-L-UFPTI-015`).
> **Formato de trabajo:** 100 % en archivos Markdown (`.md`) dentro del repositorio.
> **Evidencia documental base:** [01_fuentes_primarias_web_y_lotaip_oct2026.md](./evidencias/01_fuentes_primarias_web_y_lotaip_oct2026.md)

---

## 1. Diagnóstico Real + Escenario de Municipio Pequeño (Sin Porcentajes Artificiales)

La revisión pública de **Octubre 2026** en el Portal Nacional de Transparencia (`entidades/969`) y `municipiomera.gob.ec` **confirmó exactamente la realidad de un municipio pequeño con presupuesto limitado y escasos controles de seguridad**:

### 1.1 Hechos Reales Verificados en Fuentes Públicas (Octubre 2026)
1. **Escala organizacional:** ~**205–215 servidores/trabajadores** (**80 funcionarios LOSEP** + **~125 trabajadores Código del Trabajo y proyectos CDI**), distribuidos en **40 unidades administrativas** y **4 entidades adscritas**, atendiendo a las parroquias **Mera, Shell y Madre Tierra**.
2. **Capacidad humana de TI mínima:** Toda la **Unidad de TICs** (subordinada a la Dirección Administrativa) cuenta con **1 único servidor en nómina** (*Técnico de TICs*, escala `SPMA4`, USD 733/mes). No existe CISO ni personal dedicado a seguridad informática.
3. **Baja inversión tecnológica:** En octubre de 2026 las compras TI se limitan a renovación puntual de PCs Todo-en-Uno, impresoras y tóners (USD 8,588.44 en total por Catálogo SERCOP), sin partidas visibles para ciberseguridad, licenciamiento especializado o respaldos en nube.
4. **Cero recaudación o trámites en línea:** Los **25 trámites municipales (1,101 atenciones en octubre 2026)** —liderados por *Certificados de no adeudar (493)*, *Patentes (141)* y *Catastros (81)*— declaran `"INFORMACION NO DISPONIBLE"` en servicio por internet, obligando al ciudadano a desplazarse físicamente a ventanilla.
5. **Brechas públicas evidentes de gobernanza digital:**
   - Uso institucional masivo de cuentas gratuitas compartidas (**`municipio_mera@hotmail.com`** en Recaudación, Compras Públicas, Catastro y Jurídico; **`munimerahangares@gmail.com`** en Obras Públicas) y correos personales (`@yahoo.com`, `@hotmail.com`, `@gmail.com`) en máximas autoridades.
   - Subdominio **`registropropiedad.municipiomera.gob.ec` caído sin resolución DNS**, sitio antiguo (`/index-legacy-20260528.html`) aún expuesto junto al nuevo WordPress, formulario PQR en `"Entorno de simulación"`, enlaces PDF de transparencia rotos (`HTTP 404`), y `Numeral 16` (información reservada) declarado como `"NO APLICA"`.

### 1.2 Escenario Interno Simulado Éticamente (Estándar de Municipio Pequeño — NIST Tier 1)
Respetando el principio ético de **jamás escanear ni intervenir infraestructura real**, los componentes internos no públicos se modelan reflejando las condiciones típicas de un municipio pequeño (*madurez inicial / ad-hoc*):
- **Red interna:** Red LAN plana en el edificio matriz (switches sin segmentación VLAN entre cajas de Tesorería/Rentas, Catastros, estaciones administrativas e impresoras) y red Wi-Fi con contraseña compartida (`WPA2-PSK`) sin aislamiento efectivo de visitantes.
- **Servidores y bases de datos locales:** Cuarto de comunicaciones básico (sin estándar Tier de centro de datos ni redundancia eléctrica completa ante cortes frecuentes en la Amazonía) que aloja los sistemas internos críticos: **Sistema Financiero/Tributario y Recaudación**, **Base Catastral**, **Sistema SIM del Registro de la Propiedad** y **Gestor Documental Quipux (2020)**.
- **Controles ausentes o débiles:** Estaciones Windows heterogéneas (incluyendo los nuevos All-in-One), antivirus básico sin consola EDR centralizada, ausencia de MFA, respaldos manuales en discos externos locales (sin regla 3-2-1 *off-site*, vulnerables a *ransomware*), sin correlación de logs/SIEM ni Plan de Respuesta a Incidentes.

---

## 2. Propuesta de Contenido por Sección de la Guía UEA (Entregable 01)

### Sección 1 — Caracterización del Entorno Organizacional y Activos de Información
- **1.1 y 1.2 Contexto general:** Ficha institucional completa con datos reales LOTAIP Octubre 2026 (RUC `1660000330001`, 40 unidades orgánicas, ~210 usuarios/trabajadores internos —aprox. 80–95 usuarios activos de estaciones informáticas—, 1,100+ trámites presenciales/mes, servicios tecnológicos reales y brechas de conectividad).
- **1.3 y 1.4 Inventario y clasificación de activos (CID):**
  - Matriz de **18 activos principales** distribuidos en las 9 categorías de la guía:
    1. *Aplicaciones web:* Portal WordPress (`municipiomera.gob.ec` + Cloudflare), Gestor Documental Quipux (`gestordocumental.municipiomera.gob.ec`), Portal Registro Propiedad (inactivo DNS) y conectores externos (SERCOP/SRI/Banco Central).
    2. *Bases de datos y sistemas internos:* BD Tributaria/Recaudación (Rentas y Tesorería), BD Catastral (Avalúos y Predios), BD Sistema SIM (Registro de la Propiedad), BD Talento Humano/Nómina y BD Quipux.
    3. *Información sensible:* Expedientes del Consejo de Protección de Derechos / CDI, padrón de contribuyentes y datos personales (LOPDP), certificados/firmas electrónicas (`.p12` / tokens de autoridades y Tesorería).
    4. *Infraestructura, endpoints, autenticación y nube:* Servidores locales en edificio municipal, estaciones All-in-One y PCs de ventanilla, red LAN y Wi-Fi municipal, credenciales/cuentas de correo (`@municipiomera.gob.ec` + cuentas gratuitas), dispositivos móviles institucionales y hosting/DNS/Cloudflare.
  - Valoración **Confidencialidad, Integridad y Disponibilidad (escala Alta / Media / Baja y puntaje 1–3)** conforme al estándar de gestión de activos de **ISO/IEC 27001 / EGSI**.
- **1.5 Diagrama general del entorno tecnológico inicial:**
  - Diagrama arquitectónico del estado actual (red plana, cuarto TIC básico, ventanillas presenciales, Quipux, hosting externo WordPress/Cloudflare, subdominio caído de Registro de la Propiedad y puntos vulnerables identificados), documentado en **Mermaid** dentro del `.md` y con estructura lista para **Draw.io**.

### Sección 2 — Fundamentos, Modelos y Estándares de Seguridad Informática
- **2.1 Conceptos fundamentales aplicados al GAD de Mera:** Análisis práctico de *Confidencialidad* (LOPDP y expedientes de Protección de Derechos), *Integridad* (avalúos catastrales, certificados de no adeudar e inscripciones registrales), *Disponibilidad* (ventanillas presenciales, Quipux y caída DNS de `registropropiedad`), *Autenticación y Autorización* (riesgo de cuentas compartidas y falta de RBAC/MFA), *Trazabilidad y No Repudio* (uso de firma electrónica y logs de caja) y *Continuidad de Servicios*.
- **2.2 Marcos y estándares de la industria:**
  - **ISO/IEC 27001:2022** e **ISO/IEC 27002:2022** (estructura del SGSI y controles).
  - **NIST Cybersecurity Framework (CSF) 2.0** (*Govern, Identify, Protect, Detect, Respond, Recover* — ubicando al municipio en *Tier 1: Parcial*).
  - **CIS Critical Security Controls v8 — Grupo de Implementación 1 (`IG1`):** Estándar de la industria específico para organizaciones pequeñas con bajo presupuesto (*Higiene Cibernética Esencial*).
  - **Marco legal ecuatoriano:** **EGSI-MINTEL** (obligatorio para sector público), **LOPDP (2021)** y **LOTAIP**.
- **2.3 Medidas de seguridad física y lógica (estándar y bajo costo):** Controles realistas para un municipio pequeño: adecuación básica y control de acceso físico al cuarto de servidores + UPS, eliminación progresiva de correos gratuitos (`hotmail`/`gmail`) migrando 100 % a `@municipiomera.gob.ec` con MFA, política de contraseñas y mínimo privilegio, respaldos automatizados **3-2-1**, segmentación por **VLANs** (Recaudación, Administración, Servidores, Invitados Wi-Fi), parcheo centralizado, antivirus gestionado/EDR ligero, cifrado TLS/reposo y centralización básica de logs (*open-source*).
- **2.4 Tabla relacional maestra:** Cruce `Activo → Amenaza → Vulnerabilidad → Impacto → Control recomendado (ISO 27002 / CIS IG1)`.

### Sección 3 — Gestión del Riesgo, Amenazas y Vulnerabilidades
- **3.1 Amenazas internas y externas contextualizadas (11 categorías):**
  - *Ransomware* paralizando servidores locales de recaudación, catastros y Registro de la Propiedad SIM.
  - *Phishing / Spear-phishing y BEC* contra Tesorería, Compras Públicas y Alcaldía, facilitado por la exposición pública en LOTAIP de correos `@hotmail.com`, `@yahoo.com` y `@gmail.com`.
  - *Robo o uso indebido de credenciales y tokens de firma electrónica* (SERCOP, SRI, Sistema Financiero, WordPress, Quipux).
  - *Accesos no autorizados y movimiento lateral* en la red LAN plana o desde el Wi-Fi municipal compartido.
  - *Errores humanos y fallas de configuración* (enlaces 404, subdominio DNS caído, sitio legacy expuesto, publicación accidental de datos personales LOPDP, sobrescritura de archivos).
  - *Pérdida física o corrupción de información* por fallas eléctricas amazónicas y respaldos locales sin copia externa.
- **3.2 Perfiles de posibles atacantes (7 perfiles de la guía):** Funcionario negligente, interno malintencionado / exfuncionario sin revocación de cuenta, atacante externo, grupo ciberdelincuente (*ransomware*/fraude), bots automatizados (escaneo masivo a WordPress y Quipux 2020), actor con interés ilícito (alteración de catastros, multas, certificados de no adeudar o pliegos de compras) y actor oportunista en red local/Wi-Fi.
- **3.3 y 3.4 Matriz Básica de Riesgos y Priorización:**
  - Evaluación estándar `Probabilidad (1–5) × Impacto (1–5) = Nivel de Riesgo (1–25)` sobre **15 riesgos clave** del GAD Municipal de Mera.
  - Plan de tratamiento priorizado por presupuesto limitado:
    - **Prioridad 1 — Atención inmediata ("Quick Wins" de bajo costo y alto impacto):** Erradicación de correos gratuitos personales/compartidos en funciones oficiales + activación de MFA, esquema de respaldos 3-2-1 aislados contra ransomware, retiro de sitio legacy/reparación DNS y revocación de accesos huérfanos.
    - **Prioridad 2 — Controles preventivos estructurales:** Segmentación LAN por VLANs, separación de Wi-Fi ciudadano, RBAC/mínimo privilegio en sistemas financieros/catastrales y endurecimiento (*hardening*) de WordPress/Quipux.
    - **Prioridad 3 — Controles detectivos, correctivos y de monitoreo:** Centralización de registros de auditoría (ej. Wazuh open-source), pruebas periódicas de restauración de backups y protocolo básico de respuesta a incidentes.

---

## 3. Archivos Markdown a Generar para Completar el Entregable No. 1

Si apruebas esta propuesta consolidada, generaremos de inmediato los siguientes archivos `.md` listos para revisión en el repositorio:

| Archivo Markdown en `entrega-01-fundamentos-y-riesgos/` | Estado | Contenido |
| :--- | :---: | :--- |
| `evidencias/01_fuentes_primarias_web_y_lotaip_oct2026.md` | ✅ **Listo** | Datos reales verificados del portal web y de las 25 matrices LOTAIP de Octubre 2026. |
| `evidencias/02_inventario_y_clasificacion_activos_cid.md` | 🔜 Por generar | Secciones **1.3 y 1.4**: Inventario de 18 activos del GAD de Mera y matriz de valoración CID. |
| `evidencias/03_diagrama_general_entorno_inicial.md` | 🔜 Por generar | Sección **1.5**: Diagrama arquitectónico inicial (Mermaid renderizable en GitHub + guía paso a paso para Draw.io). |
| `evidencias/04_tablas_controles_y_matriz_riesgos.md` | 🔜 Por generar | Secciones **2.4, 3.3 y 3.4**: Tabla relacional de controles, Matriz de 15 riesgos `5×5` y priorización justificada. |
| `documento/INFORME_AVANCE_01_UEA.md` | 🔜 Por generar | **Informe formal UEA** completo (Introducción con citas reales **APA 7ma ed. 2022–2026**, Desarrollo, Resultados Secciones 1–3, Conclusiones, Bibliografía y Anexos). |
| `presentacion/DIAPOSITIVAS_AVANCE_01.md` | 🔜 Por generar | **Diapositivas en Markdown (Marp)** listas para proyectar o exportar a PDF/HTML/PPTX. |
| `guion-video/GUION_EXPOSICION_AVANCE_01.md` | 🔜 Por generar | **Guion de video minuto a minuto** sincronizado con cada diapositiva. |
