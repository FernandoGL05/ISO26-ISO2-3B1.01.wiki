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

- El coordinador entregará en Campus Virtual un único fichero ZIP que contenga los tres documentos PDF correspondientes al ejercicio teórico.
- Cada documento PDF incluirá el enlace a su repositorio correspondiente.
- Los documentos teóricos estarán enlazados desde las wikis.
- Se identificará qué pareja ha realizado cada paso.
- Los tres repositorios deberán estar compartidos con todos los integrantes del grupo y con el profesor de prácticas.
- Los informes de JaCoCo y Surefire estarán disponibles en sus correspondientes repositorios.

## 4. Reparto de pasos por pareja

Cada pareja hace un paso distinto en cada problema (Tabla 1 del enunciado):

| Problema | Paso 1 · Implementa el programa | Paso 2 · Ejercicio teórico (diseño de casos de prueba) | Paso 3 · Prácticas de laboratorio (JUnit en rama `hotfix`, cobertura ≥ 80 %) |
|---|---|---|---|
| **P1** · Aparcamiento | Pareja 1: Diego Calcerrada, Javier Herreros, Rubén Humanes | Pareja 2: Ernesto Morales, Ainhoa Mendoza | Pareja 3: Fernando Gallego, Miguel Gómez-Carreño |
| **P2** · Becas | Pareja 2: Ernesto Morales, Ainhoa Mendoza | Pareja 3: Fernando Gallego, Miguel Gómez-Carreño | Pareja 1: Diego Calcerrada, Javier Herreros, Rubén Humanes |
| **P3** · Riego | Pareja 3: Fernando Gallego, Miguel Gómez-Carreño | Pareja 1: Diego Calcerrada, Javier Herreros, Rubén Humanes | Pareja 2: Ernesto Morales, Ainhoa Mendoza |

Cada PDF `ISO2-2026-GrupoB101-Testing-PM.pdf` se enlazará aquí y en la wiki del repositorio de su problema.

## 5. Documentos de diseño de pruebas (paso 2)

| Problema | PDF | Pareja responsable | Estado |
| --- | --- | --- | --- |
| P1 – Aparcamiento | [Documento PDF](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P1/blob/develop/docs/ISO2-2026-GrupoB101-Testing-P1.pdf) | Pareja 2 | Completado. PR [#3](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P1/pull/3) fusionada |
| P2 – Becas | [Documento PDF](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P2/blob/develop/docs/ISO2-2026-GrupoB101-Testing-P2.pdf) | Pareja 3 | Completado. PR aceptada |
| P3 – Riego | [Documento PDF](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P3/blob/docs/et0201-paso2-pareja1/docs/ISO2-2026-GrupoB101-Testing-P3.pdf) | Pareja 1 | Completado. PR [#2](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P3/pull/2) aprobada |

Los tres documentos se incluirán en el ZIP de entrega del Campus Virtual.

## 6. Pruebas JUnit (paso 3)

| Problema | Rama de pruebas | Pareja responsable | Pruebas superadas | Cobertura de líneas | Cobertura de ramas |
| --- | --- | --- | --- | --- | --- |
| P1 – Aparcamiento | hotfix/pruebas-p1 | Pareja 3 | 122/122 | 97,83 % | 100 % |
| P2 – Becas | hotfix | Pareja 1 | 398/398 | 97,6 % global | 100 % |
| P3 – Riego | hotfix | Pareja 2 | 164/164 | 98,3 % | 97,9 % |

En el P2 se alcanza el 100 % de cobertura de instrucciones, líneas y ramas excluyendo la clase AppP2, que constituye el punto de entrada de la aplicación.

Los tres proyectos superan el requisito mínimo del 80 % de cobertura establecido en el enunciado.

### Wikis individuales e informes

- [Wiki del P1 – Aparcamiento](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P1/wiki)
- [Wiki del P2 – Becas universitarias](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P2/wiki)
- [Wiki del P3 – Sistema de riego](https://github.com/diego-cr-code/ISO2-2026-GrupoB101-Testing-P3/wiki)

### Resultados globales

- Pruebas ejecutadas: 684.
- Pruebas superadas: 684.
- Fallos declarados: 0.
- Los tres proyectos superan el 80 % de cobertura.
