# 10 · Idea y Propuesta: Conciliación de comprobantes + cobranza adaptativa

> **Base del equipo y foco del hackathon.** Origen: documento "Idea base" del equipo, expandido. Lo que depende de decisiones técnicas aún no tomadas está en la sección "Pendiente".

## 1. En una frase
Un flujo en n8n que **cierra el ciclo completo del cobro escolar**: lee el comprobante de transferencia que la familia manda por WhatsApp (en la demo, por Telegram), lo concilia contra la pensión pendiente, registra el pago (o lo pasa a un humano si no está seguro) y, a quienes no pagan, les escribe de forma adaptada a su historial y propone acuerdos de pago dentro de las reglas del colegio.

## 2. Problema y usuario (C1)
**Dolor real (idea base):** las familias mandan por WhatsApp la foto de la transferencia y alguien de secretaría la revisa a mano contra el estado de cuenta. Luego persigue a los morosos con el mismo mensaje para todos.

**Usuario concreto:** la persona de secretaría o tesorería del colegio que hoy concilia pagos a mano. Secundarios: el representante que paga o debe, y dirección financiera.

**Qué NO vamos a resolver:** facturación electrónica (SRI), conciliación contra extracto bancario real, cobro judicial, pasarela de pago y cobranza por llamadas.

**Evidencia en el dataset:** 1200 pensiones llegadas a vencimiento (sep 2025 a ene 2026); 74 vencidas por USD 12,108.25 en 56 familias; 83 pagos hechos después del día 10. El dataset muestra el problema pero **no prueba el dolor operativo**: falta evidencia de campo (sección 6).

## 3. Qué hace (idea base)
- Lee el comprobante (monto, fecha, referencia) con un modelo de visión (Google Gemini).
- Lo cruza con la pensión pendiente y la marca como pagada.
- Si la confianza es baja, lo manda a un humano.
- Para quienes no pagan, ajusta canal, momento y tono según el historial de cada familia y propone acuerdos de pago dentro de las reglas del colegio.

**Diferenciador (idea base):** casi todos harán "recordatorios de pago". Muy pocos cerrarán el ciclo completo, de comprobante a registro de pago.

## 4. Expansión propuesta
| Área | Aporte |
| --- | --- |
| Verificación explícita (C4) | El modelo de visión (Google Gemini) solo extrae; reglas deterministas validan monto, referencia y duplicados |
| Tres salidas | Conciliado automático, revisión humana con motivo claro, o rechazado con aviso a la familia |
| Casos reales | Varios hermanos en una sola transferencia (comparten representante), pago parcial, pago de más y pago duplicado |
| Cobranza por segmentos | Perfil por familia calculado de su historial (atrasos, vencidas, pagos tardíos, monto) |
| Guardarraíles de mensajes | La IA redacta el tono; montos, fechas y reglas salen de la base, nunca del modelo; sin amenazas |
| Registro auditable | Cada decisión guarda motivo, confianza y quién aprobó |
| Cola de revisión | Una vista para resolver casos dudosos |

## 5. Límites y qué pasa si falla (C4)
- Imagen ilegible o confianza baja: va a revisión humana, no se concilia.
- Monto distinto al esperado: nunca se marca como pagada la pensión completa.
- Referencia ya vista: se marca duplicado y no se registra otra vez.
- Fallo del modelo o de n8n: el comprobante queda pendiente; nada se pierde ni se marca sin validar.
- No se envía cobranza sin una pensión realmente vencida en la base.
- La cobranza va solo al representante, nunca al estudiante.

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
WhatsApp Business real; conciliación contra extracto o API del banco; varios colegios con reglas distintas; aprendizaje del mejor canal con datos reales y consentimiento; integración con sistemas académico y de facturación; alertas de mora para dirección.

## 8. Decisión tomada: canal de entrada
**Telegram** en la demo, vía bot creado con BotFather y nodos de n8n. WhatsApp Business queda como escalabilidad; el flujo es el mismo y solo cambia la puerta de entrada. En Telegram, el bot solo puede escribirle a quien ya le escribió (comando start); para la demo basta con que los números de prueba hayan iniciado el chat.

## 9. Pendiente (depende de decisiones del equipo)
- - Origen de los comprobantes de prueba (deben ser sintéticos).
- Origen del canal/horario de contacto y de las reglas del colegio (el dataset no los trae).
- Nombre final del producto.
- Más evidencia de campo (personal de un colegio), si hay tiempo.
