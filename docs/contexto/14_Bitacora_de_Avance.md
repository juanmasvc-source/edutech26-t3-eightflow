# 14 · Bitácora de avance y estado actual

> **Documento vivo. Fuente de verdad: este archivo dentro del repo (`docs/contexto/`); el PDF del Drive es solo una copia.** Se actualiza con cada avance. **Última actualización: viernes 27 de noviembre de 2026, 22:24 (hora de Ecuador).** Una IA o persona nueva debe leer primero el 00 y después este documento para saber en qué punto estamos. Solo registra lo que el equipo ha informado; lo no confirmado se marca así.

## 1. Estado actual (resumen)
- **Fase:** hackathon en curso. Hacking de viernes 17:00 a sábado 14:00.
- **Proyecto:** EightFlow, conciliación de comprobantes de pago por visión + cobranza adaptativa + dashboard (documentos 10 al 13).
- **Repo:** https://github.com/juanmasvc-source/edutech26-t3-eightflow (público, cuenta de Juan Martín).
- **Canal de entrada de la demo:** Telegram (WhatsApp queda como escalabilidad).
- **Checkpoint 1:** README y archivos obligatorios subidos; la plataforma solo marca como faltante `n8n/*.json`. La confirmación del checkpoint la da la mesa técnica (sigue "Pendiente" en la plataforma).
- **Avance técnico:** bot de Telegram conectado a n8n Cloud y WF1 exportado en `n8n/wf1_conciliacion.json`; lee un comprobante sintético con Google Gemini. Aún no verifica ni registra pagos.
- **Siguiente paso:** reglas de verificación en n8n.

## Siguiente paso exacto
Crear las reglas de verificación en n8n, después del nodo Code de WF1 (`n8n/wf1_conciliacion.json`), cargando el dataset de pensiones (`pensiones.csv`):
1. Monto contra la pensión.
2. Referencia repetida.
3. Confianza.

## 2. Hecho hasta ahora
| Hora (vie 27) | Avance |
| --- | --- |
| 13:06 a 13:50 | Se recibió el contexto del concurso (reglas, rúbrica, track, agenda, dataset) y los datos del equipo; se limpió el ruido (T1, T2, Junior, premios, logística) |
| 13:57 a 14:20 | Se generaron los documentos 00 al 09 en PDF para el Drive del equipo |
| 14:13 a 14:20 | Se definió la idea base y se crearon los documentos 10 al 13; se quitó lo que adelantaba decisiones (cifras de ahorro, pila técnica) |
| 15:49 | Se aclaró que la entrevista no es un entregable aparte: es evidencia dentro del README (opcional según la organización) |
| 16:09 a 17:12 | Se discutió WhatsApp vs Telegram; se decidió **Telegram** para la demo |
| 16:13 a 16:56 | Se añadió el dashboard al flujo; se creó el diagrama de flujo e `Idea_base_v2` |
| 18:09 | No llegó invitación a la organización de GitHub; la plataforma indicó crear el repo en una cuenta personal |
| 18:14 a 18:31 | Repo creado como `edutech26-t3-eightflow` (público); se generaron README y archivos obligatorios |
| 18:36 a 18:49 | Juan clonó el repo en `C:\Users\DELL\edutech26-t3-eightflow` y se preparó el uso de Claude Code |
| 18:55 | La plataforma mostraba todo presente salvo `n8n/*.json` |
| ~19:00 | Se realizó una entrevista a un mentor (MENTOR-01); resumen en el documento 10 |
| 19:40 a 19:55 | Documentos actualizados con Telegram, repo real y entrevista; bitácora creada; contexto movido al repo con `AGENTS.md` |
| 22:24 | Bot de Telegram creado y conectado a n8n Cloud |
| 22:24 | Workflow WF1: Telegram Trigger, Get a file, Analyze an image (Gemini) y nodo Code que convierte la respuesta en campos (monto, fecha, referencia, banco, titular, confianza); termina respondiendo "Recibido" por Telegram. Exportado a `n8n/wf1_conciliacion.json` sin identificadores de la instancia |
| 22:24 | Probado con un comprobante sintético: lectura correcta |

## 3. Decisiones tomadas
| Decisión | Detalle |
| --- | --- |
| Track | T3, soluciones comerciales y administrativas |
| Idea | Conciliación de comprobantes con visión + cobranza adaptativa; la IA lee, reglas en código deciden |
| Canal | Telegram en la demo; WhatsApp como escalabilidad |
| Modelo de visión | Google Gemini (plan gratuito, nodo "Analyze image") en vez de Claude; Claude queda solo como asistente de construcción. Las decisiones siguen siendo de reglas en código |
| Modelo para mensajes de cobranza | Por definir |
| Dashboard | Incluido; prioridad: cola de revisión, resumen del día y mora |
| Repo | `edutech26-t3-eightflow`, público, en la cuenta de Juan Martín; los tres compañeros como colaboradores |
| Entrevista | Opcional según la organización; se hizo una a un mentor, como evidencia general |
| Documentos | Los 00 al 14 son el contexto oficial; los pendientes están marcados en el 00 |

## 4. Pendiente
- Reglas de verificación y registro de pagos en n8n.
- Definir el modelo que redactará los mensajes de cobranza.
- Comprobantes de prueba sintéticos y canal de contacto / reglas de acuerdos sintéticos (el dataset no los trae).
- Definir la pila técnica de almacenamiento, servicio de reglas y dashboard.
- Reparto de tareas por integrante y línea de tiempo hasta el sábado.
- Checkpoint 2 (sábado 12:30): demo mínima de punta a punta.
- Estimación de ahorro con cifras (documento 13).
- Pitch: el equipo lo desarrolla; solo está documentado el formato (documento 07).
- Descriptores de C6 de la rúbrica.

## 5. Cómo se trabaja con la IA en este equipo
- Un paso a la vez, con instrucciones simples y fáciles de copiar y pegar.
- Cuando hay código o archivos del repo, se usa **Claude Code** con un prompt listo, en vez de pasos manuales.
- La IA toma las decisiones técnicas por defecto, pero las deja registradas aquí.
- El desarrollo del pitch lo hace el equipo; la IA no escribe guion.
- Los datos son siempre sintéticos; nada de claves en el repo.

## 6. Reglas que no se pueden romper
- Todo commit del proyecto debe ser posterior al viernes 17:00.
- El tag `entrega` se crea una vez antes del sábado 14:00 y no se mueve.
- Declarar el uso de IA en `AI_USAGE.md`.
- Cada integrante que construye hace commits con su propia cuenta (mismo correo que en GitHub).

## 7. Historial de cambios de este documento
- 22:24 (vie 27): WF1 y prueba de lectura; cambio del modelo de visión a Gemini; entrevista confirmada en el README (commit `3ddbc49`); nuevo siguiente paso.
- 19:50 (vie 27): creación.
- 19:55 (vie 27): se añade "Siguiente paso exacto" y se mueve la fuente de verdad al repo (`docs/contexto/`, con `AGENTS.md` para traspaso entre agentes).
