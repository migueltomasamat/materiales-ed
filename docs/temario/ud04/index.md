---
hide:
  - navigation
---

# UD4. Refactorización, Git y documentación

| Propiedad | Detalle |
| :--- | :--- |
| **Resultado de aprendizaje** | [RA4. Optimiza código empleando las herramientas disponibles en el entorno de desarrollo.](../../guia/resultados-aprendizaje/ra4.md) |
| **Peso en el módulo** | **20 %** (`CE4a`–`CE4g`) |
| **Temas clave** | *Code smells* y patrones de **refactorización** (Extract Method, Rename, Replace Magic Number, Extract Class, Guard Clauses), pruebas de regresión asociadas, **análisis estático** (**SonarLint / Checkstyle**), **control de versiones Git y GitHub** integrado en el IDE y generación de documentación técnica (**Javadoc**) |
| **Boletín práctico** | [Boletín UD4 — Actividades y casos prácticos](../../ejercicios/ud04.md) |

---

## 1. Refactorización y *Code Smells*

**Refactorizar** consiste en mejorar la estructura interna del código **sin alterar su comportamiento externo observable**. Su objetivo es pagar la deuda técnica, mejorar la legibilidad y reducir la probabilidad de futuros errores.

### *Code Smells* y patrones de refactorización más frecuentes

| *Code Smell* detectado | Patrón de refactorización | Acción asistida en IntelliJ / VS Code |
| :--- | :--- | :--- |
| **Método largo (*Long Method*)** | *Extract Method* | Seleccionar bloque → `Ctrl+Alt+M` / *Refactor → Extract Method* |
| **Nombres crípticos (`x`, `calc2`)** | *Rename Symbol* | `Shift+F6` (IntelliJ) / `F2` (VS Code) — actualiza todo el proyecto |
| **Números mágicos (`0.21`, `30`)** | *Replace Magic Number with Constant* | `Extract Constant` (`private static final BigDecimal IVA_GENERAL`) |
| **Condicionales anidados profundos** | *Replace Nested Conditional with Guard Clauses* | Retornos tempranos para casos borde |
| **Clase sobrecargada (*God Class*)** | *Extract Class / Move Method* | Separar responsabilidades (Principio de Responsabilidad Única) |

### Análisis estático configurable (**SonarLint** y **Checkstyle**)

Los analizadores estáticos inspeccionan el árbol sintáctico (AST) sin ejecutar el código para detectar vulnerabilidades, alta complejidad cognitiva, código muerto y desviaciones de estilo. Pueden configurarse mediante `checkstyle.xml` (por ejemplo, Google Java Style) o reglas personalizadas de SonarQube for IDE, excluyendo reglas justificadas por proyecto.

<iframe class="anatomy-embed" src="../../assets/ud04/ciclo-refactorizacion-segura.html" loading="lazy"></iframe>

---

## 2. Control de versiones integrado en el IDE (**Git y GitHub**)

Ninguna refactorización o desarrollo profesional se realiza sin **Git**:

- **Estados locales:** *Working Directory* → *Staging Area (`git add`)* → *Commit* en repositorio local → *Push* a remoto (**GitHub**).
- **Trabajo con ramas:** crear una rama por funcionalidad o refactorización (`feat/...`, `refactor/...`), inspeccionar diferencias visuales (*diff*) en el IDE, resolver conflictos con la herramienta de fusión en 3 vías y abrir un **Pull Request** verificado con pruebas automáticas (**GitHub Actions**).

<iframe class="anatomy-embed" src="../../assets/ud04/flujo-git-ramas-pr.html" loading="lazy"></iframe>

---

## 3. Documentación automática del código (**Javadoc**)

La documentación interna debe explicar el **contrato público** (qué hace una clase/método, sus parámetros, valor de retorno y excepciones lanzadas), no repetir lo obvio línea por línea.

```java
/**
 * Gestiona el cálculo de importes e impuestos de un pedido comercial.
 *
 * @author Miguel Ángel Tomás
 * @version 1.0
 */
public class Facturador {

    /**
     * Calcula el importe final aplicando el porcentaje de IVA indicado.
     *
     * @param baseImponible importe neto positivo antes de impuestos
     * @param porcentajeIva tipo impositivo en formato decimal (p. ej. 0.21)
     * @return importe total redondeado a dos decimales
     * @throws IllegalArgumentException si la base o el IVA son negativos
     */
    public BigDecimal calcularTotal(BigDecimal baseImponible, BigDecimal porcentajeIva) {
        // ...
    }
}
```

Generación directa desde Maven o desde el menú *Tools → Generate JavaDoc* del IDE:

```bash
mvn javadoc:javadoc   # Salida HTML completa en target/site/apidocs/index.html
```

---

## 4. Actividades de la unidad

| Actividad | Enfoque | Criterios | Enlace |
| :---: | :--- | :---: | :---: |
| **Act. 1** | Identificación de *code smells* y suite previa de pruebas JUnit 5 antes de refactorizar | `CE4a`, `CE4b` | [Ir a Act. 1](../../ejercicios/ud04.md#act-1-smells-pruebas-previas) |
| **Act. 2** | Configuración y auditoría estática con **SonarLint** y **Checkstyle** | `CE4c`, `CE4d` | [Ir a Act. 2](../../ejercicios/ud04.md#act-2-analisis-estatico-sonarlint) |
| **Act. 3** | Refactorización asistida paso a paso en el IDE manteniendo tests en verde | `CE4e`, `CE4b` | [Ir a Act. 3](../../ejercicios/ud04.md#act-3-refactorizacion-asistida) |
| **Act. 4** | Flujo profesional **Git + GitHub** en el IDE (ramas, conflicto en 3 vías y PR) y **Javadoc** | `CE4f`, `CE4g` | [Ir a Act. 4](../../ejercicios/ud04.md#act-4-git-ide-javadoc) |

---

## 5. Recursos y lecturas complementarias

- [Refactoring.Guru — Catálogo de patrones de refactorización](https://refactoring.guru/es/refactoring)
- [Manual de Git y GitHub profesional](../../recursos/manuales/git-github-profesional.md)
- [Vídeos explicativos de la UD4](../../recursos/videos.md#ud4-refactorizacion-git-y-documentacion)
