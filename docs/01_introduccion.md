# 1. Introducción y Caracterización del Reto

## 1.1. Caracterización del Reto (RA1.1)

### 1.1.1. Título del reto
**Infraestructura integral de TI y plataforma web centralizada para la gestión de torneos y ligas de eSports (CreviArena eSports).**

### 1.1.2. Contexto de la organización
**CreviArena eSports** es una asociación juvenil y entidad organizadora de competiciones de deportes electrónicos de ámbito local y comarcal (Crevillent y entorno del Baix Vinalopó). A lo largo de la temporada organiza ligas regulares, torneos relámpago online y eventos presenciales en distintos videojuegos competitivos, reuniendo a decenas de equipos amateur y semiprofesionales.

Hasta la fecha, la organización ha gestionado su actividad de forma artesanal: las inscripciones de equipos se recogen mediante formularios sueltos, los horarios y emparejamientos se comunican por redes sociales o canales de mensajería instantánea y los resultados de las partidas se anotan manualmente en hojas de cálculo compartidas. Con el crecimiento en el número de participantes, patrocinadores y espectadores en directo, este modelo de gestión ha quedado desbordado.

### 1.1.3. Problemática o necesidad
El crecimiento de las competiciones organizadas por CreviArena eSports ha puesto de manifiesto una serie de problemas operativos que afectan tanto a los organizadores como a los participantes y al público:

* **Dispersión y duplicidad de la información:** Los datos de inscripción de equipos, plantillas de jugadores, horarios y actas de partidas están repartidos en múltiples hojas de cálculo y chats sin un criterio unificado, lo que provoca errores en los cruces y pérdida de historial competitivo.
* **Falta de transparencia y actualización en tiempo real:** Los jugadores y aficionados no disponen de un punto oficial único donde consultar clasificaciones actualizadas, cuadros de eliminatorias o estadísticas tras finalizar cada jornada.
* **Ineficiencia en el arbitraje y validación de resultados:** Los árbitros carecen de un canal formal y seguro para registrar resultados oficiales y evidencias de las partidas, generando retrasos y reclamaciones entre capitanes de equipo.
* **Ausencia de control de acceso y protección de datos:** La información personal de los jugadores inscritos (nombres, correos electrónicos, identificadores de juego) se maneja sin políticas claras de privacidad ni permisos diferenciados según el rol de cada miembro de la organización.
* **Vulnerabilidad en la continuidad de los eventos:** Durante las jornadas de competición con picos elevados de consulta simultánea, los medios actuales sufren caídas o bloqueos, y no existen procedimientos de respaldo que garanticen la recuperación inmediata de los datos ante un fallo o manipulación indebida.

### 1.1.4. Objetivos

#### Objetivo general
Diseñar, desplegar y securizar una infraestructura tecnológica propia y una plataforma web centralizada para **CreviArena eSports** que permita gestionar de forma integral, automatizada y segura el ciclo de vida completo de sus torneos y ligas.

#### Objetivos específicos
1. Centralizar en un único portal web la información oficial de la organización, incluyendo noticias, normativas, calendario de competiciones y clasificaciones en tiempo real.
2. Automatizar el proceso de inscripción de equipos y jugadores, validando plantillas y evitando duplicidades o conflictos de horarios.
3. Proporcionar paneles privados con control de acceso basado en roles diferenciados para administradores globales, árbitros de torneo y capitanes de equipo.
4. Garantizar la integridad y disponibilidad de los datos de partidas, estadísticas y usuarios mediante un sistema gestor de bases de datos estructurado y copias de seguridad periódicas.
5. Proteger la infraestructura y los servicios frente a accesos no autorizados y caídas durante los picos de tráfico en días de torneo mediante medidas de seguridad perimetral y monitorización.
6. Documentar íntegramente el despliegue, la administración y el uso del sistema para asegurar su mantenimiento y escalabilidad futura.

### 1.1.5. Identificación y mapa de interesados

| Interesado | Relación con el proyecto | Necesidad principal | Interés | Influencia |
| :--- | :--- | :--- | :---: | :---: |
| **Junta Directiva de CreviArena eSports** | Promotores y responsables máximos de la organización | Contar con una plataforma profesional, fiable y escalable que centralice la gestión de torneos y mejore la imagen ante patrocinadores. | Alto | Alto |
| **Árbitros y staff técnico de torneo** | Usuarios operativos con permisos de validación | Disponer de un panel rápido y seguro para introducir resultados, validar actas y resolver incidencias durante las jornadas. | Alto | Alto |
| **Capitanes y jugadores inscritos** | Usuarios participantes en las competiciones | Inscribir a sus equipos fácilmente, consultar horarios, reportar marcadores y ver su historial de estadísticas sin errores. | Alto | Medio |
| **Espectadores y comunidad gamer** | Usuarios visitantes y seguidores de las ligas | Acceder de forma fluida desde cualquier dispositivo a cuadros de torneos, clasificaciones en vivo y enlaces a retransmisiones. | Alto | Bajo |
| **Patrocinadores y colaboradores locales** | Entidades financiadoras y comercios del entorno | Tener visibilidad destacada en un portal oficial con métricas claras de audiencia y participación. | Medio | Alto |
| **Equipo técnico ASIR (Autor/a)** | Diseñador, implantador y administrador del sistema | Cumplir todos los requisitos técnicos del Proyecto Intermodular integrando redes, sistemas, bases de datos, web y seguridad. | Alto | Alto |
| **Profesorado / Tribunal evaluador** | Supervisores académicos del Proyecto Intermodular | Verificar la viabilidad técnica, la trazabilidad documental y el dominio de las competencias del ciclo de 2.º de ASIR. | Alto | Alto |

#### Matriz Poder / Interés

| | **Bajo Interés** | **Alto Interés** |
| :--- | :--- | :--- |
| **Alta Influencia** | **Mantener satisfechos**<br>• Patrocinadores y comercios colaboradores | **Gestionar atentamente (Jugadores clave)**<br>• Junta Directiva de CreviArena eSports<br>• Árbitros y staff técnico<br>• Equipo técnico ASIR y Tribunal evaluador |
| **Baja Influencia** | **Monitorizar**<br>• Visitantes ocasionales sin vinculación a las ligas | **Mantener informados**<br>• Capitanes y jugadores inscritos<br>• Espectadores y comunidad gamer local |

---

## 1.2. Análisis del Contexto y DAFO (RA1.2)

### Contexto empresarial y organizativo
CreviArena eSports funciona como una asociación cultural y deportiva juvenil sin ánimo de lucro. Su estructura organizativa es ligera (junta directiva voluntaria, equipo de arbitraje y coordinadores de retransmisión), financiándose mediante cuotas simbólicas de inscripción y patrocinios de comercios tecnológicos y de ocio del municipio.

### Contexto tecnológico
El nivel de madurez tecnológica interna es muy bajo: no disponen de servidores propios, base de datos relacional ni dominio corporativo gestionado profesionalmente. Toda su operativa recae en herramientas gratuitas dispersas (Google Forms, hojas de cálculo, Discord y redes sociales) sin integración entre ellas ni copias de seguridad centralizadas.

### Contexto de mercado y entorno geográfico
El sector de los deportes electrónicos (eSports) y eventos *gaming* experimenta un crecimiento sostenido entre el público joven en España. En Crevillent y la comarca del Baix Vinalopó existe una amplia base de jugadores amateurs que demandan competiciones presenciales y ligas locales bien organizadas, existiendo un nicho claro al no haber ninguna entidad comarcal con una plataforma propia consolidada.

### Análisis DAFO

| **FORTALEZAS (Internas)** | **DEBILIDADES (Internas)** |
| :--- | :--- |
| • Comunidad activa y fidelizada de jugadores locales.<br>• Equipo organizador con experiencia en arbitraje y retransmisiones en directo.<br>• Agilidad para adaptar formatos de torneo a los juegos más demandados.<br>• Coste operativo reducido gracias al apoyo técnico del proyecto ASIR. | • Carencia total de infraestructura de servidores y base de datos propia.<br>• Presupuesto financiero limitado al ser una asociación juvenil.<br>• Procesos manuales propensos a errores humanos en resultados y cruces.<br>• Ausencia de políticas técnicas de seguridad y protección de datos (RGPD). |
| **OPORTUNIDADES (Externas)** | **AMENAZAS (Externas)** |
| • Creciente interés de comercios locales y marcas por patrocinar eventos juveniles.<br>• Disponibilidad de software libre (Linux, Docker, WordPress, MySQL) sin coste de licencias.<br>• Posibilidad de escalar hacia ligas intercomarcales en la provincia de Alicante.<br>• Integración con plataformas de streaming (Twitch/YouTube) para ampliar audiencia. | • Picos bruscos de tráfico simultáneo durante finales que pueden saturar el servidor.<br>• Riesgos de ataques web (DDoS, inyección SQL, robo de cuentas de árbitros).<br>• Competencia de grandes plataformas online nacionales.<br>• Abandono de usuarios si la web presenta lentitud o fallos durante una jornada. |
