### Flujo Operativo y Secuencia del Sistema

Este es el flujo pensado para el proyecto desde que el mozo visualiza o abre una mesa, lo que permite controlar el salón y calcular los gastos automáticamente. Al confirmar un pedido, las comandas pasan de forma directa al área de servicio (cocina o barra), donde el mozo monitorea su estado en un mapa secundario para retirarlas cuando estén listas. Finalmente, todo el ciclo concluye con el cierre de las mesas, integrando además el control y la visualización de estas gestiones desde la administración.

<img width="1920" height="1080" alt="diagrama de flujo" src="https://github.com/user-attachments/assets/1a6ca70e-b780-4878-bdb8-40bbcb3e6238" />

### Diagrama de Gantt - SGMB
<img width="1024" height="768" alt="Gráfico Diagrama de Gantt Profesional Multicolor" src="https://github.com/user-attachments/assets/5c479b95-ed3b-4a25-9c68-323e7e07c61c" />

### Product Backlog

[Link: **Product Backlog: Historia de usuario y criterios de aceptación**](https://docs.google.com/spreadsheets/d/1Z3ZZQBKieQn3NOUaCt6vKerRJ7j4_3Tb/edit?usp=sharing&ouid=117130820869309836607&rtpof=true&sd=true)

### Funcionalidades Principales(MVP)

**Gestión de Mesas**
* Visualización de mesas (libre, ocupada, reservada) 
* Apertura de mesa 
* Cierre de mesa 
* Visualización del total a pagar 

**Gestión de Pedidos**
* Agregar pedidos a una mesa 
* Modificar pedidos 
* Asociación de productos a pedidos 
* Cálculo automático del total 

**Flujo de Cocina/Bar** 
Estados de pedidos: 
* Pendiente 
* En preparación 
* Listo 

**Tiempo Real** 
*Actualización automática del estado de mesas y pedidos   ∙ Sincronización entre múltiples usuarios (mozos) 

**Experiencia de Usuario (UX)**
* Interfaz tipo mapa de mesas 
* Código de colores para estados 
* Optimización para tablets y celulares 
* Fluidez y rapidez en la interacción 

### Requerimientos
 Funcionales: 

*  RF01 - El sistema debe permitir visualizar las mesas del restaurante.
*  RF02 - El sistema debe mostrar el estado de cada mesa(libre, ocupada, reservada).
*  RF03 - El sistema debe actualizar el estado de las mesas en estado real.
*  RF04 - El sistema debe permitir mostrar los pedidos en las áreas de servicio.
*  RF05 - El sistema debe permitir agregar pedidos a mesas.
*  RF06 -El sistema debe permitir abrir o cerrar la disponibilidad de las mesas.
*  RF07 -El sistema debe poder registrar y almacenar los cobros de las mesas.
*  RF08- El sistema debe actualizar el estado de las mesas en estado real.

 No Funcionales:

*  RNF01 - El sistema debe requerir autenticación mediante usuario y contraseña
*  RNF02 - El sistema debe mostrar las mesas en menos de dos segundos
*  RNF03 - La interfaz debe ser compatible con dispositivos móviles utilizados por los mozos
*  RNF04 - El sistema debe estar disponible las 24hs del día
*  RNF05 - La interfaz debe ser intuitiva y no requerir capacitación previa para su uso por parte del personal 
*  RNF06 - El sistema debe responder a cualquier acción del usuario en menos de 3 segundos bajo condiciones normales de uso 

### Presupuesto del Proyecto

Como se trata en nuestro caso,de un proyecto de desarrollo de software con fines académicos para la cátedra, el presupuesto lo dividimos en dos análisis:

* El costo real actual para el equipo.
* El costo estimado de mercado de forma profesional.

Presupuesto Real de Desarrollo (Fase Académica)

*Dado el carácter institucional de la entrega, los costos directos de desarrollo se consideran $0 (cero pesos) o costo hundido. Las herramientas de software utilizadas son de código abierto o poseen licencias gratuitas para estudiantes:*

* Horas de Desarrollo:  (Trabajo académico de los 5 integrantes).
* Licencias de Software:  (Uso de VS Code, Git, GitHub, Docker Community Edition, PostgreSQL y MongoDB).
* Infraestructura de Pruebas (Hosting):  (Planes gratuitos de Render o Railway para la presentación de las demos de los Sprints).
* Total Presupuesto Real:  ARS
* Presupuesto Comercial Estimado (Valor de Mercado)

*Si este mismo Sistema de Gestión de Mesas para Bares (SGMB) fuera encargado por un cliente real del sector gastronómico, se estimaría el valor comercial de la siguiente manera, considerando los 6 meses de duración:
Costos de Infraestructura y Servidores (Mensual)
Para poner la aplicación en producción listos para el uso diario de un negocio gastronómico con datos reales, se estiman los siguientes servicios mensuales en la nube:*


| Concepto/Servicio | Proveedor Sugerido | Costo Mensual Estimado |
|---|---|---|
| Servidor VPS (Backend + Docker) | DigitalOcean / AWS | $10.00 USD |
| Base de Datos Gestionada(PostgreSQL | Supabase / AWS RDS | $5.00 USD |
| Almacenamiento de logs (MongoDB) | MongoDB Atlas(Capa básica)| $0.00 USD(Capa Base)|
| Dominio Web corporativo (.com)| Namecheap / GoDaddy|$1.00 USD (Costo anual de $12)|
| Total Mensual Operativo/Mantenimiento||$16.00 USD / mes|

Costo de Mano de Obra (Horas/Persona)
* Esfuerzo total estimado: El equipo dedicará un promedio de 11 horas semanales por persona a lo largo de 24 semanas (6 meses).
  Total horas del proyecto = 5 integrantes *  11 horas/semana * 24  semanas = 1320 Hs
* Valor Hora Desarrollador Junior (Referencia): Estimando un valor hora básico de mercado de $3 USD / hora para un perfil trainee/junior en desarrollo.
* Costo total de mano de obra:
  1320 hora * $3 USD = $3690 USD
Resumen General del Presupuesto Comercial
* Desarrollo e Implementación (Pago único): $3690 USD
* Mantenimiento e Infraestructura: $16.00 USD / mes

### Viabilidad Técnica y Económica.
Viabilidad Técnica:
* Stack tecnológico propuesto y justificación: En el backend usaremos Django (Python) y el frontend se construirá sobre Angular. Estas herramientas se justifican por su robustez, seguridad y facilidad para separar el diseño de la lógica del servidor.
* Infraestructura requerida: Durante el desarrollo se trabajará localmente en las computadoras del equipo usando Docker. Para la demo final, se utilizarán servidores en la nube como Render o Railway en sus capas gratuitas.
* Conocimientos del equipo: Alta. El equipo cuenta con los conocimientos del trayecto de la carrera necesarios para llevar a cabo el proyecto.
* Dependencias externas: Librerías de código abierto (Open Source), licencias gratuitas de desarrollo y la API de autenticación externa (OAuth de Google/GitHub) para el ingreso de usuarios.

Viabilidad Económica:
* Estimación de esfuerzo: Se calcula una dedicación estimada de 10 a 12 horas semanales por persona durante los 6 meses de cursado del proyecto.
* Costos principales: El costo de desarrollo directo en esta etapa académica se considera "Costo Hundido", el cual serían las horas de trabajo de cada estudiante que conforma nuestro grupo. Los recursos de infraestructura utilizados en este caso son de capa gratuita o código abierto (Open Source). Entre ellas se encuentran:
  Entorno de desarrollo: VS Code, Git, GitHub (Gratuito).
  Bases de datos: PostgreSQL y MongoDB Community Edition (Gratuito).
  Hosting: Render / Railway (Capa gratuita para la demo).
* ROI o Beneficio esperado: Es un beneficio de tipo cualitativo y académico. El retorno es la adquisición de experiencia real en metodologías ágiles, trabajo en equipo y el despliegue de una aplicación Full Stack real para aprobar el módulo.
* Tipo de presupuesto: El presupuesto es estimado con fines académicos.

### Plan de Gestión de Riesgos
|Riesgo Identificado|Tipo|Probabilidad|Impacto|Estragegia de Mitigación|
|---|---|---|---|---|
|Pérdida de código o sobreescritura en el repositorio|Tecnico|Baja|Alto|Acordaremos prohibir commits directos a la rama main, se deberá crear Pull Requests (PRs) con revisión de otro integrante.|
|Falta de participación o deserción de un miembro|Organizacional|Media|Alto|Se realizará un monitoreo semanal del tablero de tareas y del historial de commits de GitHub. Se harán dailys para monitorear el progreso de cada integrante. 
|Conflictos de integración entre Frontend y Backend|Técnico|Baja|Alto|Crearemos un documento compartido en donde anotemos exactamente cómo se van a pasar los datos las pantallas y el servidor, para trabajar en paralelo sin trabarnos/depender del otro compañero.|
|Acortar el scope del proyecto en base a integrantes|Organizacional|Alta|Alto|Nos apegaremos a las funciones obligatorias del bar y dejar cualquier idea extra o compleja en una lista para el futuro.|
|Curva de aprendizaje con WebSockets/Channels|Técnico|Alta|Alto|Dedicar un tiempo considerable a  investigar a fondo sobre el tema junto tutoriales de antes de codificar el módulo real para evitar retrasos más adelante. |

### Plan de gestión de las comunicaciones

*En nuestro equipo se establecen los siguientes canales de comunicación y ceremonias:*

Sincronización Interna (Equipo):
* Reuniones de Planificación/Retrospectiva: Cada 3 semanas de manera virtual (vía Google Meet o Discord) coincidiendo con el inicio y fin de cada Sprint.
* Sincronizaciones cortas (Dailys): 2 veces por semana vía chat grupal de WhatsApp/Discord para comentar el progreso de cada uno.
* Gestión de tareas: Tablero digital en GitHub Projects para visualizar el estado de los requerimientos (To Do, In Progress, Testing, Done) de los miembros.
Comunicación Externa:
* Se realizarán consultas técnicas y teóricas durante las clases virtuales.
* Se usará el Aula Virtual para el envío de las entregas parciales, mostrando el avance al cierre de cada sprint o para despejar dudas sobre el proyecto.

### Técnicas de Estimación

Para calcular el esfuerzo y la viabilidad de este proyecto,como equipo aplicaremos estas dos técnicas combinadas:
* Planning Poker (Estimación Ágil en Puntos de Historia): Durante la ceremonia del Sprint Planning, cada integrante del equipo se asignará puntaje basados en la secuencia de Fibonacci (1, 2, 3, 5, 8, 13) a cada Task o User Story en base a su complejidad, ambigüedad y esfuerzo requerido, en lugar de estimar en horas cronológicas rígidas.

### Modelo de Cliclo de Vida

**Agil / Scrum:** Trabajo iterativo en sprints cortos

Aplica cuando:
* requisitos cambian
* feedback frecuente
* entregas rápidas

Justificación:
*Se adoptó Scrum porque el cliente necesitaba iteraciones frecuentes y posibilidad de ajustar requerimientos durante todo el desarrollo del producto final.*

### Tareas Técnicas / Desarrollo

1. Código implementado y funcionando
2. Revisión de código realizada
3. Pruebas unitarias aprobadas
4. Integración correcta en la rama principal sin conflictos y sigue la estructura de carpetas definida.
5. Validación funcional por QA o usuario responsable
6. Documentación técnica actualizada
7. El código está correctamente versionado en Git y tiene mensajes de commit claros, atómicos y con prefijos.
8. Se ejecutó Lighthouse y no se obtuvieron valores críticos (<60%) sin justificar.
9. La vista o componente es responsive y funciona correctamente en distintos tamaños de pantalla.
10. Sin efectos críticos abiertos
11. El código está documentado internamente cuando es necesario:
* Nombres claros, comentarios útiles.
* Angular: Se usan comentarios JS Doc o similares para documentar componentes, servicios y métodos clave.
* Django: Los modelos y vistas críticos tienen docstrings claros explicando su propósito y lógica.
12. El código es limpio, legible y sigue las convenciones acordadas: 
* HTML semántico, buenas prácticas en CSS.
* Angular: Se respeta la guía de estilo de Angular (estructura por módulos o feature). Los componentes son modulares y siguen el principio de responsabilidad única(SRP).
* Django: Se siguen las convenciones de Django(estructura de apps, modelos, vistas, templates). Se utiliza el patrón MVT (Model-View-Template).

### Tareas de Documentación (Wiki, DoD, ceremonias, manuales, readme)

* El contenido está completo, claro y redactado correctamente.
* Se usó vocabulario técnico apropiado y sin errores gramaticales ni ortográficos.
* Está alojado en la ubicación correspondiente (Wiki, README).
* Refleja el estado actual del proyecto a la fecha de entrega.
* Fue revisado por otro miembro del equipo.









