<div align="center">
<pre>
   ◢■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■■◣
  ◢╔══════════════════════════════════════════════════════════════╗◣
  █║                                                              ║█
  █║                 ✚  ISO26-ISO2-3B1.01  ✚                      ║█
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
   commit id: "inicio"
   branch develop
   checkout develop
   commit id: "1.x.0-SNAPSHOT"
   branch feature/CUxx
   checkout feature/CUxx
   commit id: "desarrollo"
   commit id: "pruebas"
   checkout develop
   merge feature/CUxx id: "cierre iteración (1.x.0)"
   branch release/0.1.0
   checkout release/0.1.0
   commit id: "versión 0.1.0"
   checkout main
   merge release/0.1.0 tag: "v0.1.0"
   checkout develop
   merge release/0.1.0
   branch chore/version-0.2.0-SNAPSHOT
   checkout chore/version-0.2.0-SNAPSHOT
   commit id: "0.2.0-SNAPSHOT"
   checkout develop
   merge chore/version-0.2.0-SNAPSHOT
   commit id: "cierre IT2..IT6 (1.2.0..1.6.0)"
   branch release/0.2.0
   checkout release/0.2.0
   commit id: "versión 0.2.0"
   checkout main
   merge release/0.2.0 tag: "v0.2.0"
   checkout develop
   merge release/0.2.0
   branch chore/version-1.7.0-SNAPSHOT
   checkout chore/version-1.7.0-SNAPSHOT
   commit id: "1.0.0-SNAPSHOT / 1.7.0-SNAPSHOT"
   checkout develop
   merge chore/version-1.7.0-SNAPSHOT
   commit id: "IT9: CU14, CU19, CU27 (1.7.0)"
   branch docs/cu01-cu03-cu04-cu05
   checkout docs/cu01-cu03-cu04-cu05
   commit id: "docs y pruebas CU01,03,04,05"
   checkout develop
   merge docs/cu01-cu03-cu04-cu05
   branch release/1.0.0
   checkout release/1.0.0
   commit id: "versión 1.0.0 (módulos 1.7.0)"
   checkout main
   merge release/1.0.0 tag: "v1.0.0"
   checkout develop
   merge release/1.0.0
   checkout main
   branch hotfix/urgente
   checkout hotfix/urgente
   commit id: "corrección"
   checkout main
   merge hotfix/urgente
```

Las releases usan ramas `release/X.Y.Z` (por ejemplo `release/0.1.0`) y etiquetas `vX.Y.Z`. Después de cada release y de cada cierre de iteración, una rama `chore/version-<siguiente>-SNAPSHOT` devuelve develop a `-SNAPSHOT` (regla completa en [Planificación](Planificación), D-036).

| | Rama | Propósito |
|:-:|---|---|
| 🟢 | `main` | Versiones entregables |
| 🔵 | `develop` | Integración del trabajo terminado |
| 🟣 | `feature/...` | Desarrollo de tareas y casos de uso |
| 🟠 | `bugfix/...` | Corrección de errores ya integrados en `develop` |
| 🟡 | `release/X.Y.Z` | Preparación de una release (p. ej. `release/0.1.0`) |
| ⚪ | `chore/...`, `test/...`, `docs/...` | Cambios de versión y configuración, pruebas y documentación |
| 🔴 | `hotfix/...` | Correcciones urgentes de versiones entregadas |

> [!TIP]
> Todas las ramas se conservan tras su integración.

---

## 📊 Estado de la documentación

| Documento | Estado | Observaciones |
|---|:-:|---|
| Equipo y roles | 🟢 Completado | |
| Actas de reuniones | 🟡 En curso | Se añade una acta por reunión |
| Requisitos y casos de uso | 🟢 Completado | 27 RF y 27 CU aprobados, dudas resueltas y trazabilidad CU → iteración → versión → issue |
| Planificación | 🟢 Completado | Actualizada hasta la release final `v1.0.0` (módulos `1.7.0`) e imputación de horas por integrante |
| Decisiones | 🟢 Completado | Hasta D-041 |
| Gestión de la calidad | 🟢 Completado | RNF-CAL-01, RNF-CAL-02 y RNF-CAL-03 con su verificación |
| Plan y estrategia de pruebas | 🟢 Completado | Estrategia aplicada a CU01–CU27 |
| Informes de pruebas | 🟢 Completado | Registro final de la `v1.0.0`: 1.604 pruebas sin fallos |
| Hito II Parte testing | 🟢 Completado | P1, P2 y P3: implementación, diseño de casos y pruebas JUnit |
| Autoevaluación y experiencia | 🟡 En curso | Completadas 5 de 7 autoevaluaciones individuales; faltan las de Fernando y Javier, la nota del grupo y la valoración global |

**Leyenda:** 🟢 Completado · 🟡 En curso · 🔴 Pendiente

---

```text
────────────────────────────────────────────────────────────────
  ISO26-ISO2-3B1.01  ·  Última actualización: 13/12/2026
────────────────────────────────────────────────────────────────
```