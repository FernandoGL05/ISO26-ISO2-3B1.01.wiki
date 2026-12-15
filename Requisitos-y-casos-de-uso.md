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

> [!NOTE]
> **Estado:** 🟢 Aprobado e implementado. El equipo validó este desglose de 27 requisitos funcionales y 27 casos de uso. Los 27 casos de uso están implementados, documentados y probados en la versión final `v1.0.0` (módulos `1.7.0`).

Un **requisito funcional** describe una capacidad del sistema, mientras que un **caso de uso** describe cómo un actor consigue un objetivo. Como simplificación inicial, el enunciado recomienda relacionar un requisito funcional con un caso de uso y un caso de uso con una iteración. El equipo validó esta división y asignó cada caso de uso a una iteración (ver «Trazabilidad y planificación» y la página Planificación).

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

| **RF** | **Actor** | **Requisito funcional** | **Caso de uso** | **Enlace al caso de uso** |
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
> Estos requisitos afectan transversalmente a los casos de uso y no se convierten automáticamente en una iteración independiente cada uno. Alcance acordado: arquitectura cliente-servidor sobre HTTP/REST con JSON (RT01). Se implementa un cliente de consola en Java y un cliente HTTP por caso de uso en el módulo `cliente`. Como el contrato es HTTP/JSON, se pueden añadir clientes de escritorio, web y móviles sin cambiar el servidor (RT02–RT04). Las integraciones externas (RT05–RT06) se configuran en CU26, y el SSO se conecta mediante un puerto desacoplado (`ProveedorSSO`), con un proveedor simulado solo para la demostración ([D-012](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md), [D-038](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md)).

### Requisitos de calidad
Los aspectos de calidad se concretaron en tres requisitos medibles según la ISO/IEC 25010, definidos y verificados en la página [Gestión de la calidad](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/wiki/Gesti%C3%B3n-de-la-calidad):

| ID | Característica | Requisito |
| :--- | :--- | :--- |
| **`RNF-CAL-01`** | Seguridad — Confidencialidad | Toda operación protegida valida la sesión, el rol y, cuando corresponde, la propiedad del recurso. |
| **`RNF-CAL-02`** | Fiabilidad — Tolerancia a fallos | Ante un fallo de comunicación, el cliente no presenta la consulta como exitosa y se recupera al restablecerse el servicio. |
| **`RNF-CAL-03`** | Mantenibilidad — Capacidad de ser probado | Cobertura de líneas JaCoCo igual o superior al 75 % por módulo, con cero fallos y cero errores. |

No se fijan valores que el enunciado no establece, como tiempos máximos de respuesta.

---

## ✅ Interpretaciones y dudas resueltas

Las dudas de alcance detectadas en el análisis se resolvieron así durante el desarrollo:

| Referencia | Resolución adoptada |
| :--- | :--- |
| 🔑 **Inicio de sesión** (`RF01` / `CU01`) | Los cuatro actores (paciente, médico, admisión y administrador) inician sesión con usuario y contraseña. Hay bloqueo temporal tras varios intentos fallidos y las sesiones caducan. El SSO corporativo se conecta mediante el puerto desacoplado `ProveedorSSO`, con un proveedor simulado que solo se habilita en modo demostración ([D-006](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md), [D-012](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md)). |
| 📅 **Cancelación de citas** (`RF02` / `CU02`) | El paciente consulta y confirma sus citas, y *solicita* el cambio o la cancelación. No se ejecuta automáticamente: Admisión gestiona las citas con CU16 ([D-034](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md)). |
| 🔔 **Avisos y notificaciones** (`RF03` / `CU03`) | Hay tres tipos de aviso: recordatorio de cita próxima (dentro de una ventana de anticipación configurable y sin duplicados), preparación previa de la prueba e informe disponible. El paciente los consulta en la aplicación y los marca como leídos. |
| 📄 **Acceso del paciente a informes** | El paciente propietario consulta el contenido de sus informes y descarga su imagen. El médico autor consulta los informes que ha creado ([D-010](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md)). |
| 🔄 **Seguimiento prescrito** (`RF09` / `CU09`) | Se confirma la interpretación: CU09 genera la *necesidad* de cita sin asignar fecha, sala ni profesional, y la asignación corresponde a Admisión ([D-007](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md)). |
| 📌 **Estados de solicitudes** (`RF10` / `CU10`) | Los estados son `PENDIENTE`, `CITADA`, `REALIZADA` y `CANCELADA`. Las transiciones son PENDIENTE → CITADA o CANCELADA y CITADA → REALIZADA o CANCELADA, y cancelar exige un motivo ([D-035](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md)). |
| 🖼️ **Imágenes de informes** (`RF12` / `CU12`) | Se confirma: el médico asignado adjunta al informe, una sola vez, una imagen PNG o JPEG procedente de la prueba. La conexión con RIS/PACS se configura en CU26 ([D-010](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md), [D-038](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md)). |
| 🩺 **Médico como paciente** | Cada cuenta tiene un único rol en la sesión. Cuando un médico es atendido como paciente, actúa con el rol de paciente y utiliza los mismos casos de uso CU02–CU07, sin duplicarlos ([D-006](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md)). |
| 🗂️ **Baja de pacientes** (`RF15` / `CU15`) | La baja es lógica: el paciente queda marcado como dado de baja y se conserva su historial. |
| 📆 **Citas vs. Agendas** (`RF16`/`CU16` y `RF17`/`CU17`) | CU16 asigna, reprograma y cancela citas concretas. CU17 organiza la agenda diaria del médico mediante bloqueos. CU16 no permite citas que solapen un bloqueo activo y exige que la cita quede dentro de un horario operativo de CU22 ([D-033](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md), [D-034](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md)). |
| 🛡️ **Auditoría** (`RF25` / `CU25`) | El sistema registra automáticamente las actividades y los accesos a datos clínicos, sin guardar contenido clínico, contraseñas ni tokens. El administrador los consulta con el permiso `CONSULTAR_AUDITORIA` ([D-025](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md)). |
| 🔌 **Integraciones** (`RF26` / `CU26`) | CU26 solo gestiona la *configuración* de cada integración: sistema, protocolo, punto de conexión y estado. El intercambio de datos queda fuera de su alcance ([D-038](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md)). |
| 💻 **Plataformas cliente** | Se implementa un cliente de consola en Java y clientes HTTP por caso de uso. El contrato HTTP/JSON permite añadir otras plataformas (ver la nota de requisitos técnicos). |

> [!IMPORTANT]
> Los acuerdos sobre estos puntos están documentados en las actas de reunión y en **`DECISIONS.md`**.

---

## 📐 Diagramas de casos de uso
* **Estado:** 🟢 Completado.
* **Diagrama del sistema completo:** está en el apartado «Diagrama de casos de uso del SISTEMA» de esta página, con los usuarios humanos como actores.
* **Diagramas de cada caso de uso:** el documento de cada caso de uso, enlazado en la tabla de requisitos funcionales, incluye sus diagramas en Mermaid: actividades, clases de análisis y diseño, y secuencia. El diseño formal de pruebas de cada caso de uso está en [`docs/pruebas/`](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/tree/develop/docs/pruebas).

---

## 🔗 Trazabilidad y planificación
Cada caso de uso se relaciona con su iteración planificada, los módulos implementados, la PR que lo integró en `develop`, la versión de los módulos con la que se integró, la primera release que lo incluye y sus issues. Todos están incluidos en la versión final `v1.0.0`.

| Caso de uso | Iteración | Módulo / aplicación | PR de integración | Versión de los módulos | Primera release | Issues |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`CU01`** | IT1 | Servidor y cliente | [#28](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/28) | `1.1.0` | [v0.1.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) | — (anteriores a la creación de issues; regularizados en [#147](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/147)) |
| **`CU02`** | IT5 | Servidor y cliente | [#11](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/11) | `1.1.0` | [v0.1.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) | [#106](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/106), [#107](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/107) |
| **`CU03`** | IT7 | Servidor y cliente | [#12](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/12) | `1.1.0` | [v0.1.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) | — (anteriores a la creación de issues; regularizados en [#147](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/147)) |
| **`CU04`** | IT7 | Servidor y cliente | [#13](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/13) | `1.1.0` | [v0.1.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) | — (anteriores a la creación de issues; regularizados en [#147](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/147)) |
| **`CU05`** | IT8 | Servidor y cliente | [#14](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/14) | `1.1.0` | [v0.1.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) | — (anteriores a la creación de issues; regularizados en [#147](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/147)) |
| **`CU06`** | IT8 | Servidor y cliente | [#15](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/15) | `1.1.0` | [v0.1.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) | [#137](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/137), [#138](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/138) |
| **`CU07`** | IT6 | Servidor y cliente | [#16](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/16) | `1.1.0` | [v0.1.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) | [#115](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/115), [#116](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/116) |
| **`CU08`** | IT4 | Servidor y cliente | [#17](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/17) | `1.1.0` | [v0.1.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) | [#100](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/100), [#101](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/101) |
| **`CU09`** | IT6 | Servidor y cliente | [#19](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/19) | `1.1.0` | [v0.1.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) | [#118](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/118), [#119](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/119) |
| **`CU10`** | IT5 | Servidor y cliente | [#105](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/105) | `1.5.0` | [v0.2.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.2.0) | [#51](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/51), [#62](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/62), [#63](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/63) |
| **`CU11`** | IT5 | Servidor y cliente | [#21](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/21) | `1.1.0` | [v0.1.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) | [#69](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/69), [#70](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/70), [#71](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/71) |
| **`CU12`** | IT7 | Servidor y cliente | [#22](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/22) | `1.1.0` | [v0.1.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) | [#73](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/73), [#74](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/74), [#77](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/77) |
| **`CU13`** | IT7 | Servidor y cliente | [#23](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/23) | `1.1.0` | [v0.1.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) | [#79](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/79), [#80](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/80), [#81](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/81) |
| **`CU14`** | IT9 | Servidor y cliente | [#135](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/135) | `1.7.0` | [v1.0.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v1.0.0) | [#133](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/133), [#134](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/134) |
| **`CU15`** | IT2 | Servidor y cliente | [#48](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/48) | `1.2.0` | [v0.2.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.2.0) | [#58](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/58), [#83](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/83) |
| **`CU16`** | IT4 | Servidor y cliente | [#99](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/99) | `1.4.0` | [v0.2.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.2.0) | [#97](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/97), [#98](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/98), [#109](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/109) |
| **`CU17`** | IT3 | Servidor y cliente | [#96](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/96) | `1.3.0` | [v0.2.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.2.0) | [#94](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/94), [#95](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/95) |
| **`CU18`** | IT5 | Servidor y cliente | [#29](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/29) | `1.1.0` | [v0.1.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) | [#67](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/67), [#68](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/68) |
| **`CU19`** | IT9 | Servidor y cliente | [#142](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/142) | `1.7.0` | [v1.0.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v1.0.0) | [#140](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/140), [#141](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/141) |
| **`CU20`** | IT2 | Servidor y cliente | [#59](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/59) | `1.2.0` | [v0.2.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.2.0) | [#64](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/64), [#65](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/65) |
| **`CU21`** | IT5 | Servidor y cliente | [#60](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/60) | `1.5.0` | [v0.2.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.2.0) | [#66](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/66), [#72](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/72) |
| **`CU22`** | IT3 | Servidor y cliente | [#61](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/61) | `1.3.0` | [v0.2.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.2.0) | [#75](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/75), [#78](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/78) |
| **`CU23`** | IT3 | Servidor y cliente | [#93](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/93) | `1.3.0` | [v0.2.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.2.0) | [#91](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/91), [#92](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/92) |
| **`CU24`** | IT1 | Servidor y cliente | [#47](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/47) | `1.1.0` | [v0.1.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) | [#84](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/84), [#85](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/85) |
| **`CU25`** | IT8 | Servidor | [#47](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/47) | `1.1.0` | [v0.1.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) | [#88](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/88) |
| **`CU26`** | IT6 | Servidor y cliente | [#126](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/126) | `1.6.0` | [v0.2.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.2.0) | [#122](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/122), [#123](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/123) |
| **`CU27`** | IT9 | Servidor y cliente | [#146](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/146) | `1.7.0` | [v1.0.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v1.0.0) | [#144](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/144), [#145](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/145) |

Los casos de uso integrados antes de la línea base del 04/12 forman parte de los módulos `1.1.0` (release `v0.1.0`). Desde entonces, cada iteración cierra con su versión de los módulos (D-027 y D-036). Las fechas reales y las desviaciones están en la página Planificación.

### Cómo se asignaron las iteraciones
1. Se resolvieron las dudas de alcance de la tabla anterior.
2. Se revisaron y aprobaron los requisitos y casos de uso.
3. Se identificaron prioridades y dependencias (por ejemplo, horarios antes que agendas, y realización antes que informes).
4. Se acordaron responsables, fechas, esfuerzo estimado y coste.
5. Se reflejó todo en la página **Planificación** y en las **Issues** del repositorio.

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