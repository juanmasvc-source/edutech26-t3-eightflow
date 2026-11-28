# Datos

**Todos los datos de este proyecto son sintéticos.** No corresponden a personas ni instituciones reales.

## Orígenes

- **Dataset ficticio de colegio** de la organización del hackathon (licencia CC0). Sus cifras principales están en la sección [Evidencia](../README.md#evidencia) del README.
- **Hoja de Google Sheets** que usan los workflows: contiene familias, cuotas, pagos y configuración **sintéticos**. No se publica en el repositorio.
- **Comprobantes de prueba:** deben ser imágenes sintéticas. El prompt de lectura de B acepta como válidos los comprobantes de prueba, por ejemplo de un "Banco Demo".

## Esquema de la hoja

Columnas deducidas de los nodos de los workflows. Los nombres deben coincidir exactamente.

**Relación entre hojas:** `familias`, `cuotas` y `pagos` se relacionan por la clave `id_familia`. Además, cada pago apunta a su cuota con `id_cuota`. `config` es una tabla clave-valor independiente.

### `familias`

| Columna | Uso |
| --- | --- |
| `id_familia` | Clave; se une con `cuotas.id_familia` |
| `chat_id` | Chat de Telegram del representante. Sin él, A no le escribe y B responde `sin_familia` |
| `representante` | Nombre (ficticio) que aparece en el mensaje y el tablero |
| `estudiante` | Nombre (ficticio) del estudiante, solo como referencia para tesorería y el tablero |
| `curso` | Se muestra en el tablero |

### `cuotas`

| Columna | Uso |
| --- | --- |
| `id_cuota` | Clave; la usan B al actualizar y `pagos.id_cuota` |
| `id_familia` | Familia a la que pertenece |
| `mes` | Nombre del mes; columnas del tablero |
| `valor` | Monto en USD |
| `fecha_vence` | Acepta `AAAA-MM-DD`, `D/M/AAAA` o fecha de Sheets |
| `estado` | `pendiente`, `por verificar` o `pagada` |

### `pagos`

Las filas las escribe B. Se puede crear con solo la fila de encabezados.

| Columna | Uso |
| --- | --- |
| `id_pago` | Clave generada por B (`P` + 7 dígitos) |
| `id_familia`, `id_cuota` | Familia y cuota a las que se asoció |
| `monto`, `fecha`, `referencia`, `banco` | Datos leídos del comprobante |
| `estado` | `por verificar`, `aprobado` o `rechazado` |
| `chat_id` | Chat al que se confirma el resultado |

### `config`

Formato clave-valor: dos columnas, `clave` y `valor`.

| `clave` | Uso |
| --- | --- |
| `banco`, `cuenta`, `titular` | Datos de la cuenta del colegio que A incluye en los recordatorios |
| `colegio` | Nombre (ficticio) del colegio para los recordatorios |
| `tesorera_chat_id` | Chat de Telegram de la tesorera. B lo lee, pero el aviso con botones llega a un chat fijo de Telegram que hace de panel de tesorería en la demo; es intencional y el valor no se publica (en el repo, `<TELEGRAM_CHAT_ID_TESORERA>`) |

## Cómo configurar la hoja

1. Crea un documento de Google Sheets con cuatro hojas llamadas exactamente `familias`, `cuotas`, `pagos` y `config`.
2. En la primera fila de cada hoja, escribe los encabezados de las tablas de arriba.
3. Carga solo datos sintéticos en `familias`, `cuotas` y `config`. Deja `pagos` solo con encabezados.
4. Copia el ID del documento (la parte de la URL entre `/d/` y `/edit`) y úsalo en lugar de `<GOOGLE_SHEET_ID>` en los nodos de Google Sheets. No lo subas al repositorio.
5. Para obtener un `chat_id`, escribe al bot: la rama "otro" de B responde con el número de chat.
