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
| **P1** · Aparcamiento | [ISO2-2026-GrupoB101-Testing-P1.pdf](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P1/blob/docs/diseno-pruebas-p1/docs/ISO2-2026-GrupoB101-Testing-P1.pdf) | Pareja 2: Ernesto Morales, Ainhoa Mendoza | Fusionado en `develop` del P1 (PR [#3](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P1/pull/3)) |
| **P2** · Becas | Pendiente | Pareja 3: Fernando Gallego, Miguel Gómez-Carreño | Pendiente |
| **P3** · Riego | [ISO2-2026-GrupoB101-Testing-P3.pdf](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P3/blob/docs/et0201-paso2-pareja1/docs/ISO2-2026-GrupoB101-Testing-P3.pdf) | Pareja 1: Diego Calcerrada, Javier Herreros, Rubén Humanes | Subido (PR [#2](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P3/pull/2) a `develop` del P3, aprobado por la pareja 2) |

Cada PDF se guarda en la carpeta `docs/` del repositorio de su problema y se incluye también en el ZIP de la entrega del campus.

## 6. Pruebas JUnit (paso 3)

| Problema | Rama | Pareja que lo ha hecho | Resultado | Estado |
|---|---|---|---|---|
| **P1** · Aparcamiento | Pendiente | Pareja 3: Fernando Gallego, Miguel Gómez-Carreño | Pendiente | Pendiente |
| **P2** · Becas | Pendiente | Pareja 1: Diego Calcerrada, Javier Herreros, Rubén Humanes | Pendiente | Pendiente del diseño (paso 2) |
| **P3** · Riego | [`hotfix`](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P3/tree/hotfix) | Pareja 2: Ernesto Morales, Ainhoa Mendoza | 164 pruebas, 0 fallos. JaCoCo: líneas 98,3 % y ramas 97,9 % | PR [#3](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P3/pull/3) a `develop` y [#4](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P3/pull/4) a `main` |

Las pruebas del P3 implementan todos los casos del diseño de la pareja 1:
- 18 de each use;
- 77 de pairwise, que cubren 233 de 233 pares;
- 11 de decisiones;
- 21 de MC/DC.

Además hay pruebas de `DatosRiego`, `Recomendacion` y `Main`. Son pruebas parametrizadas con `@CsvSource`, una fila por caso. El `pom.xml` hace fallar el build si la cobertura baja del 80 %.
