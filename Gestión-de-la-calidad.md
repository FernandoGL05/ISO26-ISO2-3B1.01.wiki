<html>
<body>
<!--StartFragment--><h2>1. Introducción</h2><p>El presente documento recoge la gestión de la calidad del sistema de radiodiagnóstico desarrollado por el grupo B101 para la asignatura Ingeniería del Software II.</p><p>Su objetivo es garantizar que el software desarrollado cumple los requisitos establecidos y presenta unas características adecuadas de seguridad, fiabilidad, usabilidad, eficiencia en el rendimiento, compatibilidad, portabilidad, mantenibilidad y disponibilidad.</p><p>La gestión de la calidad se realiza de forma transversal durante las fases de Inicio, Elaboración, Construcción y Transición de la metodología RADIT.</p><p>Este documento se basa en el apartado de Gestión de la Calidad del Trabajo Teórico 1 del proyecto y distingue los mecanismos previstos de las evidencias obtenidas durante el desarrollo.</p><h2>2. Características de calidad</h2><h3>2.1. Seguridad</h3><p><strong>Requisitos y casos de uso relacionados</strong></p><ul><li>CU01: Inicio de sesión.</li><li>CU02/RF02: Gestión de citas del paciente.</li><li>Gestión de roles y permisos.</li><li>Auditoría de actividades y accesos.</li><li>Casos de uso que requieren acceso a información clínica.</li></ul><p><strong>Mecanismos de control arquitectónico</strong></p><ul><li>Autenticación centralizada mediante CU01.</li><li>Gestión de sesiones mediante tokens.</li><li>Autorización según el rol del usuario.</li><li>Comprobación de la identidad y propiedad de los recursos.</li><li>Derivación segura de contraseñas.</li><li>Expiración e invalidación de sesiones.</li><li>Registro de auditoría de autenticación.</li><li>Limitación del tamaño de las peticiones de autenticación.</li></ul><p><strong>Verificación y pruebas</strong></p><ul><li>Pruebas de autenticación con credenciales válidas e inválidas.</li><li>Pruebas de acceso autorizado y no autorizado.</li><li>Pruebas de expiración y cierre de sesión.</li><li>Pruebas de autorización sobre recursos de otros usuarios.</li><li>Verificación de los registros de auditoría de autenticación.</li></ul><p><strong>Estado:</strong> autenticación y autorización integradas con CU02–CU12. La auditoría clínica completa, el SSO corporativo real y los mecanismos de seguridad necesarios para producción requieren desarrollo o validación adicional.</p><h3>2.2. Fiabilidad</h3><p><strong>Requisitos y casos de uso relacionados</strong></p><ul><li>Gestión de citas y solicitudes.</li><li>Prescripción de pruebas diagnósticas.</li><li>Seguimientos periódicos.</li><li>Gestión de pacientes y agendas.</li></ul><p><strong>Mecanismos de control arquitectónico</strong></p><ul><li>Validación de las transiciones de estado de citas y solicitudes.</li><li>Separación entre entidades, repositorios y servicios.</li><li>Validación de las reglas de negocio.</li><li>Gestión de excepciones.</li><li>Prevención de operaciones duplicadas o incompatibles.</li><li>Control de concurrencia y baja lógica según los requisitos correspondientes.</li></ul><p><strong>Verificación y pruebas</strong></p><ul><li>Pruebas unitarias mediante JUnit.</li><li>Pruebas de transiciones de estado.</li><li>Pruebas de operaciones válidas e inválidas.</li><li>Pruebas de integración entre servicios.</li><li>Pruebas de concurrencia en reservas.</li><li>Pruebas de regresión antes de la entrega final.</li></ul><p><strong>Estado:</strong> existen pruebas automatizadas de las reglas de negocio y de integración. Las pruebas específicas de concurrencia y la regresión final deberán documentarse con sus correspondientes resultados.</p><h3>2.3. Usabilidad</h3><p><strong>Requisitos y casos de uso relacionados</strong></p><p>Todos los casos de uso que requieren interacción con el usuario mediante el módulo cliente.</p><p><strong>Mecanismos de control arquitectónico</strong></p><ul><li>Separación entre presentación y lógica de negocio.</li><li>Aplicación del patrón MVC como objetivo de diseño de las interfaces.</li><li>Adaptación de las funcionalidades a los perfiles de usuario.</li><li>Validación de los datos introducidos.</li><li>Mensajes claros ante errores y operaciones incorrectas.</li></ul><p><strong>Verificación y pruebas</strong></p><ul><li>Revisión de las interfaces y prototipos.</li><li>Pruebas de validación de entradas.</li><li>Pruebas de aceptación por perfil de usuario.</li><li>Comprobaciones manuales de los flujos de interacción.</li></ul><p><strong>Estado:</strong> se ha comprobado manualmente la interfaz de consola de CU01. La evaluación completa de la usabilidad de todas las interfaces permanece pendiente de verificación.</p><h3>2.4. Eficiencia en el rendimiento</h3><p><strong>Requisitos y casos de uso relacionados</strong></p><ul><li>CU04/RF04: Consulta del historial de pruebas.</li><li>Consulta de disponibilidad de agendas.</li><li>Gestión de listas de espera.</li><li>Generación de estadísticas e informes.</li></ul><p><strong>Mecanismos de control arquitectónico</strong></p><ul><li>Centralización de la lógica de negocio en el servidor.</li><li>Optimización de las consultas a los repositorios.</li><li>Separación de responsabilidades entre cliente y servidor.</li><li>Control del tamaño de las peticiones cuando corresponda.</li></ul><p><strong>Verificación y pruebas</strong></p><ul><li>Medición de tiempos de respuesta.</li><li>Pruebas con diferentes volúmenes de datos.</li><li>Evaluación del rendimiento de las consultas frecuentes.</li><li>Identificación de posibles cuellos de botella.</li></ul><p><strong>Estado:</strong> no se dispone en esta página de resultados cuantitativos de pruebas de carga o rendimiento. Deberán incorporarse cuando se realicen.</p><h3>2.5. Compatibilidad</h3><p><strong>Requisitos y casos de uso relacionados</strong></p><ul><li>Gestión de informes de pruebas.</li><li>Integración con sistemas hospitalarios externos.</li><li>Requisitos técnicos RT04, RT05 y RT06.</li></ul><p><strong>Mecanismos de control arquitectónico</strong></p><ul><li>Comunicación cliente-servidor mediante HTTP y JSON.</li><li>Programación orientada a interfaces.</li><li>Utilización del patrón Adaptador para desacoplar sistemas externos.</li><li>Previsión de integración mediante estándares hospitalarios DICOM, HL7 y FHIR.</li></ul><p><strong>Verificación y pruebas</strong></p><ul><li>Pruebas de contratos entre cliente y servidor.</li><li>Pruebas de intercambio de datos.</li><li>Validación de formatos.</li><li>Pruebas de integración mediante simuladores externos.</li></ul><p><strong>Estado:</strong> se dispone de pruebas de comunicación HTTP entre cliente y servidor. No se acredita todavía una integración real con sistemas hospitalarios mediante DICOM, HL7 o FHIR.</p><h3>2.6. Portabilidad</h3><p><strong>Requisitos y casos de uso relacionados</strong></p><p>Arquitectura general del sistema cliente-servidor, persistencia e integración con sistemas externos.</p><p><strong>Mecanismos de control arquitectónico</strong></p><ul><li>Utilización de Java 21.</li><li>Gestión de dependencias y construcción mediante Maven.</li><li>Separación del proyecto en los módulos cliente y servidor.</li><li>Interfaces de repositorio independientes de la implementación de persistencia.</li><li>Desacoplamiento de componentes mediante interfaces.</li></ul><p><strong>Verificación y pruebas</strong></p><ul><li>Compilación y empaquetado del proyecto mediante Maven.</li><li>Ejecución de las pruebas automatizadas.</li><li>Comprobación del funcionamiento en diferentes sistemas operativos.</li><li>Validación de builds y releases durante la fase de Transición.</li></ul><p><strong>Estado:</strong> se ha verificado la construcción del proyecto en Windows y mediante GitHub Actions en Ubuntu. La validación completa de instalación y distribución queda pendiente de las pruebas correspondientes.</p><h3>2.7. Mantenibilidad</h3><p><strong>Requisitos y casos de uso relacionados</strong></p><p>Arquitectura global del proyecto y funcionalidades de configuración y administración.</p><p><strong>Mecanismos de control arquitectónico</strong></p><ul><li>Proyecto Maven multimódulo.</li><li>Aplicación de principios SOLID y Clean Code como criterios de desarrollo.</li><li>Separación de dominio, persistencia, servicios y API.</li><li>Reutilización de componentes comunes.</li><li>Control de versiones mediante Git y GitHub.</li><li>Desarrollo en ramas feature.</li><li>Revisión del código mediante Pull Requests.</li><li>Registro de decisiones en DECISIONS.md.</li><li>Refactorización asistida por inteligencia artificial y supervisión humana.</li></ul><p><strong>Verificación y pruebas</strong></p><ul><li>Revisión por pares.</li><li>Compilación limpia mediante Maven.</li><li>Ejecución de pruebas unitarias y de integración.</li><li>Comprobación de la cobertura mediante JaCoCo.</li><li>Revisión de los cambios antes de integrarlos en develop.</li></ul><p><strong>Estado:</strong> se dispone de una arquitectura modular, pruebas automatizadas, integración continua y revisión de Pull Requests.</p><h3>2.8. Disponibilidad</h3><p><strong>Requisitos relacionados</strong></p><p>Servicios centrales del servidor, persistencia y requisitos técnicos RT01–RT04.</p><p><strong>Mecanismos de control arquitectónico</strong></p><ul><li>Desacoplamiento entre cliente y servidor.</li><li>Gestión de excepciones y errores de comunicación.</li><li>Tratamiento de respuestas HTTP incorrectas.</li><li>Política de copias de seguridad.</li><li>Control de versiones del código y la documentación.</li></ul><p><strong>Verificación y pruebas</strong></p><ul><li>Pruebas ante fallos de conexión.</li><li>Pruebas de recuperación del servicio.</li><li>Verificación de la restauración de copias de seguridad.</li><li>Comprobaciones de funcionamiento tras reinicios.</li></ul><p><strong>Estado:</strong> el proyecto utiliza actualmente persistencia en memoria. No se garantiza la recuperación de datos clínicos después de detener el servidor ni se acredita una disponibilidad propia de un entorno de producción.</p><h2>3. Herramientas de gestión de la calidad</h2><div><div><div>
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

</div></div></div><h2>9. Seguimiento y mejora continua</h2><p>La gestión de la calidad se revisará durante las iteraciones del proyecto.</p><p>Los defectos detectados deberán registrarse mediante GitHub Issues. Las correcciones se desarrollarán en ramas independientes y se integrarán mediante Pull Requests.</p><p>Los resultados de las pruebas, las métricas y las evidencias deberán actualizarse conforme avance el proyecto.</p><p>Los agentes de inteligencia artificial podrán utilizarse como apoyo al desarrollo, generación de pruebas y refactorización, manteniendo la revisión humana de los resultados.</p><h2>10. Referencias</h2><ul><li>Trabajo Teórico 1 — Planificación, Gestión de la Configuración y Gestión de Calidad. Grupo B101.</li><li>Catálogo de requisitos y casos de uso de la Wiki.</li><li><a href="https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/README.md"><span><span>README.md</span></span></a></li><li><a href="https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md"><span><span>DECISIONS.md</span></span></a></li><li><a href="https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/pom.xml"><span><span>Configuración Maven y JaCoCo</span></span></a></li><li><a href="https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/actions"><span><span>GitHub Actions</span></span></a></li><li><a href="https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues"><span><span>GitHub Issues</span></span></a></li></ul><!--EndFragment-->
</body>
</html>1. Introducción
El presente documento recoge la gestión de la calidad del sistema de radiodiagnóstico desarrollado por el grupo B101 para la asignatura Ingeniería del Software II.

Su objetivo es garantizar que el software desarrollado cumple los requisitos establecidos y presenta unas características adecuadas de seguridad, fiabilidad, usabilidad, eficiencia en el rendimiento, compatibilidad, portabilidad, mantenibilidad y disponibilidad.

La gestión de la calidad se realiza de forma transversal durante las fases de Inicio, Elaboración, Construcción y Transición de la metodología RADIT.

Este documento se basa en el apartado de Gestión de la Calidad del Trabajo Teórico 1 del proyecto y distingue los mecanismos previstos de las evidencias obtenidas durante el desarrollo.
2. Características de calidad
2.1. Seguridad
Requisitos y casos de uso relacionados
- CU01: Inicio de sesión.
- CU02/RF02: Gestión de citas del paciente.
- Gestión de roles y permisos.
- Auditoría de actividades y accesos.
- Casos de uso que requieren acceso a información clínica.
Mecanismos de control arquitectónico
- Autenticación centralizada mediante CU01.
- Gestión de sesiones mediante tokens.
- Autorización según el rol del usuario.
- Comprobación de la identidad y propiedad de los recursos.
- Derivación segura de contraseñas.
- Expiración e invalidación de sesiones.
- Registro de auditoría de autenticación.
- Limitación del tamaño de las peticiones de autenticación.
Verificación y pruebas
- Pruebas de autenticación con credenciales válidas e inválidas.
- Pruebas de acceso autorizado y no autorizado.
- Pruebas de expiración y cierre de sesión.
- Pruebas de autorización sobre recursos de otros usuarios.
- Verificación de los registros de auditoría de autenticación.
Estado: autenticación y autorización integradas con CU02–CU12. La auditoría clínica completa, el SSO corporativo real y los mecanismos de seguridad necesarios para producción requieren desarrollo o validación adicional.
2.2. Fiabilidad
Requisitos y casos de uso relacionados
- Gestión de citas y solicitudes.
- Prescripción de pruebas diagnósticas.
- Seguimientos periódicos.
- Gestión de pacientes y agendas.
Mecanismos de control arquitectónico
- Validación de las transiciones de estado de citas y solicitudes.
- Separación entre entidades, repositorios y servicios.
- Validación de las reglas de negocio.
- Gestión de excepciones.
- Prevención de operaciones duplicadas o incompatibles.
- Control de concurrencia y baja lógica según los requisitos correspondientes.
Verificación y pruebas
- Pruebas unitarias mediante JUnit.
- Pruebas de transiciones de estado.
- Pruebas de operaciones válidas e inválidas.
- Pruebas de integración entre servicios.
- Pruebas de concurrencia en reservas.
- Pruebas de regresión antes de la entrega final.
Estado: existen pruebas automatizadas de las reglas de negocio y de integración. Las pruebas específicas de concurrencia y la regresión final deberán documentarse con sus correspondientes resultados.
2.3. Usabilidad
Requisitos y casos de uso relacionados

Todos los casos de uso que requieren interacción con el usuario mediante el módulo cliente.

Mecanismos de control arquitectónico
- Separación entre presentación y lógica de negocio.
- Aplicación del patrón MVC como objetivo de diseño de las interfaces.
- Adaptación de las funcionalidades a los perfiles de usuario.
- Validación de los datos introducidos.
- Mensajes claros ante errores y operaciones incorrectas.
Verificación y pruebas
- Revisión de las interfaces y prototipos.
- Pruebas de validación de entradas.
- Pruebas de aceptación por perfil de usuario.
- Comprobaciones manuales de los flujos de interacción.
Estado: se ha comprobado manualmente la interfaz de consola de CU01. La evaluación completa de la usabilidad de todas las interfaces permanece pendiente de verificación.
2.4. Eficiencia en el rendimiento
Requisitos y casos de uso relacionados
- CU04/RF04: Consulta del historial de pruebas.
- Consulta de disponibilidad de agendas.
- Gestión de listas de espera.
- Generación de estadísticas e informes.
Mecanismos de control arquitectónico
- Centralización de la lógica de negocio en el servidor.
- Optimización de las consultas a los repositorios.
- Separación de responsabilidades entre cliente y servidor.
- Control del tamaño de las peticiones cuando corresponda.
Verificación y pruebas
- Medición de tiempos de respuesta.
- Pruebas con diferentes volúmenes de datos.
- Evaluación del rendimiento de las consultas frecuentes.
- Identificación de posibles cuellos de botella.
Estado: no se dispone en esta página de resultados cuantitativos de pruebas de carga o rendimiento. Deberán incorporarse cuando se realicen.
2.5. Compatibilidad
Requisitos y casos de uso relacionados
- Gestión de informes de pruebas.
- Integración con sistemas hospitalarios externos.
- Requisitos técnicos RT04, RT05 y RT06.
Mecanismos de control arquitectónico
- Comunicación cliente-servidor mediante HTTP y JSON.
- Programación orientada a interfaces.
- Utilización del patrón Adaptador para desacoplar sistemas externos.
- Previsión de integración mediante estándares hospitalarios DICOM, HL7 y FHIR.
Verificación y pruebas
- Pruebas de contratos entre cliente y servidor.
- Pruebas de intercambio de datos.
- Validación de formatos.
- Pruebas de integración mediante simuladores externos.
Estado: se dispone de pruebas de comunicación HTTP entre cliente y servidor. No se acredita todavía una integración real con sistemas hospitalarios mediante DICOM, HL7 o FHIR.
2.6. Portabilidad
Requisitos y casos de uso relacionados

Arquitectura general del sistema cliente-servidor, persistencia e integración con sistemas externos.

Mecanismos de control arquitectónico
- Utilización de Java 21.
- Gestión de dependencias y construcción mediante Maven.
- Separación del proyecto en los módulos cliente y servidor.
- Interfaces de repositorio independientes de la implementación de persistencia.
- Desacoplamiento de componentes mediante interfaces.
Verificación y pruebas
- Compilación y empaquetado del proyecto mediante Maven.
- Ejecución de las pruebas automatizadas.
- Comprobación del funcionamiento en diferentes sistemas operativos.
- Validación de builds y releases durante la fase de Transición.
Estado: se ha verificado la construcción del proyecto en Windows y mediante GitHub Actions en Ubuntu. La validación completa de instalación y distribución queda pendiente de las pruebas correspondientes.
2.7. Mantenibilidad
Requisitos y casos de uso relacionados

Arquitectura global del proyecto y funcionalidades de configuración y administración.

Mecanismos de control arquitectónico
- Proyecto Maven multimódulo.
- Aplicación de principios SOLID y Clean Code como criterios de desarrollo.
- Separación de dominio, persistencia, servicios y API.
- Reutilización de componentes comunes.
- Control de versiones mediante Git y GitHub.
- Desarrollo en ramas feature.
- Revisión del código mediante Pull Requests.
- Registro de decisiones en DECISIONS.md.
- Refactorización asistida por inteligencia artificial y supervisión humana.
Verificación y pruebas
- Revisión por pares.
- Compilación limpia mediante Maven.
- Ejecución de pruebas unitarias y de integración.
- Comprobación de la cobertura mediante JaCoCo.
- Revisión de los cambios antes de integrarlos en develop.
Estado: se dispone de una arquitectura modular, pruebas automatizadas, integración continua y revisión de Pull Requests.
2.8. Disponibilidad
Requisitos relacionados

Servicios centrales del servidor, persistencia y requisitos técnicos RT01–RT04.

Mecanismos de control arquitectónico
- Desacoplamiento entre cliente y servidor.
- Gestión de excepciones y errores de comunicación.
- Tratamiento de respuestas HTTP incorrectas.
- Política de copias de seguridad.
- Control de versiones del código y la documentación.
Verificación y pruebas
- Pruebas ante fallos de conexión.
- Pruebas de recuperación del servicio.
- Verificación de la restauración de copias de seguridad.
- Comprobaciones de funcionamiento tras reinicios.
Estado: el proyecto utiliza actualmente persistencia en memoria. No se garantiza la recuperación de datos clínicos después de detener el servidor ni se acredita una disponibilidad propia de un entorno de producción.
3. Herramientas de gestión de la calidad
Herramienta	Finalidad
JUnit	Pruebas unitarias y de integración.
Maven	Compilación, ejecución de pruebas y empaquetado.
Maven Surefire	Ejecución de las pruebas automatizadas y generación de resultados.
JaCoCo	Medición de la cobertura del código.
Maven Site	Generación de documentación e informes del proyecto.
GitHub Actions	Integración continua y verificación automática.
GitHub Issues	Seguimiento de tareas, defectos y requisitos.
Pull Requests	Revisión del código antes de su integración.
GitHub Wiki	Documentación del proyecto y de los procedimientos de calidad.


4. Estrategia de pruebas
Pruebas unitarias
Verifican de forma independiente las entidades, servicios, repositorios y componentes del cliente.
Pruebas de integración
Comprueban la comunicación entre componentes, la API HTTP, la autorización y la utilización de repositorios compartidos.
Pruebas de extremo a extremo (E2E)
Comprueban los principales flujos funcionales utilizando el cliente y el servidor conjuntamente.
Pruebas de regresión
Comprueban que las funcionalidades existentes continúan funcionando después de incorporar nuevos cambios.
Pruebas de aceptación
Permiten comprobar el cumplimiento de los requisitos y criterios de aceptación de cada caso de uso.
5. Métricas y criterios de calidad
Métrica	Criterio
Compilación del proyecto	Correcta.
Pruebas automatizadas	Todas las pruebas ejecutadas deben superarse.
Fallos en las pruebas	0.
Errores en las pruebas	0.
Cobertura de líneas JaCoCo	Objetivo mínimo configurado del 75 %.
Integración continua	GitHub Actions finalizado correctamente.
Revisión de código	Aprobación por otro miembro del equipo.
Trazabilidad	Asociación de requisitos, casos de uso, issues, ramas y Pull Requests.


El objetivo de cobertura se encuentra configurado en el POM del proyecto. Actualmente, JaCoCo utiliza haltOnFailure=false, por lo que es necesario revisar expresamente el resultado de cobertura aunque Maven finalice correctamente.
6. Procedimiento de verificación
Antes de integrar una funcionalidad se deberá:
1. Comprobar los requisitos y criterios de aceptación del caso de uso.
2. Implementar y revisar las pruebas correspondientes.
3. Ejecutar desde la raíz del proyecto:
   mvn clean verify
4. Comprobar que no existen fallos ni errores en las pruebas.
5. Revisar los resultados de cobertura de JaCoCo.
6. Actualizar la documentación y registrar las decisiones técnicas cuando corresponda.
7. Crear una Pull Request hacia develop.
8. Superar las comprobaciones de GitHub Actions.
9. Obtener la aprobación de otro integrante del equipo.
10. Integrar los cambios y actualizar las issues correspondientes.
Ningún miembro deberá aprobar su propia Pull Request.
7. Evidencias de calidad
Integración de CU01 con CU02–CU12
Fecha de verificación: 24/11/2026.
Módulo	Pruebas ejecutadas	Fallos	Errores
Servidor	249	0	0
Cliente	49	0	0
Total	298	0	0


Resultados:
- Compilación Maven: BUILD SUCCESS.
- Comprobaciones JaCoCo: superadas en ambos módulos.
- GitHub Actions: SUCCESS.
- Pull Request: aprobada y fusionada en develop.
- Pruebas de autenticación y autorización: superadas.
- Pruebas de integración cliente-servidor: superadas.
Evidencias:
- [Pull Request #28 — Integración de CU01–CU12](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/pull/28)
- [Ejecución de GitHub Actions](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/actions/runs/45468722044)
Estos resultados corresponden a la integración indicada y deberán actualizarse o ampliarse con las evidencias de las siguientes iteraciones.
8. Responsabilidades
Responsable	Funciones
Jefe de proyecto	Supervisar el cumplimiento de los objetivos de calidad.
Responsable de pruebas	Diseñar, ejecutar y comprobar las pruebas.
Desarrolladores	Implementar funcionalidades y sus pruebas correspondientes.
Responsable de gestión de la configuración	Mantener la integridad y trazabilidad de los elementos del proyecto.
Equipo de desarrollo	Revisar Pull Requests, detectar defectos y proponer mejoras.


9. Seguimiento y mejora continua
La gestión de la calidad se revisará durante las iteraciones del proyecto.

Los defectos detectados deberán registrarse mediante GitHub Issues. Las correcciones se desarrollarán en ramas independientes y se integrarán mediante Pull Requests.

Los resultados de las pruebas, las métricas y las evidencias deberán actualizarse conforme avance el proyecto.

Los agentes de inteligencia artificial podrán utilizarse como apoyo al desarrollo, generación de pruebas y refactorización, manteniendo la revisión humana de los resultados.
10. Referencias
- Trabajo Teórico 1 — Planificación, Gestión de la Configuración y Gestión de Calidad. Grupo B101.
- Catálogo de requisitos y casos de uso de la Wiki.
- [README.md](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/README.md)
- [DECISIONS.md](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/DECISIONS.md)
- [Configuración Maven y JaCoCo](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/blob/develop/pom.xml)
- [GitHub Actions](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/actions)
- [GitHub Issues](https://github.com/FernandoGL05/ISO26-ISO2-3B1.01/issues)