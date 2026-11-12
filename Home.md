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
   commit id: "integración"
   branch feature/caso-de-uso
   checkout feature/caso-de-uso
   commit id: "desarrollo"
   commit id: "pruebas"
   checkout develop
   merge feature/caso-de-uso
   branch release/v1.0
   checkout release/v1.0
   commit id: "preparación"
   checkout main
   merge release/v1.0 tag: "v1.0"
   branch hotfix/urgente
   checkout hotfix/urgente
   commit id: "corrección"
   checkout main
   merge hotfix/urgente
```

| | Rama | Propósito |
|:-:|---|---|
| 🟢 | `main` | Versiones entregables |
| 🔵 | `develop` | Integración del trabajo terminado |
| 🟣 | `feature/...` | Desarrollo de tareas y casos de uso |
| 🟠 | `bugfix/...` | Corrección de errores ya integrados en `develop` |
| 🟡 | `release/...` | Preparación de versiones |
| 🔴 | `hotfix/...` | Correcciones urgentes de versiones entregadas |

> [!TIP]
> Todas las ramas se conservan tras su integración.

---

## 📊 Estado de la documentación

| Documento | Estado | Observaciones |
|---|:-:|---|
| Equipo y roles | 🟢 Completado | |
| Actas de reuniones | 🟡 En curso | Se añade una acta por reunión |
| Requisitos y casos de uso | 🟢 Completado | |
| Planificación | 🟡 En curso | |
| Decisiones | 🟡 En curso | |
| Autoevaluación y experiencia | 🔴 Pendiente | |

**Leyenda:** 🟢 Completado · 🟡 En curso · 🔴 Pendiente

---

```text
────────────────────────────────────────────────────────────────
  ISO26-ISO2-3B1.01  ·  Última actualización: 06/11/2026
────────────────────────────────────────────────────────────────
```