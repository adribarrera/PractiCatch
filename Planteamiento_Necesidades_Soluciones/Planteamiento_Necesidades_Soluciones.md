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

# Incorporación del Feedback (Sprint Review 1)

A partir de la sesión de revisión con el stakeholder, se reestructuró la propuesta:

* **Eliminación de alternativas prescindibles:** Se suprimió la comparativa disyuntiva para defender de forma exclusiva la plataforma integral SaaS de ciclo completo.

* **Eje innovador unificado:** Se consolidó la **Trazabilidad Unificada (triangulación Alumno – Centro – Empresa)** como propuesta diferencial única, supeditando a ella el cuaderno de bitácora, la automatización documental, el filtrado por competencias y el canal social activo.

* **Definición del stack técnico:** Se fijó la arquitectura desacoplada React + Laravel REST API, incorporando **Laravel Reverb + Echo** para comunicación en tiempo real (muro y mensajería directa) y dejando como valoraciones técnicas la pasarela de firma digital y los proveedores cloud finales.


# Arquitectura Modular del Sistema

La solución se divide en cuatro módulos funcionales desacoplados que interactúan a través de la API REST y WebSockets:

* **Módulo de Identidad y Roles (Core Auth):**
  * Control de acceso basado en roles: Estudiante, Tutor de Centro, Tutor de Empresa y Administrador.
  * Gestión de perfiles, permisos y autenticación mediante Laravel Sanctum.
* **Módulo de Prácticas y Seguimiento (Triangulación):**
  * Asignación y formalización de convenios / anexos.
  * Cuaderno de bitácora digital periódico (registro del alumno, visto bueno del tutor laboral y validación docente).
  * Evaluación final y rúbricas de competencias por familia profesional.
* **Módulo Marketplace y Matching:**
  * Publicación de vacantes y filtrado de candidatos por competencias técnicas (*skill-based*).
  * Integración con Mapbox / OpenStreetMap para geolocalización de centros y empresas con cálculo de proximidad.
* **Módulo de Comunicación en Tiempo Real:**
  * Feed corporativo/educativo para anuncios y convocatorias.
  * Mensajería instantánea 1 a 1 entre agentes mediante Laravel Reverb y Laravel Echo.