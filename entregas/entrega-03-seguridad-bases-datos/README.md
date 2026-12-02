# Entrega 03 — Seguridad en Bases de Datos

> **Estado:** ⏳ Pendiente (requiere completar Entrega 02).
> **Carácter:** Incremental (integra **Entregas 01 y 02 + Sección 5** de la Guía de Prácticas #01).

---

## 1. Objetivo de esta Etapa

Diseñar y asegurar la capa de persistencia de datos de la organización, estableciendo un modelo de control de acceso basado en roles y mínimo privilegio en un motor de base de datos relacional, demostrando controles básicos de administración/respaldo, analizando preventivamente la **Inyección SQL (SQLi)** y definiendo medidas de hardening y cifrado.

---

## 2. Alcance Técnico Incremental

### Integración con Entregas 01 y 02
- Consolidación de las Secciones 1 a 4 en el documento acumulado.
- Conexión directa entre la capa de aplicación web (Entrega 02) y el motor de base de datos que resguarda la información sensible clasificada en la Entrega 01.

### Sección 5: Seguridad en bases de datos (Nuevo desarrollo)
- **5.1** Definición de la base de datos del escenario organizacional (usuarios, clientes, pacientes/estudiantes, productos, transacciones, historiales o registros administrativos).
- **5.2** Identificación de activos de datos, amenazas y riesgos específicos (información sensible, credenciales/hashes, datos personales, registros financieros, transacciones y configuraciones críticas).
- **5.3** Diseño del **esquema de control de acceso**: usuarios administradores, operativos y de consulta; matriz de roles y privilegios bajo el **principio de mínimo privilegio**.
- **5.4** Implementación o descripción práctica en un SGBD (MySQL, PostgreSQL, MariaDB, SQLite o phpMyAdmin):
  - Creación de usuarios y contraseñas seguras.
  - Asignación (`GRANT`) y revocación (`REVOKE`) de privilegios.
  - Ejecución de copias de seguridad (backup) y restauración básica.
  - Activación/revisión de registro de accesos o auditoría.
- **5.5** Análisis preventivo de **Inyección SQL (SQLi)**: explicación conceptual del vector de ataque (ej. concatenación insegura vs. consultas parametrizadas) y medidas de mitigación (validación de entradas, *prepared statements*, procedimientos almacenados seguros, manejo de errores, mínimo privilegio y monitoreo).
- **5.6** Propuesta de **controles avanzados de protección**: cifrado de datos sensibles, integridad de registros, auditoría y monitoreo continuo, política de respaldos y recuperación, hardening del SGBD y separación de ambientes (desarrollo vs. producción).

---

## 3. Entregables a Generar en esta Carpeta

| Subcarpeta | Qué contendrá en la Entrega 03 |
| :--- | :--- |
| `documento/` | **Informe de Avance #03 (Acumulado Secciones 1–5)**: Amplía marco teórico y referencias APA 7ma ed. (≤ 5 años) sobre seguridad en bases de datos, RBAC y prevención de SQLi; integra resultados y evidencias de la Sección 5. |
| `presentacion/` | **Diapositivas Avance #03**: Síntesis de contexto + modelo de datos protegido, matriz de roles/privilegios, demostración de comandos/controles en el SGBD, comparativa código vulnerable vs. seguro ante SQLi y estrategia de respaldo/hardening. |
| `guion-video/` | **Guion de Exposición #03**: Guion paso a paso para presentar el esquema de privilegios, explicar las pruebas/comandos ejecutados en el motor de BD y exponer la defensa frente a inyección SQL. |
| `evidencias/` | Scripts SQL comentados (creación de roles/usuarios, permisos, respaldos), capturas de ejecución en consola/phpMyAdmin/pgAdmin, diagrama o esquema de acceso a BD y tablas de privilegios. |
