A continuacion se podran encontrar los siguientes documentos de VyV del grupo Open Code: 

## 1 - Plan de Pruebas: [Plan](https://docs.google.com/document/d/1JUtgVj_ohKm7VBDROwaLa3D21s8Y5I2QSbmfAcZgP8Y/edit?tab=t.0)

## 2- Plantilla de Plan de Pruebas: [Plantilla](https://docs.google.com/document/d/1tBYYgWhB_-sMCHVJ_v5IUFg3qJlyPA2J/edit)

## 3- Plantilla Test Case: [Test](https://docs.google.com/spreadsheets/d/1ogXqJi79LysJbdkv557PKZ3F4Nd97Gxm/edit?gid=1952750266#gid=1952750266)

## 4- Plantilla de Reportes de Bugs: [Reportes](https://docs.google.com/document/d/1cdZwnZwh8ZBCiY8yxbNXpQHoaRFHH9VI/edit)

## 5- Suite de tests del backend (DRF PostgreSQL)

**Reporte de Pruebas Automatizadas Backend (Sprint 4)**

Este documento detalla cómo la suite de pruebas implementada para el módulo Productos cumple con los requerimientos de la cátedra (AUT-BE-01 a AUT-BE-06).

### Cumplimiento de Requerimientos (AUT-BE)

**AUT-BE-01: Framework de Pruebas y Arquitectura**
* **Implementación:** Se utilizó la clase `APITestCase` nativa de Django REST Framework, aplicando el patrón AAA (Arrange, Act, Assert) en los 12 casos de prueba. Las rutas se resuelven dinámicamente mediante `reverse()`.

**AUT-BE-02: Ejecución contra motor de Base de Datos Real**
* **Implementación:** Los tests no utilizan SQLite de memoria, sino que corren directamente dentro del contenedor Docker (`sgmb_backend`), creando y destruyendo una base de datos temporal `test_...` en el motor PostgreSQL aislando los datos de producción.

**AUT-BE-03: Reporte de Cobertura (Coverage)**
* **Implementación:** Se integró la librería `coverage.py`. La evidencia se exportó exitosamente utilizando el comando `coverage html`, generando el reporte visual en el directorio `htmlcov/` con el porcentaje de código backend validado.

**AUT-BE-04: Cobertura de Flujo Completo (CRUD)**





