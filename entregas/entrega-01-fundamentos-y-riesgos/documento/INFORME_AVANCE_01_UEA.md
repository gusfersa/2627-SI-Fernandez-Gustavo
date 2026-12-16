# UNIVERSIDAD ESTATAL AMAZÓNICA (UEA)
## CARRERA DE INGENIERÍA EN TELECOMUNICACIONES E INFORMÁTICA
### COMPONENTE DE APLICACIÓN Y EXPERIMENTACIÓN — GUÍA DE PRÁCTICAS #01

---

### DATOS INFORMATIVOS

| Campo | Detalle |
| :--- | :--- |
| **Unidad de Organización Curricular** | Profesional |
| **Asignatura** | Seguridad Informática (`UEA-L-UFPTI-015`) |
| **Título de la Práctica** | Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado |
| **Entregable** | **Informe de Avance #01 (Parcial Incremental — Secciones 1, 2 y 3)** |
| **Organización Caso de Estudio** | Gobierno Autónomo Descentralizado Municipal del Cantón Mera (*GAD Municipal del Cantón Mera*, Pastaza, Ecuador) |
| **Tipo de Práctica** | Prácticas Experimentales de Escritorio |
| **Estudiante** | Gustavo Fernández |
| **Fecha de Corte Documental** | Diciembre de 2026 *(Fuentes LOTAIP: Octubre de 2026)* |

---

## 1. INTRODUCCIÓN

La transformación digital de la administración pública local demanda que los gobiernos municipales protejan adecuadamente la confidencialidad, integridad, disponibilidad y trazabilidad de la información ciudadana e institucional que custodian. De acuerdo con la norma internacional **ISO/IEC 27001:2022**, un Sistema de Gestión de Seguridad de la Información (SGSI) constituye un enfoque sistemático orientado a preservar los activos organizacionales mediante procesos continuos de identificación, valoración y tratamiento de riesgos tecnológicos (International Organization for Standardization [ISO] & International Electrotechnical Commission [IEC], 2022a). Este marco se complementa operativamente con el catálogo de controles organizacionales, de personas, físicos y tecnológicos definido en **ISO/IEC 27002:2022** (ISO & IEC, 2022b), así como con la gobernanza estructurada en seis funciones esenciales —*Gobernar, Identificar, Proteger, Detectar, Responder y Recuperar*— introducida por el **Marco de Ciberseguridad NIST CSF 2.0** (National Institute of Standards and Technology [NIST], 2024).

No obstante, la literatura técnica reciente y los informes internacionales de amenazas advierten una brecha pronunciada entre las grandes entidades estatales y los gobiernos locales o municipios pequeños. Según la Agencia de la Unión Europea para la Ciberseguridad (ENISA, 2024), las administraciones públicas locales se han convertido en objetivos recurrentes de campañas de *ransomware*, *spear-phishing* y exfiltración de datos debido a la combinación de alta criticidad social de sus servicios con presupuestos restringidos, plantillas de tecnologías de la información (TI) mínimas y arquitecturas heredadas sin segmentación. Frente a esta realidad presupuestaria, el **Center for Internet Security (CIS, 2023)** propone dentro de sus *CIS Critical Security Controls v8* el **Grupo de Implementación 1 (IG1)**, concebido como el estándar industrial de *higiene cibernética esencial* para organizaciones pequeñas con recursos humanos y financieros limitados.

En el contexto ecuatoriano, los Gobiernos Autónomos Descentralizados (GAD) municipales están sujetos a obligaciones legales concurrentes que refuerzan la necesidad de controles técnicos y administrativos. Por una parte, la **Ley Orgánica de Protección de Datos Personales (LOPDP)** exige aplicar medidas de seguridad proporcionales al riesgo sobre los datos personales de contribuyentes, servidores públicos y grupos de atención prioritaria (Asamblea Nacional del Ecuador, 2021). Por otra parte, la **Ley Orgánica de Transparencia y Acceso a la Información Pública (LOTAIP)** reformada en 2023 impone la publicación mensual de matrices de datos abiertos sobre estructura orgánica, personal, servicios y activos de información (Asamblea Nacional del Ecuador, 2023), mientras que el Ministerio de Telecomunicaciones y de la Sociedad de la Información (MINTEL, 2022) establece a través de la Política Nacional de Ciberseguridad y el Esquema Gubernamental de Seguridad de la Información (EGSI) la obligatoriedad de adoptar controles basados en la familia ISO/IEC 27000 en el sector público.

Con base en estos antecedentes, el presente **Entregable No. 1** justifica su desarrollo en la necesidad de diagnosticar de forma realista, ética y rigurosa la postura de seguridad de una entidad pública local amazónica: el **Gobierno Autónomo Descentralizado Municipal del Cantón Mera** (provincia de Pastaza). A partir de evidencia documental pública verificada al corte de **octubre de 2026** y del modelado técnico de escritorio propio de un municipio pequeño con inversión limitada en ciberseguridad, se levanta su inventario de activos bajo criterios CID, se articula el escenario con estándares de la industria y se construye una matriz de riesgos priorizada que servirá de cimiento incremental para las fases posteriores de seguridad web, seguridad en bases de datos y seguridad en redes LAN e inalámbricas.

---

## 2. OBJETIVOS DEL AVANCE #01

### 2.1 Objetivo General
Caracterizar el entorno organizacional y los activos de información del **GAD Municipal del Cantón Mera**, articulando los fundamentos, estándares de la industria y una evaluación estructurada de riesgos que permita priorizar controles de seguridad viables para un gobierno local pequeño en un escenario académico controlado.

### 2.2 Objetivos Específicos
1. Describir el contexto operativo, estructura orgánica, servicios tecnológicos e inventario clasificado de activos (Confidencialidad, Integridad y Disponibilidad) del GAD Municipal del Cantón Mera, representándolos en un diagrama general de arquitectura inicial (**Sección 1**).
2. Relacionar la realidad operativa del municipio con los principios fundamentales de seguridad de la información, marcos internacionales (**ISO/IEC 27001:2022, ISO/IEC 27002:2022, NIST CSF 2.0, CIS Controls v8 IG1**) y normativa nacional (**EGSI, LOPDP, LOTAIP**), definiendo controles físicos y lógicos aplicables (**Sección 2**).
3. Evaluar las amenazas internas y externas, perfiles de atacantes y vulnerabilidades mediante una matriz básica de riesgos `5 × 5` (ISO/IEC 27005:2022), justificando una hoja de ruta de tratamiento priorizada bajo criterios de bajo presupuesto y alto impacto (**Sección 3**).

---

## 3. DESARROLLO (ESCENARIOS Y PROCEDIMIENTO METODOLÓGICO)

### 3.1 Escenario de Aprendizaje y Delimitación Ética
El trabajo se desarrolló combinando un **escenario documental primario real** del entorno cercano a la Universidad Estatal Amazónica (eje Mera–Shell–Puyo, provincia de Pastaza) con un **escenario experimental de escritorio controlado**:

- **Ubicación institucional:** Edificio matriz del GAD Municipal del Cantón Mera, situado en la Av. Francisco Salvador Moral y Velasco Ibarra (cabecera cantonal de Mera), con cobertura territorial sobre las parroquias **Mera, Shell y Madre Tierra**.
- **Fuentes primarias públicas (100 % lectura pasiva):**
  1. Portal Nacional de Transparencia de la Defensoría del Pueblo (`https://transparencia.dpe.gob.ec/entidades/969#`, RUC `1660000330001`), revisando las **25 matrices de Transparencia Activa, Focalizada, Colaborativa y Art. 24** correspondientes a **octubre de 2026** (GAD Municipal del Cantón Mera, 2026a).
  2. Portal web institucional oficial (`https://municipiomera.gob.ec/`) y su sección de Sistema en Línea (`/sil/`) (GAD Municipal del Cantón Mera, 2026b).
- **Principio ético estricto:** En cumplimiento absoluto de las directrices éticas y legales de la Guía de Prácticas #01, **no se ejecutó ningún escaneo de puertos, análisis activo de vulnerabilidades, intento de autenticación ni prueba intrusiva** sobre dominios o servidores reales del municipio.
- **Etiquetado de datos (público vs. generado):** todo dato del entregable lleva una etiqueta de procedencia: 🟢 **público verificado** (LOTAIP, portal institucional), 🟣 **generado** (ficticio verosímil, creado donde no existe información pública) o 🟢🟣 **mixto**. Los datos 🟣 **no describen** la infraestructura real de la institución. Las valoraciones CID, las probabilidades y los impactos son juicio del analista. El registro completo está en el Anexo 5 ([`05_registro_procedencia_datos.md`](../evidencias/05_registro_procedencia_datos.md)). Se omitieron datos personales innecesarios (nombres de autoridades y remuneraciones individuales).
- **Modelado realista de infraestructura interna (🟣 generado):** Aquellos componentes internos no expuestos públicamente (topología LAN interna, configuración de cuarto de servidores, esquemas de respaldo y estaciones de ventanilla) se completaron bajo un escenario académico representativo de la **realidad estándar de municipios pequeños con bajo presupuesto TI y escasos controles de seguridad** (*NIST CSF Tier 1 — Parcial/Reactivo*).

### 3.2 Procedimiento Desarrollado
1. **Recolección y cruce documental (LOTAIP Octubre 2026):** Se extrajeron los datos de estructura orgánica (`Numeral 1.1`), distributivo y directorio (`Numeral 2`), remuneraciones (`Numeral 3`), catálogo de trámites (`Numeral 5-22`), contrataciones TI (`Numeral 8`), responsables de información (`Numeral 14`), información reservada (`Numeral 16`) y registro de activos (`Numeral 20`).
2. **Levantamiento y valoración CID de activos:** Se consolidaron **18 activos principales** distribuidos en las 9 categorías de la guía, evaluando Confidencialidad, Integridad y Disponibilidad en escala `1` (Bajo) a `3` (Alto) y suma global de `3` a `9`.
3. **Modelado arquitectónico inicial:** Se diagramó la arquitectura actual utilizando **Mermaid** y **Draw.io** (`diagrama_entorno_inicial_gad_mera.drawio`), visibilizando flujos ciudadanos, nube/plataformas estatales, red LAN plana, Wi-Fi compartido y cuarto de servidores locales.
4. **Mapeo normativo y evaluación de riesgos:** Siguiendo **ISO/IEC 27005:2022** (ISO & IEC, 2022c), se relacionaron activos, amenazas, vulnerabilidades e impactos con controles **ISO/IEC 27002:2022** y **CIS IG1**, evaluando **15 escenarios de riesgo** en una matriz `Probabilidad (1–5) × Impacto (1–5)`.

---

## 4. RESULTADOS

### 4.1 Caracterización del Entorno Organizacional y Activos de Información (`Sección 1`)

#### 4.1.1 Selección y Contexto General de la Organización (`1.1` y `1.2`)
El **Gobierno Autónomo Descentralizado Municipal del Cantón Mera** es la entidad de gobierno local encargada de la planificación territorial (PDYOT/PUGS), obra pública, dotación de agua potable y alcantarillado, gestión ambiental, recaudación tributaria y registro inmobiliario en el cantón Mera:

- **Actividad principal:** Administración pública municipal y prestación de servicios básicos, catastrales, tributarios, registrales y de protección social para las parroquias Mera, Shell y Madre Tierra.
- **Número aproximado de usuarios:**
  - *Personal interno total:* **~205 a 215 personas** según LOTAIP Octubre 2026, compuestas por **exactamente 80 servidores públicos bajo régimen LOSEP** (directivos, analistas, recaudación, catastros y administrativos) y **~125 trabajadores bajo Código del Trabajo y proyectos sociales CDI/Adulto Mayor**. De ellos, aproximadamente **80 a 95 usuarios internos** operan estaciones informáticas diariamente.
  - *Capacidad de TI:* La **Unidad de Tecnologías de la Información y Comunicaciones (TICs)** depende jerárquicamente de la **Dirección Administrativa** y cuenta con **1 único funcionario en nómina** (*Técnico de TICs*), sin rol dedicado a seguridad informática.
  - *Usuarios externos:* Ciudadanía, contribuyentes y proveedores que generan **1,101 trámites presenciales mensuales** (corte octubre 2026).
- **Áreas y departamentos (`Numeral 1.1` — 40 registros orgánicos):**
  1. *Procesos Gobernantes:* Concejo Municipal y Alcaldía (Participación Ciudadana).
  2. *Asesoría y Apoyo:* Procuraduría Síndica, Comunicación Social, Secretaría General (Archivo), **Dirección Financiera** (Presupuesto, Tesorería, Rentas, Contabilidad) y **Dirección Administrativa** (Compras Públicas, **TICs**, Activos Fijos/Bodega, Servicios Municipales, Talento Humano, Seguridad Ocupacional).
  3. *Agregadores de Valor:* **Dirección de Planificación** (Control Urbano, Avalúos y Catastros, Proyectos), **Dirección de Obras Públicas** (Agua Potable y Alcantarillado, Fiscalización, Talleres, Gestión Ambiental, Residuos Sólidos), **Desarrollo Local, Pueblos y Nacionalidades** (Turismo/Cultura, proyectos CDI/MDH), **Comisaría Municipal** y **Registro de la Propiedad**.
  4. *Entidades Adscritas:* Patronato Municipal, Cuerpo de Bomberos, CCPDM y Consejo de Protección de Derechos (CPD).
- **Servicios tecnológicos y sistemas principales:**
  - **Modalidad 100 % presencial en recaudación y trámites:** En los **25 trámites municipales** reportados en `Numeral 5-22` (liderados por *Certificados de no adeudar [493/mes]*, *Patentes [141/mes]* y *Actualización catastral [81/mes]*), no existe servicio ni pasarela de cobro en línea (`"INFORMACION NO DISPONIBLE"`). Los contribuyentes deben trasladarse físicamente a ventanilla.
  - **Sistemas internos locales (*on-premise*):** Sistema Financiero, Tributario y de Recaudación; Base de Avalúos y Catastros; Sistema **SIM** del Registro de la Propiedad; Sistema de Nómina/Talento Humano; y **Gestor Documental basado en Quipux (2020)** (`https://gestordocumental.municipiomera.gob.ec/`).
  - **Presencia web e integraciones:** Portal informativo `https://municipiomera.gob.ec/` migrado a **WordPress + Cloudflare WAF** en mayo de 2026 (conservando aún expuesto el sitio antiguo `/index-legacy-20260528.html`, enlaces PDF en `HTTP 404`, un módulo PQR etiquetado como `"Entorno de simulación"` y el subdominio `registropropiedad.municipiomera.gob.ec` caído sin resolución DNS), además de acceso a portales estatales (SRI Facturación Electrónica, SERCOP, BCE y Portal DPE LOTAIP).
  - **Correo electrónico fragmentado:** Coexistencia crítica entre cuentas institucionales `@municipiomera.gob.ec`, cuentas gratuitas compartidas entre decenas de servidores (`municipio_mera@hotmail.com` y `munimerahangares@gmail.com`) y correos personales (`@yahoo.com`, `@hotmail.com`, `@gmail.com`) en máximas autoridades.
- **Conectividad e inversión TI:** Enlace de fibra óptica empresarial con router/NAT básico, red LAN plana (`192.168.1.0/24`) sin VLANs y puntos Wi-Fi con clave compartida. La inversión tecnológica de octubre 2026 se limitó a hardware básico por Catálogo SERCOP (**USD 6,973.44** en PCs All-in-One e impresoras multifunción y **USD 1,615.00** en tóners; **USD 0.00** en seguridad informática).
- **Necesidades prioritarias de protección:** Asegurar la disponibilidad e integridad de las bases de recaudación, catastros y Registro de la Propiedad; proteger datos personales regulados por la **LOPDP** (nómina, CDI y Protección de Derechos); eliminar la exposición por cuentas gratuitas compartidas; y aislar los servidores frente a *ransomware* y fallas eléctricas.

#### 4.1.2 Identificación y Clasificación CID de Activos (`1.3` y `1.4`)
Se identificaron **18 activos principales** que cubren las 9 categorías de la guía, obteniendo **13 activos Críticos (72.2 %)** y **5 activos Altos (27.8 %)** *(el detalle completo obra en el Anexo 2: [`02_inventario_y_clasificacion_activos_cid.md`](../evidencias/02_inventario_y_clasificacion_activos_cid.md))*:

| ID | Categoría | Activo de Información | C | I | D | Total | Criticidad | Origen |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: | :---: | :---: |
| `ACT-01` | Bases de datos | BD Financiera, Tributaria y de Recaudación | 3 | 3 | 3 | **9** | 🔴 Crítico | 🟢🟣 |
| `ACT-02` | Bases de datos | BD Sistema SIM — Registro de la Propiedad | 3 | 3 | 3 | **9** | 🔴 Crítico | 🟢🟣 |
| `ACT-03` | Bases de datos | BD de Avalúos y Catastros Urbanos y Rurales | 2 | 3 | 3 | **8** | 🔴 Crítico | 🟢🟣 |
| `ACT-04` | Bases de datos | BD de Talento Humano y Nómina (~210 registros) | 3 | 3 | 2 | **8** | 🔴 Crítico | 🟢🟣 |
| `ACT-05` | Autenticación | Certificados y Tokens de Firma Electrónica (`.p12`) | 3 | 3 | 3 | **9** | 🔴 Crítico | 🟣 |
| `ACT-06` | Autenticación | Cuentas de Usuario y Correo (`@municipiomera.gob.ec` + gratuitos) | 3 | 3 | 2 | **8** | 🔴 Crítico | 🟢🟣 |
| `ACT-07` | Info. sensible | Expedientes Consejo Protección de Derechos (CPD) y CDI | 3 | 3 | 2 | **8** | 🔴 Crítico | 🟢🟣 |
| `ACT-08` | Info. sensible | Expedientes SERCOP, Actas Concejo y Respaldos Locales | 2 | 3 | 3 | **8** | 🔴 Crítico | 🟣 |
| `ACT-09` | Servidores | Servidores Físicos Locales (Financiero, Catastros, SIM) | 3 | 3 | 3 | **9** | 🔴 Crítico | 🟣 |
| `ACT-10` | Servidores | Servidor y BD del Gestor Documental Quipux (v2020) | 3 | 3 | 2 | **8** | 🔴 Crítico | 🟢🟣 |
| `ACT-11` | Aplicaciones web | Portal Institucional WordPress (`municipiomera.gob.ec`) + PQR | 1 | 3 | 2 | **6** | 🟠 Alto | 🟢 |
| `ACT-12` | Aplicaciones web | Portal Web Registro de la Propiedad *(inactivo por fallo DNS)* | 2 | 2 | 2 | **6** | 🟠 Alto | 🟢 |
| `ACT-13` | Equipos informáticos | Estaciones de Ventanilla / Cajas Tesorería, Rentas y Compras | 3 | 2 | 3 | **8** | 🔴 Crítico | 🟣 |
| `ACT-14` | Equipos informáticos | Estaciones Administrativas Generales e Impresoras Multifunción | 2 | 2 | 2 | **6** | 🟠 Alto | 🟢🟣 |
| `ACT-15` | Redes LAN/Wi-Fi | Red LAN Cableada Plana (`192.168.1.0/24`) y Router Borde | 2 | 3 | 3 | **8** | 🔴 Crítico | 🟣 |
| `ACT-16` | Redes LAN/Wi-Fi | Puntos de Acceso Wi-Fi Municipales (`WPA2-PSK` compartida) | 2 | 2 | 2 | **6** | 🟠 Alto | 🟣 |
| `ACT-17` | Dispositivos móviles | Laptops y Móviles en Gestión de Campo (Shell / Madre Tierra) | 2 | 2 | 2 | **6** | 🟠 Alto | 🟣 |
| `ACT-18` | Servicios en nube | Hosting Web, Cloudflare WAF/DNS y Portales Estatales (SRI/SERCOP/DPE) | 2 | 3 | 3 | **8** | 🔴 Crítico | 🟢 |

#### 4.1.3 Diagrama General del Entorno Tecnológico Inicial (`1.5`)
*(Archivo editable Draw.io disponible en [`diagrama_entorno_inicial_gad_mera.drawio`](../evidencias/diagrama_entorno_inicial_gad_mera.drawio) y análisis extendido en [`03_diagrama_general_entorno_inicial.md`](../evidencias/03_diagrama_general_entorno_inicial.md)).*

```mermaid
flowchart TB
    subgraph EXT["🌐 CIUDADANÍA Y SERVICIOS EXTERNOS / NUBE"]
        CIU["👥 Ciudadanía (Mera, Shell, Madre Tierra)<br/>Consulta Web / Pago 100% Presencial"]
        CF["🛡️ Cloudflare DNS/WAF + Hosting WordPress<br/>municipiomera.gob.ec (Legacy expuesto / PDFs 404)"]
        DNS_ERR["❌ registropropiedad.municipiomera.gob.ec<br/>(Inactivo: Fallo DNS)"]
        FREE_MAIL["📧 Correos Gratuitos Compartidos/Personales<br/>municipio_mera@hotmail.com | munimerahangares@gmail.com"]
        GOV["🏛️ Portales Estado: DPE LOTAIP | SRI | SERCOP | BCE"]
    end

    subgraph GAD["🏛️ EDIFICIO MATRIZ GAD MUNICIPAL DE MERA"]
        ISP["📡 Fibra ISP + Router/NAT Básico (Sin Firewall UTM)"]
        SW["🔀 Switch Principal — RED LAN PLANA (192.168.1.0/24 — Sin VLANs)"]

        subgraph AREAS["🏢 ÁREAS Y USUARIOS (~80 LOSEP + Ventanillas)"]
            FIN["💰 Dir. Financiera y Cajas Presenciales<br/>(1,101 trámites/mes + Firmas .p12)"]
            PLAN["🗺️ Planificación, Catastros y Obras Públicas"]
            ADM["⚙️ Administración, Talento Humano, Compras<br/>y Unidad TICs (1 Técnico)"]
            REG["📜 Registro Propiedad (SIM) y Protección Derechos"]
        end

        WIFI["📶 Wi-Fi Municipal (WPA2-PSK compartida en misma LAN)"]

        subgraph SRV["🖥️ CUARTO BÁSICO DE SERVIDORES Y BD LOCALES"]
            S1["🗄️ Servidor + BD Financiera/Recaudación/Nómina"]
            S2["🗄️ Servidor + BD Catastros y Carpetas SMB"]
            S3["🗄️ Servidor + BD Registral SIM"]
            S4["🗄️ Servidor + BD Quipux (2020) — gestordocumental"]
            BKP["💾 Respaldo Manual USB + UPS Básico (Sin 3-2-1 off-site)"]
        end
    end

    CIU -->|"HTTPS"| CF
    CIU -.->|"Error DNS"| DNS_ERR
    CIU ==>|"Pago presencial"| FIN
    CF -->|"NAT 443"| ISP
    ISP <--> SW
    SW --> GOV
    SW --> FREE_MAIL
    SW --- FIN & PLAN & ADM & REG & WIFI
    SW === S1 & S2 & S3 & S4
    S1 & S2 & S3 -.->|"Copia local"| BKP
```

---

### 4.2 Análisis de Fundamentos, Modelos y Estándares de Seguridad (`Sección 2`)

#### 4.2.1 Conceptos Básicos Aplicados al Escenario Municipal (`2.1`)
1. **Confidencialidad:** Garantizar que datos personales de contribuyentes, cuentas bancarias de nómina (`ACT-04`) y expedientes sensibles de niños y grupos vulnerables en el Consejo de Protección de Derechos y CDI (`ACT-07`) solo sean accesibles por personal autorizado, corrigiendo la declaración actual `"NO APLICA"` del Numeral 16 de LOTAIP.
2. **Integridad:** Preservar la exactitud e inalterabilidad de los avalúos prediales (`ACT-03`), saldos tributarios/certificados de no adeudar (`ACT-01`) y asientos registrales del sistema SIM (`ACT-02`), impidiendo modificaciones fraudulentas o daños por cortes eléctricos.
3. **Disponibilidad:** Mantener operativos los servidores internos y cajas durante el horario de atención presencial (`08:00–17:00`), así como restablecer los recursos web hoy afectados (`registropropiedad.municipiomera.gob.ec` y PDFs en `404`).
4. **Autenticación:** Verificar de forma unívoca la identidad de cada funcionario; actualmente se encuentra gravemente debilitada por el uso grupal de `municipio_mera@hotmail.com` y `munimerahangares@gmail.com` sin segundo factor (MFA).
5. **Autorización:** Aplicar control de acceso basado en roles (**RBAC**) y mínimo privilegio para que un operador de ventanilla o técnico administrativo solo acceda a las funciones y vistas de datos estrictamente necesarias.
6. **Trazabilidad:** Registrar en bitácoras auditable quién, cuándo y desde qué estación emitió un certificado de no adeudar, modificó un avalúo catastral o accedió a un expediente documental en Quipux.
7. **No repudio:** Asegurar mediante el uso individual y custodiado de certificados de **Firma Electrónica (`.p12` / token)** (`ACT-05`) que ningún funcionario o autoridad pueda negar la autoría legal de órdenes de pago BCE, comprobantes SRI o contratos SERCOP.
8. **Continuidad de servicios:** Capacidad del municipio para recuperar sus bases de datos críticas y mantener la atención ciudadana ante un ataque de *ransomware*, daño físico de servidor o interrupción eléctrica prolongada en Pastaza.

#### 4.2.2 Relación con Modelos, Estándares de la Industria y Normativa (`2.2`)
- **ISO/IEC 27001:2022 e ISO/IEC 27002:2022:** Proveen la estructura formal del SGSI (cláusulas 4–10) y los 93 controles agrupados en controles *Organizacionales (5)*, *de Personas (6)*, *Físicos (7)* y *Tecnológicos (8)* para subsanar la ausencia de políticas, clasificación de activos y controles técnicos en el GAD de Mera.
- **Marco de Ciberseguridad NIST CSF 2.0 (2024):** Permite diagnosticar al municipio en **Nivel de Implementación *Tier 1 (Parcial/Reactivo)*** y ordenar su evolución progresiva en seis ejes: *Govern* (política básica de correo y LOPDP), *Identify* (inventario CID), *Protect* (MFA, VLANs, RBAC), *Detect* (logs con Wazuh), *Respond* (guía básica ante incidentes) y *Recover* (respaldos 3-2-1).
- **CIS Critical Security Controls v8 — Grupo IG1:** Constituye el referente práctico central para este caso, pues define los **56 subcontroles esenciales de higiene cibernética** diseñados específicamente para organizaciones con **1 solo técnico de TI y presupuesto mínimo** (inventario, configuración segura, gestión de cuentas, parches, antimalware y recuperación de datos).
- **Normativa Ecuatoriana (EGSI-MINTEL, LOPDP y LOTAIP):** El **EGSI** traduce ISO 27001/27002 en obligación administrativa para entidades públicas; la **LOPDP** exige medidas técnicas sobre datos personales ciudadanos y laborales; y la **LOTAIP** obliga a transparentar información pública sin exponer activos reservados ni vulnerar la privacidad.

#### 4.2.3 Medidas de Seguridad Física y Lógica Aplicables al Caso (`2.3`)
1. **Control de acceso físico:** Cerradura dedicada, restricción de paso y bitácora física de ingreso al cuarto donde operan los servidores locales y el rack de comunicaciones.
2. **Protección de equipos:** Instalación de UPS dimensionado con software de apagado limpio, supresores de transientes ante tormentas eléctricas amazónicas, organización de cableado y aseguramiento físico de equipos de ventanilla.
3. **Copias de seguridad:** Transición del respaldo manual en USB local hacia una estrategia automatizada **3-2-1** (3 copias, 2 soportes distintos, 1 copia cifrada fuera del edificio o en nube económica desconectada de credenciales de dominio).
4. **Antivirus o EDR:** Estandarización de protección antimalware gestionada centralmente en las ~85 estaciones Windows (incluidos los nuevos equipos All-in-One) y bloqueo de ejecución en rutas temporales.
5. **Actualización de sistemas:** Ventana mensual programada de parches para sistemas operativos Windows/Linux, motor de base de datos, WordPress (plugins/temas) y servidor Quipux (2020).
6. **Gestión de contraseñas y MFA:** Longitud mínima de 12 caracteres, prohibición de contraseñas compartidas y habilitación obligatoria de **MFA** en correo `@municipiomera.gob.ec`, panel WordPress/Cloudflare y portales estatales.
7. **Políticas de usuarios:** Eliminación de privilegios de administrador local en estaciones administrativas/cajas, bloqueo automático de sesión por inactividad (5 min), uso exclusivo de correo institucional nominal y revocación inmediata al cesar funciones.
8. **Registro de eventos:** Activación de logs de autenticación y modificaciones en SGBD, servidores y firewall, centralizados mediante una instancia ligera open-source de **Wazuh**.
9. **Segmentación de red:** División de la red plana `192.168.1.0/24` en **VLANs separadas** (`Servidores`, `Financiero/Recaudación`, `Administrativo`, `DMZ Quipux` e `Invitados Wi-Fi`) gobernadas por listas de control de acceso (ACLs) en switch administrable y firewall open-source (`pfSense`/`OPNsense`).
10. **Cifrado de información:** Uso estricto de `HTTPS/TLS 1.2+` en aplicaciones web, cifrado AES-256 en archivos de respaldo y expedientes sensibles (CPD/Talento Humano), y BitLocker en laptops de autoridades/técnicos de campo.

#### 4.2.4 Tabla Relacional de Activos y Controles (`2.4`)
Se elaboró la matriz completa que relaciona los activos críticos del municipio con sus amenazas, vulnerabilidades, impacto y controles **ISO/IEC 27002 / CIS IG1**, documentada íntegramente en la Sección 1 del Anexo 4 ([`04_tablas_controles_y_matriz_riesgos.md`](../evidencias/04_tablas_controles_y_matriz_riesgos.md)).

---

### 4.3 Gestión del Riesgo, Amenazas y Vulnerabilidades (`Sección 3`)

#### 4.3.1 Amenazas Internas y Externas y Perfiles de Atacantes (`3.1` y `3.2`)
El análisis contextualizado al GAD Municipal de Mera evidencia que la combinación de **datos de contacto públicos por LOTAIP** con **cuentas gratuitas compartidas y red plana** multiplica la superficie de exposición frente a las **11 categorías de amenazas** (destacando *ransomware* sobre servidores locales de recaudación/SIM, *spear-phishing* y fraude BEC usando correos `@hotmail.com`/`@gmail.com`/`@yahoo.com`, movimiento lateral en LAN/Wi-Fi, pérdida de datos por cortes eléctricos, infección vía USB en ventanilla y errores de configuración web/DNS) y los **7 perfiles de atacantes** (desde el servidor interno negligente y bots automatizados que escanean WordPress/Quipux, hasta ciberdelincuentes de *ransomware* y terceros con interés ilícito en alterar catastros, certificados de no adeudar o procesos SERCOP).

#### 4.3.2 Síntesis de la Matriz Básica de Riesgos (`3.3`)

**Matriz completa (15 escenarios).** Relaciona activo, amenaza, vulnerabilidad, probabilidad (`P`, 1–5), impacto (`I`, 1–5), nivel de riesgo (`NR = P × I`) y estrategia de tratamiento. Las medidas detalladas de cada riesgo y el mapa de calor están en el Anexo 4. *Origen:* 🟢 público · 🟣 generado · 🟢🟣 mixto; `P` e `I` son juicio del analista.

| ID | Activo afectado | Amenaza | Vulnerabilidad | P | I | NR | Nivel | Estrategia y plazo | Origen |
| :-: | :--- | :--- | :--- | :-: | :-: | :-: | :---: | :--- | :---: |
| **R-01** | `ACT-01`, `ACT-09` (BD Recaudación y Servidores Locales) | Infección por *Ransomware* | Red LAN plana sin VLANs + respaldos manuales en disco USB local sin copia *off-site* inmutable. | 4 | 5 | **20** | 🔴 **Crítico** | Mitigar · 0–30 días | 🟣 |
| **R-02** | `ACT-06` (Cuentas de Correo e Identidad) | *Spear-phishing*, robo de cuenta y suplantación institucional | Uso oficial de cuentas gratuitas compartidas (`municipio_mera@hotmail.com`, `munimerahangares@gmail.com`) y correos personales sin MFA ni auditoría. | 5 | 4 | **20** | 🔴 **Crítico** | Mitigar · 0–30 días | 🟢🟣 |
| **R-03** | `ACT-15` (Red LAN Plana) y `ACT-13` (Cajas Tesorería) | Movimiento lateral de malware y captura de tráfico interno | Ausencia total de segmentación VLAN: estaciones generales, cajas de cobro, servidores y Wi-Fi comparten la subred `192.168.1.0/24`. | 4 | 4 | **16** | 🔴 **Crítico** | Mitigar · 1–3 meses | 🟣 |
| **R-04** | `ACT-05` (Tokens/Firmas Electrónicas `.p12`) y `ACT-13` | Robo o uso no autorizado de firma electrónica y accesos SRI/SERCOP/BCE | Archivos `.p12` o contraseñas guardadas en PCs con permisos de administrador local y sin bloqueo automático. | 3 | 5 | **15** | 🟠 **Alto** | Mitigar · 1–3 meses | 🟣 |
| **R-05** | `ACT-09`, `ACT-02` (Cuarto de Servidores y BD Registral SIM) | Interrupción prolongada o daño de discos por fallas eléctricas | Cuarto básico sin redundancia eléctrica dimensionada ni apagado automático ante cortes frecuentes en la provincia de Pastaza. | 4 | 4 | **16** | 🔴 **Crítico** | Mitigar · 0–30 días | 🟣 |
| **R-06** | `ACT-04`, `ACT-07` (BD Nómina y Expedientes CPD/CDI) | Exposición o fuga de datos personales sensibles (menores, salud, discapacidad) | Inexistencia de clasificación de información reservada/confidencial (`Numeral 16: NO APLICA`) y permisos amplios en carpetas compartidas. | 3 | 5 | **15** | 🟠 **Alto** | Mitigar · 1–3 meses | 🟢🟣 |
| **R-07** | `ACT-16` (Red Wi-Fi Municipal) | Acceso no autorizado e interceptación (*sniffing* / MITM) | Puntos de acceso con clave `WPA2-PSK` compartida conectada directamente a la LAN administrativa sin portal/VLAN de invitados. | 4 | 3 | **12** | 🟠 **Alto** | Mitigar · 1–3 meses | 🟣 |
| **R-08** | `ACT-10` (Servidor Gestor Documental Quipux 2020) | Explotación de vulnerabilidades web o de componentes desactualizados | Instancia Quipux desplegada en 2020 expuesta a Internet sin entorno DMZ aislado ni auditoría reciente de parches. | 3 | 4 | **12** | 🟠 **Alto** | Mitigar · 1–3 meses | 🟢🟣 |
| **R-09** | `ACT-03`, `ACT-01` (BD Catastros y Rentas) | Modificación fraudulenta o errónea de avalúos, deudas o certificados | Falta de segregación estricta de privilegios en BD y ausencia de monitoreo/alerta sobre cambios directos en tablas críticas. | 3 | 4 | **12** | 🟠 **Alto** | Mitigar · 1–3 meses | 🟣 |
| **R-10** | `ACT-11` (Portal Web WordPress `municipiomera.gob.ec`) | Ataque de fuerza bruta, inyección o *defacement* vía plugins/sitio legacy | Coexistencia de `index-legacy-20260528.html` en producción, superficie de plugins WordPress y falta de MFA verificado en administración web. | 3 | 4 | **12** | 🟠 **Alto** | Mitigar · 0–30 días | 🟢🟣 |
| **R-11** | `ACT-12` (Portal Registro de la Propiedad) y `ACT-11` (Transparencia PDFs) | Indisponibilidad de servicios informativos e incumplimiento LOTAIP | Subdominio `registropropiedad.municipiomera.gob.ec` sin resolución DNS y enlaces PDF rotos (`HTTP 404`) tras migración web de mayo 2026. | 5 | 2 | **10** | 🟠 **Alto** | Mitigar · 0–30 días | 🟢 |
| **R-12** | `ACT-09`, `ACT-15` (Infraestructura TI General — Unidad TICs) | Retraso crítico en detección y recuperación ante incidentes | Dependencia operativa de **1 único Técnico de TICs** sin procedimientos documentados, sin SIEM/logs centralizados ni respaldo de funciones. | 4 | 3 | **12** | 🟠 **Alto** | Mitigar · 3–6 meses | 🟢🟣 |
| **R-13** | `ACT-13`, `ACT-14` (Estaciones PC e Impresoras) | Infección por malware en memorias USB de usuarios o contribuyentes | Intercambio frecuente de archivos por USB para trámites presenciales sin política GPO/bloqueo ni escaneo forzado. | 4 | 3 | **12** | 🟠 **Alto** | Mitigar · 1–3 meses | 🟣 |
| **R-14** | `ACT-17` (Laptops y Móviles en Campo) | Extravío/robo de dispositivo con sesiones de correo o documentos abiertos | Técnicos y autoridades desplazándose a Shell, Madre Tierra o comisiones sin cifrado de disco (BitLocker) ni borrado remoto. | 3 | 3 | **9** | 🟡 **Moderado** | Mitigar · 3–6 meses | 🟣 |
| **R-15** | `ACT-08` (Expedientes físicos/digitales de archivo) | Deterioro o pérdida de respaldos históricos por humedad amazónica | Almacenamiento local en oficinas sin control ambiental ni índice digitalizado redundante. | 2 | 4 | **8** | 🟡 **Moderado** | Mitigar y aceptar riesgo residual · 3–6 meses | 🟣 |

**Lectura de la matriz:**
La distribución resultante de los **15 escenarios** (mapa de calor completo en [`04_tablas_controles_y_matriz_riesgos.md`](../evidencias/04_tablas_controles_y_matriz_riesgos.md)) es:
- 🔴 **4 Riesgos Críticos (`NR 16–20`):**
  - **`R-01` (`NR = 20`):** *Ransomware* sobre BD de Recaudación y servidores locales sin respaldo 3-2-1 externo.
  - **`R-02` (`NR = 20`):** *Spear-phishing* y secuestro/suplantación de cuentas debido al uso oficial de correos gratuitos compartidos (`municipio_mera@hotmail.com`, `munimerahangares@gmail.com`) y personales sin MFA.
  - **`R-03` (`NR = 16`):** Movimiento lateral y captura de tráfico hacia cajas de Tesorería por operar en una red LAN plana sin VLANs.
  - **`R-05` (`NR = 16`):** Caída prolongada o corrupción de discos en servidores y BD Registral SIM por fallas eléctricas sin protección/UPS automatizado en cuarto TIC.
- 🟠 **9 Riesgos Altos (`NR 10–15`):** Exposición de tokens `.p12` (`R-04`), fuga de datos sensibles LOPDP sin clasificación de reserva (`R-06`), Wi-Fi compartido en LAN interna (`R-07`), Quipux 2020 sin DMZ (`R-08`), falta de RBAC/auditoría en BD Catastros/Rentas (`R-09`), archivos legacy/plugins en WordPress (`R-10`), subdominio DNS caído y enlaces `404` (`R-11`), dependencia de un único Técnico TIC sin SIEM/procedimientos (`R-12`) e infecciones por USB (`R-13`).
- 🟡 **2 Riesgos Moderados (`NR 8–9`):** Extravío de equipos móviles de campo sin cifrado (`R-14`) y deterioro ambiental de archivo/respaldos físicos (`R-15`).

#### 4.3.3 Priorización Justificada del Tratamiento (`3.4`)
**Criterios de priorización.** Se ordenó por (1) nivel de riesgo `NR`; (2) impacto sobre la operación esencial (recaudación y Registro de la Propiedad); y (3) esfuerzo y costo para un solo técnico de TI, adelantando los controles de costo casi cero. Por eso `R-01` y `R-02` (`NR = 20`) se tratan en los primeros 30 días. La justificación de cada control con ISO/IEC 27001/27002, NIST CSF 2.0 y CIS IG1 está en la sección 1.1 del Anexo 4.

Atendiendo la restricción presupuestaria del municipio, la priorización descarta soluciones comerciales costosas e implementa tres fases pragmáticas:
1. **Atención Inmediata (0–30 días — *Quick Wins* de costo mínimo):** Erradicar correos gratuitos en trámites oficiales migrando a `@municipiomera.gob.ec` con **MFA** (`R-02`), automatizar respaldos cifrados **3-2-1** desconectados (`R-01`), asegurar físicamente el cuarto TIC + apagado limpio por UPS (`R-05`) y depurar DNS/archivos legacy web (`R-11`, `R-10`).
2. **Controles Preventivos Estructurales (1–3 meses):** Segmentar la red LAN y Wi-Fi en **VLANs** mediante firewall open-source (`pfSense`/`OPNsense`) (`R-03`, `R-07`), retirar administrador local y proteger tokens `.p12` (`R-04`, `R-13`), aplicar **RBAC** en SGBD (`R-09`) y clasificar/cifrar información sensible bajo **LOPDP** (`R-06`).
3. **Controles Detectivos y de Monitoreo Continuo (3–6 meses):** Desplegar **Wazuh SIEM** open-source para apoyar al único Técnico de TICs con alertas centralizadas (`R-12`, `R-08`), probar trimestralmente la restauración de respaldos y cifrar portátiles con BitLocker (`R-14`).

---

## 5. CONCLUSIONES PARCIALES

1. La caracterización pública del **GAD Municipal del Cantón Mera** al corte de octubre de 2026 demuestra empíricamente las limitaciones estructurales de los gobiernos locales pequeños: una plantilla de ~210 servidores atendida tecnológicamente por **un único Técnico de TICs**, inversión anual focalizada únicamente en hardware básico de oficina y **1,101 trámites mensuales 100 % presenciales** sin pasarela transaccional en línea, lo que convierte a los servidores locales y cajas de recaudación en el núcleo crítico de la institución (**13 de 18 activos clasificados como Críticos** bajo criterios CID).
2. La articulación conjunta de **ISO/IEC 27001:2022, ISO/IEC 27002:2022 y NIST CSF 2.0** con el estándar **CIS Controls v8 (Grupo IG1)** y el marco legal ecuatoriano (**EGSI-MINTEL, LOPDP y LOTAIP**) permite traducir exigencias normativas complejas en controles técnicos viables de higiene cibernética esencial, evitando propuestas sobredimensionadas incompatibles con el presupuesto municipal.
3. La evaluación de riesgos identificó **4 riesgos críticos (`NR 16–20`) y 9 altos (`NR 10–15`)**, evidenciando que las mayores vulnerabilidades inmediatas —el uso oficial de correos gratuitos compartidos sin MFA, la ausencia de respaldos 3-2-1 fuera de sitio y la operación sobre una red LAN plana sin VLANs— pueden mitigarse drásticamente en el corto plazo mediante controles de gobernanza y herramientas *open-source*, sentando la base técnica exacta para diseñar en las siguientes entregas una arquitectura web segura (OWASP), controles RBAC/anti-SQLi en base de datos y una simulación de red LAN/Wi-Fi segmentada.

---

## 6. BIBLIOGRAFÍA *(Norma APA 7ma. Edición)*

- Asamblea Nacional del Ecuador. (2021). *Ley Orgánica de Protección de Datos Personales (LOPDP)*. Registro Oficial Suplemento N.° 459, 26 de mayo de 2021. *(Referencia legal nacional vigente de inclusión obligatoria)*.
- Asamblea Nacional del Ecuador. (2023). *Ley Orgánica de Transparencia y Acceso a la Información Pública (LOTAIP)*. Registro Oficial Suplemento N.° 245, 7 de febrero de 2023.
- Center for Internet Security. (2023). *CIS Critical Security Controls Version 8: Implementation Groups (IG1 essential cyber hygiene guide)*. CIS Benchmarks & Controls. https://www.cisecurity.org/controls/v8
- European Union Agency for Cybersecurity [ENISA]. (2024). *ENISA threat landscape 2024: Public administration sector analysis*. Publications Office of the European Union. https://www.enisa.europa.eu/topics/cyber-threats/threats-and-trends
- Gobierno Autónomo Descentralizado Municipal del Cantón Mera. (2026a). *Matrices homologadas de Transparencia Activa LOTAIP — Periodo Octubre 2026 (Entidad N.° 969)*. Portal Nacional de Transparencia de la Defensoría del Pueblo del Ecuador. https://transparencia.dpe.gob.ec/entidades/969
- Gobierno Autónomo Descentralizado Municipal del Cantón Mera. (2026b). *Portal institucional y Sistema en Línea (SIL) del GAD Municipal del Cantón Mera*. https://municipiomera.gob.ec/
- International Organization for Standardization & International Electrotechnical Commission. (2022a). *ISO/IEC 27001:2022 Information security, cybersecurity and privacy protection — Information security management systems — Requirements*. ISO.
- International Organization for Standardization & International Electrotechnical Commission. (2022b). *ISO/IEC 27002:2022 Information security, cybersecurity and privacy protection — Information security controls*. ISO.
- International Organization for Standardization & International Electrotechnical Commission. (2022c). *ISO/IEC 27005:2022 Information security, cybersecurity and privacy protection — Guidance on managing information security risks*. ISO.
- Ministerio de Telecomunicaciones y de la Sociedad de la Información [MINTEL]. (2022). *Política Nacional de Ciberseguridad del Ecuador y lineamientos del Esquema Gubernamental de Seguridad de la Información (EGSI)*. Acuerdo Ministerial MINTEL. https://www.telecomunicaciones.gob.ec/
- National Institute of Standards and Technology [NIST]. (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29). U.S. Department of Commerce. https://doi.org/10.6028/NIST.CSWP.29
- Stallings, W., & Brown, L. (2023). *Computer security: Principles and practice* (5th ed.). Pearson Education.

---

## 7. ANEXOS

Todos los anexos técnicos y fuentes verificables de esta primera entrega se encuentran versionados en la carpeta [`evidencias/`](../evidencias/):

1. **Anexo 1 — Levantamiento Documental Público (Portal Web y LOTAIP Octubre 2026):** [01_fuentes_primarias_web_y_lotaip_oct2026.md](../evidencias/01_fuentes_primarias_web_y_lotaip_oct2026.md)
2. **Anexo 2 — Inventario General de Activos (18 activos) y Matriz de Clasificación CID:** [02_inventario_y_clasificacion_activos_cid.md](../evidencias/02_inventario_y_clasificacion_activos_cid.md)
3. **Anexo 3 — Diagrama General del Entorno Tecnológico Inicial (Mermaid + guía de lectura):** [03_diagrama_general_entorno_inicial.md](../evidencias/03_diagrama_general_entorno_inicial.md)
4. **Anexo 3B — Archivo Editable del Diagrama en Draw.io:** [diagrama_entorno_inicial_gad_mera.drawio](../evidencias/diagrama_entorno_inicial_gad_mera.drawio)
5. **Anexo 4 — Tabla Relacional de Controles (2.4), Matriz de Riesgos `5×5` (3.3) y Priorización (3.4):** [04_tablas_controles_y_matriz_riesgos.md](../evidencias/04_tablas_controles_y_matriz_riesgos.md)
5. **Anexo 5 — Registro de Procedencia de Datos (público vs. generado):** [05_registro_procedencia_datos.md](../evidencias/05_registro_procedencia_datos.md)
