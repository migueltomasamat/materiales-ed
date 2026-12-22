---
hide:
  - navigation
---

# UD1. Desarrollo de software y máquinas virtuales

| Propiedad | Detalle |
| :--- | :--- |
| **Resultado de aprendizaje** | [RA1. Reconoce los elementos y herramientas que intervienen en el desarrollo de un programa informático, analizando sus características y las fases en las que actúan hasta llegar a su puesta en funcionamiento.](../../guia/resultados-aprendizaje/ra1.md) |
| **Peso en el módulo** | **15 %** (`CE1a`–`CE1f`) |
| **Temas clave** | Relación programa–hardware (CPU, RAM, E/S), ciclo de vida del software (cascada, iterativo, ágil/Scrum), código fuente/objeto/ejecutable, compilación nativa frente a *bytecode* y máquinas virtuales (**JVM / HotSpot JIT**), clasificación de lenguajes y herramientas de ingeniería |
| **Boletín práctico** | [Boletín UD1 — Actividades y casos prácticos](../../ejercicios/ud01.md) |

---

## 1. El programa informático y su relación con el hardware

Un **programa informático** es una secuencia finita y precisa de instrucciones que el sistema operativo carga desde almacenamiento secundario (SSD/NVMe) hacia la **memoria RAM** para que la **CPU** las ejecute en ciclos *fetch–decode–execute*, interactuando con **periféricos** (teclado, pantalla, red, disco) mediante llamadas al sistema (*syscalls*).

- **Pila (*Stack*):** almacena marcos de llamada de funciones y variables locales; rápida y de tamaño acotado.
- **Montón (*Heap*):** almacena objetos creados dinámicamente (`new Pedido(...)`); gestionada manualmente (C/C++), por propiedad en compilación (Rust) o mediante **recolector de basura (*Garbage Collector*)** en Java/Python/JS.

---

## 2. Código fuente, código objeto, ejecutable y máquinas virtuales

El código legible que escribe el desarrollador (**código fuente**) debe traducirse a instrucciones comprensibles por la máquina. Existen tres modelos principales:

| Modelo | Proceso de traducción | Ejemplos | Ventaja principal |
| :--- | :--- | :--- | :--- |
| **Compilado nativo** | Fuente → Preprocesador → Compilador → **Código objeto (`.o`)** → Enlazador (*linker*) → **Ejecutable nativo** | C, C++, Rust, Go | Rendimiento máximo y sin máquina virtual |
| **Híbrido / Máquina Virtual** | Fuente → Compilador (`javac`) → **Código intermedio (*bytecode* `.class`/`.jar`)** → **JVM + compilador JIT** | **Java 25**, Kotlin, C# (.NET CLR) | Portabilidad multiplataforma + alta velocidad JIT |
| **Interpretado** | Fuente → Intérprete (o bytecode efímero en memoria) | Python, PHP, JavaScript (V8) | Iteración inmediata y gran agilidad en scripts |

<iframe class="anatomy-embed" src="../../assets/ud01/compilacion-nativa-vs-jvm.html" loading="lazy"></iframe>

### Ejemplo práctico en consola: del `.java` al *bytecode* de la JVM

```bash
# 1. Compilar código fuente a código intermedio (bytecode)
javac HolaDaw.java

# 2. Inspeccionar las instrucciones reales de la máquina virtual JVM
javap -c HolaDaw

# 3. Ejecutar sobre la JVM (independiente del SO y arquitectura)
java HolaDaw
```

---

## 3. Fases del ciclo de vida del software y modelos de desarrollo

Construir software profesional va mucho más allá de escribir código:

1. **Análisis de requisitos:** recoge qué necesita el usuario (requisitos funcionales) y con qué calidad/restricciones (requisitos no funcionales: rendimiento, seguridad, RGPD).
2. **Diseño:** define arquitectura de capas, base de datos, contratos de API y diagramas UML.
3. **Codificación:** implementación limpia, modular y versionada en Git.
4. **Pruebas (QA):** validación unitaria, de integración, sistema y aceptación.
5. **Documentación y despliegue:** manuales técnicos/de usuario y puesta en producción reproducible.
6. **Explotación y mantenimiento:** representa entre el **60 % y 70 % del coste total** del ciclo de vida (mantenimiento *correctivo*, *adaptativo*, *perfectivo* y *preventivo*).

<iframe class="anatomy-embed" src="../../assets/ud01/ciclo-vida-software.html" loading="lazy"></iframe>

---

## 4. Clasificación de lenguajes y ecosistema de herramientas

- **Por nivel de abstracción:** bajo nivel (ensamblador), nivel medio (C) y alto nivel (Java, Python, TypeScript, Rust).
- **Por paradigma:** imperativo/estructurado, **orientado a objetos (POO)**, funcional y declarativo (SQL, HTML/CSS).
- **Por tipado:** estático frente a dinámico; fuerte frente a débil.
- **Herramientas clave de programación:** editores/IDEs, compiladores e intérpretes, gestores de construcción y dependencias (**Maven**, **Gradle**, `npm`, `uv`), depuradores, *frameworks* de pruebas (**JUnit 5**, `pytest`), analizadores estáticos (**SonarLint**, Checkstyle), control de versiones (**Git**) y herramientas de modelado (**PlantUML**).

---

## 5. Actividades de la unidad

| Actividad | Enfoque | Criterios | Enlace |
| :---: | :--- | :---: | :---: |
| **Act. 1** | Relación programa–CPU/RAM/periféricos y fases del ciclo de vida (Cascada vs. Ágil) | `CE1a`, `CE1b` | [Ir a Act. 1](../../ejercicios/ud01.md#act-1-hardware-ciclo-vida) |
| **Act. 2** | Compilación nativa (C: `.c` → `.o` → binario) frente a *bytecode* JVM (`javac` + `javap`) | `CE1c`, `CE1d` | [Ir a Act. 2](../../ejercicios/ud01.md#act-2-compilacion-nativa-jvm) |
| **Act. 3** | Clasificación de lenguajes modernos y mapa de herramientas del desarrollador | `CE1e`, `CE1f` | [Ir a Act. 3](../../ejercicios/ud01.md#act-3-lenguajes-herramientas) |

---

## 6. Recursos y lecturas complementarias

- [OpenJDK — Java Virtual Machine Specification](https://docs.oracle.com/javase/specs/)
- [Vídeos explicativos de la UD1](../../recursos/videos.md#ud1-desarrollo-de-software-y-maquinas-virtuales)
