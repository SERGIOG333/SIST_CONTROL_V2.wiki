# Descripción del Proyecto
SistControl es un sistema completo de gestión escolar desarrollado para instituciones educativas que necesitan administrar de manera eficiente estudiantes, profesores, cursos y toda la información académica de su institución.
El sistema cuenta con una interfaz web intuitiva y responsive, un backend robusto con API REST, autenticación segura mediante JWT (JSON Web Tokens), y una base de datos MySQL optimizada para el manejo de grandes volúmenes de información educativa.

# Objetivos del Proyecto
## Objetivo General
Desarrollar un sistema integral de gestión escolar que permita a las instituciones educativas administrar de forma eficiente y segura toda la información relacionada con estudiantes, profesores, cursos, padres de familia y usuarios del sistema.

## Objetivos Específicos

Implementar un sistema de autenticación seguro con JWT para proteger la información sensible
Facilitar la gestión de estudiantes, profesores y cursos a través de módulos especializados
Proporcionar un panel de administración intuitivo y responsive que funcione en cualquier dispositivo
Desarrollar una API REST escalable y bien documentada para futuras integraciones
Crear un sistema de roles y permisos flexible para diferentes tipos de usuarios
Automatizar procesos administrativos como la generación de reportes y comunicaciones
Implementar un sistema de asignación de cursos y gestión de relaciones estudiante-curso

# Características Principales
## Módulos Implementados

Dashboard Principal: Panel de control con acceso rápido a todos los módulos del sistema
Gestión de Administradores: Control completo de usuarios administradores del sistema
Gestión de Estudiantes: CRUD completo con información detallada de cada estudiante
Gestión de Profesores: Administración de docentes y su información académica
Gestión de Cursos: Creación y administración de cursos y materias
Gestión de Usuarios: Control de usuarios del sistema con diferentes roles
Gestión de Roles: Definición y asignación de roles y permisos
Estado de Usuario: Control de estados activos/inactivos de usuarios
Cursos y Estudiantes: Asignación y gestión de relaciones entre cursos y estudiantes
Gestión de Padres: Administración de padres/acudientes y su relación con estudiantes

## Seguridad y Autenticación

Sistema de login seguro con validación en frontend y backend
Tokens JWT con expiración de 2 horas
Encriptación de contraseñas con bcrypt
Validación de tokens en cada petición protegida
Middleware de autenticación para rutas protegidas

## Interfaz de Usuario

Diseño responsive que funciona en móviles, tablets y escritorio
Navegación intuitiva mediante sistema de hash routing
Carga dinámica de módulos mediante iframes
Interfaz moderna y fácil de usar
Indicadores visuales de navegación activa

## Backend Robusto

API REST desarrollada con Node.js y Express
Arquitectura MVC (Modelo-Vista-Controlador)
Base de datos MySQL con migraciones versionadas
Middlewares personalizados para validación y autenticación
Gestión de errores centralizada

## Estado Actual del Proyecto
## Completado

Autenticación JWT completamente funcional
Todos los módulos CRUD implementados y operativos
Dashboard con navegación completa entre módulos
Sistema de rutas robusto con hash routing
Base de datos MySQL con todas las tablas necesarias
API REST con todos los endpoints documentados
Interfaz responsive y funcional
Sistema de envío de mensajes Gmail automáticos para notificaciones
Generación de códigos QR únicos para estudiantes (identificación rápida)
Sistema de reportes y estadísticas
Módulo de asistencias

# Tecnologías Utilizadas
# Backend

Node.js - Entorno de ejecución JavaScript
Express - Framework web para Node.js
MySQL - Base de datos relacional
JWT (jsonwebtoken) - Autenticación mediante tokens
bcrypt - Encriptación de contraseñas
dotenv - Gestión de variables de entorno

# Frontend

HTML5 - Estructura de las páginas
CSS3 - Estilos y diseño responsive
JavaScript (Vanilla) - Lógica del cliente
Fetch API - Comunicación con el backend


## Información de Contacto

Desarrollador: Sergio Gómez
Repositorio: [github.com/SERGIOG333/SIST_CONTROL_V2](https://github.com/SERGIOG333/SIST_CONTROL_V2)
Versión Actual: 1.0
Última Actualización: 2024


Licencia
Este proyecto está bajo la Licencia MIT. Consulta el archivo LICENSE para más detalles.