# 11 · Arquitectura y n8n

> **Estado: preliminar.** Solo contiene lo que se deduce de la idea base. Las decisiones técnicas concretas se toman al construir y se registran aquí; están listadas en "Pendiente".

## 1. Flujo conceptual
```
Comprobante (imagen) + código de familia
        |
   Entrada: bot de Telegram + n8n
        |
   Modelo de visión (Gemini) -> monto, fecha, referencia, banco, titular, confianza
        |
   Validación con reglas contra la pensión pendiente
        |
  conciliado | revisión humana | rechazado
        |
   registro de pago / cola / aviso a la familia

Cobranza adaptativa:
  pensiones vencidas -> perfil por familia -> mensaje y acuerdo -> envío -> registro
```

## Canal de entrada decidido
Telegram (bot con BotFather y nodos de n8n) en la demo; WhatsApp Business queda como escalabilidad con el mismo flujo.

## Workflows
| Workflow | Archivo | Nodos | Estado |
| --- | --- | --- | --- |
| WF1 Conciliación | `n8n/wf1_conciliacion.json` | Telegram Trigger, Get a file, Analyze an image (Gemini `gemini-3.5-flash-lite`), Code in JavaScript, Send a text message | Lectura probada con un comprobante sintético; sin reglas de verificación todavía |

Plataforma: n8n Cloud.

## Diagrama de flujo completo
Diagrama: ver `docs/arquitectura.md` (Mermaid) en el repo.

## 2. Qué verifica (de la idea base)
| Verificación | Qué comprueba |
| --- | --- |
| Monto | Coincide con lo adeudado (con beca aplicada) |
| Referencia | No fue usada antes |
| Duplicados | El mismo comprobante no se registra dos veces |

Además se propone validar fecha, familia y nivel de confianza (ver Pendiente).

## 3. Reglas de diseño
- El modelo de visión (Google Gemini, plan gratuito, nodo "Analyze image") **extrae**; las reglas **deciden**.
- Ante duda, revisión humana. Nada se marca como pagado sin validar.
- Montos, fechas y reglas de acuerdo salen de la base, no del modelo de lenguaje.
- Cada decisión queda registrada.

## 4. Datos disponibles
Dataset del colegio ficticio (documento 08): estudiantes, pensiones, asistencia, notas, horarios y docentes. Perfil por familia a partir de pensiones y estudiantes (representante y beca).

## 5. Privacidad
Datos sintéticos; códigos EST-### y REP-###. En una implementación real: consentimiento, retención mínima de imágenes y cifrado, a explicar en el README.

## 6. Pendiente
- Pila técnica (almacenamiento, servicio de reglas, vista de revisión).
- Workflows de n8n posteriores a WF1.
- Esquema de datos y estructura de `src/`.
- Variables de entorno de `.env.example`.
- Generación de comprobantes sintéticos y casos de prueba.
- Umbral de confianza.
- Diagrama `docs/arquitectura.png`.
