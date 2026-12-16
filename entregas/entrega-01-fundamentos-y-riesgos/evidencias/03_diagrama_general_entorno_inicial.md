# Evidencia 03 — Diagrama General del Entorno Tecnológico Inicial
## GAD Municipal del Cantón Mera (Sección 1.5 de la Guía)

> **Propósito:** Representar gráficamente la arquitectura tecnológica inicial del **GAD Municipal del Cantón Mera** combinando la infraestructura pública verificada (`municipiomera.gob.ec`, Quipux, DNS y plataformas estatales) con el escenario interno realista de un municipio pequeño (red LAN plana sin VLANs, Wi-Fi compartido, atención presencial en ventanilla y cuarto básico de servidores).
> **Archivo editable para Draw.io incluido:** [diagrama_entorno_inicial_gad_mera.drawio](./diagrama_entorno_inicial_gad_mera.drawio)

> **Leyenda de procedencia de los elementos del diagrama** *(ver [`05_registro_procedencia_datos.md`](./05_registro_procedencia_datos.md))*
>
> | Elemento del diagrama | Origen |
> | :--- | :---: |
> | Ciudadanía, portal WordPress + Cloudflare, sitio legacy, PDF en 404, subdominio sin DNS, portales del Estado, correos gratuitos compartidos, Quipux 2020, áreas orgánicas, 1 Técnico de TICs, trámites presenciales | 🟢 público |
> | Router/NAT sin firewall UTM, switch y **red plana `192.168.1.0/24`**, Wi-Fi `WPA2-PSK` compartida, cuarto de servidores, servidores y BD locales, respaldo manual en USB, UPS básico | 🟣 **generado** |
>
> *Este diagrama es un **modelo académico**: la parte interna (🟣) es ficticia pero verosímil y **no representa la red real** del municipio.*

---

## 1. Diagrama General de Arquitectura Inicial (Renderizado Nativo Mermaid)

Este diagrama incluye todos los componentes requeridos por el apartado `1.5` de la guía: **usuarios (internos y ciudadanos), áreas municipales, red LAN, red inalámbrica, servidores, bases de datos, aplicaciones web, conexión a internet, controles básicos existentes y brechas de seguridad detectadas**.

```mermaid
flowchart TB
    %% Actores externos
    subgraph EXT["🌐 USUARIOS EXTERNOS E INTERNET"]
        CIU["👥 Ciudadanía y Contribuyentes<br/>(Mera, Shell y Madre Tierra)<br/>Solo consulta web / Trámite presencial"]
        PROV["🏢 Proveedores y Contratistas"]
        TEC_CAMPO["📱 Técnicos de Campo y Autoridades<br/>(Dispositivos móviles / Laptops)"]
    end

    %% Nube y Servicios Externos
    subgraph CLOUD["☁️ SERVICIOS EXTERNOS, NUBE Y ESTADO"]
        CF["🛡️ Cloudflare DNS / WAF Básico<br/>(HTTPS / TLS Público)"]
        WP["🌐 Hosting Externo: Portal Web<br/>municipiomera.gob.ec (WordPress 2026)<br/>⚠️ Sitio legacy expuesto + PDFs 404<br/>⚠️ PQR en 'Entorno de simulación'"]
        DNS_ERR["❌ Subdominio Caído (Sin DNS)<br/>registropropiedad.municipiomera.gob.ec"]
        FREE_MAIL["📧 Proveedores Correo Gratuito<br/>⚠️ municipio_mera@hotmail.com<br/>⚠️ munimerahangares@gmail.com<br/>⚠️ Cuentas personales Yahoo/Gmail"]
        GOV["🏛️ Plataformas Estatales Externas<br/>DPE LOTAIP (Entidad 969) | SRI Facturación<br/>SERCOP Compras | BCE Pagos"]
    end

    %% Perímetro Municipal
    subgraph GAD["🏛️ EDIFICIO MATRIZ GAD MUNICIPAL DEL CANTÓN MERA (Mera, Pastaza)"]
        ISP["📡 Enlace Fibra Óptica ISP<br/>Router / NAT Perimetral Básico<br/>(Sin Firewall UTM/IDS dedicado)"]

        SW_CORE["🔀 Switch Principal No Segmentado<br/>⚠️ RED LAN PLANA (192.168.1.0/24 — Sin VLANs)"]

        %% Áreas y Usuarios Internos
        subgraph AREAS["🏢 ÁREAS MUNICIPALES Y USUARIOS INTERNOS (~80 LOSEP / Estaciones PC + Impresoras)"]
            FIN["💰 Dir. Financiera (Tesorería, Rentas, Contabilidad)<br/>Cajas de Recaudación Presencial (1,101 trámites/mes)<br/>Tokens Firma Electrónica (.p12)"]
            PLAN["🗺️ Dir. Planificación y Obras Públicas<br/>Avalúos y Catastros, Control Urbano,<br/>Agua Potable y Gestión Ambiental"]
            ADM["⚙️ Dir. Administrativa, Alcaldía y Secretaría<br/>Talento Humano, Compras Públicas,<br/>👨‍💻 Unidad TICs (1 solo Técnico)"]
            REG["📜 Órganos Adscritos / Especializados<br/>Registro de la Propiedad (Usuarios SIM)<br/>Consejo Protección de Derechos (CPD) / CDI"]
        end

        %% Red Inalámbrica
        subgraph WIFI["📶 RED INALÁMBRICA MUNICIPAL"]
            AP["📡 Puntos de Acceso Wi-Fi (SOHO)<br/>⚠️ WPA2-PSK con contraseña compartida<br/>⚠️ Sin VLAN separada de invitados"]
            MOV["📱 Móviles de Funcionarios y Visitantes<br/>Conectados al mismo segmento LAN"]
        end

        %% Cuarto de Servidores Local
        subgraph SRV["🖥️ CUARTO BÁSICO DE COMUNICACIONES Y SERVIDORES (On-Premise)"]
            SRV_FIN["🗄️ Servidor Financiero y Tributario<br/>App Local de Rentas / Recaudación / Nómina"]
            DB_FIN[("🛢️ BD Tributaria, Recaudación<br/>y Nómina (Datos LOPDP)")]

            SRV_CAT["🗄️ Servidor de Catastros y Archivos<br/>Carpetas Compartidas SMB"]
            DB_CAT[("🛢️ BD Catastral Urbana/Rural<br/>y Expedientes Administrativos")]

            SRV_REG["🗄️ Servidor Registro Propiedad<br/>Sistema Interno SIM"]
            DB_REG[("🛢️ BD Registral SIM<br/>(Inscripciones y Gravámenes)")]

            SRV_QPX["🗄️ Servidor Gestor Documental<br/>gestordocumental.municipiomera.gob.ec<br/>(Quipux v2020 publicado por NAT)"]
            DB_QPX[("🛢️ BD PostgreSQL<br/>Quipux Documental")]

            BKP["💾 Respaldos Manuales en Disco USB<br/>⚠️ Sin copia 3-2-1 fuera de sitio<br/>⚠️ UPS básico / Riesgo eléctrico"]
        end
    end

    %% Relaciones Externas
    CIU -->|"HTTPS (443)"| CF
    CIU -.->|"Fallo DNS"| DNS_ERR
    CIU ==>|"Desplazamiento físico obligatorio<br/>(Sin pagos en línea)"| FIN
    PROV -->|"HTTPS"| CF
    CF --> WP
    CF -->|"NAT Puerto 443"| ISP
    TEC_CAMPO -->|"Sin VPN corporativa"| FREE_MAIL
    TEC_CAMPO -->|"HTTPS"| ISP

    %% Salida desde LAN a Internet
    ISP <--> SW_CORE
    SW_CORE -->|"Consultas / Cargas oficiales"| GOV
    SW_CORE -->|"Uso masivo sin control DLP/MFA"| FREE_MAIL

    %% Conexiones LAN Plana
    SW_CORE --- FIN
    SW_CORE --- PLAN
    SW_CORE --- ADM
    SW_CORE --- REG
    SW_CORE --- AP
    AP --- MOV

    %% Acceso a Servidores Locales (Sin Firewall Interno)
    SW_CORE === SRV_FIN
    SW_CORE === SRV_CAT
    SW_CORE === SRV_REG
    SW_CORE === SRV_QPX

    SRV_FIN --- DB_FIN
    SRV_CAT --- DB_CAT
    SRV_REG --- DB_REG
    SRV_QPX --- DB_QPX

    SRV_FIN -.->|"Copia manual"| BKP
    SRV_CAT -.->|"Copia manual"| BKP
    SRV_REG -.->|"Copia manual"| BKP
```

---

## 2. Lectura Técnica del Diagrama Inicial (Estado Actual vs. Controles Requeridos)

| Capa Arquitectónica | Elementos Existentes (Base Operativa) | Debilidades Críticas Visibles en el Diseño Inicial | Controles Propuestos para las Siguientes Fases |
| :--- | :--- | :--- | :--- |
| **Perímetro e Internet** | Enlace de fibra óptica, router ISP con NAT y Cloudflare delante del WordPress externo. | Sin firewall NGFW/UTM dedicado ni IDS/IPS local; publicación directa por NAT del servidor Quipux (2020); subdominio `registropropiedad` sin registro DNS válido. | Implementar firewall perimetral (ej. pfSense/OPNsense), DMZ aislada para servicios publicados, VPN WireGuard/IPsec para acceso remoto y corrección DNS. |
| **Red LAN y Wi-Fi** | Switch central, cableado estructurado básico y APs Wi-Fi operativos en el edificio municipal. | **Red plana (`192.168.1.0/24`)**: las cajas de Tesorería, PCs administrativas, servidores y móviles conectados al Wi-Fi comparten dominio de difusión. | Segmentación mediante **VLANs** (`VLAN 10 Servidores`, `VLAN 20 Financiero/Cajas`, `VLAN 30 Administración`, `VLAN 40 DMZ`, `VLAN 99 Invitados Wi-Fi`) + ACLs y WPA2/WPA3 separado. |
| **Servidores y Bases de Datos** | Servidores locales para Rentas/Tesorería, Catastros, SIM Registro de la Propiedad y Quipux. | Cuarto de equipos sin estándar físico de centro de datos, sin monitoreo SIEM/logs, motores SGBD sin auditoría fina y respaldos manuales en disco USB local. | Control de acceso físico + UPS dimensionado, endurecimiento (*hardening*) de SGBD con mínimo privilegio (RBAC), monitoreo con **Wazuh** y respaldos automatizados **3-2-1**. |
| **Aplicaciones e Identidad** | Portal WordPress (2026), Quipux (2020), tokens de firma electrónica `.p12` y dominio `@municipiomera.gob.ec`. | Sin cobro predial en línea; coexistencia de cuentas gratuitas compartidas (`hotmail`/`gmail`/`yahoo`) sin MFA ni trazabilidad individual; sitio legacy aún accesible. | Estandarización 100 % en `@municipiomera.gob.ec` con **MFA**, retiro de archivos legacy/404 y diseño de arquitectura web segura bajo **OWASP** (Entrega 02). |

---

## 3. Cómo Abrir o Exportar el Archivo Draw.io Incluido

Junto a este documento se encuentra el archivo vectorial editable **[diagrama_entorno_inicial_gad_mera.drawio](./diagrama_entorno_inicial_gad_mera.drawio)**:
1. Abre https://app.diagrams.net/ (Draw.io) o la extensión **Draw.io Integration** dentro de tu editor.
2. Selecciona **Archivo → Abrir desde → Dispositivo** y elige `diagrama_entorno_inicial_gad_mera.drawio`.
3. Puedes exportarlo en un clic como **PNG / SVG / PDF** (`Archivo → Exportar como`) para adjuntarlo en alta resolución si se requiere versión Word/PDF del informe UEA.
