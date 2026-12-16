# Guion de Exposición y Video — Entregable No. 1
## Caso de Estudio: GAD Municipal del Cantón Mera (Secciones 1, 2 y 3)

> **Duración del video grabado:** **05:56 min** (rúbrica: 5 a 7 minutos). Narración sintetizada con una voz de ElevenLabs y avatar ilustrado; los tiempos de cada lámina corresponden al video final.
> **Material visual de apoyo:** [DIAPOSITIVAS_AVANCE_01.md](../presentacion/DIAPOSITIVAS_AVANCE_01.md) + diagrama [diagrama_entorno_inicial_gad_mera.drawio](../evidencias/diagrama_entorno_inicial_gad_mera.drawio).

---

## Recomendaciones Rápidas Antes de Grabar

1. **Cómo proyectar las diapositivas:** Puedes previsualizar `DIAPOSITIVAS_AVANCE_01.md` usando la extensión gratuita **Marp for VS Code** (o exportarlo con un clic a **PDF / HTML / PowerPoint `.pptx`**).
2. **Ventana auxiliar lista:** Ten abierto en una segunda pestaña el diagrama en **Draw.io** (o la vista previa Mermaid de `03_diagrama_general_entorno_inicial.md`) para hacer zoom rápido al llegar a la **Lámina 6**.
3. **Ritmo:** Habla con tono técnico y ejecutivo (~30–40 segundos por diapositiva), enfatizando que los datos organizacionales provienen de **evidencia pública real de octubre de 2026** y que el análisis respeta **estrictos principios éticos**.

---

## Qué debe explicar el video (rúbrica: caso, un riesgo prioritario y su tratamiento)

| Requisito de la rúbrica | Dónde se cumple | Lámina |
| :--- | :--- | :---: |
| **Explica el caso** | Contexto institucional, radiografía LOTAIP, brechas y arquitectura | 2 – 6 |
| **Un riesgo prioritario** | **`R-01` Ransomware sobre la BD de Recaudación (`NR = 20`)**, junto con `R-02` | 8 |
| **Su tratamiento** | Respaldos 3-2-1 fuera de sitio, segmentación y UPS, en la fase 0–30 días | 9 |

> **Aviso de datos:** al presentar la lámina 2 indica que los datos de la institución son **públicos (LOTAIP)** y que la **infraestructura interna es generada (ficticia verosímil)**.

## Guion Cronometrado Lámina por Lámina

### 🎬 Lámina 1 — Portada (`00:00 – 00:25` · 25 s)
- **En pantalla:** Portada de `DIAPOSITIVAS_AVANCE_01.md`.
- **Qué decir:**
  > *"Saludos cordiales. Mi nombre es Gustavo Fernández, estudiante de la carrera de Ingeniería en Telecomunicaciones e Informática de la Universidad Estatal Amazónica. En esta presentación expongo el primer avance incremental de la Guía de Prácticas número 1 de Seguridad Informática, enfocado en la caracterización organizacional, análisis de estándares y gestión de riesgos aplicados al Gobierno Autónomo Descentralizado Municipal del Cantón Mera, en la provincia de Pastaza."*

---

### 🎬 Lámina 2 — Contexto Institucional y Delimitación Ética (`00:25 – 01:05` · 40 s)
- **En pantalla:** Lámina *"1. Contexto Institucional y Delimitación Ética"*.
- **Qué decir:**
  > *"Seleccionamos al GAD Municipal del Cantón Mera por ser un gobierno local cercano a nuestra realidad amazónica, que atiende a las parroquias de Mera, Shell y Madre Tierra. Metodológicamente aplicamos una regla ética estricta: cero escaneos o pruebas intrusivas contra servidores reales. Toda la caracterización proviene de lectura pública pasiva del portal institucional y de las 25 matrices oficiales de transparencia LOTAIP de octubre de 2026 en la Defensoría del Pueblo; mientras que la arquitectura interna no pública se modela reflejando la realidad estándar de municipios pequeños con bajo presupuesto TI, ubicándolo en el Nivel 1 Parcial o Reactivo del marco NIST."*

---

### 🎬 Lámina 3 — Radiografía Real de un Municipio Pequeño (`01:05 – 01:41` · 36 s)
- **En pantalla:** Lámina *"2. Radiografía Real de un Municipio Pequeño (LOTAIP Oct. 2026)"*.
- **Qué decir:**
  > *"Los datos oficiales de octubre de 2026 confirman exactamente las limitaciones de los municipios pequeños. El GAD cuenta con 40 unidades orgánicas y cerca de 210 trabajadores —80 servidores administrativos bajo LOSEP y unos 125 trabajadores operativos—, pero toda la Unidad de TICs recae en un único Técnico en nómina. Además, de los 25 trámites municipales que sumaron 1,101 atenciones en octubre —encabezados por 493 certificados de no adeudar—, ninguno tiene pago ni gestión en línea: el ciudadano debe acudir presencialmente a ventanilla. Asimismo, las compras TI del periodo se limitaron a computadoras Todo-en-Uno, impresoras y tóners por unos 8,500 dólares, sin inversión registrada en ciberseguridad."*

---

### 🎬 Lámina 4 — Brechas Públicas de Gobernanza Digital (`01:41 – 02:24` · 42 s)
- **En pantalla:** Lámina *"3. Brechas Públicas de Gobernanza e Infraestructura Digital"*.
- **Qué decir:**
  > *"Sin tocar ningún sistema interno, la sola revisión documental reveló tres brechas críticas de gobernanza: primero, el uso oficial de cuentas gratuitas compartidas —como `municipio_mera@hotmail.com` usada simultáneamente por Recaudación, Compras Públicas, Catastros y Jurídico, `munimerahangares@gmail.com` en Obras Públicas y correos personales en autoridades— lo que elimina la trazabilidad individual. Segundo, una transición web incompleta a WordPress que dejó expuesto el sitio antiguo, enlaces PDF con error 404 y el subdominio del Registro de la Propiedad caído sin resolución DNS. Y tercero, declarar 'No Aplica' en información reservada pese a manejar datos sensibles protegidos por la Ley de Protección de Datos Personales."*

---

### 🎬 Lámina 5 — Inventario y Clasificación CID de Activos (`02:24 – 03:00` · 36 s)
- **En pantalla:** Lámina *"4. Inventario y Clasificación CID de Activos"*.
- **Qué decir:**
  > *"Con este contexto levantamos 18 activos principales en las 9 categorías exigidas por la guía y los evaluamos según Confidencialidad, Integridad y Disponibilidad en escala de 1 a 3. El resultado muestra que el 72.2 % —es decir, 13 de los 18 activos— son de nivel Crítico. Destacan con puntaje máximo de 9 sobre 9 la base de datos de Recaudación que sostiene las ventanillas presenciales, la base registral SIM del Registro de la Propiedad, los certificados de firma electrónica `.p12` para pagos y contrataciones estatales, y los servidores físicos locales que representan un punto único de fallo."*

---

### 🎬 Lámina 6 — Arquitectura Tecnológica Inicial (`03:00 – 03:44` · 44 s)
- **En pantalla:** Lámina *"5. Arquitectura Tecnológica Inicial"* → **hacer cambio breve o zoom al diagrama `diagrama_entorno_inicial_gad_mera.drawio` / Mermaid**.
- **Qué señalar con el cursor:** Señala arriba la nube/portal WordPress y el subdominio caído; luego baja al router básico, la barra roja del switch de **Red LAN Plana** y abajo el cuarto de servidores con backup USB.
- **Qué decir:**
  > *"En el diagrama general inicial observamos cómo interactúan estas capas. Hacia el exterior tenemos el portal informativo tras Cloudflare, las plataformas del Estado y el uso de correos gratuitos externos. Al ingresar al edificio municipal por el enlace de fibra, no existe un firewall UTM dedicado ni zona desmilitarizada para el servidor Quipux 2020; todo converge en una red LAN plana sin VLANs donde conviven las cajas de Tesorería, estaciones administrativas, servidores locales y puntos Wi-Fi con contraseña compartida. Finalmente, en el cuarto de comunicaciones los respaldos son locales en discos USB, quedando expuestos tanto a ransomware como a cortes eléctricos frecuentes en la Amazonía."*

---

### 🎬 Lámina 7 — Fundamentos y Estándares de la Industria (`03:44 – 04:11` · 28 s)
- **En pantalla:** Lámina *"6. Fundamentos y Estándares de la Industria"*.
- **Qué decir:**
  > *"Para estructurar los controles alineamos el caso con ISO/IEC 27001 y 27002 versión 2022, el marco NIST CSF 2.0 y la normativa ecuatoriana obligatoria: el Esquema Gubernamental EGSI del MINTEL, la LOPDP y la LOTAIP. Especialmente incorporamos el estándar CIS Controls versión 8 en su Grupo de Implementación 1 —higiene cibernética esencial—, porque es el estándar de la industria diseñado específicamente para organizaciones pequeñas que cuentan con un solo técnico de TI y presupuesto limitado."*

---

### 🎬 Lámina 8 — Matriz de Riesgos `5 × 5` (`04:11 – 04:48` · 36 s)
- **En pantalla:** Lámina *"7. Evaluación y Matriz de Riesgos 5 × 5"*.
- **Qué decir:**
  > *"Al evaluar 15 escenarios en nuestra matriz cinco por cinco de probabilidad por impacto, identificamos 4 riesgos críticos y 9 riesgos altos. Los dos riesgos más severos alcanzan 20 puntos sobre 25: `R-01`, una infección por ransomware que cifre la base de recaudación y los respaldos USB conectados localmente, paralizando por completo los cobros presenciales; y `R-02`, ataques de spear-phishing o secuestro de las cuentas gratuitas compartidas sin doble factor de autenticación. Les siguen con 16 puntos el movimiento lateral por la red plana (`R-03`) y el daño de bases de datos por fallas eléctricas sin protección UPS automatizada (`R-05`)."*

---

### 🎬 Lámina 9 — Plan de Tratamiento para Bajo Presupuesto (`04:48 – 05:32` · 44 s)
- **En pantalla:** Lámina *"8. Plan de Tratamiento Viable para Bajo Presupuesto"*.
- **Qué decir:**
  > *"Por ello proponemos una hoja de ruta realista en tres fases sin licencias costosas. En los primeros 30 días, acciones inmediatas de costo casi cero: migrar todas las cuentas oficiales al dominio `@municipiomera.gob.ec` con autenticación multifactor obligatoria, automatizar respaldos cifrados bajo la regla 3-2-1 con una copia aislada fuera de sitio, asegurar el cuarto TIC con UPS y corregir el DNS y archivos web heredados. De 1 a 3 meses, segmentar la red y el Wi-Fi en VLANs usando un firewall open-source como pfSense u OPNsense, retirar permisos de administrador local y aplicar mínimo privilegio RBAC y clasificación LOPDP. Y de 3 a 6 meses, centralizar alertas con Wazuh SIEM open-source para multiplicar la visibilidad del único técnico de TI."*

---

### 🎬 Lámina 10 — Conclusiones y Cierre (`05:32 – 05:56` · 25 s)
- **En pantalla:** Lámina *"9. Conclusiones y Proyección Incremental"*.
- **Qué decir:**
  > *"En conclusión, demostramos que es posible diagnosticar con rigor ético un municipio pequeño real y priorizar controles estándar de alto impacto ajustados a su presupuesto. Este diagnóstico deja trazado el camino exacto para nuestras siguientes tres entregas incrementales: seguridad web OWASP en la Entrega 2, seguridad y mínimo privilegio en bases de datos en la Entrega 3, y simulación de red segmentada y monitoreo en la Entrega 4. Muchas gracias."*
