---
hide:
  - navigation
---

# UD3. Diseño de pruebas, depuración y JUnit 5

| Propiedad | Detalle |
| :--- | :--- |
| **Resultado de aprendizaje** | [RA3. Verifica el funcionamiento de programas, diseñando y realizando pruebas.](../../guia/resultados-aprendizaje/ra3.md) |
| **Peso en el módulo** | **20 %** (`CE3a`–`CE3h`) |
| **Temas clave** | Taxonomía de pruebas (unitarias, integración, sistema, aceptación, regresión), diseño de **casos de prueba** (clases de equivalencia, valores límite, cobertura de ramas y complejidad ciclomática), **depuración** (*breakpoints* condicionales, *watches*, *Call Stack*, modificación en vivo), pruebas automatizadas con **JUnit 5 + JaCoCo** y registro formal de incidencias |
| **Boletín práctico** | [Boletín UD3 — Actividades y casos prácticos](../../ejercicios/ud03.md) |

---

## 1. Tipos de pruebas y diseño formal de casos de prueba

Probar no consiste en «ejecutar el programa dos veces y ver que no explota». Las pruebas se clasifican según su **alcance** y su **visibilidad del código**:

- **Por alcance (pirámide de pruebas):** **Unitarias** (una clase/método aislado, rápidas y numerosas) → **Integración** (colaboración entre módulos/BD) → **Sistema / E2E** (aplicación completa) → **Aceptación** (validación con cliente) + **Regresión** (re-ejecución tras cada cambio).
- **Caja negra (funcionales):** se diseñan a partir de los requisitos sin mirar la implementación:
  - **Partición en clases de equivalencia:** dividir las entradas en rangos válidos e inválidos con comportamiento homogéneo.
  - **Análisis de valores límite:** probar exactamente las fronteras (`min - 1`, `min`, `min + 1`, `max - 1`, `max`, `max + 1`).
- **Caja blanca (estructurales):** se diseñan inspeccionando el código para garantizar **cobertura de sentencias**, **cobertura de ramas/decisiones** y caminos independientes según la **complejidad ciclomática** $V(G) = E - N + 2$.

<iframe class="anatomy-embed" src="../../assets/ud03/tecnicas-caja-negra-blanca.html" loading="lazy"></iframe>

---

## 2. Depuración profesional en el IDE

El **depurador (*debugger*)** permite pausar la JVM en cualquier instrucción y observar o alterar el estado real de la memoria:

- **Breakpoints de línea, condicionales y de excepción:** detener solo cuando `total < 0` o al lanzarse un `IllegalArgumentException`.
- **Control de ejecución:** *Step Over* (`F8`), *Step Into* (`F7`), *Step Out* (`Shift+F8`) y *Resume* (`F9`).
- **Inspección y modificación en vivo:** panel *Variables*, *Watches*, ***Evaluate Expression*** y ***Set Value*** para comprobar hipótesis sin recompilar.

<iframe class="anatomy-embed" src="../../assets/ud03/depuracion-breakpoints-stack.html" loading="lazy"></iframe>

---

## 3. Pruebas unitarias automatizadas con **JUnit 5** y cobertura **JaCoCo**

Cada prueba unitaria sigue el patrón **AAA (*Arrange – Act – Assert*)** y es completamente independiente del resto gracias a `@BeforeEach`:

```java
import static org.junit.jupiter.api.Assertions.*;
import org.junit.jupiter.api.*;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;

class CalculadoraTarifaTest {
    private CalculadoraTarifa calc;

    @BeforeEach
    void setUp() {
        calc = new CalculadoraTarifa();
    }

    @ParameterizedTest
    @DisplayName("Aplica descuento solo entre 18 y 65 años (valores límite)")
    @CsvSource({"17,false", "18,true", "19,true", "64,true", "65,true", "66,false"})
    void comprobarLimitesEdad(int edad, boolean esperado) {
        assertEquals(esperado, calc.tieneDescuento(edad));
    }

    @Test
    void rechazaEdadNegativaConExcepcion() {
        assertThrows(IllegalArgumentException.class, () -> calc.tieneDescuento(-1));
    }
}
```

Ejecuta la suite y genera el informe visual de cobertura de líneas y ramas:

```bash
mvn test jacoco:report
# Abrir target/site/jacoco/index.html
```

---

## 4. Documentación profesional de incidencias (*Bug Report*)

Cuando una prueba descubre un defecto, se registra (por ejemplo, en **GitHub Issues**) con una ficha reproducible:

1. **Título breve y preciso** + severidad/prioridad.
2. **Entorno:** versión JDK, rama/commit Git y SO.
3. **Pasos exactos para reproducir** (datos de entrada concretos).
4. **Resultado esperado** frente a **resultado real obtenido** (incluyendo *stack trace*).
5. **Test de regresión asociado** que falla antes del parche y pasa a verde tras la corrección.

---

## 5. Actividades de la unidad

| Actividad | Enfoque | Criterios | Enlace |
| :---: | :--- | :---: | :---: |
| **Act. 1** | Taxonomía de pruebas y tabla completa de casos (clases de equivalencia y valores límite) | `CE3a`, `CE3b` | [Ir a Act. 1](../../ejercicios/ud03.md#act-1-casos-prueba-equivalencia) |
| **Act. 2** | Laboratorio de depuración: *breakpoints* condicionales, *Call Stack* y modificación en vivo | `CE3c`, `CE3d`, `CE3e` | [Ir a Act. 2](../../ejercicios/ud03.md#act-2-depuracion-breakpoints) |
| **Act. 3** | Suite de pruebas unitarias **JUnit 5** (`@Test`, `@BeforeEach`, `assertThrows`, `@ParameterizedTest`) | `CE3f`, `CE3g` | [Ir a Act. 3](../../ejercicios/ud03.md#act-3-junit5-parametrizados) |
| **Act. 4** | Cobertura de ramas con **JaCoCo** y registro formal de incidencias en GitHub Issues | `CE3g`, `CE3h` | [Ir a Act. 4](../../ejercicios/ud03.md#act-4-jacoco-incidencias) |

---

## 6. Recursos y lecturas complementarias

- [JUnit 5 Official User Guide](https://junit.org/junit5/docs/current/user-guide/)
- [Manual de Maven, JUnit 5 y cobertura JaCoCo](../../recursos/manuales/maven-junit5-jacoco.md)
- [Vídeos explicativos de la UD3](../../recursos/videos.md#ud3-diseno-de-pruebas-depuracion-y-junit-5)
