# Infraestructura Integral de TI y Plataforma Web Centralizada para CreviArena eSports

- **Ciclo Formativo:** CFGS Administración de Sistemas Informáticos en Red (2.º ASIR)
- **Módulo:** Proyecto Intermodular (PIMAS) — Resultado de Aprendizaje 1 (RA1)
- **Organización:** Asociación Juvenil y Liga Competitiva CreviArena eSports (Crevillent)
- **Autor/a:** [Abraham Cano Abellan]
- **Tutor/a:** [Maria Lidia Amor Pintado]
- **Fecha:** Curso 2025-2026

## Resumen del Proyecto

**CreviArena eSports** es una asociación juvenil de Crevillent dedicada a la organización de torneos online y competiciones presenciales de deportes electrónicos en el entorno del Baix Vinalopó. Pese al rápido crecimiento de equipos inscritos y audiencia en directo, la entidad carece de infraestructura tecnológica propia: las inscripciones, horarios, actas arbitrales y clasificaciones se gestionan manualmente mediante formularios aislados, redes sociales y hojas de cálculo compartidas, generando errores en los cruces, vulnerabilidades en los datos personales y caídas durante las jornadas de competición.

Este proyecto tiene como objetivo diseñar, implementar y securizar desde cero una infraestructura completa de Tecnologías de la Información para CreviArena eSports desplegada sobre **Docker (Docker Compose)** y sistemas **GNU/Linux (Ubuntu Server)**. La solución integra servicios de red esenciales (DNS, SSH, FTP), un servidor web **Apache**, un sistema gestor de bases de datos relacional (**MySQL**) y una plataforma web centralizada desarrollada sobre **WordPress** y **PHP**.

El sistema ofrecerá un portal público con clasificaciones y cuadros de torneos actualizados, inscripción automatizada de equipos, paneles privados con control de acceso por roles (administradores, árbitros y capitanes) y medidas de seguridad perimetral (cortafuegos UFW, aislamiento de red interna para la base de datos, cifrado HTTPS/SSL y copias de seguridad automatizadas), integrando de forma práctica todos los módulos de 2.º de ASIR.
