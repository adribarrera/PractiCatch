# Necesidad Detectada y Contexto

## El Problema

La implantación del nuevo marco regulatorio de la FP Dual generalizada obliga al 100% del alumnado a cursar estancias formativas en centros de trabajo. Sin embargo, el ecosistema de intermediación y seguimiento presenta tres fricciones críticas:

- **Gestión analógica y burocracia dispersa:** Los tutores de centro y empresa gestionan convenios, anexos oficiales y evaluaciones mediante impresos en papel, correos y hojas de cálculo desactualizadas.
- **Desconexión oferta y demanda:** Las empresas no disponen de un canal específico para filtrar talento junior por familia profesional y competencias reales (skill-first), viéndose forzadas a recurrir a portales generalistas (InfoJobs/LinkedIn) con costes desproporcionados e interfaces no adaptadas a prácticas.
- **Falta de visibilidad y trazabilidad para el alumnado:** Los estudiantes carecen de un seguimiento claro del estado de sus candidaturas y de una herramienta digital ágil para su cuaderno diario de seguimiento durante la estancia formativa.

## ¿A quién afecta?

- Alumnos de FP (todas las familias profesionales): Dificultad para encontrar empresas afines a su perfil y seguimiento opaco de su periodo de prácticas.
- Tutores de centros educativos: Sobrecarga administrativa en la gestión de anexos y tutorización de decenas de alumnos de forma simultánea.
- Empresas colaboradoras (PYMES y grandes corporaciones): Costes elevados y lentitud en la selección de perfiles en prácticas, sumado a la fricción de gestionar convenios heterogéneos.

# Propuesta de Solución: Plataforma Integral de Ciclo Completo (SaaS)

Nuestra solución consiste en una plataforma web integral que digitaliza de principio a fin todo el ciclo de vida de las prácticas formativas, fusionando la gestión administrativa y el seguimiento pedagógico con un entorno social activo de comunicación e interacción directa.

## Justificación de la Elección
Se apuesta directamente por este modelo integral frente a desarrollos parciales por los siguientes motivos clave:

1. **Resolución integral del flujo operativo:** Abarca desde la publicación de la oferta y la postulación hasta la firma de convenios, el cuaderno de bitácora semanal, la evaluación final y los canales directos de interacción.
2. **Entorno de comunidad y comunicación en tiempo real:** Integra un feed dinámico de publicaciones y mensajería instantánea privada, permitiendo a empresas, tutores y alumnos resolver dudas, compartir convocatorias y hacer networking sin depender de correos externos.
3. **Modelo de negocio sostenible (SaaS B2B):** Permite monetizar mediante licencias de software para centros formativos y suscripciones de contratación para empresas, asegurando que el acceso y uso sea 100% gratuito para el estudiante.
4. **Escalabilidad horizontal:** Su arquitectura modular permite arrancar dando cobertura a todas las familias de Formación Profesional de España y expandirse progresivamente hacia las prácticas curriculares de grados y másteres universitarios.

# Stack Tecnológico y Recursos Técnicos

Para garantizar una solución desacoplada, escalable y mantenible con soporte para comunicación en tiempo real, se define el siguiente mapa tecnológico:

* **Frontend:** **React** (SPA interactiva orientada a componentes, gestión de estados complejos para feed interactivo y chat, navegación fluida sin recargas).
* **Backend:** **Laravel** (API REST estructurada para la lógica de negocio, enrutamiento seguro y orquestación de datos relacionales).
* **Persistencia / Base de Datos:** **MySQL / MariaDB** (Modelo relacional estricto con soporte polimórfico para interacciones sociales: usuarios, convenios, bitácoras, publicaciones, comentarios y mensajes).
* **Seguridad y Autenticación:** **Laravel Sanctum / JWT** (Control de acceso robusto basado en roles: Alumno, Tutor de Centro y Tutor de Empresa).
* **Comunicación en Tiempo Real (Sockets):** **Laravel Reverb + Laravel Echo** (Event broadcasting y canales privados para mensajería directa instantánea y notificaciones en vivo sin recargar la interfaz).
* **Integración con Servicios Externos (API de Terceros):**
  * *Opción prioritaria:* **Mapbox / OpenStreetMap (Nominatim)** para geolocalización de centros y empresas, visualización interactiva de ofertas y cálculo de proximidad.
  * *(Pendiente de valorar)*: Integración de API de firma electrónica certificada (sandbox de Signaturit / DocuSign) para validación legal telemática de anexos.
* **Infraestructura y Despliegue:**
  * Control de versiones bajo estándar Git Flow con commits y documentación en inglés.
  * *(Pendiente de valorar)*: Entorno de despliegue en nube pública (Vercel para frontend React; Render / Railway / VPS para backend Laravel y base de datos gestionada).

---

# Aspectos Innovadores y Diferenciación frente a la Competencia

Frente a portales generalistas (InfoJobs, LinkedIn) centrados exclusivamente en la oferta-demanda laboral y frente a las plataformas de las administraciones públicas (Séneca) limitadas a la burocracia rígida, la aportación diferencial de **.jar Company** se articula en torno a un único eje central:

## Eje Innovador Central: Trazabilidad Unificada (Triangulación Alumno – Centro – Empresa)
La verdadera innovación radica en romper los silos de información, creando un espacio compartido en tiempo real donde los tres actores clave interactúan de forma continua a lo largo de todo el periodo de prácticas.

De este núcleo de trazabilidad unificada se desprenden las siguientes **subaportaciones de valor**:

1. **Canal Social Activo (Feed de Publicaciones y Mensajería Directa):**
   Conexión bidireccional inmediata mediante mensajería privada 1 a 1 (para entrevistas rápidas, resolución de dudas o coordinación tutorial) y un muro de publicaciones donde centros y empresas anuncian novedades, eventos o vacantes urgentes.
2. **Cuaderno Digital y Evaluación Dinámica:**
   El alumno registra su actividad diaria/semanal, el tutor de empresa valida las horas y competencias desarrolladas con un clic, y el tutor docente supervisa el progreso académico sin esperar al final del trimestre ni recopilar partes en papel.
3. **Optimización Documental y Agilidad en Convenios:**
   Al disponer de los datos de las tres partes en un mismo ecosistema, la generación, revisión y validación de anexos y acuerdos de prácticas se automatiza en formatos estandarizados, reduciendo drásticamente la carga burocrática del profesorado.
4. **Filtrado por Competencias Específicas (*Skill-Based Matchmaking*):**
   Aprovechando el seguimiento académico del centro, las empresas no criban currículums ciegos, sino perfiles validados según los módulos formativos superados y habilidades técnicas reales asociadas a cada título formativo.
5. **Enfoque Transversal Multidisciplinar:**
   El sistema no se restringe a un solo sector (como el tecnológico), sino que incorpora taxonomías y competencias adaptadas a las 26 familias profesionales de la FP en España (Sanidad, Mecánica, Administración, Hostelería, etc.).

<br>

---

<br>

# Sprint 2: Estructuración y Planificación

**Semana 2 — Definición de estructura, recursos y presupuesto**

## 1. Incorporación del Feedback (Sprint Review 1)

Después de la revisión del Sprint 1 y de recibir el feedback del stakeholder, hemos realizado algunos cambios en nuestra propuesta para centrarnos en una idea más clara y que podamos desarrollar de forma realista.

En primer lugar, hemos decidido eliminar la comparación entre diferentes alternativas y centrarnos directamente en nuestra propuesta principal: **una plataforma SaaS que permita gestionar todo el proceso de las prácticas de los alumnos**, desde la búsqueda de empresas hasta el seguimiento y la evaluación final.

También hemos definido mejor cuál va a ser el aspecto más innovador de nuestro proyecto: la **Trazabilidad Unificada**, que consiste en conectar a los tres participantes principales del proceso: alumno, centro educativo y empresa.

La idea es que los tres puedan acceder a la información que les corresponda y realizar sus tareas desde una misma plataforma. Por ejemplo, el alumno podrá registrar las actividades que realiza, el tutor de la empresa podrá revisarlas y el tutor del centro podrá comprobar su progreso y evaluarlo.

A partir de esta idea principal, hemos organizado el resto de las funcionalidades, como el cuaderno de digital, la gestión de documentos, la búsqueda de prácticas por competencias y la comunicación entre usuarios.

Por último, hemos decidido utilizar **React para el frontend y Laravel para el backend**, conectados mediante una API REST. Para las funciones de comunicación en tiempo real utilizaremos Laravel Reverb y Echo. Todavía tenemos pendiente decidir qué servicio cloud utilizaremos y cómo integraremos la firma digital.

Con estos cambios buscamos tener una propuesta más concreta y evitar añadir funcionalidades que puedan complicar demasiado el desarrollo.

## 2. Arquitectura Modular del Sistema

Para organizar mejor el proyecto, hemos dividido la plataforma en cuatro módulos principales. Cada uno tendrá una función diferente, pero todos estarán conectados para que la información pueda compartirse cuando sea necesario.

### 2.1. Módulo de Identidad y Roles

Este módulo se encargará de gestionar los usuarios de la plataforma y controlar a qué funcionalidades puede acceder cada uno.

Hemos definido cuatro tipos de usuarios:

- **Alumno:** podrá consultar ofertas de prácticas, gestionar sus solicitudes, registrar actividades y consultar sus evaluaciones.
- **Tutor del centro educativo:** se encargará de supervisar las prácticas, revisar el seguimiento de los alumnos y realizar las evaluaciones académicas.
- **Tutor de empresa:** podrá revisar las actividades realizadas por los estudiantes y participar en su evaluación.
- **Administrador:** gestionará los usuarios, las empresas, los centros y los permisos de la plataforma.

Para la autenticación utilizaremos Laravel Sanctum, de manera que cada usuario pueda iniciar sesión de forma segura y acceder únicamente a la información que le corresponde.

### 2.2. Módulo de Prácticas y Seguimiento

Este será el módulo más importante del proyecto, ya que es donde aplicaremos nuestra idea de Trazabilidad Unificada.

Su objetivo es permitir que el alumno, el centro y la empresa puedan realizar el seguimiento de las prácticas desde un mismo lugar.

Las principales funcionalidades serán:

- Asignar alumnos a empresas y gestionar sus prácticas.
- Guardar y consultar convenios y otros documentos.
- Utilizar un cuaderno de bitácora digital para registrar las actividades realizadas.
- Permitir que el tutor de empresa revise y valide esas actividades.
- Facilitar que el tutor del centro supervise el progreso del alumno.
- Realizar evaluaciones finales basadas en competencias.

### 2.3. Módulo Marketplace y Matching

Este módulo servirá para conectar a los alumnos con las empresas que ofrecen plazas de prácticas.

Las empresas podrán publicar sus ofertas indicando las competencias necesarias, la ubicación y otros requisitos. Por su parte, los alumnos podrán consultar las ofertas y filtrarlas según sus intereses y habilidades.

También queremos incorporar un sistema de matching basado en competencias, que permita mostrar qué ofertas encajan mejor con cada estudiante.

Además, tenemos previsto utilizar Mapbox u OpenStreetMap para mostrar la ubicación de las empresas y facilitar la búsqueda de prácticas cercanas.

En un primer momento, este sistema será sencillo, utilizando filtros y comparaciones de requisitos, dejando funcionalidades más avanzadas para futuras versiones.

### 2.4. Módulo de Comunicación en Tiempo Real

Este módulo permitirá que los usuarios puedan comunicarse sin tener que depender de aplicaciones externas.

Incluiremos un muro de publicaciones donde los centros y empresas puedan compartir anuncios, convocatorias o información importante.

También habrá un sistema de mensajería privada entre usuarios autorizados, por ejemplo, entre un alumno y su tutor.

Para conseguir que los mensajes y notificaciones se actualicen en tiempo real, utilizaremos Laravel Reverb y Laravel Echo.

Nuestro objetivo es que toda la información relacionada con las prácticas esté centralizada y resulte más fácil comunicarse entre los participantes.

## 3. Asignación de Recursos

Una vez definida la estructura de la plataforma, hemos identificado los recursos que necesitaremos para desarrollar el proyecto.

### 3.1. Recursos humanos

Para organizarnos mejor, vamos a repartir las tareas según las diferentes áreas de desarrollo.

| Área | Responsabilidades |
|---|---|
| Coordinación y planificación | Organizar las tareas, gestionar el tablero ágil y revisar los avances |
| Diseño y frontend | Crear las interfaces, los prototipos y desarrollar la parte visual con React |
| Backend y base de datos | Desarrollar la API con Laravel, la lógica de negocio y la gestión de datos |
| Pruebas y documentación | Comprobar el funcionamiento, detectar errores y mantener la documentación |

Aunque cada integrante tenga unas responsabilidades principales, todos podremos colaborar en otras partes cuando sea necesario, especialmente durante las pruebas y la integración.

### 3.2. Recursos tecnológicos

Las herramientas que hemos seleccionado son las siguientes:

| Herramienta | Uso |
|---|---|
| React | Desarrollo del frontend |
| Laravel | Desarrollo del backend |
| PostgreSQL | Base de datos propuesta |
| Laravel Sanctum | Autenticación |
| Laravel Reverb y Echo | Mensajería y notificaciones |
| GitHub | Control de versiones y trabajo en equipo |
| Figma | Diseño de pantallas y prototipos |
| Trello o GitHub Projects | Organización de las tareas |
| Postman | Pruebas de la API |
| Mapbox / OpenStreetMap | Geolocalización |

La mayoría son herramientas gratuitas o de código abierto, lo que nos ayudará a reducir los costes del proyecto.

En cuanto a los recursos materiales, necesitaremos principalmente nuestros ordenadores, conexión a Internet y un servidor donde podamos probar la aplicación.

## 4. Cálculo del Presupuesto

Aunque se trata de un proyecto académico, hemos realizado una estimación de los costes que tendría desarrollar una primera versión funcional de nuestra plataforma.

Para hacer el cálculo, hemos supuesto un equipo de cuatro personas trabajando durante diez semanas de desarrollo, con una dedicación aproximada de ocho horas semanales por persona.

Esto supondría unas **320 horas de trabajo en total**.

### 4.1. Costes de desarrollo

| Actividad | Horas estimadas | Coste estimado |
|---|---:|---:|
| Análisis y diseño | 40 h | 800 € |
| Desarrollo frontend | 85 h | 1.870 € |
| Desarrollo backend | 100 h | 2.400 € |
| Pruebas y seguridad | 55 h | 1.100 € |
| Documentación y despliegue | 40 h | 800 € |
| **Total** | **320 h** | **6.970 €** |

Estos costes son orientativos y representan el valor aproximado del trabajo si fuera un proyecto profesional. No significa que realmente vayamos a gastar esa cantidad.

### 4.2. Costes de infraestructura

También hemos tenido en cuenta algunos gastos necesarios para poner en funcionamiento la plataforma.

| Recurso | Coste estimado |
|---|---:|
| Servidor cloud (3 meses) | 90 € |
| Almacenamiento y copias de seguridad | 30 € |
| Dominio web | 15 € |
| Servicio de correo | 30 € |
| **Total** | **165 €** |

Por tanto, el coste estimado entre desarrollo e infraestructura sería de **7.135 €**. Si añadimos un 15 % para posibles imprevistos, el presupuesto total ascendería a **8.205,25 €**.

En nuestro caso, al tratarse de un proyecto académico, el gasto real sería mucho menor, ya que el desarrollo lo realizaremos nosotros mismos y utilizaremos herramientas gratuitas siempre que sea posible.

Estas cantidades son una primera estimación y podrán cambiar dependiendo de los servicios que finalmente utilicemos.

## 5. Documentación del Diseño

En este sprint también hemos empezado a definir cómo funcionará internamente la aplicación y qué pantallas necesitaremos desarrollar.

La idea no es realizar todavía todos los diagramas y diseños definitivos, sino preparar lo necesario para poder empezar a programar con una estructura clara.

### 5.1. Arquitectura técnica

Hemos decidido separar el frontend del backend.

El frontend, desarrollado con React, será la parte con la que interactúen los usuarios. Desde ahí podrán consultar información, rellenar formularios y realizar las diferentes acciones de la plataforma.

El backend, desarrollado con Laravel, se encargará de procesar las solicitudes, aplicar las reglas de negocio y comunicarse con la base de datos.

Para almacenar la información proponemos utilizar PostgreSQL.

La comunicación entre React y Laravel se realizará mediante una API REST, mientras que para las funciones de tiempo real utilizaremos WebSockets con Reverb y Echo.

Esta separación nos permitirá organizar mejor el código y trabajar en distintas partes de la aplicación de forma más independiente.

### 5.2. Estructura de la base de datos

Hemos identificado algunas de las entidades principales que necesitaremos almacenar:

- **Usuarios:** información de alumnos, tutores y administradores.
- **Centros educativos:** datos de los centros que utilicen la plataforma.
- **Empresas:** información de las empresas colaboradoras.
- **Ofertas:** plazas de prácticas publicadas.
- **Prácticas:** asignaciones de alumnos a empresas.
- **Cuaderno:** actividades registradas por los estudiantes.
- **Evaluaciones:** resultados y competencias adquiridas.
- **Documentos:** convenios, anexos y otros archivos.
- **Mensajes:** comunicaciones entre usuarios.

Estas entidades estarán relacionadas entre sí para que, por ejemplo, podamos consultar todas las actividades y evaluaciones correspondientes a una práctica concreta.

También tendremos que guardar información sobre las validaciones y cambios importantes para conseguir la trazabilidad que buscamos.

### 5.3. Funcionamiento general de la plataforma

El proceso que seguirá un alumno será aproximadamente el siguiente:

1. Se registra o accede a la plataforma.
2. Consulta las ofertas de prácticas disponibles.
3. Solicita una plaza que se ajuste a su perfil.
4. El centro y la empresa gestionan su asignación.
5. Una vez iniciadas las prácticas, registra sus actividades en el cuaderno.
6. Los tutores revisan y validan su progreso.
7. Al finalizar, se realiza la evaluación y se cierra el expediente.

Durante todo este proceso, cada usuario podrá consultar la información correspondiente a su rol.

### 5.4. Diseño de interfaces

Para visualizar cómo será la plataforma, realizaremos unos primeros prototipos en Figma.

Las pantallas que consideramos más importantes son:

- Inicio de sesión.
- Panel principal o dashboard.
- Listado de ofertas de prácticas.
- Perfil del alumno y detalle de sus prácticas.
- Cuaderno.
- Apartado de evaluaciones.
- Mensajería y notificaciones.
- Panel de administración.

Por ahora nos centraremos en diseños sencillos que permitan entender la distribución de los elementos y cómo se moverá el usuario por la aplicación.

Más adelante podremos mejorar los detalles visuales y la experiencia de usuario.

### 5.5. Seguridad y funcionamiento

También hemos tenido en cuenta algunos aspectos importantes que deberá cumplir la plataforma.

En primer lugar, cada usuario tendrá unos permisos específicos, evitando que pueda acceder a información que no le corresponde.

Además, tendremos que proteger los datos personales de alumnos, empresas y centros educativos, y mantener un registro de las acciones importantes.

La aplicación deberá adaptarse a diferentes tamaños de pantalla, funcionar en los navegadores habituales y ofrecer una navegación sencilla.

Por último, realizaremos pruebas durante el desarrollo para comprobar que los diferentes módulos funcionan correctamente y que la información se transmite sin errores.

## 6. Organización del Desarrollo

Para no intentar desarrollar todas las funcionalidades a la vez, vamos a trabajar de forma progresiva.

Nuestra prioridad será conseguir una primera versión funcional que permita demostrar la idea principal del proyecto: el seguimiento completo de unas prácticas entre alumno, centro y empresa.

Hemos planteado el siguiente orden de trabajo:

| Fase | Trabajo principal |
|---|---|
| 1 | Configuración del proyecto, usuarios y autenticación |
| 2 | Gestión de empresas, alumnos y asignaciones |
| 3 | Desarrollo del cuaderno de bitácora y validaciones |
| 4 | Marketplace, ofertas y comunicación |
| 5 | Integración, pruebas y correcciones |

Las funciones más avanzadas, como el matching inteligente, la firma digital integrada o algunas características sociales, se podrán ampliar cuando tengamos funcionando la base del sistema.

Para controlar el avance utilizaremos un tablero ágil con tareas pendientes, en progreso, en revisión y completadas.

## 7. Conclusión del Sprint 2

Durante este sprint hemos pasado de tener una idea general de la plataforma a definir cómo vamos a organizarla y desarrollarla.

Hemos incorporado el feedback recibido en el Sprint 1, establecido los cuatro módulos principales, elegido las tecnologías que vamos a utilizar y realizado una primera estimación de recursos y presupuesto.

También hemos empezado a plantear la estructura de la base de datos, el funcionamiento de las principales funcionalidades y las pantallas que necesitará la aplicación.

Consideramos que lo más importante es comenzar desarrollando la parte de gestión y seguimiento de prácticas, ya que es donde se encuentra el principal valor de nuestro proyecto.

Con esta planificación tenemos una base más clara para comenzar la implementación en los próximos sprints, aunque todavía tendremos que ajustar algunos detalles conforme avancemos en el desarrollo.