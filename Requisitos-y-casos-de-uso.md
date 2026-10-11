# Requisitos y casos de uso

## Estado y origen

**Propuesta inicial pendiente de revisión y aprobación por el equipo.**

Proyecto: Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica del SESCAM.

Grupo: 3B1.01 — Ingeniería del Software II, curso 2026/2027.

Fuente: enunciado de la práctica v1.15.3.

Los identificadores y el desglose siguiente son una propuesta de análisis. Los 38 casos de uso no son una cifra impuesta por el enunciado.

Un requisito funcional describe una capacidad del sistema. Un caso de uso describe cómo un actor consigue un objetivo.

Como simplificación inicial, el enunciado recomienda relacionar un requisito funcional con un caso de uso y un caso de uso con una iteración. El equipo debe validar esta división antes de planificarla.

## Actores del sistema

| Actor | Función |
| --- | --- |
| Paciente | Consulta y gestiona sus citas, historial, incidencias y seguimiento. |
| Médico | Prescribe pruebas, registra su realización y trabaja con informes e imágenes. |
| Personal administrativo / Admisión | Gestiona pacientes, citas, agendas y listas de espera. |
| Administrador del sistema | Configura el sistema, permisos, auditoría e integraciones. |

### Sistemas externos

- SSO corporativo.
- Historia Clínica Electrónica (HCE).
- Sistema de gestión de pacientes y admisión.
- RIS/PACS.

### Frontera de los diagramas

Debe indicarse qué sistema representa cada diagrama.

En los diagramas del sistema completo aparecen los usuarios humanos. En los diagramas del servidor, las aplicaciones cliente pueden actuar como actores externos.

## Requisitos funcionales y casos de uso

### Pacientes

| RF | Requisito funcional | Caso de uso propuesto |
| --- | --- | --- |
| RF01 | Consultar las citas programadas del paciente. | CU01 — Consultar citas |
| RF02 | Confirmar una cita programada. | CU02 — Confirmar cita |
| RF03 | Solicitar un cambio de cita. | CU03 — Solicitar cambio de cita |
| RF04 | Solicitar la cancelación de una cita. | CU04 — Solicitar cancelación de cita |
| RF05 | Recibir notificaciones y recordatorios de citas, preparación previa y disponibilidad de informes. | CU05 — Notificar al paciente |
| RF06 | Consultar el historial de pruebas realizadas. | CU06 — Consultar historial de pruebas |
| RF07 | Comunicar incidencias. | CU07 — Comunicar incidencia |
| RF08 | Responder encuestas de satisfacción. | CU08 — Responder encuesta de satisfacción |
| RF09 | Consultar información sobre pruebas de seguimiento y revisiones periódicas. | CU09 — Consultar seguimiento y revisiones |

### Médicos

| RF | Requisito funcional | Caso de uso propuesto |
| --- | --- | --- |
| RF10 | Prescribir pruebas con indicación clínica, justificación y prioridad urgente, preferente u ordinaria. | CU10 — Prescribir prueba diagnóstica |
| RF11 | Prescribir pruebas de seguimiento indicando su periodicidad. | CU11 — Prescribir seguimiento periódico |
| RF12 | Generar automáticamente la necesidad de nuevas citas a partir del seguimiento prescrito. | CU12 — Generar necesidad de cita de seguimiento |
| RF13 | Consultar y gestionar el estado de las solicitudes del médico. | CU13 — Consultar y gestionar solicitudes |
| RF14 | Consultar las agendas de realización disponibles. | CU14 — Consultar disponibilidad de agendas |
| RF15 | Crear informes de pruebas de sus pacientes. | CU15 — Crear informe de prueba |
| RF16 | Consultar informes de sus pacientes. | CU16 — Consultar informes |
| RF17 | Incorporar imágenes asociadas a las pruebas de sus pacientes. | CU17 — Incorporar imágenes de prueba |
| RF18 | Consultar las imágenes de sus pacientes. | CU18 — Consultar imágenes médicas |
| RF19 | Registrar la realización de una prueba. | CU19 — Registrar realización de prueba |
| RF20 | Registrar incidencias relacionadas con la realización de una prueba. | CU20 — Registrar incidencia de realización |
| RF21 | Consultar estadísticas de sus solicitudes: tiempos de espera, uso de recursos y adherencia al seguimiento. | CU21 — Consultar estadísticas de solicitudes |

### Personal administrativo / Admisión

| RF | Requisito funcional | Caso de uso propuesto |
| --- | --- | --- |
| RF22 | Dar de alta pacientes. | CU22 — Dar de alta paciente |
| RF23 | Modificar los datos de pacientes. | CU23 — Modificar paciente |
| RF24 | Dar de baja pacientes. | CU24 — Dar de baja paciente |
| RF25 | Asignar citas a las pruebas solicitadas por los médicos. | CU25 — Asignar cita |
| RF26 | Reprogramar citas. | CU26 — Reprogramar cita |
| RF27 | Cancelar citas. | CU27 — Cancelar cita |
| RF28 | Gestionar las agendas diarias de los médicos. | CU28 — Gestionar agendas diarias |
| RF29 | Gestionar listas de espera teniendo en cuenta las prioridades y los huecos de agenda. | CU29 — Gestionar lista de espera |
| RF30 | Generar informes operativos sobre ocupación de agendas, tiempos de espera y cancelaciones. | CU30 — Generar informes operativos |

### Administradores del sistema

| RF | Requisito funcional | Caso de uso propuesto |
| --- | --- | --- |
| RF31 | Configurar el catálogo de tipos de prueba y sus atributos. | CU31 — Configurar tipos de prueba |
| RF32 | Configurar protocolos. | CU32 — Configurar protocolos |
| RF33 | Configurar horarios. | CU33 — Configurar horarios |
| RF34 | Configurar políticas de citación y prioridades. | CU34 — Configurar políticas de citación |
| RF35 | Gestionar roles y permisos. | CU35 — Gestionar roles y permisos |
| RF36 | Registrar y permitir auditar actividades y accesos a datos clínicos. | CU36 — Auditar actividades y accesos |
| RF37 | Configurar la integración con los sistemas hospitalarios externos. | CU37 — Configurar integraciones hospitalarias |
| RF38 | Generar estadísticas globales y reportes de uso. | CU38 — Generar estadísticas globales |

## Catálogo de tipos de prueba

Cada tipo de prueba deberá recoger:

- Modalidad.
- Equipo y sala requeridos.
- Duración estimada.
- Preparación previa del paciente.
- Uso de contraste y consentimiento informado.
- Requisitos de seguridad.
- Prioridad.
- Posibilidad de seguimiento periódico.

Ejemplos del catálogo:

- Radiografía convencional.
- Ecografía.
- Mamografía y tomosíntesis.
- Tomografía computarizada (TAC).
- Resonancia magnética (RM).

El listado no es exhaustivo. Estos son tipos de prueba, no casos de uso independientes por modalidad.

## Requisitos técnicos y de interoperabilidad

| ID | Requisito del enunciado |
| --- | --- |
| RT01 | Arquitectura cliente-servidor. |
| RT02 | Arquitectura capaz de admitir clientes de escritorio para Windows, Linux y Mac. |
| RT03 | Arquitectura capaz de admitir clientes móviles para Android, iOS e iPadOS. |
| RT04 | Acceso mediante web, incluyendo visores compatibles con DICOM. |
| RT05 | Integración fácil y progresiva con SSO, HCE, pacientes/admisión y RIS/PACS. |
| RT06 | Interoperabilidad mediante DICOM, HL7 y FHIR, según corresponda a cada integración. |

Estos requisitos afectan transversalmente a los casos de uso y no se convierten automáticamente en una iteración independiente cada uno.

El equipo debe concretar y justificar el alcance de los clientes a implementar y cómo se permitirá incorporar los demás.

## Aspectos de calidad pendientes de concretar

Se derivarán y justificarán requisitos verificables de seguridad, rendimiento, disponibilidad y usabilidad, conforme al plan de calidad de la práctica.

No se fijan aquí valores que el enunciado no establece, como tiempos máximos de respuesta.

## Interpretaciones y dudas pendientes de revisión

| Referencia | Punto que debe resolver el equipo |
| --- | --- |
| RF04 / CU04 | La cancelación del paciente se ha interpretado como una solicitud, dado que el administrativo gestiona finalmente las citas. Acordar si se aprueba o se ejecuta automáticamente. |
| RF05 / CU05 | El paciente es destinatario. Concretar los eventos o temporizadores que disparan los avisos, sus canales y su contenido. |
| Acceso del paciente a informes | El texto menciona avisos de disponibilidad de informes, pero no define claramente la consulta de su contenido por el paciente. Aclarar el alcance. |
| RF12 / CU12 | Se genera necesidad de cita de seguimiento; no se presupone asignación automática de una cita. La asignación corresponde al administrativo. |
| RF13 / CU13 | Concretar los estados de las solicitudes y qué operaciones permite realizar al médico. |
| RF17 / CU17 | La creación de imágenes se interpreta como incorporación o registro desde la prueba o RIS/PACS. Validar esta interpretación. |
| Funciones del médico como paciente | Aclarar cuáles le aplican y cuándo actúa como paciente. Reutilizar los casos de uso correspondientes sin duplicarlos. |
| RF24 / CU24 | Definir si la baja desactiva al paciente conservando su historial u otro comportamiento. |
| RF25 y RF28 | Diferenciar la asignación de una cita concreta de la organización de la agenda diaria. |
| RF36 / CU36 | Distinguir el registro automático de auditoría de su consulta por el administrador y concretar el alcance. |
| RF37 / CU37 | Separar la configuración administrativa de integraciones del intercambio de datos, que se describirá en los contratos e interfaces y casos de uso afectados. |
| Plataformas cliente | Acordar las aplicaciones a implementar y justificar la capacidad de extensión a las plataformas mencionadas. |

Los acuerdos se documentarán en el acta correspondiente y en DECISIONS.md cuando proceda.

## Diagramas de casos de uso

Pendientes de elaboración y revisión por el equipo.

Se enlazarán aquí los diagramas y los archivos editables de Visual Paradigm. Se indicará qué sistema o aplicación representa cada diagrama.

## Trazabilidad y planificación

Las tablas anteriores establecen el mapeo inicial entre requisitos funcionales y casos de uso.

Tras su aprobación, se relacionará cada caso de uso con su iteración, módulo o aplicación, versión e issue.

| Caso de uso | Iteración | Módulo / aplicación | Versión prevista | Issue |
| --- | --- | --- | --- | --- |
| Pendiente de asignar tras la revisión | Pendiente | Pendiente | Pendiente | Pendiente |

Antes de asignar iteraciones:

1. Resolver las dudas de alcance.
2. Revisar y aprobar los requisitos y casos de uso.
3. Identificar prioridades y dependencias.
4. Acordar responsables, fechas, esfuerzo y coste.
5. Reflejar los acuerdos en la planificación y los issues.

No se presupone que CU01 corresponda a It1: el orden depende de las prioridades, dependencias y riesgos acordados.

It0 es la preparación inicial y la última iteración aborda el cierre e integración.

El análisis y diseño detallados se realizarán cuando corresponda a la iteración planificada.

## Documentación relacionada

- [[Equipo y roles]]
- [[Actas de reuniones]]
- [[Planificación]]
- [[Decisiones]]
- [Registro de decisiones](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md)