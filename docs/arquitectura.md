# Arquitectura

> 🚧 En construcción: diagrama del diseño previsto.

```mermaid
flowchart TD
  A["Familia envia foto del comprobante por Telegram"] --> B["n8n recibe la imagen e identifica familia y pensiones pendientes"]
  B --> C["Modelo de vision lee monto, fecha, referencia, titular y confianza"]
  C --> D{"Reglas en codigo: monto con beca, referencia, duplicado, fecha, familia, confianza"}
  D -->|Cuadra| E["Registra pago y marca pension pagada"]
  D -->|Duda| F["Cola de revision con motivo"]
  D -->|Invalido| G["Rechazado"]
  F --> H["Persona revisa en el dashboard"]
  H -->|Aprueba| E
  H -->|Rechaza| G
  E --> I["Aviso a la familia"]
  G --> I
  I --> J[("Registro de decisiones")]
  J --> K["Dashboard: cola, resumen del dia, mora, cobranza, ahorro"]
  subgraph Cobranza
    L["Cada dia: pensiones vencidas"] --> M["Perfil por familia"]
    M --> N["IA redacta mensaje; montos y fechas de la base"]
    N --> O{"Acuerdo cabe en las reglas del colegio?"}
    O -->|Si| P["Envia por Telegram y registra"]
    O -->|No| Q["Avisa a un humano"]
  end
  P --> J
  Q --> K
  P -.->|"Familia responde con comprobante"| A
```

## Responsabilidades

| Parte | Hace | No hace |
| --- | --- | --- |
| Modelo de visión (Google Gemini) | Lee los datos del comprobante y reporta su confianza | No aprueba ni rechaza pagos |
| Modelo de lenguaje | Redacta los mensajes de cobranza | No define montos, fechas ni acuerdos |
| Reglas en código | Deciden el resultado de cada comprobante y si un acuerdo es válido | — |
| Persona de tesorería | Resuelve los casos dudosos y los derivados de cobranza | — |

## Pendiente de definir

- Pila de almacenamiento.
- Tecnología del dashboard.
