## 1- Flujo Operativo - Secuencia del Sistema

Este es el flujo pensado para el proyecto desde que el mozo visualiza o abre una mesa, lo que permite controlar el salón y calcular los gastos automáticamente. Al confirmar un pedido, las comandas pasan de forma directa al área de servicio (cocina o barra), donde el mozo monitorea su estado en un mapa secundario para retirarlas cuando estén listas. Finalmente, todo el ciclo concluye con el cierre de las mesas, integrando además el control y la visualización de estas gestiones desde la administración.

<img width="1920" height="1080" alt="diagrama de flujo" src="https://github.com/user-attachments/assets/1a6ca70e-b780-4878-bdb8-40bbcb3e6238" />

## 2-  Diagrama de Gantt - SGMB
gantt
    dateFormat  YYYY-MM-DD
    title Cronograma de Trabajo - Agosto
    
    section Análisis y Diseño
    Documento de requisitos funcionales   :done, req, 2026-08-01, 2026-08-10
    Wireframes de baja fidelidad          :done, wire, 2026-08-05, 2026-08-15

    section Desarrollo e Integración
    API y frontend integrados             :active, api, 2026-08-10, 2026-08-25
    Actualización del diagrama de Gantt   :done, gantt_up, 2026-08-20, 2026-08-26

    section Hitos / Próxima Entrega
    Dockerización básica en desarrollo    :crit, dock, 2026-08-24, 2026-08-31

## 3- Product Backlog

[Link: **Product Backlog: Historia de usuario y criterios de aceptación**](https://docs.google.com/spreadsheets/d/1Z3ZZQBKieQn3NOUaCt6vKerRJ7j4_3Tb/edit?usp=sharing&ouid=117130820869309836607&rtpof=true&sd=true)

## 4- Diagrama Modelo Relacional BD
<img width="1240" height="1754" alt="modelo-logico-relacional_page-0001" src="https://github.com/user-attachments/assets/534e03bb-5c0b-4dfa-9571-92c3d3138878" />
<img width="1240" height="1754" alt="modelo-logico-relacional_page-0002" src="https://github.com/user-attachments/assets/2cf45737-19bb-41ec-89ed-86d30cbe296b" />

## 5- Diagrama MongoDB
<img width="1240" height="1754" alt="Diagrama mongoDB drawio_page-0001" src="https://github.com/user-attachments/assets/cc08f1b8-3842-4aa0-9f00-fe0ded320062" />

## 6- Colecciones MongoDB
<img width="1240" height="1355" alt="Coleccion_mogoDB_page-0001" src="https://github.com/user-attachments/assets/bc6712f9-e89d-4921-a8f6-d26ca3db2dcb" />
En la conversión del modelo relacional a MongoDB se definieron cuatro colecciones principales: Usuarios, Mesas, Productos y Pedidos.

La entidad DetallePedido no se modeló como una colección independiente, sino que fue embebida dentro de la colección Pedidos mediante un arreglo de documentos denominado "detalles". Esta decisión se basa en que los detalles de un pedido no tienen sentido por sí solos y siempre se consultan junto con el pedido al que pertenecen.

Las colecciones Usuarios, Mesas y Productos se mantienen independientes porque representan entidades con ciclo de vida propio y son reutilizadas por múltiples pedidos. Por este motivo se utilizan referencias mediante ObjectId.

Esta estructura aprovecha las ventajas de MongoDB al reducir la necesidad de realizar consultas complejas equivalentes a JOINs, mejorando el rendimiento y simplificando la recuperación de información relacionada con los pedidos.

## 7- Diagrama caso de Uso
<img width="2807" height="790" alt="Diagrama de caso de uso- Open Code" src="https://github.com/user-attachments/assets/95c3ebac-c16b-4bc3-87b0-85f54ed20a83" />

## 8- Paleta de colores
<img width="900" height="1600" alt="paletta_de_colores" src="https://github.com/user-attachments/assets/002acbdb-868a-4d7a-9884-64a7856cd3b4" />

## 9- Estructura del Frontend (Sprint 1)

Wireframes de las principales pantallas del sistema, contemplando los breakpoints de Mobile, Tablet y Desktop.

**Registro de Usuario**
Pantalla de creación de cuenta con selección de rol de acceso (Cocina, Barra, Mozo, Administrador).
<img width="1173" height="580" alt="image" src="https://github.com/user-attachments/assets/35301469-6cda-49e9-9944-2c399dfa52ef" />
<img width="889" height="581" alt="image" src="https://github.com/user-attachments/assets/6c892f5b-9ca1-461c-9ef4-92731b882f00" />

**Inicio de Sesión**
Pantalla de login con selección de rol y accesos a registro y recuperación de contraseña.
<img width="1084" height="580" alt="image" src="https://github.com/user-attachments/assets/8bd38e25-30ae-4514-bad1-5c2d4b9c6194" />
<img width="894" height="584" alt="image" src="https://github.com/user-attachments/assets/f680bae8-a249-454d-a11f-3ff70f2ec46e" />

**Detalle de Mesa**
Pantalla de gestión de pedidos por mesa: catálogo de productos, pedido actual, estado del pedido y acciones de confirmación/cierre.
<img width="1169" height="580" alt="image" src="https://github.com/user-attachments/assets/22fb0159-be61-41dc-be6e-2302c463bc4f" />
<img width="965" height="600" alt="image" src="https://github.com/user-attachments/assets/6b9eaa38-fbe6-4388-a8ee-61b1bc29a6f6" />


## 10- Documentación de la Interfaz de Usuario (Sprint 2)

*Documentación ampliada de la interfaz correspondiente a la Evidencia 4 (Sprint 2). El ítem **9- Estructura del Frontend** más arriba corresponde a la versión inicial de wireframes del Sprint 1.*

### Stack tecnológico del Frontend

| Tecnología | Uso en el proyecto |
|---|---|
| Angular 20 | Framework principal (standalone components, Angular Router, Forms) |
| TypeScript | Lenguaje de desarrollo del frontend |
| Bootstrap 5.3.8 | Grid, formularios, utilidades base; convive con las clases propias `sgmb-*` |
| Bootstrap Icons | Iconografía de toda la interfaz |
| RxJS | Manejo de flujos asíncronos y estado reactivo |
| Angular Router | Ruteo entre pantallas (`/`, `/registro`, `/recupero-password`, `/dashboard`, `/mesas`, `/pedidos`, `/comandas`, `/caja`, `/producto`) |

Estructura por carpetas: `features/` (auth, home/dashboard, mesas, mesas/pedidos, comandas, caja, producto), `layouts/` (navbar, footer), `guards/`, `interceptors/`, `services/`, `models/`.

### Guía de estilos (Design Kit)

#### Paleta de colores

**Colores de marca:**

| Token | Hex | Uso |
|---|---|---|
| `--sgmb-brown` | `#8b6f47` | Color primario: navbar, botones principales, títulos, foco |
| `--sgmb-brown-dark` | `#765a38` | Hover de elementos marrones |
| `--sgmb-brown-light` | `#a98e72` | Acentos sobre fondo claro |
| `--sgmb-bg` | `#f7f1eb` | Fondo general de la app |
| `--sgmb-bg-sidebar` | `#f1e3d0` | Fondo del sidebar del dashboard |
| `--sgmb-white` / `--sgmb-black` | `#ffffff` / `#161616` | Blanco de tarjetas / negro de texto |

**Colores de estado (feedback):**

| Token | Hex | Uso |
|---|---|---|
| `--sgmb-green` | `#39a447` | Mesa disponible, pedido listo, confirmar/guardar |
| `--sgmb-green-dark` | `#2f7d35` | Hover de botones verdes |
| `--sgmb-orange` | `#f28b18` | Mesa reservada, pedido en preparación |
| `--sgmb-red` | `#e52c2c` | Mesa ocupada, pedido pendiente, liberar/eliminar |
| `--sgmb-blue` | `#1764bd` | Tarjeta "Barra" del dashboard |

**Neutros / bordes:**

| Token | Hex | Uso |
|---|---|---|
| `--sgmb-border` | `#b79570` | Bordes de paneles, tabs, inputs |
| `--sgmb-border-light` | `#dfd2c4` | Bordes suaves entre filas y tarjetas |

#### Tipografía

| Familia | Uso |
|---|---|
| Georgia / Times New Roman (serif) | Identidad: body base, formularios de autenticación, títulos de paneles y tabs |
| Arial / sans-serif | UI funcional: navbar, footer, tarjetas del dashboard, tablas, comandas, badges |

**Escala de referencia**

| Elemento | Tamaño | Peso |
|---|---|---|
| Título de bienvenida (Dashboard) | clamp(48px, 5vw, 82px) | 400 |
| H1 de página | 42px | Regular, color brown |
| Título de panel/card (h2) | 23–29px | Regular/bold |
| Subtítulo de sector/tab (h3) | 17–20px | Regular |
| Texto de cuerpo | 13–17px | Regular |
| Texto pequeño / metadatos | 10–14px | Regular, gris |

#### Espaciado y layout

- Ancho máximo de contenido: 1440–1500px (páginas), 1240px (cards dashboard), 1170px (comandas).
- Padding estándar de página: `68px 55px 45px` (desktop) → `35px 18px` (mobile).
- Gap entre tarjetas: 38–55px en grillas principales, 10–24px en grillas densas.
- Border-radius: 5–9px en tarjetas/botones; 24–25px en tabs y selectores tipo píldora.
- Sombra estándar (`--sgmb-shadow`): `0 1px 4px rgba(75, 51, 27, .16)`.

#### Botones

| Variante | Color | Uso |
|---|---|---|
| Primario (marca) | `--sgmb-brown` / hover `--sgmb-brown-dark` | Iniciar sesión, agregar producto, editar |
| Confirmar / Guardar | `--sgmb-green` / hover `--sgmb-green-dark` | Confirmar pedido, confirmar cobro, guardar producto |
| Cancelar / Liberar / Eliminar | Rojo (`#e52c2c` / `#ec3030`) | Liberar mesa, cerrar mesa, eliminar producto |
| Secundario (outline) | Blanco con borde `--sgmb-border` | Cancelar formulario, paginación |

#### Tarjetas (cards)

- **Dashboard card**: ícono circular por módulo (Mesas=verde, Cocina=naranja, Barra=azul, Caja=rojo), título, descripción y botón al pie.
- **Summary card**: ícono cuadrado + valor numérico + etiqueta (resúmenes de Mesas y Caja).
- **Table card (mesa)**: color por estado (verde=disponible, rojo=ocupada, naranja=reservada), número, capacidad y acciones rápidas.
- **Order card (comanda)**: ícono de mesa por estado, horario, detalle de ítems, comentarios y botón de acción.

#### Estados y badges

| Estado | Color | Aparece en |
|---|---|---|
| Disponible / Listo / Pagado | Verde | Mesas, comandas, pagos |
| Ocupada / Pendiente | Rojo | Mesas, comandas |
| Reservada / En preparación | Naranja | Mesas, comandas |
| Atención | Rojo/naranja claro (badge) | Caja — cobros pendientes |

#### Iconografía

Bootstrap Icons (`bi bi-*`) en todos los módulos: `bi-grid-3x3-gap` (mesas), `bi-cup-hot`/`egg-fried` (cocina), `bi-cup-straw` (barra), `bi-cash-stack`/`cash-coin` (caja), `bi-box-seam` (productos), `bi-people` (usuarios), `bi-bar-chart` (reportes), `bi-shield-check` (auditoría).

#### Breakpoints responsive

| Breakpoint | Ajustes principales |
|---|---|
| ≤ 1200px | Resúmenes de 4 a 2 columnas; layout de mesas + pedido se angosta |
| ≤ 992px | Tablet: se mantiene layout de dos columnas en Mesas con menor gap |
| ≤ 768px | Mobile: sidebar oculto, cards a 1 columna, tabs a ancho completo |
| ≤ 480px | Mobile pequeño: se ocultan estados secundarios, íconos más chicos |

### Pantallas del sistema (Wireframes)


#### 1. Login (Inicio de sesión)

- **Ruta:** `/`
- **Rol / acceso:** Todos los roles (Mozo, Cocina, Barra, Administrador)
- **Descripción:** Punto de entrada a la aplicación. Permite ingresar usuario/contraseña y seleccionar el rol de acceso. Da paso a Registro y Recupero de contraseña.
- **Componentes:** Formulario centrado sobre fondo beige (`#ead8bd`) · Campos usuario/contraseña · Selector de rol (4 botones) · Botón "Iniciar sesión" · Enlaces a Registro y Recupero.
- **Estados:** Rol activo (fondo marrón) · Error de credenciales (a incorporar).

<img width="1046" height="722" alt="image" src="https://github.com/user-attachments/assets/6ad7b18e-c514-4123-a53f-2f17b8f1c703" />

#### 2. Registro de cuenta

- **Ruta:** `/registro`
- **Rol / acceso:** Todos los roles
- **Descripción:** Alta de nuevos usuarios con selección de rol de acceso.
- **Componentes:** Nombre completo, email/usuario, contraseña y confirmación · Selector de rol · Botón "Registrarse" · Enlace a Login.

<img width="1045" height="725" alt="image" src="https://github.com/user-attachments/assets/82ac6450-8577-487d-a13a-6786fe761a3a" />

#### 3. Recuperar contraseña

- **Ruta:** `/recupero-password`
- **Rol / acceso:** Todos los roles
- **Descripción:** Pantalla simplificada para iniciar el flujo de recuperación vía email.
- **Componentes:** Texto explicativo · Campo de email · Botón de envío.

<img width="1155" height="475" alt="image" src="https://github.com/user-attachments/assets/9abbfb5d-082b-4682-a853-c7d96b29e044" />

#### 4. Dashboard (Panel de bienvenida)

- **Ruta:** `/dashboard`
- **Rol / acceso:** Todos los roles autenticados
- **Descripción:** Pantalla de aterrizaje tras el login, con accesos directos a los 4 módulos operativos.
- **Componentes:** Navbar con buscador global y usuario · Mensaje de bienvenida · 4 tarjetas: Mesas (verde), Cocina (naranja), Barra (azul), Caja (rojo).

<img width="1272" height="800" alt="image" src="https://github.com/user-attachments/assets/834dbd02-00de-4913-9d7e-f2dcc803bb7b" />

#### 5. Administración de Mesas

- **Ruta:** `/mesas`
- **Rol / acceso:** Mozo / Administrador
- **Descripción:** Gestión del salón: estado de mesas por sector, resumen de ocupación, reservas próximas y panel de pedido de la mesa seleccionada.
- **Componentes:** Tabs Mesas/Reservas · Resúmenes (total, disponibles, reservadas, ocupadas) · Grilla de mesas por sector (Salón Principal, Terraza, VIP) · Panel de pedido lateral · Formulario de nueva reserva.
- **Estados:** Disponible (verde) · Ocupada (rojo) · Reservada (naranja).

<img width="1274" height="803" alt="image" src="https://github.com/user-attachments/assets/a40e1fbd-deb0-43d4-9ce8-dbefba9b86f7" />

#### 6. Panel de Pedido de Mesa

- **Ruta:** `/pedidos` (componente embebido en Mesas)
- **Rol / acceso:** Mozo / Administrador
- **Descripción:** Panel lateral que administra el pedido de una mesa: productos por categoría (Barra/Cocina), cantidades y total.
- **Componentes:** Encabezado con N° de mesa y cierre · Categorías colapsables Barra/Cocina · Controles +/- y eliminar por producto · Botón "Agregar producto" · Total · Botones "Confirmar pedido" y "Cerrar mesa".

<img width="1157" height="647" alt="image" src="https://github.com/user-attachments/assets/a627d902-733e-4b00-b869-03fb6271fa45" />

#### 7. Comandas de Servicio (Cocina / Barra)

- **Ruta:** `/comandas`
- **Rol / acceso:** Cocina / Barra
- **Descripción:** Tablero kanban de comandas en tres columnas por estado, con selector Cocina/Barra.
- **Componentes:** Navegación secundaria de módulos · Selector Cocina/Barra · Columnas Pendientes (rojo), En preparación (naranja), Listos (verde) · Tarjeta de comanda con mesa, hora, ítems, observaciones y acción.

<img width="1195" height="750" alt="image" src="https://github.com/user-attachments/assets/bea06c98-1cc2-4889-bb65-38259f42bbf8" />

#### 8. Gestión de Cobros (Caja)

- **Ruta:** `/caja`
- **Rol / acceso:** Administrador / Caja
- **Descripción:** Cobros pendientes por mesa y cierre de caja del turno.
- **Componentes:** Tabs Cobros/Cierre de caja · Resumen (pendientes, cobros del turno, mesas liberadas) · Listado de mesas por cobrar · Detalle de cobro (productos, subtotal, propina, total) · Método de pago e importe recibido · Botones "Confirmar cobro" y "Liberar mesa".

<img width="1192" height="750" alt="image" src="https://github.com/user-attachments/assets/52609a69-7527-4a73-9120-99e5627f64fd" />

#### 9. Gestión de Productos

- **Ruta:** `/producto`
- **Rol / acceso:** Administrador
- **Descripción:** ABM de productos del menú.
- **Componentes:** Buscador y filtro por categoría · Tabla (nombre, categoría, precio, estado, acciones) · Paginación · Botón "Agregar producto" · Formulario de alta/edición.
- **Estados:** Disponible / No disponible.

<img width="1159" height="543" alt="image" src="https://github.com/user-attachments/assets/82aca459-2b00-4356-9184-0d3149baed49" />


## 11- Requerimientos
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
* RMF07 - El sistema debe implementar control de acceso basado en roles y permisos.








