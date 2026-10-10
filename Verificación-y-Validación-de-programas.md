A continuacion se podran encontrar los siguientes documentos de VyV del grupo Open Code: 

## 1 - Plan de Pruebas: [Plan](https://docs.google.com/document/d/1JUtgVj_ohKm7VBDROwaLa3D21s8Y5I2QSbmfAcZgP8Y/edit?tab=t.0)

## 2- Plantilla de Plan de Pruebas: [Plantilla](https://docs.google.com/document/d/1tBYYgWhB_-sMCHVJ_v5IUFg3qJlyPA2J/edit)

## 3- Plantilla Test Case: [Test](https://docs.google.com/spreadsheets/d/1ogXqJi79LysJbdkv557PKZ3F4Nd97Gxm/edit?gid=1952750266#gid=1952750266)

## 4- Plantilla de Reportes de Bugs: [Reportes](https://docs.google.com/document/d/1cdZwnZwh8ZBCiY8yxbNXpQHoaRFHH9VI/edit)

## 5- Suite de tests del backend (DRF PostgreSQL)

<details>
<summary><b>Haz clic aquí para ver el reporte de pruebas detallado</b></summary>

<br>

**Reporte de Pruebas Automatizadas Backend (Sprint 4)**

Este documento detalla cómo la suite de pruebas implementada para el módulo Productos cumple con los requerimientos de la cátedra (AUT-BE-01 a AUT-BE-06).

*** Cumplimiento de Requerimientos (AUT-BE)**

**AUT-BE-01: Framework de Pruebas y Arquitectura**
* **Implementación:** Se utilizó la clase `APITestCase` nativa de Django REST Framework, aplicando el patrón AAA (Arrange, Act, Assert) en los 12 casos de prueba. Las rutas se resuelven dinámicamente mediante `reverse()`.

**AUT-BE-02: Ejecución contra motor de Base de Datos Real**
* **Implementación:** Los tests no utilizan SQLite de memoria, sino que corren directamente dentro del contenedor Docker (`sgmb_backend`), creando y destruyendo una base de datos temporal `test_...` en el motor PostgreSQL aislando los datos de producción.

**AUT-BE-03: Reporte de Cobertura (Coverage)**
* **Implementación:** Se integró la librería `coverage.py`. La evidencia se exportó exitosamente utilizando el comando `coverage html`, generando el reporte visual en el directorio `htmlcov/` con el porcentaje de código backend validado.

**AUT-BE-04: Cobertura de Flujo Completo (CRUD)**
* **Implementación:** Se verificaron todos los endpoints (GET, POST, PUT, PATCH, DELETE) y se validaron los códigos de estado HTTP correspondientes a los casos felices (200 OK, 201 Created, 204 No Content).

**AUT-BE-05: Autenticación, Autorización y Roles**
* **Implementación:** Se implementó `force_authenticate` evaluando el comportamiento de la API frente a usuarios Anónimos (401), Cajeros y Administradores.
* **Nota de Calidad:** El test `test_02_crear_producto_sin_permisos_403` demostró su valor al detectar una vulnerabilidad (Bug #007) donde usuarios con rol Cajero podían crear productos (201 en lugar de 403). La vista fue parcheada exitosamente.

**AUT-BE-06: Validaciones Negativas y Edge Cases**
* **Implementación:** Se forzaron errores de validación de negocio interceptando los Status 400 Bad Request en casos como:
  * Precio unitario negativo.
  * Stock negativo.
  * Payload incompleto (faltan datos obligatorios).
  * Métodos no permitidos (Status 405).

**Print de pantalla**
<img width="1733" height="490" alt="reporte_coverage_backend" src="https://github.com/user-attachments/assets/dda546c9-f4d4-4893-9f0b-757fb4e37256" />
* 🔗 <b><a href="https://drive.google.com/file/d/1V7zc3LGhXTWxPUmUVcepxaTq-gW-Chu8/view?usp=sharing" target="_blank">Haz click aquí para ver/descargar el reporte HTML completo</a></b>
</details>




