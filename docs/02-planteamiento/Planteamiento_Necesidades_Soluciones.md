
# PractiCatch · Plataforma integral de gestión de prácticas formativas

## 1. Necesidad detectada y contexto

### El problema

La Ley Orgánica 3/2022 y el Real Decreto 659/2023 establecen el carácter dual de la FP y regulan la formación en empresa, en la que participan tanto el centro como la empresa. Esto hace especialmente importante coordinar las asignaciones, el seguimiento y la evaluación. En nuestro planteamiento hemos identificado tres necesidades a resolver:

- **Gestión analógica y burocracia dispersa:** La información puede acabar repartida entre documentos, correos y hojas de cálculo, lo que dificulta consultar el estado de una práctica en un solo lugar.

- **Desconexión oferta y demanda:** Los portales generalistas no están pensados específicamente para relacionar los resultados de aprendizaje de FP con las ofertas de formación en empresa.

- **Falta de visibilidad y trazabilidad para el alumnado:** Queremos facilitar que cada estudiante consulte sus solicitudes, registre actividades y conozca el estado de sus revisiones desde la misma plataforma.

### ¿A quién afecta?

- Alumnos de FP (todas las familias profesionales): Dificultad para encontrar empresas afines a su perfil y seguimiento opaco de su periodo de prácticas.

- Tutores de centros educativos: Sobrecarga administrativa en la gestión de anexos y tutorización de decenas de alumnos de forma simultánea.

- Empresas colaboradoras (PYMES y grandes corporaciones): Costes elevados y lentitud en la selección de perfiles en prácticas, sumado a la fricción de gestionar convenios heterogéneos.

### Información utilizada para justificar la necesidad

- **Marco legal:** la [Ley Orgánica 3/2022](https://www.boe.es/buscar/act.php?id=BOE-A-2022-5139) y el [Real Decreto 659/2023](https://www.boe.es/buscar/act.php?id=BOE-A-2023-16889) regulan el carácter dual de la FP, la colaboración con empresas y las funciones de los tutores.
- **Dimensión del sector:** según los [datos avance del Ministerio para el curso 2025-2026](https://www.educacionfpydeportes.gob.es/prensa/actualidad/2026/07/20260731-datosavance.html), se registraron **1.211.062 estudiantes de FP** en España. Esta cifra muestra el tamaño del sector, aunque no equivale al número de clientes potenciales de nuestra plataforma.
- **Protección de datos:** la [guía para centros educativos de la AEPD](https://www.aepd.es/guias/guia-centros-educativos.pdf) nos sirve como referencia para plantear el acceso por roles y el tratamiento de datos del alumnado.

Las dificultades concretas descritas son **necesidades detectadas por el equipo**, no resultados de una encuesta. Para validarlas comercialmente habría que hablar con centros y empresas antes de lanzar el servicio.

## 2. Propuesta de solución: plataforma integral de ciclo completo (SaaS)

Nuestra solución consiste en una plataforma web integral que digitaliza de principio a fin todo el ciclo de vida de las prácticas formativas, fusionando la gestión administrativa y el seguimiento pedagógico con un entorno social activo de comunicación e interacción directa.

Con esta plataforma queremos evitar que cada participante tenga que utilizar una herramienta diferente para gestionar una misma práctica. La intención es que una asignación, los documentos asociados, las actividades del alumno y la evaluación puedan consultarse desde un mismo expediente, siempre respetando los permisos de cada usuario.

### Alternativas valoradas

Hemos comparado brevemente tres formas de abordar el problema antes de centrarnos en la plataforma SaaS:

| Alternativa | Ventaja | Limitación |
|---|---|---|
| Seguir con correos, documentos y hojas de cálculo | Coste de implantación bajo | Información dispersa y seguimiento manual |
| Utilizar portales de empleo y herramientas separadas | Permite aprovechar servicios existentes | No reúne candidaturas, bitácoras y validaciones en un expediente común |
| Crear una plataforma SaaS integral | Centraliza el proceso y permite trazabilidad por roles | Requiere más desarrollo, mantenimiento y captación de centros y empresas |

**Elegimos la tercera opción** porque responde mejor al problema completo. La comparación sirve para justificar la decisión; el proyecto se desarrollará únicamente sobre esa solución.

### Justificación de la elección

Se apuesta directamente por este modelo integral frente a desarrollos parciales por los siguientes motivos clave:

1. **Resolución integral del flujo operativo:** Abarca desde la publicación de la oferta y la postulación hasta la firma de convenios, el cuaderno de bitácora semanal, la evaluación final y los canales directos de interacción.

2. **Entorno de comunidad y comunicación en tiempo real:** Integra un feed dinámico de publicaciones y mensajería instantánea privada, permitiendo a empresas, tutores y alumnos resolver dudas, compartir convocatorias y hacer networking sin depender de correos externos.

3. **Modelo de negocio sostenible (SaaS B2B):** Consultar empresas y ofertas es gratis para todos y las empresas publican sus ofertas sin coste. Los centros, públicos o privados, se suscriben para el seguimiento (12 € por alumno y curso) y las empresas pueden patrocinar centros (150 € por centro y año) para que sus ofertas aparezcan primero. Son precios hipotéticos que validaremos en el piloto. El uso es 100 % gratuito para el estudiante.

4. **Escalabilidad horizontal:** Su arquitectura modular permite arrancar dando cobertura a todas las familias de Formación Profesional de España y expandirse progresivamente hacia las prácticas curriculares de grados y másteres universitarios.

### Evolución de la propuesta a partir del feedback recibido

Después de revisar el planteamiento inicial y recibir el feedback del stakeholder, hemos realizado algunos cambios para centrarnos en una idea más clara y que podamos desarrollar de forma realista.

En primer lugar, hemos decidido no desarrollar varias propuestas por separado y centrarnos directamente en nuestra solución elegida: **una plataforma SaaS que permita gestionar todo el proceso de las prácticas de los alumnos**, desde la búsqueda de empresas hasta el seguimiento y la evaluación final.

También hemos definido mejor cuál va a ser el aspecto más innovador de nuestro proyecto: la **Trazabilidad Unificada**, que consiste en conectar a los tres participantes principales del proceso: alumno, centro educativo y empresa.

La idea es que los tres puedan acceder a la información que les corresponda y realizar sus tareas desde una misma plataforma. Por ejemplo, el alumno podrá registrar las actividades que realiza, el tutor de la empresa podrá revisarlas y el tutor del centro podrá comprobar su progreso y evaluarlo.

A partir de esta idea principal, hemos organizado el resto de las funcionalidades, como el cuaderno de bitácora digital, la gestión de documentos, la búsqueda de prácticas por competencias y la comunicación entre usuarios.

Por último, hemos decidido utilizar **React para el frontend y Laravel para el backend**, conectados mediante una API REST. Para las funciones de comunicación en tiempo real utilizaremos Laravel Reverb y Echo. En cuanto a la infraestructura, utilizaremos **MySQL** en una máquina virtual de Microsoft Azure, donde también alojaremos la aplicación. La firma digital certificada queda fuera de la primera versión.

Con estos cambios buscamos tener una propuesta más concreta y evitar añadir funcionalidades que puedan complicar demasiado el desarrollo.

Por eso hemos diferenciado entre lo que consideramos necesario para la primera versión y las ampliaciones que podremos abordar después. La primera versión debe demostrar sobre todo que el alumno, el tutor del centro y el tutor de empresa pueden compartir el seguimiento de una práctica de forma organizada.

## 3. Aspectos innovadores y diferenciación frente a la competencia

A diferencia de una búsqueda de ofertas en portales generalistas o de utilizar herramientas administrativas por separado, **.jar Company** propone reunir ofertas, expedientes, seguimiento y comunicación. Su principal elemento diferenciador es:

### Eje innovador central: Trazabilidad Unificada (Triangulación Alumno – Centro – Empresa)

La verdadera innovación radica en romper los silos de información, creando un espacio compartido en tiempo real donde los tres actores clave interactúan de forma continua a lo largo de todo el periodo de prácticas.

Esto no significa que todos puedan modificar cualquier dato. Cada participante tendrá unas responsabilidades concretas. Lo importante es que las acciones queden relacionadas: por ejemplo, cuando el alumno entregue una entrada de bitácora, el tutor de empresa podrá revisarla y el tutor del centro podrá consultar su estado. Así se podrá saber qué se ha hecho, quién ha intervenido y qué queda pendiente.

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

## 4. Arquitectura modular del sistema

Para organizar mejor el proyecto, hemos dividido la plataforma en cuatro módulos principales. Cada uno tendrá una función diferente, pero todos estarán conectados para que la información pueda compartirse cuando sea necesario.

### Módulo de identidad y roles

Este módulo se encargará de gestionar los usuarios de la plataforma y controlar a qué funcionalidades puede acceder cada uno.

Hemos definido cuatro tipos de usuarios:

- **Alumno:** podrá consultar ofertas de prácticas, gestionar sus solicitudes, registrar actividades y consultar sus evaluaciones.

- **Tutor del centro educativo:** se encargará de supervisar las prácticas, revisar el seguimiento de los alumnos y realizar las evaluaciones académicas.

- **Tutor de empresa:** podrá revisar las actividades realizadas por los estudiantes y participar en su evaluación.

- **Administrador:** gestionará los usuarios, las empresas, los centros y los permisos de la plataforma.

Para la autenticación utilizaremos Laravel Sanctum en modo SPA, con sesión por cookies, de manera que cada usuario pueda iniciar sesión de forma segura y acceder únicamente a la información que le corresponde.

En el primer sprint desarrollaremos un **inicio de sesión básico** con los cuatro roles, para que empresas y alumnos puedan operar en el Marketplace. La gestión completa de usuarios y los permisos detallados por rol llegarán en sprints posteriores.

Para empezar planteamos un inicio de sesión que lleve a cada persona a su panel correspondiente; mientras no esté el formulario de creación de usuarios, los usuarios de prueba se crearán con seeders. También tendremos que comprobar que un alumno no pueda entrar en las opciones de administración o consultar información privada de otros estudiantes.

### Módulo de prácticas y seguimiento

Este será el módulo más importante del proyecto, ya que es donde aplicaremos nuestra idea de Trazabilidad Unificada.

Su objetivo es permitir que el alumno, el centro y la empresa puedan realizar el seguimiento de las prácticas desde un mismo lugar.

Las principales funcionalidades serán:

- Asignar alumnos a empresas y gestionar sus prácticas.

- Guardar y consultar convenios y otros documentos.

- Utilizar un cuaderno de bitácora digital para registrar las actividades realizadas.

- Permitir que el tutor de empresa revise y valide esas actividades.

- Facilitar que el tutor del centro supervise el progreso del alumno.

- Realizar evaluaciones finales basadas en competencias.

Por ejemplo, cuando un alumno termine una jornada de prácticas, podrá registrar lo que ha hecho. Después, su tutor de empresa podrá revisar esa información y el tutor del centro podrá comprobar que está cumpliendo los objetivos formativos.

De esta manera, tendremos un historial de todo el proceso y evitaremos que la información esté repartida entre correos, documentos y aplicaciones diferentes.

Para que ese historial sea útil, cada entrada de bitácora tendrá al menos una fecha, una descripción, un alumno responsable y un estado de revisión. Las validaciones estarán vinculadas al tutor que las realice. Esto nos servirá tanto para supervisar las prácticas como para detectar actividades pendientes de revisar.

### Módulo marketplace y matching

Este módulo servirá para conectar a los alumnos con las empresas que ofrecen plazas de prácticas.

Las empresas podrán publicar sus ofertas indicando las competencias necesarias, la ubicación y otros requisitos. Por su parte, los alumnos podrán consultar las ofertas y filtrarlas según sus intereses y habilidades.

También queremos incorporar un sistema de matching basado en competencias, que permita mostrar qué ofertas encajan mejor con cada estudiante.

Además, utilizaremos OpenStreetMap para mostrar la ubicación de las empresas y facilitar la búsqueda de prácticas cercanas.

En un primer momento, este sistema será sencillo, utilizando filtros y comparaciones de requisitos, dejando funcionalidades más avanzadas para futuras versiones.

Así evitamos depender desde el inicio de un sistema de recomendaciones complejo. Primero necesitamos que las empresas puedan publicar correctamente las ofertas y que el alumnado pueda encontrarlas y presentar su candidatura.

### Módulo de comunicación en tiempo real

Este módulo permitirá que los usuarios puedan comunicarse sin tener que depender de aplicaciones externas.

Incluiremos un muro de publicaciones donde los centros y empresas puedan compartir anuncios, convocatorias o información importante.

También habrá un sistema de mensajería privada entre usuarios autorizados, por ejemplo, entre un alumno y su tutor.

Para conseguir que los mensajes y notificaciones se actualicen en tiempo real, utilizaremos Laravel Reverb y Laravel Echo.

Nuestro objetivo es que toda la información relacionada con las prácticas esté centralizada y resulte más fácil comunicarse entre los participantes.

También tendremos que definir qué usuarios pueden hablar entre sí y qué comunicaciones deben quedar asociadas a una práctica. La mensajería deberá respetar los permisos establecidos en el módulo de identidad.

## 5. Tecnologías e infraestructura

Para garantizar una solución desacoplada, escalable y mantenible con soporte para comunicación en tiempo real, se define el siguiente mapa tecnológico:

* **Frontend:** **React** (SPA interactiva orientada a componentes, gestión de estados complejos para feed interactivo y chat, navegación fluida sin recargas).

* **Backend:** **Laravel** (API REST estructurada para la lógica de negocio, enrutamiento seguro y orquestación de datos relacionales).

* **Persistencia / Base de Datos:** **MySQL** (base de datos relacional instalada en una máquina virtual de Microsoft Azure para almacenar usuarios, convenios, bitácoras, publicaciones, comentarios y mensajes).

* **Seguridad y Autenticación:** **Laravel Sanctum** en modo SPA, con sesión por cookies, y **Policies y Gates** de Laravel (autenticación y control de acceso según los roles: Alumno, Tutor de Centro, Tutor de Empresa y Administrador).

* **Comunicación en Tiempo Real (Sockets):** **Laravel Reverb + Laravel Echo** (Event broadcasting y canales privados para mensajería directa instantánea y notificaciones en vivo sin recargar la interfaz).

* **Integración con Servicios Externos (API de Terceros):**

  * **OpenStreetMap + Nominatim** para geolocalización de centros y empresas, visualización interactiva de ofertas y cálculo de proximidad.

  * **(Fuera de la primera versión)**: Integración de API de firma electrónica certificada (sandbox de Signaturit / DocuSign) para validación legal telemática de anexos.

* **Infraestructura y Despliegue:**

  * Control de versiones con Git Flow (ramas `main` y `develop`), una rama por issue e integración mediante pull request revisada por un compañero.

  * Despliegue en una **máquina virtual B1ms de Microsoft Azure** (con el crédito de Azure for Students durante el piloto), donde Nginx sirve el frontend React, la API Laravel, Reverb y MySQL.

### Viabilidad técnica y limitaciones principales

La propuesta es viable como desarrollo progresivo con las tecnologías elegidas, pero debemos tener en cuenta estas limitaciones:

| Riesgo o limitación | Cómo lo abordaremos |
|---|---|
| Tiempo limitado del equipo | Seguir el orden por sprints y dejar como reserva las historias que no sean críticas |
| Integración de React, Laravel y MySQL | Comprobar las conexiones y la autenticación con pruebas sencillas desde el comienzo |
| Datos personales y permisos | Aplicar accesos por rol, validar formularios y seguir las orientaciones de la AEPD |
| Coste y configuración del alojamiento | Empezar con recursos mínimos y revisar importes con la [calculadora de Azure](https://azure.microsoft.com/es-es/pricing/calculator/) |
| Firma electrónica y matching avanzado | Dejarlos fuera del primer alcance hasta confirmar su viabilidad |

No afirmamos que la infraestructura o la firma digital estén implantadas: son decisiones previstas que habrá que comprobar durante el desarrollo.

---

## 6. Asignación de recursos y métodos de trabajo

Una vez definida la estructura de la plataforma, hemos identificado los recursos que necesitaremos para desarrollar el proyecto.

### Recursos humanos

Somos **tres integrantes**. Para organizarnos, repartimos el trabajo por áreas de responsabilidad; las cuatro filas siguientes no representan cuatro personas distintas. El responsable concreto de cada tarea se indica en el tablero ágil.

| Área | Responsabilidades |
|---|---|
| Coordinación y planificación | Organizar las tareas, gestionar el tablero ágil y revisar los avances |
| Diseño y frontend | Crear las interfaces, los prototipos y desarrollar la parte visual con React |
| Backend y base de datos | Desarrollar la API con Laravel, la lógica de negocio y la gestión de datos |
| Pruebas y documentación | Comprobar el funcionamiento, detectar errores y mantener la documentación |

Aunque cada integrante tenga responsabilidades principales, todos podremos colaborar en pruebas e integración. Según el compromiso del equipo, contamos con **300 horas disponibles** (3 personas × 10 horas semanales × 10 semanas). La estimación técnica inicial del MVP era de **320 horas**; las 20 horas de diferencia se cubren dejando fuera lo no crítico, que queda como reserva en el Product Backlog.

### Recursos tecnológicos

Las herramientas que hemos seleccionado son las siguientes:

| Herramienta | Uso |
|---|---|
| React | Desarrollo del frontend |
| Laravel | Desarrollo del backend |
| MySQL | Base de datos (en la máquina virtual de Azure) |
| Microsoft Azure | Máquina virtual B1ms para el despliegue |
| Laravel Sanctum | Autenticación |
| Laravel Reverb y Echo | Mensajería y notificaciones |
| GitHub | Control de versiones y trabajo en equipo |
| Figma | Diseño de pantallas y prototipos |
| GitHub Projects | Organización de las tareas por sprints |
| Postman | Pruebas de la API |
| OpenStreetMap + Nominatim | Geolocalización |

La mayoría son herramientas gratuitas o de código abierto, aunque algunos servicios de Azure podrían tener costes según la configuración que elijamos.

En cuanto a los recursos materiales, necesitaremos principalmente nuestros ordenadores, conexión a Internet y una máquina virtual de Azure donde desplegar y probar la aplicación.

### Métodos de trabajo

Para llevar el proyecto de forma organizada, utilizaremos los siguientes métodos:

| Método | Breve explicación |
|---|---|
| Scrum | Organizaremos el trabajo en sprints de 2 semanas, fijando objetivos y revisando los resultados de cada uno. |
| Tablero de GitHub Projects | Cada sprint se sigue en el tablero con las columnas Product Backlog, Sprint Backlog, In Progress, In Review y Done. |
| Prototipado | Diseñaremos las pantallas principales en Figma antes de programarlas. |
| Desarrollo incremental | Primero crearemos las funciones básicas y después añadiremos las demás. |
| Pruebas funcionales | Comprobaremos que las funciones hacen lo que esperamos y corregiremos los errores detectados. |

Estos métodos nos ayudarán a repartir el trabajo y llevar un seguimiento de lo que vamos haciendo.

Además, cada tarea del tablero tendrá una persona responsable, una breve descripción y un estado actualizado. Cuando terminemos una parte del proyecto, la revisaremos antes de darla por completada. De esta forma podremos detectar antes los bloqueos y repartir mejor el trabajo entre los integrantes.

## 7. Presupuesto y Viabilidad Económica

Al tratarse de un proyecto académico, no incluimos salarios: el MVP lo desarrollamos los tres integrantes con 300 horas de trabajo (3 personas × 10 horas semanales × 10 semanas, es decir, 5 sprints). Los costes se calculan con precios publicados en diciembre de 2026, y la infraestructura se basa en una máquina virtual de Azure que aloja también la base de datos MySQL.

### 7.1. Año 1 · Piloto gratuito (sin facturar)

| Concepto | Importe |
|---|---:|
| Máquina virtual Azure B1ms (API, Reverb y MySQL) | 184,08 € |
| IP pública estática (estimación) | 38,40 € |
| Correo (Brevo) y mapas (OpenStreetMap) | 0 € |
| Dominio .es (primer año) | 0,01 € |
| Contingencia (10 %) | 22,25 € |
| Crédito Azure for Students | −87,55 € |
| **Desembolso real** | **157,19 €** |

El piloto cuesta unos 52 € por integrante.

### 7.2. Año 2 · Lanzamiento comercial

| Concepto | Importe |
|---|---:|
| Infraestructura Azure | 222,48 € |
| Renovación del dominio | 9,99 € |
| Cuota de autónomo, 1 socio (tarifa plana de 88,64 €/mes) | 1.063,68 € |
| Gestoría online (30,19 €/mes con IVA) | 362,28 € |
| Registro de marca en la OEPM (electrónico) | 127,88 € |
| Contingencia (10 %) | 178,63 € |
| **Total año 2** | **1.964,94 €** |

Casi todo el coste del año 2 corresponde a la cuota de autónomo y a la gestoría, que solo se pagan cuando empezamos a facturar. Las suscripciones y los patrocinios se cobran por transferencia, sin comisiones.

### 7.3. Rentabilidad

Para cubrir los costes del año 2 bastan 164 alumnos suscritos, menos que un solo centro pequeño.

| Escenario | Centros | Alumnos | Patrocinios | Resultado |
|---|---:|---:|---:|---:|
| Pesimista | 1 | 150 | 0 | −165 € |
| Base | 3 | 900 | 3 | +9.285 € |
| Optimista | 6 | 1.800 | 8 | +20.835 € |

En los años 3 y 4, el objetivo es que los tres cobremos un sueldo de desarrollador junior (unos 98.400 € al año con Seguridad Social y gastos). Para ello harían falta 8.198 alumnos en 28 centros, menos del 1 % del mercado.

*Precios y escenarios hipotéticos que validaremos en el piloto, con centros de 300 alumnos de media.*

## 8. Diseño y funcionamiento de la plataforma

Para explicar mejor cómo funcionará nuestra propuesta, hemos preparado dos diagramas y cinco wireframes. Los diagramas muestran la arquitectura y el recorrido de las prácticas, mientras que los wireframes enseñan cómo podrían ser las pantallas principales. Son diseños iniciales que iremos mejorando durante el desarrollo.

### Diagrama de arquitectura general

Este diagrama muestra cómo se conectarán las tecnologías elegidas. Los usuarios utilizarán una interfaz hecha con React, que se comunicará con Laravel mediante una API REST. MySQL, en la máquina virtual de Azure, almacenará la información y Laravel Reverb y Echo permitirán enviar mensajes y notificaciones en tiempo real.

```mermaid
flowchart LR
    U["Usuarios: Alumno, Tutores y Administrador"]
    FE["Frontend: React + Laravel Echo"]
    API["Backend: Laravel + Sanctum + API REST"]
    DB[("MySQL en Azure")]
    WS["Laravel Reverb: WebSockets"]
    U --> FE
    FE <-->|API REST| API
    API <-->|Datos| DB
    API -->|Eventos| WS
    WS -->|Notificaciones| FE
```

### Diagrama de funcionamiento de las prácticas

Aquí representamos el proceso desde que un alumno solicita una plaza hasta que termina sus prácticas. El alumno registrará sus actividades en la bitácora y los tutores podrán revisarlas, validarlas o pedir correcciones. Las acciones importantes quedarán reflejadas en un historial para mantener la **Trazabilidad Unificada**.

```mermaid
flowchart TD
    A["Alumno inicia sesión"]
    B["Consulta ofertas de prácticas"]
    C["Solicita una plaza"]
    D["Centro y empresa gestionan la asignación"]
    E["Se formalizan las prácticas y sus documentos"]
    F["Alumno registra actividades en la bitácora"]
    G{"Tutor de empresa: ¿valida la actividad?"}
    H["Alumno corrige la actividad"]
    I{"Tutor del centro: ¿valida la actividad?"}
    J["Se solicita una revisión"]
    K["Actividad validada y registrada"]
    L{"¿Han finalizado las prácticas?"}
    M["Evaluación final de competencias"]
    N["Cierre del expediente"]
    T["Historial de trazabilidad unificada"]
    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G -->|No| H
    H --> F
    G -->|Sí| I
    I -->|No| J
    J --> F
    I -->|Sí| K
    K --> L
    L -->|No| F
    L -->|Sí| M
    M --> N
    D -.-> T
    G -.-> T
    I -.-> T
    K -.-> T
    N -.-> T
    style A fill:#EAF6FD,stroke:#2D87B8,color:#183B58
    style F fill:#EAF6FD,stroke:#2D87B8,color:#183B58
    style G fill:#FFF0DF,stroke:#DC9550,color:#63390F
    style I fill:#FFF0DF,stroke:#DC9550,color:#63390F
    style K fill:#E8F5E9,stroke:#65A56C,color:#20552B
    style N fill:#E8F5E9,stroke:#65A56C,color:#20552B
    style T fill:#F2EFFB,stroke:#7869AE,color:#302554
```

### Prototipos de las pantallas principales

Hemos preparado cinco wireframes para mostrar la organización de las pantallas y las funciones que tendrá cada usuario. Todavía son prototipos: no significan que la aplicación esté programada.

#### Inicio de sesión

![Wireframe de inicio de sesión de .jar Company](../01-exploracion/img/inicio_sesion.png)

Esta será la pantalla de acceso común. Los usuarios introducirán su correo y contraseña y, una vez identificados, accederán al panel correspondiente a su rol. También se muestra cómo se avisará si las credenciales son incorrectas.

#### Creación y gestión de usuarios

![Wireframe del panel de administración y gestión de usuarios](../01-exploracion/img/gestion_usuarios.png)

Desde este panel, el administrador podrá consultar, buscar y crear usuarios, asignarles un rol y asociarlos a un centro o empresa. Lo desarrollaremos en el último sprint; mientras tanto, los usuarios de prueba se crearán directamente en la base de datos.

#### Panel del alumno: ofertas y empresas cercanas

![Wireframe del panel del alumno y búsqueda de ofertas](../01-exploracion/img/alumno.png)

El alumno podrá ver su perfil, sus competencias y las ofertas disponibles. También tendrá filtros de búsqueda y un mapa de empresas cercanas para encontrar prácticas que encajen con su formación.

#### Bitácora digital y trazabilidad unificada

![Wireframe de la bitácora y trazabilidad del alumno](../01-exploracion/img/bitacora.png)

El alumno podrá registrar las actividades realizadas, consultar sus horas y comprobar si los tutores las han validado o han pedido correcciones. A la derecha se muestra el historial de intervenciones de los distintos participantes, que es una parte central de nuestra propuesta.

#### Panel del tutor de empresa

![Wireframe del panel del tutor de empresa](../01-exploracion/img/tutor.png)

El tutor podrá consultar los alumnos asignados, revisar sus bitácoras, gestionar validaciones y acceder a convenios y evaluaciones. También dispondrá de un espacio para comunicarse con los participantes de las prácticas.

Estos prototipos nos sirven como base para seguir trabajando en Figma y para mostrar de forma visual nuestra propuesta durante la presentación final.

## 9. Organización del desarrollo y prioridades

Para no intentar desarrollar todas las funcionalidades a la vez, vamos a trabajar de forma progresiva.

Nuestra prioridad será conseguir una primera versión funcional que permita demostrar la idea principal del proyecto: el seguimiento completo de unas prácticas entre alumno, centro y empresa.

**Hemos decidido empezar por el Marketplace**, porque es lo que atrae a centros y empresas a la plataforma: sin ofertas no hay prácticas que seguir. El primer sprint incluye también un inicio de sesión básico con los cuatro roles.

Trabajaremos en 5 sprints de 2 semanas, del 8 de enero al 18 de marzo de 2027:

| Sprint | Trabajo principal |
|---|---|
| Sprint 1 | Base técnica (React + Laravel + MySQL en Azure), modelo de datos, inicio de sesión y primeras ofertas |
| Sprint 2 | Marketplace y Matching: perfil por competencias, filtros, mapa y candidaturas |
| Sprint 3 | Prácticas y Seguimiento: asignaciones, convenios, bitácora y validación dual |
| Sprint 4 | Trazabilidad, evaluación final y chat en tiempo real |
| Sprint 5 | Gestión de usuarios, integración, pruebas y cierre |

Las funciones más avanzadas, como el matching inteligente, la firma digital integrada o algunas características sociales, se podrán ampliar cuando tengamos funcionando la base del sistema.

Para controlar el avance utilizamos un tablero en GitHub Projects con las columnas Product Backlog, Sprint Backlog, In Progress, In Review y Done, y una iteración por sprint. Las tareas, sus responsables y las revisiones de cada sprint quedan registradas en el propio tablero.

### Alcance de la primera versión

Aunque la plataforma esté pensada para gestionar todo el ciclo de las prácticas, no intentaremos implementar todos los módulos al mismo tiempo. Empezaremos por la base técnica y el Marketplace, con un inicio de sesión básico, y después desarrollaremos la asignación de prácticas y el seguimiento mediante la bitácora. La gestión completa de usuarios y la comunicación se irán incorporando progresivamente. Las integraciones de firma digital y el matching avanzado quedan como ampliaciones.

Esta decisión nos permitirá mostrar primero el funcionamiento de nuestra idea principal y comprobar que los tres tipos de participantes pueden intervenir en el proceso con sus permisos correspondientes.

## 10. Criterios de calidad (Definition of Done)

Hemos definido las **épicas** del proyecto y los criterios que usaremos para comprobar que cada una está suficientemente preparada. Distinguimos entre **diseño documentado** y **funcionalidad implementada**: que una épica esté bien planteada no significa que ya funcione.

| Épica | Definition of Done en la fase de diseño | Comprobación cuando se programe |
|---|---|---|
| E0 · Base técnica | Stack, despliegue en Azure y modelo de datos inicial definidos | React, Laravel y MySQL conectados en Azure y `php artisan migrate:fresh --seed` sin errores |
| E1 · Marketplace y Matching | Taxonomía de competencias, filtros de geolocalización y flujo de candidatura definidos | Búsqueda por competencias funcionando, mapa con OpenStreetMap y postulación en un clic |
| E2 · Prácticas y Seguimiento | Ciclo de asignación, estados del convenio y flujo de validación dual diagramados | CRUD de asignaciones, bitácora guardada en MySQL con transacciones y registro de validaciones auditable |
| E3 · Identidad y Roles | Cuatro perfiles definidos, matriz de permisos (RBAC) cerrada y wireframes de acceso aprobados | Autenticación con Laravel Sanctum, control de excepciones y bloqueo de rutas no autorizadas |
| E4 · Comunicación en tiempo real | Matriz de comunicación autorizada, canales 1 a 1 y avisos institucionales definidos | WebSockets con Reverb + Echo, entrega en tiempo real y aislamiento entre entidades |

Además, **todas las épicas** deberán tener la documentación actualizada, una revisión del equipo y pruebas acordes con su alcance antes de considerarse terminadas. En esta entrega evaluamos **la propuesta y su diseño**, no una aplicación ya implementada.

## 11. Conclusiones y próximos pasos

A medida que hemos trabajado en la propuesta, hemos pasado de tener una idea general de la plataforma a definir cómo vamos a organizarla y desarrollarla.

Hemos incorporado el feedback recibido durante las revisiones, establecido los cuatro módulos principales, elegido las tecnologías que vamos a utilizar y realizado una primera estimación de recursos y presupuesto.

También hemos definido el funcionamiento de las principales funcionalidades y preparado los diagramas y wireframes de las pantallas que necesitará la aplicación.

Empezaremos por **el Marketplace y un inicio de sesión básico**, porque es lo que atrae a centros y empresas a la plataforma, y después desarrollaremos la gestión y el seguimiento de prácticas, que es donde se encuentra el principal valor de nuestro proyecto.

Con esta planificación tenemos una base más clara para comenzar la implementación en las siguientes fases, aunque todavía tendremos que ajustar algunos detalles conforme avancemos en el desarrollo.

Ya hemos preparado los diagramas de arquitectura y funcionamiento y hemos incorporado los primeros wireframes. Como siguientes pasos, arrancaremos el Sprint 1 el 8 de enero de 2027 y validaremos los supuestos económicos durante el piloto.
