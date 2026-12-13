# Parte Testing
 
> Página de la wiki del repositorio principal del equipo (`ISO2-2026-GrupoB101`).
 
## 1. Repositorios de la parte Testing
 
Cada pareja implementa uno de los tres programas. Cada programa vive en su propio repositorio nuevo de GitHub, con nombre `ISO2-2026-GrupoN-Testing-PM` (N = grupo, M = problema elegido).
 
| Problema | Pareja | Repositorio | Rama de código |
|----------|--------|-------------|----------------|
| 1 | @diego-cr-code, @JavierHerrerosPinilla, @RubenHumanes | [ISO2-2026-GrupoB101-Testing-P1](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P1) | `develop` |
| 2 | @ernestomoralesmora, @ainhoamruiz | [ISO2-2026-GrupoB101-Testing-P2](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P2) | `develop` |
| 3 | @FernandoGL05, @Miguelyou16 | [ISO2-2026-GrupoB101-Testing-P3](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P3) | `develop` |

## 2. Estructura Maven de referencia
 
```
ISO2-2026-GrupoB101-Testing-P1/
├── pom.xml
├── README.md
└── src/
    ├── main/java/...     # código de la aplicación
    └── test/java/...     # pruebas (se usarán en los siguientes pasos)
```

## 3. Indicaciones

- Hay que subir un .zip con los repositorios al campus para la entrega
- En los pdf de cada problema hay que poner el enlace a su correspondiente repositorio
- Indicar qué hace cada pareja en cada apartado

## 4. Reparto de pasos por pareja

Cada pareja hace un paso distinto en cada problema (Tabla 1 del enunciado):

| Problema | Paso 1 · Implementa el programa | Paso 2 · Ejercicio teórico (diseño de casos de prueba) | Paso 3 · Prácticas de laboratorio (JUnit en rama `hotfix`, cobertura ≥ 80 %) |
|---|---|---|---|
| **P1** · Aparcamiento | Pareja 1: Diego Calcerrada, Javier Herreros, Rubén Humanes | Pareja 2: Ernesto Morales, Ainhoa Mendoza | Pareja 3: Fernando Gallego, Miguel Gómez-Carreño |
| **P2** · Becas | Pareja 2: Ernesto Morales, Ainhoa Mendoza | Pareja 3: Fernando Gallego, Miguel Gómez-Carreño | Pareja 1: Diego Calcerrada, Javier Herreros, Rubén Humanes |
| **P3** · Riego | Pareja 3: Fernando Gallego, Miguel Gómez-Carreño | Pareja 1: Diego Calcerrada, Javier Herreros, Rubén Humanes | Pareja 2: Ernesto Morales, Ainhoa Mendoza |

Cada PDF `ISO2-2026-GrupoB101-Testing-PM.pdf` se enlazará aquí y en la wiki del repositorio de su problema.

## 5. Documentos de diseño de pruebas (paso 2)

| Problema | PDF | Pareja que lo ha hecho | Estado |
|---|---|---|---|
| **P1** · Aparcamiento | [ISO2-2026-GrupoB101-Testing-P1.pdf](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P1/blob/docs/diseno-pruebas-p1/docs/ISO2-2026-GrupoB101-Testing-P1.pdf) | Pareja 2: Ernesto Morales, Ainhoa Mendoza | Subido (PR [#3](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P1/pull/3) a `develop` del P1) |
| **P2** · Becas | Pendiente | Pareja 3: Fernando Gallego, Miguel Gómez-Carreño | Pendiente |
| **P3** · Riego | Pendiente | Pareja 1: Diego Calcerrada, Javier Herreros, Rubén Humanes | Pendiente |

Cada PDF se guarda en la carpeta `docs/` del repositorio de su problema y se incluye también en el ZIP de la entrega del campus.
