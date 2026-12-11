<div align="center">
<pre>
    ◢■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■◣
  ◢╔════════════════════════════════════════════════════════════╗◣
  █║                                                             ║█
  █║              📅  PLANIFICACIÓN DEL PROYECTO  📅            ║█
  █║               ══════════════════════════════                ║█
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

## Organización y objetivo

El proyecto sigue las fases del Proceso Unificado de Desarrollo. Se establece como **objetivo de finalización el 14/12/2026**, dejando el 15/12/2026 como margen para la entrega.

Cliente y servidor se desarrollan en paralelo, acordando previamente sus contratos. Las funcionalidades se integran progresivamente en develop mediante PR revisadas y pruebas conjuntas.

La siguiente replanificación agrupa casos relacionados en iteraciones más amplias. Debe validarse con el avance real y registrarse en acta.

## Fases e iteraciones (plan original)

| **Iteración** | **Fase**     | **Casos de uso / alcance**                                                                                  | **Periodo previsto** | **Esfuerzo** |
| ------------- | ------------ | ----------------------------------------------------------------------------------------------------------- | -------------------- | ------------ |
| IT0           | Inicio       | Organización, entorno y línea base inicial.                                                                 | 26–27/10             | 40 h         |
| IT1           | Elaboración  | CU01: login y CU24: roles y permisos.                                                                       | 28/10–03/11          | 68 h         |
| IT2           | Elaboración  | CU15: pacientes y CU20: tipos de prueba.                                                                    | 04–06/11             | 70 h         |
| IT3           | Elaboración  | CU22: horarios; CU23: políticas y prioridades; CU17: agendas.                                               | 06–13/11             | 118 h        |
| IT4           | Elaboración  | CU08: prescripciones y CU16: gestión administrativa de citas.                                               | 12–19/11             | 106 h        |
| IT5           | Construcción | CU21: protocolos; CU10: solicitudes; CU11: disponibilidad; CU02: citas del paciente; CU18: lista de espera. | 20–30/11             | 170 h        |
| IT6           | Construcción | CU09: necesidad de citas de seguimiento; CU07: consulta de seguimientos; CU26: integraciones hospitalarias. | 23/11–04/12          | 117 h        |
| IT7           | Construcción | CU13: realización de pruebas; CU12: informes e imágenes; CU04: historial; CU03: notificaciones.             | 30/11–09/12          | 168 h        |
| IT8           | Construcción | CU05: incidencias; CU06: encuestas; CU25: auditoría.                                                        | 30/11–09/12          | 81 h         |
| IT9           | Construcción | CU14: estadísticas médicas; CU19: informes operativos; CU27: estadísticas globales.                         | 03–10/12             | 117 h        |
| IT10          | Transición   | Pruebas completas, correcciones, aceptación, documentación y empaquetado.                                   | 10–14/12             | 80 h         |
| **Total**     |              |                                                                                                             | **26/10–14/12/2026** | **1.135 h**  |

Las iteraciones se solapan cuando sus tareas son independientes. Dentro de cada grupo se respetan las dependencias: horarios antes de agendas, realización antes de informes e informes antes de consultar su contenido en el historial.

Las fechas representan ventanas de trabajo, no fechas reales de finalización ni autorización para omitir dependencias.

## Replanificación y seguimiento de iteraciones (D-027)

Tabla de seguimiento pedida por la profesora. Fechas reales obtenidas del historial de develop (creación de la rama y fusión del PR).

- **Inicio:** día en que se creó la primera rama de un caso de uso de la iteración.
- **Fin previsto (original):** fecha del plan inicial. No se modifica.
- **Fin previsto (replanificado):** nueva fecha acordada en la [D-027](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md) para las iteraciones no cerradas.
- **Fin real:** día en que se fusionó el último PR de la iteración.
- **Versión del módulo:** versión que tienen cliente y servidor en su pom al cerrar la iteración, sin `-SNAPSHOT`. Antes de la release v0.1.0 la versión no se incrementó y se registra la real, 1.0.0-SNAPSHOT.
- **Release:** solo en los hitos de entrega, publicada en main.

### Regla de versiones (D-027 y D-036)

Esta regla es la misma que aplican los `pom.xml` de develop:

1. **Dos numeraciones.** El pom raíz (`radiodiagnostico`) sigue las releases de main: 0.1.0, 0.2.0, 1.0.0. Los módulos `servidor` y `cliente` siguen las iteraciones: 1.5.0, 1.6.0, 1.7.0. Cada release indica qué versión de los módulos contiene; por ejemplo, la v0.1.0 contiene cliente y servidor 1.1.0.
2. **En desarrollo, siempre `-SNAPSHOT`.** Mientras una iteración está abierta, en develop los módulos llevan su versión con `-SNAPSHOT` (`X.Y.0-SNAPSHOT`), y el pom raíz lleva la próxima release con `-SNAPSHOT`.
3. **El `-SNAPSHOT` solo se quita** en el PR que cierra la iteración (los módulos quedan en `X.Y.0`) o en la rama `release/X.Y.Z` (el pom raíz queda en `X.Y.Z`). Justo después se abre una rama `chore/version-<siguiente>-SNAPSHOT` con su PR.
4. **Solo cambia la versión el PR que cierra la iteración.** Los PR de cada caso de uso no la tocan.
5. **Dependencia del cliente.** El cliente depende del servidor a través de la propiedad `servidor.version` del pom raíz (`<version>${servidor.version}</version>`). Esa propiedad se actualiza en el mismo commit en el que cambia la versión del servidor.
6. **Correcciones** después del cierre de una iteración: suben el último número (`1.5.0` → `1.5.1`).

| Momento | Pom raíz | Servidor y cliente |
| --- | --- | --- |
| IT5 abierta | 0.2.0-SNAPSHOT | 1.5.0-SNAPSHOT |
| Cierre IT5 (PR #60 del CU21, 11/12) | 0.2.0-SNAPSHOT | 1.5.0 |
| IT6 abierta | 0.2.0-SNAPSHOT | 1.6.0-SNAPSHOT |
| Cierre IT6 (PR #126 del CU26, 11/12) ← ahora | 0.2.0-SNAPSHOT | 1.6.0 |
| Release v0.2.0 | 0.2.0 | 1.6.0 |
| IT9 abierta | 1.0.0-SNAPSHOT | 1.7.0-SNAPSHOT |
| Cierre IT9 | 1.0.0-SNAPSHOT | 1.7.0 |
| Release v1.0.0 | 1.0.0 | 1.7.x |

Nota: el PR #105 (CU10) puso los módulos en 1.5.0 antes de que se integrara el CU21. Como esa versión no se publicó, la rama `chore/version-snapshot-modulos` los devuelve a 1.5.0-SNAPSHOT (D-036).

| **Iteración** | **Casos de uso** | **Inicio** | **Fin previsto (original)** | **Fin previsto (replanificado)** | **Fin real** | **Versión del módulo** | **Release** | **Horas previstas** | **Horas reales** |
| --- | --- | --- | --- | --- | --- | --- | --- | ---: | ---: |
| IT0 | Estructura Maven y entorno | 22/10 | 27/10 | — | 23/10 | 1.0.0-SNAPSHOT | — | 40 h | Pendiente |
| IT1 | CU01, CU24 | 19/11 | 03/11 | — | 04/12 (CU01 24/11, CU24 04/12) | 1.0.0-SNAPSHOT | — | 68 h | Pendiente |
| IT7 | CU03, CU04, CU12, CU13 | 21/11 | 09/12 | — | 23/11 | 1.0.0-SNAPSHOT | — | 168 h | Pendiente |
| IT8 | CU05, CU06, CU25 | 21/11 | 09/12 | — | 04/12 (CU05 21/11, CU06 22/11, CU25 04/12) | 1.0.0-SNAPSHOT | — | 81 h | Pendiente |
| Línea base | Todo lo integrado en develop a 04/12 | 04/12 | — | — | 04/12 | 1.1.0 | v0.1.0 | — | — |
| IT2 | CU15, CU20 | 03/12 | 06/11 | 07/12 | 08/12 (CU15 07/12, CU20 08/12) | 1.2.0 | — | 70 h | Pendiente |
| IT3 | CU22, CU23, CU17 | 22/11 | 13/11 | 09/12 | 09/12 (CU22 08/12, CU23 09/12, CU17 09/12) | 1.3.0 | — | 118 h | Pendiente |
| IT4 | CU08, CU16 | 22/11 | 19/11 | 09/12 | 09/12 (CU08 22/11, CU16 09/12) | 1.4.0 | — | 106 h | Pendiente |
| IT5 | CU21, CU10, CU11, CU02, CU18 | 21/11 | 30/11 | 10/12 | 11/12 (CU02 21/11, CU11 23/11, CU18 25/11, CU10 11/12, CU21 11/12) | 1.5.0 | — | 170 h | Pendiente |
| IT6 | CU09, CU07, CU26 | 22/11 | 04/12 | 10/12 | 11/12 (código de CU07 y CU09 el 22/11; pruebas y diseño de CU09 #120 y CU07 #121, y CU26 #126, el 11/12) | 1.6.0 | v0.2.0 (prevista 11/12) | 117 h | Pendiente |
| IT9 | CU14, CU19, CU27 | — | 10/12 | 11/12 | Pendiente | 1.7.0 (prevista) | — | 117 h | Pendiente |
| IT10 | Pruebas, correcciones, documentación y empaquetado | — | 14/12 | 14/12 | Pendiente | 1.7.x | v1.0.0 (prevista 14/12) | 80 h | Pendiente |

Las filas están ordenadas por fecha real de cierre. IT7 e IT8 se cerraron antes que IT2 a IT6: es la desviación descrita más abajo. Las horas reales las completa cada integrante a partir de sus imputaciones.

### Regularización retrospectiva de CU08 (IT4)

- Implementación original: 22/11/2026, PR #17, versión 1.0.0-SNAPSHOT.
- Finalización de la intervención retrospectiva de análisis, diseño y pruebas: 10/12/2026, PR #102.
- Issues asociadas: #100 (servidor) y #101 (cliente).
- Versiones de los módulos durante la validación: 1.4.0.
- Validación: 777 pruebas superadas, sin fallos, errores ni omisiones.
- Cobertura de líneas: servidor 84,20 % y cliente 80,10 %.
- Documentación de análisis y diseño: [CU08](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU08-prescripciones-diagnosticas.md).
- Diseño de pruebas: [CU08](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/pruebas/CU08-diseno-pruebas.md).

Se conserva la fecha de cierre de IT4 y no se incrementa la versión, al tratarse de una intervención retrospectiva sin modificaciones del código de producción. Las integraciones pendientes con CU15 y CU20 quedan documentadas.
## Responsables
### Actualización retrospectiva de CU02 — 11/12/2026

- **Caso de uso:** CU02 – Gestionar citas del paciente (RF02).
- **Iteración:** IT5.
- **Responsable:** Fernando Gallego López.
- **Implementación original:** 21/11/2026, PR #11, versión 1.0.0-SNAPSHOT.
- **Finalización retrospectiva de análisis, diseño y pruebas:** 11/12/2026.
- **PR de integración:** [#111](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/111).
- **Commit de integración:** `24fd223`.
- **Versión de cliente y servidor:** 1.4.0.
- **Trabajo realizado:** ocho diagramas de análisis y diseño, 80 casos de prueba documentados y 62 nuevas ejecuciones de prueba.
- **Validación:** 846 pruebas superadas, sin fallos ni errores. Cobertura de líneas del 84,54 % en servidor y del 80,29 % en cliente.
- **Revisión humana y CI:** superadas.

Documentación y trazabilidad:

- [Análisis y diseño de CU02](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU02-gestion-citas-paciente.md).
- [Diseño formal de pruebas](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/pruebas/CU02-diseno-pruebas.md).
- [Issue servidor #106](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/106).
- [Issue cliente #107](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/107).
- [Informes de pruebas](Informes-de-pruebas).

Esta intervención completa las actividades retrospectivas de análisis, diseño y pruebas de CU02, sin modificar el código de producción ni incrementar las versiones de los módulos. No supone por sí misma el cierre de IT5.

| **Integrante**                    | **Casos de uso** |
| --------------------------------- | ---------------- |
| Fernando                          | CU02–CU05        |
| Miguel                            | CU06–CU09        |
| Diego                             | CU10–CU13        |
| Ainhoa                            | CU14–CU16        |
| Ernesto                           | CU17–CU19        |
| Javier                            | CU20–CU22        |
| Rubén                             | CU23–CU26        |
| Equipo: responsable por concretar | CU01 y CU27      |

Cada responsable coordina su funcionalidad. Se permite colaborar en implementación, integración y pruebas para equilibrar la carga.

## Esfuerzo y condiciones del calendario

| **Fase**     | **Horas-persona** |
| ------------ | ----------------- |
| Inicio       | 40 h              |
| Elaboración  | 362 h             |
| Construcción | 653 h             |
| Transición   | 80 h              |
| **Total**    | **1.135 h**       |

**Coste estimado:** 1.135 h × 25 €/h = **28.375 €**.

Las horas suman cliente y servidor e incluyen las cinco disciplinas RADIT y la revisión humana del trabajo realizado con IA.

Para sostener el objetivo del 14/12 se propone:

- Disponibilidad de hasta 6 horas por integrante y día laborable, ajustando el reparto según las dependencias y la carga individual.
- Desarrollo simultáneo de tareas independientes.
- Revisión de PR preferentemente el siguiente día laborable.
- Integración y pruebas durante todo el desarrollo.
- Finalización de nuevas funcionalidades el 10/12 y reserva del tramo final para estabilizar el producto.

Se excluyen fines de semana y festivos no laborables. Las fechas de las tablas delimitan periodos; no implican trabajar todos los días comprendidos entre ellas.

El plazo deberá revisarse si la disponibilidad o el avance real no permiten cumplir estas condiciones. No se reducen las horas de pruebas para ajustar la fecha.

## Hitos de entrega

| **Fecha objetivo** | **Resultado**                                                            |
| ------------------ | ------------------------------------------------------------------------ |
| 19/11/2026         | Arquitectura y funcionalidades fundamentales integradas.                 |
| 30/11/2026         | Flujo de acceso, solicitudes, citas y lista de espera integrado.         |
| 04/12/2026         | Seguimientos e interfaces de integración disponibles para pruebas.       |
| 10/12/2026         | Funcionalidades previstas integradas y comienzo de estabilización final. |
| **14/12/2026**     | **Producto validado, documentado y empaquetado para entregar.**          |

Las versiones y etiquetas se asignan solo a incrementos integrados y comprobados, según la regla de versiones de esta página. La versión final prevista del proyecto es la 1.0.0 (cliente y servidor 1.7.x), y no se considera publicada hasta completar la aceptación.

## Issues, integración y seguimiento

Antes de comenzar cada nuevo caso de uso se crearán sus issues con la plantilla de la asignatura. Si afecta a cliente y servidor, se abrirá una issue para cada módulo.

Para los casos ya realizados se documentará retrospectivamente el trabajo existente, sin repetir la implementación.

Cada PR se vinculará con sus issues y se fusionará en develop después de la revisión y las comprobaciones automáticas. Los integrantes actualizarán su copia local tras las fusiones.

Una funcionalidad se considerará integrada cuando comparta los servicios y repositorios correspondientes y supere sus pruebas conjuntas, además de:

mvn -B clean verify

El seguimiento se realizará en el tablero, las issues y las actas. Los ajustes relevantes se registrarán también en DECISIONS.md.

La replanificación no implica que estén resueltas las conexiones pendientes, como la validación de las citas de lista de espera contra horarios y agendas configurados.

---

## Desviaciones respecto a la planificación inicial

Durante las primeras iteraciones del proyecto se produjeron desviaciones respecto a la planificación establecida en el Trabajo Teórico 1 y recogida en la Wiki.

El equipo priorizó la implementación de funcionalidades y la integración del código, desarrollando algunos casos de uso antes de las fechas previstas y dejando otros pendientes de iteraciones anteriores.

Aunque se realizaron pruebas automatizadas y se integraron funcionalidades mediante Pull Requests, no se completó correctamente el cierre de las iteraciones conforme al Proceso Unificado de Desarrollo.

Las principales desviaciones detectadas fueron:

- Desarrollo de casos de uso fuera de las iteraciones previstas.
- Creación tardía de issues y subissues.
- Vinculación incompleta entre tareas, ramas y Pull Requests.
- Ausencia de incrementos de versión de los módulos al finalizar las iteraciones.
- Ausencia de releases correspondientes a los incrementos desarrollados.
- Documentación incompleta de las disciplinas de análisis, diseño y pruebas.
- Seguimiento insuficiente de las horas reales y del estado de las tareas.

Tras la revisión del proyecto realizada por la profesora el 03/12/2026, se propone una regularización del trabajo desarrollado y una replanificación de las actividades pendientes.

Se conservarán las fechas previstas originales y se registrarán las fechas reales respaldadas por evidencias del repositorio. Las entregas no realizadas se identificarán expresamente como tales, sin alterar el historial de desarrollo.

El objetivo de la replanificación (D-027, tabla «Replanificación y seguimiento de iteraciones») es completar los casos de uso pendientes en el orden de iteraciones del plan hasta el 14/12, incorporando los entregables RADIT, las pruebas, el versionado y la trazabilidad correspondientes.

Las decisiones y modificaciones de la planificación se registrarán en las actas de reunión y en DECISIONS.md.

## Incorporación de las actividades de gestión de la calidad

**Fecha:** 04/12/2026.

**Decisión relacionada:** D-026.

**Issue asociada:** #49.

Tras las observaciones de la profesora, se ha actualizado el plan de gestión de la calidad, concretando tres características prioritarias de la ISO/IEC 25010 y sus correspondientes requisitos medibles.

Se propone incorporar las siguientes actividades a la planificación del proyecto:

| **Iteración**    | **Requisito**                       | **Actividad**                                                                     | **Casos de uso afectados** | **Estado** |
| ---------------- | ----------------------------------- | --------------------------------------------------------------------------------- | -------------------------- | ---------- |
| IT7              | RNF-CAL-01                          | Verificar la autenticación y autorización                                         | CU03, CU04, CU12 y CU13    | Pendiente  |
| IT7              | RNF-CAL-02                          | Verificar los escenarios de fallo de comunicación y recuperación                  | CU03 y CU04                | Pendiente  |
| IT7 y siguientes | RNF-CAL-03                          | Comprobar la cobertura mínima del 75 % por módulo y los resultados de las pruebas | Módulos modificados        | Pendiente  |
| IT8              | RNF-CAL-01                          | Verificar los permisos de acceso                                                  | CU05 y CU06                | Pendiente  |
| IT10             | RNF-CAL-01, RNF-CAL-02 y RNF-CAL-03 | Verificación global, regresión y publicación de informes definitivos              | Sistema completo           | Pendiente  |

Los responsables y esfuerzos de estas actividades deberán acordarse por el equipo e incorporarse a la replanificación y al Excel de imputaciones.

Esta actualización no modifica las fechas previstas originales de las iteraciones.

### Trazabilidad

- [Issue #49 — Actualización del plan de gestión de la calidad](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/49).
- [Decisión D-026 en DECISIONS.md](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md).
- [Página de Gestión de la calidad](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/wiki/Gesti%C3%B3n-de-la-calidad).

*Replanificación propuesta: 29/11/2026.*\
*Objetivo de finalización: 14/12/2026.*