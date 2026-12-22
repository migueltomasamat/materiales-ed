---
hide:
  - navigation
---

# UD6. Diagramas de comportamiento UML

| Propiedad | Detalle |
| :--- | :--- |
| **Resultado de aprendizaje** | [RA6. Genera diagramas de comportamiento valorando su importancia en el desarrollo de aplicaciones y empleando las herramientas disponibles en el entorno.](../../guia/resultados-aprendizaje/ra6.md) |
| **Peso en el módulo** | **15 %** (`CE6a`–`CE6h`) |
| **Temas clave** | Taxonomía de diagramas de comportamiento UML 2.5, **casos de uso** (actores, límite del sistema, `<<include>>`, `<<extend>>`, generalización), **diagramas de interacción** (**secuencia** y **comunicación/colaboración**), **diagramas de actividades** (decisiones, *fork/join*, carriles *swimlanes*) y **diagramas de estados** (eventos, guardas y acciones) |
| **Boletín práctico** | [Boletín UD6 — Actividades y casos prácticos](../../ejercicios/ud06.md) |

---

## 1. Taxonomía de diagramas de comportamiento en UML 2.5

Mientras los diagramas de clases muestran la **estructura estática**, los **diagramas de comportamiento** modelan **cómo evoluciona e interactúa el sistema en el tiempo**:

| Diagrama | Pregunta clave que responde | Cuándo utilizarlo |
| :--- | :--- | :--- |
| **Casos de uso** | *¿Qué puede hacer cada tipo de usuario con el sistema?* | Toma de requisitos inicial y alcance con el cliente |
| **Secuencia** *(Interacción)* | *¿Qué mensajes intercambian los objetos y en qué orden temporal?* | Diseñar APIs, servicios y casos de uso complejos |
| **Comunicación / Colaboración** *(Interacción)* | *¿Qué objetos colaboran estructuralmente y en qué secuencia numerada?* | Visualizar enlaces entre objetos y numeración de mensajes |
| **Actividades** | *¿Qué flujo de pasos, decisiones y tareas paralelas sigue un proceso?* | Procesos de negocio, *workflows* y algoritmos complejos |
| **Estados** | *¿Por qué estados pasa una entidad concreta ante distintos eventos?* | Ciclo de vida de pedidos, reservas, sesiones o pagos |

---

## 2. Casos de uso y diagramas de interacción (Secuencia y Comunicación)

<iframe class="anatomy-embed" src="../../assets/ud06/casos-uso-y-secuencia.html" loading="lazy"></iframe>

### Ejemplo en Mermaid de diagrama de secuencia con fragmento `alt`

```mermaid
sequenceDiagram
    actor Cliente
    participant Web as PortalWeb
    participant Pago as PasarelaPago
    participant BD as BaseDatos

    Cliente->>Web: confirmarPedido(carrito)
    Web->>Pago: cobrar(importe, tarjeta)
    alt Pago autorizado
        Pago-->>Web: OK (idTransaccion)
        Web->>BD: guardarPedido(PAGADO)
        Web-->>Cliente: Confirmación y factura
    else Pago rechazado
        Pago-->>Web: Error fondos insuficientes
        Web-->>Cliente: Mostrar aviso de reintento
    end
```

En un **diagrama de comunicación (antes colaboración)** se representan exactamente los mismos objetos y mensajes del escenario, pero poniendo el foco en los **enlaces estructurales** y numerando jerárquicamente cada llamada (`1: confirmarPedido()`, `1.1: cobrar()`, `1.2: guardarPedido()`).

---

## 3. Diagramas de actividades y máquinas de estados

<iframe class="anatomy-embed" src="../../assets/ud06/actividades-y-estados.html" loading="lazy"></iframe>

### Ejemplo en Mermaid de diagrama de estados (`Pedido`)

```mermaid
stateDiagram-v2
    [*] --> Borrador
    Borrador --> PendientePago : confirmar [lineas > 0]
    PendientePago --> Pagado : pagoOk / generarFactura()
    PendientePago --> Cancelado : expirarPlazo
    Pagado --> Enviado : despachar / enviarTracking()
    Enviado --> Entregado : confirmarRecepcion
    Pagado --> Reembolsado : cancelarPedido / devolverImporte()
    Entregado --> [*]
    Cancelado --> [*]
    Reembolsado --> [*]
```

---

## 4. Actividades de la unidad

| Actividad | Enfoque | Criterios | Enlace |
| :---: | :--- | :---: | :---: |
| **Act. 1** | Clasificación de diagramas de comportamiento y modelado completo de **Casos de Uso** | `CE6a`, `CE6b` | [Ir a Act. 1](../../ejercicios/ud06.md#act-1-casos-uso) |
| **Act. 2** | Interpretación y elaboración de **diagramas de interacción** (Secuencia + Comunicación) | `CE6c`, `CE6d` | [Ir a Act. 2](../../ejercicios/ud06.md#act-2-interaccion-secuencia-colaboracion) |
| **Act. 3** | Interpretación y elaboración de **diagramas de actividades** con carriles y *fork/join* | `CE6e`, `CE6f` | [Ir a Act. 3](../../ejercicios/ud06.md#act-3-diagrama-actividades) |
| **Act. 4** | Interpretación y elaboración de **diagramas de estados** con guardas y acciones | `CE6g`, `CE6h` | [Ir a Act. 4](../../ejercicios/ud06.md#act-4-diagrama-estados) |

---

## 5. Recursos y lecturas complementarias

- [PlantUML — Casos de Uso, Secuencia, Actividades y Estados](https://plantuml.com/es/sequence-diagram)
- [Manual de UML como código (PlantUML y Mermaid)](../../recursos/manuales/uml-plantuml-mermaid.md)
- [Vídeos explicativos de la UD6](../../recursos/videos.md#ud6-diagramas-de-comportamiento-uml)
