# Entrega 02 — Seguridad para Sistemas Web

> **Estado:** ⏳ Pendiente (requiere completar Entrega 01).
> **Carácter:** Incremental (integra **Entrega 01 + Sección 4** de la Guía de Prácticas #01).

---

## 1. Objetivo de esta Etapa

Incorporar al proyecto el diseño y evaluación de seguridad de la aplicación web principal de la organización seleccionada, identificando su arquitectura, superficie de ataque y vulnerabilidades críticas basadas en **OWASP**, verificándolas en un entorno de laboratorio controlado y proponiendo controles de desarrollo seguro.

---

## 2. Alcance Técnico Incremental

### Integración con la Entrega 01
- Actualización y refinamiento del documento base de la Entrega 01.
- Vinculación directa de los activos tipo *Aplicación Web* y *Sistemas de Autenticación* identificados en la Sección 1 con la arquitectura detallada de esta fase.

### Sección 4: Seguridad para sistemas web (Nuevo desarrollo)
- **4.1** Definición del escenario de aplicación web de la organización (portal institucional, comercio electrónico, citas, intranet, panel administrativo, API, etc.).
- **4.2** Descripción y diagrama de la **arquitectura web propuesta** (cliente, servidor web, servidor de aplicaciones, BD, autenticación, control de sesiones, API, HTTPS y roles).
- **4.3** Mapeo de la **superficie de ataque** (formularios de login/registro, panel admin, parámetros URL, subida de archivos, API, cookies, sesiones y conexión a BD).
- **4.4** Análisis de vulnerabilidades críticas según buenas prácticas **OWASP** (Inyección, fallas de autenticación, control de acceso roto, exposición de datos, configuración insegura, XSS, componentes vulnerables, fallas de registro y monitoreo).
- **4.5** Despliegue/uso de un entorno de práctica controlado y autorizado (OWASP Juice Shop, DVWA, WebGoat o prototipo local propio).
- **4.6** Ejecución de **revisión básica de seguridad** (OWASP ZAP, Burp Suite Community, herramientas de desarrollador del navegador o lista de verificación manual), documentando capturas y hallazgos generales.
- **4.7** Propuesta de **controles de desarrollo seguro** (validación de entradas, consultas preparadas, sesiones y cookies seguras, RBAC, HTTPS/TLS, manejo seguro de errores, logs y protección de API).

---

## 3. Entregables a Generar en esta Carpeta

| Subcarpeta | Qué contendrá en la Entrega 02 |
| :--- | :--- |
| `documento/` | **Informe de Avance #02 (Acumulado Secciones 1–4)**: Amplía la Introducción/Bibliografía (APA 7ma ed. ≤ 5 años en seguridad web y OWASP), incorpora el Desarrollo y Resultados de la Sección 4 y actualiza Conclusiones y Anexos. |
| `presentacion/` | **Diapositivas Avance #02**: Resumen rápido del contexto (Entrega 01) + foco principal en arquitectura web, superficie de ataque, hallazgos de la auditoría básica (ZAP/Burp/DevTools) y controles OWASP propuestos. |
| `guion-video/` | **Guion de Exposición #02**: Estructura narrativa y demostrativa para explicar la arquitectura web, mostrar las evidencias del laboratorio controlado y sustentar las mitigaciones. |
| `evidencias/` | Diagrama de arquitectura web, capturas de pantalla del laboratorio controlado (Juice Shop/DVWA/app local) y reportes/capturas de revisión con OWASP ZAP, Burp Suite o DevTools. |
