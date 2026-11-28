# 00 · LEEME: Índice y contexto para IA

> **Equipo EightFlow · Hackathon EduTech Eight Academy by n8n · Track 3.** Esta carpeta contiene el contexto limpio y verificado del concurso. Si eres una IA o una persona nueva en el proyecto, lee primero este documento.

## Estado actual
- Evento: viernes 27 y sábado 28 de noviembre de 2026, Quito (hora de Ecuador, UTC-5).
- Fase: el hackathon está por comenzar o ya empezó; todo el contexto de esta carpeta asume que estamos dentro del evento.
- Idea del equipo: **definida e implementada** en tres workflows de n8n (A recordatorio mensual, B mensajes entrantes, C tablero en vivo) con Google Sheets, Telegram y OpenAI `gpt-4o-mini` (ver documentos 10 al 13). Canal de la demo: **Telegram** (WhatsApp queda como escalabilidad).
- Repo: https://github.com/juanmasvc-source/edutech26-t3-eightflow (público). README, archivos obligatorios y workflows en `n8n/`. Entrevista a un mentor hecha. Cambios por rama y Pull Request.

## Orden de lectura
| Doc | Nombre | Para qué sirve |
| --- | --- | --- |
| 01 | Resumen_Hackathon | Qué es el evento y qué se premia |
| 02 | Reglas_del_Hackathon | Reglas vigentes durante el evento |
| 03 | Rubrica_de_Evaluacion | Cómo nos van a puntuar |
| 04 | Track_3 | Nuestro track y su criterio especial |
| 05 | Cronograma_y_Checkpoints | Qué falta y cuándo |
| 06 | Repositorio_y_Entrega | Estructura del repo, commits y entrega |
| 07 | Show_and_Tell_Formato | Formato y requisitos de la presentación |
| 08 | Dataset_Colegio | Datos sintéticos que podemos usar |
| 09 | Equipo_EightFlow | Integrantes y datos de la plataforma |

## Documentos de nuestra propuesta
| Doc | Nombre | Para qué sirve |
| --- | --- | --- |
| 10 | Idea_y_Propuesta | Problema, usuario, solución, alcance y escalabilidad |
| 11 | Arquitectura_y_n8n | Flujo conceptual y reglas de diseño (preliminar) |
| 12 | Plan_de_Trabajo | Reglas previas, hitos y criterios de hecho |
| 13 | Estimacion_Ahorro_C5 | Qué exige C5 y datos verificados (pendiente de cifras) |
| 14 | Bitacora_de_Avance | **Estado actual, qué se ha hecho, decisiones y pendientes (leer después de este índice)** |
| 15 | Cambios_Descartes_y_Puntos_de_Guardado | Qué se cambió o descartó y por qué; regla de puntos de guardado antes de cambiar algo que funciona |

## Pendientes (requieren el proyecto más desarrollado)
- Doc 10: datos de prueba y más evidencia de campo (la entrevista a un mentor ya está hecha).
- Doc 11: pila técnica, workflows, esquema de datos y umbrales.
- Doc 12: reparto por persona, línea de tiempo interna y riesgos.
- Doc 13: estimación de ahorro con cifras (hoy solo datos verificados).
- Descriptores de C6 de la rúbrica (no estaban en el material).

Estado de versiones: **todos los documentos 00 al 15 son la versión oficial vigente** (sábado 28 de noviembre de 2026; el 15 se añadió a las 02:45).

## Prioridades que se deducen de la rúbrica
- **C2 (25 %) es el criterio más pesado:** el flujo principal debe correr en vivo de punta a punta. Si C2 es 1, el total no pasa de 60/100.
- En T3, C5 exige **estimar el ahorro de tiempo o dinero** del proceso automatizado.
- Los workflows de n8n deben estar exportados en la carpeta `/n8n` del repositorio para que cuenten en C4.
- Commits pequeños y frecuentes de todos los que construyen.

## Instrucción de arranque para pegar en una IA nueva
```
Estoy en el Hackathon EduTech Eight Academy by n8n con mi
equipo EightFlow (Track 3, soluciones comerciales y
administrativas). Te adjunto documentos con el contexto
verificado del concurso. Léelos en orden (00 al 15; el 14 es la bitácora con el estado actual y el 15 registra cambios y puntos de guardado). Usa
solo ese contexto para reglas, rubrica y fechas; si algo no
esta en los documentos, dimelo en vez de inventarlo. Nuestra
idea esta en los documentos 10 al 13.
```

## Notas de calidad de este contexto
- Fuente: página oficial del evento, guía del hacker, rúbrica y dataset entregado por la organización, más los datos de la plataforma del equipo.
- Se descartó lo que no afecta al equipo ahora: tracks T1 y T2 (solo mencionados), categoría Junior, premios, logística de sede y checklists previos al evento.
- Hay datos marcados "por confirmar" por la propia organización (organización de GitHub, aforo y redes). Se señalan donde aparecen.
