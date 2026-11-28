# Arquitectura

> Describe los workflows exportados en [`n8n/`](../n8n/). El detalle de cada paso está en la sección [Solución](../README.md#solución) del README.

```mermaid
flowchart TD
  S[("Google Sheets: familias, cuotas, pagos, config")]

  subgraph WA["A · Recordatorio mensual"]
    A0["Todos los días 8:00"] --> A1{"¿Primer día hábil?"}
    A1 -->|Sí| A3["Leer cuotas, familias y config"]
    A2["Botón demo (manual)"] --> A3
    A3 --> A4["Calcular casos: por_vencer, atraso_corto, atraso_largo"]
    A4 --> A5["LLM redacta mensaje (OpenAI gpt-4o-mini)"]
    A5 --> A6["Enviar recordatorio por Telegram al representante"]
  end

  subgraph WB["B · Mensajes entrantes"]
    B0["Telegram Trigger"] --> B1{"Switch: ¿qué llegó?"}
    B1 -->|otro| B2["Bienvenida con número de chat"]
    B1 -->|foto| B3["Preparar imagen (base64)"]
    B3 --> B4["LLM lee comprobante (OpenAI gpt-4o-mini): monto, fecha, referencia, banco"]
    B4 --> B5["Leer familias, cuotas, pagos y config"]
    B5 --> B6{"Validar pago (código)"}
    B6 -->|"no_legible / sin_familia / repetido / sin_deuda"| B7["Responder el problema a la familia"]
    B6 -->|ok| B8["Guardar pago y marcar cuota: por verificar"]
    B8 --> B9["Avisar a la familia: en revisión"]
    B9 --> B10["Avisar a la tesorera con botones Aprobar / Rechazar"]
    B1 -->|botón| B11["Leer botón, buscar pago y responder al botón"]
    B11 --> B12{"¿El pago sigue por verificar?"}
    B12 -->|No| B13["Avisar a la tesorera: ya procesado o no encontrado"]
    B12 -->|Sí| B14["Actualizar pago (aprobado / rechazado) y cuota (pagada / pendiente)"]
    B14 --> B15["Confirmar a la familia y a la tesorera"]
  end

  subgraph WC["C · Tablero en vivo"]
    C0["Webhook: abrir el tablero"] --> C1["Leer familias y cuotas"]
    C1 --> C2["Armar HTML: semáforo, KPIs y tabla por familia"]
    C2 --> C3["Mostrar página (se refresca cada 5 s)"]
  end

  B10 -.->|"La tesorera pulsa un botón"| B0
  A6 -.->|"La familia responde con la foto"| B0
  A3 -.- S
  B5 -.- S
  B8 -.- S
  B14 -.- S
  C1 -.- S
```

## Workflows

| Workflow | Archivo | Disparador | Nodos principales |
| --- | --- | --- | --- |
| A · Recordatorio mensual | `n8n/A_recordatorio_mensual.json` | Manual ("Botón demo") o todos los días a las 8:00, filtrado al primer día hábil | Google Sheets ×3, Code ×2, HTTP Request (OpenAI), Telegram |
| B · Mensajes entrantes | `n8n/B_mensajes_entrantes.json` | Telegram Trigger (mensajes y botones) | Switch, Code ×4, HTTP Request (OpenAI), Google Sheets ×9, If ×2, Telegram ×8 |
| C · Tablero en vivo | `n8n/C_tablero_en_vivo.json` | Webhook | Google Sheets ×2, Code, Respond to Webhook |

## Responsabilidades

| Parte | Hace | No hace |
| --- | --- | --- |
| LLM de visión (`gpt-4o-mini`) | Extrae `es_comprobante`, monto, fecha, referencia y banco | No aprueba ni rechaza pagos |
| LLM de redacción (`gpt-4o-mini`) | Redacta el recordatorio con los datos que recibe | No calcula montos, fechas ni casos |
| Código en n8n | Calcula los casos de A; en B descarta comprobantes no legibles, de chats no registrados, repetidos o sin deuda, y asocia el pago a una cuota | No marca ninguna cuota como pagada |
| Tesorera | Aprueba o rechaza cada pago con los botones de Telegram | — |
| Google Sheets | Guarda familias, cuotas, pagos y configuración | — |

El aviso con botones llega a un chat fijo de Telegram que hace de panel de tesorería en la demo; es intencional y el valor no se publica (en el repo, `<TELEGRAM_CHAT_ID_TESORERA>`).

## Estados

| Hoja | Estados que usan los workflows |
| --- | --- |
| `cuotas.estado` | `pendiente` → `por verificar` → `pagada` (o vuelve a `pendiente` si se rechaza) |
| `pagos.estado` | `por verificar` → `aprobado` o `rechazado` |

## Pendiente

- `docs/arquitectura.png` (exigido en la estructura del repo).
- Confirmar si A debe usar el mismo documento de Google Sheets que B y C (hoy son distintos).
