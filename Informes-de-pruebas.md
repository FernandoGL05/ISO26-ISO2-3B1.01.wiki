## 1. Objetivo

Esta página recoge los resultados de las pruebas automatizadas
del sistema de radiodiagnóstico mediante los informes Surefire
y JaCoCo, siguiendo las indicaciones de la profesora y la
práctica S.04.02 — Informes de pruebas.

Los resultados se actualizarán en cada iteración, conservando
el historial de ejecuciones anteriores.

## 2. Procedimiento de generación

Desde la raíz del repositorio se ejecuta:

`mvn clean install site site:stage`

Los informes se visualizan abriendo el archivo
`target/staging/index.html` mediante la opción
Open in Integrated Browser de Visual Studio Code.

## 3. Registro de ejecuciones

### Ejecución del 08/12/2026

- **Rama:** develop.
- **Commit:** 26cae72.
- **Última integración:** PR #48 — CU15.
- **Versión de entrega:** 0.1.0.
- **Versión de cliente y servidor:** 1.1.0.
- **Issue de seguimiento:** #76.
- **Resultado de Maven:** BUILD SUCCESS.

### 3.1. Resultados de Surefire

| Métrica | Servidor | Cliente | Total |
|---|---:|---:|---:|
| Tests | 349 | 69 | 418 |
| Superados | 349 | 69 | 418 |
| Fallos | 0 | 0 | 0 |
| Errores | 0 | 0 | 0 |
| Omitidos | 0 | 0 | 0 |
| Porcentaje de éxito | 100 % | 100 % | 100 % |
| Tiempo de pruebas | 6,904 s | 2,826 s | 9,730 s |

### 3.2. Resultados de JaCoCo

| Métrica | Servidor | Cliente |
|---|---:|---:|
| Líneas totales | 6106 | 1382 |
| Líneas cubiertas | 5127 | 1053 |
| Líneas no cubiertas | 979 | 329 |
| Cobertura de líneas | 83,97 % | 76,19 % |
| Cobertura de instrucciones | 83 % | 75 % |
| Cobertura de ramas | 65 % | 55 % |
| Cumplimiento del mínimo del 75 % de líneas | Sí | Sí |

La cobertura de líneas se calcula dividiendo las líneas
cubiertas entre las líneas totales y multiplicando por 100.

### 3.3. Evaluación de los resultados

Se han superado las 418 pruebas automatizadas sin fallos,
errores ni pruebas omitidas.

Ambos módulos cumplen el requisito RNF-CAL-03 relativo
a la cobertura mínima del 75 % de líneas y a la ausencia
de fallos y errores.

El módulo cliente presenta un margen reducido respecto
al umbral mínimo. Se identifica como área de mejora
el paquete de presentación, así como la cobertura de
ramas de ambos módulos.

Estos resultados no implican que todos los requisitos
funcionales y no funcionales estén completamente verificados.

### 3.4. Incidencias detectadas

No se han registrado pruebas fallidas en esta ejecución.

### 3.5. Evidencias gráficas

#### Surefire — Servidor

![JaCoCo servidor](https://github.com/user-attachments/assets/b5708cc0-c267-4007-aadf-200f49cfdf9f)

#### JaCoCo — Servidor

![Surefire servidor](https://github.com/user-attachments/assets/0d5fb032-ce2e-49a0-b533-a9a67f09fbc4)

#### Surefire — Cliente

![JaCoCo cliente](https://github.com/user-attachments/assets/e86f7c54-d926-4312-9413-888fe91a0320)

#### JaCoCo — Cliente

![Surefire cliente](https://github.com/user-attachments/assets/6f14c916-4471-4485-bb7f-7b5775407931)

---

### Ejecución del 10/12/2026

- **Rama:** develop.
- **Commit:** f6ff191.
- **Última integración:** PR #102 — Pruebas retrospectivas y documentación de CU08.
- **Última release publicada:** v0.1.0.
- **Versión del proyecto raíz:** 0.2.0-SNAPSHOT.
- **Versión de cliente y servidor:** 1.4.0.
- **Issues asociadas:** #100 y #101.
- **Resultado de Maven:** BUILD SUCCESS.

#### Resultados de Surefire

| Métrica | Servidor | Cliente | Total |
|---|---:|---:|---:|
| Tests | 655 | 122 | 777 |
| Superados | 655 | 122 | 777 |
| Fallos | 0 | 0 | 0 |
| Errores | 0 | 0 | 0 |
| Omitidos | 0 | 0 | 0 |
| Porcentaje de éxito | 100 % | 100 % | 100 % |
| Tiempo de pruebas | 7,515 s | 3,908 s | 11,423 s |

#### Resultados de JaCoCo

| Métrica | Servidor | Cliente |
|---|---:|---:|
| Líneas totales | 7817 | 2045 |
| Líneas cubiertas | 6582 | 1638 |
| Líneas no cubiertas | 1235 | 407 |
| Cobertura de líneas | 84,20 % | 80,10 % |
| Cobertura de instrucciones | 83,47 % | 79,20 % |
| Cobertura de ramas | 65,99 % | 59,71 % |
| Cumplimiento del mínimo del 75 % de líneas | Sí | Sí |

#### Evaluación de los resultados

Se han superado las 777 pruebas automatizadas del proyecto sin fallos, errores ni pruebas omitidas.

Ambos módulos cumplen el requisito RNF-CAL-03 y el control obligatorio de cobertura establecido en D-030.

Respecto a la ejecución del 09/12/2026, la cobertura de líneas del cliente aumenta del 78,99 % al 80,10 %.

Se mantiene como área de mejora la cobertura del paquete de presentación del cliente y la cobertura de ramas de ambos módulos.

Estos resultados no implican la verificación completa de todos los requisitos del sistema.

#### Incidencias detectadas

No se han registrado pruebas fallidas en esta ejecución.

Las integraciones específicas de CU08 con CU15 y CU20 permanecen documentadas como pendientes de decisión.

#### Trazabilidad

- [PR #102](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/102).
- [Issue #100 — Servidor](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/100).
- [Issue #101 — Cliente](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/101).
- [Diseño de pruebas CU08](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/pruebas/CU08-diseno-pruebas.md).
- [CI posterior a la integración — SUCCESS](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/actions/runs/48439343348).

#### Evidencias gráficas

##### Surefire — Servidor

![Surefire servidor](https://github.com/user-attachments/assets/e871c8e6-0dab-4014-b6e9-3b80b699c286)

##### JaCoCo — Servidor

![JaCoCo servidor](https://github.com/user-attachments/assets/4f67b9f1-ffe6-4c99-af7c-01c4006f597f)

##### Surefire — Cliente

![Surefire cliente](https://github.com/user-attachments/assets/daadc144-6b99-4a3a-899d-a751002d21b0)

##### JaCoCo — Cliente

![JaCoCo cliente](https://github.com/user-attachments/assets/27056f0c-9669-4101-be28-88aceeb1a56d)

### Ejecución del 11/12/2026 — CU02

- **Iteración:** IT5 (pruebas retrospectivas).
- **Fecha:** 11/12/2026, 12:19:42.
- **Rama:** develop.
- **Commit:** `24fd223`.
- **PR:** [#111](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/111).
- **Versiones:** servidor y cliente 1.4.0.
- **Comando:** `mvn -B clean install site site:stage`.
- **Resultado:** BUILD SUCCESS.
- **Tiempo de ejecución:** 33,910 segundos.

| Indicador | Servidor | Cliente |
|---|---:|---:|
| Pruebas ejecutadas | 699 | 147 |
| Fallos | 0 | 0 |
| Errores | 0 | 0 |
| Omitidas | 0 | 0 |
| Tasa de éxito | 100 % | 100 % |
| Cobertura de instrucciones | 83,78 % | 79,46 % |
| Cobertura de ramas | 66,36 % | 60,40 % |
| Cobertura de líneas | 84,54 % | 80,29 % |

**Total: 846 pruebas superadas.**

Ambos módulos cumplen el umbral obligatorio del 75 % de cobertura de líneas establecido en RNF-CAL-03 y D-030.

#### Surefire — Servidor

![Surefire servidor](https://github.com/user-attachments/assets/08328875-2ad9-4061-b4f7-f82346b3db16)

#### JaCoCo — Servidor

![JaCoCo servidor](https://github.com/user-attachments/assets/8dee19eb-df5f-4cff-a446-0b494e7c946e)

#### Surefire — Cliente

![Surefire cliente](https://github.com/user-attachments/assets/61fd2e45-3c9b-447a-9642-f058e297662d)

#### JaCoCo — Cliente

![JaCoCo cliente](https://github.com/user-attachments/assets/d16e6092-567f-4d3c-a08c-4ac154d285ad)

#### Incidencias y trazabilidad

Durante la integración con CU16 se detectó un fallo en CP-CU02-79 debido a las nuevas validaciones de horarios operativos de la PR #108. Se corrigieron las precondiciones de la prueba sin modificar código de producción.

La ejecución final no presenta fallos, errores ni pruebas omitidas.

- [Issue #106 — CU02 servidor](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/106).
- [Issue #107 — CU02 cliente](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/107).
- [Evidencias de pruebas](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/106#issuecomment-7619121462).
- [CI de la PR](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/actions/runs/48771276349).
- [CI posterior al merge](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/actions/runs/48771668416).
- [Diseño formal de pruebas](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/24fd223/docs/pruebas/CU02-diseno-pruebas.md).

---

### Ejecución del 13/12/2026 — CU19

- **Iteración:** IT9.
- **Fecha:** 13/12/2026, 16:26.
- **Rama:** `feature/CU19-informes-operativos` (`6473d39`), integrada en `develop` con el merge `69cef39`.
- **PR:** [#142](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/142).
- **Versiones:** servidor y cliente 1.7.0-SNAPSHOT.
- **Comando:** `mvn clean verify`.
- **Resultado:** BUILD SUCCESS en 1:06 min.

| Indicador | Servidor | Cliente |
|---|---:|---:|
| Pruebas ejecutadas | 1271 | 203 |
| Fallos | 0 | 0 |
| Errores | 0 | 0 |
| Omitidas | 0 | 0 |
| Tasa de éxito | 100 % | 100 % |
| Umbral del 75 % de líneas | Superado | Superado |

**Total: 1.474 pruebas superadas.** JaCoCo indica «All coverage checks have been met.» en los dos módulos.

Pruebas nuevas del CU19:
- servicio: 34 casos;
- API: 20 casos;
- cliente: 11 casos;
- integración con el servidor real: 1 caso.

La comprobación con mutaciones detectó 20 de 20 mutaciones.

El mensaje `GRAVE … fallo inesperado` del log es intencionado: lo provoca la prueba CP-CU19-50, que comprueba la respuesta 500.

- [Issue #140 — CU19 servidor](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/140).
- [Issue #141 — CU19 cliente](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/141).
- [Diseño formal de pruebas](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/pruebas/CU19-diseno-pruebas.md).

---

### Ejecución del 13/12/2026 (Estado final IT9 + regularización CU01/CU03/CU04/CU05)

- **Ramas validadas:** `develop` tras cierre de IT9 (`aa88b5d`, PR #146 — CU27) y rama `docs/cu01-cu03-cu04-cu05-documentacion-y-pruebas` (`39a5880`, base para `release/1.0.0`).
- **Versión del proyecto raíz:** `1.0.0-SNAPSHOT` (y `1.0.0` en `release/1.0.0`).
- **Versión de cliente y servidor:** `1.7.0`.
- **Comando ejecutado:** `mvn -B clean verify` (`BUILD SUCCESS` en `41,365 s`).

#### Resultados de Surefire

| Métrica | Servidor | Cliente | Total |
|---|---:|---:|---:|
| Tests | 1398 | 206 | 1604 |
| Superados | 1398 | 206 | 1604 |
| Fallos | 0 | 0 | 0 |
| Errores | 0 | 0 | 0 |
| Omitidos | 0 | 0 | 0 |
| Porcentaje de éxito | 100 % | 100 % | 100 % |

#### Resultados de JaCoCo

| Métrica | Servidor | Cliente |
|---|---:|---:|
| Líneas totales | 9663 | 2685 |
| Líneas cubiertas | 8337 | 2217 |
| Líneas no cubiertas | 1326 | 468 |
| Cobertura de líneas | 86,28 % | 82,57 % |
| Cobertura de instrucciones | 85,76 % (36.742 / 42.844) | 81,85 % (9.873 / 12.062) |
| Cobertura de ramas | 69,60 % (3.015 / 4.332) | 61,88 % (1.008 / 1.629) |
| Cumplimiento del mínimo del 75 % (`haltOnFailure=true`) | Sí (`All coverage checks have been met.`) | Sí (`All coverage checks have been met.`) |

#### Evaluación

- Integrados todos los casos de uso (`CU01` a `CU27`, incluidas las métricas globales de `CU27` en IT9 y las pruebas parametrizadas de `CU01`, `CU03`, `CU04` y `CU05`) con **1.604 pruebas automatizadas** sin fallos, errores ni omisiones y superando holgadamente el umbral del 75 % en ambos módulos (`RNF-CAL-03`).

---

### Ejecución del 15/12/2026 — Verificación de RNF-CAL-02 ([PR #151](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/151))

- **Rama:** `fix/rnf-cal-02`, sobre `develop` tras la release `v1.0.0` (proyecto `1.0.0`, módulos `1.7.0`).
- **Comando:** `mvn clean verify`, con BUILD SUCCESS en 42 s.

| Indicador | Servidor | Cliente |
|---|---:|---:|
| Pruebas ejecutadas | 1398 | 212 |
| Fallos | 0 | 0 |
| Errores | 0 | 0 |
| Omitidas | 0 | 0 |
| Umbral de JaCoCo | «All coverage checks have been met» | «All coverage checks have been met» |

**Total: 1.610 pruebas superadas.** Las 6 nuevas son `RnfCal02FalloYRecuperacionTest`: conexión rechazada y HTTP 500/503 en CU03 y CU04, cada una con su recuperación posterior. Con ellas, el requisito RNF-CAL-02 queda verificado.

---

## 4. Seguimiento histórico

| Fecha | Commit | Módulo | Versión | Tests | Fallos | Errores | Líneas | Instrucciones | Ramas |
|---|---|---|---|---:|---:|---:|---:|---:|---:|
| 08/12/2026 | 26cae72 | Servidor | 1.1.0 | 349 | 0 | 0 | 83,97 % | 83 % | 65 % |
| 08/12/2026 | 26cae72 | Cliente | 1.1.0 | 69 | 0 | 0 | 76,19 % | 75 % | 55 % |
| 09/12/2026 | 5613896 (PR #96, cierre de IT3) | Servidor | 1.3.0 | 530 | 0 | 0 | 84,66 % | 84 % | 66 % |
| 09/12/2026 | 5613896 (PR #96, cierre de IT3) | Cliente | 1.3.0 | 83 | 0 | 0 | 78,99 % | 78 % | 57 % |
| 10/12/2026 | f6ff191 (PR #102, CU08) | Servidor | 1.4.0 | 655 | 0 | 0 | 84,20 % | 83,47 % | 65,99 % |
| 10/12/2026 | f6ff191 (PR #102, CU08) | Cliente | 1.4.0 | 122 | 0 | 0 | 80,10 % | 79,20 % | 59,71 % |
| 11/12/2026 | 24fd223 (PR #111, CU02) | Servidor | 1.4.0 | 699 | 0 | 0 | 84,54 % | 83,78 % | 66,36 % |
| 11/12/2026 | 24fd223 (PR #111, CU02) | Cliente | 1.4.0 | 147 | 0 | 0 | 80,29 % | 79,46 % | 60,40 % |
| 13/12/2026 | 6473d39 (PR #142, CU19) | Servidor | 1.7.0-SNAPSHOT | 1271 | 0 | 0 | ≥ 75 % | — | — |
| 13/12/2026 | 6473d39 (PR #142, CU19) | Cliente | 1.7.0-SNAPSHOT | 203 | 0 | 0 | ≥ 75 % | — | — |
| 13/12/2026 | PR #146 (CU27) + CU01/03/04/05 | Servidor | 1.7.0 | 1398 | 0 | 0 | 86,28 % | 85,76 % | 69,60 % |
| 13/12/2026 | PR #146 (CU27) + CU01/03/04/05 | Cliente | 1.7.0 | 206 | 0 | 0 | 82,57 % | 81,85 % | 61,88 % |
| 15/12/2026 | PR #151 (RNF-CAL-02) | Servidor | 1.7.0 | 1398 | 0 | 0 | ≥ 75 % | — | — |
| 15/12/2026 | PR #151 (RNF-CAL-02) | Cliente | 1.7.0 | 212 | 0 | 0 | ≥ 75 % | — | — |

En cada iteración se añadirán nuevas filas sin eliminar
los resultados anteriores.

## 5. Control obligatorio de cobertura

Desde el 08/12/2026, el control obligatorio de cobertura de JaCoCo está activado.

- Configuración: `haltOnFailure=true`.
- Contador: LINE.
- Elemento: BUNDLE.
- Umbral mínimo: 75 % por módulo.
- Fase Maven: verify.
- Decisión: D-030.
- [Issue #86](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/86).
- [Pull Request #90](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/90).
- Commit de integración: `c6c2b026`.

### Validación de la activación

Fecha: 08/12/2026, 20:06.

| Módulo | Versión | Pruebas | Fallos | Errores | Omitidas | Umbral del 75 % |
|---|---|---:|---:|---:|---:|---|
| Servidor | 1.2.0 | 428 | 0 | 0 | 0 | Superado |
| Cliente | 1.2.0 | 73 | 0 | 0 | 0 | Superado |
| Total | — | 501 | 0 | 0 | 0 | Superado |

- Resultado local: BUILD SUCCESS.
- CI de la Pull Request: SUCCESS.
- CI posterior a la integración: SUCCESS.
- Revisión humana: aprobada.

[Evidencia del CI posterior a la integración](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/actions/runs/48139742742).

Los informes anteriores se conservan como evidencia histórica.

## 6. Referencias y trazabilidad

- Práctica S.04.02 — Informes de pruebas.
- Issue #76 — Generación y publicación de informes.
- Issue #52 — Plan y estrategia de pruebas.
- Issue #49 — Gestión de calidad.
- Decisión D-028 — Estrategia de pruebas.
- Decisión D-026 — Gestión de calidad.
- RNF-CAL-03 — Testabilidad.
- [Commit de referencia](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/commit/26cae72cbda75e73e7b3333505bb1413425dbb24).
- [GitHub Actions](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/actions).