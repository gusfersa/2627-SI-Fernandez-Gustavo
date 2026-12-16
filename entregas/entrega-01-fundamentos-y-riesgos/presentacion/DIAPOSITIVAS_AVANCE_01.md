---
marp: true
theme: default
paginate: true
size: 16:9
header: "UEA · Seguridad Informática (UEA-L-UFPTI-015) · Entregable No. 1"
footer: "Caso de Estudio: GAD Municipal del Cantón Mera (Pastaza) · Gustavo Fernández"
style: |
  section {
    font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
    font-size: 24px;
    padding: 48px 60px;
  }
  h1 {
    color: #0f172a;
    font-size: 40px;
  }
  h2 {
    color: #1e3a8a;
    font-size: 32px;
    border-bottom: 3px solid #2563eb;
    padding-bottom: 8px;
  }
  table {
    font-size: 19px;
    width: 100%;
  }
  blockquote {
    background: #eff6ff;
    border-left: 5px solid #2563eb;
    padding: 10px 18px;
    font-size: 21px;
  }
---

<!-- _paginate: false -->
<!-- _header: "" -->

# Esquema Integral de Seguridad Informática
## Entregable No. 1: Entorno Organizacional, Estándares y Gestión de Riesgos

**Caso de Estudio:** Gobierno Autónomo Descentralizado Municipal del Cantón Mera *(Pastaza, Ecuador)*
**Asignatura:** Seguridad Informática (`UEA-L-UFPTI-015`) — Guía de Prácticas #01
**Carrera:** Ingeniería en Telecomunicaciones e Informática — **Universidad Estatal Amazónica**
**Autor:** Gustavo Fernández · **Corte Documental:** Octubre – Diciembre 2026

---

## 1. Contexto Institucional y Delimitación Ética

- **Entidad seleccionada:** GAD Municipal del Cantón Mera (`RUC 1660000330001` · Entidad DPE `#969`).
- **Cobertura territorial:** Parroquias **Mera** (matriz), **Shell** y **Madre Tierra**.
- **Fuentes primarias reales (100 % lectura pública pasiva):**
  - Portal Nacional de Transparencia DPE (**LOTAIP — Octubre 2026**, 25 numerales verificados).
  - Portal institucional `https://municipiomera.gob.ec/` y módulo `/sil/`.
- **Principio ético y escenario de modelado:**
  - **Cero escaneo intrusivo** sobre infraestructura real del municipio.
  - Componentes internos no públicos: **datos generados** (ficticios verosímiles y etiquetados 🟣) bajo la **realidad estándar de municipios pequeños** con bajo presupuesto TI (*NIST CSF Tier 1 — Parcial/Reactivo*). Lo público se etiqueta 🟢.

---

## 2. Radiografía Real de un Municipio Pequeño (LOTAIP Oct. 2026)

| Indicador Verificado | Dato Oficial Octubre 2026 | Implicación en Ciberseguridad |
| :--- | :--- | :--- |
| **Estructura y Personal** | **40 unidades** · **~210 personas** *(80 LOSEP + ~125 Código Trabajo/CDI)* | ~85 usuarios diarios de PC sin cultura formal ni capacitación en seguridad. |
| **Capacidad Humana de TI** | **1 único Técnico de TICs** (bajo la Dirección Administrativa) | Sin CISO ni equipo de seguridad; una sola persona atiende todo el soporte municipal. |
| **Trámites y Recaudación** | **25 trámites · 1,101 atenciones/mes** *(493 certificados de no adeudar)* | **0 % pagos o trámites en línea** (`"INFORMACION NO DISPONIBLE"`): operación crítica concentrada en ventanilla. |
| **Inversión TI Reciente** | **USD 8,588.44** en PCs All-in-One, impresoras y tóners (SERCOP) | **USD 0.00** registrados en ciberseguridad, licencias de protección o respaldos cloud. |

---

## 3. Brechas Públicas de Gobernanza e Infraestructura Digital

1. **Fragmentación crítica de correo electrónico e identidad (`Numerales 2, 3 y 14`):**
   - Cuenta gratuita **`municipio_mera@hotmail.com`** usada como correo oficial y compartida por decenas de funcionarios (Recaudación, Compras Públicas, Catastro, Jurídico).
   - Cuenta grupal **`munimerahangares@gmail.com`** en Obras Públicas y correos personales (`@yahoo.com`, `@hotmail.com`, `@gmail.com`) en máximas autoridades.
2. **Superficie web en transición incompleta (`municipiomera.gob.ec`):**
   - Migración a WordPress + Cloudflare (mayo 2026), pero manteniendo expuesto el sitio antiguo (`index-legacy-20260528.html`) y múltiples enlaces PDF LOTAIP en **`HTTP 404`**.
   - Subdominio **`registropropiedad.municipiomera.gob.ec` caído** (*sin resolución DNS*).
   - Gestor Documental **Quipux (v2020)** activo y formulario PQR en *"Entorno de simulación"*.
3. **Sin clasificación de reserva (`Numeral 16`):** Declarado como **`"NO APLICA"`** pese a custodiar datos personales regulados por la **LOPDP**.

---

## 4. Inventario y Clasificación CID de Activos (Secciones 1.3 y 1.4)

Se evaluaron **18 activos principales** en las 9 categorías de la guía (escala `C + I + D` de 3 a 9):
- 🔴 **13 Activos Críticos (72.2 %)** · 🟠 **5 Activos Altos (27.8 %)**

| ID | Activos Núcleo (Máxima Criticidad `8/9` y `9/9`) | C | I | D | Total |
| :-: | :--- | :-: | :-: | :-: | :-: |
| `ACT-01` | **BD Financiera, Tributaria y de Recaudación** *(sostiene ventanillas)* | 3 | 3 | 3 | **9** |
| `ACT-02` | **BD Sistema SIM — Registro de la Propiedad** *(seguridad jurídica)* | 3 | 3 | 3 | **9** |
| `ACT-05` | **Certificados y Tokens de Firma Electrónica (`.p12`)** *(SRI/SERCOP/BCE)* | 3 | 3 | 3 | **9** |
| `ACT-09` | **Servidores Físicos Locales (On-Premise)** *(punto único de fallo)* | 3 | 3 | 3 | **9** |
| `ACT-03/04/07` | **BD Catastros, BD Nómina y Expedientes Protección de Derechos (LOPDP)** | 3 | 3 | 2 | **8** |
| `ACT-06/15` | **Cuentas de Correo/Identidad y Red LAN Plana (`192.168.1.0/24`)** | 3 | 3 | 2 | **8** |

---

## 5. Arquitectura Tecnológica Inicial (Sección 1.5)

> *(Apoyar esta lámina proyectando el diagrama `diagrama_entorno_inicial_gad_mera.drawio`)*

- **Nube / Exterior:** Cloudflare WAF + Hosting WordPress (`municipiomera.gob.ec`), subdominio `registropropiedad` sin DNS, portales SRI/SERCOP/DPE y dependencia de correos gratuitos externos.
- **Perímetro:** Enlace de fibra óptica con router/NAT básico del ISP (sin firewall UTM/IDS dedicado) y publicación directa del servidor **Quipux (2020)**.
- **Red Interna:** **Red LAN plana (`192.168.1.0/24` sin VLANs)** donde convergen cajas de Tesorería, estaciones administrativas, impresoras, servidores y puntos **Wi-Fi con clave `WPA2-PSK` compartida**.
- **Cuarto de Servidores:** Básico, expuesto a cortes eléctricos amazónicos y con **respaldos manuales en disco USB local** (sin esquema 3-2-1 fuera de sitio).

---

## 6. Fundamentos y Estándares de la Industria (Sección 2)

Articulación de estándares adaptada a un gobierno local con recursos limitados:

- **ISO/IEC 27001:2022 e ISO/IEC 27002:2022:** Estructura del SGSI y controles físicos/lógicos (control de acceso RBAC, criptografía, respaldos, logs y seguridad de redes).
- **NIST Cybersecurity Framework (CSF) 2.0 (2024):** Diagnóstico actual en **Tier 1 (Parcial/Reactivo)** y ruta sobre *Govern, Identify, Protect, Detect, Respond, Recover*.
- **CIS Critical Security Controls v8 — Grupo `IG1`:** Estándar industrial clave de **Higiene Cibernética Esencial** diseñado para entidades con **1 solo técnico TI y bajo presupuesto**.
- **Marco Legal Ecuatoriano:**
  - **EGSI (MINTEL):** Obligatoriedad de controles ISO 27000 en el sector público.
  - **LOPDP (2021):** Protección legal de datos ciudadanos, nómina y menores (CDI/CPD).
  - **LOTAIP (2023):** Equilibrio entre transparencia activa e información confidencial.

---

## 7. Evaluación y Matriz de Riesgos `5 × 5` (Sección 3)

De **15 escenarios de riesgo** evaluados (`NR = Probabilidad × Impacto`):
**4 Críticos (`16–20`)** · **9 Altos (`10–15`)** · **2 Moderados (`8–9`)**

| ID | Riesgos Críticos Prioritarios (`NR ≥ 16`) | P | I | NR | Impacto Principal |
| :-: | :--- | :-: | :-: | :-: | :--- |
| **R-01** | **Ransomware** en BD Recaudación y servidores sin backup 3-2-1 externo | 4 | 5 | 🔴 **20** | Paralización total de cobros y trámites presenciales. |
| **R-02** | **Spear-phishing / secuestro** en cuentas gratuitas compartidas sin MFA | 5 | 4 | 🔴 **20** | Suplantación oficial, fraude BEC y cero trazabilidad. |
| **R-03** | **Movimiento lateral y sniffing** en Red LAN plana sin VLANs | 4 | 4 | 🔴 **16** | Compromiso directo de cajas de Tesorería y servidores. |
| **R-05** | **Fallas eléctricas / daño físico** en cuarto básico de servidores y BD SIM | 4 | 4 | 🔴 **16** | Corrupción de bases tributarias y registrales. |

*(Riesgos Altos destacados: `R-04` Tokens `.p12` [15], `R-06` Fuga datos LOPDP [15], `R-07` Wi-Fi compartido [12], `R-08` Quipux sin DMZ [12], `R-09` Falta RBAC en BD [12], `R-11` DNS caído/404 [10]).*

---

## 8. Plan de Tratamiento Viable para Bajo Presupuesto (Sección 3.4)

Estrategia basada en **CIS IG1** y software *open-source* ejecutable por 1 Técnico de TICs:

1. **Fase Inmediata (0 – 30 días · *Quick Wins* de costo mínimo):**
   - Eliminar correos gratuitos compartidos → migrar 100 % a `@municipiomera.gob.ec` con **MFA** + `SPF/DKIM/DMARC` (`R-02`).
   - Automatizar **respaldos cifrados 3-2-1** con copia desconectada/*off-site* (`R-01`).
   - Cerradura/bitácora en cuarto TIC + apagado limpio con UPS (`R-05`) y corrección DNS / retiro de sitio legacy (`R-11`, `R-10`).
2. **Corto Plazo (1 – 3 meses · Controles Preventivos Estructurales):**
   - Segmentación **VLANs** (Servidores, Cajas, Admin, DMZ, Wi-Fi Invitados) con firewall **pfSense / OPNsense** (`R-03`, `R-07`).
   - Retiro de admin local en PCs, custodia individual de firmas `.p12` (`R-04`), roles **RBAC** en BD (`R-09`) y clasificación **LOPDP** (`R-06`).
3. **Mediano Plazo (3 – 6 meses · Monitoreo y Resiliencia):**
   - Monitoreo centralizado de logs con **Wazuh SIEM** (*open-source*) (`R-12`) y pruebas trimestrales de restauración.

---

## 9. Conclusiones y Proyección Incremental

- **Diagnóstico realista y ético:** Sin realizar ningún escaneo intrusivo, las fuentes públicas LOTAIP (Octubre 2026) confirmaron las brechas típicas de los municipios pequeños: **1 técnico TI**, **trámites 100 % presenciales**, **cuentas gratuitas compartidas** y **alta concentración de riesgo local** (72.2 % de activos críticos).
- **Seguridad viable:** Combinar **ISO 27001/27002 + NIST CSF 2.0 + CIS Controls IG1 + EGSI/LOPDP** permite proteger la operación municipal con controles de alto impacto y mínima inversión.
- **Conexión con las siguientes entregas del proyecto:**
  - ➡️ **Entrega 02 (Seguridad Web):** Diseño seguro bajo **OWASP** de un prototipo/módulo web municipal (consulta tributaria / trámites) en laboratorio local.
  - ➡️ **Entrega 03 (Seguridad en BD):** Implementación práctica de **RBAC, mínimo privilegio, respaldos y prevención SQLi** sobre el modelo de datos municipal.
  - ➡️ **Entrega 04 (Redes y Propuesta Final):** Simulación de **VLANs, firewall, Wi-Fi segura, Wireshark/Wazuh** y arquitectura integral definitiva.
