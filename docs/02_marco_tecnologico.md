# 2. Marco Tecnológico: Alcance y Requisitos

## 2.1. Definición del Alcance (RA1.3)

### Alcance funcional

**Incluido en el proyecto (Fase 1):**
* **Infraestructura base:** Despliegue de servidores sobre entorno virtualizado Linux, configuración de topología de red aislada y puesta en marcha de servicios de red (DNS, SSH, FTP).
* **Base de datos relacional:** Instalación, securización y modelado completo en MySQL (tablas de empresas asociadas, productos, categorías, materiales y usuarios).
* **Portal web público:** Catálogo centralizado responsive con fichas detalladas de producto, galería multimedia optimizada y enlaces para compartir en redes sociales.
* **Buscador y filtrado avanzado:** Filtrado combinable por empresa fabricante, categoría, tipo de material (lana, polipropileno, sisal, etc.) y rango de precios.
* **Gestión multiempresa (CRUD):** Panel de administración individual para que cada empresa gestione únicamente sus productos, y panel global para que UNIFAM administre asociados y usuarios.
* **Exportación de datos:** Generación de listados/catálogos en formato PDF y hoja de cálculo (CSV/Excel).
* **Seguridad y operación:** Cortafuegos perimetral, acceso SSH mediante claves, cifrado HTTPS/SSL, copias de seguridad automáticas diarias y scripts de monitorización.

**Excluido del proyecto (Fuera de alcance inicial):**
* Pasarela de pago y procesamiento de cobros online.
* Carrito de la compra y gestión de pedidos B2C/B2B en tiempo real.
* Sincronización automática bidireccional con los sistemas ERP internos de cada fabricante.
* Sistema público de reseñas, valoraciones o foros de clientes.
* Arquitecturas de alta disponibilidad multi-región o balanceo de carga activo-activo complejo.

### Alcance técnico y elección de plataforma de virtualización

#### Comparativa de plataformas de virtualización

| Plataforma | Ventajas principales | Inconvenientes | Idoneidad para UNIFAM |
| :--- | :--- | :--- | :--- |
| **GNS3** | Excelente para simular routers, switches y topologías de red complejas a nivel físico/enlace. | Alto consumo de RAM/CPU en el equipo anfitrión; menor agilidad para desplegar aplicaciones web reproducibles. | Media (orientada más a electrónica de red que a despliegue de servicios web). |
| **AWS (Cloud)** | Entorno cloud real profesional (VPC, EC2, RDS, S3) con alta escalabilidad. | Dependencia de conexión a Internet, límites de créditos educativos y costes recurrentes para una asociación con presupuesto ajustado. | Alta, pero conlleva costes operativos mensuales para la entidad. |
| **Docker (Docker Compose)** | Virtualización ligera, despliegue reproducible en segundos, aislamiento nativo mediante redes personalizadas, volúmenes persistentes y coste cero de licencias. | Comparte el kernel del sistema operativo anfitrión (requiere buen bastionado del host Linux). | **Óptima (Elegida)** |

#### Justificación de la decisión: Docker con Docker Compose sobre Ubuntu Server
Se elige **Docker (junto con Docker Compose)** desplegado sobre un host **Ubuntu Server 22.04 LTS** por las siguientes razones técnicas y de negocio:
1. **Reproducibilidad e infraestructura como código:** Mediante un único archivo `docker-compose.yml` es posible levantar todo el ecosistema (servidor web Apache/PHP, CMS WordPress, gestor MySQL y servicios auxiliares) de forma idéntica en cualquier máquina.
2. **Aislamiento de seguridad por redes:** Permite segmentar el tráfico creando una red `frontend` (expuesta al servidor web) y una red `backend` completamente aislada para el contenedor de base de datos MySQL, impidiendo su acceso directo desde el exterior.
3. **Persistencia y portabilidad:** El uso de volúmenes Docker garantiza que los datos de MySQL y los archivos multimedia de WordPress sobrevivan a reinicios o actualizaciones de contenedores, facilitando además los backups automatizados.
4. **Sostenibilidad económica:** Se adapta al presupuesto limitado de una asociación sin ánimo de lucro, permitiendo ejecutar todo en un único servidor físico o VPS económico.

**Stack tecnológico seleccionado:**
* **Virtualización y Orquestación:** Docker Engine + Docker Compose.
* **Sistema Operativo Anfitrión:** GNU/Linux (Ubuntu Server 22.04 LTS).
* **Servidor Web y Lenguaje:** Apache HTTP Server + PHP 8.2.
* **CMS y Aplicación:** WordPress personalizado (tema hijo y plugins de catálogo/roles).
* **Base de Datos:** MySQL 8.0.
* **Servicios de Red y Seguridad:** Bind9 (DNS), OpenSSH (acceso con claves), vsftpd (FTP seguro), UFW (firewall) y OpenSSL / Let's Encrypt (HTTPS).
* **Automatización y Documentación:** Bash Scripting, Git, GitHub, MkDocs Material y GitHub Pages.

### Alcance temporal (Fases, Hitos y Entregables)

| Fase | Denominación | Trimestre / Periodo | Hitos clave | Entregables principales |
| :--- | :--- | :--- | :--- | :--- |
| **Fase 1** | Planteamiento y Análisis (RA1) | 1.º Trimestre (Oct - Nov) | H1: Reto caracterizado y aprobado | Memoria RA1 (Caracterización, DAFO, Alcance y Requisitos) + Repositorio GitHub Pages. |
| **Fase 2** | Diseño y Planificación (RA2) | 1.º Trimestre (Nov - Dic) | H2: Arquitectura y cronograma cerrados | Diagramas de red/despliegue, modelo E-R, planificación Kanban y análisis de riesgos. |
| **Fase 3** | Desarrollo e Implementación (RA3) | 2.º Trimestre (Ene - Feb) | H3: Infraestructura y web funcionales | Archivos `docker-compose.yml`, base de datos MySQL poblada y portal WordPress operativo. |
| **Fase 4** | Integración, Seguridad y Operación (RA3-RA4) | 2.º Trimestre (Feb - Mar) | H4: Sistema bastionado y monitorizado | Reglas firewall/redes aisladas, HTTPS, scripts de backup/restauración y monitorización. |
| **Fase 5** | Documentación Final y Defensa (RA4-RA5) | 3.º Trimestre (Abr - May) | H5: Proyecto publicado y defendido | Memoria técnica completa en MkDocs, manuales, vídeo demo y presentación oral. |

### Alcance de recursos

* **Recursos humanos:** Equipo técnico formado por el alumnado de 2.º de ASIR (asumiendo los roles de Administración de Sistemas, Bases de Datos, Implantación Web, Seguridad y Documentación) bajo la supervisión del profesorado tutor.
* **Recursos hardware y software:** Equipos informáticos del aula con soporte de virtualización, conectividad a Internet y software íntegramente libre/open source (Ubuntu, Docker, Apache, WordPress, MySQL, Git).
* **Presupuesto estimado:** **0 € en licencias de software** al emplear herramientas de código abierto. Para un posible paso a producción real de UNIFAM, el coste estimado de infraestructura se limitaría a un servidor VPS (aprox. 15-25 €/mes) y el registro de dominio anual (~12 €/año).

---

## 2.2. Especificación de Requisitos (RA1.4)

### Requisitos Funcionales (RF)

| ID | Nombre | Descripción detallada | Prioridad |
| :--- | :--- | :--- | :---: |
| **RF-001** | Gestión de catálogo unificado | El sistema debe almacenar y mostrar en un portal web público los productos de todas las empresas asociadas a UNIFAM. | Alta |
| **RF-002** | Búsqueda y filtrado multicriterio | Los usuarios visitantes deben poder buscar productos por palabra clave y filtrar por empresa asociada, categoría, material y rango de precios. | Alta |
| **RF-003** | Panel de administración por empresa | Cada empresa asociada debe disponer de credenciales propias para crear, editar y eliminar (CRUD) exclusivamente sus propios productos e imágenes. | Alta |
| **RF-004** | Panel de administración global | La junta directiva de UNIFAM debe contar con un rol superadministrador para dar de alta/baja empresas asociadas, gestionar usuarios y moderar el catálogo. | Alta |
| **RF-005** | Gestión multimedia de productos | El sistema debe permitir la subida múltiple de fotografías por producto con redimensionado automático para optimizar la visualización. | Media |
| **RF-006** | Exportación de catálogo | El portal debe permitir exportar listados de productos filtrados o fichas técnicas a formato PDF y CSV/Excel. | Media |
| **RF-007** | Integración con redes sociales | Cada ficha de producto debe incluir botones para compartir directamente en las principales redes sociales y mensajería. | Baja |

### Requisitos No Funcionales (RNF)

| ID | Nombre | Descripción detallada | Prioridad |
| :--- | :--- | :--- | :---: |
| **RNF-001** | Rendimiento y tiempo de carga | Las páginas del catálogo público deben cargar en un tiempo inferior a **2 segundos** en condiciones normales de red. | Alta |
| **RNF-002** | Diseño adaptable (Responsive) | La interfaz web debe adaptarse correctamente a ordenadores de escritorio, tabletas y teléfonos móviles. | Alta |
| **RNF-003** | Copias de seguridad automáticas | El sistema debe ejecutar diariamente de forma desatendida un backup completo de la base de datos MySQL y de los volúmenes de archivos multimedia. | Alta |
| **RNF-004** | Seguridad de comunicaciones y acceso | Todo el tráfico web debe cifrarse mediante HTTPS/SSL, el acceso administrativo remoto se realizará únicamente por SSH con clave pública y la BD estará aislada en red privada. | Alta |
| **RNF-005** | Portabilidad y reproducibilidad | Toda la infraestructura debe poder desplegarse desde cero mediante contenedores Docker en menos de 10 minutos. | Media |
| **RNF-006** | Monitorización y registro de eventos | El servidor debe registrar logs de acceso/errores y disponer de scripts o herramientas de comprobación del estado de los servicios. | Media |

### Requisitos de Negocio (RN)

| ID | Nombre | Descripción detallada | Prioridad |
| :--- | :--- | :--- | :---: |
| **RN-001** | Visibilidad digital del sector | Posicionar la marca colectiva *Alfombras de Crevillente* y el sello *WOOLAN* en Internet mediante un escaparate profesional unificado. | Alta |
| **RN-002** | Autonomía de las empresas asociadas | Reducir la carga administrativa de UNIFAM permitiendo que cada fabricante actualice su propia oferta sin depender de terceros. | Alta |
| **RN-003** | Cumplimiento normativo (RGPD/LOPD) | Garantizar el tratamiento seguro y confidencial de los datos personales y corporativos de usuarios y empresas conforme a la normativa vigente. | Alta |
| **RN-004** | Sostenibilidad económica | Mantener los costes de licenciamiento a cero mediante el uso exclusivo de software libre y estándares abiertos. | Media |

---

## 2.3. Requisitos por Módulos del Ciclo ASIR

Para garantizar el carácter intermodular del proyecto, cada bloque técnico cubre competencias específicas de los módulos de 2.º curso:

* **ASGBD (Administración de Sistemas Gestores de Bases de Datos):**
  * Instalación y configuración del motor **MySQL 8.0** en contenedor dedicado con volumen persistente.
  * Diseño e implementación del esquema relacional (tablas: `empresas`, `productos`, `categorias`, `materiales`, `usuarios` y tablas WordPress).
  * Creación de usuarios de base de datos con privilegios mínimos (separando el usuario `root` del usuario de aplicación) y restricción de acceso por red.
  * Desarrollo de script automatizado (`mysqldump`) para copias de seguridad diarias y pruebas de restauración.
* **ASO (Administración de Sistemas Operativos):**
  * Instalación y configuración base de **Ubuntu Server 22.04 LTS** y despliegue de **Docker Engine / Docker Compose**.
  * Gestión de usuarios del sistema, grupos (`sudo`, `docker`), permisos de directorios y políticas de contraseñas.
  * Administración de demonios y servicios del sistema (`systemd`), gestión de logs y tareas programadas mediante `cron`.
  * Creación de scripts en **Bash** para automatizar mantenimiento, rotación de copias y comprobación de salud del sistema.
* **IAW (Implantación de Aplicaciones Web):**
  * Instalación y configuración del servidor web **Apache** y el intérprete **PHP** dentro del entorno de contenedores.
  * Despliegue, configuración y personalización de **WordPress** como gestor de contenidos y catálogo centralizado.
  * Configuración de roles y capacidades en WordPress para aislar la gestión de cada empresa asociada frente al administrador global.
  * Desarrollo/adaptación de consultas y funcionalidades en **PHP** para el filtrado avanzado y la exportación de catálogos.
* **Servicios de Red e Internet:**
  * Configuración del servicio **OpenSSH** para administración remota segura del servidor.
  * Configuración de resolución de nombres mediante **DNS** (servidor Bind9 interno / resolución entre contenedores y dominio).
  * Configuración de hosts virtuales en **Apache** y servicio **FTP** seguro (`vsftpd`) para transferencia controlada de recursos masivos de catálogo.
* **Seguridad y Alta Disponibilidad:**
  * Implementación de cortafuegos perimetral (**UFW / iptables**) bloqueando por defecto todo tráfico entrante no autorizado.
  * Segmentación de redes en Docker (`frontend` y `backend`) para impedir el acceso externo directo al puerto `3306` de MySQL.
  * Bastionado de SSH (deshabilitación de login como `root` y autenticación exclusiva mediante par de claves).
  * Configuración de certificados **SSL/TLS (HTTPS)** y análisis de amenazas sobre la infraestructura desplegada.

---

## 2.4. Matriz de Trazabilidad de Requisitos

La siguiente matriz vincula cada requisito definido con los módulos de 2.º de ASIR responsables de su implementación y verificación:

| ID Requisito | Descripción resumida | Tipo | ASGBD | ASO | IAW | Serv. Red | Seguridad | Estado |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **RF-001** | Gestión de catálogo unificado de productos | Funcional | ✓ | - | ✓ | - | - | Planificado |
| **RF-002** | Búsqueda y filtrado multicriterio de productos | Funcional | ✓ | - | ✓ | - | - | Planificado |
| **RF-003** | Panel de administración independiente por empresa | Funcional | ✓ | ✓ | ✓ | - | ✓ | Planificado |
| **RF-004** | Panel de administración global para UNIFAM | Funcional | ✓ | ✓ | ✓ | - | ✓ | Planificado |
| **RF-005** | Gestión y redimensionado de imágenes de catálogo | Funcional | - | ✓ | ✓ | ✓ | - | Planificado |
| **RF-006** | Exportación de catálogo a PDF y CSV/Excel | Funcional | ✓ | - | ✓ | - | - | Planificado |
| **RF-007** | Integración básica con redes sociales | Funcional | - | - | ✓ | - | - | Planificado |
| **RNF-001** | Tiempo de carga de página < 2 segundos | No funcional | ✓ | ✓ | ✓ | ✓ | - | Planificado |
| **RNF-002** | Diseño web responsive (móvil/tablet/PC) | No funcional | - | - | ✓ | - | - | Planificado |
| **RNF-003** | Backup diario automático de BD y archivos | No funcional | ✓ | ✓ | - | - | ✓ | Planificado |
| **RNF-004** | Seguridad: HTTPS, SSH con claves y aislamiento de red | No funcional | ✓ | ✓ | ✓ | ✓ | ✓ | Planificado |
| **RNF-005** | Despliegue reproducible desde cero con Docker | No funcional | ✓ | ✓ | ✓ | ✓ | - | Planificado |
| **RNF-006** | Monitorización básica y registro de logs | No funcional | - | ✓ | ✓ | - | ✓ | Planificado |
| **RN-001** | Mejorar visibilidad online del sector en Crevillent | Negocio | - | - | ✓ | ✓ | - | Planificado |
| **RN-002** | Autonomía de gestión para empresas asociadas | Negocio | ✓ | - | ✓ | - | ✓ | Planificado |
| **RN-003** | Cumplimiento normativo RGPD / LOPD | Negocio | ✓ | ✓ | - | - | ✓ | Planificado |
| **RN-004** | Coste cero en licencias mediante software libre | Negocio | ✓ | ✓ | ✓ | ✓ | ✓ | Planificado |

> **Leyenda:** `✓` = Módulo implicado directamente en el cumplimiento del requisito | `-` = Módulo no implicado directamente | **Estado inicial:** *Planificado* (evolucionará a *En desarrollo*, *Implementado* y *Verificado* en las siguientes fases).
