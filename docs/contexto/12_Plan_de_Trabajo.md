# 12 · Plan de Trabajo

> **Estado al sábado 28, 02:32.** Reglas y criterios derivados de las bases del concurso, más el estado de cada criterio. El reparto por persona sigue en "Pendiente".

## 1. Estado
- Repo público: https://github.com/juanmasvc-source/edutech26-t3-eightflow, con colaboradores añadidos.
- Workflows A, B y C exportados y saneados en `n8n/` (rama `feat/workflows-n8n`, integrados por Pull Request). El WF1 se descartó.
- Documentación del repo actualizada según los workflows.
- Entrevista a un mentor realizada (documento 10).
- **Forma de trabajo:** nadie hace commit directo a `main`; todo va en una rama y se integra por Pull Request (ver `AGENTS.md`).
- **Puntos de guardado:** antes de cambiar un workflow o un documento que funciona, se deja un punto de guardado (copia en n8n o tag `punto-NN` en el repo). Detalle y lista de cambios y descartes en el documento 15. Primer tag: `punto-01`, sobre `main` tras fusionar el PR #1.
- Regla permanente: todo commit del proyecto debe ser posterior al kick-off, y el tag `entrega` no se mueve después de las 14:00 del sábado.

## 2. Hitos fijos (documento 05)
| Hito | Hora | Estado |
| --- | --- | --- |
| Kick-off y creación del repo | Vie 17:00 | Hecho |
| Checkpoint 1: README con problema, usuario, evidencia y arquitectura | Vie 19:00 | README subido; confirmación de la mesa técnica |
| Checkpoint 2: demo mínima de punta a punta | Sáb 12:30 | Workflows listos; falta activarlos y probarlos en vivo |
| Code freeze: tag `entrega` y formulario | Sáb 14:00 | Pendiente |

## 3. Criterios de "hecho" (derivados de la rúbrica)
| Criterio | Hecho cuando | Estado |
| --- | --- | --- |
| C1 | README con usuario concreto, evidencia de entrevista y lo que NO resolvemos | Hecho (evidencia de campo parcial) |
| C2 | El flujo comprobante → pago registrado corre en vivo, sin pasos manuales ocultos | Pendiente de prueba en vivo; la aprobación humana está declarada |
| C3 | Commits distribuidos en el tiempo y entre integrantes; `.env.example`; README para ejecutarlo; sin secretos | README con pasos; faltan commits de los demás integrantes |
| C4 | Workflows exportados en `/n8n`; reglas explicables; qué pasa si falla | Hecho en el README y los documentos 10 y 11 |
| C5 | Ahorro de tiempo o dinero estimado con supuestos claros | Pendiente (documento 13) |
| C6 | `docs/pitch.pdf` listo y ensayo cronometrado | Pendiente (lo hace el equipo) |

## 4. Declaraciones obligatorias
- **AI_USAGE.md:** Claude Code para construir; OpenAI `gpt-4o-mini` en el producto.
- **PRIOR_WORK.md:** n8n Cloud, Telegram Bot API, OpenAI API y Google Sheets.
- **data/README.md:** datos sintéticos y esquema de las hojas.

## 5. Pendiente
- Lista de "Siguiente paso exacto" en la bitácora (documento 14).
- Reparto de tareas por integrante (roles de la plataforma: Datos e IA, Construcción, Producto y Automatización, orientativos).
- Momento de congelar funciones nuevas.
- Riesgos y respuestas concretas.
