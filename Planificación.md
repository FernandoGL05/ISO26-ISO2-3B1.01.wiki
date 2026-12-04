<div align="center">
<pre>
    ◢■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■◣
  ◢╔════════════════════════════════════════════════════════════╗◣
  █║                                                             ║█
  █║               📅  PLANIFICACIÓN DEL PROYECTO  📅            ║█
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

## Fases e iteraciones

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

## Responsables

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

Las versiones y etiquetas se fijarán para los incrementos realmente integrados y comprobados. La versión final prevista es 1.0.0; no se considera publicada hasta completar la aceptación.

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

El objetivo de la replanificación es completar las actividades pendientes de las iteraciones anteriores y preparar el cierre de la IT7 conforme al PUD, incorporando los entregables RADIT, las pruebas, el versionado y la trazabilidad correspondientes.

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