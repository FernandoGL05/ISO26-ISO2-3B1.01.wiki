## 1. Objetivo y alcance

La gestión de la calidad del sistema de radiodiagnóstico del grupo B101 se basa en el modelo ISO/IEC 25010 y en el Trabajo Teórico 1. Para concretar su aplicación se seleccionan tres características prioritarias: seguridad, fiabilidad y mantenibilidad.

Se mantienen las demás características del trabajo teórico como referencias generales. Los siguientes requisitos no funcionales (RNF-CAL) constituyen los objetivos de calidad que se propone incorporar a la planificación y verificar mediante pruebas y evidencias.

## 2. Características y subcaracterísticas seleccionadas

| Característica | Subcaracterística | Justificación en el sistema sanitario |
|---|---|---|
| Seguridad | Confidencialidad | Las notificaciones, citas y datos de pruebas médicas deben estar protegidos frente al acceso de personas no autorizadas. |
| Fiabilidad | Tolerancia a fallos | Un fallo temporal de comunicación no debe provocar que el paciente reciba información falsa ni impedir que vuelva a consultar sus datos cuando se recupere el servicio. |
| Mantenibilidad | Capacidad de ser probado (testabilidad) | Las modificaciones del software sanitario deben poder verificarse mediante pruebas repetibles para reducir el riesgo de regresiones. |

## 3. Requisitos de calidad medibles y verificación

| Identificador | Característica y subcaracterística | RF/CU relacionados | Requisito no funcional medible | Verificación objetiva y criterio de aceptación |
|---|---|---|---|---|
| RNF-CAL-01 | Seguridad — Confidencialidad | RF03/CU03, RF04/CU04, RF05/CU05, RF06/CU06 y resto de operaciones protegidas | El 100 % de las operaciones protegidas debe validar la sesión, el rol y, cuando corresponda, la propiedad del recurso. Ninguna petición no autorizada debe revelar datos protegidos ni modificar recursos. | Inventario de operaciones y matriz de autorización. Pruebas JUnit de acceso permitido, ausencia o invalidez de sesión, rol incorrecto y acceso a recursos ajenos. El 100 % de los casos diseñados debe producir la respuesta esperada y ningún acceso indebido debe tener éxito. |
| RNF-CAL-02 | Fiabilidad — Tolerancia a fallos | RF03/CU03 y RF04/CU04 | En el 100 % de los escenarios de fallo de comunicación definidos (conexión rechazada y respuesta HTTP 5xx), el cliente no debe presentar la consulta como exitosa ni mostrar datos clínicos inventados. Al restablecerse el servicio, una nueva consulta válida debe funcionar. | Pruebas de integración con un servidor HTTP controlado: dos tipos de fallo por cada CU (cuatro escenarios mínimos), seguidos de una consulta válida. Se comprueba la señal de error y la recuperación. Criterio: cuatro de cuatro escenarios superados. |
| RNF-CAL-03 | Mantenibilidad — Capacidad de ser probado | Todos los RF/CU implementados, incluidos RF03/CU03 y RF04/CU04 | Alcanzar una cobertura de líneas JaCoCo igual o superior al 75 % en cada módulo con código ejecutable medible. La suite automatizada debe terminar con cero fallos y cero errores. | Ejecutar Maven y consultar los informes JaCoCo y Surefire de cada módulo. Criterio: cobertura de líneas >= 75 % por módulo y cero fallos y errores. Registrar también las pruebas omitidas, si existen. |

La cobertura de código es un indicador de testabilidad y no demuestra, por sí sola, la corrección funcional ni la ausencia de defectos.

## 4. Impacto en la planificación

Las siguientes actividades deberán incorporarse a las issues y a la tabla de iteraciones de la página Planificación. El equipo aprobó estas asignaciones como parte de la regularización (D-026, D-027) y las ha completado.

| Iteración de referencia | CU / alcance | Requisito de calidad | Tarea adicional y evidencia de finalización |
|---|---|---|---|
| IT7 — Construcción (fin previsto original: 09/12/2026) | CU03, CU04 y operaciones protegidas de CU12 y CU13 | RNF-CAL-01 | Revisar los contratos, elaborar la matriz de autorización y completar los casos de prueba que falten. Enlazar la tabla de pruebas, los tests y la PR de regularización. |
| IT7 — Construcción | CU03 y CU04 | RNF-CAL-02 | Diseñar y ejecutar los cuatro escenarios de fallo y recuperación. Si se detectan defectos, corregirlos mediante una tarea asociada y una PR revisada. |
| IT7 y siguientes iteraciones de desarrollo | Módulos modificados | RNF-CAL-03 | Revisar las pruebas, generar los informes por módulo y comprobar el umbral de cobertura antes del cierre de cada incremento. |
| IT8 — Construcción (fin previsto original: 09/12/2026) | CU05 y CU06 | RNF-CAL-01 | Extender la matriz de autorización y verificar los permisos de incidencias y encuestas. |
| IT10 — Transición (fin previsto original: 14/12/2026) | Sistema integrado | RNF-CAL-01, RNF-CAL-02 y RNF-CAL-03 | Completar el inventario de operaciones protegidas, ejecutar la regresión de calidad, generar los informes definitivos y enlazar las evidencias a la entrega. |

No se modifican las fechas previstas originales. Las fechas replanificadas, los responsables y las horas estimadas y reales se registrarán en Planificación y en el Excel de imputaciones. Las desviaciones se justificarán en las actas y en DECISIONS.md. Las tareas deberán contar con issues antes de comenzar su ejecución.

## 5. Herramientas, procedimiento y evidencias

- JUnit 6: pruebas unitarias, de integración y regresión.
- Maven Surefire: ejecución y resultados de las pruebas.
- JaCoCo: medición de cobertura de líneas por módulo.
- Maven Site: generación de informes.
- GitHub Actions: integración continua.
- GitHub Issues y Pull Requests: trazabilidad, revisión y aceptación de las tareas.

Para verificar las pruebas y generar los informes se utilizará, desde la raíz del proyecto:

```bash
mvn clean install site site:stage
```

Desde el 08/12/2026, el requisito RNF-CAL-03 se verifica automáticamente mediante JaCoCo con `haltOnFailure=true`.

Se exige una cobertura mínima del 75 % de líneas en cada módulo. El incumplimiento del umbral provoca el fallo de Maven durante la fase `verify` y del CI.

La validación local ha obtenido 501 pruebas superadas, sin fallos, errores ni pruebas omitidas. Ambos módulos cumplen el umbral establecido.

**Evidencias:**

- [Issue #86](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/86).
- [Pull Request #90](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/90).
- Decisión D-030.
- [GitHub Actions](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/actions/runs/48139175847).

Los informes y sus enlaces se incorporarán a la página Informes de pruebas de la Wiki. La aceptación de los requisitos de calidad exigirá evidencias objetivas asociadas al commit o versión verificada.

## 6. Estado de cumplimiento y seguimiento

| Requisito | Estado | Evidencia disponible o pendiente |
|---|---|---|
| RNF-CAL-01 | 🟢 Verificado | Todas las operaciones protegidas de CU02–CU27 validan la sesión, el rol y, cuando corresponde, la propiedad del recurso. Lo cubren las pruebas de integración de autenticación y autorización (`Autenticacion*IntegracionTest`, `SeguridadBasicaServidorIntegracionTest`, `RolesHttpHandlerIntegracionTest`) y los casos de acceso sin sesión, con rol incorrecto o a recursos ajenos de las pruebas parametrizadas de cada CU. |
| RNF-CAL-02 | 🟢 Verificado | `RnfCal02FalloYRecuperacionTest` ([PR #151](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/151)). Para CU03 y CU04 se prueban la conexión rechazada y las respuestas HTTP 500 y 503: el cliente no presenta la consulta como exitosa ni devuelve datos y, al restablecerse el servicio, una nueva consulta funciona. Se superan 6 de 6 escenarios (mínimo exigido: 4). |
| RNF-CAL-03 | 🟢 Verificado | Release `v1.0.0` (13/12/2026): 1.604 pruebas sin fallos, errores ni omisiones. Cobertura de líneas: 86,28 % en servidor y 82,57 % en cliente (mínimo: 75 %). JaCoCo con `haltOnFailure=true`: «All coverage checks have been met» en los dos módulos. El 15/12/2026, con el [PR #151](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/151), se ejecutaron 1.610 pruebas (1398 + 212), también con BUILD SUCCESS. Detalle en [Informes de pruebas](Informes-de-pruebas). |

Los tres requisitos de calidad quedan verificados con evidencias objetivas en la versión final del proyecto.

Referencias y evidencias:

- Trabajo Teórico 1, apartado Gestión de la calidad.
- [Configuración Maven y JaCoCo](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/pom.xml).
- [PR #28: integración de la autenticación](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/28).
- [Ejecución histórica de GitHub Actions de la PR #28](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/actions/runs/45468722044).
- [DECISIONS.md](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md).
- [GitHub Issues](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues).

La calidad se revisará al cierre de cada iteración. El equipo registrará los incumplimientos como tareas, acordará las correcciones y actualizará las evidencias. No se dará por satisfecho un requisito sin comprobar su criterio de aceptación.