---
hide:
  - navigation
---

# Manual de Maven, JUnit 5 y cobertura JaCoCo

## Estructura estándar de proyecto Java

```text
proyecto-ed/
├── pom.xml
└── src/
    ├── main/java/es/iespacomolla/app/
    └── test/java/es/iespacomolla/app/
```

## Configuración mínima de `pom.xml` (JDK 25 + JUnit 5 + JaCoCo)

```xml
<dependencies>
  <dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.11.4</version>
    <scope>test</scope>
  </dependency>
</dependencies>
```

## Comandos esenciales

```bash
mvn test                   # Compila y ejecuta todas las pruebas JUnit 5
mvn test jacoco:report     # Genera informe HTML en target/site/jacoco/index.html
mvn javadoc:javadoc        # Genera documentación HTML en target/site/apidocs/
```

---

[:lucide-arrow-left: Volver a manuales adicionales](index.md)
