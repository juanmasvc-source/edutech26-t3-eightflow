# Uso de IA

## Para construir

| Herramienta | Para qué |
| --- | --- |
| **Claude Code** (Anthropic) | Construyó los workflows de n8n (A, B y C) y la documentación del repositorio, incluido el saneamiento de los JSON exportados. El equipo revisó los workflows y la documentación. |

Claude no forma parte del flujo en ejecución.

## Dentro del producto

| Herramienta | Modelo | Workflow y nodo | Para qué | Configuración |
| --- | --- | --- | --- | --- |
| **OpenAI API** (Chat Completions, vía HTTP Request) | `gpt-4o-mini` | B · "LLM lee comprobante" | Lee la foto del comprobante y devuelve `es_comprobante`, `monto`, `fecha`, `referencia` y `banco` | Temperatura 0, respuesta en JSON |
| **OpenAI API** (Chat Completions, vía HTTP Request) | `gpt-4o-mini` | A · "LLM redacta mensaje" | Redacta el recordatorio al representante a partir de los datos calculados | Temperatura 0.4, máximo 400 caracteres; prohíbe mencionar exámenes, notas, matrícula o consecuencias para el estudiante |

Pendiente: probar `gpt-4.1-nano` en esos dos nodos con comprobantes sintéticos (ver la [bitácora](docs/contexto/14_Bitacora_de_Avance.md#siguiente-paso-exacto)). Si cambia el modelo, se actualizará esta tabla.

## Quién decide

- **La IA no decide pagos.** Solo extrae datos del comprobante y redacta mensajes.
- **El código** (nodo "Validar pago" de B) descarta los comprobantes no legibles, de chats no registrados, con referencia repetida o de familias sin deuda, y prepara el caso.
- **La tesorera** aprueba o rechaza cada pago con los botones de Telegram; solo entonces la cuota pasa a `pagada`.
- En A, el **código** calcula a quién escribir, qué meses y qué monto; el LLM solo redacta el texto con esos datos.
