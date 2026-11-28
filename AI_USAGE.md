# Uso de IA

| Herramienta | Papel | Para qué | Estado |
| --- | --- | --- | --- |
| **Google Gemini** (plan gratuito; nodo de n8n "Analyze image", modelo `gemini-3.5-flash-lite`) | Modelo de visión | Lee los comprobantes de transferencia (monto, fecha, referencia, banco, titular y confianza) | En uso en [WF1](n8n/wf1_conciliacion.json); probado con un comprobante sintético |
| **Claude** (Anthropic) | Asistente de construcción | Apoya al equipo al construir el proyecto, incluida la documentación del repositorio | En uso |
| _Por definir_ | Modelo de lenguaje | Redactará los mensajes de cobranza; los montos y las fechas salen de la base de datos | Pendiente |

Claude no forma parte del flujo en ejecución: se usa solo como asistente de construcción.

## Quién decide

**Las decisiones las toman reglas en código, no la IA.** En el diseño, las reglas determinan si un pago se registra, va a revisión o se rechaza, y si un acuerdo de cobranza cabe en las reglas del colegio. Los casos dudosos los resuelve una persona. Estas reglas todavía están pendientes de implementar.
