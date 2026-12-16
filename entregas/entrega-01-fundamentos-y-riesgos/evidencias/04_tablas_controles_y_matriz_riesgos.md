# Evidencia 04 — Tabla Relacional de Controles, Matriz de Riesgos y Priorización
## GAD Municipal del Cantón Mera (Secciones 2.4, 3.1, 3.2, 3.3 y 3.4 de la Guía)

> **Enfoque estándar de la industria:** Evaluación alineada con **ISO/IEC 27005:2022**, **NIST SP 800-30**, **ISO/IEC 27002:2022**, **CIS Critical Security Controls v8 (Grupo de Implementación 1 — IG1)** y el **EGSI-MINTEL**, adaptada a las restricciones presupuestarias y operativas reales de un GAD municipal pequeño (1 técnico de TICs y operación presencial).

> **Etiquetas de procedencia:** 🟢 público verificado · 🟣 dato **generado** (ficticio verosímil, no describe a la institución real) · 🟢🟣 mixto. Las **probabilidades (P) e impactos (I)** son juicio fundamentado del analista. Ver [`05_registro_procedencia_datos.md`](./05_registro_procedencia_datos.md).

---

## 1. Tabla Relacional Activo – Amenaza – Vulnerabilidad – Impacto – Control (Sección 2.4)

| Activo (Ref.) | Amenaza Principal | Vulnerabilidad Identificada | Impacto Organizacional | Control de Seguridad Recomendado (ISO 27002 / CIS IG1) | Marco NIST CSF 2.0 (subcategoría) | Origen |
| :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| **BD Financiera y de Recaudación (`ACT-01`)** | *Ransomware* y corrupción de datos | Red LAN plana sin aislamiento de servidores y respaldos manuales en disco USB conectado localmente. | **Catastrófico:** Paralización total del cobro presencial en ventanilla y emisión de los ~493 certificados de no adeudar/mes. | **ISO 8.13 / CIS 11:** Respaldos automatizados **3-2-1** (copia diaria cifrada fuera de sitio/desconectada) + aislamiento del servidor en VLAN dedicada. | PR.DS-11, RC.RP-03 | 🟢🟣 |
| **BD Registral SIM (`ACT-02`)** | Alteración o pérdida de inscripciones inmobiliarias | Sin replicación externa verificada ni auditoría centralizada de consultas/modificaciones en SGBD. | **Catastrófico:** Inseguridad jurídica sobre propiedad de bienes inmuebles en Mera, Shell y Madre Tierra; responsabilidad civil/penal. | **ISO 8.15, 8.13 / CIS 3, 8:** Activación de bitácoras de auditoría inmutables en SGBD, control de integridad (*hashing*) y respaldo externo cifrado. | PR.DS-01, PR.PS-04 | 🟢🟣 |
| **BD de Avalúos y Catastros (`ACT-03`)** | Modificación no autorizada de avalúos o predios | Control de roles laxo (cuentas operativas con privilegios amplios) y carpetas SMB sin restricción estricta. | **Mayor:** Pérdida de ingresos tributarios municipales, fraude catastral y glosas de Contraloría General del Estado. | **ISO 5.15, 8.2 / CIS 6:** Control de Acceso Basado en Roles (**RBAC**), principio de mínimo privilegio y registro de cambios por usuario. | PR.AA-05, PR.PS-04 | 🟢🟣 |
| **BD Talento Humano y Expedientes CPD (`ACT-04`, `ACT-07`)** | Fuga o exposición de datos personales sensibles | Ausencia de clasificación de información reservada (`Numeral 16: NO APLICA`) y almacenamiento sin cifrado. | **Mayor:** Sanciones legales bajo la **LOPDP (2021)** y afectación grave a derechos de menores (CDI/CPD) y servidores con acciones afirmativas. | **ISO 5.12, 8.24 / CIS 3:** Política formal de clasificación de datos (Público, Interno, Confidencial), cifrado de archivos sensibles y permisos estrictos NTFS/SMB. | GV.PO-01, PR.DS-01 | 🟢🟣 |
| **Tokens y Certificados de Firma Electrónica (`ACT-05`)** | Robo o uso indebido de credenciales de firma `.p12` | Custodia compartida o almacenamiento de archivos `.p12` y contraseñas en PCs administrativas sin MFA. | **Catastrófico:** Autorización fraudulenta de transferencias BCE, contratos SERCOP o comprobantes SRI con validez legal (no repudio). | **ISO 5.17, 8.5 / CIS 5, 6:** Custodia personal intransferible por token criptográfico/clave robusta, prohibición de guardar claves en texto plano y bloqueo automático de sesión. | PR.AA-01, PR.AA-03 | 🟣 |
| **Cuentas de Correo e Identidad (`ACT-06`)** | *Spear-phishing*, suplantación (BEC) y secuestro de cuenta | Uso masivo de cuentas gratuitas compartidas (`municipio_mera@hotmail.com`, `munimerahangares@gmail.com`) y correos personales en autoridades sin MFA. | **Mayor:** Fraude institucional, pérdida de trazabilidad individual ante auditorías y robo de documentación oficial. | **ISO 5.16, 8.5 / CIS 5, 6:** Migración 100 % a buzones nominales `@municipiomera.gob.ec`, activación obligatoria de **MFA**, registros SPF/DKIM/DMARC y baja de cuentas gratuitas. | PR.AA-03, PR.AA-05 | 🟢🟣 |
| **Servidores Físicos Locales (`ACT-09`, `ACT-10`)** | Daño físico, apagado abrupto o intrusión | Cuarto básico sin climatización/energía redundante (cortes eléctricos amazónicos) ni control físico de acceso; Quipux (2020) desactualizado. | **Mayor:** Caída simultánea de recaudación, gestión documental Quipux y trámites internos; degradación prematura de discos. | **ISO 7.1, 7.11, 8.8 / CIS 7:** Cerradura/registro de ingreso al cuarto TIC, UPS dimensionado con apagado controlado, reguladores de voltaje y plan de parcheo programado. | PR.IR-02, PR.PS-02 | 🟣 |
| **Portal Web y Subdominios (`ACT-11`, `ACT-12`)** | Ataques web (OWASP), *defacement* e indisponibilidad | Sitio legacy expuesto (`index-legacy-20260528.html`), plugins WordPress, PDFs en `404` y `registropropiedad` sin resolución DNS. | **Moderado-Mayor:** Daño reputacional, incumplimiento de transparencia activa y bloqueo de información ciudadana. | **ISO 8.8, 8.26 / CIS 4, 7:** Retiro inmediato de archivos legacy, hardening de WordPress + MFA en `/wp-admin`, corrección de registros DNS y verificación mensual de enlaces. | PR.PS-01, ID.RA-01 | 🟢🟣 |
| **Estaciones de Ventanilla y PCs (`ACT-13`, `ACT-14`)** | Infección por malware vía USB o adjuntos maliciosos | Usuarios operando con permisos de administrador local, parches heterogéneos y antivirus sin gestión centralizada. | **Mayor:** Robo de sesiones activas del SRI/SERCOP/sistema financiero y salto lateral hacia servidores locales. | **ISO 8.1, 8.7 / CIS 4, 10:** Eliminación de permisos de administrador local en usuarios estándar, bloqueo/escaneo de USB, parches automáticos y antivirus centralizado/EDR ligero. | PR.PS-05, DE.CM-09 | 🟣 |
| **Red LAN y Wi-Fi Municipal (`ACT-15`, `ACT-16`)** | Interceptación de tráfico (*sniffing*), ARP spoofing y acceso no autorizado | Red LAN plana (`192.168.1.0/24`) sin VLANs y Wi-Fi con contraseña `WPA2-PSK` compartida con visitantes/móviles. | **Mayor:** Captura de tráfico interno no cifrado, exposición directa de puertos de servidores/impresoras y propagación rápida de gusanos/ransomware. | **ISO 8.20, 8.22 / CIS 12, 13:** Segmentación en **VLANs** con listas de control de acceso (ACLs), firewall interno/perimetral (pfSense/OPNsense) y SSID de invitados totalmente aislado. | PR.IR-01, PR.AA-05 | 🟣 |

### 1.1 Justificación de los controles prioritarios (ISO/IEC 27001/27002 · NIST CSF 2.0 · CIS IG1)

Cada control propuesto para los **riesgos críticos** se justifica por su relación con el estándar, la brecha que cierra y su costo para un municipio con un solo técnico de TI:

| Riesgo | Cláusula / control ISO/IEC 27001 y 27002:2022 | Función y subcategoría NIST CSF 2.0 | Control CIS v8 (IG1) | ¿Por qué este control y no otro? |
| :-: | :--- | :--- | :--- | :--- |
| **R-01** Ransomware | 27001 cl. 6.1.3 (tratamiento) y 8.1 · 27002 **8.13** Respaldo de la información, **8.22** Segregación de redes | **Recover** RC.RP-03 · **Protect** PR.DS-11 | CIS 11 Recuperación de datos | La copia 3-2-1 fuera de sitio es lo único que garantiza reanudar la recaudación aunque el servidor se cifre; cuesta poco (scripts + medio externo) y no depende de licencias. |
| **R-02** Phishing y cuentas compartidas | 27002 **5.16** Gestión de identidad, **5.17** Información de autenticación, **8.5** Autenticación segura | **Protect** PR.AA-01, PR.AA-03 | CIS 5 Gestión de cuentas, CIS 6 Control de acceso | Un buzón nominal con MFA devuelve trazabilidad individual (exigida por auditorías) y bloquea el vector de ingreso más probable; es gobernanza, no compra. |
| **R-03** Red plana | 27002 **8.20** Seguridad de redes, **8.22** Segregación de redes | **Protect** PR.IR-01 | CIS 12 Gestión de infraestructura de red, CIS 13 Monitoreo y defensa de red | La segmentación por VLAN limita el movimiento lateral que amplifica R-01; se logra con un switch administrable y un firewall libre. |
| **R-05** Fallas eléctricas | 27002 **7.5** Amenazas físicas y ambientales, **7.8** Ubicación de equipos, **7.11** Servicios de apoyo | **Protect** PR.IR-02 | CIS 3 Protección de datos (disponibilidad) | Un UPS con apagado limpio evita corrupción de las bases tributarias y registrales; el riesgo es probable en la región por la frecuencia de cortes. |

> **Cómo leer la alineación:** ISO/IEC 27001 define *qué debe existir* (apreciación y tratamiento de riesgos, cl. 6.1.2–6.1.3; declaración de aplicabilidad); ISO/IEC 27002 propone *el control concreto*; NIST CSF 2.0 ubica el control en una **función** (Gobernar, Identificar, Proteger, Detectar, Responder, Recuperar); y CIS IG1 prioriza *qué hacer primero* con recursos limitados.

---

## 2. Amenazas y Perfiles de Atacantes en el Contexto Municipal (Secciones 3.1 y 3.2)

### 2.1 Síntesis de Amenazas Internas y Externas (Sección 3.1)
1. **Malware / Ransomware:** Cifrado masivo de servidores Windows/Linux y carpetas SMB a través de la red plana.
2. **Phishing / Spear-phishing:** Correos falsos del SRI, SERCOP, Contraloría o Ministerio de Finanzas dirigidos a los buzones públicos publicados en LOTAIP (`@hotmail.com`, `@gmail.com`, `@municipiomera.gob.ec`).
3. **Accesos no autorizados:** Ingreso a servidores o carpetas compartidas desde equipos no autorizados conectados a tomas RJ45 o al Wi-Fi municipal.
4. **Pérdida de información:** Daño de discos en servidores o unidades USB de respaldo sin copia externa, o borrado accidental de expedientes.
5. **Robo de credenciales:** Extracción de contraseñas almacenadas en navegadores de ventanilla o reutilizadas en cuentas gratuitas sin MFA.
6. **Ingeniería social:** Llamadas o mensajes suplantando a autoridades municipales o soporte técnico para obtener claves o pagos urgentes.
7. **Errores humanos:** Publicación accidental de datos sensibles (LOPDP) en matrices de transparencia, enlaces rotos (`404`) o desconexión accidental de equipos.
8. **Fallas de configuración:** Subdominio DNS caído (`registropropiedad`), archivos legacy expuestos en producción, puertos SMB/BD abiertos a toda la LAN y cuentas por defecto.
9. **Ataques a servicios web:** Fuerza bruta, inyección o explotación de plugins vulnerables sobre el portal WordPress (`municipiomera.gob.ec`) o la instancia de Quipux (2020).
10. **Ataques a bases de datos:** Consultas no autorizadas, abuso de privilegios excesivos o inyección SQL desde aplicaciones internas/web mal validadas.
11. **Interceptación en redes inalámbricas:** Escucha de tráfico (*MITM / ARP spoofing*) por terceros conectados al Wi-Fi municipal con clave compartida.

### 2.2 Caracterización de Perfiles de Posibles Atacantes (Sección 3.2)
| Perfil (Guía 3.2) | Caracterización Específica en el GAD Municipal del Cantón Mera | Motivación Principal | Capacidad Técnica |
| :--- | :--- | :--- | :---: |
| **1. Usuario interno negligente** | Servidor administrativo, cajero o trabajador que abre adjuntos de phishing, comparte el buzón `municipio_mera@hotmail.com`, anota contraseñas o conecta memorias USB personales infectadas. | Sin intención maliciosa (desconocimiento o prisa operativa). | Baja |
| **2. Usuario interno malintencionado** | Funcionario descontento o exservidor cuya cuenta/clave compartida no fue revocada al terminar su contrato/periodo. | Sabotaje, filtración de documentos o beneficio personal ilícito. | Baja – Media |
| **3. Atacante externo** | Individuo que intenta vulnerar remotamente el portal WordPress, el servidor Quipux publicado o cuentas de correo expuestas en LOTAIP. | Reconocimiento, vandalismo digital (*defacement*) o acceso inicial. | Media – Alta |
| **4. Ciberdelincuente** | Grupos organizados dedicados a campañas de *ransomware* contra gobiernos locales o fraude financiero (suplantación BEC / desvío de pagos). | Extorsión económica directa o robo de fondos públicos. | Alta |
| **5. Bot automatizado** | Scripts globales que escanean 24/7 dominios `.gob.ec` buscando `/wp-login.php`, plugins WordPress desactualizados, paneles Quipux o credenciales filtradas. | Explotación masiva oportunista para *botnets*, spam o criptominería. | Automatizada |
| **6. Competidor desleal / Actor con interés ilícito** | Proveedor participante en compras públicas, tramitador o tercero interesado en alterar avalúos catastrales, multas, certificados de no adeudar o pliegos SERCOP. | Ventaja económica indebida en licitaciones o evasión tributaria/predial. | Baja – Media (a menudo vía colusión o ingeniería social) |
| **7. Actor oportunista** | Visitante o usuario externo en instalaciones municipales que obtiene la clave compartida del Wi-Fi o accede físicamente a un equipo desbloqueado. | Curiosidad, uso abusivo de red o acceso fortuito a carpetas compartidas. | Baja – Media |

---

## 3. Matriz Básica de Riesgos `5 × 5` (Sección 3.3)

### 3.1 Criterios de Evaluación (`Nivel de Riesgo = Probabilidad × Impacto`)
- **Probabilidad (`P`):** `1` Improbable · `2` Poco probable · `3` Posible · `4` Probable · `5` Casi seguro.
- **Impacto (`I`):** `1` Insignificante · `2` Menor · `3` Moderado · `4` Mayor · `5` Catastrófico.
- **Clasificación del Nivel de Riesgo (`NR = P × I`):**
  - 🔴 **Crítico (`16 – 25`):** Inaceptable; requiere **atención inmediata**.
  - 🟠 **Alto (`10 – 15`):** Prioritario; requiere controles **preventivos y correctivos a corto plazo**.
  - 🟡 **Moderado (`5 – 9`):** Gestionable mediante controles **preventivos estándar y monitoreo**.
  - 🟢 **Bajo (`1 – 4`):** Aceptable bajo monitoreo periódico.

### 3.2 Matriz de Riesgos Identificados (15 Escenarios Evaluados)

| ID | Activo Afectado | Amenaza | Vulnerabilidad | P | I | NR (`P×I`) | Nivel | Medida de Tratamiento Recomendada (Mitigar / Prevenir) | Estrategia (ISO 27005) | Plazo | Origen vuln. |
| :-: | :--- | :--- | :--- | :-: | :-: | :---: | :---: | :--- | :---: | :---: | :---: |
| **R-01** | `ACT-01`, `ACT-09` (BD Recaudación y Servidores Locales) | Infección por *Ransomware* | Red LAN plana sin VLANs + respaldos manuales en disco USB local sin copia *off-site* inmutable. | 4 | 5 | **20** | 🔴 **Crítico** | Implementar respaldo automatizado **3-2-1** (1 copia aislada/nube cifrada), segmentar VLAN de servidores y restringir SMB. | Mitigar | 0–30 días | 🟣 |
| **R-02** | `ACT-06` (Cuentas de Correo e Identidad) | *Spear-phishing*, robo de cuenta y suplantación institucional | Uso oficial de cuentas gratuitas compartidas (`municipio_mera@hotmail.com`, `munimerahangares@gmail.com`) y correos personales sin MFA ni auditoría. | 5 | 4 | **20** | 🔴 **Crítico** | Migrar a buzones individuales `@municipiomera.gob.ec`, habilitar **MFA obligatorio**, configurar SPF/DKIM/DMARC y eliminar correos gratuitos en trámites oficiales. | Mitigar | 0–30 días | 🟢🟣 |
| **R-03** | `ACT-15` (Red LAN Plana) y `ACT-13` (Cajas Tesorería) | Movimiento lateral de malware y captura de tráfico interno | Ausencia total de segmentación VLAN: estaciones generales, cajas de cobro, servidores y Wi-Fi comparten la subred `192.168.1.0/24`. | 4 | 4 | **16** | 🔴 **Crítico** | Segmentar la red mediante **VLANs y ACLs** en switch/firewall separando Servidores, Financiero/Cajas, Administración e Invitados. | Mitigar | 1–3 meses | 🟣 |
| **R-04** | `ACT-05` (Tokens/Firmas Electrónicas `.p12`) y `ACT-13` | Robo o uso no autorizado de firma electrónica y accesos SRI/SERCOP/BCE | Archivos `.p12` o contraseñas guardadas en PCs con permisos de administrador local y sin bloqueo automático. | 3 | 5 | **15** | 🟠 **Alto** | Uso exclusivo de tokens/claves con custodia individual, eliminar administrador local en PCs de ventanilla y política de bloqueo de pantalla (5 min). | Mitigar | 1–3 meses | 🟣 |
| **R-05** | `ACT-09`, `ACT-02` (Cuarto de Servidores y BD Registral SIM) | Interrupción prolongada o daño de discos por fallas eléctricas | Cuarto básico sin redundancia eléctrica dimensionada ni apagado automático ante cortes frecuentes en la provincia de Pastaza. | 4 | 4 | **16** | 🔴 **Crítico** | Instalar UPS dimensionado con monitoreo de apagado limpio, protección contra sobretensiones, control de humedad/temperatura y acceso físico restringido. | Mitigar | 0–30 días | 🟣 |
| **R-06** | `ACT-04`, `ACT-07` (BD Nómina y Expedientes CPD/CDI) | Exposición o fuga de datos personales sensibles (menores, salud, discapacidad) | Inexistencia de clasificación de información reservada/confidencial (`Numeral 16: NO APLICA`) y permisos amplios en carpetas compartidas. | 3 | 5 | **15** | 🟠 **Alto** | Aprobar matriz de clasificación de datos alineada a **LOPDP**, cifrar carpetas/columnas sensibles y restringir acceso estrictamente por rol. | Mitigar | 1–3 meses | 🟢🟣 |
| **R-07** | `ACT-16` (Red Wi-Fi Municipal) | Acceso no autorizado e interceptación (*sniffing* / MITM) | Puntos de acceso con clave `WPA2-PSK` compartida conectada directamente a la LAN administrativa sin portal/VLAN de invitados. | 4 | 3 | **12** | 🟠 **Alto** | Crear SSID separado para visitantes en VLAN aislada (solo salida a Internet con límite de ancho de banda) y rotación periódica de clave WPA2/WPA3 corporativa. | Mitigar | 1–3 meses | 🟣 |
| **R-08** | `ACT-10` (Servidor Gestor Documental Quipux 2020) | Explotación de vulnerabilidades web o de componentes desactualizados | Instancia Quipux desplegada en 2020 expuesta a Internet sin entorno DMZ aislado ni auditoría reciente de parches. | 3 | 4 | **12** | 🟠 **Alto** | Ubicar Quipux en **DMZ** detrás de proxy inverso con TLS estricto, actualizar motor PostgreSQL/SO y limitar acceso administrativo a red interna/VPN. | Mitigar | 1–3 meses | 🟢🟣 |
| **R-09** | `ACT-03`, `ACT-01` (BD Catastros y Rentas) | Modificación fraudulenta o errónea de avalúos, deudas o certificados | Falta de segregación estricta de privilegios en BD y ausencia de monitoreo/alerta sobre cambios directos en tablas críticas. | 3 | 4 | **12** | 🟠 **Alto** | Implementar roles **RBAC** con mínimo privilegio en SGBD (separar administrador, cajero y consulta) y habilitar tabla/log de auditoría de transacciones. | Mitigar | 1–3 meses | 🟣 |
| **R-10** | `ACT-11` (Portal Web WordPress `municipiomera.gob.ec`) | Ataque de fuerza bruta, inyección o *defacement* vía plugins/sitio legacy | Coexistencia de `index-legacy-20260528.html` en producción, superficie de plugins WordPress y falta de MFA verificado en administración web. | 3 | 4 | **12** | 🟠 **Alto** | Eliminar archivos legacy del servidor público, activar MFA y límite de intentos en WordPress, mantener reglas WAF en Cloudflare y actualizar plugins. | Mitigar | 0–30 días | 🟢🟣 |
| **R-11** | `ACT-12` (Portal Registro de la Propiedad) y `ACT-11` (Transparencia PDFs) | Indisponibilidad de servicios informativos e incumplimiento LOTAIP | Subdominio `registropropiedad.municipiomera.gob.ec` sin resolución DNS y enlaces PDF rotos (`HTTP 404`) tras migración web de mayo 2026. | 5 | 2 | **10** | 🟠 **Alto** | Corregir/depurar registros DNS en Cloudflare, retirar o redirigir enlaces caídos y establecer lista de verificación pre-publicación mensual LOTAIP. | Mitigar | 0–30 días | 🟢 |
| **R-12** | `ACT-09`, `ACT-15` (Infraestructura TI General — Unidad TICs) | Retraso crítico en detección y recuperación ante incidentes | Dependencia operativa de **1 único Técnico de TICs** sin procedimientos documentados, sin SIEM/logs centralizados ni respaldo de funciones. | 4 | 3 | **12** | 🟠 **Alto** | Documentar manuales operativos críticos (credenciales en bóveda segura institucional), desplegar monitoreo ligero open-source (**Wazuh**) y definir protocolo básico de incidentes. | Mitigar | 3–6 meses | 🟢🟣 |
| **R-13** | `ACT-13`, `ACT-14` (Estaciones PC e Impresoras) | Infección por malware en memorias USB de usuarios o contribuyentes | Intercambio frecuente de archivos por USB para trámites presenciales sin política GPO/bloqueo ni escaneo forzado. | 4 | 3 | **12** | 🟠 **Alto** | Deshabilitar ejecución automática, restringir puertos USB en cajas de recaudación y forzar análisis antimalware al conectar medios extraíbles. | Mitigar | 1–3 meses | 🟣 |
| **R-14** | `ACT-17` (Laptops y Móviles en Campo) | Extravío/robo de dispositivo con sesiones de correo o documentos abiertos | Técnicos y autoridades desplazándose a Shell, Madre Tierra o comisiones sin cifrado de disco (BitLocker) ni borrado remoto. | 3 | 3 | **9** | 🟡 **Moderado** | Activar cifrado de disco completo en portátiles institucionales, PIN/biometría obligatoria y acceso vía webmail con cierre de sesión remoto. | Mitigar | 3–6 meses | 🟣 |
| **R-15** | `ACT-08` (Expedientes físicos/digitales de archivo) | Deterioro o pérdida de respaldos históricos por humedad amazónica | Almacenamiento local en oficinas sin control ambiental ni índice digitalizado redundante. | 2 | 4 | **8** | 🟡 **Moderado** | Digitalización progresiva firmada electrónicamente e inclusión en el repositorio de respaldo 3-2-1 fuera de sitio. | Mitigar y aceptar riesgo residual | 3–6 meses | 🟣 |

### 3.3 Mapa de Calor de Riesgos (`Probabilidad × Impacto`)

| Probabilidad \ Impacto | 1 · Insignificante | 2 · Menor | 3 · Moderado | 4 · Mayor | 5 · Catastrófico |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **5 · Casi seguro** | 🟢 (5) | 🟠 **R-11** (10) | 🟠 (15) | 🔴 **R-02** (20) | 🔴 (25) |
| **4 · Probable** | 🟢 (4) | 🟡 (8) | 🟠 **R-07, R-12, R-13** (12) | 🔴 **R-03, R-05** (16) | 🔴 **R-01** (20) |
| **3 · Posible** | 🟢 (3) | 🟡 (6) | 🟡 **R-14** (9) | 🟠 **R-08, R-09, R-10** (12) | 🟠 **R-04, R-06** (15) |
| **2 · Poco probable** | 🟢 (2) | 🟢 (4) | 🟡 (6) | 🟡 **R-15** (8) | 🟠 (10) |
| **1 · Improbable** | 🟢 (1) | 🟢 (2) | 🟢 (3) | 🟢 (4) | 🟡 (5) |

---

## 4. Priorización Justificada de Riesgos para un Municipio con Presupuesto Limitado (Sección 3.4)

### Criterios de priorización aplicados

Los riesgos se ordenaron con tres criterios, en este orden de decisión:
1. **Nivel de riesgo (`NR = P × I`)**: primero los **Críticos (16–25)**, luego los Altos.
2. **Impacto sobre la operación esencial**: a igual `NR`, pasa primero el que detiene la recaudación o compromete el Registro de la Propiedad (`R-01` y `R-05` antes que `R-11`).
3. **Esfuerzo y costo para 1 técnico de TI**: se adelantan los controles de **costo casi cero** (correo con MFA, respaldos, cerradura, DNS) aunque su `NR` sea menor, porque reducen exposición de inmediato (*quick wins*). Los controles de infraestructura (VLAN, firewall) van a 1–3 meses y los de monitoreo a 3–6 meses.

**Lectura del resultado:** los dos riesgos más severos (`R-01` y `R-02`, `NR = 20`) se tratan en los primeros 30 días porque, juntos, explican la mayor parte del daño probable: pérdida total de la operación y suplantación sin trazabilidad.

Dado que el GAD Municipal del Cantón Mera cuenta con **un solo Técnico de TICs** y presupuesto tecnológico restringido, el tratamiento se estructura en **tres horizontes realistas** basados en **CIS Controls IG1** (máxima reducción de riesgo con mínima inversión financiera):

### Fase Inmediata (0 – 30 días): Atención Urgente sobre Riesgos Críticos (`R-01`, `R-02`, `R-03`, `R-05`) y Fallas Visibles (`R-11`)
- **Justificación:** Un ataque de *ransomware* (`R-01`), el secuestro de las cuentas gratuitas compartidas `hotmail`/`gmail` (`R-02`) o una falla eléctrica severa (`R-05`) detendrían por completo la recaudación presencial municipal y dejarían al municipio sin capacidad de respuesta. Son medidas de **costo cercano a cero o muy bajo**:
  1. **Gobernanza de correo e identidad (`R-02` — Control Preventivo/Correctivo):** Crear buzones nominales `@municipiomera.gob.ec` en el hosting existente, activar **MFA**, configurar registros DNS `SPF/DKIM/DMARC` en Cloudflare y prohibir cuentas gratuitas compartidas para trámites oficiales.
  2. **Respaldo 3-2-1 contra Ransomware (`R-01` — Control Preventivo/Recuperación):** Automatizar scripts diarios (`mysqldump`/`pg_dump` + archivos cifrados con 7-Zip/GPG o `restic`) hacia un medio desconectado (*air-gapped*) y almacenamiento externo económico.
  3. **Protección eléctrica y física básica (`R-05` — Control Preventivo):** Restringir con llave y bitácora el cuarto de servidores y configurar apagado limpio por UPS en los servidores locales.
  4. **Higiene web inmediata (`R-11`, `R-10` — Control Correctivo):** Corregir o dar de baja controlada el registro DNS de `registropropiedad.municipiomera.gob.ec`, retirar `index-legacy-20260528.html` y reparar enlaces `404` de transparencia.

### Corto Plazo (1 – 3 meses): Controles Preventivos Estructurales (`R-03`, `R-04`, `R-06`, `R-07`, `R-08`, `R-09`, `R-13`)
- **Justificación:** Una vez asegurados los respaldos y el correo, se debe eliminar la propagación lateral en red y proteger los datos regulados por la **LOPDP** y el **SRI/SERCOP**:
  1. **Segmentación LAN y Wi-Fi (`R-03`, `R-07` — Control Preventivo):** Configurar **VLANs** (Servidores, Financiero/Ventanillas, Administrativo, DMZ Quipux e Invitados Wi-Fi) apoyándose en un firewall open-source (**pfSense / OPNsense**) sobre hardware reutilizado o económico y un switch administrable.
  2. **Mínimo privilegio en estaciones y bases de datos (`R-04`, `R-09`, `R-13` — Control Preventivo):** Retirar permisos de administrador local en PCs de ventanilla, custodiar individualmente los tokens `.p12` y aplicar roles **RBAC** en las bases de datos financiera, catastral y registral.
  3. **Clasificación y protección LOPDP (`R-06` — Control Preventivo):** Formalizar el índice de activos confidenciales/reservados (superando el `"NO APLICA"` actual del Numeral 16) y cifrar los expedientes del Consejo de Protección de Derechos, CDI y Talento Humano.

### Mediano Plazo (3 – 6 meses): Controles Detectivos, Monitoreo Continuo y Resiliencia (`R-08`, `R-12`, `R-14`, `R-15`)
- **Justificación:** Con un solo técnico en nómina, la única forma sostenible de vigilar la infraestructura sin contratar un SOC comercial costoso es mediante automatización *open-source* y procedimientos claros:
  1. **Monitoreo centralizado y auditoría (`R-12`, `R-08` — Control de Monitoreo/Detectivo):** Desplegar **Wazuh SIEM (open-source)** para centralizar alertas de inicio de sesión, integridad de archivos en servidores locales/Quipux y eventos de bases de datos.
  2. **Continuidad y respuesta básica (`R-12`, `R-14`, `R-15` — Control Correctivo):** Documentar una guía rápida de Respuesta a Incidentes (1–2 páginas accionables), realizar una prueba trimestral de restauración de backups y cifrar discos de equipos portátiles con BitLocker.
