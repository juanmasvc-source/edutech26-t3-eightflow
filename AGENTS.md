# AGENTS.md · Instrucciones para cualquier agente de IA (Claude Code, Antigravity, etc.)

Eres un agente de IA que ayuda al equipo **EightFlow** en el **Hackathon EduTech Eight Academy by n8n** (Track 3). Este archivo es la entrada: léelo completo antes de actuar.

## 1. Lee esto primero, en orden
1. `docs/contexto/00_LEEME_Indice_y_Contexto_IA.md` (índice y reglas del contexto).
2. `docs/contexto/14_Bitacora_de_Avance.md` (**estado actual, qué se hizo, decisiones, pendientes y siguiente paso exacto**).
3. `docs/contexto/15_Cambios_Descartes_y_Puntos_de_Guardado.md` (qué se cambió o descartó y cómo crear puntos de guardado). **Regla: antes de cambiar un workflow o un documento que funciona, deja un punto de guardado.**
4. Según la tarea: reglas (02), rúbrica (03), track (04), repo y entrega (06), idea (10), arquitectura (11), plan (12), ahorro C5 (13), dataset (08).
5. Para entender el flujo: `README.md` (sección Solución), `docs/arquitectura.md` y `data/README.md` (esquema de las hojas).

Si algo no está en esos documentos o en los JSON de `n8n/`, dilo; no lo inventes.

## 2. Proyecto en una frase
Tres workflows de n8n con Google Sheets como base, Telegram como canal y OpenAI (`gpt-4o-mini`) como IA: **A** envía recordatorios mensuales adaptados al atraso de cada familia; **B** lee el comprobante que la familia manda por foto, lo valida con código y lo deja "por verificar" para que la tesorera lo apruebe o rechace con botones; **C** muestra un tablero en vivo con semáforo. **La IA lee y redacta; el código filtra; la tesorera decide.** Datos 100 % sintéticos.

## 3. Mapa del repositorio
| Ruta | Qué es |
| --- | --- |
| `n8n/A_recordatorio_mensual.json` | Workflow A, saneado |
| `n8n/B_mensajes_entrantes.json` | Workflow B, saneado |
| `n8n/C_tablero_en_vivo.json` | Workflow C, saneado |
| `README.md` | Documento principal para el jurado |
| `docs/arquitectura.md` | Diagrama Mermaid y responsabilidades |
| `data/README.md` | Origen de los datos y esquema de Google Sheets |
| `AI_USAGE.md`, `PRIOR_WORK.md` | Declaraciones obligatorias |
| `docs/contexto/` | Base de conocimiento del concurso y del proyecto (documentos 00 al 15) |

## 4. Reglas que no se pueden romper
- Todo commit del proyecto debe ser posterior al viernes 27 de noviembre de 2026, 17:00 (hora de Ecuador).
- El tag `entrega` se crea una sola vez en `main` antes del sábado 28, 14:00 y no se mueve.
- Datos solo sintéticos. Nunca claves, tokens ni contraseñas en el repo (usar `.env`, que está en `.gitignore`; solo nombres en `.env.example`). Si encuentras un secreto, detente y avisa.
- No publicar el código de invitación del equipo ni URLs de webhook de producción.
- Declarar el uso de IA en `AI_USAGE.md` y los servicios y librerías de terceros en `PRIOR_WORK.md`.
- Workflows de n8n exportados en `n8n/*.json`, **siempre saneados** (ver sección 5).
- Documentar solo lo que está en los JSON; no inventar nodos ni funcionalidad.
- Commits pequeños, con mensajes descriptivos en español, hechos con la cuenta del integrante.
- El pitch lo desarrolla el equipo: no escribas guion de pitch.
- **Nadie hace commit directo a main. Todo cambio va en una rama y se integra por Pull Request con 1 aprobación. Merge con merge commit o rebase, NO squash, para conservar la autoría (rúbrica C3).**

## 5. Cómo sanear un workflow exportado antes de subirlo
Reemplaza o quita, sin imprimir los valores originales:
| Campo | Qué hacer |
| --- | --- |
| `credentials.*.id` | `<CREDENCIAL_GOOGLE_SHEETS>`, `<CREDENCIAL_OPENAI>` o `<CREDENCIAL_TELEGRAM>` (deja el `name`) |
| `documentId.value` de Google Sheets | `<GOOGLE_SHEET_ID>`; quita `cachedResultUrl` si aparece |
| `chatId` con un número fijo | `<TELEGRAM_CHAT_ID_TESORERA>` (es el nodo "Avisar a la tesorera" de B: el chat fijo es intencional, hace de panel de tesorería en la demo; no se cambia ni se marca como pendiente) |
| `path` del nodo Webhook | `<WEBHOOK_PATH_TABLERO>` |
| `meta.instanceId` | Cadena vacía |
| `id`, `versionId`, `webhookId`, `pinData` | Eliminar |

Después, re-escanea con grep (`sk-`, `\d{8,10}:[A-Za-z0-9_-]{30,}`, `Bearer`, `api_key`, `AIza`, cadenas de 40+ caracteres, números de 7+ dígitos) antes de hacer commit.

## 6. Cómo trabajar con el equipo
- El equipo es principiante en lo técnico; el capitán (Juan Martín) hace la mayor parte. Da instrucciones simples, **un paso a la vez**, fáciles de copiar y pegar.
- Toma las decisiones técnicas por defecto y regístralas en la bitácora; no pidas confirmar detalles menores.
- Responde en español.

## 7. Protocolo de actualización (obligatorio)
Al terminar cada tarea o bloque de trabajo, y siempre que cambie una decisión:
1. Edita `docs/contexto/14_Bitacora_de_Avance.md`:
   - Actualiza **Estado actual** y **Siguiente paso exacto**.
   - Añade una fila en **Hecho hasta ahora** con el día y la hora (Ecuador) y lo hecho.
   - Actualiza **Decisiones** y **Pendiente** si cambian.
   - Cambia la fecha de **Última actualización**.
2. Si cambió la idea, la arquitectura o el plan, actualiza también los documentos 10, 11 o 12, y el README si cambia lo que ve el jurado.
3. Haz commit (`docs: bitácora, <resumen>`) y push de tu rama.

## 8. Traspaso entre agentes o cuando se acaban los tokens
Antes de terminar, cuando el usuario diga "voy a cambiar de agente" o "me quedo sin tokens": ejecuta el protocolo anterior y deja en la bitácora un bloque **"Siguiente paso exacto"** con el comando o archivo concreto por el que seguir y cualquier cosa a medias (rama, Pull Request abierto, archivo sin terminar).
