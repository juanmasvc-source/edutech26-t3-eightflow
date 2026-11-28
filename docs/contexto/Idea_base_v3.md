# Idea base v3 · Conciliación de comprobantes + cobranza adaptativa

> **Documento histórico (sábado 28, 02:32).** La implementación real está en los workflows A, B y C de `n8n/` y se describe en los documentos 10 y 11. En particular, la IA del producto es OpenAI `gpt-4o-mini` (no Gemini) y la aprobación de pagos es siempre humana.

> **Versión 3 (viernes 27 de noviembre de 2026, 19:45). Reemplaza a la v2 y al "Idea base" original.** Mantiene la idea original del equipo y añade el dashboard, el flujo completo, el canal Telegram y la entrevista realizada. Lo original está marcado como tal.

## 1. Idea original del equipo (se mantiene)
**Dolor real:** las familias mandan por WhatsApp la foto de la transferencia y alguien de secretaría la revisa a mano contra el estado de cuenta. Después persigue a los morosos con el mismo mensaje para todos.

**Qué hace:**
- Lee el comprobante (monto, fecha, referencia) con un modelo de visión (Google Gemini).
- Lo cruza con la pensión pendiente y la marca como pagada.
- Si la confianza es baja, lo manda a un humano.
- Para los que no pagan, ajusta el canal, el momento y el tono según el historial de cada familia, y propone acuerdos de pago dentro de las reglas del colegio.

**Diferenciador:** casi todos van a hacer "recordatorios de pago". Muy pocos van a cerrar el ciclo completo, de comprobante a registro de pago.

**C4 fuerte:** explicar qué verifica (monto, referencia, duplicados), sus límites y qué pasa si falla.

**Ahorro:** horas de secretaría por comprobante y mora recuperada.

## 2. Qué cambia en esta versión
| Cambio | Detalle |
| --- | --- |
| Dashboard (nuevo) | Pantalla para tesorería, secretaría y dirección alimentada por lo que guardan los flujos |
| Flujo completo definido | Flujo A (una familia paga) y Flujo B (una familia no paga), con pasos y salidas |
| La IA lee, las reglas deciden | El modelo de visión (Google Gemini) solo extrae; reglas en código validan y deciden |
| Tres salidas | Conciliado automático, revisión humana con motivo, o rechazado con aviso |
| Casos reales | Varios hermanos en una sola transferencia, pago parcial, pago de más y duplicado |
| Canal de entrada | **Telegram** en la demo (bot con BotFather y nodos de n8n, sin verificación de Meta). WhatsApp Business queda como escalabilidad con el mismo flujo; solo cambia la puerta de entrada |

## 3. Usuario y qué NO resolvemos
- **Usuario principal:** la persona de secretaría o tesorería que hoy concilia pagos a mano.
- **Secundarios:** el representante que paga o debe, y dirección financiera.
- **No resolvemos:** facturación electrónica (SRI), conciliación con extracto bancario real, cobro judicial, pasarela de pago ni cobranza por llamadas.

## 4. Flujo A: una familia paga
1. El representante envía la foto del comprobante por Telegram (WhatsApp en producción).
2. n8n recibe la imagen y registra quién la envió.
3. Identifica a la familia y busca sus pensiones pendientes.
4. El modelo de visión (Google Gemini) lee monto, fecha, referencia, titular y confianza.
5. Reglas de verificación en código: monto con beca, referencia, duplicado, fecha, familia y confianza.
6. Resultado: **todo cuadra** (registra el pago), **hay duda** (cola de revisión con el motivo) o **no es válido** (rechazado).
7. Se avisa a la familia por el chat.
8. Se registra la decisión: motivo, confianza y quién aprobó.

## 5. Flujo B: una familia no paga
1. Cada día n8n revisa las pensiones vencidas.
2. Calcula el perfil por familia (atrasos, vencidas, pagos tardíos, monto).
3. La IA redacta el mensaje con el tono y momento del perfil; montos y fechas salen de la base.
4. Propone un acuerdo de pago dentro de las reglas del colegio; si no cabe, avisa a un humano.
5. Envía y registra. Si la familia responde con un comprobante, entra al Flujo A.

## 6. Dashboard
Para tesorería, secretaría y dirección. Propuesta de contenido:
- **Cola de revisión:** foto, lectura de la IA y botones para aprobar, corregir o rechazar.
- **Resumen del día:** recibidos, conciliados automáticamente y enviados a revisión.
- **Mora:** monto vencido y familias en mora.
- **Cobranza:** mensajes enviados y acuerdos propuestos.
- **Tiempo ahorrado estimado:** apoya C5.
- **Registro de decisiones.**

Recomendación para las 21 horas: priorizar cola de revisión, resumen del día y mora.

## 7. Diagrama de flujo
Diagrama: ver `docs/arquitectura.md`.

## 8. Límites y qué pasa si falla (C4)
- Imagen ilegible o confianza baja: revisión humana; no se concilia.
- Monto distinto: nunca se marca como pagada la pensión completa.
- Referencia ya vista: duplicado, no se registra otra vez.
- Fallo del modelo o de n8n: el comprobante queda pendiente; nada se pierde ni se marca sin validar.
- No se envía cobranza sin una pensión realmente vencida en la base.
- La cobranza va solo al representante, nunca al estudiante.

## 9. Escalabilidad
WhatsApp Business real; conciliación contra extracto o API del banco; varios colegios con reglas distintas; aprendizaje del mejor canal con datos reales y consentimiento; integración con sistemas académico y de facturación; alertas de mora para dirección.

## 10. Entrevista realizada
MENTOR-01, mentor del hackathon con experiencia en pagos y automatización (nombre omitido). Ha presenciado de forma recurrente caos y problemas en los procesos del sector financiero y considera que automatizarlos sería un gran alivio. Límite: entrevista general a un mentor, no a personal de un colegio.

## 11. Pendiente
- Más evidencia de campo (personal de un colegio), si hay tiempo.
- Comprobantes de prueba (deben ser sintéticos).
- Origen del canal de contacto y de las reglas de acuerdos (el dataset no los trae).
- Qué partes del dashboard entran en la versión final.
- Estimación de ahorro con cifras, cuando existan datos.
