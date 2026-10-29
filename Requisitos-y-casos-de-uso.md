# Requisitos y casos de uso

## Estado y origen

**Propuesta inicial pendiente de revisión y aprobación por el equipo.**

Proyecto: Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica del SESCAM.

Grupo: 3B1.01 — Ingeniería del Software II, curso 2026/2027.

Fuente: enunciado de la práctica v1.15.3.

Los identificadores y el desglose siguiente son una propuesta de análisis. Los 26 casos de uso no son una cifra impuesta por el enunciado.

Un requisito funcional describe una capacidad del sistema. Un caso de uso describe cómo un actor consigue un objetivo.

Como simplificación inicial, el enunciado recomienda relacionar un requisito funcional con un caso de uso y un caso de uso con una iteración. El equipo debe validar esta división antes de planificarla.

Cada caso de uso mantiene el mismo número que su requisito funcional correspondiente: RF01 → CU01, RF02 → CU02, etc.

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

| **RF** | **Actor** | **Requisito funcional** | **Caso de uso propuesto** |
|---|---|---|---|
| RF01 | Paciente, Médico, Personal administrativo / Admisión, Administrador del sistema | Iniciar sesión en el sistema. | CU01 — Iniciar sesión |
| RF02 | Paciente | Gestionar las citas del paciente. | CU02 — Consultar, confirmar, solicitar cambio o solicitar cancelación de citas |
| RF03 | Paciente | Recibir notificaciones y recordatorios de citas, preparación previa y disponibilidad de informes. | CU03 — Notificar al paciente |
| RF04 | Paciente | Consultar el historial de pruebas realizadas. | CU04 — Consultar historial de pruebas |
| RF05 | Paciente | Comunicar incidencias. | CU05 — Comunicar incidencia |
| RF06 | Paciente | Responder encuestas de satisfacción. | CU06 — Responder encuesta de satisfacción |
| RF07 | Paciente | Consultar información sobre pruebas de seguimiento y revisiones periódicas. | CU07 — Consultar seguimiento y revisiones |
| RF08 | Médico | Prescribir pruebas médicas. | CU08 — Prescribir prueba diagnóstica o prescribir seguimiento periódico |
| RF09 | Médico | Generar automáticamente la necesidad de nuevas citas a partir del seguimiento prescrito. | CU09 — Generar necesidad de cita de seguimiento |
| RF10 | Médico | Consultar y gestionar el estado de las solicitudes del médico. | CU10 — Consultar y gestionar solicitudes |
| RF11 | Médico | Consultar las agendas de realización disponibles. | CU11 — Consultar disponibilidad de agendas |
| RF12 | Médico | Gestionar informes de pruebas de pacientes. | CU12 — Crear informe de prueba, consultar informe o incorporar imagen de informe |
| RF13 | Médico | Registrar la realización de una prueba e incidencias. | CU13 — Registrar realización de prueba o incidencia de realización |
| RF14 | Médico | Consultar estadísticas de sus solicitudes: tiempos de espera, uso de recursos y adherencia al seguimiento. | CU14 — Consultar estadísticas de solicitudes |
| RF15 | Personal administrativo / Admisión | Gestionar pacientes en el sistema. | CU15 — Dar de alta paciente, modificar datos del paciente o dar de baja al paciente |
| RF16 | Personal administrativo / Admisión | Gestionar citas. | CU16 — Asignar, reprogramar o cancelar citas |
| RF17 | Personal administrativo / Admisión | Gestionar las agendas diarias de los médicos. | CU17 — Gestionar agendas diarias |
| RF18 | Personal administrativo / Admisión | Gestionar listas de espera teniendo en cuenta las prioridades y los huecos de agenda. | CU18 — Gestionar lista de espera |
| RF19 | Personal administrativo / Admisión | Generar informes operativos sobre ocupación de agendas, tiempos de espera y cancelaciones. | CU19 — Generar informes operativos |
| RF20 | Administrador del sistema | Configurar el catálogo de tipos de prueba y sus atributos. | CU20 — Configurar tipos de prueba |
| RF21 | Administrador del sistema | Configurar protocolos. | CU21 — Configurar protocolos |
| RF22 | Administrador del sistema | Configurar horarios. | CU22 — Configurar horarios |
| RF23 | Administrador del sistema | Configurar políticas de citación y prioridades. | CU23 — Configurar políticas de citación |
| RF24 | Administrador del sistema | Gestionar roles y permisos. | CU24 — Gestionar roles y permisos |
| RF25 | Administrador del sistema | Registrar y permitir auditar actividades y accesos a datos clínicos. | CU25 — Auditar actividades y accesos |
| RF26 | Administrador del sistema | Configurar la integración con los sistemas hospitalarios externos. | CU26 — Configurar integraciones hospitalarias |
| RF27 | Administrador del sistema | Generar estadísticas globales y reportes de uso. | CU27 — Generar estadísticas globales |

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
| Inicio de sesión | Definir el requisito y el caso de uso de acceso al sistema, los actores implicados y su relación con el SSO corporativo. |
| RF01 / CU01 | La cancelación del paciente se ha interpretado como una solicitud, dado que el administrativo gestiona finalmente las citas. Acordar si se aprueba o se ejecuta automáticamente. |
| RF02 / CU02 | El paciente es destinatario. Concretar los eventos o temporizadores que disparan los avisos, sus canales y su contenido. |
| Acceso del paciente a informes | El texto menciona avisos de disponibilidad de informes, pero no define claramente la consulta de su contenido por el paciente. Aclarar el alcance. |
| RF08 / CU08 | Se genera necesidad de cita de seguimiento; no se presupone asignación automática de una cita. La asignación corresponde al administrativo. |
| RF09 / CU09 | Concretar los estados de las solicitudes y qué operaciones permite realizar al médico. |
| RF11 / CU11 | La creación de imágenes se interpreta como incorporación o registro desde la prueba o RIS/PACS. Validar esta interpretación. |
| Funciones del médico como paciente | Aclarar cuáles le aplican y cuándo actúa como paciente. Reutilizar los casos de uso correspondientes sin duplicarlos. |
| RF14 / CU14 | Definir si la baja desactiva al paciente conservando su historial u otro comportamiento. |
| RF15 / CU15 y RF16 / CU16 | Diferenciar la asignación de una cita concreta de la organización de la agenda diaria. |
| RF24 / CU24 | Distinguir el registro automático de auditoría de su consulta por el administrador y concretar el alcance. |
| RF25 / CU25 | Separar la configuración administrativa de integraciones del intercambio de datos, que se describirá en los contratos e interfaces y casos de uso afectados. |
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