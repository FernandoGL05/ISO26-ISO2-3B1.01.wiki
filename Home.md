<div align="center">
<pre>
   ◢■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■◣
  ◢╔══════════════════════════════════════════════════════════════╗◣
  █║                                                              ║█
  █║                 ✚  ISO26-ISO2-3B1.01  ✚                     ║█
  █║                 ════════════════════════                     ║█
  █║                                                              ║█
  █║       SISTEMA DE GESTIÓN DE RADIODIAGNÓSTICO · SESCAM        ║█
  █║                                                              ║█
  █║       Ingeniería del Software II  ·  Curso 2026/2027         ║█
  █║       Grupo 3B1.01                                           ║█
  █║                                                              ║█
  ◥╚══════════════════════════════════════════════════════════════╝◤
   ◥■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■◤
</pre>
</div>

![Asignatura](https://img.shields.io/badge/Asignatura-Ingeniería%20del%20Software%20II-1f6feb?style=for-the-badge)
![Grupo](https://img.shields.io/badge/Grupo-3B1.01-8957e5?style=for-the-badge)
![Curso](https://img.shields.io/badge/Curso-2026%2F2027-2da44e?style=for-the-badge)
![Cliente](https://img.shields.io/badge/Ámbito-SESCAM-d29922?style=for-the-badge)

[![Issues](https://img.shields.io/github/issues/FernandoGL05/ISO26-ISO2-3B1.01?style=flat-square&color=2da44e)](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues)
[![Pull requests](https://img.shields.io/github/issues-pr/FernandoGL05/ISO26-ISO2-3B1.01?style=flat-square&color=8957e5)](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pulls)
[![Último commit](https://img.shields.io/github/last-commit/FernandoGL05/ISO26-ISO2-3B1.01?style=flat-square&color=1f6feb)](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/commits)

---

## 🏥 Descripción del proyecto
 
Esta wiki reúne la documentación del proyecto del grupo **3B1.01** de Ingeniería del Software II. El proyecto aborda un **sistema de gestión de servicios de radiodiagnóstico del SESCAM**, y esta página sirve de punto de entrada para localizar la organización del equipo, los requisitos, la planificación y las decisiones adoptadas.
 
> [!NOTE]
> La documentación se completa y actualiza a medida que avanza el proyecto. Los apartados pendientes se identifican en sus páginas correspondientes.
 
---
 
## 📚 Índice de documentación
 
| | Documento | Contenido |
|:-:|---|---|
| 👥 | [[Equipo y roles]] | Integrantes, coordinador y responsabilidades |
| 📝 | [[Actas de reuniones]] | Reuniones, decisiones adoptadas y compromisos individuales |
| 📋 | [[Requisitos y casos de uso]] | Requisitos funcionales, actores, casos de uso y diagramas |
| 📅 | [[Planificación]] | Fases, iteraciones, prioridades, estimaciones, costes y fechas |
| ⚖️ | [[Decisiones]] | Acceso a `DECISIONS.md` y justificación de las decisiones |
| ✅ | [[Gestión de la calidad]] | Requisitos de calidad (RNF-CAL) y su verificación |
| 🧪 | [[Plan y estrategia de pruebas]] | Estrategia, técnicas y diseño de las pruebas |
| 📊 | [[Informes de pruebas]] | Resultados de las pruebas por caso de uso y por release |
| 🎯 | [[Hito II Parte testing]] | Implementación, diseño de casos y pruebas JUnit del Hito II |
| 🎓 | [[Autoevaluación y experiencia]] | Reflexión individual sobre el trabajo y el aprendizaje |
 
---
 
## 🔍 Seguimiento del trabajo
 
| | Recurso | Uso |
|:-:|---|---|
| 📦 | [Repositorio](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01) | Código y documentación |
| 🎯 | [Issues](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues) | Tareas y compromisos del equipo |
| 🔀 | [Pull requests](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pulls) | Cambios en revisión |
 
Los compromisos recogidos en las actas se vinculan a sus issues correspondientes.
 
> [!IMPORTANT]
> Todo cambio se integra mediante *pull request*, revisado y aprobado por otro integrante del equipo.
 
---
 
## 🌿 Estrategia de ramas
 
```mermaid
gitGraph
   commit id: "Initial commit"
   branch develop
   checkout develop
   commit id: "IT0: estructura Maven"
   branch hotfix/arreglo-pom
   checkout hotfix/arreglo-pom
   commit id: "corrección del pom"
   checkout develop
   merge hotfix/arreglo-pom id: "PR #26"
   branch feature/CU01
   checkout feature/CU01
   commit id: "desarrollo"
   commit id: "pruebas"
   checkout develop
   merge feature/CU01 id: "PR #28: CU01"
   branch bugfix/eliminar-test-e2e
   checkout bugfix/eliminar-test-e2e
   commit id: "corrección"
   checkout develop
   merge bugfix/eliminar-test-e2e id: "PR #43"
   branch release/0.1.0
   checkout release/0.1.0
   commit id: "versión 0.1.0 (módulos 1.1.0)"
   checkout main
   merge release/0.1.0 id: "PR #53" tag: "v0.1.0"
   checkout develop
   merge release/0.1.0 id: "PR #56"
   branch chore/version-0.2.0-SNAPSHOT
   checkout chore/version-0.2.0-SNAPSHOT
   commit id: "0.2.0-SNAPSHOT"
   checkout develop
   merge chore/version-0.2.0-SNAPSHOT id: "PR #87"
   branch feature/CU20
   checkout feature/CU20
   commit id: "CU20 y pruebas"
   checkout develop
   merge feature/CU20 id: "PR #59: cierre IT2 (1.2.0)"
   branch docs/cu11-cu13
   checkout docs/cu11-cu13
   commit id: "diagramas y diseño de pruebas"
   checkout develop
   merge docs/cu11-cu13 id: "PR #112"
   branch feature/CU26
   checkout feature/CU26
   commit id: "CU26"
   checkout develop
   merge feature/CU26 id: "PR #126: cierre IT6 (1.6.0)"
   branch release/0.2.0
   checkout release/0.2.0
   commit id: "versión 0.2.0 (módulos 1.6.0)"
   checkout main
   merge release/0.2.0 id: "PR #128" tag: "v0.2.0"
   checkout develop
   merge release/0.2.0 id: "PR #129"
   branch chore/version-1.7.0-SNAPSHOT
   checkout chore/version-1.7.0-SNAPSHOT
   commit id: "1.0.0-SNAPSHOT / 1.7.0-SNAPSHOT"
   checkout develop
   merge chore/version-1.7.0-SNAPSHOT id: "PR #130"
   branch feature/CU27
   checkout feature/CU27
   commit id: "CU27"
   checkout develop
   merge feature/CU27 id: "PR #146: cierre IT9 (1.7.0)"
   branch release/1.0.0
   checkout release/1.0.0
   commit id: "versión 1.0.0 (módulos 1.7.0)"
   checkout main
   merge release/1.0.0 id: "PR #148" tag: "v1.0.0"
   checkout develop
   merge release/1.0.0 id: "PR #149"
   merge main id: "PR #150"
   branch fix/rnf-cal-02
   checkout fix/rnf-cal-02
   commit id: "pruebas RNF-CAL-02"
   checkout develop
   merge fix/rnf-cal-02 id: "PR #151"
```
 
El diagrama es una versión resumida del historial real del repositorio: se muestran solo algunas ramas de cada tipo, con el número de su pull request, y no todas las `feature/...` ni todos los cierres de iteración. `main` solo recibe las tres releases (`v0.1.0`, `v0.2.0` y `v1.0.0`), siempre mediante la PR de una rama `release/X.Y.Z`, y cada release se devuelve después a `develop` con otra PR. El resto del trabajo llega a `develop` mediante PR de ramas `feature/...`, `docs/...`, `test/...`, `bugfix/...`, `fix/...` o `chore/...`, y los cierres de iteración fijan la versión de los módulos (`1.2.0`…`1.7.0`). Tras cada release y cada cierre de iteración, una rama `chore/version-<siguiente>-SNAPSHOT` devuelve `develop` a `-SNAPSHOT` (regla completa en [Planificación](Planificación), D-036).
 
| | Rama | Propósito |
|:-:|---|---|
| 🟢 | `main` | Versiones entregables |
| 🔵 | `develop` | Integración del trabajo terminado |
| 🟣 | `feature/...` | Desarrollo de tareas y casos de uso |
| 🟠 | `bugfix/...`, `fix/...` | Corrección de errores ya integrados en `develop` |
| 🟡 | `release/X.Y.Z` | Preparación de una release (p. ej. `release/0.1.0`) |
| ⚪ | `chore/...`, `test/...`, `docs/...` | Cambios de versión y configuración, pruebas y documentación |
| 🔴 | `hotfix/...` | Correcciones urgentes. Se usó una vez (`hotfix/arreglo-pom`, PR #26) sobre `develop`, antes de la primera release |
 
> [!TIP]
> Todas las ramas se conservan tras su integración.
 
---
 
## 📊 Estado de la documentación
 
| Documento | Estado | Observaciones |
|---|:-:|---|
| Equipo y roles | 🟢 Completado | |
| Actas de reuniones | 🟢 Completado | 13 actas, con los compromisos vinculados a sus issues y pull requests |
| Requisitos y casos de uso | 🟢 Completado | 27 RF y 27 CU aprobados, dudas resueltas y trazabilidad CU → iteración → versión → issue |
| Planificación | 🟢 Completado | Actualizada hasta la release final `v1.0.0` (módulos `1.7.0`) e imputación de horas por integrante |
| Decisiones | 🟢 Completado | Hasta D-041 |
| Gestión de la calidad | 🟢 Completado | RNF-CAL-01, RNF-CAL-02 y RNF-CAL-03 con su verificación |
| Plan y estrategia de pruebas | 🟢 Completado | Estrategia aplicada a CU01–CU27 |
| Informes de pruebas | 🟢 Completado | Registro final de la `v1.0.0`: 1.604 pruebas sin fallos |
| Hito II Parte testing | 🟢 Completado | P1, P2 y P3: implementación, diseño de casos y pruebas JUnit |
| Autoevaluación y experiencia | 🟢 Completado | Completadas las 7 autoevaluaciones individuales, el diario, la nota del grupo y la traza de un requisito; pendiente consensuar la valoración global de la asignatura |
 
**Leyenda:** 🟢 Completado · 🟡 En curso · 🔴 Pendiente
 
---
 
```text
────────────────────────────────────────────────────────────────
  ISO26-ISO2-3B1.01  ·  Última actualización: 15/12/2026
────────────────────────────────────────────────────────────────
```
