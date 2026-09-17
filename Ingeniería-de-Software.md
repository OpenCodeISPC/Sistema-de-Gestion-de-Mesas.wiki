#  Gestion de Configuración y Desarrollo Colaborativo:

### Proyecto ABP de Ingeniería: [ABP](https://docs.google.com/document/d/1x0-mv3Ve0S-nOoDIuReqDb19OSUH32nm/edit?usp=sharing&ouid=102042559104055128869&rtpof=true&sd=true)

### Anexo del Modelo de Proyecto ABP: [Anexo ABP-Ingenieria](https://docs.google.com/document/d/1MEOSRHqZEY0u-BcXLE0YWIfVQBtldGPWultHruejjTQ/edit?tab=t.0)

## 1. Repositorio de control de versiones

El proyecto utiliza **Git** como sistema de control de versiones y **GitHub** como plataforma de alojamiento del repositorio.

El equipo utiliza el repositorio para gestionar el código fuente y realizar un seguimiento de los cambios realizados durante el desarrollo. Cada integrante participa mediante commits asociados a las funcionalidades y tareas asignadas.

El desarrollo se organiza mediante ramas para facilitar el trabajo colaborativo y permitir la integración de los cambios realizados por los diferentes integrantes.

### Estructura de ramas

```text
main
└── development
    ├── rama-aldo
    ├── rama-juan
    ├── rama-mariano
    ├── rama-mili
    └── rama-nicolas
```
## 2. Plan de Gestión De la Configuración

### Criterio de versionado del producto

Para identificar las versiones del sistema Utilizamos el método MAJOR.MINOR.PATCH para versionar el proyecto en sus diferentes etapas y avances 

de esta manera utilizamos este método para asignar los diferentes progresos del proyecto:

0.1.0 → primera etapa de desarrollo

0.2.0 → nuevas funcionalidades

0.2.1 → corrección de errores

0.3.0 → más funcionalidades

1.0.0 → primera versión estable

### donde:

MAJOR: representa cambios significativos que pueden implicar modificaciones importantes en la arquitectura o funcionamiento general del sistema.

MINOR: representa la incorporación de nuevas funcionalidades o módulos manteniendo la compatibilidad general del sistema.

PATCH: representa correcciones, mejoras menores o solución de errores que no modifican significativamente las funcionalidades existentes.

Durante el desarrollo cotidiano, las modificaciones individuales no constituyen necesariamente una nueva versión oficial del producto. Estas modificaciones son registradas mediante commits dentro de las ramas de trabajo correspondientes.

### Componentes que conforman el producto

El Sistema de Gestión de Mesas para Bares está compuesto por diferentes elementos Entre los principales componentes se encuentran:

El código fuente de la aplicación

Este código corresponde a los archivos necesarios para implementar funcionalidades al sistema. Dentro de estos componentes se encuentran las vistas, módulos y funcionalidades relacionadas con la operación del establecimiento.


### Incluye:

- Código del frontend.

- Componentes de la interfaz de usuario.

- Servicios.

- Modelos.

- Controladores.

- Código correspondiente a la lógica del sistema.

- Archivos relacionados con la comunicación entre frontend y backend.

Todo cambio realizado sobre el código deberá ser registrado mediante el sistema de control de versiones.

### Interfaz de usuario

La interfaz gráfica es otro elemento importante de configuración del sistema. Incluye los archivos correspondientes a:

Estructura de las páginas y componentes.

Hojas de estilo.

Elementos visuales.

Iconografía.

Diseño responsive para distintos dispositivos.

Estos elementos permiten construir la interfaz utilizada por los mozos y demás usuarios del sistema para interactuar con las mesas, pedidos y servicios del establecimiento.

### Componentes y módulos funcionales

Los diferentes módulos o secciones funcionales del sistema también forman parte de los elementos de configuración.


Entre ellos se encuentran:

- Autenticación: Gestión del acceso de usuarios al sistema 

- Dashboard: Muestra las 4 principales vistas del programa para navegar

- Mesas: Administración del estado y situación de las mesas del establecimiento

- Reservas: Permite reservar una mesa de ser necesario

- Pedidos: es la pestaña de administración de comandas y pedidos 

- Cocina: Visualización y gestión de pedidos de cocina

- Bar: Visualización y gestión de pedidos correspondientes al bar

- Productos: Administración de productos disponibles

- Caja: Gestión relacionada con cobros y cierre de operaciones

### Documentación
La documentación generada durante el proyecto también forma parte de los elementos sujetos a gestión de configuración.


Entre ella se encuentran:

- Documentación del proyecto.

- Evidencias académicas.

- Plan de Gestión de la Configuración.

- Documentación relacionada con las funcionalidades desarrolladas.

- Información necesaria para la instalación, ejecución o mantenimiento del sistema.
### Organización de los componentes en el repositorio

Se organiza como lo mencionamos en el punto 1 y punto 3 de este mismo documentos

### Criterio para establecer una línea base (Baseline)

Nuestro grupo utilizó para establecer la línea de base del proyecto los siguientes criterios:


- Las funcionalidades incluidas se encuentren integradas correctamente.

- Los cambios hayan sido incorporados previamente a la rama correspondiente de integración.

- No existan errores críticos conocidos que impidan el funcionamiento del sistema.

- La versión pueda ejecutarse y demostrar las funcionalidades previstas para esa etapa del proyecto.

- El equipo considera que dicha versión representa un estado estable del desarrollo.

Una vez establecida una línea base, ésta se convierte en un punto de referencia controlado del proyecto.
De esta manera, nosotros como equipo de desarrollo podemos conservar una referencia clara de los diferentes estados alcanzados por el SGMB durante su desarrollo.



## 3. Estructura de Trabajo Documentada    

### Estrategia de ramas utilizada

Para el desarrollo del Sistema de Gestión de Mesas para Bares (SGMB), adoptamos una estrategia híbrida basada en Git Flow combinada con Feature Branching (por desarrollador). Esta estructura se compone de la siguiente manera:

* main: Es la rama principal y refleja el estado de producción del sistema. Solo contiene código estable y funcional.

* development: Funciona como la rama de integración principal. Aquí se unifican los cambios y nuevas funcionalidades antes de pasar a producción.

* Ramas individuales (Feature branches): Se crearon ramas específicas para cada integrante del equipo (rama-aldo, rama-juan, rama-mariano, rama-mili, rama-nicolas). En estas ramas se trabaja de forma aislada el contenido de las issues asignadas en el Sprint Backlog.

**Justificación:** Esta estrategia es altamente adecuada para nuestro equipo de cinco integrantes porque permite que cada desarrollador trabaje en sus tareas asignadas sin generar conflictos directos con el código de sus compañeros. Al centralizar la integración en development, el equipo puede probar la compatibilidad de los cambios antes de exponerlos en la rama main, asegurando la estabilidad del proyecto.

### Convenciones acordadas por el equipo

Para mantener el orden y la legibilidad en el repositorio, se establecieron las siguientes pautas:

**Nomenclatura de ramas:** Se utiliza un formato estandarizado y simple basado en el nombre del desarrollador (ej. rama-mili, rama-aldo). Esto facilita la rápida identificación del responsable de cada flujo de trabajo.

**Formato de mensajes de commit:** Se adoptó una convención basada en prefijos descriptivos que indican la naturaleza del cambio, seguidos de una breve explicación. Algunos ejemplos utilizados en el proyecto son:

* feat: para nuevas funcionalidades (ej. feat: primer commit del proyecto...).

* add: para la incorporación de nuevos elementos o modelos (ej. add: agregamos el model de DetallePedido).

* docs: para actualizaciones en la documentación (ej. docs: agrego el CHANGELOG.md...).

**Proceso de revisión e integración:** El flujo de trabajo exige que los desarrolladores suban sus cambios a sus ramas individuales. Luego, se realiza un merge hacia la rama development para integrar el trabajo del sprint. Finalmente, el paso a producción (main) se gestiona mediante Pull Requests (ej. Pull request #10), lo que permite una revisión final del código antes de la entrega definitiva.

### Roles y responsabilidades

**La gestión del repositorio es una responsabilidad compartida, fomentando la colaboración activa:**

* **Desarrollo individual:** Cada integrante (Aldo, Juan, Mariano, Mili y Nicolás) es responsable de gestionar su propia rama, asegurar que el código subido cumpla con los requerimientos de la issue asignada en el Sprint Backlog y redactar commits claros según las convenciones.

* **Integración y Revisión:** Todo el equipo participa en la resolución de posibles conflictos al momento de integrar las ramas individuales hacia development.

* **Gestión de Releases:** La aprobación de los Pull Requests hacia la rama main y la actualización de archivos clave como el README.md o el CHANGELOG.md se realizan de manera coordinada para asegurar que la versión de producción esté siempre documentada y estable.


## 4. Changelog

Todos los cambios notables en este proyecto serán documentados en este archivo.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/),
y este proyecto adhiere a [Semantic Versioning](https://semver.org/lang/es/).

### Categorías estándar que usa este equipo:
- `Added` para nuevas características o pantallas.
- `Changed` para cambios en funcionalidades o estilos existentes.
- `Deprecated` para características que se eliminarán pronto.
- `Removed` para características eliminadas.
- `Fixed` para solución de errores (bugs).
- `Security` para parches de seguridad.

---------------------------------------------------------------------------------------

## [0.1.0] - 2026-08-30

### Added

- Documentación inicial del proyecto (arquitectura, requerimientos y modelo de datos).
- Estructura base del proyecto Angular (v20).
- Configuración inicial del proyecto Django.
- Django, model inicial mesas.
- Django, model inicial pedidos.
- Django, model inicial productos.
- Django, model inicial usuarios.
- Maquetado HTML/CSS de la pantalla de inicio (Home).
- Maquetado HTML/CSS de la pantalla de registro (Registro).
- Maquetado HTML/CSS de la pantalla de recuperar contraseña (Recupero-password).
- Maquetado HTML/CSS de la pantalla de caja (Caja).
- Maquetado HTML/CSS de la pantalla de comandas (Comandas).
- Maquetado HTML/CSS de la pantalla de dashboard (Dashboard).
- Maquetado HTML/CSS de la pantalla de mesas (Mesas).
- Maquetado HTML/CSS de la pantalla de pedidos (Pedidos).
- Maquetado HTML/CSS de la pantalla de productos (Productos).

### Changed

- Actualización de los estilos CSS globales y variables de diseño (colores, tipografía).

---

### ¡Las siguientes actualizaciones serán reflejadas en el changelog, directamente.!


