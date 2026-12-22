---
hide:
  - navigation
---

# UD2. Instalación y explotación de IDEs

| Propiedad | Detalle |
| :--- | :--- |
| **Resultado de aprendizaje** | [RA2. Evalúa entornos integrados de desarrollo, analizando, sus características para editar código fuente y generar ejecutables.](../../guia/resultados-aprendizaje/ra2.md) |
| **Peso en el módulo** | **15 %** (`CE2a`–`CE2g`) |
| **Temas clave** | Comparativa de IDEs libres y propietarios (**IntelliJ IDEA**, **VS Code**, Eclipse, NetBeans), arquitectura basada en plugins y LSP, personalización y automatización (plantillas, `tasks.json`, Maven/Gradle), política de actualizaciones y compilación multilenguaje y multi-IDE |
| **Boletín práctico** | [Boletín UD2 — Actividades y casos prácticos](../../ejercicios/ud02.md) |

---

## 1. Funciones y comparativa de Entornos Integrados de Desarrollo (IDE)

Un **IDE (*Integrated Development Environment*)** unifica en una sola herramienta: editor inteligente con análisis semántico (AST/LSP), compilación y gestión de dependencias, depurador interactivo, ejecutor de pruebas, cliente Git y extensiones de modelado/calidad.

| Entorno | Licencia | Puntos fuertes | Uso habitual en DAW/DAM |
| :--- | :--- | :--- | :--- |
| **IntelliJ IDEA Community** | Libre (Apache 2.0) | Mejor refactorización Java, análisis estático profundo, depurador y soporte Maven/Gradle nativo | IDE principal para **Java / Kotlin** |
| **IntelliJ IDEA Ultimate** | Propietaria *(gratuita con correo educativo)* | Añade soporte avanzado Spring, bases de datos, UML visual y JavaScript/TypeScript | Proyectos empresariales completos |
| **Visual Studio Code** | Núcleo OSS (MIT) + binarios Microsoft | Ultraligero, multilenguaje vía **LSP**, devcontainers y extensiones para web, Python y Java | IDE principal para **web/HTML/JS/Python** y multilenguaje |
| **Eclipse / Apache NetBeans** | Software libre | Alternativas clásicas multiplataforma para Java/PHP | Referencia histórica y proyectos heredados |

<iframe class="anatomy-embed" src="../../assets/ud02/arquitectura-ide-moderno.html" loading="lazy"></iframe>

---

## 2. Instalación, gestión de módulos/plugins y actualizaciones

### Instalación limpia y reproducible

1. Instala un **JDK LTS** verificado (**Eclipse Temurin 25 LTS** o **21 LTS**) comprobando `java -version` y `javac -version`.
2. Instala **IntelliJ IDEA** (recomendado mediante **JetBrains Toolbox** para controlar versiones estables y evitar ramas beta EAP) y **Visual Studio Code**.
3. Instala solo los **plugins/extensiones necesarios** (evita sobrecargar memoria con extensiones redundantes):
   - En **VS Code:** *Extension Pack for Java*, *Python*, *PlantUML*, *SonarQube for IDE (SonarLint)* y *GitLens*.
   - En **IntelliJ IDEA:** *SonarQube for IDE*, *PlantUML Integration* y *CheckStyle-IDEA*.

### Personalización y automatización profesional

- **Formateo compartido (`.editorconfig`):** garantiza sangría, codificación UTF-8 y finales de línea `LF` idénticos entre IntelliJ y VS Code.
- **Plantillas vivas (*Live Templates* / *Snippets*):** `psvm`, `sout`, `fori` y plantillas propias de tests JUnit.
- **Automatización declarativa:** usar **`pom.xml` (Maven)** o `.vscode/tasks.json` para que compilar y empaquetar no dependa de botones locales del IDE.

---

## 3. Generación de ejecutables multilenguaje y portabilidad multi-IDE

<iframe class="anatomy-embed" src="../../assets/ud02/build-multilenguaje-ide.html" loading="lazy"></iframe>

Un desarrollador profesional debe ser capaz tanto de **compilar distintos lenguajes en un mismo IDE** (p. ej. Java, Python y C en VS Code) como de **abrir y compilar el mismo proyecto Java en dos IDEs distintos** (IntelliJ IDEA y VS Code) sin errores, apoyándose en el estándar de **Maven**:

```bash
# Compilar y generar JAR ejecutable desde cualquier IDE o terminal
mvn clean package
java -jar target/app-demo-1.0.0.jar
```

---

## 4. Actividades de la unidad

| Actividad | Enfoque | Criterios | Enlace |
| :---: | :--- | :---: | :---: |
| **Act. 1** | Instalación comparada de **IntelliJ IDEA** (Community/Ultimate) y **VS Code** + política de actualizaciones | `CE2a`, `CE2d`, `CE2g` | [Ir a Act. 1](../../ejercicios/ud02.md#act-1-instalacion-actualizaciones-ides) |
| **Act. 2** | Gestión de plugins/extensiones, `.editorconfig`, *snippets* y automatización (`tasks.json`/Maven) | `CE2b`, `CE2c` | [Ir a Act. 2](../../ejercicios/ud02.md#act-2-plugins-personalizacion-automatizacion) |
| **Act. 3** | Compilación multilenguaje (Java + C + Python) en un mismo IDE (VS Code) | `CE2e` | [Ir a Act. 3](../../ejercicios/ud02.md#act-3-multilenguaje-mismo-ide) |
| **Act. 4** | Portabilidad real: mismo proyecto Maven compilado a JAR ejecutable en IntelliJ IDEA y VS Code | `CE2f`, `CE2g` | [Ir a Act. 4](../../ejercicios/ud02.md#act-4-mismo-proyecto-varios-ides) |

---

## 5. Recursos y lecturas complementarias

- [IntelliJ IDEA Documentation](https://www.jetbrains.com/help/idea/)
- [Visual Studio Code — Java & Tasks Documentation](https://code.visualstudio.com/docs/java/java-tutorial)
- [Manual de Maven, JUnit 5 y JaCoCo](../../recursos/manuales/maven-junit5-jacoco.md)
- [Vídeos explicativos de la UD2](../../recursos/videos.md#ud2-instalacion-y-explotacion-de-ides)
