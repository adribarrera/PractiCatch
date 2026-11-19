
# .jar Company — Plataforma integral de gestión de prácticas formativas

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

3. **Modelo de negocio sostenible (SaaS B2B):** Permite monetizar mediante licencias de software para centros formativos y suscripciones de contratación para empresas, asegurando que el acceso y uso sea 100% gratuito para el estudiante.

4. **Escalabilidad horizontal:** Su arquitectura modular permite arrancar dando cobertura a todas las familias de Formación Profesional de España y expandirse progresivamente hacia las prácticas curriculares de grados y másteres universitarios.

### Evolución de la propuesta a partir del feedback recibido

Después de revisar el planteamiento inicial y recibir el feedback del stakeholder, hemos realizado algunos cambios para centrarnos en una idea más clara y que podamos desarrollar de forma realista.

En primer lugar, hemos decidido no desarrollar varias propuestas por separado y centrarnos directamente en nuestra solución elegida: **una plataforma SaaS que permita gestionar todo el proceso de las prácticas de los alumnos**, desde la búsqueda de empresas hasta el seguimiento y la evaluación final.

También hemos definido mejor cuál va a ser el aspecto más innovador de nuestro proyecto: la **Trazabilidad Unificada**, que consiste en conectar a los tres participantes principales del proceso: alumno, centro educativo y empresa.

La idea es que los tres puedan acceder a la información que les corresponda y realizar sus tareas desde una misma plataforma. Por ejemplo, el alumno podrá registrar las actividades que realiza, el tutor de la empresa podrá revisarlas y el tutor del centro podrá comprobar su progreso y evaluarlo.

A partir de esta idea principal, hemos organizado el resto de las funcionalidades, como el cuaderno de bitácora digital, la gestión de documentos, la búsqueda de prácticas por competencias y la comunicación entre usuarios.

Por último, hemos decidido utilizar **React para el frontend y Laravel para el backend**, conectados mediante una API REST. Para las funciones de comunicación en tiempo real utilizaremos Laravel Reverb y Echo. En cuanto a la base de datos, utilizaremos **Azure SQL Database** y tendremos previsto alojar la aplicación en Microsoft Azure. Todavía tenemos pendiente decidir cómo integraremos la firma digital.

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

Para la autenticación utilizaremos Laravel Sanctum, de manera que cada usuario pueda iniciar sesión de forma segura y acceder únicamente a la información que le corresponde.

**Este será el primer módulo que desarrollaremos**, empezando por la creación de usuarios, el inicio de sesión y la asignación de roles, ya que las demás funciones dependen de estos permisos.

Para empezar planteamos un formulario de creación de usuarios, la posibilidad de asignar un rol y un inicio de sesión que lleve a cada persona a su panel correspondiente. También tendremos que comprobar que un alumno no pueda entrar en las opciones de administración o consultar información privada de otros estudiantes.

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

Además, tenemos previsto utilizar Mapbox u OpenStreetMap para mostrar la ubicación de las empresas y facilitar la búsqueda de prácticas cercanas.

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

* **Persistencia / Base de Datos:** **Azure SQL Database** (base de datos relacional gestionada en Microsoft Azure para almacenar usuarios, convenios, bitácoras, publicaciones, comentarios y mensajes).

* **Seguridad y Autenticación:** **Laravel Sanctum** (autenticación y control de acceso según los roles: Alumno, Tutor de Centro, Tutor de Empresa y Administrador).

* **Comunicación en Tiempo Real (Sockets):** **Laravel Reverb + Laravel Echo** (Event broadcasting y canales privados para mensajería directa instantánea y notificaciones en vivo sin recargar la interfaz).

* **Integración con Servicios Externos (API de Terceros):**

  * **Opción prioritaria:** **Mapbox / OpenStreetMap (Nominatim)** para geolocalización de centros y empresas, visualización interactiva de ofertas y cálculo de proximidad.

  * **(Pendiente de valorar)**: Integración de API de firma electrónica certificada (sandbox de Signaturit / DocuSign) para validación legal telemática de anexos.

* **Infraestructura y Despliegue:**

  * Control de versiones bajo estándar Git Flow con commits y documentación en inglés.

  * **Microsoft Azure** como entorno previsto de despliegue y **Azure SQL Database** para la base de datos. Queda por concretar cómo se alojarán el frontend, el backend y el servicio de tiempo real.

### Viabilidad técnica y limitaciones principales

La propuesta es viable como desarrollo progresivo con las tecnologías elegidas, pero debemos tener en cuenta estas limitaciones:

| Riesgo o limitación | Cómo lo abordaremos |
|---|---|
| Tiempo limitado del equipo | Priorizar usuarios y roles antes de añadir los demás módulos |
| Integración de React, Laravel y Azure SQL | Comprobar las conexiones y la autenticación con pruebas sencillas desde el comienzo |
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

Aunque cada integrante tenga responsabilidades principales, todos podremos colaborar en pruebas e integración. Según el compromiso del equipo, contamos con **300 horas disponibles** (3 personas × 10 horas semanales × 10 semanas). La estimación técnica de **320 horas** del MVP supera esa disponibilidad en **20 horas**, por lo que tendremos que ajustar el alcance o redistribuir el esfuerzo antes de comprometernos con todas las tareas.

### Recursos tecnológicos

Las herramientas que hemos seleccionado son las siguientes:

| Herramienta | Uso |
|---|---|
| React | Desarrollo del frontend |
| Laravel | Desarrollo del backend |
| Azure SQL Database | Base de datos |
| Microsoft Azure | Alojamiento previsto de la aplicación |
| Laravel Sanctum | Autenticación |
| Laravel Reverb y Echo | Mensajería y notificaciones |
| GitHub | Control de versiones y trabajo en equipo |
| Figma | Diseño de pantallas y prototipos |
| Trello o GitHub Projects | Organización de las tareas |
| Postman | Pruebas de la API |
| Mapbox / OpenStreetMap | Geolocalización |

La mayoría son herramientas gratuitas o de código abierto, aunque algunos servicios de Azure podrían tener costes según la configuración que elijamos.

En cuanto a los recursos materiales, necesitaremos principalmente nuestros ordenadores, conexión a Internet y un servidor donde podamos probar la aplicación.

### Métodos de trabajo

Para llevar el proyecto de forma organizada, utilizaremos los siguientes métodos:

| Método | Breve explicación |
|---|---|
| Scrum | Organizaremos el trabajo en sprints, fijando objetivos y revisando los resultados de cada uno. |
| Kanban | Utilizaremos un tablero para ver las tareas pendientes, en progreso, en revisión y terminadas. |
| Prototipado | Diseñaremos las pantallas principales en Figma antes de programarlas. |
| Desarrollo incremental | Primero crearemos las funciones básicas y después añadiremos las demás. |
| Pruebas funcionales | Comprobaremos que las funciones hacen lo que esperamos y corregiremos los errores detectados. |

Estos métodos nos ayudarán a repartir el trabajo y llevar un seguimiento de lo que vamos haciendo.

Además, cada tarea del tablero tendrá una persona responsable, una breve descripción y un estado actualizado. Cuando terminemos una parte del proyecto, la revisaremos antes de darla por completada. De esta forma podremos detectar antes los bloqueos y repartir mejor el trabajo entre los integrantes.

## 7. Presupuesto y Viabilidad Económica

Aunque se trata de un proyecto académico de **tres integrantes**, hemos preparado una simulación para estimar el valor profesional del MVP y su posible rentabilidad. La dedicación pactada es de **300 horas en diez semanas**, mientras que la estimación completa del MVP es de **320 horas**: existe un desfase de 20 horas que deberemos resolver ajustando tareas o plazos.

El modelo financiero dinámico completo se encuentra en el archivo Excel [Presupuesto_Rentabilidad_jar_Company.xlsx](./Presupuesto_Rentabilidad_jar_Company.xlsx), que permite modificar horas, tarifas, cuotas B2B, costes operativos y contingencia para comparar hipótesis. Los importes son estimaciones académicas, no ofertas cerradas de proveedores.

---

### 7.1. Costes de Desarrollo del Producto (MVP)

Para estimar el valor del MVP usamos **320 horas** distribuidas en cinco actividades. Si los propios integrantes realizan el trabajo sin cobrar durante esta fase, el **desembolso inicial en salarios se supone de 0 €**, aunque el tiempo dedicado sigue teniendo un coste de oportunidad. Las tarifas son **supuestos del modelo**, no presupuestos solicitados a proveedores:

| Actividad / Fase | Horas estimadas | Tarifa (€/h) | Valoración mercado (€) | Desembolso real caja (€) |
| :--- | ---: | ---: | ---: | ---: |
| Análisis y diseño (arquitectura, BD, prototipos) | 40 h | 20,00 € | 800,00 € | 0,00 € |
| Desarrollo frontend (React, vistas, interacción) | 85 h | 22,00 € | 1.870,00 € | 0,00 € |
| Desarrollo backend (Laravel, API REST, roles, sockets) | 100 h | 24,00 € | 2.400,00 € | 0,00 € |
| Pruebas y seguridad (QA, permisos, protección de datos) | 55 h | 20,00 € | 1.100,00 € | 0,00 € |
| Documentación y despliegue (memoria, repositorio, entorno) | 40 h | 20,00 € | 800,00 € | 0,00 € |
| **Total Desarrollo Inicial (MVP)** | **320 h** | **21,78 €** | **6.970,00 €** | **0,00 €** |

---

### 7.2. Costes de Infraestructura Inicial (Trimestre 1)

Para el despliegue y puesta en marcha inicial de la plataforma durante los primeros 3 meses se han contemplado los siguientes recursos técnicos:

| Recurso de Infraestructura | Periodo / Unidades | Coste unitario | Coste inicial (€) |
| :--- | :---: | ---: | ---: |
| Servidor cloud (arranque inicial) | 3 meses | 30,00 €/mes | 90,00 € |
| Almacenamiento y copias de seguridad | 3 meses | 10,00 €/mes | 30,00 € |
| Dominio web (.jarcompany / plataforma) | 1 año | 15,00 €/año | 15,00 € |
| Servicio de correo transaccional / notificaciones | 3 meses | 10,00 €/mes | 30,00 € |
| **Total Infraestructura Inicial (T1)** | — | — | **165,00 €** |

**Importante:** este importe es una hipótesis de arranque y no incluye una cotización independiente de Azure SQL Database. Habrá que comprobar el coste real de base de datos, copias y despliegue antes de contratar servicios.

---

### 7.3. Consolidado de Inversión Inicial (Valoración Teórica vs. Caja Real)

Aplicando un **15 % de margen de contingencia** para posibles imprevistos, la comparativa entre el coste teórico si se subcontratara todo el proyecto y la necesidad real de caja al desarrollarlo el equipo fundador queda así:

| Concepto Consolidado Inicial | Valoración teórica (€) | Desembolso real caja (€) |
| :--- | ---: | ---: |
| Subtotal Desarrollo Inicial (MVP) | 6.970,00 € | 0,00 € |
| Subtotal Infraestructura Inicial (T1) | 165,00 € | 165,00 € |
| **Subtotal antes de contingencia** | **7.135,00 €** | **165,00 €** |
| Imprevistos / Contingencia (15 %) | 1.070,25 € | 24,75 € |
| **Total Inversión Inicial Estimada** | **8.205,25 €** | **189,75 €** |

---

### 7.4. Proyección operativa: desarrollo realizado por los socios (año 1)

En el **escenario de bajo desembolso**, suponemos que el equipo realiza el desarrollo inicial sin cobrar y que .jar Company se financia mediante suscripciones: **120 €/mes por centro**, **60 €/mes por empresa** y acceso gratuito para estudiantes. Se supone que cada cliente de la tabla paga durante los tres meses del trimestre. Los clientes y los gastos son hipótesis, no contratos ni precios confirmados.

| Trimestre | Centros activos | Empresas activas | Ingresos | Desembolsos con contingencia | Flujo neto | Acumulado |
|---|---:|---:|---:|---:|---:|---:|
| T1 (meses 1–3) | 2 | 5 | 1.620,00 € | 2.432,25 € | -812,25 € | -812,25 € |
| T2 (meses 4–6) | 6 | 15 | 4.860,00 € | 3.087,75 € | +1.772,25 € | +960,00 € |
| T3 (meses 7–9) | 14 | 35 | 11.340,00 € | 3.087,75 € | +8.252,25 € | +9.212,25 € |
| T4 (meses 10–12) | 25 | 60 | 19.800,00 € | 3.087,75 € | +16.712,25 € | +25.924,50 € |
| **Total año 1** | **25** | **60** | **37.620,00 €** | **11.695,50 €** | **+25.924,50 €** | **+25.924,50 €** |

En este supuesto se conseguiría un flujo trimestral positivo y se recuperaría el déficit acumulado **en T2**, pero solo porque **no se paga el trabajo de desarrollo**. No equivale a recuperar la valoración teórica de 6.970 € ni garantiza que se alcancen las cifras de clientes previstas.

### 7.5. Escenario alternativo con inversión empresarial elevada

La captura `presupuesto.png` corresponde a **otro escenario**, que incluye una inversión inicial mucho mayor. No debe confundirse con el anterior:

| Indicador del escenario alternativo | Resultado |
|---|---:|
| Costes totales del año 1 | 269.686,50 € |
| Ingresos totales del año 1 | 37.620,00 € |
| Resultado acumulado del año 1 | **-232.066,50 €** |
| Primer trimestre con flujo positivo | T2 |
| Punto de equilibrio acumulado | **No alcanzado en el año 1** |

![Simulación de presupuesto y camino a la rentabilidad: escenario empresarial con inversión elevada](../Exploracion/img/presupuesto.png)

En este segundo escenario, casi todo el gasto se concentra en el primer trimestre. Aunque los trimestres siguientes tienen flujo positivo, **no se recupera la inversión durante el primer año**. Para utilizar este escenario como presupuesto definitivo habría que justificar en el Excel el desglose de los **258.928,25 €** previstos en T1, porque la captura no lo muestra.

**Conclusión económica:** el Excel permite estudiar distintas hipótesis, pero todavía no podemos afirmar que la rentabilidad esté garantizada. La captación de clientes, el coste real de Azure y la contratación de servicios como la firma electrónica deberán validarse antes de lanzar el producto.

## 8. Diseño y funcionamiento de la plataforma

Para explicar mejor cómo funcionará nuestra propuesta, hemos preparado dos diagramas y cinco wireframes. Los diagramas muestran la arquitectura y el recorrido de las prácticas, mientras que los wireframes enseñan cómo podrían ser las pantallas principales. Son diseños iniciales que iremos mejorando durante el desarrollo.

### Diagrama de arquitectura general

Este diagrama muestra cómo se conectarán las tecnologías elegidas. Los usuarios utilizarán una interfaz hecha con React, que se comunicará con Laravel mediante una API REST. Azure SQL Database almacenará la información y Laravel Reverb y Echo permitirán enviar mensajes y notificaciones en tiempo real.

```mermaid
flowchart LR
    U["Usuarios: Alumno, Tutores y Administrador"]
    FE["Frontend: React + Laravel Echo"]
    API["Backend: Laravel + Sanctum + API REST"]
    DB[("Azure SQL Database")]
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

![Wireframe de inicio de sesión de .jar Company](../Exploracion/img/inicio_sesion.png)

Esta será la pantalla de acceso común. Los usuarios introducirán su correo y contraseña y, una vez identificados, accederán al panel correspondiente a su rol. También se muestra cómo se avisará si las credenciales son incorrectas.

#### Creación y gestión de usuarios

![Wireframe del panel de administración y gestión de usuarios](../Exploracion/img/gestion_usuarios.png)

Desde este panel, el administrador podrá consultar, buscar y crear usuarios, asignarles un rol y asociarlos a un centro o empresa. Es una de las pantallas prioritarias porque hemos decidido comenzar el desarrollo por la gestión de usuarios y permisos.

#### Panel del alumno: ofertas y empresas cercanas

![Wireframe del panel del alumno y búsqueda de ofertas](../Exploracion/img/alumno.png)

El alumno podrá ver su perfil, sus competencias y las ofertas disponibles. También tendrá filtros de búsqueda y un mapa de empresas cercanas para encontrar prácticas que encajen con su formación.

#### Bitácora digital y trazabilidad unificada

![Wireframe de la bitácora y trazabilidad del alumno](../Exploracion/img/bitacora.png)

El alumno podrá registrar las actividades realizadas, consultar sus horas y comprobar si los tutores las han validado o han pedido correcciones. A la derecha se muestra el historial de intervenciones de los distintos participantes, que es una parte central de nuestra propuesta.

#### Panel del tutor de empresa

![Wireframe del panel del tutor de empresa](../Exploracion/img/tutor.png)

El tutor podrá consultar los alumnos asignados, revisar sus bitácoras, gestionar validaciones y acceder a convenios y evaluaciones. También dispondrá de un espacio para comunicarse con los participantes de las prácticas.

Estos prototipos nos sirven como base para seguir trabajando en Figma y para mostrar de forma visual nuestra propuesta durante la presentación final.

## 9. Organización del desarrollo y prioridades

Para no intentar desarrollar todas las funcionalidades a la vez, vamos a trabajar de forma progresiva.

Nuestra prioridad será conseguir una primera versión funcional que permita demostrar la idea principal del proyecto: el seguimiento completo de unas prácticas entre alumno, centro y empresa.

**Hemos decidido que lo primero será crear los usuarios y sus roles**, para que después podamos desarrollar el resto de funciones teniendo ya controlado el acceso a cada parte de la plataforma.

Hemos planteado el siguiente orden de trabajo:

| Fase | Trabajo principal |
|---|---|
| 1 | Creación de usuarios, autenticación y gestión de roles |
| 2 | Gestión de empresas, centros, alumnos y asignaciones |
| 3 | Desarrollo del cuaderno de bitácora y validaciones |
| 4 | Marketplace, ofertas y comunicación |
| 5 | Integración, pruebas y correcciones |

Las funciones más avanzadas, como el matching inteligente, la firma digital integrada o algunas características sociales, se podrán ampliar cuando tengamos funcionando la base del sistema.

Para controlar el avance utilizaremos un tablero ágil con tareas pendientes, en progreso, en revisión y completadas. En la entrega final añadiremos el enlace y una captura del tablero, con tareas, responsables y revisiones de las iteraciones realmente realizadas; no los incluimos todavía porque no están verificados.

### Alcance de la primera versión

Aunque la plataforma esté pensada para gestionar todo el ciclo de las prácticas, no intentaremos implementar todos los módulos al mismo tiempo. En la primera versión daremos prioridad a la autenticación, los roles, la asignación de prácticas y el seguimiento mediante la bitácora. El marketplace y la comunicación se irán incorporando progresivamente. Las integraciones de firma digital y el matching avanzado quedan como ampliaciones.

Esta decisión nos permitirá mostrar primero el funcionamiento de nuestra idea principal y comprobar que los tres tipos de participantes pueden intervenir en el proceso con sus permisos correspondientes.

## 10. Criterios de calidad (Definition of Done)

Hemos definido las **épicas** del proyecto y los criterios que usaremos para comprobar que cada una está suficientemente preparada. Distinguimos entre **diseño documentado** y **funcionalidad implementada**: que una épica esté bien planteada no significa que ya funcione.

| Épica | Definition of Done en la fase de diseño | Comprobación cuando se programe |
|---|---|---|
| Identidad y roles | Cuatro perfiles, permisos, flujo de acceso y wireframes revisados | Inicio de sesión válido, errores controlados y acceso denegado a usuarios sin permisos |
| Gestión de prácticas | Recorrido de asignación, documentos, responsables y estados descritos | Una práctica se puede asignar y consultar según el rol |
| Bitácora y trazabilidad | Registro de actividad, estados y validaciones explicados en el diagrama | Se guarda la actividad, se revisa y queda constancia de quién la validó |
| Marketplace | Datos de ofertas, filtros y candidatura definidos | Se pueden publicar, filtrar y solicitar ofertas |
| Comunicación | Participantes autorizados y tipos de mensajes definidos | Los mensajes llegan al destinatario correcto sin exponer conversaciones ajenas |

Además, **todas las épicas** deberán tener la documentación actualizada, una revisión del equipo y pruebas acordes con su alcance antes de considerarse terminadas. En esta entrega evaluamos **la propuesta y su diseño**, no una aplicación ya implementada.

## 11. Conclusiones y próximos pasos

A medida que hemos trabajado en la propuesta, hemos pasado de tener una idea general de la plataforma a definir cómo vamos a organizarla y desarrollarla.

Hemos incorporado el feedback recibido durante las revisiones, establecido los cuatro módulos principales, elegido las tecnologías que vamos a utilizar y realizado una primera estimación de recursos y presupuesto.

También hemos definido el funcionamiento de las principales funcionalidades y preparado los diagramas y wireframes de las pantallas que necesitará la aplicación.

Consideramos que lo más importante es comenzar por **la creación de usuarios, la autenticación y los roles**, para después desarrollar la parte de gestión y seguimiento de prácticas, ya que es donde se encuentra el principal valor de nuestro proyecto.

Con esta planificación tenemos una base más clara para comenzar la implementación en las siguientes fases, aunque todavía tendremos que ajustar algunos detalles conforme avancemos en el desarrollo.

Ya hemos preparado los diagramas de arquitectura y funcionamiento y hemos incorporado los primeros wireframes. Como siguientes pasos, revisaremos el tablero ágil, validaremos los supuestos económicos y utilizaremos este material para la presentación final.
