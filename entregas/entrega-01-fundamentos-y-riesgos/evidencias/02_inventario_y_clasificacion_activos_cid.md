# Evidencia 02 — Inventario y Clasificación de Activos de Información (CID)
## GAD Municipal del Cantón Mera (Secciones 1.3 y 1.4 de la Guía)

> **Base documental:** Estructura real verificada en LOTAIP Octubre 2026 (`entidades/969`) y `municipiomera.gob.ec`, complementada con el modelo estándar de infraestructura interna para un GAD municipal pequeño (madurez inicial *NIST Tier 1*).

> **Convención de etiquetado de datos (obligatoria en todo el entregable):**
> 🟢 **Público verificado** — dato observado en fuente abierta (LOTAIP Oct. 2026, portal institucional).
> 🟣 **Generado** — dato **ficticio pero verosímil**, creado para completar lo que no es público (infraestructura interna, configuración, respaldos, controles). **No describe a la institución real.**
> 🟢🟣 **Mixto** — la existencia o el volumen del activo es público; su configuración interna es generada.
> Las valoraciones CID, probabilidades e impactos son **juicio del analista**, no datos de la institución. Detalle completo en [`05_registro_procedencia_datos.md`](./05_registro_procedencia_datos.md).

---

## 1. Metodología de Valoración y Clasificación CID

Siguiendo las directrices de **ISO/IEC 27001:2022**, **ISO/IEC 27002:2022** y el **Esquema Gubernamental de Seguridad de la Información (EGSI — MINTEL)** aplicable al sector público ecuatoriano, cada activo se evalúa en tres dimensiones con escala de `1` a `3`:

| Nivel | Puntaje | Confidencialidad (C) | Integridad (I) | Disponibilidad (D) |
| :--- | :---: | :--- | :--- | :--- |
| **Alto** | **3** | Datos personales protegidos (LOPDP), credenciales, firmas electrónicas, expedientes de grupos vulnerables o financieros reservados. | Alteración causa perjuicio económico/legal grave (títulos de crédito, avalúos catastrales, partidas registrales, nómina). | Interrupción detiene la recaudación presencial en ventanilla, trámites urgentes o plazos legales obligatorios. |
| **Medio** | **2** | Información administrativa interna de uso restringido a direcciones o jefaturas municipales. | Inexactitud afecta procesos internos pero es detectable y corregible administrativamente. | Caída temporal genera retrasos moderados (tolerable por horas mediante contingencia manual). |
| **Bajo** | **1** | Información pública o de transparencia activa (LOTAIP, ordenanzas, noticias, gacetas). | Errores menores de formato sin impacto jurídico ni financiero directo. | Interrupción > 24 h no detiene la atención presencial ni operaciones críticas del cantón. |

### Escala de Criticidad Global (`Suma = C + I + D`)
- 🔴 **Crítico (`8 – 9` puntos):** Activo esencial; requiere protección prioritaria e inmediata.
- 🟠 **Alto (`6 – 7` puntos):** Activo muy relevante para la operación municipal y cumplimiento normativo.
- 🟡 **Medio (`4 – 5` puntos):** Activo de soporte operativo estándar.
- 🟢 **Bajo (`3` puntos):** Activo público o auxiliar de bajo impacto.

---

## 2. Inventario General y Clasificación CID de Activos (Secciones 1.3 y 1.4)

El inventario cubre las **9 categorías obligatorias** establecidas en la sección `1.3` de la Guía de Prácticas #01, totalizando **18 activos principales**:

| ID | Categoría (Guía 1.3) | Activo de Información | Propietario / Custodio | C | I | D | Total | Criticidad | Justificación en el Escenario del GAD de Mera | Origen del dato |
| :---: | :--- | :--- | :--- | :-: | :-: | :-: | :---: | :---: | :--- | :---: |
| **ACT-01** | **Bases de datos** | **BD Financiera, Tributaria y de Recaudación** (predios, patentes, agua potable, certificados de no adeudar, contabilidad) | Dir. Financiera (Rentas / Tesorería) / Técnico TICs | 3 | 3 | 3 | **9** | 🔴 **Crítico** | Al no existir cobro online, el 100 % de la recaudación presencial (ej. 493 certificados de no adeudar y 141 patentes/mes) depende de esta base local. | 🟢🟣 |
| **ACT-02** | **Bases de datos** | **BD del Sistema SIM — Registro de la Propiedad** (inscripciones, hipotecas, gravámenes e historial de dominio) | Registro de la Propiedad / Técnico TICs | 3 | 3 | 3 | **9** | 🔴 **Crítico** | Garantiza la seguridad jurídica inmobiliaria del cantón; cualquier alteración o pérdida tiene consecuencias legales severas. | 🟢🟣 |
| **ACT-03** | **Bases de datos** | **BD de Avalúos y Catastros Urbanos y Rurales** (fichas prediales de Mera, Shell y Madre Tierra) | Dir. de Planificación (Avalúos y Catastros) | 2 | 3 | 3 | **8** | 🔴 **Crítico** | Base de cálculo del impuesto predial, alcabalas, plusvalía, IPRUS y certificados de afectación. | 🟢🟣 |
| **ACT-04** | **Bases de datos** | **BD de Talento Humano y Nómina** (~210 registros entre 80 LOSEP, ~125 Código del Trabajo y convenios) | Dir. Administrativa (Talento Humano) | 3 | 3 | 2 | **8** | 🔴 **Crítico** | Contiene datos personales, cuentas bancarias, cargas familiares y acciones afirmativas (discapacidad/pueblos indígenas) protegidos por LOPDP. | 🟢🟣 |
| **ACT-05** | **Sistemas de autenticación** | **Certificados y Tokens de Firma Electrónica (`.p12` / USB)** de Alcaldía, Financiero, Secretaría, Registro y Compras | Autoridades titulares / Tesorería / Compras Públicas | 3 | 3 | 3 | **9** | 🔴 **Crítico** | Garantizan el no repudio legal en pagos BCE/SPRYN, facturación SRI, adjudicaciones SERCOP y resoluciones municipales. | 🟣 |
| **ACT-06** | **Sistemas de autenticación** | **Cuentas de Usuario y Buzones de Correo** (`@municipiomera.gob.ec` + cuentas gratuitas `hotmail`/`gmail`/`yahoo`) | Unidad TICs / Funcionarios usuarios | 3 | 3 | 2 | **8** | 🔴 **Crítico** | Vector crítico actual: el uso compartido de `municipio_mera@hotmail.com` y `munimerahangares@gmail.com` impide trazabilidad individual y facilita suplantación. | 🟢🟣 |
| **ACT-07** | **Información sensible** | **Expedientes Sociales y de Protección de Derechos** (CPD, CCPDM, beneficiarios CDI y Adulto Mayor) | Consejo Protección de Derechos / Desarrollo Local | 3 | 3 | 2 | **8** | 🔴 **Crítico** | Datos sensibles de niños, niñas, adolescentes, adultos mayores y casos de vulneración de derechos (máxima protección bajo LOPDP). | 🟢🟣 |
| **ACT-08** | **Información sensible** | **Documentación Precontractual, Contratos y Respaldos Locales** (expedientes SERCOP, actas del Concejo, copias en discos externos) | Compras Públicas / Secretaría General / TICs | 2 | 3 | 3 | **8** | 🔴 **Crítico** | Evidencia legal auditada por Contraloría; actualmente vulnerable por respaldos manuales sin copia *off-site* inmutable. | 🟣 |
| **ACT-09** | **Servidores** | **Servidores Físicos Locales (On-Premise)** (alojan sistema financiero/recaudación, catastros, archivos compartidos y SIM) | Dirección Administrativa (Unidad TICs) | 3 | 3 | 3 | **9** | 🔴 **Crítico** | Punto único de fallo en un cuarto de comunicaciones básico expuesto a cortes eléctricos amazónicos y sin alta disponibilidad. | 🟣 |
| **ACT-10** | **Servidores** | **Servidor de Aplicaciones y BD del Gestor Documental (Quipux)** (`gestordocumental.municipiomera.gob.ec`) | Unidad TICs / Secretaría General | 3 | 3 | 2 | **8** | 🔴 **Crítico** | Plataforma en operación desde 2020 que centraliza memorandos, oficios y trámites internos del municipio. | 🟢🟣 |
| **ACT-11** | **Aplicaciones web** | **Portal Web Institucional (`municipiomera.gob.ec`) y Módulo PQR** (WordPress migrado en mayo 2026 + sitio legacy expuesto) | Comunicación Social / Unidad TICs | 1 | 3 | 2 | **6** | 🟠 **Alto** | Imagen pública oficial y canal de quejas/transparencia; una desfiguración (*defacement*) o enlace roto (404) afecta la confianza ciudadana y LOTAIP. | 🟢 |
| **ACT-12** | **Aplicaciones web** | **Portal Web del Registro de la Propiedad (`registropropiedad.municipiomera.gob.ec`)** | Registro de la Propiedad / Unidad TICs | 2 | 2 | 2 | **6** | 🟠 **Alto** | Actualmente fuera de servicio por fallo de resolución DNS, obligando al trámite 100 % presencial en oficina. | 🟢 |
| **ACT-13** | **Equipos informáticos** | **Estaciones de Trabajo de Ventanilla y Áreas Críticas** (cajas de Tesorería, Rentas, Catastros, Contabilidad y Compras Públicas) | Funcionarios asignados / Activos Fijos y TICs | 3 | 2 | 3 | **8** | 🔴 **Crítico** | Equipos Windows desde donde se cobra en efectivo/transferencia, se emiten certificados de no adeudar y se accede al SRI/SERCOP/BCE. | 🟣 |
| **ACT-14** | **Equipos informáticos** | **Estaciones Administrativas Generales e Impresoras Multifunción** (incluye nuevos equipos All-in-One adquiridos en oct-2026) | Unidades Administrativas / Activos Fijos | 2 | 2 | 2 | **6** | 🟠 **Alto** | ~80–90 puestos administrativos e impresoras en red que procesan formularios físicos para los >1,100 trámites mensuales. | 🟢🟣 |
| **ACT-15** | **Redes LAN e inalámbricas** | **Infraestructura de Red LAN Cableada y Equipos de Borde** (router ISP, switches no segmentados, cableado estructurado) | Unidad TICs | 2 | 3 | 3 | **8** | 🔴 **Crítico** | Columna vertebral de los servicios internos; al operar como red plana sin VLANs, un equipo infectado compromete servidores y cajas. | 🟣 |
| **ACT-16** | **Redes LAN e inalámbricas** | **Red Inalámbrica Municipal (Puntos de Acceso Wi-Fi)** en edificio matriz y dependencias | Unidad TICs | 2 | 2 | 2 | **6** | 🟠 **Alto** | Red con cifrado WPA2-PSK y clave compartida sin separación efectiva entre móviles de funcionarios, visitantes e infraestructura LAN. | 🟣 |
| **ACT-17** | **Dispositivos móviles** | **Laptops y Teléfonos Móviles usados en Gestión Municipal** (Alcaldía, técnicos de campo Obras Públicas/Catastros/Comisaría) | Autoridades y Técnicos de Campo | 2 | 2 | 2 | **6** | 🟠 **Alto** | Usados fuera del perímetro municipal (inspecciones en Shell y Madre Tierra) con acceso a correos personales/institucionales y mensajería. | 🟣 |
| **ACT-18** | **Servicios en la nube** | **Servicios Cloud y Plataformas Estatales Externas** (Hosting web, Cloudflare WAF/DNS, Portal DPE LOTAIP, SRI, SERCOP) | Proveedores externos / Unidad TICs / Financiero | 2 | 3 | 3 | **8** | 🔴 **Crítico** | Dependencia externa crítica para facturación electrónica SRI, compras públicas, cumplimiento LOTAIP y resolución DNS del dominio `.gob.ec`. | 🟢 |

---

## 3. Resumen Ejecutivo de la Clasificación

| Nivel de Criticidad | Rango CID | Cantidad de Activos | Porcentaje | Observación Estratégica |
| :--- | :---: | :---: | :---: | :--- |
| 🔴 **Crítico** | `8 – 9` | **13** | **72.2 %** | Concentrados en bases de datos locales, servidores *on-premise*, firmas electrónicas, identidad/correo, red LAN y cajas de recaudación presencial. |
| 🟠 **Alto** | `6 – 7` | **5** | **27.8 %** | Portales web públicos, estaciones administrativas generales, red Wi-Fi y dispositivos móviles de campo. |
| 🟡 **Medio / 🟢 Bajo** | `3 – 5` | **0** | **0.0 %** | Los activos secundarios o puramente impresos quedan subsumidos dentro de las estaciones y repositorios públicos. |
| **TOTAL** | — | **18** | **100 %** | Cobertura completa de las **9 categorías** exigidas en la Sección 1.3 de la guía. |
