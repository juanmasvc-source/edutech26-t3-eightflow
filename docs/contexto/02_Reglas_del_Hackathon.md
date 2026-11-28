# 02 · Reglas del Hackathon (vigentes durante el evento)

> Solo se incluyen reglas que aplican **ya iniciado el hackathon**. Se descartaron los checklists previos al evento (inscripción, instalación de herramientas, qué traer).

## 1. Ventana de trabajo
- Todo el código del proyecto se escribe entre el **viernes 17:00 y el sábado 14:00** (hora de Ecuador).
- Cada equipo compite en **un solo track** y en **una sola categoría**.
- El track se puede cambiar solo hasta el **checkpoint 1: viernes 19:00**.
- Se puede seguir trabajando de forma remota después del cierre de sede (viernes 21:00); los commits fuera de sede son válidos.

## 2. Qué se puede usar
- Librerías open source, APIs, plantillas de n8n y boilerplates públicos, **siempre que se declaren en `PRIOR_WORK.md`**.
- Ideas, bocetos e investigación previa están permitidos; **un proyecto previo, no**.
- Inteligencia artificial para construir: permitida y **debe declararse en `AI_USAGE.md`** (qué herramientas y para qué). Usarla no resta puntos; ocultarla es causal de descalificación. El jurado valora el criterio con el que se usó.

## 3. Datos y privacidad
- Prohibido usar datos reales de estudiantes, familias o docentes (LOPDP). Solo datos sintéticos o anonimizados.
- La organización entrega un dataset ficticio de colegio (ver documento 08).
- Si se entrevista a personas, no registrar nombres completos ni datos sensibles: usar códigos como `EST-014`.
- Proyectos que involucren menores deben explicar en el README cómo protegerían sus datos en una implementación real.
- Nunca subir claves, tokens ni contraseñas: usar `.env` y `.gitignore`. Una clave expuesta obliga a rotarla y queda registrada como incidente.

## 4. Qué se evalúa: el repositorio
- El repositorio entregado es el que se evalúa. **Lo que no está en el tag `entrega` no existe para el jurado.**
- Debe existir un historial de commits distribuido en el tiempo y entre integrantes. Un solo commit gigante a último minuto resta en la rúbrica.
- Cada integrante que construye debe tener commits con su usuario de GitHub (con el mismo correo configurado en git).

## 5. Demo
- La demo debe correr **en vivo**.
- Un video solo se acepta como respaldo si la mesa técnica confirma una falla de conectividad de la sede; el jurado lo registra.
- El jurado evalúa con lo que ve y con el repositorio.

## 6. Causales de descalificación
- Commits del proyecto con fecha anterior al kick-off sin declarar en `PRIOR_WORK.md`.
- Plagio de un proyecto existente presentado como propio.
- Uso de datos personales reales.
- Incumplimiento del código de conducta.
- Entregar después del code freeze sin autorización del comité.
- No declarar el uso de IA.

## 7. Filtro de admisibilidad (pasa o no pasa)
Un equipo que no cumple los cinco puntos no es evaluado:
| Código | Condición |
| --- | --- |
| A1 | Repositorio creado después del kick-off. Nota: no hubo invitación a la organización; la plataforma indica crearlo en la cuenta de un integrante y registrar la URL |
| A2 | Tag `entrega` creado antes de las 14:00 del sábado y no movido después |
| A3 | `README.md`, `PRIOR_WORK.md` y `AI_USAGE.md` presentes |
| A4 | El proyecto corresponde al track inscrito |
| A5 | Declaración de datos sintéticos firmada en el formulario de entrega |
