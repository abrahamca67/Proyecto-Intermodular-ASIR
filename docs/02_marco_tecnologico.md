# 2. Marco Tecnológico: Alcance y Requisitos

## 2.1. Definición del Alcance (RA1.3)

### Alcance funcional

**Incluido en el proyecto (Fase 1):**
* **Infraestructura base:** Despliegue de servidores sobre entorno virtualizado Linux, topología de red segmentada y servicios de red (DNS, SSH, FTP).
* **Base de datos relacional:** Instalación, securización y modelado en MySQL (tablas de torneos, equipos, jugadores, partidas, resultados y usuarios).
* **Portal web público:** Web oficial responsive con noticias, normativas, calendario de jornadas, cuadros de eliminatorias y clasificaciones actualizadas.
* **Sistema de inscripción y gestión por roles:** Registro online de equipos y plantillas; paneles privados diferenciados para administradores globales, árbitros (validación de actas) y capitanes (gestión de su roster).
* **Exportación de resultados:** Generación de actas y clasificaciones en formato PDF y CSV.
* **Seguridad y operación:** Cortafuegos perimetral, acceso SSH por clave pública, cifrado HTTPS/SSL, copias de seguridad diarias automatizadas y monitorización de servicios.

**Excluido del proyecto (Fuera de alcance inicial):**
* Pasarela de pago online para cobro automático de inscripciones o premios en metálico.
* Integración directa mediante API con servidores oficiales de desarrolladoras de videojuegos (Riot, Valve, etc.) para lectura automática de partidas.
* Aplicación móvil nativa para iOS y Android (se cubre mediante diseño web responsive).
* Sistema de chat interno en tiempo real o streaming de vídeo alojado en el propio servidor.

### Alcance técnico y plataforma de virtualización

#### Justificación de la plataforma elegida: Docker (Docker Compose)
Frente a alternativas como **GNS3** (orientado principalmente a simulación de electrónica de red con alto consumo de RAM) o **AWS** (que implica costes recurrentes mensuales difíciles de asumir para una asociación juvenil), se selecciona **Docker con Docker Compose** sobre **Ubuntu Server 22.04 LTS** por:
1. **Reproducibilidad:** Permite levantar todo el stack tecnológico (Apache/PHP, WordPress, MySQL y servicios auxiliares) en minutos mediante un archivo declarativo `docker-compose.yml`.
2. **Aislamiento de redes:** Permite crear una red `frontend` para el servidor web y una red `backend` aislada para MySQL, bloqueando cualquier acceso directo desde Internet a la base de datos.
3. **Persistencia y portabilidad:** Los volúmenes Docker aseguran la persistencia de los datos y facilitan las copias de seguridad y migración futura a cualquier servidor VPS.
4. **Coste cero en licencias:** Basado íntegramente en software libre y código abierto.

### Alcance temporal (Fases, Hitos y Entregables)

| Fase | Denominación | Periodo | Hitos clave | Entregables principales |
| :--- | :--- | :--- | :--- | :--- |
| **Fase 1** | Planteamiento y Análisis (RA1) | Oct - Nov | H1: Reto aprobado | Memoria RA1 (Caracterización, DAFO, Alcance y Requisitos) + Repo GitHub. |
| **Fase 2** | Diseño y Planificación (RA2) | Nov - Dic | H2: Arquitectura cerrada | Diagramas de red/despliegue, modelo E-R, cronograma y plan de riesgos. |
| **Fase 3** | Desarrollo e Implementación (RA3) | Ene - Feb | H3: Plataforma operativa | Stack Docker Compose, BD MySQL poblada y portal web funcional. |
| **Fase 4** | Integración y Seguridad (RA3-RA4) | Feb - Mar | H4: Sistema bastionado | Reglas firewall, redes aisladas, HTTPS, backups automáticos y monitorización. |
| **Fase 5** | Documentación y Defensa (RA4-RA5) | Abr - May | H5: Entrega y defensa | Sitio MkDocs publicado, manuales, vídeo demo y presentación oral. |

### Alcance de recursos y presupuesto
* **Recursos humanos:** Alumnado de 2.º de ASIR asumiendo los roles de administración de sistemas, redes, bases de datos, implantación web y seguridad, supervisado por el profesorado tutor.
* **Recursos materiales y software:** Equipos del aula virtualizados con software 100% open source (**0 € en licencias**). Para una puesta en producción real de la asociación, el coste estimado sería de ~15-20 €/mes (servidor VPS) + ~12 €/año (dominio).

---

## 2.2. Especificación de Requisitos (RA1.4)

### Requisitos Funcionales (RF)

| ID | Nombre | Descripción | Prioridad |
| :--- | :--- | :--- | :---: |
| **RF-001** | Gestión de torneos y ligas | El administrador global debe poder crear, configurar y publicar torneos, jornadas y formatos de competición. | Alta |
| **RF-002** | Inscripción de equipos y jugadores | Los capitanes deben poder registrar su equipo y dar de alta/baja a los jugadores de su plantilla dentro del plazo habilitado. | Alta |
| **RF-003** | Validación arbitral de partidas | Los árbitros deben disponer de un panel privado para introducir marcadores, subir capturas de acta y validar resultados oficiales. | Alta |
| **RF-004** | Clasificaciones y cuadros públicos | El portal web debe mostrar las tablas de clasificación, calendarios y resultados actualizados a cualquier visitante sin necesidad de registro. | Alta |
| **RF-005** | Control de acceso por roles | El sistema debe diferenciar estrictamente los permisos entre Administrador, Árbitro, Capitán y Visitante. | Alta |
| **RF-006** | Exportación de clasificaciones y actas | El sistema debe permitir descargar las tablas de clasificación y actas de jornada en formato PDF y CSV. | Media |

### Requisitos No Funcionales (RNF)

| ID | Nombre | Descripción | Prioridad |
| :--- | :--- | :--- | :---: |
| **RNF-001** | Rendimiento ante picos de tráfico | El portal público debe responder en menos de **2 segundos** durante las consultas simultáneas en jornadas de competición. | Alta |
| **RNF-002** | Seguridad y aislamiento de datos | Tráfico cifrado por HTTPS/SSL, acceso SSH mediante clave pública y aislamiento de MySQL en red interna sin exposición al exterior. | Alta |
| **RNF-003** | Copias de seguridad automatizadas | Realización diaria y desatendida de backups de la base de datos MySQL y de los archivos multimedia del portal. | Alta |
| **RNF-004** | Diseño responsive | Visualización adaptada correctamente a dispositivos móviles, tabletas y ordenadores de escritorio. | Media |
| **RNF-005** | Reproducibilidad del despliegue | Capacidad de reconstruir toda la infraestructura desde cero mediante contenedores Docker en menos de 10 minutos. | Media |

### Requisitos de Negocio (RN)

| ID | Nombre | Descripción | Prioridad |
| :--- | :--- | :--- | :---: |
| **RN-001** | Profesionalización de la imagen | Proyectar una imagen competitiva y fiable para atraer patrocinadores locales y nuevos equipos. | Alta |
| **RN-002** | Cumplimiento de protección de datos | Garantizar la confidencialidad y protección de los datos personales de los jugadores inscritos conforme al RGPD. | Alta |
| **RN-003** | Sostenibilidad económica | Mantener el coste de licenciamiento de software a 0 € mediante tecnologías abiertas. | Media |

---

## 2.3. Requisitos por Módulos de 2.º ASIR y Matriz de Trazabilidad

* **ASGBD:** Despliegue de MySQL 8.0 en contenedor con volumen persistente, diseño relacional (`torneos`, `equipos`, `jugadores`, `partidas`, `actas`), gestión de usuarios con privilegios mínimos y scripts de backup/restauración (`mysqldump`).
* **ASO:** Administración de Ubuntu Server 22.04 LTS y Docker Engine/Compose, gestión de usuarios/grupos, programación de tareas (`cron`) y scripts en Bash para mantenimiento y monitorización.
* **IAW:** Despliegue de servidor web Apache + PHP, implantación y personalización de WordPress, configuración de roles/permisos y desarrollo de funcionalidades de filtrado y exportación.
* **Servicios de Red e Internet:** Configuración de resolución DNS interna (Bind9), administración remota segura mediante OpenSSH, virtual hosts en Apache y servicio FTP seguro (`vsftpd`).
* **Seguridad y Alta Disponibilidad:** Cortafuegos UFW, segmentación de redes Docker (`frontend`/`backend`), bastionado SSH con claves, certificados SSL/TLS (HTTPS) y pruebas de recuperación ante fallos.

### Matriz de Trazabilidad

| ID Requisito | Descripción resumida | Tipo | ASGBD | ASO | IAW | Serv. Red | Seguridad | Estado |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **RF-001** | Gestión de torneos y ligas | Funcional | ✓ | - | ✓ | - | - | Planificado |
| **RF-002** | Inscripción de equipos y plantillas | Funcional | ✓ | - | ✓ | - | - | Planificado |
| **RF-003** | Panel de validación arbitral de partidas | Funcional | ✓ | - | ✓ | - | ✓ | Planificado |
| **RF-004** | Clasificaciones y cuadros públicos | Funcional | ✓ | - | ✓ | - | - | Planificado |
| **RF-005** | Control de acceso basado en roles | Funcional | ✓ | ✓ | ✓ | - | ✓ | Planificado |
| **RF-006** | Exportación de clasificaciones y actas | Funcional | ✓ | - | ✓ | - | - | Planificado |
| **RNF-001** | Tiempo de respuesta < 2s en jornadas | No funcional | ✓ | ✓ | ✓ | ✓ | - | Planificado |
| **RNF-002** | HTTPS, SSH con claves y aislamiento MySQL | No funcional | ✓ | ✓ | ✓ | ✓ | ✓ | Planificado |
| **RNF-003** | Backup diario automatizado | No funcional | ✓ | ✓ | - | - | ✓ | Planificado |
| **RNF-004** | Diseño web responsive | No funcional | - | - | ✓ | - | - | Planificado |
| **RNF-005** | Despliegue reproducible con Docker | No funcional | ✓ | ✓ | ✓ | ✓ | - | Planificado |
| **RN-001** | Imagen profesional para patrocinadores | Negocio | - | - | ✓ | ✓ | - | Planificado |
| **RN-002** | Cumplimiento normativo RGPD | Negocio | ✓ | ✓ | - | - | ✓ | Planificado |
| **RN-003** | Coste cero en licencias de software | Negocio | ✓ | ✓ | ✓ | ✓ | ✓ | Planificado |
