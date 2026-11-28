# 10 · Idea y Propuesta: Conciliación de comprobantes + cobranza adaptativa

> **Base del equipo y foco del hackathon.** Actualizado el sábado 28, 02:32, según los workflows A, B y C de `n8n/`. Lo que aún no está decidido está en "Pendiente".

## 1. En una frase
Un flujo en n8n que **cierra el ciclo del cobro escolar**: lee el comprobante que la familia manda por Telegram (WhatsApp en producción), lo valida con reglas en código contra sus cuotas pendientes, lo deja "por verificar" para que la tesorera lo apruebe o rechace con un botón, envía recordatorios mensuales adaptados al atraso de cada familia y muestra la cartera en un tablero en vivo.

## 2. Problema y usuario (C1)
**Dolor real (idea base):** las familias mandan por WhatsApp la foto de la transferencia y alguien de secretaría la revisa a mano contra el estado de cuenta. Luego persigue a los morosos con el mismo mensaje para todos.

**Usuario concreto:** la persona de secretaría o tesorería del colegio que hoy concilia pagos a mano. Secundarios: el representante que paga o debe, y dirección financiera.

**Qué NO vamos a resolver:** facturación electrónica (SRI), conciliación contra extracto bancario real, cobro judicial, pasarela de pago y cobranza por llamadas.

**Evidencia en el dataset:** 1200 pensiones llegadas a vencimiento (sep 2025 a ene 2026); 74 vencidas por USD 12,108.25 en 56 familias; 83 pagos hechos después del día 10. El dataset muestra el problema pero **no prueba el dolor operativo**: la evidencia de campo es parcial (sección 6).

## 3. Qué hace (implementado en los workflows)
| Workflow | Qué hace |
| --- | --- |
| A · Recordatorio mensual | Manual o diario a las 8:00 (solo el primer día hábil). Calcula el caso de cada familia con cuotas pendientes (`por_vencer`, `atraso_corto`, `atraso_largo`); OpenAI `gpt-4o-mini` redacta el mensaje y se envía por Telegram al representante |
| B · Mensajes entrantes | Foto: OpenAI `gpt-4o-mini` lee el comprobante; el código valida (no legible, chat sin familia, referencia repetida, sin deuda, coincidencia de monto); guarda el pago "por verificar" y avisa a la familia y a la tesorera con botones Aprobar/Rechazar. Botón: actualiza pago y cuota y confirma a ambos. Otro: bienvenida con el número de chat |
| C · Tablero en vivo | Página web con semáforo (pagada, por vencer, en revisión, vencida), KPIs y tabla por familia; se refresca cada 5 s |

**Diferenciador (idea base):** casi todos harán "recordatorios de pago". Muy pocos cerrarán el ciclo completo, de comprobante a registro de pago.

## 4. Diseño frente a implementación
| Idea del diseño | Estado en los workflows |
| --- | --- |
| La IA extrae, las reglas validan | Implementado: el LLM extrae; "Validar pago" aplica las reglas |
| Tres salidas (conciliado automático, revisión humana, rechazado) | **Cambió:** no hay conciliación automática. Lo que pasa las reglas va siempre a la tesorera; lo que no, recibe una respuesta con el motivo |
| Validar fecha, titular y confianza | No implementado: el LLM no devuelve titular ni confianza y la fecha no se valida |
| Varios hermanos en una transferencia, pago parcial | No implementado: un comprobante se asocia a una sola cuota; si el monto no coincide, la tesorera ve un aviso |
| Cobranza por perfil de familia | Parcial: tres casos según los días de atraso |
| Propuesta de acuerdo de pago dentro de las reglas del colegio | No implementado como regla: en `atraso_largo` el mensaje invita a conversar con tesorería para un acuerdo |
| Registro auditable | Parcial: la hoja `pagos` guarda los datos leídos y el estado final; no guarda quién aprobó ni el motivo de un rechazo |
| Dashboard | Implementado como tablero de solo lectura (C); la revisión se hace en Telegram |

## 5. Límites y qué pasa si falla (C4)
- Foto ilegible, sin monto o sin referencia, o respuesta del LLM inválida: `no_legible`, se pide otra foto; no se guarda nada.
- Chat no registrado: `sin_familia`. Referencia ya registrada: `repetido`. Sin cuotas pendientes: `sin_deuda`. En los tres casos no se guarda nada.
- Monto distinto: se asocia a la cuota pendiente más antigua y la tesorera ve "no coincide"; si aprueba, la cuota queda pagada.
- Falla la llamada a OpenAI: la ejecución se detiene antes de guardar; la familia no recibe respuesta.
- Ninguna cuota pasa a "pagada" sin que la tesorera pulse Aprobar.
- Botón de un pago ya procesado: no cambia nada y se avisa a la tesorera.
- Los recordatorios van solo al representante y el prompt prohíbe mencionar consecuencias para el estudiante.
- El tablero no tiene autenticación.

## 6. Evidencia de campo
**Entrevista realizada (viernes 27):** MENTOR-01, mentor del hackathon con experiencia en pagos y automatización (nombre omitido por privacidad). Dijo que ha presenciado de forma recurrente caos y problemas en los procesos del sector financiero y que automatizarlos sería un gran alivio operativo. **Límite:** es una entrevista general a un mentor, no a personal de un colegio; el dolor específico de secretaría escolar sigue sin validarse. Los organizadores indicaron que la entrevista es opcional.

Preguntas sugeridas si hay más entrevistas (sin nombres personales, usar códigos):
- ¿Cómo llega hoy un comprobante y cuánto tarda revisarlo?
- ¿Cuántos comprobantes se reciben al mes y cuántos traen errores?
- ¿Qué errores son los más comunes?
- ¿Cómo se cobra a los morosos y funciona el mismo mensaje para todos?
- ¿Qué reglas existen para acuerdos de pago?
- ¿Quién autorizaría que una IA registre un pago?

## 7. Escalabilidad (áreas abiertas)
WhatsApp Business real; conciliación contra extracto o API del banco; varios colegios con reglas distintas; una base de datos en lugar de Google Sheets; aprendizaje del mejor canal con datos reales y consentimiento; integración con sistemas académico y de facturación; alertas de mora para dirección.

## 8. Decisiones tomadas
- **Canal:** Telegram en la demo, con el bot del compañero que construyó los workflows. WhatsApp Business queda como escalabilidad. En Telegram, el bot solo puede escribirle a quien ya le escribió.
- **Base de datos:** Google Sheets (hojas `familias`, `cuotas`, `pagos`, `config`; esquema en `data/README.md`).
- **IA en el producto:** OpenAI `gpt-4o-mini` vía HTTP Request (lectura y redacción). Reemplaza a Gemini, que se usó solo en el WF1 descartado.
- **Decisión final del pago:** humana, con botones en Telegram.
- **Panel de tesorería:** el aviso con botones llega a un chat fijo de Telegram que hace de panel de tesorería en la demo; es intencional y el valor no se publica (en el repo, `<TELEGRAM_CHAT_ID_TESORERA>`).

## 9. Pendiente
- Confirmar si A debe leer el mismo documento de Google Sheets que B y C.
- Probar `gpt-4.1-nano` con comprobantes sintéticos.
- Origen de las reglas de acuerdos de pago (el dataset no las trae).
- Nombre final del producto: el tablero se titula "Pensión al Día"; por confirmar.
- Más evidencia de campo (personal de un colegio), si hay tiempo.
