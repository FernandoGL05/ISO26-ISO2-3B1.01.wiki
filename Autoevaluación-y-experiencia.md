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
 
Registro cronológico de los aspectos más importantes con los que nos hemos encontrado: **errores que nos obligaron a cambiar la planificación**, incidencias de **GitHub** (ramas, conflictos, *pull requests*, Actions, permisos...) y de **Maven** (dependencias, *build*, plugins, versiones de Java...).
 
### 🗓️ Resumen por iteración
 
| Fecha / Iteración | Tipo | Qué ocurrió | Impacto en la planificación | Cómo se resolvió | Lección |
|---|---|---|---|---|---|
| | 🐞 Error | | | | |
| | 🐙 GitHub | | | | |
| | 📦 Maven | | | | |
| | 📅 Planificación | | | | |
 
> Añade tantas filas como necesites. Tipos sugeridos: 🐞 Error · 🐙 GitHub · 📦 Maven · 📅 Planificación · 🧩 Análisis/requisitos.
 
### 🔎 Incidencias destacadas
 
Desarrolla aquí, con más detalle, las 3-5 incidencias que más afectaron al proyecto. Usa esta plantilla para cada una:
 
#### Incidencia 1: *(título breve)*
 
- **Fecha e iteración:**
- **Contexto:** qué estábamos haciendo.
- **Problema:** qué falló y cómo lo detectamos (mensaje de error, *issue*, PR afectado...).
- **Cambio en la planificación:** qué tareas se retrasaron, se reasignaron o se replantearon.
- **Solución:** qué hicimos finalmente.
- **Enlaces:** *issue* / *pull request* / *commit* relacionados.
 
---
 
## 📊 2. Autoevaluación del grupo
 
### 🎯 Nota que creemos merecer
 
| Nota estimada del grupo | **__ / 10** |
|---|---|
 
### ⚖️ Justificación de la nota
 
Justificamos la nota por bloques (completar con datos concretos del proyecto):
 
| Aspecto | Valoración | Justificación |
|---|---|---|
| Requisitos funcionales implementados | | |
| Calidad del código y pruebas | | |
| Uso de Git/GitHub (ramas, PR, revisiones) | | |
| Gestión con Maven y *releases* | | |
| Documentación y trazabilidad | | |
| Planificación y cumplimiento de plazos | | |
| Trabajo en equipo | | |
 
### 🔗 Traza de un requisito funcional
 
Para respaldar la nota, mostramos la trazabilidad completa de **al menos un requisito funcional**, desde su definición hasta la *release* en la que se entregó.
 
#### Requisito: *RF19 — Generar informes operativos*

| Etapa | Elemento | Enlace / Referencia |
|---|---|---|
| 1. Requisito | **RF19:** Admisión genera informes operativos sobre ocupación de agendas, tiempos de espera y cancelaciones | [Requisitos y casos de uso](Requisitos-y-casos-de-uso) |
| 2. Caso de uso | **CU19** — Generar informes operativos (actor: Admisión), en la iteración IT9 | [`docs/CU19-informes-operativos.md`](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU19-informes-operativos.md) |
| 3. Diseño | Diagramas de análisis, secuencia y clases de diseño del CU19 y decisión **D-040** | [`docs/CU19-informes-operativos.md`](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/CU19-informes-operativos.md) · [`DECISIONS.md`](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md) |
| 4. *Issue* | [#140](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/140) (servidor v1.7.0) y [#141](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues/141) (cliente v1.7.0) | Cerradas por el PR #142 |
| 5. Rama `feature` | `feature/CU19-informes-operativos`, creada desde `develop` | [Rama](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/tree/feature/CU19-informes-operativos) |
| 6. Commits | `604864f` feat(CU19): informes operativos de Admisión · `963f233` test(CU19): pruebas parametrizadas, API, cliente e integración · `6473d39` docs(CU19): análisis, diseño, diseño de pruebas y decisión D-040 | [Commits del PR](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/142/commits) |
| 7. *Pull request* | [#142](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/142) a `develop`, con `Closes #140` y `Closes #141`, aprobado por Ainhoa Mendoza Ruiz y con la CI en verde | [PR #142](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/142) |
| 8. Pruebas | Diseño de pruebas con clases de equivalencia, valores límite y conjetura de errores (*each use*); `CU19InformesOperativosParametrizadaTest`, `InformesOperativosHttpHandlerTest`, `ClienteInformesOperativosHttpTest` e `InformesOperativosIntegracionTest` | [`docs/pruebas/CU19-diseno-pruebas.md`](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/docs/pruebas/CU19-diseno-pruebas.md) |
| 9. Integración en `develop` | Fusión del PR #142 el 13/12/2026; cliente y servidor pasan a la versión 1.7.0 | [PR #142](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/142) |
| 10. *Release* | **v1.0.0**, publicada el 13/12/2026 a través de `release/1.0.0` (PR #148 a `main`) | [Release v1.0.0](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/releases/tag/v1.0.0) |

**Resumen de la traza:** RF19 se convirtió en el CU19 de la IT9. Se abrió una issue para el servidor y otra para el cliente, se trabajó en su rama `feature`, y el PR #142 las cerró tras la revisión de otra integrante y con la CI en verde. Llegó a `main` en la release v1.0.0. El principal problema fue el retraso de la IT9, que se cerró el 13/12 en lugar del 10/12 previsto.
 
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
| Ainhoa Mendoza Ruiz | 💻 Desarrollo | 7,5 / 10 | 🟢 |
| Javier Herreros Pinilla | 💻 Desarrollo | 8 / 10 | 🟢 |
| Miguel Gómez-Carreño Rodríguez-Escalona | 💻 Desarrollo | 7,5 / 10 | 🟢 |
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
 
**1. Nota individual: 7,5 / 10**
 
- **Justificación de la nota** (tareas realizadas, implicación, cumplimiento de plazos): He realizado de principio a fin los casos de uso CU23, CU24 y CU25, participando en sus distintas fases: análisis, diseño, implementación, pruebas, documentación y validación. También he contribuido a la elaboración de la wiki del proyecto. Al principio tuve que aprender a trabajar con GitHub, crear ramas, gestionar issues y preparar pull requests; con la práctica fui desenvolviéndome mejor y entendiendo cómo estas herramientas ayudan a organizar el trabajo en equipo. Considero que mi participación en los casos de uso y en la documentación me ha permitido contribuir al proyecto y adquirir experiencia útil para futuros trabajos.
 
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
 
**1. Nota individual: 7,5 / 10**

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
 
Opinión del grupo sobre Ingeniería del Software II (consensuada entre todos los integrantes).
 
| | Comentarios |
|---|---|
| 👍 **Lo que nos ha gustado** | |
| 👎 **Lo que no nos ha gustado** | |
| 🔄 **Lo que cambiaríamos** | |
| 🧠 **Utilidad para nuestra formación** | |
| ⏱️ **Carga de trabajo y planificación de la asignatura** | |
 
**Valoración global de la asignatura: __ / 10**
 
**Comentarios adicionales:**
 
---
 
## 💡 5. Consejos para los alumnos del próximo curso
 
> Borrador a revisar y completar por el equipo con la experiencia real del proyecto.
 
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
 
*(Añadid aquí vuestros propios consejos.)*
 
---
 
## 📚 6. Documentación relacionada
 
| Documento | Relación con la autoevaluación |
|---|---|
| 👥 Equipo y roles | Responsabilidades asignadas a cada integrante. |
| 📝 Actas de reuniones | Seguimiento de la participación y los acuerdos del equipo. |
| 📅 Planificación | Comparación entre las tareas planificadas y las realizadas. |
| ⚖️ Decisiones | Reflexión sobre las decisiones adoptadas durante el proyecto. |
| 🚀 Releases | Versiones entregadas y trazabilidad de los requisitos. |
 
---
 
*Leyenda: 🟢 Completado · 🟡 En curso · 🔴 Pendiente*
 
---
 
**ISO26-ISO2-3B1.01** · Última actualización: 15/12/2026
