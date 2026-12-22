---
hide:
  - navigation
---

# UD5. Diagramas de clases e ingeniería inversa

| Propiedad | Detalle |
| :--- | :--- |
| **Resultado de aprendizaje** | [RA5. Genera diagramas de clases valorando su importancia en el desarrollo de aplicaciones y empleando las herramientas disponibles en el entorno.](../../guia/resultados-aprendizaje/ra5.md) |
| **Peso en el módulo** | **15 %** (`CE5a`–`CE5g`) |
| **Temas clave** | Fundamentos de POO (clases, objetos, encapsulación, herencia, polimorfismo, interfaces), herramientas y plugins UML (**PlantUML**, **Mermaid**, **StarUML**, diagramas en IntelliJ/VS Code), notación **UML 2.5** (visibilidad, multiplicidades, asociación, agregación, composición, dependencia, generalización, realización), **ingeniería directa** (UML → código) e **ingeniería inversa** (código → UML) |
| **Boletín práctico** | [Boletín UD5 — Actividades y casos prácticos](../../ejercicios/ud05.md) |

---

## 1. Fundamentos de POO y notación UML 2.5 de clases

El **diagrama de clases** es el principal diagrama estructural de **UML 2.5**: describe las clases de un sistema, sus atributos, sus operaciones y las relaciones estáticas que existen entre ellas.

### Anatomía de una clase UML

Cada clase se representa como un rectángulo con tres compartimentos:

1. **Nombre de la clase** (en *cursiva* si es abstracta, o con estereotipo `<<interface>>` / `<<enum>>`).
2. **Atributos:** `<visibilidad> <nombre>: <tipo> [= valorPorDefecto]`
3. **Métodos:** `<visibilidad> <nombre>(<param>: <tipo>): <tipoRetorno>`

| Símbolo UML | Visibilidad Java | Significado |
| :---: | :--- | :--- |
| **`+`** | `public` | Accesible desde cualquier clase |
| **`-`** | `private` | Accesible solo dentro de la propia clase (encapsulación) |
| **`#`** | `protected` | Accesible en la clase, el mismo paquete y subclases |
| **`~`** | *package-private* | Accesible únicamente dentro del mismo paquete |

*(Los miembros `static` se subrayan; las constantes se anotan en mayúsculas o con `{readOnly}`.)*

<iframe class="anatomy-embed" src="../../assets/ud05/relaciones-uml-clases.html" loading="lazy"></iframe>

---

## 2. Herramientas de modelado y plugins en el IDE

Existen dos grandes enfoques complementarios para crear diagramas de clases:

- **Herramientas visuales:** **StarUML**, **Visual Paradigm**, **draw.io / diagrams.net** y el visor UML nativo de IntelliJ IDEA Ultimate.
- ***Diagramas como código* (recomendado en Git):** **PlantUML** (mediante el plugin *PlantUML* en VS Code o *PlantUML Integration* en IntelliJ IDEA) y **Mermaid** (renderizado nativo en GitHub y en este portal Zensical).

```mermaid
classDiagram
    class Socio {
        -String dni
        -String nombre
        +prestarLibro(Libro) Prestamo
    }
    class Prestamo {
        -LocalDate fechaInicio
        -LocalDate fechaDevolucion
        +estaVencido() boolean
    }
    class Ejemplar {
        -String codigoBarras
        -boolean disponible
    }
    class Libro {
        -String isbn
        -String titulo
    }
    Socio "1" --> "0..*" Prestamo : realiza
    Prestamo "0..*" --> "1" Ejemplar : corresponde a
    Libro "1" *-- "1..*" Ejemplar : tiene
```

---

## 3. Ingeniería directa e ingeniería inversa

<iframe class="anatomy-embed" src="../../assets/ud05/ingenieria-directa-inversa.html" loading="lazy"></iframe>

- **Ingeniería directa (UML → Código):** parte de un diagrama de clases validado para generar automáticamente los esqueletos de clases, interfaces, atributos privados, constructores y firmas de métodos en Java (mediante StarUML, PlantUML/generadores o plantillas del IDE).
- **Ingeniería inversa (Código → UML):** analiza un proyecto Java ya escrito (código fuente `.java` o bytecode `.class`) para construir automáticamente su diagrama de clases actualizado, detectar acoplamientos indeseados y documentar proyectos heredados.

---

## 4. Actividades de la unidad

| Actividad | Enfoque | Criterios | Enlace |
| :---: | :--- | :---: | :---: |
| **Act. 1** | Instalación del plugin UML (**PlantUML**) en el IDE y comparativa de herramientas UML | `CE5a`, `CE5b`, `CE5c` | [Ir a Act. 1](../../ejercicios/ud05.md#act-1-entorno-herramientas-uml) |
| **Act. 2** | Interpretación rigurosa de un diagrama de clases UML 2.5 (visibilidad, relaciones y multiplicidades) | `CE5d` | [Ir a Act. 2](../../ejercicios/ud05.md#act-2-interpretacion-diagrama-clases) |
| **Act. 3** | Modelado completo desde especificaciones (Biblioteca / Gestión Escolar) en PlantUML | `CE5e` | [Ir a Act. 3](../../ejercicios/ud05.md#act-3-diseno-clases-especificaciones) |
| **Act. 4** | Ingeniería directa (UML → esqueletos Java) e ingeniería inversa (proyecto Java → diagrama UML) | `CE5f`, `CE5g` | [Ir a Act. 4](../../ejercicios/ud05.md#act-4-ingenieria-directa-inversa) |

---

## 5. Recursos y lecturas complementarias

- [PlantUML — Guía oficial de Diagramas de Clases](https://plantuml.com/es/class-diagram)
- [Manual de UML como código (PlantUML y Mermaid)](../../recursos/manuales/uml-plantuml-mermaid.md)
- [Vídeos explicativos de la UD5](../../recursos/videos.md#ud5-diagramas-de-clases-e-ingenieria-inversa)
