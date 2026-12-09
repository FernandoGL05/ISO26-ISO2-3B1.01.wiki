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

## 4. Seguimiento histórico

| Fecha | Commit | Módulo | Versión | Tests | Fallos | Errores | Líneas | Instrucciones | Ramas |
|---|---|---|---|---:|---:|---:|---:|---:|---:|
| 08/12/2026 | 26cae72 | Servidor | 1.1.0 | 349 | 0 | 0 | 83,97 % | 83 % | 65 % |
| 08/12/2026 | 26cae72 | Cliente | 1.1.0 | 69 | 0 | 0 | 76,19 % | 75 % | 55 % |
| 09/12/2026 | 5613896 (PR #96, cierre de IT3) | Servidor | 1.3.0 | 530 | 0 | 0 | 84,66 % | 84 % | 66 % |
| 09/12/2026 | 5613896 (PR #96, cierre de IT3) | Cliente | 1.3.0 | 83 | 0 | 0 | 78,99 % | 78 % | 57 % |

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