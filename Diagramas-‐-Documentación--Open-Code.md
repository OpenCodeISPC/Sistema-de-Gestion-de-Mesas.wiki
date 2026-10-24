## 1- Flujo Operativo - Secuencia del Sistema

Este es el flujo pensado para el proyecto desde que el mozo visualiza o abre una mesa, lo que permite controlar el salón y calcular los gastos automáticamente. Al confirmar un pedido, las comandas pasan de forma directa al área de servicio (cocina o barra), donde el mozo monitorea su estado en un mapa secundario para retirarlas cuando estén listas. Finalmente, todo el ciclo concluye con el cierre de las mesas, integrando además el control y la visualización de estas gestiones desde la administración.

<img width="1920" height="1080" alt="diagrama de flujo" src="https://github.com/user-attachments/assets/1a6ca70e-b780-4878-bdb8-40bbcb3e6238" />
<img width="962" height="445" alt="image" src="https://github.com/user-attachments/assets/d7b57b27-28d7-46f7-be4b-83c8a2fef913" />


## 2-  Diagrama de Gantt - SGMB
<img width="1296" height="831" alt="diagrama-gantt" src="https://github.com/user-attachments/assets/37f38217-e528-42d0-bd94-e539a6b2e7c0" />

## 3- Product Backlog

[Link: **Product Backlog: Historia de usuario y criterios de aceptación**](https://docs.google.com/spreadsheets/d/1Z3ZZQBKieQn3NOUaCt6vKerRJ7j4_3Tb/edit?usp=sharing&ouid=117130820869309836607&rtpof=true&sd=true)

## 4- Diagrama Modelo Relacional BD
<img width="1240" height="1754" alt="modelo-logico-relacional drawio-2_page-0001" src="https://github.com/user-attachments/assets/7c5db93c-4301-441b-83ef-caaf88550fc6" />
<img width="1240" height="1754" alt="modelo-logico-relacional drawio-2_page-0002" src="https://github.com/user-attachments/assets/0f0eecab-e890-42c5-8db6-2483aee0d3ae" />

## 5- Diagrama MongoDB
<img width="1240" height="1754" alt="Diagrama mongoDB drawio_page-0001" src="https://github.com/user-attachments/assets/cc08f1b8-3842-4aa0-9f00-fe0ded320062" />

## 6- Colecciones MongoDB
En la conversión del modelo relacional a MongoDB se definieron cuatro colecciones principales: Usuarios, Mesas, Productos y Pedidos.

La entidad DetallePedido no se modeló como una colección independiente, sino que fue embebida dentro de la colección Pedidos mediante un arreglo de documentos denominado "detalles". Esta decisión se basa en que los detalles de un pedido no tienen sentido por sí solos y siempre se consultan junto con el pedido al que pertenecen.

Las colecciones Usuarios, Mesas y Productos se mantienen independientes porque representan entidades con ciclo de vida propio y son reutilizadas por múltiples pedidos. Por este motivo se utilizan referencias mediante ObjectId.

Esta estructura aprovecha las ventajas de MongoDB al reducir la necesidad de realizar consultas complejas equivalentes a JOINs, mejorando el rendimiento y simplificando la recuperación de información relacionada con los pedidos.

<img width="1240" height="1355" alt="Coleccion_mogoDB_page-0001" src="https://github.com/user-attachments/assets/bc6712f9-e89d-4921-a8f6-d26ca3db2dcb" />

## 7- Diagrama caso de Uso
<img width="2807" height="790" alt="Diagrama de caso de uso- Open Code" src="https://github.com/user-attachments/assets/95c3ebac-c16b-4bc3-87b0-85f54ed20a83" />

## 8- Paleta de colores
<img width="900" height="1600" alt="paletta_de_colores" src="https://github.com/user-attachments/assets/002acbdb-868a-4d7a-9884-64a7856cd3b4" />


## 9- Requerimientos
 Funcionales: 

*  RF01 - El sistema debe permitir visualizar las mesas del restaurante.
*  RF02 - El sistema debe mostrar el estado de cada mesa(libre, ocupada, reservada).
*  RF03 - El sistema debe actualizar el estado de las mesas en tiempo real cuando se produzcan cambios.
*  RF04 - El sistema debe mostrar los pedidos pendientes en las áreas de preparación(cocina y barra)
*  RF05 - El sistema debe permitir asociar pedidos a una mesa.
*  RF06 -El sistema debe permitir marcar una mesa como disponible o no disponible.
*  RF07 -El sistema debe registrar los pagos realizados por cada mesa, incluyendo importe, fecha y método de pago.

 No Funcionales:

*  RNF01 - El sistema debe requerir autenticación mediante usuario y contraseña
*  RNF02 - El sistema debe mostrar las mesas en menos de dos segundos
*  RNF03 - La interfaz debe ser compatible con dispositivos móviles utilizados por los mozos
*  RNF04 - El sistema debe mantener una disponibilidad mínima del 99% durante el horario de operación
*  RNF05 - Un usuario nuevo debe poder realizar las operaciones básicas luego de una capacitación inicial de no más de 15 minutos
*  RNF06 - El sistema debe responder a cualquier acción del usuario en menos de 3 segundos bajo condiciones normales de uso.
*  RMF07 - El sistema debe implementar control de acceso basado en roles y permisos.


## 10- Informe de Avance-Sprint 4

**Proyecto:** SGMB (Sistema de Gestión de Mesas para Bares)
**Equipo: OpenCode
**Project Manager Aldo A Minoldo(Sprint 4):
**Periodo: Septiembre - Octubre 2026

## 10.1. Resumen del Sprint
El Sprint 4 se enfocó en la integración final, orquestación del entorno y aseguramiento de calidad (accesibilidad).

## 10.2. Planificado vs. Logrado

**Planificado:**
- Despliegue orquestado con Docker Compose (Postgres, Mongo, Redis, Backend, Frontend).
- Ejecución automática de migraciones y seeds al arrancar los contenedores.
- Pruebas de accesibilidad y correcciones WCAG (Nivel A mínimo).
- Preparación del Product Backlog final.

**Logrado (100%):**
- El archivo `docker-compose.yml` levanta toda la infraestructura correctamente.
- Se alcanzaron métricas de 95/100 en Lighthouse (vistas de Login y Mesas).
- Se solucionaron los errores de accesibilidad manual (BUG#10, BUG#11, BUG#12).

**Pendiente:**
- Ninguno (Sprint cerrado exitosamente).

## 10.3. Problemas Enfrentados y Soluciones
- **Variables de Entorno:** El compose fallaba inicialmente porque git ignora el `.env.desarrollo`. Se solucionó utilizando un archivo `.env.example` y documentando el paso en el README.
- **Accesibilidad:** Se detectaron problemas de contraste y foco. Se corrigieron en los commits del 14-15/10.

## 10.4. Estado de Riesgos

| Riesgo | Impacto | Probabilidad | Estado / Mitigación |
| :--- | :--- | :--- | :--- |
| Incompatibilidad de puertos locales en Docker | Alto | Media | Mitigado. Se unificaron los mapeos en el compose. |
| Retraso por baja participación de un integrante | Alto | Alta | Ocurrido. Se redistribuyó la carga de trabajo en la segunda semana. |

## 10.5. Seguimiento del Gantt (Porcentaje de Avance)
- Orquestación Docker Compose: 100%
- Automatización de Migraciones/Seeds: 100%
- Auditoría Lighthouse y WAVE: 100%
- Corrección de Bugs (#10, #11, #12): 100%
- Actualización de Documentación: 100%








