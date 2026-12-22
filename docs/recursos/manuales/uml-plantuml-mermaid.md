---
hide:
  - navigation
---

# Manual de UML como código (PlantUML y Mermaid)

Mantener diagramas UML en archivos de texto plano (`.puml` o bloques `mermaid`) permite versionarlos en **Git**, revisar cambios en *Pull Requests* y regenerar imágenes limpias sin desalineaciones manuales.

## Ejemplo rápido de diagrama de clases en PlantUML

```plantuml
@startuml
class Pedido {
  - id: Long
  - fecha: LocalDate
  + calcularTotal(): BigDecimal
}
class LineaPedido {
  - cantidad: int
  - precioUnitario: BigDecimal
  + subtotal(): BigDecimal
}
Pedido "1" *-- "1..*" LineaPedido : contiene
@enduml
```

## Convenciones obligatorias UML 2.5

- Visibilidad: `+` público, `-` privado, `#` protegido, `~` paquete.
- Herencia (`--|>`) frente a realización de interfaz (`..|>`).
- Composición (`*--`, ciclo de vida dependiente) frente a agregación (`o--`, partes independientes).

---

[:lucide-arrow-left: Volver a manuales adicionales](index.md)
