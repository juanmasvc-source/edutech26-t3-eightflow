# Trabajo previo

No hay proyecto previo. Todo el código y los workflows se hicieron durante el hackathon.

## Servicios y herramientas de terceros

| Servicio o herramienta | Licencia o condiciones | Uso |
| --- | --- | --- |
| n8n Cloud (nodos Telegram, Telegram Trigger, Google Sheets, HTTP Request, Code, Switch, If, Schedule, Webhook y Respond to Webhook) | Servicio de terceros | Orquestación de los workflows A, B y C |
| Telegram Bot API | Servicio de terceros | Canal con las familias y con tesorería |
| OpenAI API (`gpt-4o-mini`) | Servicio de terceros, de pago por uso | Lectura de comprobantes y redacción de recordatorios |
| Google Sheets | Servicio de terceros | Base de datos (familias, cuotas, pagos y configuración) |

Los nodos de código usan solo JavaScript estándar y las funciones de n8n; no importan librerías externas.
