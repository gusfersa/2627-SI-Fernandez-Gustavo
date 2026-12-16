# Evidencia 05 — Registro de Procedencia de Datos (Público vs. Generado)
## GAD Municipal del Cantón Mera · Entrega 01

> **Para qué sirve este documento:** el caso usa una institución real (el GAD Municipal del Cantón Mera) con **datos públicos verificables** y, donde no existe información pública, con **datos generados**: ficticios pero verosímiles, construidos para un escenario académico de municipio pequeño. Este registro permite al lector saber **en todo momento qué es real y qué fue generado**.
>
> **Aviso:** los datos 🟣 **generados** **no describen** la infraestructura, las configuraciones ni las prácticas reales de la institución. No se ejecutó ningún escaneo, prueba ni acceso sobre sistemas reales.

## 1. Convención de etiquetas

| Etiqueta | Significado | Cómo se usa |
| :---: | :--- | :--- |
| 🟢 | **Público verificado** | Observado en fuente abierta (LOTAIP octubre 2026 o portal institucional), por lectura pasiva. Se cita la fuente. |
| 🟣 | **Generado** | Dato ficticio verosímil, creado para completar lo que no es público. Se redactó según la realidad típica de un municipio pequeño (*NIST CSF Tier 1*). |
| 🟢🟣 | **Mixto** | Existencia o volumen público; configuración interna generada. |
| ⚪ | **Juicio del analista** | Valoraciones CID, probabilidad (P), impacto (I) y nivel de riesgo. Son criterios fundamentados, no datos de la institución. |

## 2. Datos públicos verificados 🟢

| Dato usado en el entregable | Valor | Fuente |
| :--- | :--- | :--- |
| Unidades orgánicas | 40 registros orgánicos + 4 entidades adscritas | LOTAIP Numeral 1.1 |
| Personal total | ~210 personas (80 régimen LOSEP, ~125 Código del Trabajo y convenios) | LOTAIP Numerales 2 y 3 |
| Capacidad de TI | 1 único puesto de Técnico de TICs, bajo la Dirección Administrativa | LOTAIP Numeral 2 |
| Trámites | 25 trámites; 1,101 atenciones en el mes (493 certificados de no adeudar, 141 patentes, 81 actualizaciones catastrales) | LOTAIP Numerales 5–22 |
| Servicios en línea | Ninguno: «INFORMACIÓN NO DISPONIBLE» | LOTAIP Numerales 5–22 |
| Inversión TI del periodo | USD 8,588.44 (USD 6,973.44 en equipos All-in-One e impresoras; USD 1,615.00 en tóners); sin rubro de seguridad | LOTAIP Numeral 8 |
| Información reservada | Declarada «NO APLICA» | LOTAIP Numeral 16 |
| Correo oficial | Uso de cuentas gratuitas compartidas junto a cuentas institucionales | LOTAIP Numerales 2, 3 y 14 |
| Portal web | WordPress con Cloudflare (migración de mayo 2026); sitio anterior aún accesible; algunos PDF LOTAIP devuelven HTTP 404 | Observación pasiva de `municipiomera.gob.ec` |
| Subdominio del Registro de la Propiedad | Sin resolución DNS | Observación pasiva |
| Gestor documental | Quipux, instalación de 2020 | Portal institucional |
| Cobertura | Parroquias Mera, Shell y Madre Tierra | Portal institucional |

## 3. Datos generados 🟣

| Dato generado | Valor del escenario | Razón de plausibilidad |
| :--- | :--- | :--- |
| Topología LAN | Red plana `192.168.1.0/24`, sin VLANs | Configuración de fábrica habitual en municipios pequeños |
| Seguridad perimetral | Router/NAT del ISP, sin firewall UTM ni IDS | Coherente con USD 0 en seguridad (dato público) |
| Wi-Fi | `WPA2-PSK` con clave compartida, en la misma LAN | Práctica común sin segmentación |
| Respaldos | Copia manual en disco USB local, sin copia fuera de sitio | Consecuencia de un solo técnico y sin presupuesto |
| Cuarto de servidores | Cuarto básico, UPS básico, sin control de acceso | Típico de edificios municipales pequeños |
| Servidores locales | 4 servidores *on-premise* (Financiero, Catastros, SIM, Quipux) | Deriva de los sistemas públicos declarados |
| Autenticación | Sin MFA; permisos de administrador local; firmas `.p12` en PCs | Coherente con el uso de cuentas gratuitas compartidas |
| Antivirus y parches | Heterogéneos, sin gestión central | Típico con 1 técnico para ~85 equipos |
| Usuarios diarios de PC | 80–95 | Estimación a partir de 80 servidores LOSEP |
| Exposición de Quipux | Publicado por NAT sin DMZ | Coherente con ausencia de firewall dedicado |
| Roles de bases de datos | Privilegios amplios, sin auditoría fina | Práctica frecuente en sistemas heredados |
| Entorno eléctrico | Cortes frecuentes en la región | Contexto cualitativo amazónico, no medición |
| Cifrado de equipos móviles | Ausente | Coherente con falta de política |

## 4. Reglas de generación aplicadas

1. **Solo se generó lo que no es público.** Todo lo público se citó tal cual en la fuente.
2. **Los datos generados son conservadores y coherentes** con los datos públicos (por ejemplo, USD 0 en seguridad respalda «sin firewall dedicado»).
3. **Ningún dato generado incluye** contraseñas, direcciones IP reales, nombres de personas ni configuraciones de sistemas reales.
4. **Se omitieron datos personales** innecesarios para el análisis: no se incluyen nombres de autoridades ni remuneraciones individuales.
5. **Toda tabla con datos mixtos** lleva una columna **Origen** con la etiqueta correspondiente.

## 5. Dónde aparece cada etiqueta

| Documento | Dónde ver el origen |
| :--- | :--- |
| Inventario de activos (Evidencia 02) | Columna **Origen del dato** |
| Tabla relacional y matriz de riesgos (Evidencia 04) | Columnas **Origen** y **Origen vuln.** |
| Diagrama inicial (Evidencia 03 y `.drawio`) | Leyenda del diagrama |
| Informe de avance | Sección 3.1 y Anexo 5 |
