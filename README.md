# 🎓 EduCore ERP - Backend API

![C#](https://img.shields.io/badge/c%23-%23239120.svg?style=for-the-badge&logo=c-sharp&logoColor=white)
![.Net](https://img.shields.io/badge/.NET-5C2D91?style=for-the-badge&logo=.net&logoColor=white)
![Entity Framework Core](https://img.shields.io/badge/Entity%20Framework%20Core-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC292B?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)

## 📝 Descripción del Proyecto
**EduCore** es un sistema de planificación de recursos empresariales (ERP) diseñado para la gestión académica de instituciones de educación superior. Este repositorio contiene el desarrollo de la arquitectura Backend (MVP), enfocada en proveer una API robusta, escalable y segura para la administración de estudiantes, docentes, programas académicos e inscripciones.

## 🏗️ Arquitectura y Patrones de Diseño
El proyecto está construido bajo los lineamientos de **Clean Architecture** y principios **SOLID**, garantizando un alto nivel de mantenibilidad:
* **Patrón Repositorio:** Abstracción de la capa de acceso a datos mediante interfaces (ej. `IEstudianteRepository`), facilitando la inyección de dependencias y el testing.
* **Programación Asíncrona:** Implementación profunda de `Task<>` y métodos `Async` para optimizar el rendimiento y la concurrencia del servidor.
* **Code-First & Migrations:** Gestión del esquema de base de datos directamente desde los modelos de dominio usando Entity Framework Core.
* **Auditoría de Datos:** Implementación de interfaces de comportamiento (`IAuditable`) para el control de ciclo de vida de los registros (Soft Delete, Trazabilidad).

## 🚀 Módulos Principales (MVP)
1.  **Módulo de Seguridad:** Gestión de credenciales, roles y acceso de usuarios.
2.  **Módulo Académico:** Administración de Programas, Cursos, Sedes y Salones.
3.  **Módulo de Actores:** Gestión integral del ciclo de vida de Estudiantes y Docentes mediante abstracción y herencia orientada a objetos.

## 📄 Diagrama de Base de Datos (DER)
![Diagrama de Entidad Relación de EduCore ERP](./edu-core-db-diagram.png)

## 🛠️ Configuración Local
Para ejecutar este proyecto en un entorno de desarrollo local:
1. Clonar el repositorio: `git clone https://github.com/tu-usuario/EduCore-ERP.git`
2. Configurar la cadena de conexión a SQL Server en `appsettings.json`.
3. Ejecutar las migraciones de Entity Framework: `Update-Database`.
4. Compilar y ejecutar la solución en Visual Studio.

---
**Autor:** Johann Arley Cruz Méndez | Backend Analyst 
* [Perfil de GitHub](https://github.com/tu-usuario)
* [LinkedIn](https://linkedin.com/in/tu-perfil)
