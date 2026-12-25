# Sistema de Gestión de Incidencias Informáticas

Aplicación de escritorio desarrollada en **Java Swing** con persistencia en **MySQL** mediante **JDBC**, organizada bajo arquitectura **MVC** y patrón de diseño **DAO**.

## Stack tecnológico

- **Lenguaje e interfaz:** Java Swing
- **Base de datos:** MySQL
- **Acceso a datos:** JDBC con patrón DAO
- **Arquitectura:** Modelo-Vista-Controlador en capas
- **Construcción:** Proyecto Ant / NetBeans con `build.xml`

## Módulos principales

- **Autenticación:** inicio de sesión de usuarios en `src/vista/Login.java` y `src/controlador/ControlLogin.java`
- **Menú principal:** navegación central del sistema en `src/vista/FrmMenuPrincipal.java`
- **Gestión de áreas:** registro y mantenimiento en `Area`, `CrudArea` y `ControlArea`
- **Gestión de empleados:** administración CRUD en `Empleado`, `CrudEmpleado` y `ControlEmpleado`
- **Tipos de incidencia:** catálogo de categorías en `TipoIncidencia`, `TipoIncidenciaDAO` y `TipoIncidenciaControlador`

## Estructura del proyecto

```text
src/
├── config/       # Conexión JDBC a MySQL en Conexion.java
├── modelo/       # Entidades de dominio
├── dao/          # Interfaces e implementaciones CRUD
├── controlador/  # Lógica de coordinación entre vista y datos
├── vista/        # Formularios Java Swing
├── procesos/     # Utilidades y mensajería
└── principal/    # Punto de entrada Main.java
```

## Configuración local

1. Crea la base de datos `db_incidencias_empresariales` en MySQL.
2. Ajusta las credenciales locales en `src/config/Conexion.java`.
3. Abre el proyecto en NetBeans o compílalo con Ant usando `build.xml` y ejecuta `principal.Main`.
