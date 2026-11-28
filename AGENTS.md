# AGENTS.md · Instrucciones para cualquier agente de IA (Claude Code, Antigravity, etc.)

Eres un agente de IA que ayuda al equipo **EightFlow** en el **Hackathon EduTech Eight Academy by n8n** (Track 3). Este archivo es la entrada: léelo completo antes de actuar.

## 1. Lee esto primero, en orden
1. `docs/contexto/00_LEEME_Indice_y_Contexto_IA.md` (índice y reglas del contexto).
2. `docs/contexto/14_Bitacora_de_Avance.md` (**estado actual, qué se hizo, decisiones, pendientes y siguiente paso**).
3. Según la tarea: reglas (02), rúbrica (03), track (04), repo y entrega (06), idea (10), arquitectura (11), dataset (08).

Si algo no está en esos documentos, dilo; no lo inventes.

## 2. Proyecto en una frase
Un flujo en n8n que lee el comprobante de transferencia que una familia envía por **Telegram** (WhatsApp es solo escalabilidad), lo concilia con la pensión pendiente y registra el pago; si hay duda va a revisión humana. También hace cobranza adaptativa y tiene un dashboard para tesorería. **La IA solo lee el comprobante; reglas en código deciden.** Datos 100 % sintéticos.

## 3. Reglas que no se pueden romper
- Todo commit del proyecto debe ser posterior al viernes 27 de noviembre de 2026, 17:00 (hora de Ecuador).
- El tag `entrega` se crea una sola vez antes del sábado 28, 14:00 y no se mueve.
- Datos solo sintéticos. Nunca claves, tokens ni contraseñas en el repo (usar `.env`, que está en `.gitignore`; solo nombres en `.env.example`).
- Declarar el uso de IA en `AI_USAGE.md` y las librerías de terceros en `PRIOR_WORK.md`.
- Workflows de n8n exportados en `n8n/*.json`.
- Commits pequeños, con mensajes descriptivos, hechos con la cuenta del integrante.
- El pitch lo desarrolla el equipo: no escribas guion de pitch.

## 4. Cómo trabajar con el equipo
- El equipo es principiante en lo técnico; el capitán (Juan Martín) hace la mayor parte. Da instrucciones simples, **un paso a la vez**, fáciles de copiar y pegar.
- Toma las decisiones técnicas por defecto y regístralas en la bitácora; no pidas confirmar detalles menores.
- Responde en español.

## 5. Protocolo de actualización (obligatorio)
Al terminar cada tarea o bloque de trabajo, y siempre que cambie una decisión:
1. Edita `docs/contexto/14_Bitacora_de_Avance.md`:
   - Actualiza **Estado actual** y **Siguiente paso exacto**.
   - Añade una fila en **Hecho hasta ahora** con la hora (Ecuador) y lo hecho.
   - Actualiza **Decisiones** y **Pendiente** si cambian.
   - Cambia la fecha de **Última actualización**.
2. Si cambió la idea, la arquitectura o el plan, actualiza también los documentos 10, 11 o 12.
3. Haz commit (`docs: bitácora, <resumen>`) y push.

## 6. Traspaso entre agentes o cuando se acaban los tokens
Antes de terminar, cuando el usuario diga "voy a cambiar de agente" o "me quedo sin tokens": ejecuta el protocolo anterior y deja en la bitácora un bloque **"Siguiente paso exacto"** con el comando o archivo concreto por el que seguir y cualquier cosa a medias.
