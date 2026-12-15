# Plan y estrategia de pruebas

## 1. Objetivo y alcance

El objetivo de esta estrategia es establecer un procedimiento común para diseñar, implementar, ejecutar y documentar las pruebas del sistema de radiodiagnóstico del grupo B101. Las pruebas deben comprobar el cumplimiento de los requisitos funcionales y no funcionales, los contratos entre cliente y servidor y la ausencia de regresiones en los incrementos integrados.

La estrategia se aplica a ambos módulos y a todas las iteraciones del Proceso Unificado de Desarrollo (PUD). Se distingue de la actividad independiente «Hito II Parte testing», que corresponde a los ejercicios de Testing de la asignatura.

La disciplina de pruebas se desarrolla junto con requisitos, análisis, diseño e implementación (RADIT). Para los nuevos casos de uso se diseñan los casos de prueba antes de escribir los tests. En los casos ya implementados se revisan los requisitos y los tests existentes, se documenta retrospectivamente su correspondencia y se añaden las comprobaciones que falten, sin alterar las fechas históricas ni presentar como previo un diseño realizado posteriormente.

## 2. Niveles y tipos de pruebas

| Tipo | Objetivo | Aplicación |
| --- | --- | --- |
| Unitarias | Comprobar el comportamiento de una unidad de software de forma aislada. | Entidades, validaciones, servicios, repositorios y componentes del cliente. |
| Integración | Verificar los contratos y la colaboración entre componentes. | Servicios, repositorios, autenticación, autorización, manejadores HTTP, clientes HTTP y DTO. |
| Sistema o extremo a extremo (E2E) | Comprobar flujos completos utilizando cliente y servidor conjuntamente. | Flujos principales y alternativos de los casos de uso, con datos ficticios. |
| Regresión | Detectar defectos introducidos en funcionalidades previamente comprobadas. | Suite automatizada tras cada cambio y antes de integrar o entregar un incremento. |
| Aceptación | Comprobar los requisitos y criterios de aceptación acordados. | Escenarios derivados de las fichas de casos de uso y requisitos no funcionales. |

Se priorizarán los flujos principales, las validaciones de entradas, los permisos de acceso, los errores de comunicación y las operaciones que modifican información clínica. Las pruebas utilizarán datos ficticios y estados iniciales controlados; no se utilizarán datos clínicos reales ni credenciales personales.

## 3. Procedimiento común de diseño y ejecución

1. Revisar la ficha del CU y sus requisitos, flujos, precondiciones, postcondiciones y contratos. Identificar las entradas, restricciones y resultados esperados según la especificación, no según lo que devuelve actualmente el código.
2. Identificar valores de prueba mediante clases de equivalencia, valores límite y conjetura de errores. Seleccionar combinaciones de valores y justificar la técnica empleada.
3. Elaborar la tabla de casos de prueba con identificadores únicos y resultados esperados. Revisarla antes de implementar nuevos tests.
4. Analizar las decisiones y condiciones relevantes del código y completar los casos necesarios para la cobertura de caja blanca.
5. Implementar los tests con JUnit 6 y vincular cada caso de prueba a su clase y método, o a la fila correspondiente de una prueba parametrizada.
6. Ejecutar las pruebas, analizar fallos y cobertura, corregir defectos con trazabilidad y volver a ejecutar la suite de regresión.
7. Adjuntar las evidencias e informes a la documentación del CU y al apartado «Informes de pruebas» de la Wiki. Identificar el commit, la iteración, las versiones y la fecha de ejecución.

## 4. Técnicas de caja negra

### 4.1. Clases de equivalencia

Se divide el dominio de cada entrada en conjuntos cuyos valores deberían provocar un comportamiento equivalente. Se identifican clases válidas e inválidas y se selecciona al menos un representante de cada clase aplicable. Se comprueban también los estados y resultados relevantes cuando proceda.

### 4.2. Análisis de valores límite

Para entradas ordenadas con límites definidos por los requisitos, se prueban los valores en el límite y a ambos lados, utilizando el incremento adecuado al tipo de dato. Por ejemplo, para un entero entre 1 y 5 inclusive, los valores serían 0, 1, 2, 4, 5 y 6. Este intervalo es un ejemplo didáctico, no una restricción atribuida a un CU del proyecto.

### 4.3. Conjetura de errores

Se añaden casos basados en posibles defectos: valores nulos, cadenas vacías o con espacios, formatos incorrectos, identificadores inexistentes, operaciones duplicadas, estados incompatibles, sesión ausente o caducada, acceso a recursos ajenos y errores de comunicación. Se seleccionan los casos aplicables al contrato de cada operación.

### 4.4. Plantilla de valores de prueba

*Ejemplo real, tomado del diseño de pruebas del CU19. Cada caso de uso tiene su tabla completa en [`docs/pruebas/`](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/tree/develop/docs/pruebas).*

| Entrada o condición | Clase o restricción | Válida/inválida | Valores seleccionados | Técnica | Requisito/flujo |
| --- | --- | --- | --- | --- | --- |
| Longitud del periodo (`desde`–`hasta`) | De 1 a 92 días | Válida | 1 · 92 | VL | RF19 / CU19 |
| Longitud del periodo (`desde`–`hasta`) | Más de 92 días | Inválida | 93 | VL | RF19 / CU19 |
| `desde` y `hasta` | Nulo, ausente o vacío | Inválida | `null` · parámetro que falta · vacío | CE / conjetura de errores | RF19 / CU19 |

Ejemplo de la plantilla ya rellenada: [diseño formal de pruebas de CU19](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/pruebas/CU19-diseno-pruebas.md). Los 27 casos de uso tienen el suyo en [`docs/pruebas/`](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/tree/develop/docs/pruebas).

CE: clases de equivalencia. VL: valores límite. CE-error: conjetura de errores.

## 5. Combinación de valores

| Estrategia | Garantía | Cuándo utilizarla |
| --- | --- | --- |
| Each Use | Cada valor seleccionado de cada parámetro aparece al menos una vez. | Operaciones sencillas o parámetros con bajo riesgo de interacción. |
| Pairwise | Cada pareja factible de valores de dos parámetros distintos aparece al menos una vez. | Operaciones con varios parámetros e interacciones relevantes. |
| Todas las combinaciones | Se cubre el producto cartesiano de las combinaciones factibles. | Pocos parámetros o reglas críticas cuyo coste de prueba sea asumible. |

Se indicará la estrategia seleccionada en el diseño del CU, se justificarán las restricciones de combinación y se añadirán explícitamente escenarios críticos o de error que la estrategia no garantice. Las combinaciones imposibles se excluirán justificadamente; las entradas inválidas que sí puedan llegar al sistema deben probarse.

Por ejemplo, con tres factores independientes de 3, 3 y 2 valores, todas las combinaciones generan 18 casos. Each Use puede cubrir los valores en 3 casos y un diseño Pairwise adecuado puede cubrir las parejas en 9. Estas cifras son ilustrativas y dependen de los factores y restricciones reales.

## 6. Pruebas de caja blanca

Se identificarán las decisiones relevantes del código, especialmente las que controlan autorización, validación, cambios de estado y gestión de errores.

| Criterio | Qué se comprueba |
| --- | --- |
| Sentencias o líneas | Que se ejecuten las instrucciones o líneas de código. |
| Decisiones | Que cada decisión relevante produzca los resultados verdadero y falso. |
| Condiciones | Que cada condición elemental se evalúe como verdadera y falsa. |
| Condición/decisión | Que se cubran ambas exigencias anteriores. |
| MC/DC | Que cada condición elemental pueda afectar de forma independiente al resultado de la decisión. |

Ejemplo didáctico: D = A && B, donde A y B representan condiciones booleanas independientes.

| Caso | A | B | D esperado | Finalidad |
| --- | --- | --- | --- | --- |
| CB-01 | V | V | V | Decisión verdadera. |
| CB-02 | F | V | F | Efecto independiente de A. |
| CB-03 | V | F | F | Efecto independiente de B. |

Este conjunto muestra el razonamiento MC/DC para una conjunción simple. En Java, el cortocircuito de && evita evaluar B cuando A es falsa; debe tenerse en cuenta al analizar la ejecución real. Para expresiones distintas se elaborará su propia tabla, justificando las combinaciones factibles.

JaCoCo informa de líneas, instrucciones y ramas, entre otras métricas. La cobertura de ramas es útil para analizar decisiones, pero no demuestra por sí sola cobertura de condiciones ni MC/DC. Estas últimas se razonarán en las tablas para las decisiones importantes.

## 7. Plantilla común de diseño de pruebas por caso de uso

Cada responsable mantendrá el diseño de pruebas asociado a la ficha de su caso de uso, en la Wiki o en un documento Markdown versionado enlazado desde ella.

**Identificación:** CUxx / RFxx, iteración, módulo, responsable, issue(s), fecha de diseño, versión o commit de referencia.

**Precondiciones y datos iniciales:** describir las sesiones, roles, recursos y estado inicial necesarios.

**Valores de prueba:** utilizar la plantilla del apartado 4.4.

**Estrategia de combinación y justificación:** Each Use, Pairwise o todas las combinaciones según proceda.

*Ejemplo real de una fila, tomado del diseño de pruebas del CU19. La tabla completa de cada caso de uso está en [`docs/pruebas/`](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/tree/develop/docs/pruebas).*

| ID del caso | RF/CU/RNF y flujo | Módulo/nivel | Entradas y precondiciones | Técnica | Resultado esperado | Clase#método o fila JUnit | Resultado real/estado |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CP-CU19-01 | RF19 / CU19 · validación del periodo | servidor · unitaria | `desde` = 2026-12-14 y `hasta` = 2026-12-14 (periodo de 1 día) | Valores límite | Se genera el informe de 1 día | `CU19InformesOperativosParametrizadaTest`, fila CP-CU19-01 del `@CsvSource` | Superado (build de la v1.0.0) |

**Caja blanca:** indicar la decisión analizada, sus condiciones, los casos de prueba asociados y el criterio de cobertura alcanzado o pendiente.

Los estados serán «No ejecutado», «Superado», «Fallido» o «Bloqueado». No se marcará un caso como superado sin evidencia de ejecución. Los resultados esperados se obtendrán del requisito y del contrato, no se ajustarán para hacer coincidir un test con un comportamiento incorrecto.

## 8. Implementación automatizada con JUnit 6

El proyecto utiliza Java 21 y Maven con los módulos `cliente` y `servidor`. Las pruebas se ubicarán en `cliente/src/test/java` y `servidor/src/test/java`, con nombres de clases terminados en `Test`.

- Usar `@Test` para casos individuales y `@ParameterizedTest` junto con `@CsvSource` para casos con varios valores o parámetros. Cada fila de `@CsvSource` representará un caso de la tabla. Para un solo parámetro se puede utilizar `@ValueSource` cuando sea adecuado.
- Utilizar aserciones significativas, como `assertEquals`, `assertTrue` y `assertThrows` (cuando el contrato establezca una excepción). Para errores HTTP se comprobarán los códigos y efectos esperados según el contrato.
- Preparar datos independientes y reproducibles. Evitar dependencias del orden de ejecución, servicios externos reales o esperas arbitrarias.
- Mantener la trazabilidad mediante identificadores de casos de prueba en el nombre, las filas parametrizadas o la documentación asociada.
- No eliminar tests válidos ni modificar expectativas para ocultar defectos. No añadir pruebas sin comprobaciones significativas solo para elevar la cobertura.

Ejemplo didáctico de correspondencia entre tabla y prueba parametrizada (no es un test del sistema):

```java
@ParameterizedTest(name = "{0}: valor={1}, válido={2}")
@CsvSource({
    "EJ-01, 0, false",
    "EJ-02, 1, true",
    "EJ-03, 2, true",
    "EJ-04, 4, true",
    "EJ-05, 5, true",
    "EJ-06, 6, false"
})
void compruebaIntervalo(String id, int valor, boolean valido) {
    assertEquals(valido, ValidadorDeEjemplo.esValido(valor));
}
```

El fragmento ilustra el formato de los datos; `ValidadorDeEjemplo` representa una clase hipotética y no existe necesariamente en el repositorio. En las pruebas reales se invocará el método de producción correspondiente y se comprobará su resultado; no se duplicará la lógica de negocio dentro del test.

## 9. Criterios de aceptación y relación con la gestión de calidad

| Criterio | Objetivo | Evidencia |
| --- | --- | --- |
| Compilación y ejecución | Build correcto y cero fallos y errores en las pruebas automatizadas. | Maven, Surefire y GitHub Actions. |
| Cobertura de líneas | Al menos 75 % en cada módulo (RNF-CAL-03). | Informe JaCoCo de cliente y servidor. |
| Confidencialidad | El 100 % de las operaciones protegidas debe validar los permisos correspondientes (RNF-CAL-01). | Matriz de autorización, casos permitidos y rechazados, pruebas de acceso a recursos propios y ajenos según el contrato. |
| Tolerancia a fallos | Superar los cuatro escenarios de fallo de comunicación y recuperación definidos en el plan de calidad (RNF-CAL-02). | Casos de prueba y resultados registrados para cada escenario. |
| Trazabilidad | Casos de prueba vinculados a los requisitos, al código y a las evidencias. | Tablas de diseño, issues, PR e informes. |
| Revisión | Revisión humana y CI correcto antes de integrar. | Pull Request y resultado de GitHub Actions. |

La cobertura de líneas se calcula como líneas cubiertas / (líneas cubiertas + líneas no cubiertas) × 100. No se utilizará una media entre módulos para ocultar un incumplimiento individual. La cobertura no sustituye la verificación de los requisitos.

Desde el 08/12/2026, JaCoCo establece un umbral obligatorio de 0,75 para la cobertura de líneas por módulo y utiliza `haltOnFailure=true`.

Si cualquiera de los módulos incumple este umbral, Maven fallará durante la fase `verify` y GitHub Actions finalizará incorrectamente.

El responsable deberá revisar ambos informes y registrar las posibles desviaciones.

Esta configuración se ha aprobado e integrado mediante la [PR #90](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/90), vinculada a la issue #86 y a la decisión D-030.

Las pruebas omitidas o bloqueadas se identificarán y justificarán; no se contarán como superadas. Un requisito de calidad pendiente de verificación no se declarará cumplido.

## 10. Ejecución y generación de informes

Desde la raíz del repositorio, con Java 21 y Maven, y una copia local actualizada de la rama correspondiente:

```powershell
mvn -B clean verify
```

Este comando ejecuta las comprobaciones automatizadas y genera los informes configurados durante el ciclo de compilación. Para generar además el sitio y los informes conforme a las indicaciones de la profesora:

```powershell
mvn clean install site site:stage
```

Se conservarán los resultados de la ejecución que se documenta. Como `clean` elimina los directorios de generación anteriores, no se mezclarán resultados de distintas ejecuciones.

| Evidencia | Ubicación habitual o prevista |
| --- | --- |
| Surefire XML y TXT | `cliente/target/surefire-reports/`, `servidor/target/surefire-reports/` |
| JaCoCo HTML y CSV | `cliente/target/site/jacoco/`, `servidor/target/site/jacoco/` |
| Sitio Maven | `target/site/` y los sitios de los módulos; comprobar la salida efectiva de `site:stage`. |
| Integración continua | Pestaña Actions de GitHub y comprobaciones de cada PR. |

Las rutas se comprobarán al ejecutar los comandos. No se incluirán directorios `target` completos en el repositorio. Los informes pueden conservarse como artefactos de CI o evidencias seleccionadas versionadas y enlazadas; se comprobará su accesibilidad y caducidad.

La página «Informes de pruebas» recogerá una fila por módulo y ejecución o incremento, con esta plantilla:

| Fecha | Iteración | Commit/versión | Módulo | Ejecutadas (Surefire) | Fallos | Errores | Omitidas | Cobertura líneas | Cobertura ramas | Evidencia/CI | Estado |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 13/12/2026 | IT9 / IT10 | `v1.0.0` (módulos `1.7.0`) | Servidor | 1398 | 0 | 0 | 0 | 86,28 % | 69,60 % | [Informes de pruebas](Informes-de-pruebas) | Verificado |
| 13/12/2026 | IT9 / IT10 | `v1.0.0` (módulos `1.7.0`) | Cliente | 206 | 0 | 0 | 0 | 82,57 % | 61,88 % | [Informes de pruebas](Informes-de-pruebas) | Verificado |

Las dos filas son el registro final de la release `v1.0.0`, como ejemplo de la plantilla.

En esta página se define el procedimiento; los resultados reales se publicarán en «Informes de pruebas» tras comprobar los informes. No se atribuyen cifras de cobertura ni resultados a una ejecución no inspeccionada.

## 11. Responsabilidades, planificación y seguimiento

El equipo acordó y aplicó el siguiente reparto:

- Responsable de la estrategia: mantener este procedimiento, su plantilla y un ejemplo de aplicación; comunicar las directrices al equipo.
- Responsable de cada CU: diseñar y documentar sus pruebas de cliente y servidor, reutilizar los tests existentes, implementar los casos faltantes y corregir los defectos detectados.
- Revisor de la PR: comprobar la correspondencia entre requisitos, tablas, tests, cobertura y resultados, así como el uso de IA y la revisión humana.
- Responsable del cierre de iteración y coordinador: comprobar el incremento integrado, registrar sus versiones y publicar evidencias de las pruebas y entregas.

En IT7 se priorizará la aplicación de la estrategia a CU03, CU04, CU12 y CU13, incluyendo las verificaciones de calidad previstas. En IT8 se atenderán, entre otras, las verificaciones de autorización de CU05 y CU06. La estrategia se aplica a todas las iteraciones restantes. En IT10 se realizará la regresión y aceptación global, conforme a la planificación acordada y a los requisitos de calidad.

Cada trabajo se vinculará a su issue antes de comenzar. Los defectos nuevos se registrarán con su caso de prueba, resultado esperado y obtenido, pasos de reproducción y evidencia. Las PR se revisarán antes de fusionarse y documentarán qué hizo la IA y qué revisó o modificó el integrante responsable. Los cambios de estrategia se registrarán en `DECISIONS.md`.

## 12. Referencias y trazabilidad

- Material docente T4 — Gestión de pruebas (presentación de entrega final, diapositivas 11–14) y S.04.02 — Informes de pruebas.
- [Issue #52 — Definición del plan y estrategia de pruebas](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/52).
- [Issue #49 — Gestión de calidad](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/49).
- [Gestión de la calidad de la Wiki](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/wiki/Gesti%C3%B3n-de-la-calidad).
- [DECISIONS.md — D-008 y D-026](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md).
- [Configuración Maven y JaCoCo](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/pom.xml).
- [GitHub Actions](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/actions).

**Estado:** 🟢 Estrategia aprobada (04/12/2026, D-028) y aplicada en todo el proyecto. Los 27 casos de uso (CU01–CU27) tienen su diseño formal de pruebas en `docs/pruebas/` y sus pruebas parametrizadas de JUnit 6. La release `v1.0.0` termina con 1.604 pruebas superadas, sin fallos ni errores, y con el umbral de cobertura cumplido en los dos módulos (ver «Informes de pruebas»).