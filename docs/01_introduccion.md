# 1. Introducción y Caracterización del Reto

## 1.1. Análisis y Elección de Propuesta

Antes de iniciar la definición técnica, se analizaron las dos propuestas planteadas para el tejido empresarial de Crevillent: la **Propuesta 1 (Asociación UNIFAM)** y la **Propuesta 2 (Estudio de videojuegos CreviPlay)**.

### Comparativa de propuestas

| Criterio de análisis | Propuesta 1: Asociación UNIFAM | Propuesta 2: Estudio CreviPlay |
| :--- | :--- | :--- |
| **Tipo de organización** | Asociación empresarial real sin ánimo de lucro (>15 empresas textiles de Crevillent). | Estudio independiente de videojuegos de nueva creación (entidad simulada). |
| **Información pública verificable** | Alta: web oficial (`unifam.es`), listado real de asociados, sello *Alfombras de Crevillente* y marca *WOOLAN*. | Baja: empresa ficticia; requiere tomar como referencia estudios externos del entorno (ej. Baviux en Elche). |
| **Complejidad de Base de Datos (ASGBD)** | Alta: modelo relacional rico (empresas asociadas, productos, categorías, materiales y usuarios con distintos permisos). | Media: tablas orientadas a portafolio (proyectos, desarrolladores y contactos). |
| **Requisitos Web y Roles (IAW)** | Portal multiempresa con buscador/filtros avanzados, paneles independientes por fabricante y administración global. | Sitio corporativo tipo portafolio multimedia con gestor básico de proyectos y noticias. |
| **Impacto en el entorno local** | Directo sobre el principal motor industrial histórico de Crevillent y su digitalización sectorial. | Proyección digital en un sector emergente, pero sin tejido asociativo previo. |
| **Desventajas / Riesgos** | Mayor carga de modelado de datos y necesidad de aislar estrictamente los permisos entre empresas asociadas. | Menor complejidad en la lógica de negocio y necesidad de generar recursos gráficos ficticios. |

### Justificación de la elección

Se selecciona la **Propuesta 1: Infraestructura completa de TI y plataforma web centralizada para UNIFAM** por tres motivos principales:

1. **Riqueza técnica intermodular:** La gestión de más de 15 empresas asociadas exige implementar aislamiento de roles, consultas relacionales complejas en MySQL, seguridad perimetral y automatización de copias de seguridad, demostrando con mayor solvencia las competencias de 2.º de ASIR.
2. **Realismo y trazabilidad:** Al tratarse de una asociación real de Crevillent con presencia pública verificable, el análisis del contexto empresarial, de mercado y geográfico se apoya en datos reales del sector alfombrero.
3. **Escalabilidad:** Permite plantear una primera fase centrada en el catálogo unificado y la infraestructura base, dejando abierta una futura evolución hacia comercio electrónico B2B/B2C.

---

## 1.2. Caracterización del Reto (RA1.1)

### Título del reto
**Infraestructura completa de TI y plataforma web centralizada para la Asociación de Fabricantes de Alfombras de Crevillent (UNIFAM).**

### Contexto de la organización
UNIFAM es la asociación empresarial que representa y defiende los intereses de más de 15 fabricantes de alfombras, moquetas y textiles técnicos ubicados en Crevillent (Alicante). Aunque actúa como interlocutor institucional del sector y promueve marcas colectivas como *Alfombras de Crevillente* y *WOOLAN*, carece de infraestructura tecnológica propia para prestar servicios digitales centralizados a sus asociados. Actualmente, cada fabricante mantiene su catálogo por separado (PDF estáticos, hojas de cálculo o webs individuales sin conexión entre sí).

### Problemática identificada
La ausencia total de infraestructura tecnológica en la sede asociativa genera los siguientes problemas operativos y comerciales:

* **Inexistencia de infraestructura base:** No existen servidores propios, sistemas gestores de bases de datos ni servicios de red internos (DNS, DHCP, SSH, FTP) administrados por la asociación.
* **Fragmentación de la oferta:** No hay un escaparate digital unificado donde clientes, arquitectos o distribuidores puedan consultar y comparar los productos de todas las empresas asociadas.
* **Falta de seguridad y respaldo:** No existen políticas de control de acceso, cifrado de comunicaciones ni sistemas automatizados de copias de seguridad a nivel asociativo.
* **Baja visibilidad digital conjunta:** Dificultad para ejecutar campañas de promoción sectorial unificadas y carencia de métricas para detectar tendencias de demanda por materiales o estilos.

### Objetivos del proyecto

**Objetivo general:**
Diseñar e implementar desde cero una infraestructura de TI segura, virtualizada y escalable para UNIFAM que soporte una plataforma web centralizada con el catálogo unificado de todas sus empresas asociadas.

**Objetivos específicos:**
1. Desplegar desde cero la infraestructura de red y servidores en un entorno virtualizado aislado y reproducible.
2. Configurar los servicios de red esenciales (DNS, SSH, FTP y servidor web Apache) garantizando la conectividad y administración remota segura.
3. Implementar un sistema gestor de bases de datos relacional (MySQL) para almacenar de forma íntegra empresas, productos, materiales, categorías y usuarios.
4. Desarrollar e implantar una plataforma web centralizada sobre WordPress y PHP que unifique el catálogo del sector *Alfombras de Crevillente*.
5. Incorporar un motor de búsqueda y filtrado multicriterio (por fabricante, categoría, material y rango de precios).
6. Habilitar paneles de administración diferenciados por rol (administrador global de UNIFAM y gestores individuales de cada empresa asociada).
7. Aplicar medidas de seguridad perimetral y de aplicación (cortafuegos, redes aisladas, acceso SSH mediante clave pública y cifrado HTTPS/SSL).
8. Establecer un sistema automatizado de copias de seguridad (backups diarios) y scripts de mantenimiento y monitorización del sistema.

### Identificación y clasificación de interesados

| Interesado / Grupo | Categoría | Rol en el proyecto | Necesidades / Expectativas | Nivel de Interés | Nivel de Influencia |
| :--- | :--- | :--- | :--- | :---: | :---: |
| **Director y Junta Directiva de UNIFAM** | Primario | Patrocinadores y clientes principales | Modernizar la imagen del sector, reducir costes operativos y disponer de control global sobre la plataforma. | Alto | Alto |
| **Empresas asociadas (>15 fabricantes)** | Primario | Usuarios administradores de catálogo | Publicar y actualizar sus productos fácilmente sin que otras empresas modifiquen sus datos. | Alto | Alto |
| **Equipo de desarrollo (Alumnado ASIR)** | Primario | Técnicos e implantadores | Cumplir los requisitos técnicos y académicos de todos los módulos dentro del plazo establecido. | Alto | Alto |
| **Tutor/a del Proyecto Intermodular** | Primario | Supervisor y evaluador | Verificar la viabilidad técnica, la calidad documental y el cumplimiento de los RA del ciclo. | Alto | Alto |
| **Clientes finales, interioristas y arquitectos** | Secundario | Usuarios consumidores del catálogo | Encontrar, filtrar y comparar alfombras de distintos fabricantes en un único portal rápido y accesible. | Alto | Bajo |
| **Distribuidores y mayoristas** | Secundario | Compradores B2B | Consultar especificaciones técnicas y exportar catálogos en formato PDF/Excel. | Medio | Medio |
| **Instituciones públicas (Ayuntamiento / Conselleria)** | Secundario | Entidades de apoyo y promoción | Impulsar la digitalización e internacionalización de la industria tradicional de Crevillent. | Medio | Bajo |

### Mapa de interesados (Matriz Poder / Interés)

| | **Bajo Interés** | **Alto Interés** |
| :--- | :--- | :--- |
| **Alta Influencia** | **Mantener satisfechos**<br>• Proveedores externos de conectividad/dominio | **Gestionar atentamente (Jugadores clave)**<br>• Director y Junta Directiva de UNIFAM<br>• Empresas asociadas<br>• Equipo de desarrollo (ASIR) y Tutor/a |
| **Baja Influencia** | **Monitorizar**<br>• Público general sin intención de compra | **Mantener informados**<br>• Clientes potenciales, interioristas y arquitectos<br>• Distribuidores y mayoristas<br>• Instituciones públicas locales y autonómicas |

---

## 1.3. Análisis del Contexto (RA1.2)

### Contexto empresarial
UNIFAM es una organización empresarial sin ánimo de lucro constituida para representar al clúster fabricante de alfombras y moquetas de Crevillent. Agrupa a más de 15 pymes de carácter mayoritariamente familiar con décadas de trayectoria industrial. Su modelo de actividad se basa en la representación institucional, la asistencia conjunta a ferias internacionales (como Heimtextil o Domotex) y la defensa de denominaciones de calidad como *Alfombras de Crevillente* y *WOOLAN* (pura lana virgen).

### Contexto tecnológico
El nivel de digitalización interna de la asociación es muy bajo: carece de servidores propios, directorio centralizado de activos digitales o base de datos unificada. Mientras algunas empresas asociadas disponen de páginas web corporativas propias de distinta antigüedad, otras dependen exclusivamente de catálogos impresos o archivos PDF enviados por correo electrónico, existiendo una brecha tecnológica importante entre asociados.

### Contexto del mercado
El sector de la alfombra y la moqueta en España tiene en Crevillent su principal núcleo productor (concentrando la mayor parte de la producción nacional). Sin embargo, el mercado afronta una fuerte competencia internacional procedente de fabricantes de bajo coste (Turquía, Bélgica, India) y cambios en los hábitos de compra hacia canales digitales. La diferenciación por calidad, diseño a medida, sostenibilidad (fibras naturales como la lana) y visibilidad online resulta crítica para mantener la competitividad.

### Contexto social y geográfico
Crevillent (comarca del Baix Vinalopó, Alicante) posee una identidad económica e histórica ligada inseparablemente a la industria textil y alfombrera desde hace siglos (conocida como la *Ciudad de la Alfombra*). La modernización tecnológica de UNIFAM tiene un impacto directo en la preservación del empleo industrial local, la atracción de talento joven y la proyección exterior del municipio.

### Análisis DAFO

| **FORTALEZAS (Internas)** | **DEBILIDADES (Internas)** |
| :--- | :--- |
| • Fuerte tradición industrial y prestigio reconocido (*Alfombras de Crevillente* y *WOOLAN*).<br>• Masa crítica sólida con más de 15 empresas fabricantes asociadas.<br>• Experiencia consolidada en ferias internacionales y exportación.<br>• Respaldo institucional de organismos locales y autonómicos. | • Carencia total de infraestructura de TI propia en la asociación.<br>• Dispersión de catálogos en múltiples formatos incompatibles.<br>• Presupuesto tecnológico limitado al tratarse de una entidad sin ánimo de lucro.<br>• Nivel desigual de madurez digital entre las empresas asociadas. |
| **OPORTUNIDADES (Externas)** | **AMENAZAS (Externas)** |
| • Creciente demanda de búsqueda online por parte de arquitectos, interioristas y clientes finales.<br>• Posibilidad de posicionamiento SEO conjunto bajo una marca sectorial única.<br>• Disponibilidad de tecnologías open source y contenedores de bajo coste de despliegue.<br>• Subvenciones y programas públicos de digitalización para pymes y asociaciones. | • Fuerte competencia de productores internacionales con precios agresivos.<br>• Rápida obsolescencia tecnológica si no se establece un plan de mantenimiento.<br>• Riesgos de ciberseguridad (ataques web, robo o alteración de datos) al abrir servicios a Internet.<br>• Resistencia al cambio de algunas empresas asociadas a la hora de mantener actualizado su catálogo. |
