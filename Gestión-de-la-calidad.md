<html>
<body>
<!--StartFragment--><h1><span>Gestión de la calidad del software</span></h1><h2><span>1. Introducción</span></h2><p><span>El presente documento recoge la gestión de la calidad del sistema de radiodiagnóstico desarrollado por el grupo B101 para la asignatura Ingeniería del Software II.</span></p><p><span>Su objetivo es garantizar que el software desarrollado cumple los requisitos establecidos y presenta unas características adecuadas de seguridad, fiabilidad, usabilidad, eficiencia en el rendimiento, compatibilidad, portabilidad, mantenibilidad y disponibilidad.</span></p><p><span>La gestión de la calidad se realiza de forma transversal durante las fases de Inicio, Elaboración, Construcción y Transición de la metodología RADIT.</span></p><p><span>Este documento se basa en el apartado de Gestión de la Calidad del Trabajo Teórico 1 del proyecto y distingue los mecanismos previstos de las evidencias obtenidas durante el desarrollo.</span></p><h2><span>2. Características de calidad</span></h2><h3><span>2.1. Seguridad</span></h3><p><strong><span>Requisitos y casos de uso relacionados</span></strong></p><ul><li><p><span>CU01: Inicio de sesión.</span></p></li><li><p><span>CU02/RF02: Gestión de citas del paciente.</span></p></li><li><p><span>Gestión de roles y permisos.</span></p></li><li><p><span>Auditoría de actividades y accesos.</span></p></li><li><p><span>Casos de uso que requieren acceso a información clínica.</span></p></li></ul><p><strong><span>Mecanismos de control arquitectónico</span></strong></p><ul><li><p><span>Autenticación centralizada mediante CU01.</span></p></li><li><p><span>Gestión de sesiones mediante tokens.</span></p></li><li><p><span>Autorización según el rol del usuario.</span></p></li><li><p><span>Comprobación de la identidad y propiedad de los recursos.</span></p></li><li><p><span>Derivación segura de contraseñas.</span></p></li><li><p><span>Expiración e invalidación de sesiones.</span></p></li><li><p><span>Registro de auditoría de autenticación.</span></p></li><li><p><span>Limitación del tamaño de las peticiones de autenticación.</span></p></li></ul><p><strong><span>Verificación y pruebas</span></strong></p><ul><li><p><span>Pruebas de autenticación con credenciales válidas e inválidas.</span></p></li><li><p><span>Pruebas de acceso autorizado y no autorizado.</span></p></li><li><p><span>Pruebas de expiración y cierre de sesión.</span></p></li><li><p><span>Pruebas de autorización sobre recursos de otros usuarios.</span></p></li><li><p><span>Verificación de los registros de auditoría de autenticación.</span></p></li></ul><p><strong><span>Estado:</span></strong><span> autenticación y autorización integradas con CU02–CU12. La auditoría clínica completa, el SSO corporativo real y los mecanismos de seguridad necesarios para producción requieren desarrollo o validación adicional.</span></p><h3><span>2.2. Fiabilidad</span></h3><p><strong><span>Requisitos y casos de uso relacionados</span></strong></p><ul><li><p><span>Gestión de citas y solicitudes.</span></p></li><li><p><span>Prescripción de pruebas diagnósticas.</span></p></li><li><p><span>Seguimientos periódicos.</span></p></li><li><p><span>Gestión de pacientes y agendas.</span></p></li></ul><p><strong><span>Mecanismos de control arquitectónico</span></strong></p><ul><li><p><span>Validación de las transiciones de estado de citas y solicitudes.</span></p></li><li><p><span>Separación entre entidades, repositorios y servicios.</span></p></li><li><p><span>Validación de las reglas de negocio.</span></p></li><li><p><span>Gestión de excepciones.</span></p></li><li><p><span>Prevención de operaciones duplicadas o incompatibles.</span></p></li><li><p><span>Control de concurrencia y baja lógica según los requisitos correspondientes.</span></p></li></ul><p><strong><span>Verificación y pruebas</span></strong></p><ul><li><p><span>Pruebas unitarias mediante JUnit.</span></p></li><li><p><span>Pruebas de transiciones de estado.</span></p></li><li><p><span>Pruebas de operaciones válidas e inválidas.</span></p></li><li><p><span>Pruebas de integración entre servicios.</span></p></li><li><p><span>Pruebas de concurrencia en reservas.</span></p></li><li><p><span>Pruebas de regresión antes de la entrega final.</span></p></li></ul><p><strong><span>Estado:</span></strong><span> existen pruebas automatizadas de las reglas de negocio y de integración. Las pruebas específicas de concurrencia y la regresión final deberán documentarse con sus correspondientes resultados.</span></p><h3><span>2.3. Usabilidad</span></h3><p><strong><span>Requisitos y casos de uso relacionados</span></strong></p><p><span>Todos los casos de uso que requieren interacción con el usuario mediante el módulo cliente.</span></p><p><strong><span>Mecanismos de control arquitectónico</span></strong></p><ul><li><p><span>Separación entre presentación y lógica de negocio.</span></p></li><li><p><span>Aplicación del patrón MVC como objetivo de diseño de las interfaces.</span></p></li><li><p><span>Adaptación de las funcionalidades a los perfiles de usuario.</span></p></li><li><p><span>Validación de los datos introducidos.</span></p></li><li><p><span>Mensajes claros ante errores y operaciones incorrectas.</span></p></li></ul><p><strong><span>Verificación y pruebas</span></strong></p><ul><li><p><span>Revisión de las interfaces y prototipos.</span></p></li><li><p><span>Pruebas de validación de entradas.</span></p></li><li><p><span>Pruebas de aceptación por perfil de usuario.</span></p></li><li><p><span>Comprobaciones manuales de los flujos de interacción.</span></p></li></ul><p><strong><span>Estado:</span></strong><span> se ha comprobado manualmente la interfaz de consola de CU01. La evaluación completa de la usabilidad de todas las interfaces permanece pendiente de verificación.</span></p><h3><span>2.4. Eficiencia en el rendimiento</span></h3><p><strong><span>Requisitos y casos de uso relacionados</span></strong></p><ul><li><p><span>CU04/RF04: Consulta del historial de pruebas.</span></p></li><li><p><span>Consulta de disponibilidad de agendas.</span></p></li><li><p><span>Gestión de listas de espera.</span></p></li><li><p><span>Generación de estadísticas e informes.</span></p></li></ul><p><strong><span>Mecanismos de control arquitectónico</span></strong></p><ul><li><p><span>Centralización de la lógica de negocio en el servidor.</span></p></li><li><p><span>Optimización de las consultas a los repositorios.</span></p></li><li><p><span>Separación de responsabilidades entre cliente y servidor.</span></p></li><li><p><span>Control del tamaño de las peticiones cuando corresponda.</span></p></li></ul><p><strong><span>Verificación y pruebas</span></strong></p><ul><li><p><span>Medición de tiempos de respuesta.</span></p></li><li><p><span>Pruebas con diferentes volúmenes de datos.</span></p></li><li><p><span>Evaluación del rendimiento de las consultas frecuentes.</span></p></li><li><p><span>Identificación de posibles cuellos de botella.</span></p></li></ul><p><strong><span>Estado:</span></strong><span> no se dispone en esta página de resultados cuantitativos de pruebas de carga o rendimiento. Deberán incorporarse cuando se realicen.</span></p><h3><span>2.5. Compatibilidad</span></h3><p><strong><span>Requisitos y casos de uso relacionados</span></strong></p><ul><li><p><span>Gestión de informes de pruebas.</span></p></li><li><p><span>Integración con sistemas hospitalarios externos.</span></p></li><li><p><span>Requisitos técnicos RT04, RT05 y RT06.</span></p></li></ul><p><strong><span>Mecanismos de control arquitectónico</span></strong></p><ul><li><p><span>Comunicación cliente-servidor mediante HTTP y JSON.</span></p></li><li><p><span>Programación orientada a interfaces.</span></p></li><li><p><span>Utilización del patrón Adaptador para desacoplar sistemas externos.</span></p></li><li><p><span>Previsión de integración mediante estándares hospitalarios DICOM, HL7 y FHIR.</span></p></li></ul><p><strong><span>Verificación y pruebas</span></strong></p><ul><li><p><span>Pruebas de contratos entre cliente y servidor.</span></p></li><li><p><span>Pruebas de intercambio de datos.</span></p></li><li><p><span>Validación de formatos.</span></p></li><li><p><span>Pruebas de integración mediante simuladores externos.</span></p></li></ul><p><strong><span>Estado:</span></strong><span> se dispone de pruebas de comunicación HTTP entre cliente y servidor. No se acredita todavía una integración real con sistemas hospitalarios mediante DICOM, HL7 o FHIR.</span></p><h3><span>2.6. Portabilidad</span></h3><p><strong><span>Requisitos y casos de uso relacionados</span></strong></p><p><span>Arquitectura general del sistema cliente-servidor, persistencia e integración con sistemas externos.</span></p><p><strong><span>Mecanismos de control arquitectónico</span></strong></p><ul><li><p><span>Utilización de Java 21.</span></p></li><li><p><span>Gestión de dependencias y construcción mediante Maven.</span></p></li><li><p><span>Separación del proyecto en los módulos cliente y servidor.</span></p></li><li><p><span>Interfaces de repositorio independientes de la implementación de persistencia.</span></p></li><li><p><span>Desacoplamiento de componentes mediante interfaces.</span></p></li></ul><p><strong><span>Verificación y pruebas</span></strong></p><ul><li><p><span>Compilación y empaquetado del proyecto mediante Maven.</span></p></li><li><p><span>Ejecución de las pruebas automatizadas.</span></p></li><li><p><span>Comprobación del funcionamiento en diferentes sistemas operativos.</span></p></li><li><p><span>Validación de builds y releases durante la fase de Transición.</span></p></li></ul><p><strong><span>Estado:</span></strong><span> se ha verificado la construcción del proyecto en Windows y mediante GitHub Actions en Ubuntu. La validación completa de instalación y distribución queda pendiente de las pruebas correspondientes.</span></p><h3><span>2.7. Mantenibilidad</span></h3><p><strong><span>Requisitos y casos de uso relacionados</span></strong></p><p><span>Arquitectura global del proyecto y funcionalidades de configuración y administración.</span></p><p><strong><span>Mecanismos de control arquitectónico</span></strong></p><ul><li><p><span>Proyecto Maven multimódulo.</span></p></li><li><p><span>Aplicación de principios SOLID y Clean Code como criterios de desarrollo.</span></p></li><li><p><span>Separación de dominio, persistencia, servicios y API.</span></p></li><li><p><span>Reutilización de componentes comunes.</span></p></li><li><p><span>Control de versiones mediante Git y GitHub.</span></p></li><li><p><span>Desarrollo en ramas feature.</span></p></li><li><p><span>Revisión del código mediante Pull Requests.</span></p></li><li><p><span>Registro de decisiones en DECISIONS.md.</span></p></li><li><p><span>Refactorización asistida por inteligencia artificial y supervisión humana.</span></p></li></ul><p><strong><span>Verificación y pruebas</span></strong></p><ul><li><p><span>Revisión por pares.</span></p></li><li><p><span>Compilación limpia mediante Maven.</span></p></li><li><p><span>Ejecución de pruebas unitarias y de integración.</span></p></li><li><p><span>Comprobación de la cobertura mediante JaCoCo.</span></p></li><li><p><span>Revisión de los cambios antes de integrarlos en develop.</span></p></li></ul><p><strong><span>Estado:</span></strong><span> se dispone de una arquitectura modular, pruebas automatizadas, integración continua y revisión de Pull Requests.</span></p><h3><span>2.8. Disponibilidad</span></h3><p><strong><span>Requisitos relacionados</span></strong></p><p><span>Servicios centrales del servidor, persistencia y requisitos técnicos RT01–RT04.</span></p><p><strong><span>Mecanismos de control arquitectónico</span></strong></p><ul><li><p><span>Desacoplamiento entre cliente y servidor.</span></p></li><li><p><span>Gestión de excepciones y errores de comunicación.</span></p></li><li><p><span>Tratamiento de respuestas HTTP incorrectas.</span></p></li><li><p><span>Política de copias de seguridad.</span></p></li><li><p><span>Control de versiones del código y la documentación.</span></p></li></ul><p><strong><span>Verificación y pruebas</span></strong></p><ul><li><p><span>Pruebas ante fallos de conexión.</span></p></li><li><p><span>Pruebas de recuperación del servicio.</span></p></li><li><p><span>Verificación de la restauración de copias de seguridad.</span></p></li><li><p><span>Comprobaciones de funcionamiento tras reinicios.</span></p></li></ul><p><strong><span>Estado:</span></strong><span> el proyecto utiliza actualmente persistencia en memoria. No se garantiza la recuperación de datos clínicos después de detener el servidor ni se acredita una disponibilidad propia de un entorno de producción.</span></p><h2><span>3. Herramientas de gestión de la calidad</span></h2>
Herramienta | Finalidad
-- | --
JUnit | Pruebas unitarias y de integración.
Maven | Compilación, ejecución de pruebas y empaquetado.
Maven Surefire | Ejecución de las pruebas automatizadas y generación de resultados.
JaCoCo | Medición de la cobertura del código.
Maven Site | Generación de documentación e informes del proyecto.
GitHub Actions | Integración continua y verificación automática.
GitHub Issues | Seguimiento de tareas, defectos y requisitos.
Pull Requests | Revisión del código antes de su integración.
GitHub Wiki | Documentación del proyecto y de los procedimientos de calidad.

<h2><span>9. Seguimiento y mejora continua</span></h2><p><span>La gestión de la calidad se revisará durante las iteraciones del proyecto.</span></p><p><span>Los defectos detectados deberán registrarse mediante GitHub Issues. Las correcciones se desarrollarán en ramas independientes y se integrarán mediante Pull Requests.</span></p><p><span>Los resultados de las pruebas, las métricas y las evidencias deberán actualizarse conforme avance el proyecto.</span></p><p><span>Los agentes de inteligencia artificial podrán utilizarse como apoyo al desarrollo, generación de pruebas y refactorización, manteniendo la revisión humana de los resultados.</span></p><h2><span>10. Referencias</span></h2><ul><li><p><span>Trabajo Teórico 1 — Planificación, Gestión de la Configuración y Gestión de Calidad. Grupo B101.</span></p></li><li><p><span>Catálogo de requisitos y casos de uso de la Wiki.</span></p></li><li><p><a href="https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/README.md"><span>README.md</span></a></p></li><li><p><a href="https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md"><span>DECISIONS.md</span></a></p></li><li><p><a href="https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/pom.xml"><span>Configuración Maven y JaCoCo</span></a></p></li><li><p><a href="https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/actions"><span>GitHub Actions</span></a></p></li><li><p><a href="https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues"><span>GitHub Issues</span></a></p></li></ul><!--EndFragment-->
</body>
</html># Gestión de la calidad del software

## 1. Introducción

El presente documento recoge la gestión de la calidad del sistema de radiodiagnóstico desarrollado por el grupo B101 para la asignatura Ingeniería del Software II.

Su objetivo es garantizar que el software desarrollado cumple los requisitos establecidos y presenta unas características adecuadas de seguridad, fiabilidad, usabilidad, eficiencia en el rendimiento, compatibilidad, portabilidad, mantenibilidad y disponibilidad.

La gestión de la calidad se realiza de forma transversal durante las fases de Inicio, Elaboración, Construcción y Transición de la metodología RADIT.

Este documento se basa en el apartado de Gestión de la Calidad del Trabajo Teórico 1 del proyecto y distingue los mecanismos previstos de las evidencias obtenidas durante el desarrollo.

## 2. Características de calidad

### 2.1. Seguridad

**Requisitos y casos de uso relacionados**

- CU01: Inicio de sesión.
- CU02/RF02: Gestión de citas del paciente.
- Gestión de roles y permisos.
- Auditoría de actividades y accesos.
- Casos de uso que requieren acceso a información clínica.

**Mecanismos de control arquitectónico**

- Autenticación centralizada mediante CU01.
- Gestión de sesiones mediante tokens.
- Autorización según el rol del usuario.
- Comprobación de la identidad y propiedad de los recursos.
- Derivación segura de contraseñas.
- Expiración e invalidación de sesiones.
- Registro de auditoría de autenticación.
- Limitación del tamaño de las peticiones de autenticación.

**Verificación y pruebas**

- Pruebas de autenticación con credenciales válidas e inválidas.
- Pruebas de acceso autorizado y no autorizado.
- Pruebas de expiración y cierre de sesión.
- Pruebas de autorización sobre recursos de otros usuarios.
- Verificación de los registros de auditoría de autenticación.

**Estado:** autenticación y autorización integradas con CU02–CU12. La auditoría clínica completa, el SSO corporativo real y los mecanismos de seguridad necesarios para producción requieren desarrollo o validación adicional.

### 2.2. Fiabilidad

**Requisitos y casos de uso relacionados**

- Gestión de citas y solicitudes.
- Prescripción de pruebas diagnósticas.
- Seguimientos periódicos.
- Gestión de pacientes y agendas.

**Mecanismos de control arquitectónico**

- Validación de las transiciones de estado de citas y solicitudes.
- Separación entre entidades, repositorios y servicios.
- Validación de las reglas de negocio.
- Gestión de excepciones.
- Prevención de operaciones duplicadas o incompatibles.
- Control de concurrencia y baja lógica según los requisitos correspondientes.

**Verificación y pruebas**

- Pruebas unitarias mediante JUnit.
- Pruebas de transiciones de estado.
- Pruebas de operaciones válidas e inválidas.
- Pruebas de integración entre servicios.
- Pruebas de concurrencia en reservas.
- Pruebas de regresión antes de la entrega final.

**Estado:** existen pruebas automatizadas de las reglas de negocio y de integración. Las pruebas específicas de concurrencia y la regresión final deberán documentarse con sus correspondientes resultados.

### 2.3. Usabilidad

**Requisitos y casos de uso relacionados**

Todos los casos de uso que requieren interacción con el usuario mediante el módulo cliente.

**Mecanismos de control arquitectónico**

- Separación entre presentación y lógica de negocio.
- Aplicación del patrón MVC como objetivo de diseño de las interfaces.
- Adaptación de las funcionalidades a los perfiles de usuario.
- Validación de los datos introducidos.
- Mensajes claros ante errores y operaciones incorrectas.

**Verificación y pruebas**

- Revisión de las interfaces y prototipos.
- Pruebas de validación de entradas.
- Pruebas de aceptación por perfil de usuario.
- Comprobaciones manuales de los flujos de interacción.

**Estado:** se ha comprobado manualmente la interfaz de consola de CU01. La evaluación completa de la usabilidad de todas las interfaces permanece pendiente de verificación.

### 2.4. Eficiencia en el rendimiento

**Requisitos y casos de uso relacionados**

- CU04/RF04: Consulta del historial de pruebas.
- Consulta de disponibilidad de agendas.
- Gestión de listas de espera.
- Generación de estadísticas e informes.

**Mecanismos de control arquitectónico**

- Centralización de la lógica de negocio en el servidor.
- Optimización de las consultas a los repositorios.
- Separación de responsabilidades entre cliente y servidor.
- Control del tamaño de las peticiones cuando corresponda.

**Verificación y pruebas**

- Medición de tiempos de respuesta.
- Pruebas con diferentes volúmenes de datos.
- Evaluación del rendimiento de las consultas frecuentes.
- Identificación de posibles cuellos de botella.

**Estado:** no se dispone en esta página de resultados cuantitativos de pruebas de carga o rendimiento. Deberán incorporarse cuando se realicen.

### 2.5. Compatibilidad

**Requisitos y casos de uso relacionados**

- Gestión de informes de pruebas.
- Integración con sistemas hospitalarios externos.
- Requisitos técnicos RT04, RT05 y RT06.

**Mecanismos de control arquitectónico**

- Comunicación cliente-servidor mediante HTTP y JSON.
- Programación orientada a interfaces.
- Utilización del patrón Adaptador para desacoplar sistemas externos.
- Previsión de integración mediante estándares hospitalarios DICOM, HL7 y FHIR.

**Verificación y pruebas**

- Pruebas de contratos entre cliente y servidor.
- Pruebas de intercambio de datos.
- Validación de formatos.
- Pruebas de integración mediante simuladores externos.

**Estado:** se dispone de pruebas de comunicación HTTP entre cliente y servidor. No se acredita todavía una integración real con sistemas hospitalarios mediante DICOM, HL7 o FHIR.

### 2.6. Portabilidad

**Requisitos y casos de uso relacionados**

Arquitectura general del sistema cliente-servidor, persistencia e integración con sistemas externos.

**Mecanismos de control arquitectónico**

- Utilización de Java 21.
- Gestión de dependencias y construcción mediante Maven.
- Separación del proyecto en los módulos cliente y servidor.
- Interfaces de repositorio independientes de la implementación de persistencia.
- Desacoplamiento de componentes mediante interfaces.

**Verificación y pruebas**

- Compilación y empaquetado del proyecto mediante Maven.
- Ejecución de las pruebas automatizadas.
- Comprobación del funcionamiento en diferentes sistemas operativos.
- Validación de builds y releases durante la fase de Transición.

**Estado:** se ha verificado la construcción del proyecto en Windows y mediante GitHub Actions en Ubuntu. La validación completa de instalación y distribución queda pendiente de las pruebas correspondientes.

### 2.7. Mantenibilidad

**Requisitos y casos de uso relacionados**

Arquitectura global del proyecto y funcionalidades de configuración y administración.

**Mecanismos de control arquitectónico**

- Proyecto Maven multimódulo.
- Aplicación de principios SOLID y Clean Code como criterios de desarrollo.
- Separación de dominio, persistencia, servicios y API.
- Reutilización de componentes comunes.
- Control de versiones mediante Git y GitHub.
- Desarrollo en ramas feature.
- Revisión del código mediante Pull Requests.
- Registro de decisiones en DECISIONS.md.
- Refactorización asistida por inteligencia artificial y supervisión humana.

**Verificación y pruebas**

- Revisión por pares.
- Compilación limpia mediante Maven.
- Ejecución de pruebas unitarias y de integración.
- Comprobación de la cobertura mediante JaCoCo.
- Revisión de los cambios antes de integrarlos en develop.

**Estado:** se dispone de una arquitectura modular, pruebas automatizadas, integración continua y revisión de Pull Requests.

### 2.8. Disponibilidad

**Requisitos relacionados**

Servicios centrales del servidor, persistencia y requisitos técnicos RT01–RT04.

**Mecanismos de control arquitectónico**

- Desacoplamiento entre cliente y servidor.
- Gestión de excepciones y errores de comunicación.
- Tratamiento de respuestas HTTP incorrectas.
- Política de copias de seguridad.
- Control de versiones del código y la documentación.

**Verificación y pruebas**

- Pruebas ante fallos de conexión.
- Pruebas de recuperación del servicio.
- Verificación de la restauración de copias de seguridad.
- Comprobaciones de funcionamiento tras reinicios.

**Estado:** el proyecto utiliza actualmente persistencia en memoria. No se garantiza la recuperación de datos clínicos después de detener el servidor ni se acredita una disponibilidad propia de un entorno de producción.

## 3. Herramientas de gestión de la calidad

| Herramienta | Finalidad |
|---|---|
| JUnit | Pruebas unitarias y de integración. |
| Maven | Compilación, ejecución de pruebas y empaquetado. |
| Maven Surefire | Ejecución de las pruebas automatizadas y generación de resultados. |
| JaCoCo | Medición de la cobertura del código. |
| Maven Site | Generación de documentación e informes del proyecto. |
| GitHub Actions | Integración continua y verificación automática. |
| GitHub Issues | Seguimiento de tareas, defectos y requisitos. |
| Pull Requests | Revisión del código antes de su integración. |
| GitHub Wiki | Documentación del proyecto y de los procedimientos de calidad. |

## 4. Estrategia de pruebas

### Pruebas unitarias

Verifican de forma independiente las entidades, servicios, repositorios y componentes del cliente.

### Pruebas de integración

Comprueban la comunicación entre componentes, la API HTTP, la autorización y la utilización de repositorios compartidos.

### Pruebas de extremo a extremo (E2E)

Comprueban los principales flujos funcionales utilizando el cliente y el servidor conjuntamente.

### Pruebas de regresión

Comprueban que las funcionalidades existentes continúan funcionando después de incorporar nuevos cambios.

### Pruebas de aceptación

Permiten comprobar el cumplimiento de los requisitos y criterios de aceptación de cada caso de uso.

## 5. Métricas y criterios de calidad

| Métrica | Criterio |
|---|---|
| Compilación del proyecto | Correcta. |
| Pruebas automatizadas | Todas las pruebas ejecutadas deben superarse. |
| Fallos en las pruebas | 0. |
| Errores en las pruebas | 0. |
| Cobertura de líneas JaCoCo | Objetivo mínimo configurado del 75 %. |
| Integración continua | GitHub Actions finalizado correctamente. |
| Revisión de código | Aprobación por otro miembro del equipo. |
| Trazabilidad | Asociación de requisitos, casos de uso, issues, ramas y Pull Requests. |

El objetivo de cobertura se encuentra configurado en el POM del proyecto. Actualmente, JaCoCo utiliza `haltOnFailure=false`, por lo que es necesario revisar expresamente el resultado de cobertura aunque Maven finalice correctamente.

## 6. Procedimiento de verificación

Antes de integrar una funcionalidad se deberá:

1. Comprobar los requisitos y criterios de aceptación del caso de uso.
2. Implementar y revisar las pruebas correspondientes.
3. Ejecutar desde la raíz del proyecto:

   `mvn clean verify`

4. Comprobar que no existen fallos ni errores en las pruebas.
5. Revisar los resultados de cobertura de JaCoCo.
6. Actualizar la documentación y registrar las decisiones técnicas cuando corresponda.
7. Crear una Pull Request hacia develop.
8. Superar las comprobaciones de GitHub Actions.
9. Obtener la aprobación de otro integrante del equipo.
10. Integrar los cambios y actualizar las issues correspondientes.

Ningún miembro deberá aprobar su propia Pull Request.

## 7. Evidencias de calidad

### Integración de CU01 con CU02–CU12

Fecha de verificación: 24/11/2026.

| Módulo | Pruebas ejecutadas | Fallos | Errores |
|---|---:|---:|---:|
| Servidor | 249 | 0 | 0 |
| Cliente | 49 | 0 | 0 |
| **Total** | **298** | **0** | **0** |

Resultados:

- Compilación Maven: BUILD SUCCESS.
- Comprobaciones JaCoCo: superadas en ambos módulos.
- GitHub Actions: SUCCESS.
- Pull Request: aprobada y fusionada en develop.
- Pruebas de autenticación y autorización: superadas.
- Pruebas de integración cliente-servidor: superadas.

Evidencias:

- [[Pull Request #28 — Integración de CU01–CU12](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/28)](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/28)
- [[Ejecución de GitHub Actions](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/actions/runs/45468722044)](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/actions/runs/45468722044)

Estos resultados corresponden a la integración indicada y deberán actualizarse o ampliarse con las evidencias de las siguientes iteraciones.

## 8. Responsabilidades

| Responsable | Funciones |
|---|---|
| Jefe de proyecto | Supervisar el cumplimiento de los objetivos de calidad. |
| Responsable de pruebas | Diseñar, ejecutar y comprobar las pruebas. |
| Desarrolladores | Implementar funcionalidades y sus pruebas correspondientes. |
| Responsable de gestión de la configuración | Mantener la integridad y trazabilidad de los elementos del proyecto. |
| Equipo de desarrollo | Revisar Pull Requests, detectar defectos y proponer mejoras. |

## 9. Seguimiento y mejora continua

La gestión de la calidad se revisará durante las iteraciones del proyecto.

Los defectos detectados deberán registrarse mediante GitHub Issues. Las correcciones se desarrollarán en ramas independientes y se integrarán mediante Pull Requests.

Los resultados de las pruebas, las métricas y las evidencias deberán actualizarse conforme avance el proyecto.

Los agentes de inteligencia artificial podrán utilizarse como apoyo al desarrollo, generación de pruebas y refactorización, manteniendo la revisión humana de los resultados.

## 10. Referencias

- Trabajo Teórico 1 — Planificación, Gestión de la Configuración y Gestión de Calidad. Grupo B101.
- Catálogo de requisitos y casos de uso de la Wiki.
- [[README.md](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/README.md)](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/README.md)
- [[DECISIONS.md](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md)](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md)
- [[Configuración Maven y JaCoCo](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/pom.xml)](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/pom.xml)
- [[GitHub Actions](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/actions)](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/actions)
- [[GitHub Issues](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues)](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues)