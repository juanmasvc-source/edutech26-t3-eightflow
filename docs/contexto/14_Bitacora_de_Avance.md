# 14 · Bitácora de avance y estado actual

> **Documento vivo. Fuente de verdad: este archivo dentro del repo (`docs/contexto/`); el PDF del Drive es solo una copia.** Se actualiza con cada avance. **Última actualización: sábado 28 de noviembre de 2026, 10:49 (hora de Ecuador).** Una IA o persona nueva debe leer primero el 00 y después este documento para saber en qué punto estamos. Solo registra lo que el equipo ha informado; lo no confirmado se marca así.

## 1. Estado actual (resumen)
- **Fase:** hackathon en curso. Hacking de viernes 17:00 a sábado 14:00. Checkpoint 2 a las 12:30.
- **Proyecto:** EightFlow, conciliación de comprobantes + recordatorios adaptados + tablero en vivo (documentos 10 al 13).
- **Repo:** https://github.com/juanmasvc-source/edutech26-t3-eightflow (público, cuenta de Juan Martín).
- **Workflows:** A (recordatorio mensual), B (mensajes entrantes) y C (tablero en vivo), en `n8n/`. Base en Google Sheets, bot de Telegram del compañero, OpenAI `gpt-4o-mini`. Exportados con `active: false`.
- **Forma de trabajo:** ramas y Pull Request; nadie hace commit directo a `main` (ver `AGENTS.md`). Puntos de guardado según el documento 15; `punto-01` = `main` tras el PR #1.
- **En curso:** PR #2 (`docs/correcciones-y-doc15` → `main`) con el chat fijo de la tesorera como intencional, la clave `id_familia`, el documento 15 y la entrega por tag.

## Siguiente paso exacto
0) Revisar y aprobar el PR #2; fusionarlo con merge commit (no squash) y crear `punto-02` sobre `main` (`git checkout main; git pull; git tag punto-02; git push origin punto-02`).
a) Confirmar si A debe leer el mismo documento de Google Sheets que B y C (hoy A usa otro) y unificar.
b) Probar `gpt-4.1-nano` en los 2 nodos HTTP ("LLM lee comprobante" en B y "LLM redacta mensaje" en A) con 5–6 comprobantes sintéticos, incluso borrosos. Si falla, volver a `gpt-4o-mini` o evaluar `gpt-5-nano`. Actualizar `AI_USAGE.md` con el modelo final.
c) Publicar (activar) los 3 workflows antes de la demo.
d) Estimación de ahorro C5 con números reales (documento 13).
e) Antes de las 14:00: re-escanear secretos, re-exportar y sanear los workflows (mismos marcadores que en `n8n/`), `docs/pitch.pdf` (lo hace el equipo), tag `entrega` en `main` y formulario de entrega.

## 2. Hecho hasta ahora
| Hora | Avance |
| --- | --- |
| Vie 13:06 a 13:50 | Se recibió el contexto del concurso (reglas, rúbrica, track, agenda, dataset) y los datos del equipo; se limpió el ruido (T1, T2, Junior, premios, logística) |
| Vie 13:57 a 14:20 | Se generaron los documentos 00 al 09 en PDF para el Drive del equipo |
| Vie 14:13 a 14:20 | Se definió la idea base y se crearon los documentos 10 al 13; se quitó lo que adelantaba decisiones (cifras de ahorro, pila técnica) |
| Vie 15:49 | Se aclaró que la entrevista no es un entregable aparte: es evidencia dentro del README (opcional según la organización) |
| Vie 16:09 a 17:12 | Se discutió WhatsApp vs Telegram; se decidió **Telegram** para la demo |
| Vie 16:13 a 16:56 | Se añadió el dashboard al flujo; se creó el diagrama de flujo e `Idea_base_v2` |
| Vie 18:09 | No llegó invitación a la organización de GitHub; la plataforma indicó crear el repo en una cuenta personal |
| Vie 18:14 a 18:31 | Repo creado como `edutech26-t3-eightflow` (público); se generaron README y archivos obligatorios |
| Vie 18:36 a 18:49 | Juan clonó el repo en `C:\Users\DELL\edutech26-t3-eightflow` y se preparó el uso de Claude Code |
| Vie 18:55 | La plataforma mostraba todo presente salvo `n8n/*.json` |
| Vie ~19:00 | Se realizó una entrevista a un mentor (MENTOR-01); resumen en el documento 10 |
| Vie 19:40 a 19:55 | Documentos actualizados con Telegram, repo real y entrevista; bitácora creada; contexto movido al repo con `AGENTS.md` |
| Vie 22:24 | Bot de Telegram conectado a n8n Cloud; WF1 (lectura con Gemini) probado con un comprobante sintético. **Descartado después** |
| Sáb 02:13 | Un compañero exportó los workflows A, B y C, construidos con Claude Code: Google Sheets (familias, cuotas, pagos, config), su bot de Telegram y OpenAI `gpt-4o-mini` vía HTTP Request. Reemplazan a WF1 |
| Sáb 02:32 | Revisión de seguridad de A, B y C (sin tokens ni claves); copias saneadas en `n8n/`; WF1 eliminado; README, arquitectura, `AI_USAGE.md`, `PRIOR_WORK.md`, `.env.example`, `data/README.md` y documentos 10 a 13 actualizados. Todo en la rama `feat/workflows-n8n` |
| Sáb 02:32 | Regla "solo por Pull Request" en `AGENTS.md`; ruleset `proteger-main` activo en GitHub (impide borrar `main` y hacer force push, y exige PR con 1 aprobación; los admins pueden saltárselo; no afecta a los tags). Pull Request abierto de `feat/workflows-n8n` hacia `main` |
| Sáb (mañana) | PR #1 fusionado en `main`; tag `punto-01` sobre ese commit |
| Sáb 10:49 | Rama `docs/correcciones-y-doc15`: el chat fijo de la tesorera queda como intencional (panel de tesorería de la demo) en todos los documentos; relación de hojas por `id_familia`; documento 15 añadido (índice, AGENTS, 12 y 14); "Cómo entregar" del 06 sin push a `main`. PR #2 abierto |

## 3. Decisiones tomadas
| Decisión | Detalle |
| --- | --- |
| Track | T3, soluciones comerciales y administrativas |
| Idea | Conciliación de comprobantes + recordatorios adaptados; la IA lee y redacta, el código filtra y la tesorera decide |
| Canal | Telegram en la demo (bot del compañero); WhatsApp como escalabilidad |
| Workflows | A, B y C reemplazan a WF1 |
| Base de datos | Google Sheets: `familias`, `cuotas`, `pagos`, `config` |
| IA en el producto | OpenAI `gpt-4o-mini` vía HTTP Request (lectura de comprobantes y redacción); reemplaza a Gemini |
| IA para construir | Claude Code |
| Aprobación de pagos | Siempre humana, con botones Aprobar/Rechazar en Telegram |
| Panel de tesorería | El aviso con botones llega a un chat fijo de Telegram que hace de panel de tesorería en la demo; es intencional y el valor no se publica (en el repo, `<TELEGRAM_CHAT_ID_TESORERA>`). No se cambia |
| Dashboard | Tablero en vivo de solo lectura (C) |
| Repo | `edutech26-t3-eightflow`, público, en la cuenta de Juan Martín; los tres compañeros como colaboradores |
| Integración | Solo por Pull Request con 1 aprobación; merge commit o rebase, no squash (conserva la autoría, C3). Ruleset `proteger-main` en GitHub |
| Entrevista | Opcional según la organización; se hizo una a un mentor, como evidencia general |
| Documentos | Los 00 al 15 son el contexto oficial; los pendientes están marcados en el 00 |
| Puntos de guardado | Antes de cambiar un workflow o un documento que funciona, se deja un punto de guardado (documento 15). En el repo, tags `punto-NN` tras cada fusión comprobada |

## 4. Pendiente
- Los puntos a) a e) de "Siguiente paso exacto".
- `docs/arquitectura.png`.
- Commits de los demás integrantes con sus cuentas (C3).
- Reparto de tareas por integrante.
- Pitch: el equipo lo desarrolla; solo está documentado el formato (documento 07).
- Descriptores de C6 de la rúbrica.

## 5. Cómo se trabaja con la IA en este equipo
- Un paso a la vez, con instrucciones simples y fáciles de copiar y pegar.
- Cuando hay código o archivos del repo, se usa **Claude Code** (u otro agente, como Antigravity) con un prompt listo, en vez de pasos manuales.
- La IA toma las decisiones técnicas por defecto, pero las deja registradas aquí.
- El desarrollo del pitch lo hace el equipo; la IA no escribe guion.
- Los datos son siempre sintéticos; nada de claves en el repo.

## 6. Reglas que no se pueden romper
- Todo commit del proyecto debe ser posterior al viernes 17:00.
- El tag `entrega` se crea una vez antes del sábado 14:00 y no se mueve.
- Declarar el uso de IA en `AI_USAGE.md`.
- Cada integrante que construye hace commits con su propia cuenta (mismo correo que en GitHub).
- Nadie hace commit directo a `main`: rama y Pull Request.

## 7. Historial de cambios de este documento
- 19:50 (vie 27): creación.
- 19:55 (vie 27): se añade "Siguiente paso exacto" y se mueve la fuente de verdad al repo (`docs/contexto/`, con `AGENTS.md` para traspaso entre agentes).
- 22:24 (vie 27): WF1 y prueba de lectura; cambio del modelo de visión a Gemini; entrevista confirmada en el README (commit `3ddbc49`); nuevo siguiente paso.
- 02:32 (sáb 28): WF1 reemplazado por A, B y C; OpenAI en lugar de Gemini; nuevo siguiente paso a) a f).
- 10:49 (sáb 28): el chat fijo de la tesorera deja de ser pendiente (es intencional); documento 15 y puntos de guardado; siguiente paso 0) a e).
