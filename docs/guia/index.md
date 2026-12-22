---
hide:
  - navigation
---

# Guía didáctica

## Presentación

El Módulo Profesional de **Entornos de Desarrollo (`0487`)** es común a los Ciclos Formativos de Grado Superior en **Desarrollo de Aplicaciones Web (1.º DAW)** y **Desarrollo de Aplicaciones Multiplataforma (1.º DAM)**. Proporciona al alumnado el dominio de las herramientas y prácticas de ingeniería del software que acompañan todo el ciclo de vida de una aplicación: compilación y máquinas virtuales, configuración avanzada de **IDEs** (**IntelliJ IDEA** y **VS Code**), depuración paso a paso, diseño y automatización de **pruebas unitarias (JUnit 5 + JaCoCo)**, **refactorización** asistida, análisis estático (**SonarLint/Checkstyle**), **control de versiones con Git y GitHub**, documentación técnica (**Javadoc**) y modelado visual **UML 2.5**.

## Características del módulo profesional

| Característica | Detalle |
| :--- | :--- |
| **Código oficial** | `0487` — Entornos de desarrollo |
| **Normativa de referencia** | Real Decreto 686/2010 (DAW) · Real Decreto 450/2010 (DAM) · Orden 60/2012 (Comunitat Valenciana) |
| **Duración curricular** | 96 horas en el currículo de la Comunitat Valenciana (6 créditos ECTS) |
| **Distribución semanal** | 3 sesiones de 55 minutos en 1.º curso |
| **Ámbito profesional** | Herramientas de ingeniería, aseguramiento de la calidad (QA), control de versiones y diseño orientado a objetos |

## Metodología y entregas

La metodología combina teoría aplicada con práctica continua sobre proyectos reales de programación (**Java 25 LTS** y **Python/TypeScript**):

- **Bloque de fundamentos e IDEs (`UD1`–`UD2`):** comprensión real del proceso de compilación/ejecución nativa y en máquinas virtuales (JVM), junto con la personalización profesional de **VS Code** e **IntelliJ IDEA**, automatización de construcción (**Maven/Gradle**) y ejecución multilenguaje.
- **Bloque de calidad, pruebas y versiones (`UD3`–`UD4`):** diseño formal de casos de prueba (clases de equivalencia, valores límite, cobertura de ramas), depuración avanzada, pruebas automatizadas con **JUnit 5 + JaCoCo**, análisis estático, refactorización segura respaldada por tests, flujo **Git/GitHub** y generación de **Javadoc**.
- **Bloque de modelado UML (`UD5`–`UD6`):** diagramas estructurales de clases (generación de código e ingeniería inversa) y diagramas de comportamiento (casos de uso, secuencia, comunicación, actividades y estados) mediante herramientas gráficas y *diagramas como código* (**PlantUML / Mermaid**).

!!! info "Gestión de entregas, plazos y avisos de grupo"
    - Las entregas evaluables, plazos concretos, horarios de tutorías y fechas de pruebas de cada grupo se gestionan a través de la plataforma **Aules**.
    - Todo el código, pruebas unitarias y diagramas PlantUML deben versionarse con **Git y GitHub** siguiendo mensajes de *commit* claros y ramas de trabajo limpias.

## Contenidos del módulo profesional

| Unidad | Título | RA asociado | Peso del RA | Boletín |
| :---: | :--- | :---: | :---: | :---: |
| **UD1** | [Desarrollo de software y máquinas virtuales](../temario/ud01/index.md) | [RA1](resultados-aprendizaje/ra1.md) | 15 % | [Boletín UD1](../ejercicios/ud01.md) |
| **UD2** | [Instalación y explotación de IDEs](../temario/ud02/index.md) | [RA2](resultados-aprendizaje/ra2.md) | 15 % | [Boletín UD2](../ejercicios/ud02.md) |
| **UD3** | [Diseño de pruebas, depuración y JUnit 5](../temario/ud03/index.md) | [RA3](resultados-aprendizaje/ra3.md) | 20 % | [Boletín UD3](../ejercicios/ud03.md) |
| **UD4** | [Refactorización, Git y documentación](../temario/ud04/index.md) | [RA4](resultados-aprendizaje/ra4.md) | 20 % | [Boletín UD4](../ejercicios/ud04.md) |
| **UD5** | [Diagramas de clases e ingeniería inversa](../temario/ud05/index.md) | [RA5](resultados-aprendizaje/ra5.md) | 15 % | [Boletín UD5](../ejercicios/ud05.md) |
| **UD6** | [Diagramas de comportamiento UML](../temario/ud06/index.md) | [RA6](resultados-aprendizaje/ra6.md) | 15 % | [Boletín UD6](../ejercicios/ud06.md) |

## Contenidos mínimos

| Unidad / RA | Contenidos mínimos exigibles |
| :---: | :--- |
| **UD1 · [RA1](resultados-aprendizaje/ra1.md)** *(15 %)* | Diferenciar código fuente, objeto, ejecutable y *bytecode* en máquinas virtuales (JVM), fases del ciclo de vida del software y clasificación de lenguajes y herramientas. |
| **UD2 · [RA2](resultados-aprendizaje/ra2.md)** *(15 %)* | Instalar, configurar, actualizar y ampliar con plugins al menos dos IDEs (**IntelliJ IDEA** y **VS Code**), compilando proyectos Java y de otro lenguaje en ambos entornos. |
| **UD3 · [RA3](resultados-aprendizaje/ra3.md)** *(20 %)* | Diseñar casos de prueba (clases de equivalencia y valores límite), depurar con puntos de ruptura/expresiones e implementar pruebas unitarias automatizadas con **JUnit 5**. |
| **UD4 · [RA4](resultados-aprendizaje/ra4.md)** *(20 %)* | Aplicar patrones de refactorización seguros protegidos por pruebas, revisar código con analizador estático, usar **Git/GitHub** desde el IDE y generar documentación **Javadoc**. |
| **UD5 · [RA5](resultados-aprendizaje/ra5.md)** *(15 %)* | Trazar diagramas de clases UML 2.5 con visibilidad y relaciones correctas, generar esqueletos de código desde el diagrama y obtener diagramas mediante ingeniería inversa. |
| **UD6 · [RA6](resultados-aprendizaje/ra6.md)** *(15 %)* | Interpretar y elaborar diagramas de casos de uso, secuencia/interacción, actividades y máquinas de estados coherentes con requisitos funcionales reales. |

## Bibliografía recomendada

| Portada | Título | Autor/es | Editorial | Año | ISBN |
| :---: | :--- | :--- | :--- | :---: | :--- |
| [![Portada Entornos de desarrollo](../assets/bibliografia/pineiro-2022.svg){ .book-cover-thumb }](../recursos/bibliografia/pineiro-2022.md) | [**Entornos de desarrollo**](../recursos/bibliografia/pineiro-2022.md) | José Manuel Piñeiro Gómez | Ediciones Paraninfo | 2022 | `978-84-1366-524-5` |
| [![Portada Entornos de desarrollo (2.ª ed.)](../assets/bibliografia/sintesis-2024.svg){ .book-cover-thumb }](../recursos/bibliografia/sintesis-2024.md) | [**Entornos de desarrollo (2.ª ed.)**](../recursos/bibliografia/sintesis-2024.md) | Equipo Docente Editorial Síntesis | Editorial Síntesis | 2024 | `978-84-1357-494-3` |
| [![Portada Entornos de desarrollo (2.ª ed.)](../assets/bibliografia/ramos-2019.svg){ .book-cover-thumb }](../recursos/bibliografia/ramos-2019.md) | [**Entornos de desarrollo (2.ª ed.)**](../recursos/bibliografia/ramos-2019.md) | Alicia Ramos M.ª Jesús Ramos | Garceta Grupo Editorial | 2019 | `978-84-1728-962-1` |
| [![Portada Entornos de Desarrollo](../assets/bibliografia/casado-2012.svg){ .book-cover-thumb }](../recursos/bibliografia/casado-2012.md) | [**Entornos de Desarrollo**](../recursos/bibliografia/casado-2012.md) | Carlos Casado Iglesias | RA-MA Editorial | 2012 | `978-84-9964-169-0` |

## Evaluación

### Resultados de aprendizaje

| RA | Resultado de aprendizaje | Unidad | Peso en el módulo |
| :---: | :--- | :---: | :---: |
| [**RA1**](resultados-aprendizaje/ra1.md) | [Reconoce los elementos y herramientas que intervienen en el desarrollo de un programa informático, analizando sus características y las fases en las que actúan hasta llegar a su puesta en funcionamiento.](resultados-aprendizaje/ra1.md) | [UD1](../temario/ud01/index.md) | **15 %** |
| [**RA2**](resultados-aprendizaje/ra2.md) | [Evalúa entornos integrados de desarrollo, analizando, sus características para editar código fuente y generar ejecutables.](resultados-aprendizaje/ra2.md) | [UD2](../temario/ud02/index.md) | **15 %** |
| [**RA3**](resultados-aprendizaje/ra3.md) | [Verifica el funcionamiento de programas, diseñando y realizando pruebas.](resultados-aprendizaje/ra3.md) | [UD3](../temario/ud03/index.md) | **20 %** |
| [**RA4**](resultados-aprendizaje/ra4.md) | [Optimiza código empleando las herramientas disponibles en el entorno de desarrollo.](resultados-aprendizaje/ra4.md) | [UD4](../temario/ud04/index.md) | **20 %** |
| [**RA5**](resultados-aprendizaje/ra5.md) | [Genera diagramas de clases valorando su importancia en el desarrollo de aplicaciones y empleando las herramientas disponibles en el entorno.](resultados-aprendizaje/ra5.md) | [UD5](../temario/ud05/index.md) | **15 %** |
| [**RA6**](resultados-aprendizaje/ra6.md) | [Genera diagramas de comportamiento valorando su importancia en el desarrollo de aplicaciones y empleando las herramientas disponibles en el entorno.](resultados-aprendizaje/ra6.md) | [UD6](../temario/ud06/index.md) | **15 %** |
| **Total** | **6 resultados de aprendizaje** | **6 UDs** | **100 %** |

### Criterios de evaluación

Utiliza el filtro por **RA** o el buscador para consultar los **43 criterios de evaluación** oficiales (`RD 686/2010`) junto con su peso.

<div class="ce-filter-widget" data-ce-filter-widget>
  <div class="ce-filter-controls">
    <div class="ce-filter-pills" role="group" aria-label="Filtrar criterios por Resultado de Aprendizaje">
      <button type="button" class="ce-pill is-active" data-ra="ALL" aria-pressed="true">Todos (43)</button>
      <button type="button" class="ce-pill" data-ra="RA1" aria-pressed="false">RA1 (15 %)</button>
      <button type="button" class="ce-pill" data-ra="RA2" aria-pressed="false">RA2 (15 %)</button>
      <button type="button" class="ce-pill" data-ra="RA3" aria-pressed="false">RA3 (20 %)</button>
      <button type="button" class="ce-pill" data-ra="RA4" aria-pressed="false">RA4 (20 %)</button>
      <button type="button" class="ce-pill" data-ra="RA5" aria-pressed="false">RA5 (15 %)</button>
      <button type="button" class="ce-pill" data-ra="RA6" aria-pressed="false">RA6 (15 %)</button>
    </div>
    <div class="ce-filter-row">
      <input type="search" class="ce-search-input" placeholder="Buscar por código (ej. CE3f) o palabra clave..." aria-label="Buscar criterio de evaluación" />
      <div class="ce-summary" aria-live="polite">
        <span class="ce-badge">Criterios: <strong data-ce-count>43</strong></span>
        <span class="ce-badge">Peso en RA: <strong data-ce-ra-sum>—</strong></span>
        <span class="ce-badge">Peso global: <strong data-ce-global-sum>100,00 %</strong></span>
      </div>
    </div>
  </div>
  <div class="ce-ra-banner" hidden></div>
  <div class="ce-table-wrap">
    <table class="ce-table">
      <thead>
        <tr>
          <th>RA</th>
          <th>Código</th>
          <th>Criterio de evaluación</th>
          <th class="num">Peso en RA</th>
          <th class="num">Peso global</th>
        </tr>
      </thead>
      <tbody>
        <tr data-ra="RA1" data-peso-ra="16.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1a</td><td>Se ha reconocido la relación de los programas con los componentes del sistema informático: memoria, procesador y periféricos, entre otros.</td><td class="num">16 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="18.00" data-peso-global="2.70"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1b</td><td>Se han identificado las fases de desarrollo de una aplicación informática.</td><td class="num">18 %</td><td class="num">2,70 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="18.00" data-peso-global="2.70"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1c</td><td>Se han diferenciado los conceptos de código fuente, código objeto y código ejecutable.</td><td class="num">18 %</td><td class="num">2,70 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="18.00" data-peso-global="2.70"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1d</td><td>Se han reconocido las características de la generación de código intermedio para su ejecución en máquinas virtuales.</td><td class="num">18 %</td><td class="num">2,70 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="15.00" data-peso-global="2.25"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1e</td><td>Se han clasificado los lenguajes de programación.</td><td class="num">15 %</td><td class="num">2,25 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="15.00" data-peso-global="2.25"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1f</td><td>Se ha evaluado la funcionalidad ofrecida por las herramientas utilizadas en programación.</td><td class="num">15 %</td><td class="num">2,25 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="16.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2a</td><td>Se han instalado entornos de desarrollo, propietarios y libres.</td><td class="num">16 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2b</td><td>Se han añadido y eliminado módulos en el entorno de desarrollo.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="16.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2c</td><td>Se ha personalizado y automatizado el entorno de desarrollo.</td><td class="num">16 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2d</td><td>Se ha configurado el sistema de actualización del entorno de desarrollo.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2e</td><td>Se han generado ejecutables a partir de código fuente de diferentes lenguajes en un mismo entorno de desarrollo.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2f</td><td>Se han generado ejecutables a partir de un mismo código fuente con varios entornos de desarrollo.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2g</td><td>Se han identificado las características comunes y específicas de diversos entornos de desarrollo.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="10.00" data-peso-global="2.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3a</td><td>Se han identificado los diferentes tipos de pruebas.</td><td class="num">10 %</td><td class="num">2,00 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="14.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3b</td><td>Se han definido casos de prueba.</td><td class="num">14 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="10.00" data-peso-global="2.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3c</td><td>Se han identificado las herramientas de depuración y prueba de aplicaciones ofrecidas por el entorno de desarrollo.</td><td class="num">10 %</td><td class="num">2,00 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="14.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3d</td><td>Se han utilizado herramientas de depuración para definir puntos de ruptura y seguimiento.</td><td class="num">14 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="12.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3e</td><td>Se han utilizado las herramientas de depuración para examinar y modificar el comportamiento de un programa en tiempo de ejecución.</td><td class="num">12 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="16.00" data-peso-global="3.20"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3f</td><td>Se han efectuado pruebas unitarias de clases y funciones.</td><td class="num">16 %</td><td class="num">3,20 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="14.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3g</td><td>Se han implementado pruebas automáticas.</td><td class="num">14 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="10.00" data-peso-global="2.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3h</td><td>Se han documentado las incidencias detectadas.</td><td class="num">10 %</td><td class="num">2,00 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="14.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4a</td><td>Se han identificado los patrones de refactorización más usuales.</td><td class="num">14 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="14.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4b</td><td>Se han elaborado las pruebas asociadas a la refactorización.</td><td class="num">14 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="14.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4c</td><td>Se ha revisado el código fuente usando un analizador de código.</td><td class="num">14 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="12.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4d</td><td>Se han identificado las posibilidades de configuración de un analizador de código.</td><td class="num">12 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="16.00" data-peso-global="3.20"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4e</td><td>Se han aplicado patrones de refactorización con las herramientas que proporciona el entorno de desarrollo.</td><td class="num">16 %</td><td class="num">3,20 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="18.00" data-peso-global="3.60"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4f</td><td>Se ha realizado el control de versiones integrado en el entorno de desarrollo.</td><td class="num">18 %</td><td class="num">3,60 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="12.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4g</td><td>Se han utilizado herramientas del entorno de desarrollo para documentar las clases.</td><td class="num">12 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5a</td><td>Se han identificado los conceptos básicos de la programación orientada a objetos.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5b</td><td>Se ha instalado el módulo del entorno integrado de desarrollo que permite la utilización de diagramas de clases.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5c</td><td>Se han identificado las herramientas para la elaboración de diagramas de clases.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5d</td><td>Se ha interpretado el significado de diagramas de clases.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="18.00" data-peso-global="2.70"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5e</td><td>Se han trazado diagramas de clases a partir de las especificaciones de las mismas.</td><td class="num">18 %</td><td class="num">2,70 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="16.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5f</td><td>Se ha generado código a partir de un diagrama de clases.</td><td class="num">16 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="16.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5g</td><td>Se ha generado un diagrama de clases mediante ingeniería inversa.</td><td class="num">16 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6a</td><td>Se han identificado los distintos tipos de diagramas de comportamiento.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6b</td><td>Se ha reconocido el significado de los diagramas de casos de uso.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6c</td><td>Se han interpretado diagramas de interacción.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6d</td><td>Se han elaborado diagramas de interacción sencillos.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6e</td><td>Se ha interpretado el significado de diagramas de actividades.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6f</td><td>Se han elaborado diagramas de actividades sencillos.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6g</td><td>Se han interpretado diagramas de estados.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6h</td><td>Se han planteado diagramas de estados sencillos.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr class="ce-empty-row" hidden>
          <td colspan="5">No hay criterios de evaluación que coincidan con el filtro seleccionado.</td>
        </tr>
      </tbody>
      <tfoot>
        <tr>
          <td colspan="3">Total visible</td>
          <td class="num" data-ce-foot-ra>—</td>
          <td class="num" data-ce-foot-global>100,00 %</td>
        </tr>
      </tfoot>
    </table>
  </div>
</div>

### Instrumentos de evaluación

| Instrumento | Descripción | Ficha |
| :--- | :--- | :---: |
| [**Pruebas objetivas**](instrumentos/pruebas-objetivas.md) | Exámenes teóricos y prácticos individuales sobre compilación, pruebas JUnit 5, Git y UML | [Ver detalle](instrumentos/pruebas-objetivas.md) |
| [**Actividades entregables**](instrumentos/actividades-entregables.md) | Boletines prácticos, suites JUnit 5, repositorios Git refactorizados y diagramas UML en Aules/GitHub | [Ver detalle](instrumentos/actividades-entregables.md) |
| [**Observación directa**](instrumentos/observacion-directa.md) | Seguimiento diario en el aula del uso del depurador, disciplina de commits y rigor técnico | [Ver detalle](instrumentos/observacion-directa.md) |
| [**Exposiciones y defensa**](instrumentos/exposiciones.md) | Defensa en vivo de refactorizaciones, cobertura de pruebas y modelos UML elaborados | [Ver detalle](instrumentos/exposiciones.md) |

## Contacto del profesor

| Campo | Información |
| :--- | :--- |
| **Docente** | Miguel Ángel Tomás Amat |
| **Centro** | IES Poeta Paco Mollà (Petrer) |
| **Correo electrónico** | `migueltomas.informatica@iespacomolla.es` |
| **GitHub** | [github.com/migueltomasamat](https://github.com/migueltomasamat) |
| **Tutorías y avisos de grupo** | Consultar horarios y convocatorias actualizadas en **Aules** |
