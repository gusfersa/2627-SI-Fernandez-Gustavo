# Entrega 04 — Redes LAN/Wi-Fi, Análisis de Tráfico, Propuesta Integral y Cierre Final

> **Estado:** ⏳ Pendiente (requiere completar Entrega 03).
> **Carácter:** Consolidación Final del Proyecto (integra **Entregas 01, 02 y 03 + Secciones 6, 7, 8 y 9** de la Guía de Prácticas #01 — **Entrega Semana 16**).

---

## 1. Objetivo de esta Etapa

Completar el esquema de defensa en profundidad diseñando/simulando la infraestructura de red LAN e inalámbrica segura, capturando y analizando tráfico y logs en un entorno controlado, e integrando absolutamente todos los componentes del semestre en la **Propuesta Integral de Seguridad Informática**, el **Informe Final UEA** y el **Video Final de sustentación (10 a 15 minutos)**.

---

## 2. Alcance Técnico Incremental y Cierre

### Integración Total (Entregas 01, 02 y 03)
- Unificación y pulido editorial de las Secciones 1 a 5 dentro del documento maestro definitivo.

### Sección 6: Seguridad en redes LAN e inalámbricas
- **6.1 y 6.2** Diseño o simulación de la topología de red LAN organizacional (Cisco Packet Tracer, GNS3, EVE-NG o Draw.io) incluyendo router, switches, equipos finales, servidores, puntos de acceso (AP), segmentos/VLANs, firewall/reglas de filtrado y salida simulada a internet.
- **6.3** Identificación de amenazas y problemáticas en la red LAN (accesos no autorizados, puertos inseguros, falta de segmentación, configuraciones por defecto, propagación lateral de malware, etc.).
- **6.4** Aplicación/propuesta de controles LAN (segmentación por VLAN, ACLs, contraseñas robustas, cierre de servicios innecesarios, *port security*, monitoreo, logs y hardening).
- **6.5** Diseño de red inalámbrica segura (SSID, autenticación, cifrado WPA2/WPA3, clave robusta, separación de red corporativa vs. invitados, ubicación/cobertura de APs, firmware y baja de funciones inseguras).
- **6.6** Cuadro y análisis comparativo entre configuraciones inalámbricas inseguras vs. seguras (redes abiertas, cifrado débil, claves compartidas, WPS habilitado, sin segmentación).

### Sección 7: Análisis de tráfico, monitoreo y evidencias técnicas
- **7.1 y 7.2** Captura y observación de tráfico en entorno propio o simulado (Wireshark o simulador) para protocolos `ARP`, `ICMP`, `DNS`, `HTTP`, `HTTPS/TLS`, `DHCP` y autenticación.
- **7.3** Interpretación técnica de paquetes capturados (IP origen/destino, protocolo, tipo de paquete, puerto, riesgo asociado y recomendación de seguridad).
- **7.4** Complemento con monitoreo o revisión de logs (Wazuh, visores de eventos del SO, logs del servidor web o logs de base de datos).
- **7.5** Documentación clara de capturas de pantalla y explicación técnica de cada evidencia.

### Sección 8: Propuesta integral de seguridad informática
- **8.1 y 8.2** Documento ejecutivo/técnico consolidado que articula: escenario, inventario de activos, matriz de riesgos, controles físicos/lógicos/web/BD/LAN/Wi-Fi, políticas básicas de seguridad, recomendaciones de monitoreo, plan de respaldo/recuperación y **plan básico de respuesta ante incidentes**.
- **8.3** Elaboración del **Diagrama Final de la Solución de Seguridad Propuesta**, evidenciando gráficamente las capas y controles incorporados frente al diagrama inicial (1.5).
- **8.4** Justificación integral del aporte a la confidencialidad, integridad, disponibilidad, trazabilidad y continuidad operativa.

### Sección 9: Presentación final del proyecto (Semana 16)
- **9.1** Revisión de cumplimiento estricto del **Formato Oficial UEA** (Introducción, Desarrollo, Resultados, Conclusiones, Bibliografía APA 7ma ed. ≤ 5 años y Anexos completos con enlace del video habilitado).
- **9.2** Preparación de la **Exposición / Video Final de 10 a 15 minutos** abarcando los 9 puntos exigidos por la rúbrica de la guía.

---

## 3. Entregables Finales en esta Carpeta

| Subcarpeta | Qué contendrá en la Entrega 04 (Cierre) |
| :--- | :--- |
| `documento/` | **Informe Final Oficial UEA (Secciones 1–9 completas)**: Documento definitivo listo para subir a Moodle en Semana 16, con revisión de estilo, trazabilidad entre objetivos/conclusiones, normas APA 7ma ed. y todos los anexos indexados. |
| `presentacion/` | **Diapositivas Finales del Proyecto (para video de 10–15 min)**: Deck maestro cubriendo de principio a fin: 1) Escenario, 2) Activos, 3) Matriz de riesgos, 4) Seguridad Web, 5) Seguridad BD, 6) Red LAN/Wi-Fi, 7) Evidencias técnicas, 8) Propuesta y diagrama final, 9) Conclusiones. |
| `guion-video/` | **Guion Maestro Cronometrado (10–15 min)**: Distribución exacta de tiempos por bloque (aprox. 1 a 1.5 min por tema) para cubrir todos los ítems de la sección 9.2 sin exceder el límite de tiempo. |
| `evidencias/` | Archivos de simulación de red (`.pkt` / diagramas), capturas de paquetes Wireshark (`.pcap` + imágenes anotadas), evidencias de logs/Wazuh y el **Diagrama Final de Arquitectura Segura (8.3)**. |
