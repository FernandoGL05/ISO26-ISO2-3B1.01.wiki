# 🎓 Autoevaluación y experiencia

<div align="center">
<pre>
   ◢■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■◣
  ◢╔═══════════════════════════════════════════════════════════════╗◣
  █║                                                               ║█
  █║              🎓 AUTOEVALUACIÓN Y EXPERIENCIA 🎓              ║█
  █║                   ════════════════════════                    ║█
  █║                                                               ║█
  █║       ISO26-ISO2-3B1.01  ·  Ingeniería del Software II        ║█
  █║                                                               ║█
  █║                        Curso 2026/2027                        ║█
  █║                                                               ║█
  ◥╚═══════════════════════════════════════════════════════════════╝◤
   ◥■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■◤
</pre>
</div>
 
Esta página recoge la reflexión grupal e individual sobre el proceso de desarrollo del Sistema de Gestión de Radiodiagnóstico del SESCAM: cómo ha ido el proyecto, qué nota creemos merecer, qué hemos aprendido y qué opinamos de la asignatura.
 
> [!IMPORTANT]
> **Autoevaluación individual obligatoria:** cada miembro del equipo debe completar su propio apartado (sección 3) con una reflexión personal y sincera.
 
## 📑 Índice
 
1. [📔 Diario del proyecto](#-1-diario-del-proyecto)
2. [📊 Autoevaluación del grupo](#-2-autoevaluación-del-grupo)
3. [👥 Autoevaluaciones personales](#-3-autoevaluaciones-personales)
4. [🏫 Evaluación de la asignatura](#-4-evaluación-de-la-asignatura)
5. [💡 Consejos para los alumnos del próximo curso](#-5-consejos-para-los-alumnos-del-próximo-curso)
6. [📚 Documentación relacionada](#-6-documentación-relacionada)
 
---
 
## 📔 1. Diario del proyecto

El desarrollo se vio condicionado por incidencias técnicas y por desviaciones en la aplicación del Proceso Unificado de Desarrollo (PUD). Se registran los hechos respaldados por el repositorio y las reflexiones de los integrantes.

### 🗓️ Resumen por iteración

| Fecha / Iteración | Tipo | Qué ocurrió | Impacto en la planificación | Cómo se resolvió | Lección |
|---|---|---|---|---|---|
| 21–24/11 · IT1, IT5–IT8 | [📅 Planificación](Planificación) | Se integraron funcionalidades antes de cerrar las iteraciones anteriores. | Se acumularon actividades RADIT y cierres de versión pendientes. | Integración del sistema de autenticación ([PR #28](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/28)) y replanificación posterior (D-027). | Respetar dependencias y cerrar cada incremento con sus entregables. |
| 23/11 · Elaboración/construcción | 📦 Maven | El POM padre contenía un bloque `build` duplicado. | Fue necesaria una corrección de la configuración común antes de continuar con la integración. | Eliminación del bloque duplicado en [PR #25](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/25). | Validar la configuración común mediante una compilación limpia. |
| 01/12 · IT7 | 🐞 Error | Se confundió la numeración de CU10, CU11 y CU12 con CU11, CU12 y CU13. | Hubo que renombrar los casos y recuperar una prueba afectada. | Corrección mediante [PR #46](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/46); CU10 se completó después en [PR #105](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/105). | Contrastar identificadores y alcance de cada RF antes de implementar. |
| 03–08/12 · Replanificación | [📅 Planificación](Planificación) | Tras la revisión de la profesora se detectaron carencias de documentación, versionado y seguimiento. | Se reordenaron los CU pendientes y se programó trabajo retrospectivo. | D-027, D-028 y primera línea base [v0.1.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) (04/12). | Documentar y probar durante cada iteración, no al final. |
| 08/12 · IT7 y siguientes | 🧪 Calidad | El umbral de cobertura necesitaba aplicarse como condición obligatoria del build. | Se incorporó una comprobación común a todos los módulos. | [Issue #86](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/86) y [PR #90](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/90): `haltOnFailure=true`, mínimo del 75 % por módulo. | Automatizar los criterios de aceptación medibles. |
| 10–13/12 · IT5–IT10 | 🧩 Análisis/diseño/pruebas | Parte de los casos ya integrados carecía de documentación y diseño formal de pruebas completo. | Se planificaron intervenciones retrospectivas sin alterar el historial. | Entre otras, [PR #111](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/111), [PR #139](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/139) y [PR #147](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/147). | Completar RADIT antes de cerrar las tareas. |
| 15/12 · Verificación posterior a la release | 🧪 Calidad | Faltaba acreditar recuperación tras fallos de comunicación en CU03 y CU04. | Se añadió verificación posterior a la entrega v1.0.0. | [PR #151](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/151): seis escenarios de fallo y recuperación; CI correcta en `develop`. | Probar la recuperación además del tratamiento del error. |

### 🔎 Incidencias destacadas

#### Incidencia 1: Desviación del orden de las iteraciones

- **Fecha e iteración:** noviembre y revisión del 03/12; decisión D-027 del 08/12.
- **Contexto:** implementación en paralelo de los módulos cliente y servidor.
- **Problema:** se integraron CU de construcción antes del cierre de elaboración y quedaron pendientes actividades de análisis, diseño, pruebas y versionado.
- **Cambio en la planificación:** se conservaron las fechas históricas, se reordenaron los CU pendientes y se añadieron regularizaciones retrospectivas.
- **Solución:** línea base v0.1.0, replanificación D-027 y criterio común D-028; cierres sucesivos hasta v1.0.0.
- **Enlaces:** [DECISIONS.md](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md), [PR #53](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/53), [PR #128](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/128), [PR #148](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/148).

#### Incidencia 2: Configuración Maven duplicada

- **Fecha e iteración:** 23/11/2026, durante la integración de las primeras funcionalidades.
- **Contexto:** configuración del proyecto Maven multimódulo.
- **Problema:** bloque `build` duplicado en el POM padre.
- **Cambio en la planificación:** fue necesario atender una corrección de la configuración compartida; no consta un retraso cuantificado.
- **Solución:** eliminar la duplicidad mediante una rama de corrección y fusionar la PR.
- **Enlaces:** [PR #25](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/25).

#### Incidencia 3: Confusión de numeración de casos de uso

- **Fecha e iteración:** 01/12/2026, IT7.
- **Contexto:** desarrollo de los casos de disponibilidad, informes y realización de pruebas.
- **Problema:** los CU11, CU12 y CU13 habían quedado identificados como CU10, CU11 y CU12; la corrección afectó a las importaciones de una prueba.
- **Cambio en la planificación:** se tuvo que realizar una intervención de renombrado y completar posteriormente CU10.
- **Solución:** corregir la numeración y recuperar la prueba mediante la PR #46.
- **Enlaces:** [PR #46](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/46), [PR #105](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/105).

#### Incidencia 4: Documentación, pruebas y cobertura insuficientemente formalizadas

- **Fecha e iteración:** 04–13/12/2026, durante la regularización y transición.
- **Contexto:** revisión de la calidad y de los entregables RADIT.
- **Problema:** parte de los casos integrados no tenía todavía documentación y diseño formal de pruebas completos; el umbral de cobertura no era obligatorio.
- **Cambio en la planificación:** se incorporaron tareas retrospectivas y verificaciones comunes, manteniendo las fechas originales de integración.
- **Solución:** D-028 para el diseño de pruebas, D-030 para JaCoCo obligatorio y PR retrospectivas. La release v1.0.0 registró 1.604 pruebas superadas y cobertura de líneas del 86,28 % (servidor) y 82,57 % (cliente).
- **Enlaces:** [Issue #52](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/52), [Issue #86](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/86), [PR #90](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/90), [PR #111](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/111), [PR #147](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/147), [v1.0.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v1.0.0).

#### Incidencia 5: Recuperación tras fallos de comunicación

- **Fecha e iteración:** 15/12/2026, después de la release final.
- **Contexto:** comprobación de RNF-CAL-02 en CU03 y CU04.
- **Problema:** faltaba evidencia de recuperación, además del manejo de errores HTTP y de conexión.
- **Cambio en la planificación:** verificación complementaria en `develop`, sin cambiar la release ya publicada.
- **Solución:** seis escenarios de conexión rechazada, HTTP 500 y HTTP 503 seguidos de consultas correctas. La PR informa de 1.610 pruebas superadas; la ejecución de GitHub Actions de `develop` finalizó correctamente.
- **Enlaces:** [PR #151](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/151), [GitHub Actions](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/actions/runs/49538931607).

---

## 📊 2. Autoevaluación del grupo

### 🎯 Nota que creemos merecer

| Nota estimada del grupo | **8 / 10** |
|---|---|

### ⚖️ Justificación de la nota

| Aspecto | Valoración | Justificación |
|---|---|---|
| Requisitos funcionales implementados | Buena | Los 27 CU disponen de implementación en servidor, documentación y pruebas; quedan limitaciones funcionales documentadas y CU25 se consulta por API HTTP, sin cliente Java específico localizado. |
| Calidad del código y pruebas | Muy buena | La release v1.0.0 registra 1.604 pruebas sin fallos, errores ni omisiones, con 86,28 % y 82,57 % de cobertura de líneas en servidor y cliente. La PR #151 amplía la verificación en develop a 1.610 pruebas. |
| Uso de Git/GitHub (ramas, PR, revisiones) | Buena | Se emplearon ramas de trabajo, issues, PR e integración continua; al principio hubo errores de sincronización y de trazabilidad. |
| Gestión con Maven y *releases* | Buena | Proyecto Maven multimódulo, versiones comunes de cliente y servidor y tres releases publicadas. El calendario de releases se desvió del plan original. |
| Documentación y trazabilidad | Buena, mejorable | Se completaron los documentos de los 27 CU y sus diseños de pruebas, aunque parte del trabajo se realizó retrospectivamente y las issues de algunos CU se crearon después de su implementación. |
| Planificación y cumplimiento de plazos | Mejorable | Se alteró el orden de las iteraciones y hubo que replanificar; las horas se reconstruyeron retrospectivamente, con imputaciones pendientes de conciliación. |
| Trabajo en equipo | Bueno | Se repartieron casos de uso y tareas de integración, calidad y regularización; la colaboración permitió recuperar actividades pendientes. |

La nota propuesta reconoce el resultado técnico y la capacidad del equipo para corregir las desviaciones, sin considerar que el proceso haya sido perfecto.

### 🔗 Traza de un requisito funcional

#### Requisito: RF02 — Gestionar las citas del paciente

| Etapa | Elemento | Enlace / Referencia |
|---|---|---|
| 1. Requisito | RF02: gestionar las citas del paciente. | [Requisitos y casos de uso](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/wiki/Requisitos-y-casos-de-uso) |
| 2. Caso de uso / historia de usuario | CU02: consultar, confirmar, solicitar cambio o solicitar cancelación de citas. | [Ficha y documentación CU02](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU02-gestion-citas-paciente.md) |
| 3. Diseño | Ocho diagramas de análisis y diseño completados retrospectivamente. | [Análisis y diseño CU02](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU02-gestion-citas-paciente.md), [PR #111](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/111) |
| 4. *Issue* | Servidor y cliente; creadas a posteriori el 10/12 para regularizar la trazabilidad. | [Issue #106](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/106), [Issue #107](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/107) |
| 5. Rama `feature` | `feature/CU02-gestionar-citas`; rama retrospectiva `test/CU02-gestion-citas`. | [PR #11](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/11), [PR #111](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/111) |
| 6. Commits | Integración inicial `aa8fd0b`; regularización `24fd223`. | [Commit inicial](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/commit/aa8fd0b5e7b5d60ff31328040a7f9f3dd83e9986), [commit retrospectivo](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/commit/24fd223d25e4625661c566e8d0df0c3773cb40fc) |
| 7. *Pull request* | Implementación inicial y regularización de análisis, diseño y pruebas. | [PR #11](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/11), [PR #111](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/111) |
| 8. Pruebas | Diseño formal de 80 casos de prueba y 62 nuevas ejecuciones en la regularización; incluye autenticación, permisos, integración y errores de comunicación. | [Diseño de pruebas CU02](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/pruebas/CU02-diseno-pruebas.md), [PR #111](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/111) |
| 9. Integración en `develop` | 21/11/2026 (implementación), 11/12/2026 (regularización). | [PR #11](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/11), [PR #111](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/111) |
| 10. *Release* | Primera entrega del código en v0.1.0 (04/12, módulos 1.1.0); regularización incluida en v0.2.0 (11/12) y v1.0.0 (13/12). | [v0.1.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0), [v0.2.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.2.0), [v1.0.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v1.0.0) |

**Resumen de la traza:** RF02 se implementó en CU02 y se integró el 21/11, antes del cierre previsto de IT5. El código llegó a la línea base v0.1.0. El 11/12 se completaron las disciplinas pendientes mediante la PR #111; la trazabilidad conserva el orden real de los acontecimientos y no presenta las issues retrospectivas como tareas creadas antes de programar.

### 💡 Lecciones aprendidas
 
- 🟢 Organización y asignación de tareas mediante *issues* y tableros de proyecto.
- 🟢 Aplicación práctica del control de versiones y la estrategia de ramas (`feature`, `develop`, `main`).
- 🟢 Importancia de la comunicación y coordinación entre los integrantes.
- 🟡 Gestión del tiempo y anticipación ante imprevistos técnicos o de análisis.
 
### 🛠️ Áreas de mejora identificadas
 
- Consistencia en la documentación técnica y trazabilidad de los requisitos.
- Coordinación en la revisión de *pull requests* por pares.
- Profundización en los aspectos de calidad, seguridad y pruebas del sistema.
- Mejor planificación y distribución de las tareas durante las distintas iteraciones.
 
### 🎯 Valoración general
 
La realización del proyecto ha permitido aplicar los conocimientos adquiridos durante la asignatura de Ingeniería del Software II en un entorno de trabajo colaborativo. También ha servido para comprender la importancia de la planificación, la organización, la comunicación y el uso de herramientas de desarrollo compartido.
 
---
 
## 👥 3. Autoevaluaciones personales
 
Cada integrante completa su apartado con **(a)** la nota individual que cree merecer, con su justificación, y **(b)** lo que ha aprendido o en qué ha mejorado.
 
### 📋 Resumen de notas individuales
 
| Integrante | Rol | Nota que creo merecer | Estado |
|---|---|---|---|
| Fernando Gallego López | 👑 Coordinador | 8,5 / 10 | 🟢 |
| Diego Calcerrada Romero | 📝 Secretario | 7 / 10 | 🟢 |
| Ernesto Morales Mora | 💻 Desarrollo | 8 / 10 | 🟢 |
| Ainhoa Mendoza Ruiz | 💻 Desarrollo | 8 / 10 | 🟢 |
| Javier Herreros Pinilla | 💻 Desarrollo | 8 / 10 | 🟢 |
| Miguel Gómez-Carreño Rodríguez-Escalona | 💻 Desarrollo | 8 / 10 | 🟢 |
| Rubén Humanes de Paz | 💻 Desarrollo | 7 / 10 | 🟢 |
 
> [!TIP]
> Cada integrante deberá completar su propio apartado a continuación (sin modificar las plantillas del resto de compañeros) y cambiar su estado a 🟢 Completado en la tabla superior cuando termine.
 
---
 
### 👑 Fernando Gallego López — Coordinador

**1. Nota individual: 8,5 / 10**

- **Justificación de la nota** (tareas realizadas, implicación, cumplimiento de plazos): He sido responsable de los casos de uso CU02, CU03, CU04 y CU05, además de participar en la implementación e integración del CU01, que permitió conectar la autenticación y la gestión de sesiones con el resto del sistema. También completé el análisis, diseño y pruebas retrospectivas del CU02 y activé el control obligatorio del 75 % de cobertura mediante JaCoCo. Como coordinador, he intentado ayudar a organizar el trabajo del equipo y mantener actualizada la documentación y la planificación. Al principio nos centramos demasiado en implementar los casos de uso y dejamos algunas disciplinas para más adelante. Considero que podría haber llevado un seguimiento más estricto de las tareas y los plazos, pero estoy satisfecho con mi implicación y con el resultado del proyecto.

**2. Qué he aprendido y en qué he mejorado**

- **Aprendizajes técnicos** (Git/GitHub, Maven, pruebas, diseño...): He aprendido a trabajar con ramas, issues, pull requests y releases en GitHub, así como a gestionar un proyecto Maven con módulos de cliente y servidor. La integración del CU01 me ha ayudado a entender mejor la autenticación, las sesiones y los permisos de acceso. También he mejorado en la elaboración de diagramas, el diseño de pruebas con clases de equivalencia, valores límite y caja blanca, las pruebas parametrizadas con JUnit y la comprobación de cobertura mediante JaCoCo. He aprendido a utilizar la IA como apoyo, revisando el código y comprobando los resultados de las pruebas.

- **Competencias organizativas y de equipo:** Como coordinador, he comprendido la importancia de repartir las tareas, mantener una comunicación frecuente y comprobar que el trabajo de cada integrante encaja con el del resto. También he aprendido que no basta con tener el código funcionando, sino que es necesario mantener la planificación, la documentación y la trazabilidad al día.

- **Dificultades encontradas y cómo las resolví:** Una de las principales dificultades fue integrar los distintos casos de uso con el sistema de autenticación común. Además, tuvimos que corregir nuestra forma de trabajar cuando detectamos que no estábamos completando correctamente todas las disciplinas ni cerrando las iteraciones según la planificación. Con la ayuda de mis compañeros, las indicaciones de la profesora y las pruebas de integración, fuimos resolviendo estos problemas y completando la documentación que faltaba.

- **Qué haría de forma diferente en futuros proyectos:** Intentaría definir desde el principio unas reglas de trabajo claras y hacer un seguimiento más frecuente de las tareas como coordinador. Realizaría el análisis, el diseño y las pruebas de cada caso de uso en su iteración, sin acumularlos para el final. También llevaría un registro diario de las horas y revisaría periódicamente el cumplimiento de los plazos para detectar antes las desviaciones.

---

### 📝 Diego Calcerrada Romero — Secretario
 
**1. Nota individual: 7 / 10**
 
- **Justificación de la nota** (tareas realizadas, implicación, cumplimiento de plazos):
He realizado los CDU 10, 11, 12 y 13. Aunque al inicio no fui lo más correcto el ir poco a poco trabajando en el proyecto me ha ayudado a entender el funcionamiento de la Gestión de la Configuración, la Gestión de la Calidad y el Testing. La experiencia me ha ayudado a entender el funcionamiento de GitHub, empezando con un manejo torpe, lo que supuso una gran cantidad de fallos al inicio del proyecto.
He intentado apoyar en todo lo posible al desarrollo del proyecto, aún con las dificultades técnicas y de tiempo que presentábamos en estas últimas semanas del cuatrimestre. Aunque, no he cumplido correctamente con los plazos establecidos, tuve un error a la hora de realizar los CDU 11, 12 y 13; confundiendo el CDU10 con el CDU11, lo que supuso una molestia para mi equipo y una pérdida de tiempo y recursos.
Aún así, creo que actualmente si empezáramos de nuevo podría desenvolverme de forma más fluida que al inicio.
 
**2. Qué he aprendido y en qué he mejorado**
 
- **Aprendizajes técnicos** (Git/GitHub, Maven, pruebas, diseño...):
He aprendido el funcionamiento de GitHub y cómo trabajar con él; la creación de proyecto con Maven, así como la planificación y ejecución de tests. El diseño de las páginas basándome en el lenguaje markdown. El uso de la IA para la realización de tareas automatizadas, poniendo mayor atención al diseño y  gestión. Además, he aprendido a desarrollar un proyecto basándome en el paradigma cliente/servidor, de forma más acorde a la Ingeniería del Software.
- **Competencias organizativas y de equipo:** He tenido el rol de secretario, siendo el encargado de llevar la gestión de las actas de las reuniones del equipo.
- **Dificultades encontradas y cómo las resolví:** Tuve problemas al inicio al intentar crear y subir mis ramas locales, lo cual pude solucionar aprendiendo sobre la importancia de actualizar el contenido de las ramas locales respecto al repositorio. 
También tuve la confusión con los CDU 10, 11 y 12, que realmente eran los CDU 11, 12 y 13; tuve que realizar un parche en el repositorio para poner correctamente la numeración y posteriormente implementar el CDU10, dado que solo fue una confusión con la numeración de los CDU.
- **Qué haría de forma diferente en futuros proyectos:**
Gracias a la experiencia empezaría realizando la implementación de los CDU en base a la planificación de forma correcta, evitando cambios y parches posteriores.

---
 
### 💻 Ernesto Morales Mora — Desarrollo
 
**1. Nota individual: 8 / 10**
 
- **Justificación de la nota** (tareas realizadas, implicación, cumplimiento de plazos): Fui responsable del CU17 (agendas diarias) y del CU18 (lista de espera), asumí también el CU09 (necesidad de citas de seguimiento) desarrollé completo el CU19 (informes operativos): servidor, cliente, documentación con diagramas, diseño de pruebas y pruebas parametrizadas, y realicé el CU26 (integraciones hospitalarias) junto a Ainhoa. Cuando la profesora nos lo pidió, completé el análisis, el diseño y las pruebas de mis casos de uso. Además participé en la publicación de la release v0.2.0 y en la revisión de los PR finales de la v1.0.0. También ayudé a crear plantillas para el análisis, el diseño y las pruebas de los casos de uso, para que mis compañeros pudieran fijarse en ellas y hacer los suyos de la misma forma. Al principio fui retrasado respecto a las fechas de la planificación, pero en la recta final, junto a mi equipo, ayudé todo lo que pude y dediqué el máximo de horas posible cada día para sacar el proyecto adelante.
 
**2. Qué he aprendido y en qué he mejorado**
 
- **Aprendizajes técnicos** (Git/GitHub, Maven, pruebas, diseño...): He aprendido a trabajar con el flujo de ramas de Git (feature, release y hotfix) y a gestionar PR e issues, a versionar los módulos con SNAPSHOT y a usar Maven con varios módulos, Surefire y JaCoCo. En cuanto a las pruebas, he aprendido a diseñarlas con clases de equivalencia, valores límite, each use, pairwise y MC/DC, y a implementarlas con pruebas parametrizadas de JUnit.
- **Competencias organizativas y de equipo:** He aprendido a coordinarme con otras parejas cuando mi trabajo dependía del suyo, a revisar el trabajo de mis compañeros y a mantener la wiki actualizada para que todo el equipo supiera cómo íbamos.
- **Dificultades encontradas y cómo las resolví:** La principal fue no llegar a comprender del todo el alcance completo del proyecto ni qué había que hacer en cada caso de uso. Por eso al principio nos centramos sobre todo en el código y dejamos atrás el análisis, el diseño y el cierre de las iteraciones. Después, hablando con la profesora, nos ayudó a entenderlo todo mejor, y pudimos resolver y completar todo lo que se nos pedía.
- **Qué haría de forma diferente en futuros proyectos:** Tener una organización más fija y seguirla de forma más estricta, entender bien desde el principio el alcance completo del problema y cómo hacer cada cosa, y tener más claro el tema de las versiones y la organización de las iteraciones. También haría alguna reunión más entre semana, aunque sea corta, para darnos feedback sobre cómo estamos trabajando y cómo vamos, en vez de dejarlo todo para el fin de semana y hacer una reunión muy larga.
 
---
 
### 💻 Ainhoa Mendoza Ruiz — Desarrollo
 
**1. Nota individual: 8 / 10**
 
- **Justificación de la nota** (tareas realizadas, implicación, cumplimiento de plazos): He realizado de principio a fin los casos de uso CU23, CU24 y CU25, participando en sus distintas fases: análisis, diseño, implementación, pruebas, documentación y validación. Además, he colaborado con Ernesto en el desarrollo de CU26, configurando las integraciones hospitalarias. También he contribuido a la elaboración de la wiki del proyecto. Al principio tuve que aprender a trabajar con GitHub, crear ramas, gestionar issues y preparar pull requests; con la práctica fui desenvolviéndome mejor y entendiendo cómo estas herramientas ayudan a organizar el trabajo en equipo. Considero que mi participación en los casos de uso y en la documentación me ha permitido contribuir al proyecto y adquirir experiencia útil para futuros trabajos.
 
**2. Qué he aprendido y en qué he mejorado**
 
- **Aprendizajes técnicos** (Git/GitHub, Maven, pruebas, diseño...): He aprendido a desarrollar casos de uso desde el análisis hasta su validación, y a utilizar GitHub para organizar el trabajo con issues y pull requests. También he adquirido una visión global de la estrategia de ramas y del flujo de trabajo entre feature, release y las ramas principales. En cuanto a las pruebas, he aprendido a diseñar casos para situaciones válidas e inválidas, utilizar clases de equivalencia y ejecutar pruebas con Maven. El trabajo en CU24 y CU25 me ha ayudado a comprender la autorización mediante permisos, la importancia de invalidar sesiones cuando cambian esos permisos y cómo registrar eventos sin exponer información sensible. Además, he aprendido a elaborar la documentación del proyecto y a utilizar la inteligencia artificial como apoyo, revisando sus propuestas con criterio.
- **Competencias organizativas y de equipo:** He mejorado mi capacidad para organizar el trabajo y coordinarme con mis compañeros. La elaboración de la wiki también me ha ayudado a valorar la importancia de mantener la documentación clara y útil para el equipo.
- ****Dificultades encontradas y cómo las resolví:**** Al principio me costó entender el funcionamiento del proyecto y familiarizarme con las herramientas. Gracias a la ayuda y colaboración de mis compañeros, y a la experiencia que fui adquiriendo, pude superar esas dificultades y contribuir a sacar adelante el trabajo.
- **Qué haría de forma diferente en futuros proyectos:** Este proyecto me ha hecho darme cuenta de la importancia de trabajar con cuidado, mantener una buena organización y seguir una metodología adecuada. En futuros proyectos aplicaré desde el principio los conocimientos adquiridos para afrontar el trabajo con más seguridad y planificarlo mejor.
 
---
 
### 💻 Javier Herreros Pinilla — Desarrollo
 
**1. Nota individual: 8 / 10**
 
- **Justificación de la nota** (tareas realizadas, implicación, cumplimiento de plazos): Fui responsable de los casos de uso administrativos CU20 (configurar tipos de prueba, PR #59 cerrando IT2 en `1.2.0`), CU22 (configurar horarios, PR #61) y CU21 (configurar protocolos, PR #60 cerrando IT5 en `1.5.0`), así como de CU27 (generar estadísticas globales y reportes de uso, PR #146 cerrando IT9 en `1.7.0`), implementando en todos ellos la capa de servidor, el cliente HTTP, los diagramas Mermaid de análisis y diseño (incluida la ampliación de CU20 y CU22 en la PR #110), el diseño formal de pruebas (`D-028`) y las pruebas parametrizadas con JUnit (`@CsvSource`). En el tramo final completé la regularización retrospectiva de análisis, diagramas y pruebas parametrizadas de CU01, CU03, CU04 y CU05 (`docs/cu01-cu03-cu04-cu05-documentacion-y-pruebas`), preparé la rama `release/1.0.0` y actualicé la wiki del proyecto (`Planificación`, `Informes de pruebas`, `Home` y plantillas de `Autoevaluación`). Al principio cometí fallos de organización al subir ramas/PR antes de tiempo y sin seguir el orden exacto de las iteraciones ni el versionado definitivo, pero desde que se unificaron los criterios (`D-027`, `D-028`, `D-036`) mantuve todas mis entregas al día y asumí los cierres de iteración correspondientes.
 
**2. Qué he aprendido y en qué he mejorado**
 
- **Aprendizajes técnicos** (Git/GitHub, Maven, pruebas, diseño...): He aprendido a gestionar un proyecto Maven multimódulo con control estricto de versiones (`-SNAPSHOT`, cierre de iteraciones, `<servidor.version>` y ramas `release/X.Y.Z`), a aplicar el flujo de ramas de Git (`feature`, `docs`, `hotfix`, `release`) resolviendo conflictos en archivos compartidos como `DECISIONS.md` y `AplicacionServidor`, y a verificar la calidad con Surefire y JaCoCo (`haltOnFailure=true` al 75 %). En diseño y pruebas he aprendido a documentar flujos con diagramas Mermaid coherentes con el código real y a construir baterías parametrizadas sistemáticas combinando clases de equivalencia, valores límite, caja blanca e integración real cliente-servidor con autenticación y auditoría. También he aprendido a trabajar con asistentes de IA guiados por reglas del proyecto (`agente.md`), revisando siempre sus salidas frente a los requisitos y ejecutando las validaciones completas.
- **Competencias organizativas y de equipo:** He mejorado la coordinación con el resto del equipo para respetar dependencias entre casos de uso (por ejemplo, integrar CU21 con el catálogo de CU20 y CU27 con los repositorios compartidos tras CU14 y CU19), adaptar las entregas a las revisiones por pares de los PR y documentar cada acuerdo y trazabilidad en `DECISIONS.md`, issues y wiki.
- **Dificultades encontradas y cómo las resolví:** Al inicio tuve problemas técnicos en Windows para hacer `git push` (configuración del backend SSL `openssl` y credenciales en el entorno local) y errores de sincronización por adelantar casos de uso y subidas de versión que aún no correspondían (`0.2.0-SNAPSHOT` / `1.3.0` frente a `1.5.0` y `1.7.0`). Los resolví ajustando el flujo local de Git, rehaciendo y sincronizando las ramas sobre `develop` actualizado según la guía de versionado (`D-027` y `D-036`), y añadiendo diagramas y pruebas completas conforme a los criterios unificados.
- **Qué haría de forma diferente en futuros proyectos:** Seguir desde el primer día el orden oficial de iteraciones sin adelantar código ni PR fuera de su ciclo, crear primero las issues de cliente y servidor junto con el diseño formal de pruebas antes de programar, y registrar diariamente las horas dedicadas por disciplina para evitar reconstrucciones retrospectivas al cierre.
 
---
 
### 💻 Miguel Gómez-Carreño Rodríguez-Escalona — Desarrollo
 
**1. Nota individual: 8 / 10**

- **Justificación de la nota** (tareas realizadas, implicación, cumplimiento de plazos): He sido responsable de los casos de uso CU06, CU07, CU08 y CU09, trabajando en su implementación, análisis, diseño y pruebas. También he participado en la actualización de la wiki y en la replanificación del proyecto. Al principio me costó bastante entender cómo teníamos que trabajar, ya que estaba más acostumbrado a programar directamente que a seguir todas las fases de un proyecto de Ingeniería del Software. Esto hizo que tuviera que completar parte de la documentación y las pruebas más adelante. Durante las últimas semanas he intentado dedicarle todo el tiempo posible al proyecto para terminar mis tareas y corregir los errores que teníamos. Creo que podría haberme organizado mejor desde el principio, pero estoy contento con el trabajo realizado y con todo lo que he aprendido.

**2. Qué he aprendido y en qué he mejorado**

- **Aprendizajes técnicos** (Git/GitHub, Maven, pruebas, diseño...): Antes de empezar este proyecto apenas tenía experiencia trabajando con GitHub de esta manera. He aprendido a crear y gestionar ramas, issues y pull requests, además de entender cómo funciona el versionado de un proyecto. También he aprendido a utilizar Maven, realizar pruebas parametrizadas con JUnit y comprobar la cobertura con JaCoCo. En cuanto al análisis y diseño, he aprendido a realizar los distintos diagramas y a diseñar pruebas utilizando clases de equivalencia, valores límite y caja blanca. Además, he mejorado mi forma de utilizar la IA, entendiendo que no basta con generar código, sino que también hay que revisarlo, comprenderlo y comprobar que funciona correctamente.

- **Competencias organizativas y de equipo:** He aprendido a trabajar en un proyecto en el que mis cambios podían afectar al trabajo de otros compañeros. Esto me ha hecho entender la importancia de mantener el repositorio actualizado, comunicarnos entre nosotros y llevar un seguimiento de las tareas. También he colaborado en la actualización de la wiki y de la planificación del proyecto.

- **Dificultades encontradas y cómo las resolví:** Una de las cosas que más me costó al principio fue manejar GitHub, sobre todo por el miedo a equivocarme al subir cambios y afectar al trabajo de mis compañeros. También tuve dificultades con el diseño de las pruebas, ya que al principio no tenía demasiado claro cómo plantearlas correctamente. Poco a poco, con la práctica, la ayuda de mis compañeros y revisando los contenidos de la asignatura, he conseguido desenvolverme mejor y tener más autonomía a la hora de realizar mis tareas.

- **Qué haría de forma diferente en futuros proyectos:** Si tuviera que empezar este proyecto de nuevo, intentaría llevar el trabajo más al día y no dejar tantas cosas para el final. Realizaría el análisis, el diseño y las pruebas en el momento correspondiente, en lugar de tener que volver posteriormente sobre los casos de uso ya implementados. También llevaría un mejor control de las horas dedicadas a cada tarea. Creo que ahora, con la experiencia adquirida, sería capaz de afrontar un proyecto similar de una manera mucho más organizada y con mayor seguridad.

---
 
### 💻 Rubén Humanes de Paz — Desarrollo
 
**1. Nota individual: 7 / 10**

- **Justificación de la nota** (tareas realizadas, implicación, cumplimiento de plazos): He realizado los casos de uso CU14 (estadísticas de solicitudes), CU15 (gestión de pacientes) y CU16 (gestión administrativa de citas), tanto en servidor como en cliente. En los tres he hecho también la documentación con diagramas de análisis y diseño, el diseño de pruebas y las pruebas parametrizadas, y en CU14 comprobé además las pruebas con mutaciones. El CU14 lo hice completo y en orden, pero parte del análisis, el diseño y las pruebas de CU15 y CU16 los completé de forma retrospectiva en los últimos días, y eso afecta al cumplimiento de plazos. También cometí algunos errores con GitHub, como una rama creada desde el sitio equivocado o un merge local que acabó dentro de un pull request. Creo que un 7 refleja un trabajo completo en mis casos de uso, con margen de mejora en la organización.

**2. Qué he aprendido y en qué he mejorado**

- **Aprendizajes técnicos** (Git/GitHub, Maven, pruebas, diseño...): En GitHub he aprendido a trabajar con ramas por tipo de trabajo (`feature`, `docs` y `test`), issues, pull requests y la forma de fusionar acordada por el equipo, además de las reglas de versionado con `-SNAPSHOT`. En Maven he trabajado con un proyecto multimódulo, con la versión de los módulos y `servidor.version`, y con `mvn -B clean verify` y la cobertura de JaCoCo. En pruebas he aprendido a diseñar casos con clases de equivalencia, valores límite y caja blanca, a escribir pruebas parametrizadas con JUnit (`@CsvSource`) y a comprobarlas con mutaciones manuales. En diseño he aprendido a hacer los diagramas en Mermaid (actividades, clases y secuencia) y a contrastarlos con el código real. También he trabajado con la arquitectura cliente/servidor sobre HTTP y JSON, con autenticación por sesión, roles y auditoría. Además, he usado Copilot en modo agente con prompts por pasos, revisando siempre lo que generaba frente al código y a los tests.
- **Competencias organizativas y de equipo:** He aprendido a respetar las reglas comunes del grupo, como no tocar las versiones de los `pom.xml` ni el código de otros casos de uso, y a dejar constancia de las decisiones en `DECISIONS.md`.
- **Dificultades encontradas y cómo las resolví:** En GitHub me confundí con las ramas: un merge hecho en mi `develop` local se coló en un PR y creé el diseño de pruebas en una rama que no era la suya. Lo resolví comprobando la rama y el historial antes de cada commit y recreando las ramas desde `develop` actualizado. En el diseño de pruebas, algunos casos que parecían inválidos no lo eran, porque el servicio recorta los espacios antes de validar, y tuve que contrastar cada caso con el código. En CU14, las estadísticas dependían de datos que CU09 y CU13 todavía no generan; no pude tocar esos casos de uso, así que lo dejé documentado como limitación.
- **Qué haría de forma diferente en futuros proyectos:** Haría el análisis, el diseño y las pruebas a la vez que la implementación de cada caso de uso, y no de forma retrospectiva al final. También comprobaría siempre la rama y el estado del repositorio antes de empezar, y llevaría un registro de las horas dedicadas a cada tarea.
 
## 🏫 4. Evaluación de la asignatura

Propuesta de valoración para revisar y consensuar entre todos los integrantes.

| | Comentarios |
|---|---|
| 👍 **Lo que nos ha gustado** | Aplicar la teoría a un proyecto realista y trabajar en equipo con GitHub, Maven, pruebas y gestión de versiones. |
| 👎 **Lo que no nos ha gustado** | La acumulación de tareas en la recta final y la dificultad inicial para comprender todos los entregables y su relación con las iteraciones. |
| 🔄 **Lo que cambiaríamos** | Contar desde el inicio con ejemplos completos de un CU que incluyan las cinco disciplinas RADIT, issues de ambos módulos, versionado y cierre de iteración; realizar revisiones intermedias más frecuentes. |
| 🧠 **Utilidad para nuestra formación** | Hemos comprendido que desarrollar software no consiste únicamente en programar: también requiere requisitos, análisis, diseño, pruebas, calidad, comunicación y mantenimiento de evidencias. |
| ⏱️ **Carga de trabajo y planificación de la asignatura** | La carga ha sido elevada, especialmente al final. Una planificación más estricta por parte del equipo, junto con revisiones periódicas, habría permitido repartir mejor el esfuerzo. |

**Valoración global de la asignatura: 7,5 / 10 (propuesta para consenso)**

**Comentarios adicionales:** El proyecto ha sido útil para acercarnos a la forma de trabajar en un equipo de desarrollo. Las correcciones realizadas durante el curso nos han permitido entender mejor los objetivos de la asignatura y reconocer aspectos que debemos mejorar en futuros proyectos.

---

## 💡 5. Consejos para los alumnos del próximo curso
 
Estos consejos recogen las principales dificultades y aprendizajes descritos por los integrantes durante el proyecto.
 
1. **Empezad pronto y planificad con margen.** Los imprevistos técnicos y de análisis siempre aparecen; contad con ellos en cada iteración.
2. **Usad *issues* y el tablero del proyecto desde el primer día**, y enlazad cada *issue* con su rama y su *pull request*: facilita enormemente la trazabilidad.
3. **Respetad la estrategia de ramas** (`feature` → `develop` → `main`) y haced *commits* pequeños y descriptivos.
4. **Revisad los *pull requests* entre compañeros** con regularidad; no dejéis que se acumulen.
5. **Cuidad el `pom.xml` de Maven:** fijad versiones de dependencias y de Java y comprobad que el *build* funciona en limpio antes de cada *release*.
6. **Documentad mientras desarrolláis**, no al final; mantened la trazabilidad requisito → código → prueba → *release*.
7. **Escribid pruebas desde el principio**, no solo al final del proyecto.
8. **Comunicaos con frecuencia** y dejad constancia de los acuerdos en las actas de reuniones.
9. **Repartid la carga de forma equilibrada** y revisad en cada iteración si la distribución sigue funcionando.
10. **Pedid ayuda pronto** a los profesores cuando algo os bloquee.
 
11. **Registrad diariamente las horas por disciplina RADIT.** Evitaréis tener que reconstruir estimaciones al final.
12. **Comprobad la versión de integración y la versión de release por separado.** Conservad las fechas reales y justificad cualquier desviación del plan.
 
---
 
## 📚 6. Documentación relacionada
 
| Documento | Relación con la autoevaluación |
|---|---|
| [👥 Equipo y roles](Equipo-y-roles) | Responsabilidades asignadas a cada integrante. |
| [📝 Actas de reuniones](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/wiki/Actas-de-reuniones) | Seguimiento de la participación y los acuerdos del equipo. |
| [📅 Planificación](Planificación) | Comparación entre las tareas planificadas y las realizadas. |
| [⚖️ Decisiones](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md) | Reflexión sobre las decisiones adoptadas durante el proyecto. |
| [🚀 Releases](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases) | Versiones entregadas y trazabilidad de los requisitos. |
 
---
 
*Leyenda: 🟢 Completado · 🟡 En curso · 🔴 Pendiente*
 
---
 
**ISO26-ISO2-3B1.01** · Última actualización: 15/12/2026