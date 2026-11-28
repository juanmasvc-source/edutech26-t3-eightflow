# EightFlow: conciliación de pensiones y cobranza adaptativa

**Hackathon EduTech Eight Academy · Track 3 · Equipo EightFlow**

> 🚧 **Estado: en construcción.** Hay tres workflows de n8n exportados en [n8n/](n8n/): **A** (recordatorio mensual), **B** (mensajes entrantes y comprobantes) y **C** (tablero en vivo). Usan Google Sheets como base, Telegram como canal y OpenAI (`gpt-4o-mini`). Los tres están exportados con `active: false`; quedan pendientes los puntos de [Siguiente paso](docs/contexto/14_Bitacora_de_Avance.md#siguiente-paso-exacto).

Cuando una familia envía por Telegram la foto de su comprobante, el flujo lo lee con IA, lo valida con reglas en código contra sus cuotas pendientes y lo deja **por verificar**. La tesorera recibe el caso con botones **Aprobar / Rechazar**, y su decisión actualiza el pago y la cuota. Además, cada mes se envía a las familias un recordatorio adaptado a su situación, y un tablero web muestra el estado de la cartera en vivo.

**Principio de diseño:** la IA lee el comprobante y redacta mensajes; **las reglas en código filtran y la tesorera decide**.

> **Nota honesta:** en la versión actual **ningún pago se aprueba de forma automática**. Las reglas descartan los comprobantes que no sirven y preparan el caso; la aprobación final la hace siempre una persona con los botones de Telegram.

## Contenido

- [Problema](#problema)
- [Usuario](#usuario)
- [Qué NO resolvemos](#qué-no-resolvemos)
- [Evidencia](#evidencia)
- [Solución](#solución)
- [Arquitectura](#arquitectura)
- [Límites y qué pasa si falla](#límites-y-qué-pasa-si-falla)
- [Privacidad](#privacidad)
- [Cómo correrlo](#cómo-correrlo)
- [Escalabilidad](#escalabilidad)
- [Equipo](#equipo)

## Problema

Cuando una familia paga la pensión por transferencia y envía el comprobante, alguien en el colegio tiene que leerlo, identificar a qué familia y cuota corresponde, verificar que el pago cuadre y registrarlo. En paralelo, hay que hacer seguimiento a las pensiones vencidas, normalmente con el mismo mensaje para todos.

Queremos que la lectura y las comprobaciones repetitivas las haga el flujo, que la persona de tesorería solo tenga que aprobar o rechazar casos ya preparados, y que los recordatorios se adapten a la situación de cada familia.

## Usuario

| Tipo | Quién | Qué necesita |
| --- | --- | --- |
| **Principal** | Secretaría o tesorería | Recibir los comprobantes ya leídos y validados, aprobarlos o rechazarlos, y ver el estado de la cartera |
| Secundario | Representante de la familia | Enviar su comprobante y saber si fue recibido, aprobado o rechazado |
| Secundario | Dirección financiera | Ver el estado de pagos y mora |

## Qué NO resolvemos

- Facturación electrónica del SRI.
- Conexión con un extracto bancario real.
- Cobro judicial.
- Pasarela de pago.
- Llamadas telefónicas.

> El flujo no consulta el banco, así que **no verifica que el dinero haya sido acreditado**. Por eso la aprobación queda en manos de tesorería.

## Evidencia

### Datos del dataset

Cifras del dataset **ficticio** de colegio entregado por la organización (ver [data/README.md](data/README.md)).

| Indicador | Valor |
| --- | ---: |
| Estudiantes | 240 |
| Familias | 204 |
| Pensiones a vencimiento (sep 2025 – ene 2026) | 1200 |
| Pensiones pagadas | 1126 |
| Pensiones vencidas | 74 |
| Monto vencido | USD 12,108.25 |
| Familias con pensiones vencidas | 56 |
| Pagos tardíos | 83 |

### Entrevista de campo

- **Entrevistado:** MENTOR-01, mentor del hackathon con experiencia en pagos y automatización (se omite el nombre por privacidad).
- **Fecha:** viernes 27 de noviembre de 2026.
- **Hallazgo principal:** el mentor ha presenciado de forma recurrente caos y problemas en los procesos del sector financiero, y considera que automatizarlos sería un gran alivio operativo.
- **Qué cambia en nuestra propuesta:** respalda la decisión de automatizar de punta a punta la conciliación de pagos y mantener a una persona para los casos dudosos.
- **Límite:** es una entrevista general al mentor, no a personal de un colegio; el dolor específico de secretaría escolar se validará con más entrevistas.

## Solución

### A · Recordatorio mensual ([A_recordatorio_mensual.json](n8n/A_recordatorio_mensual.json))

1. Se dispara con un **botón manual** (para la demo) o **todos los días a las 8:00**. En el disparo programado, un nodo de código solo deja pasar el **primer día hábil del mes**.
2. Lee las hojas `cuotas`, `familias` y `config`.
3. Para cada familia con `chat_id` y cuotas en estado `pendiente`, calcula los días de atraso y asigna un caso:

   | Caso | Condición (días desde `fecha_vence`) |
   | --- | --- |
   | `por_vencer` | Vence en los próximos 7 días |
   | `atraso_corto` | Entre 1 y 30 días de atraso |
   | `atraso_largo` | Más de 30 días de atraso |

   Las familias sin `chat_id` o con cuotas que vencen en más de 7 días no reciben mensaje.
4. Un LLM (OpenAI `gpt-4o-mini`) redacta un mensaje de máximo 400 caracteres para el **representante**. Los valores, meses y datos de la cuenta salen de las hojas. El prompt **prohíbe mencionar exámenes, notas, matrícula o cualquier consecuencia para el estudiante**.
5. Envía el mensaje por Telegram.

### B · Mensajes entrantes ([B_mensajes_entrantes.json](n8n/B_mensajes_entrantes.json))

Un **Telegram Trigger** recibe todo lo que llega al bot y un **Switch** lo separa en tres ramas:

| Llega | Qué hace |
| --- | --- |
| **Foto** | Lee y valida el comprobante (ver abajo) |
| **Botón** (Aprobar / Rechazar) | Registra la decisión de la tesorera |
| **Otro** (texto, `/start`…) | Responde con una bienvenida y el número de chat, que tesorería usa para registrar a la familia |

**Rama foto:**

1. Convierte la foto a base64 y un LLM de visión (OpenAI `gpt-4o-mini`, temperatura 0, respuesta en JSON) extrae `es_comprobante`, `monto`, `fecha`, `referencia` y `banco`.
2. Lee las hojas `familias`, `cuotas`, `pagos` y `config`.
3. El nodo de código **Validar pago** aplica, en este orden:

   | Regla | Resultado si falla |
   | --- | --- |
   | Es un comprobante, con monto y referencia legibles | `no_legible`: pide una foto más clara |
   | El chat está registrado en `familias` | `sin_familia`: pide comunicarse con tesorería y le da su número de chat |
   | La referencia no está ya en `pagos` | `repetido`: avisa que ese comprobante ya fue enviado |
   | La familia tiene cuotas `pendiente` | `sin_deuda`: avisa que tesorería revisará el comprobante |
   | El monto coincide con alguna cuota pendiente (±0.01) | **No bloquea:** se asocia a la cuota más antigua y la tesorera ve "OJO: no coincide con la cuota" |

4. Si pasa las reglas: guarda el pago en `pagos` con estado **`por verificar`**, marca la cuota como `por verificar`, avisa a la familia que está en revisión y envía a la tesorera el resumen con botones **Aprobar / Rechazar**.

**Rama botón:**

1. Busca el pago por `id_pago`. Si no existe o ya no está `por verificar`, se lo dice a la tesorera y no cambia nada.
2. Si procede: el pago pasa a `aprobado` o `rechazado`, y la cuota a `pagada` o vuelve a `pendiente`.
3. Confirma el resultado a la familia y a la tesorera.

### C · Tablero en vivo ([C_tablero_en_vivo.json](n8n/C_tablero_en_vivo.json))

Un **webhook** responde con una página HTML ("Pensión al Día · Cartera de pensiones") construida a partir de las hojas `familias` y `cuotas`:

- **Semáforo** por cuota: `pagada`, `por vencer`, `en revisión` (cuota `por verificar`) y `vencida` (pendiente con al menos un día de atraso).
- **KPIs** con monto y número de cuotas por estado, y una barra con la proporción de cada estado.
- **Tabla** por familia y mes, con el monto vencido de cada familia.
- La página se **refresca cada 5 segundos**, así que se ven en vivo los cambios que hace B.

## Arquitectura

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

| Componente | Tecnología |
| --- | --- |
| Orquestación | n8n Cloud (3 workflows) |
| Canal con la familia y con tesorería | Bot de Telegram |
| Base de datos | Google Sheets (hojas `familias`, `cuotas`, `pagos`, `config`; ver [data/README.md](data/README.md)) |
| Lectura de comprobantes | OpenAI `gpt-4o-mini` (visión), vía HTTP Request |
| Redacción de recordatorios | OpenAI `gpt-4o-mini`, vía HTTP Request |
| Validaciones | Nodos de código JavaScript en n8n |
| Decisión final del pago | Tesorera, con botones en Telegram |
| Tablero | Página HTML servida por un webhook de n8n |

> Hoy **A lee un documento de Google Sheets distinto** del que usan B y C. Está pendiente confirmar si deben unificarse.

Más detalle en [docs/arquitectura.md](docs/arquitectura.md).

## Límites y qué pasa si falla

Comportamiento según los workflows exportados:

| Situación | Qué pasa |
| --- | --- |
| Foto borrosa, sin monto o sin referencia, o que no es un comprobante | `no_legible`: se pide otra foto; no se guarda nada |
| La respuesta del LLM no es un JSON válido | Se trata como `no_legible` |
| La llamada a OpenAI falla | La ejecución se detiene antes de guardar nada; la familia no recibe respuesta |
| Chat no registrado en `familias` | `sin_familia`: no se guarda nada |
| Referencia ya registrada en `pagos` | `repetido`: no se registra dos veces |
| Familia sin cuotas pendientes | `sin_deuda`: no se guarda el pago |
| El monto no coincide con ninguna cuota | Se asocia a la cuota pendiente más antigua y la tesorera ve el aviso "no coincide"; ella decide |
| La tesorera pulsa un botón de un pago ya procesado | No cambia nada y se le avisa |
| Recordatorio a una familia sin `chat_id` | No se envía |

**Límites conocidos:**

- **No se verifica** la fecha del comprobante, el titular ni el nivel de confianza de la lectura; tampoco que el dinero llegó al banco.
- Un comprobante se asocia a **una sola cuota**: no cubre una transferencia que pague varias cuotas o a varios hermanos.
- Si la tesorera aprueba un monto que no coincide, la cuota queda `pagada` igualmente; el aviso "no coincide" es la protección.
- El tablero se abre con una URL sin autenticación.
- El aviso con botones llega a un chat fijo de Telegram que hace de panel de tesorería en la demo; es intencional y el valor no se publica (en el repo, `<TELEGRAM_CHAT_ID_TESORERA>`).

## Privacidad

- **Datos 100 % sintéticos:** no usamos información de personas reales.
- **Mensajes solo al representante:** los recordatorios se dirigen al representante y el prompt prohíbe mencionar consecuencias para el estudiante.
- **Menores:** los estudiantes no son destinatarios ni usuarios del flujo. En una implementación real habría que pedir consentimiento a los representantes, guardar las imágenes el menor tiempo posible y restringir el acceso a la hoja y al tablero.
- **Servicios externos:** la foto del comprobante se envía a la API de OpenAI, los datos viven en Google Sheets y el canal es Telegram. Con datos reales habría que revisar el tratamiento de datos de cada proveedor.
- **Secretos:** las credenciales viven en n8n y no en el repositorio. Los JSON de [n8n/](n8n/) se publican saneados, con marcadores como `<CREDENCIAL_OPENAI>` o `<GOOGLE_SHEET_ID>`. [.env.example](.env.example) contiene solo nombres.

## Cómo correrlo

Requisitos: una cuenta de n8n (probado en n8n Cloud), un bot de Telegram creado con @BotFather, una clave de la API de OpenAI y una cuenta de Google.

1. **Hoja de cálculo:** crea un documento de Google Sheets con las hojas `familias`, `cuotas`, `pagos` y `config`, con las columnas de [data/README.md](data/README.md) y solo datos sintéticos.
2. **Credenciales en n8n:** crea las credenciales de Google Sheets (OAuth2), OpenAI y Telegram.
3. **Importa** los tres archivos de [n8n/](n8n/).
4. **Reemplaza los marcadores** en cada workflow:
   - `<GOOGLE_SHEET_ID>` en cada nodo de Google Sheets, por el ID de tu documento.
   - `<CREDENCIAL_GOOGLE_SHEETS>`, `<CREDENCIAL_OPENAI>` y `<CREDENCIAL_TELEGRAM>`, seleccionando tus credenciales en cada nodo.
   - `<TELEGRAM_CHAT_ID_TESORERA>` en el nodo "Avisar a la tesorera" de B, por el chat que hará de panel de tesorería.
   - `<WEBHOOK_PATH_TABLERO>` en el nodo "Abrir tablero (URL)" de C, por una ruta propia.
5. **Registra los chats:** escribe al bot; la rama "otro" de B responde con tu número de chat. Ponlo en `familias.chat_id` (para una familia de prueba) o, para la tesorera, en el nodo "Avisar a la tesorera".
6. **Activa** los workflows B y C. Abre la URL de producción del webhook de C para ver el tablero.
7. **Prueba:** ejecuta A con el "Botón demo" y responde al recordatorio con la foto de un comprobante sintético.

## Escalabilidad

- **WhatsApp Business** como canal de producción; el flujo es el mismo y cambia la puerta de entrada.
- Conciliación contra extracto o API del banco.
- Varios colegios con reglas distintas.
- Una base de datos en lugar de Google Sheets.

## Equipo

**EightFlow**

| Integrante | GitHub | Rol |
| --- | --- | --- |
| Juan Martin Villacreses Carvajal (capitán) | [@juanmasvc-source](https://github.com/juanmasvc-source) | Automatización |
| Anthony Alessandro Parrales Molina | [@anthalesspm-beep](https://github.com/anthalesspm-beep) | Datos e IA |
| Yeray Imanol Robles Benavides | [@Yray7](https://github.com/Yray7) | Construcción |
| Luciana Nicole Vivanco Lopez | [@vivivobolu-tech](https://github.com/vivivobolu-tech) | Producto |

---

Documentos relacionados: [Trabajo previo](PRIOR_WORK.md) · [Uso de IA](AI_USAGE.md) · [Datos](data/README.md) · [Arquitectura](docs/arquitectura.md) · [Contexto para agentes](AGENTS.md) · [Licencia MIT](LICENSE)
