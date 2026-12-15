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
 
## Índice
 
- [Organización y objetivo](#organización-y-objetivo)
- [Fases e iteraciones (plan original)](#fases-e-iteraciones-plan-original)
- [Replanificación y seguimiento de iteraciones (D-027 y D-036)](#replanificación-y-seguimiento-de-iteraciones-d-027-y-d-036)
  - [Notas](#notas)
  - [Trazabilidad](#trazabilidad)
  - [Imputación de horas reales por integrante](#imputación-de-horas-reales-por-integrante)
    - [Ernesto Morales Mora (CU17, CU18, CU09 y CU19)](#ernesto-morales-mora-cu17-cu18-cu09-y-cu19)
    - [Rubén Humanes de Paz (CU14, CU15 y CU16)](#rubén-humanes-de-paz-cu14-cu15-y-cu16)
    - [Diego Calcerrada Romero (CU10, CU11, CU12 y CU13)](#diego-calcerrada-romero-cu10-cu11-cu12-y-cu13)
    - [Ainhoa Mendoza Ruiz (CU23, CU24 y CU25)](#ainhoa-mendoza-ruiz-cu23-cu24-y-cu25)
    - [Miguel Gómez-Carreño Rodríguez-Escalona (CU06, CU07, CU08 y CU09)](#miguel-gómez-carreño-rodríguez-escalona-cu06-cu07-cu08-y-cu09)
    - [Javier Herreros Pinilla (CU20, CU21, CU22, CU27 y regularización de CU01, CU03–CU05)](#javier-herreros-pinilla-cu20-cu21-cu22-cu27-y-regularización-de-cu01-cu03cu05)
    - [Fernando Gallego López (CU01, CU02, CU03, CU04 y CU05)](#fernando-gallego-lópez-cu01-cu02-cu03-cu04-y-cu05)
  - [Regularización retrospectiva de los casos de uso](#regularización-retrospectiva-de-los-casos-de-uso)
- [Esfuerzo y condiciones del calendario](#esfuerzo-y-condiciones-del-calendario)
- [Hitos de entrega](#hitos-de-entrega)
- [Issues, integración y seguimiento](#issues-integración-y-seguimiento)
- [Desviaciones respecto a la planificación inicial](#desviaciones-respecto-a-la-planificación-inicial)
- [Incorporación de las actividades de gestión de la calidad](#incorporación-de-las-actividades-de-gestión-de-la-calidad)
  - [Trazabilidad](#trazabilidad-1)
 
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
 
## Replanificación y seguimiento de iteraciones (D-027 y D-036)
 
Tabla de seguimiento de las iteraciones del proyecto, actualizada a fecha de 15/12/2026.
 
| **Iteración** | **Casos de uso** | **Inicio** | **Fin previsto (original)** | **Fin previsto (replanificado)** | **Fin real** | **Versión del módulo (cliente y servidor)** | **Release** | **Horas previstas** | **Horas imputadas (estimación retrospectiva)** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| IT0 | Estructura Maven y entorno | 22/10 | 27/10 | — | 23/10 | 1.0.0-SNAPSHOT | — | 40 h | Sin imputación separada |
| IT1 | CU01, CU24 | 19/11 | 03/11 | — | 04/12 | 1.0.0-SNAPSHOT (integración inicial) → [1.1.0 (línea base)](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) | [v0.1.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) (04/12) | 68 h | 57 h |
| IT2 | CU15, CU20 | 03/12 | 06/11 | 07/12 | 08/12 | [1.2.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/59) | — | 70 h | 51 h |
| IT3 | CU22, CU23, CU17 | 22/11 | 13/11 | 09/12 | 09/12 | [1.3.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/96) | — | 118 h | 84 h |
| IT4 | CU08, CU16 | 22/11 | 19/11 | 09/12 | 09/12 | [1.4.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/99) | — | 106 h | 76 h |
| IT5 | CU21, CU10, CU11, CU02, CU18 | 21/11 | 30/11 | 10/12 | 11/12 | [1.5.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/60) | — | 170 h | 130 h |
| IT6 | CU09, CU07, CU26 | 22/11 | 04/12 | 10/12 | 11/12 | [1.6.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/126) | [v0.2.0 (11/12)](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.2.0) | 117 h | 63 h (sin CU26; CU09 por conciliar) |
| IT7 | CU03, CU04, CU12, CU13 | 21/11 | 09/12 | — | 23/11 | 1.0.0-SNAPSHOT (integración inicial) → [1.1.0 (línea base)](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) | [v0.1.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) (04/12) | 168 h | 100 h + parte de 18 h compartidas |
| IT8 | CU05, CU06, CU25 | 21/11 | 09/12 | — | 04/12 | 1.0.0-SNAPSHOT (integración inicial) → [1.1.0 (línea base)](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) | [v0.1.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) (04/12) | 81 h | 55 h + parte de 18 h compartidas |
| IT9 | CU14, CU19, CU27 | — | 10/12 | 11/12 | 13/12 | [1.7.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/146) | — | 117 h | 89 h |
| IT10 | Pruebas, correcciones, documentación y empaquetado | — | 14/12 | 14/12 | Release publicada (13/12) | [1.7.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/148) | [v1.0.0 (13/12)](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v1.0.0) | 80 h | Sin imputación separada |
| Línea base | Funcionalidades integradas hasta el 04/12 | 04/12 | — | — | 04/12 | [1.1.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) | [v0.1.0 (04/12)](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) | — | — |
| **Total** | | | | | | | | **1.135 h** | **723 h estimadas (705 h asignadas + 18 h compartidas IT7/IT8)** |
 
### Notas

- Las fechas previstas originales se mantienen como registro histórico de la planificación inicial.
- Las fechas reales de cierre corresponden a la integración de los casos de uso y al cierre registrado de cada iteración.
- Las iteraciones IT7 e IT8 se integraron antes que otras iteraciones anteriores, lo que constituye una desviación respecto a la planificación inicial.
- Las intervenciones retrospectivas de análisis, diseño y pruebas no modifican las fechas históricas de cierre ni las versiones de los módulos.
- La IT5 se cerró el 11/12/2026 mediante la [PR #60](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/60), estableciendo las versiones de cliente y servidor en `1.5.0`.
- Tras el cierre de IT5, la [PR #117](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/117) estableció las versiones de cliente y servidor en `1.6.0-SNAPSHOT`, iniciando el ciclo de desarrollo correspondiente a IT6.
- Según la decisión D-036, las versiones de los módulos mantienen el sufijo `-SNAPSHOT` mientras la iteración está abierta. Dicho sufijo se elimina al cerrar la iteración.
- Las versiones del proyecto y las versiones de los módulos son independientes.
- La release [v0.1.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0) fue publicada el 04/12/2026, la release [v0.2.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.2.0) el 11/12/2026 y la release final [v1.0.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v1.0.0) el 13/12/2026.
- Las horas imputadas son estimaciones retrospectivas. Se presentan las sumas por iteración del caso de uso, no por fecha efectiva de ejecución. Las actividades retrospectivas se incluyen en el CU de origen; las tareas generales de IT0 e IT10 no tienen imputación separada. No equivale a afirmar que costaron cero horas.
- De las 723 h presentadas, 705 h tienen iteración identificada y 18 h de Javier abarcan conjuntamente CU03/CU04 (IT7) y CU05 (IT8). Estas 18 h se contabilizan una sola vez en el total y quedan por distribuir.
- Las horas de CU26 no figuran en las imputaciones; CU09 requiere conciliación de las aportaciones de Miguel y Ernesto. No se asignan horas nuevas sin confirmación de los responsables.
- Las fechas previstas incumplidas deberán revisarse y acordarse en las correspondientes actas de reunión.
- La IT6 se cerró el 11/12/2026 mediante la [PR #126](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/126), correspondiente al CU26, estableciendo las versiones de cliente y servidor en `1.6.0`, conforme a las decisiones D-036 y D-038.
- La release v0.2.0 se publicó el 11/12/2026 tras el cierre de IT6 mediante la [PR #128](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/128) de `release/0.2.0` a `main`, con la etiqueta `v0.2.0` y su correspondiente Release en GitHub. El proyecto quedó en `0.2.0` y los módulos en `1.6.0`. La [PR #129](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/129) integró la release de vuelta en `develop`.
- Tras la release, la [PR #130](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/130) estableció el proyecto en `1.0.0-SNAPSHOT` y los módulos en `1.7.0-SNAPSHOT`, iniciando el ciclo de desarrollo correspondiente a IT9, conforme a la decisión D-036.
- La IT9 se cerró el 13/12/2026 mediante la [PR #146](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/146), correspondiente al CU27 (D-041), estableciendo las versiones de cliente y servidor en `1.7.0`.
- El 13/12/2026 se completaron en la rama `docs/cu01-cu03-cu04-cu05-documentacion-y-pruebas` la documentación con diagramas, los diseños formales de pruebas y las pruebas parametrizadas retrospectivas de CU01, CU03, CU04 y CU05.
- El 13/12/2026 se integró la rama `release/1.0.0` en `main` mediante la [PR #148](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/148), estableciendo el proyecto raíz en `1.0.0` y los módulos cliente y servidor en `1.7.0`. Se publicó la etiqueta `v1.0.0` y su correspondiente [Release final en GitHub](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v1.0.0). Posteriormente, la [PR #149](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/149) integró la release de vuelta en `develop`.
- La validación de la release final mediante `mvn -B clean verify` obtuvo 1.604 pruebas superadas: 1.398 en servidor y 206 en cliente, sin fallos, errores ni omisiones. La cobertura de líneas fue del 86,28 % en servidor y del 82,57 % en cliente, superando ambos módulos el umbral obligatorio del 75 %.
- Las fechas de cierre de las iteraciones reflejan el cierre histórico de integración y versionado. Las actividades retrospectivas se registran por separado y no implican que todas las disciplinas estuvieran completas en la fecha original.
- La columna «Inicio» representa la fecha real registrada de comienzo de los trabajos de la iteración, no la fecha prevista del plan original. IT1 comenzó el 19/11 frente a su fin previsto del 03/11, e IT2 el 03/12 frente al 06/11. Son desviaciones del plan, no errores de fecha: el desarrollo no respetó el orden inicial del PUD, según D-027.
- En IT1, IT7 e IT8 se distingue la versión existente al integrar inicialmente los CU (`1.0.0-SNAPSHOT`) de la versión con la que se publicaron por primera vez (`1.1.0`, release v0.1.0), de acuerdo con D-027.
- Las releases v0.1.0 (04/12) y v0.2.0 (11/12) no coincidieron con los cierres completos de Elaboración y Construcción: la primera precedió al cierre de IT4 (09/12) y la segunda se publicó tras IT6, antes del cierre de IT9 (13/12). La v1.0.0 se publicó el 13/12 durante Transición. Se conserva este historial como desviación de la planificación de entregas por fases; véanse D-027 y las PR #53, #128 y #148.
- Los enlaces de la columna «Versión del módulo» permiten consultar las evidencias del establecimiento de las versiones correspondientes.
- Los enlaces de la columna «Release» permiten acceder directamente a las entregas publicadas en GitHub.
- Las desviaciones respecto a las fechas replanificadas se documentarán en las actas de reunión y en [DECISIONS.md](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md).
 
### Trazabilidad
 
- [DECISIONS.md — Decisiones D-027 y D-036](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md)
- [PR #59 — Cierre de IT2](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/59)
- [PR #96 — Cierre de IT3](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/96)
- [PR #99 — Cierre de IT4](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/99)
- [PR #60 — Cierre de IT5](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/60)
- [PR #117 — Apertura de IT6](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/117)
- [Releases del proyecto](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases)
- [PR #126 — Cierre de IT6](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/126)
- [PR #128 — Release v0.2.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/128)
- [Release v0.2.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.2.0)
- [PR #130 — Apertura de IT9](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/130)
- [PR #146 — CU27 y cierre de IT9 (1.7.0)](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/146)
- [Rama release/1.0.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/tree/release/1.0.0)
- [Release v0.1.0 — Primera entrega y línea base](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v0.1.0)
- [PR #148 — Integración de la release final v1.0.0 en main](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/148)
- [PR #149 — Integración de la release final en develop](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/149)
- [Release v1.0.0 — Entrega final del proyecto](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v1.0.0)
 
---
 
### Imputación de horas reales por integrante
 
Las imputaciones individuales se recogen por caso de uso y disciplina RADIT. Se trata de estimaciones retrospectivas, no de registros diarios de dedicación. La tabla anterior recoge los subtotales disponibles y distingue las horas compartidas y las actividades sin imputación separada.
 
#### Ernesto Morales Mora (CU17, CU18, CU09, CU19 y CU26)
 
| Caso de uso | Iteración | Horas previstas del CU | Requisitos | Análisis | Diseño | Implementación | Pruebas | **Horas imputadas** |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CU17 · Agendas diarias | IT3 | 39 h (118 h / 3 CU) | 2 | 4 | 6 | 10 | 6 | **28 h** |
| CU18 · Lista de espera | IT5 | 34 h (170 h / 5 CU) | 2 | 4 | 5 | 9 | 5 | **25 h** |
| CU09 · Necesidad de citas de seguimiento | IT6 | 39 h (117 h / 3 CU) | 2 | 4 | 5 | 10 | 6 | **27 h** |
| CU19 · Informes operativos | IT9 | 39 h (117 h / 3 CU) | 2 | 5 | 6 | 11 | 6 | **30 h** |
| CU26 · Configurar integraciones hospitalarias (compartido con Ainhoa; [PR #126](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/126), publicada por Ernesto) | IT6 | 19,5 h (mitad de las 39 h previstas para el CU) | 1 | 2 | 3 | 5 | 3 | **14 h** |
| **Total** | | **170,5 h** | **9** | **19** | **25** | **45** | **26** | **124 h** |
 
Notas:
 
- Las horas son una **estimación**. No hubo registro diario, así que se reconstruyen a partir de la planificación. Primero se calculan las horas previstas de cada caso de uso, repartiendo las de su iteración a partes iguales entre sus casos de uso. Después se ajustan a la baja, unas 110 h frente a las 151 h previstas (un 27 % menos), porque el trabajo se hizo con asistencia de IA y aprovechó servicios y repositorios que ya existían. Por último, cada caso de uso se reparte entre las cinco disciplinas, con un peso aproximado del 8 % en requisitos, 15 % en análisis, 20 % en diseño, 37 % en implementación y 20 % en pruebas.
- Cada caso de uso incluye su trabajo retrospectivo de análisis, diseño y pruebas: CU17 en la PR #103; CU18 en las PR #82 y #114; CU09 en la PR #120. El CU19 se hizo completo en la PR #142 (servidor, cliente, documentación con 4 diagramas, diseño formal de pruebas y 20 de 20 mutaciones detectadas).
- No se incluyen las horas de la parte de testing del Hito II ni las de revisión de PR de otros integrantes.
- Las sumas de las imputaciones presentadas figuran en la tabla de seguimiento; las aportaciones compartidas se conciliarán antes de considerarlas definitivas.
 
#### Rubén Humanes de Paz (CU14, CU15 y CU16)
 
| Caso de uso | Iteración | Horas previstas del CU | Requisitos | Análisis | Diseño | Implementación | Pruebas | **Horas imputadas** |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CU15 · Gestión de pacientes | IT2 | 35 h (70 h / 2 CU) | 2 | 4 | 5 | 9 | 5 | **25 h** |
| CU16 · Gestión administrativa de citas | IT4 | 53 h (106 h / 2 CU) | 3 | 6 | 8 | 14 | 7 | **38 h** |
| CU14 · Consultar estadísticas de solicitudes | IT9 | 39 h (117 h / 3 CU) | 2 | 5 | 6 | 11 | 6 | **30 h** |
| **Total** | | **127 h** | **7** | **15** | **19** | **34** | **18** | **93 h** |
 
Notas:
 
- Las horas son una **estimación**. No hubo registro diario, así que se reconstruyen a partir de la planificación. Primero se calculan las horas previstas de cada caso de uso, repartiendo las de su iteración a partes iguales entre sus casos de uso. Después se ajustan a la baja, unas 93 h frente a las 127 h previstas (un 27 % menos), porque el trabajo se hizo con asistencia de IA y aprovechó servicios y repositorios que ya existían. Por último, cada caso de uso se reparte entre las cinco disciplinas, con un peso aproximado del 8 % en requisitos, 15 % en análisis, 20 % en diseño, 37 % en implementación y 20 % en pruebas.
- Cada caso de uso incluye su trabajo retrospectivo de análisis, diseño y pruebas: CU15 en las PR #131 (diagramas) y #132 (diseño de pruebas y pruebas parametrizadas), con la implementación en la PR #48; CU16 en las PR #99 (implementación, diseño de pruebas y pruebas parametrizadas), #108 (integración con horarios y bloqueos) y #125 (diagramas). El CU14 se hizo completo en las PR #135 (servidor, cliente y documentación), #136 (diseño formal de pruebas, 23 casos parametrizados y 11 de 12 mutaciones detectadas) y #143 (diagramas).
- La comprobación con mutaciones solo se realizó en CU14; no se hizo en CU15 ni en CU16.
- No se incluyen las horas de la parte de testing del Hito II ni las de revisión de PR de otros integrantes.
- Las sumas de las imputaciones presentadas figuran en la tabla de seguimiento; las aportaciones compartidas se conciliarán antes de considerarlas definitivas.
 
#### Diego Calcerrada Romero (CU10, CU11, CU12 y CU13)
 
| Caso de uso | Iteración | Horas previstas del CU | Requisitos | Análisis | Diseño | Implementación | Pruebas | **Horas imputadas** |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CU10 · Consultar y gestionar solicitudes | IT5 | 34 h (170 h / 5 CU) | 2 | 4 | 5 | 9 | 5 | **25 h** |
| CU11 · Disponibilidad de agendas | IT5 | 34 h (170 h / 5 CU) | 2 | 4 | 5 | 9 | 5 | **25 h** |
| CU12 · Informes e imágenes de pruebas | IT7 | 42 h (168 h / 4 CU) | 2 | 5 | 6 | 11 | 6 | **30 h** |
| CU13 · Realización de pruebas | IT7 | 42 h (168 h / 4 CU) | 2 | 5 | 6 | 11 | 6 | **30 h** |
| **Total** | | **152 h** | **8** | **18** | **22** | **40** | **22** | **110 h** |
 
Notas:
 
- Las horas son una **estimación**. No hubo registro diario, así que se reconstruyen a partir de la planificación. Primero se calculan las horas previstas de cada caso de uso, repartiendo las de su iteración a partes iguales entre sus casos de uso. Después se ajustan a la baja, unas 110 h frente a las 152 h previstas (un 28 % menos), porque el trabajo se hizo con asistencia de IA y aprovechó servicios y repositorios que ya existían. Por último, cada caso de uso se reparte entre las cinco disciplinas, con un peso aproximado del 8 % en requisitos, 15 % en análisis, 20 % en diseño, 37 % en implementación y 20 % en pruebas.
- El CU10 se completó en la PR #105 (servidor, cliente, pruebas parametrizadas, diseño de pruebas y análisis y diseño con diagramas).
- CU11, CU12 y CU13 se implementaron inicialmente en la PR #23, con la corrección de la numeración en la PR #46. Su trabajo retrospectivo está en las PR #112 (diagramas y diseño de pruebas) y #127 (pruebas parametrizadas).


#### Ainhoa Mendoza Ruiz (CU23, CU24 y CU25)

| Caso de uso | Iteración | Horas previstas del CU | Requisitos | Análisis | Diseño | Implementación | Pruebas | **Horas imputadas** |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CU24 · Gestión de roles y permisos | IT1 | 34 h (68 h / 2 CU) | 2 | 4 | 5 | 9 | 5 | **25 h** |
| CU23 · Configurar políticas de citación | IT3 | 39 h (118 h / 3 CU) | 2 | 4 | 6 | 10 | 6 | **28 h** |
| CU25 · Auditoría de actividades y accesos | IT8 | 27 h (81 h / 3 CU) | 2 | 3 | 4 | 7 | 4 | **20 h** |
| CU26 · Configurar integraciones hospitalarias (compartido con Ernesto; [PR #126](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/126), publicada por él) | IT6 | 19,5 h (mitad de las 39 h previstas para el CU) | 1 | 2 | 3 | 5 | 3 | **14 h** |
| **Total** | | **119,5 h** | **7** | **13** | **18** | **31** | **18** | **87 h** |

Notas:

- Las horas son una **estimación**: se repartieron las horas previstas de cada iteración entre sus casos de uso y se redujeron aproximadamente un 27 %. 
- Se incluye el trabajo retrospectivo de análisis, diseño y pruebas de CU23, CU24 y CU25 documentado en la PR #124.
---

#### Miguel Gómez-Carreño Rodríguez-Escalona (CU06, CU07, CU08 y CU09)

| **Caso de uso** | **Iteración** | **Horas previstas del CU** | **Requisitos** | **Análisis** | **Diseño** | **Implementación** | **Pruebas** | **Horas imputadas** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CU06 · Encuestas de satisfacción | IT8 | 27 h (81 h / 3 CU) | 2 | 3 | 4 | 7 | 4 | **20 h** |
| CU07 · Consultar seguimientos y revisiones | IT6 | 39 h (117 h / 3 CU) | 1 | 2 | 2 | 10 | 3 | **18 h** |
| CU08 · Prescripciones diagnósticas | IT4 | 53 h (106 h / 2 CU) | 3 | 6 | 8 | 14 | 7 | **38 h** |
| CU09 · Necesidad de citas de seguimiento | IT6 | 39 h (117 h / 3 CU) | 1 | 2 | 2 | 10 | 3 | **18 h** |
| **Total** | | **158 h** | **7** | **13** | **16** | **41** | **17** | **94 h** |

Notas:

- Las horas son una **estimación retrospectiva**, ya que no se realizó un registro diario de todas las actividades. Las horas previstas se han calculado repartiendo las horas de cada iteración entre sus casos de uso.
- La estimación tiene en cuenta el uso de herramientas de inteligencia artificial, como GitHub Copilot y ChatGPT, el aprovechamiento de componentes existentes y la colaboración entre los integrantes del equipo.
- El CU06 se implementó inicialmente en la PR #15. Posteriormente, en la PR #139, se completaron los diagramas de análisis y diseño, el diseño formal de 90 casos de prueba y 74 nuevas ejecuciones de pruebas de cliente y servidor.
- El CU07 se implementó inicialmente en la PR #16. Su regularización retrospectiva de análisis, diseño y pruebas fue realizada por Ernesto en la PR #121.
- El CU08 incluye las actividades retrospectivas de análisis, diseño y pruebas parametrizadas realizadas en la PR #102, así como la ampliación de los diagramas en la PR #104.
- El CU09 se implementó inicialmente en la PR #19. Su regularización retrospectiva fue realizada por Ernesto en la PR #120.
- Las horas imputadas a CU07 y CU09 corresponden exclusivamente a mi aportación personal. Deberán conciliarse con las imputaciones de los demás integrantes para evitar duplicidades.
- No se incluyen las horas correspondientes a la parte de testing del Hito II, la revisión de PR de otros integrantes ni las actividades generales de actualización de la wiki y planificación.

#### Javier Herreros Pinilla (CU20, CU21, CU22, CU27 y regularización de CU01, CU03–CU05)

| Caso de uso | Iteración | Horas previstas del CU | Requisitos | Análisis | Diseño | Implementación | Pruebas | **Horas imputadas** |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CU20 · Configurar tipos de prueba | IT2 | 35 h (70 h / 2 CU) | 2 | 4 | 5 | 10 | 5 | **26 h** |
| CU22 · Configurar horarios | IT3 | 39 h (118 h / 3 CU) | 2 | 4 | 6 | 10 | 6 | **28 h** |
| CU21 · Configurar protocolos | IT5 | 34 h (170 h / 5 CU) | 2 | 4 | 5 | 9 | 5 | **25 h** |
| CU27 · Generar estadísticas globales y reportes de uso | IT9 | 39 h (117 h / 3 CU) | 2 | 5 | 6 | 10 | 6 | **29 h** |
| CU01 · Iniciar sesión (solo regularización: diagramas y pruebas) | IT1 | — | 0 | 2 | 2 | 0 | 4 | **8 h** |
| CU03, CU04 y CU05 (solo regularización: docs, diagramas y pruebas) | IT7 / IT8 | — | 0 | 4 | 5 | 0 | 9 | **18 h** |
| **Total** | | **147 h** (CU completos) | **8** | **23** | **29** | **39** | **35** | **134 h** |

Notas:

- Las horas son una **estimación retrospectiva** siguiendo el criterio común del equipo: para los casos de uso completos (CU20, CU21, CU22 y CU27) se parte de las horas previstas de su iteración repartidas entre sus casos de uso (147 h) y se ajustan aproximadamente un 27 % a la baja (108 h) gracias al apoyo de IA, la reutilización de repositorios/servicios existentes y la base arquitectónica común; se añaden 26 h estimadas de regularización retrospectiva de CU01, CU03, CU04 y CU05.
- Incluye los desarrollos, cierres de iteración y regularización en las PR #59 (CU20, cierre de IT2 en 1.2.0), #61 (CU22), #110 (diagramas de CU20 y CU22), #60 (CU21, cierre de IT5 en 1.5.0), #146 (CU27, cierre de IT9 en 1.7.0) y la rama `docs/cu01-cu03-cu04-cu05-documentacion-y-pruebas`.
- Las horas imputadas a CU01, CU03, CU04 y CU05 corresponden únicamente a las tareas de regularización retrospectiva (diagramas Mermaid, diseño formal de pruebas y pruebas parametrizadas) realizadas en IT10, sin solaparse con la implementación original de sus responsables.
- No se incluyen las horas dedicadas a la parte de testing del Hito II, revisión de PR de otros compañeros, publicación de la release `v1.0.0` ni actualizaciones generales de la wiki.
- Las sumas de las imputaciones presentadas figuran en la tabla de seguimiento; las aportaciones compartidas se conciliarán antes de considerarlas definitivas.
 
#### Fernando Gallego López (CU01, CU02, CU03, CU04 y CU05)

| Caso de uso | Iteración | Horas previstas del CU | Requisitos | Análisis | Diseño | Implementación | Pruebas | **Horas imputadas** |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CU01 · Inicio de sesión e integración | IT1 | 34 h (68 h / 2 CU) | 2 | 4 | 5 | 9 | 4 | **24 h** |
| CU02 · Gestión de citas del paciente | IT5 | 34 h (170 h / 5 CU) | 2 | 5 | 6 | 10 | 7 | **30 h** |
| CU03 · Notificaciones y recordatorios | IT7 | 42 h (168 h / 4 CU) | 1 | 2 | 3 | 10 | 4 | **20 h** |
| CU04 · Historial de pruebas | IT7 | 42 h (168 h / 4 CU) | 1 | 2 | 3 | 10 | 4 | **20 h** |
| CU05 · Comunicación de incidencias | IT8 | 27 h (81 h / 3 CU) | 1 | 2 | 2 | 7 | 3 | **15 h** |
| **Total** | | **179 h** | **7** | **15** | **19** | **46** | **22** | **109 h** |

Notas:

- Las horas son una **estimación retrospectiva provisional**, pendiente de confirmación por el integrante. Las horas previstas se han calculado repartiendo las horas de cada iteración entre sus casos de uso.
- La propuesta de imputación tiene en cuenta el apoyo de herramientas de inteligencia artificial, la reutilización de componentes y la colaboración entre los integrantes del equipo.
- El CU01 se integró mediante la [PR #28](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/28), incluyendo autenticación, gestión de sesiones, autorización, integración cliente-servidor y pruebas conjuntas.
- El CU02 se implementó inicialmente mediante la [PR #11](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/11). Posteriormente, mediante la [PR #111](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/111), se completaron ocho diagramas de análisis y diseño, el diseño formal de 80 casos de prueba y 62 nuevas ejecuciones de pruebas.
- Los CU03, CU04 y CU05 se implementaron inicialmente mediante las [PR #12](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/12), [PR #13](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/13) y [PR #14](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/14), respectivamente.
- La regularización retrospectiva de CU01, CU03, CU04 y CU05 fue realizada por Javier mediante la [PR #147](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/147). Esta tabla estima únicamente la aportación personal de Fernando, sin incluir ese trabajo retrospectivo de Javier.
- También se ha participado en la gestión de la calidad mediante la [PR #90](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/90), activando el control obligatorio de cobertura mínima del 75 % de JaCoCo.
- Las horas previstas corresponden al esfuerzo completo de cada CU y no deben contabilizarse dos veces cuando existe colaboración entre integrantes.
- No se incluyen las horas de la parte de testing del Hito II, las revisiones de PR de otros integrantes ni las actividades generales de gestión, calidad y preparación de la entrega.

### Consolidación de las imputaciones del equipo

**Total provisional de las siete imputaciones individuales: 723 h**, frente a las 1.135 h previstas. Se trata de las horas estimadas presentadas, no de un registro completo de todas las actividades del proyecto. Las 705 h asignadas a una iteración y las 18 h compartidas de IT7/IT8 suman 723 h; no se duplican estas últimas al calcular el total.

| Actividad compartida o sin imputación | Estado de conciliación |
| --- | --- |
| CU09 (IT6) | Miguel declara 18 h y Ernesto 27 h. La implementación inicial se integró por Miguel ([PR #19](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/19)) y Ernesto realizó la regularización retrospectiva ([PR #120](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/120)). Las 45 h conjuntas solo serán válidas si corresponden a dedicaciones personales distintas; debe confirmarse especialmente el alcance de las horas de implementación declaradas por Ernesto. No se elimina ninguna aportación sin confirmación. |
| CU26 (IT6) | Implementación integrada en [PR #126](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/126), con issues #122 y #123; Ernesto menciona colaboración con Ainhoa. No consta un desglose de horas de CU26 en las imputaciones presentadas. Deben declarar sus respectivas horas o justificar si estaban incluidas en otra actividad, sin duplicarlas. |
| CU03, CU04 y CU05 (IT7/IT8) | Javier declara 18 h conjuntas de regularización. Falta distribuirlas entre IT7 e IT8; se incluyen una sola vez en las 723 h. |
| Actividades generales IT0/IT10 | No se han imputado por separado las horas de entorno, coordinación, revisión, publicación de releases o empaquetado. Las regularizaciones se han asignado al CU de origen. |

Las cifras se actualizarán únicamente con las estimaciones confirmadas por los responsables.

### Regularización retrospectiva de los casos de uso
 
Como consecuencia de las desviaciones respecto a la planificación inicial y de las indicaciones de la profesora, se han realizado intervenciones retrospectivas para completar las disciplinas de análisis, diseño y pruebas de los casos de uso previamente integrados.
 
| Caso de uso | Iteración | Fecha | Trabajo realizado | Evidencia |
| --- | --- | --- | --- | --- |
| CU18 | IT5 | 08/12 | Diseño de pruebas y pruebas parametrizadas | [PR #82](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/82) |
| CU08 | IT4 | 10/12 | Análisis, diseño y pruebas parametrizadas | [PR #102](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/102) |
| CU17 | IT3 | 10/12 | Diagramas de análisis y diseño | [PR #103](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/103) |
| CU08 | IT4 | 10/12 | Ampliación de diagramas de análisis y diseño | [PR #104](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/104) |
| CU16 | IT4 | 10/12 | Corrección e integración con horarios y bloqueos | [PR #108](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/108) |
| CU20, CU22 | IT2, IT3 | 11/12 | Diagramas de análisis y diseño | [PR #110](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/110) |
| CU02 | IT5 | 11/12 | Análisis, diseño y pruebas parametrizadas | [PR #111](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/111) |
| CU11, CU12, CU13 | IT5, IT7 | 11/12 | Documentación de análisis, diseño y pruebas | [PR #112](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/112) |
| CU18 | IT5 | 11/12 | Diagramas de análisis y diseño | [PR #114](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/114) |
| CU09 | IT6 | 11/12 | Análisis, diseño y pruebas parametrizadas | [PR #120](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/120) |
| CU07 | IT6 | 11/12 | Análisis, diseño y pruebas parametrizadas | [PR #121](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/121) |
| CU23, CU24, CU25 | IT3, IT1, IT8 | 11/12 | Documentación y pruebas | [PR #124](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/124) |
| CU16 | IT4 | 11/12 | Ampliación de diagramas de análisis y diseño | [PR #125](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/125) |
| CU11, CU12, CU13 | IT5, IT7 | 11/12 | Incorporación de pruebas parametrizadas | [PR #127](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/127) |
| CU06 | IT8 | 13/12 | Análisis, diseño, diseño formal de pruebas y pruebas parametrizadas de cliente y servidor | [PR #139](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/139) |
| CU01, CU03, CU04, CU05 | IT1, IT7, IT8 | 13/12 | Diagramas de CU01; análisis, diseño, diseño formal de pruebas y pruebas parametrizadas de CU01, CU03, CU04 y CU05 | [PR #147](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/147) |
 
Las intervenciones retrospectivas se registran de forma independiente de las fechas históricas de integración de las iteraciones.
 
Los cambios exclusivamente documentales y de pruebas no incrementan las versiones de los módulos. Las correcciones funcionales se gestionan conforme a la política de versionado del proyecto.
 
Las horas estimadas de estas actividades se recogen en las imputaciones individuales por caso de uso y disciplina RADIT; se conserva la fecha efectiva de cada intervención en la tabla anterior.
 
La documentación detallada y los resultados de las pruebas se encuentran en los documentos de cada caso de uso, las issues asociadas, las Pull Requests y la página de Informes de pruebas.
 
Esta tabla se actualizará conforme se integren nuevas intervenciones retrospectivas.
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
| Javier                            | CU01 y CU27      |
 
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
 
Las versiones y etiquetas se asignan únicamente a incrementos integrados y comprobados. La versión final del proyecto, [v1.0.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v1.0.0), fue publicada el 13/12/2026, con las versiones de cliente y servidor en `1.7.0`.
 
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
 
**Fecha de incorporación:** 04/12/2026.

**Última actualización:** 15/12/2026.
 
**Decisión relacionada:** D-026.
 
**Issue asociada:** #49.
 
Tras las observaciones de la profesora, se ha actualizado el plan de gestión de la calidad, concretando tres características prioritarias de la ISO/IEC 25010 y sus correspondientes requisitos medibles.
 
La siguiente tabla recoge las actividades de gestión de la calidad incorporadas a la planificación del proyecto y su estado de verificación tras la publicación de la release final v1.0.0:
 
| **Iteración** | **Requisito** | **Actividad** | **Casos de uso afectados** | **Estado** |
| --- | --- | --- | --- | --- |
| IT7 | RNF-CAL-01 | Verificar la autenticación y autorización | CU03, CU04, CU12 y CU13 | 🟢 Verificado mediante pruebas de autenticación, roles, sesiones y permisos de acceso. |
| IT7 | RNF-CAL-02 | Verificar los escenarios de fallo de comunicación y recuperación | CU03 y CU04 | 🟢 Verificado: conexión rechazada y HTTP 500/503 con recuperación posterior, 6 de 6 escenarios superados ([PR #151](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/151)). |
| IT7 y siguientes | RNF-CAL-03 | Comprobar la cobertura mínima del 75 % por módulo y los resultados de las pruebas | Módulos modificados | 🟢 Verificado. Cobertura final del 86,28 % en servidor y del 82,57 % en cliente. |
| IT8 | RNF-CAL-01 | Verificar los permisos de acceso | CU05 y CU06 | 🟢 Verificado mediante pruebas de autenticación, autorización y aislamiento de datos entre pacientes. |
| IT10 | RNF-CAL-01, RNF-CAL-02 y RNF-CAL-03 | Verificación global, regresión y publicación de informes definitivos | Sistema completo | 🟢 Completado: 1.604 pruebas en la `v1.0.0` y 1.610 con el [PR #151](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/151), sin fallos ni errores. Los tres requisitos de calidad quedan verificados. |
 
Las actividades de gestión de la calidad se han incorporado progresivamente al desarrollo del proyecto, mediante pruebas unitarias, parametrizadas, de integración y regresión.

La decisión D-030 estableció como obligatorio el cumplimiento de una cobertura mínima de líneas del 75 % en cada módulo mediante JaCoCo, impidiendo la integración de cambios que no superasen dicho umbral.

La validación de la release final v1.0.0, publicada el 13/12/2026, obtuvo los siguientes resultados:

- **Pruebas del servidor:** 1.398 superadas.
- **Pruebas del cliente:** 206 superadas.
- **Total:** 1.604 pruebas superadas.
- **Fallos, errores y omisiones:** 0.
- **Cobertura del servidor:** 86,28 %.
- **Cobertura del cliente:** 82,57 %.
- **Resultado de Maven:** BUILD SUCCESS.

Las actividades verificadas cuentan con evidencias en el repositorio. Los aspectos cuya validación no está completamente acreditada se mantienen como parcialmente verificados.

Estas actuaciones no modifican las fechas previstas originales de las iteraciones.
 
### Trazabilidad

- [Issue #49 — Actualización del plan de gestión de la calidad](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/49).
- [Issue #86 — Control obligatorio de cobertura](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/86).
- [PR #90 — Activación del control obligatorio de JaCoCo](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/90).
- [Decisiones D-026 y D-030 en DECISIONS.md](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md).
- [Página de Gestión de la calidad](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/wiki/Gesti%C3%B3n-de-la-calidad).
- [Informes de pruebas](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/wiki/Informes-de-pruebas).
- [Diseños formales de pruebas](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/tree/v1.0.0/docs/pruebas).
- [PR #148 — Integración de la release final](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/148).
- [Release v1.0.0 — Resultados finales de las pruebas y cobertura](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v1.0.0).
 
*Replanificación propuesta: 29/11/2026.*\
*Objetivo de finalización: 14/12/2026.*