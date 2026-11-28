# 11 · Arquitectura y n8n

> **Estado: implementada en tres workflows** (`n8n/A_recordatorio_mensual.json`, `n8n/B_mensajes_entrantes.json`, `n8n/C_tablero_en_vivo.json`). Actualizado el sábado 28, 02:32. El diagrama completo está en `docs/arquitectura.md` y el paso a paso en el README.

## 1. Pila técnica
| Parte | Tecnología |
| --- | --- |
| Orquestación | n8n Cloud |
| Canal | Bot de Telegram (el del compañero que construyó los workflows, para la demo) |
| Base de datos | Google Sheets: `familias`, `cuotas`, `pagos`, `config` |
| IA | OpenAI Chat Completions vía HTTP Request, modelo `gpt-4o-mini` en 2 nodos |
| Reglas | Nodos Code (JavaScript) |
| Tablero | Webhook de n8n que devuelve HTML |

Las hojas `familias`, `cuotas` y `pagos` se relacionan por la clave `id_familia`; cada pago apunta además a su cuota con `id_cuota`. `config` es clave-valor (esquema en `data/README.md`).

## 2. Workflows
| Workflow | Disparador | Flujo |
| --- | --- | --- |
| A · Recordatorio mensual | "Botón demo" (manual) o "Todos los días 8:00" + "¿Primer día hábil?" | Leer cuotas → Leer familias → Leer config → Calcular casos → LLM redacta mensaje → Enviar recordatorio |
| B · Mensajes entrantes | Telegram Trigger (`message`, `callback_query`; descarga la foto en tamaño grande) | Switch "¿qué llegó?": **foto** → Preparar imagen → LLM lee comprobante → Leer familias/cuotas/pagos/config B → Validar pago → ¿Pago válido? → (sí) Guardar Pago → Cuota por verificar → Avisar al padre → Avisar a la tesorera (botones) / (no) Responder problema. **botón** → Leer botón → Buscar pago → Preparar respuesta → Responder al botón → ¿Procesar? → (sí) Actualizar pago → Actualizar cuota → Confirmar al padre → Confirmar a la tesorera / (no) Avisar a la tesorera (ya procesado). **otro** → Bienvenida |
| C · Tablero en vivo | Webhook "Abrir tablero (URL)" | Leer familias D → Leer cuotas D → Armar tablero → Mostrar página |

Los tres se exportaron con `active: false`.

## 3. Qué verifica (nodo "Validar pago" de B)
| Orden | Regla | Resultado si falla |
| --- | --- | --- |
| 1 | `es_comprobante`, monto distinto de 0 y referencia presentes | `no_legible` |
| 2 | El `chat_id` del mensaje está en `familias` | `sin_familia` |
| 3 | La referencia (sin espacios) no está en `pagos` | `repetido` |
| 4 | La familia tiene cuotas `pendiente` | `sin_deuda` |
| 5 | El monto coincide (±0.01) con una cuota pendiente | No bloquea: se usa la cuota más antigua y se marca `coincide: false` |

Si todo pasa, `resultado: ok` y se genera `id_pago` = `P` + 7 dígitos del reloj.

## 4. Casos de A ("Calcular casos")
Se toma el máximo de días de atraso de las cuotas `pendiente` de cada familia con `chat_id`: más de 30 → `atraso_largo`; de 1 a 30 → `atraso_corto`; de −7 a 0 → `por_vencer`; si no, no se envía.

## 5. Reglas de diseño
- El LLM **extrae** o **redacta**; el código **filtra**; la tesorera **decide**.
- Ninguna cuota pasa a `pagada` sin el botón Aprobar.
- Montos, meses y datos de la cuenta salen de las hojas, no del modelo.

## 6. Privacidad
Datos sintéticos. Los JSON del repo están saneados: marcadores `<CREDENCIAL_GOOGLE_SHEETS>`, `<CREDENCIAL_OPENAI>`, `<CREDENCIAL_TELEGRAM>`, `<GOOGLE_SHEET_ID>`, `<TELEGRAM_CHAT_ID_TESORERA>` y `<WEBHOOK_PATH_TABLERO>`, sin `instanceId`, `versionId`, `id` ni `webhookId`. En una implementación real: consentimiento, retención mínima de imágenes y acceso restringido a la hoja y al tablero.

## 7. Observaciones técnicas
- A lee un documento de Google Sheets **distinto** del de B y C.
- El aviso con botones llega a un chat fijo de Telegram que hace de panel de tesorería en la demo; es intencional y el valor no se publica (en el repo, `<TELEGRAM_CHAT_ID_TESORERA>`).
- Si falla la llamada a OpenAI, la ejecución de B se detiene sin responder a la familia.
- El tablero no tiene autenticación.

## 8. Pendiente
- Diagrama `docs/arquitectura.png`.
- Pruebas de `gpt-4.1-nano` en los dos nodos HTTP.
- Publicar (activar) los tres workflows antes de la demo.
