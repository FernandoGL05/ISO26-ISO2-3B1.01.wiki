<div align="center">
<pre>
    ◢■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■◣
  ◢╔════════════════════════════════════════════════════════════╗◣
  █║                                                             ║█
  █║             📋  REQUISITOS Y CASOS DE USO  📋              ║█
  █║             ══════════════════════════════                  ║█
  █║                                                             ║█
  █║       SISTEMA DE GESTIÓN DE RADIODIAGNÓSTICO · SESCAM       ║█
  █║                                                             ║█
  █║       Ingeniería del Software II  ·  Curso 2026/2027        ║█
  █║       Grupo 3B1.01                                          ║█
  █║                                                             ║█
  ◥╚════════════════════════════════════════════════════════════╝◤
    ◥■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■◤
</pre>
</div>

## 📌 Estado y origen
* **Proyecto:** Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica del SESCAM.
* **Grupo:** 3B1.01 — Ingeniería del Software II, curso 2026/2027.
* **Fuente:** Enunciado de la práctica `v1.15.3`.

> [!WARNING]
> **Estado:** 🟡 Propuesta inicial pendiente de revisión y aprobación por el equipo. Los identificadores y el desglose siguiente son una propuesta de análisis (los casos de uso listados no son una cifra impuesta por el enunciado).

Un **requisito funcional** describe una capacidad del sistema, mientras que un **caso de uso** describe cómo un actor consigue un objetivo. Como simplificación inicial, el enunciado recomienda relacionar un requisito funcional con un caso de uso y un caso de uso con una iteración. El equipo debe validar esta división antes de planificarla.

> [!NOTE]
> Cada caso de uso mantiene el mismo número que su requisito funcional correspondiente: `RF01` → `CU01`, `RF02` → `CU02`, etc.

---

## 👥 Actores y entorno del sistema

### Actores principales
| Actor | Función |
| :--- | :--- |
| 🧑🦱 **Paciente** | Consulta y gestiona sus citas, historial, incidencias y seguimiento. |
| 🩺 **Médico** | Prescribe pruebas, registra su realización y trabaja con informes e imágenes. |
| 🗂️ **Personal administrativo / Admisión** | Gestiona pacientes, citas, agendas y listas de espera. |
| ⚙️ **Administrador del sistema** | Configura el sistema, permisos, auditoría e integraciones. |

### Sistemas externos
* 🔐 **SSO corporativo**
* 🏥 **Historia Clínica Electrónica (HCE)**
* 📇 **Sistema de gestión de pacientes y admisión**
* 🖥️ **RIS/PACS**

> [!IMPORTANT]
> **Frontera de los diagramas:** Debe indicarse qué sistema representa cada diagrama. En los diagramas del sistema completo aparecen los usuarios humanos; en los diagramas del servidor, las aplicaciones cliente pueden actuar como actores externos.

---

## 📋 Requisitos funcionales y casos de uso

| **RF** | **Actor** | **Requisito funcional** | **Caso de uso propuesto** | **Enlace al caso de uso** |
| --- | --- | --- | --- | --- |
| **`RF01`** | Todos los actores | Iniciar sesión en el sistema. | **`CU01`** — Iniciar sesión | [Ver CU01](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU01-iniciar-sesion.md) |
| **`RF02`** | 🧑🦱 Paciente | Gestionar las citas del paciente. | **`CU02`** — Consultar, confirmar, solicitar cambio o solicitar cancelación de citas | [Ver CU02](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU02-gestion-citas-paciente.md) |
| **`RF03`** | 🧑🦱 Paciente | Recibir notificaciones y recordatorios de citas, preparación previa y disponibilidad de informes. | **`CU03`** — Notificar al paciente | [Ver CU03](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU03-notificaciones.md) |
| **`RF04`** | 🧑🦱 Paciente | Consultar el historial de pruebas realizadas. | **`CU04`** — Consultar historial de pruebas | [Ver CU04](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU04-historial-pruebas.md) |
| **`RF05`** | 🧑🦱 Paciente | Comunicar incidencias. | **`CU05`** — Comunicar incidencia | [Ver CU05](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU05-incidencias.md) |
| **`RF06`** | 🧑🦱 Paciente | Responder encuestas de satisfacción. | **`CU06`** — Responder encuesta de satisfacción | [Ver CU06](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU06-encuestas-satisfaccion.md) |
| **`RF07`** | 🧑🦱 Paciente | Consultar información sobre pruebas de seguimiento y revisiones periódicas. | **`CU07`** — Consultar seguimiento y revisiones | [Ver CU07](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU07-consultar-seguimientos.md) |
| **`RF08`** | 🩺 Médico | Prescribir pruebas médicas. | **`CU08`** — Prescribir prueba diagnóstica o prescribir seguimiento periódico | [Ver CU08](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU08-prescripciones-diagnosticas.md) |
| **`RF09`** | 🩺 Médico | Generar automáticamente la necesidad de nuevas citas a partir del seguimiento prescrito. | **`CU09`** — Generar necesidad de cita de seguimiento | [Ver CU09](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU09-seguimientos-periodicos.md) |
| **`RF10`** | 🩺 Médico | Consultar y gestionar el estado de las solicitudes del médico. | **`CU10`** — Consultar y gestionar solicitudes | [Ver CU10](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU10-gestionar-solicitudes.md) |
| **`RF11`** | 🩺 Médico | Consultar las agendas de realización disponibles. | **`CU11`** — Consultar disponibilidad de agendas | [Ver CU11](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU11-disponibilidad-agendas.md) |
| **`RF12`** | 🩺 Médico | Gestionar informes de pruebas de pacientes. | **`CU12`** — Crear informe de prueba, consultar informe o incorporar imagen de informe | [Ver CU12](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU12-informes-prueba.md) |
| **`RF13`** | 🩺 Médico | Registrar la realización de una prueba e incidencias. | **`CU13`** — Registrar realización de prueba o incidencia de realización | [Ver CU13](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU13-realizacion-prueba.md) |
| **`RF14`** | 🩺 Médico | Consultar estadísticas de sus solicitudes: tiempos de espera, uso de recursos y adherencia al seguimiento. | **`CU14`** — Consultar estadísticas de solicitudes | [Ver CU14](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU14-estadisticas-solicitudes.md) |
| **`RF15`** | 🗂️ Admisión | Gestionar pacientes en el sistema. | **`CU15`** — Dar de alta paciente, modificar datos del paciente o dar de baja al paciente | [Ver CU15](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU15-gestion-pacientes.md) |
| **`RF16`** | 🗂️ Admisión | Gestionar citas. | **`CU16`** — Asignar, reprogramar o cancelar citas | [Ver CU16](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU16-gestion-citas.md) |
| **`RF17`** | 🗂️ Admisión | Gestionar las agendas diarias de los médicos. | **`CU17`** — Gestionar agendas diarias | [Ver CU17](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU17-agendas-diarias.md) |
| **`RF18`** | 🗂️ Admisión | Gestionar listas de espera teniendo en cuenta las prioridades y los huecos de agenda. | **`CU18`** — Gestionar lista de espera | [Ver CU18](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU18-lista-espera.md) |
| **`RF19`** | 🗂️ Admisión | Generar informes operativos sobre ocupación de agendas, tiempos de espera y cancelaciones. | **`CU19`** — Generar informes operativos | [Ver CU19](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU19-informes-operativos.md) |
| **`RF20`** | ⚙️ Administrador | Configurar el catálogo de tipos de prueba y sus atributos. | **`CU20`** — Configurar tipos de prueba | [Ver CU20](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU20-tipos-prueba.md) |
| **`RF21`** | ⚙️ Administrador | Configurar protocolos. | **`CU21`** — Configurar protocolos | [Ver CU21](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU21-protocolos.md) |
| **`RF22`** | ⚙️ Administrador | Configurar horarios. | **`CU22`** — Configurar horarios | [Ver CU22](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU22-horarios.md) |
| **`RF23`** | ⚙️ Administrador | Configurar políticas de citación y prioridades. | **`CU23`** — Configurar políticas de citación | [Ver CU23](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU23-politicas-citacion.md) |
| **`RF24`** | ⚙️ Administrador | Gestionar roles y permisos. | **`CU24`** — Gestionar roles y permisos | [Ver CU24](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU24-gestion-roles-permisos.md) |
| **`RF25`** | ⚙️ Administrador | Registrar y permitir auditar actividades y accesos a datos clínicos. | **`CU25`** — Auditar actividades y accesos | [Ver CU25](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU25-auditoria-accesos.md) |
| **`RF26`** | ⚙️ Administrador | Configurar la integración con los sistemas hospitalarios externos. | **`CU26`** — Configurar integraciones hospitalarias | [Ver CU26](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU26-integraciones-hospitalarias.md) |
| **`RF27`** | ⚙️ Administrador | Generar estadísticas globales y reportes de uso. | **`CU27`** — Generar estadísticas globales | [Ver CU27](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU27-estadisticas-globales.md) |
---
## Diagrama de casos de uso del SISTEMA
<img width="872" height="621" alt="CDU-ISO-II" src="https://github.com/user-attachments/assets/71f80c32-c10a-42d3-b60d-605c88b8b90c" />

---

## 🔬 Catálogo de tipos de prueba

| Atributos requeridos por tipo de prueba | Ejemplos del catálogo (no exhaustivo) |
| :--- | :--- |
| • Modalidad<br>• Equipo y sala requeridos<br>• Duración estimada<br>• Preparación previa del paciente<br>• Uso de contraste y consentimiento informado<br>• Requisitos de seguridad<br>• Prioridad<br>• Posibilidad de seguimiento periódico | • Radiografía convencional<br>• Ecografía<br>• Mamografía y tomosíntesis<br>• Tomografía computarizada (TAC)<br>• Resonancia magnética (RM) |

> [!TIP]
> Estos elementos representan datos configurables en el catálogo de tipos de prueba, **no** casos de uso independientes por modalidad.

---

## 🛠️ Requisitos técnicos, interoperabilidad y calidad

| ID | Requisito del enunciado |
| :--- | :--- |
| **`RT01`** | Arquitectura cliente-servidor. |
| **`RT02`** | Arquitectura capaz de admitir clientes de escritorio para Windows, Linux y Mac. |
| **`RT03`** | Arquitectura capaz de admitir clientes móviles para Android, iOS e iPadOS. |
| **`RT04`** | Acceso mediante web, incluyendo visores compatibles con DICOM. |
| **`RT05`** | Integración fácil y progresiva con SSO, HCE, pacientes/admisión y RIS/PACS. |
| **`RT06`** | Interoperabilidad mediante DICOM, HL7 y FHIR, según corresponda a cada integración. |

> [!NOTE]
> Estos requisitos afectan transversalmente a los casos de uso y no se convierten automáticamente en una iteración independiente cada uno. El equipo debe concretar y justificar el alcance de los clientes a implementar y cómo se permitirá incorporar los demás.

### Aspectos de calidad pendientes de concretar
Se derivarán y justificarán requisitos verificables de **seguridad, rendimiento, disponibilidad y usabilidad**, conforme al plan de calidad de la práctica. No se fijan aquí valores que el enunciado no establece, como tiempos máximos de respuesta.

---

## ❓ Interpretaciones y dudas pendientes de revisión

| Referencia | Punto que debe resolver el equipo |
| :--- | :--- |
| 🔑 **Inicio de sesión** (`RF01` / `CU01`) | Definir el requisito y el caso de uso de acceso al sistema, los actores implicados y su relación con el SSO corporativo. |
| 📅 **Cancelación de citas** (`RF02` / `CU02`) | La cancelación del paciente se ha interpretado como una solicitud, dado que el administrativo gestiona finalmente las citas. Acordar si se aprueba o se ejecuta automáticamente. |
| 🔔 **Avisos y notificaciones** (`RF03` / `CU03`) | El paciente es destinatario. Concretar los eventos o temporizadores que disparan los avisos, sus canales y su contenido. |
| 📄 **Acceso del paciente a informes** | El texto menciona avisos de disponibilidad de informes, pero no define claramente la consulta de su contenido por el paciente. Aclarar el alcance. |
| 🔄 **Seguimiento prescrito** (`RF09` / `CU09`) | Se genera necesidad de cita de seguimiento; no se presupone asignación automática de una cita. La asignación corresponde al administrativo. |
| 📌 **Estados de solicitudes** (`RF10` / `CU10`) | Concretar los estados de las solicitudes y qué operaciones permite realizar al médico. |
| 🖼️ **Imágenes de informes** (`RF12` / `CU12`) | La creación de imágenes se interpreta como incorporación o registro desde la prueba o RIS/PACS. Validar esta interpretación. |
| 🩺 **Médico como paciente** | Aclarar qué funciones le aplican y cuándo actúa como paciente. Reutilizar los casos de uso correspondientes sin duplicarlos. |
| 🗂️ **Baja de pacientes** (`RF15` / `CU15`) | Definir si la baja desactiva al paciente conservando su historial u otro comportamiento. |
| 📆 **Citas vs. Agendas** (`RF16`/`CU16` y `RF17`/`CU17`) | Diferenciar la asignación de una cita concreta de la organización de la agenda diaria. |
| 🛡️ **Auditoría** (`RF25` / `CU25`) | Distinguir el registro automático de auditoría de su consulta por el administrador y concretar el alcance. |
| 🔌 **Integraciones** (`RF26` / `CU26`) | Separar la configuración administrativa de integraciones del intercambio de datos, que se describirá en los contratos, interfaces y casos de uso afectados. |
| 💻 **Plataformas cliente** | Acordar las aplicaciones a implementar y justificar la capacidad de extensión a las plataformas mencionadas. |

> [!IMPORTANT]
> Los acuerdos alcanzados sobre estos puntos se documentarán en el acta de reunión correspondiente y en **`DECISIONS.md`** cuando proceda.

---

## 📐 Diagramas de casos de uso
* **Estado:** 🔴 Pendientes de elaboración y revisión por el equipo.
* Se enlazarán en este apartado los diagramas generados y los archivos editables de **Visual Paradigm**, indicando expresamente qué sistema o aplicación representa cada diagrama.

---

## 🔗 Trazabilidad y planificación
Las tablas anteriores establecen el mapeo inicial entre requisitos funcionales y casos de uso. Tras su aprobación, se relacionará cada caso de uso con su iteración, módulo o aplicación, versión e issue.

| Caso de uso | Iteración | Módulo / aplicación | Versión prevista | Issue |
| :--- | :--- | :--- | :--- | :--- |
| 🔴 Pendiente de asignar tras la revisión | 🔴 Pendiente | 🔴 Pendiente | 🔴 Pendiente | 🔴 Pendiente |

### Pasos previos antes de asignar iteraciones
1. Resolver las dudas de alcance expuestas en la tabla de revisión.
2. Revisar y aprobar formalmente los requisitos y casos de uso.
3. Identificar prioridades y dependencias técnicas/funcionales.
4. Acordar responsables, fechas, esfuerzo estimado y coste.
5. Reflejar los acuerdos en la página de **Planificación** y en los **Issues** del repositorio.

> [!TIP]
> No se presupone que `CU01` corresponda a `It1`: el orden depende de las prioridades, dependencias y riesgos acordados. `It0` es la preparación inicial y la última iteración aborda el cierre e integración. El análisis y diseño detallados se realizarán cuando corresponda a la iteración planificada.

---

## 📚 Documentación relacionada

| Documento | Descripción |
| :--- | :--- |
| 👥 **Equipo y roles** | Integrantes, coordinador y responsabilidades del grupo |
| 📝 **Actas de reuniones** | Acuerdos y validación de requisitos en cada sesión |
| 📅 **Planificación** | Asignación de casos de uso a iteraciones, estimaciones y fechas |
| ⚖️ **Decisiones** | Criterios de diseño y alcance documentados en `DECISIONS.md` |

---

*Leyenda: 🟢 Completado · 🟡 En curso · 🔴 Pendiente*

<div align="center">
<pre>
────────────────────────────────────────────────────────────────
  ISO26-ISO2-3B1.01  ·  Última actualización: 06/11/2026
────────────────────────────────────────────────────────────────
</pre>
</div>