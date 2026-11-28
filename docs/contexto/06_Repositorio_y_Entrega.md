# 06 · Repositorio y Entrega

## 1. Repositorio (cómo se creó realmente)
- No llegó invitación a la organización de GitHub. La plataforma indica que una persona del equipo crea el repo en su cuenta de GitHub (New repository), lo deja **público** y agrega a los compañeros como colaboradores (Settings, Collaborators).
- Nombre exigido por la plataforma: `edutech26-t3-eightflow`.
- **Nuestro repo:** https://github.com/juanmasvc-source/edutech26-t3-eightflow (cuenta de Juan Martín, público).
- Colaboradores: anthalesspm-beep, Yray7, vivivobolu-tech.
- La URL se registra en la plataforma, en la sección "Repositorio".
- Regla vigente: todo commit del proyecto debe ser posterior al kick-off (viernes 17:00).

## 2. Estructura obligatoria
```
edutech26-t3-eightflow/
 README.md        problema, usuario, solución, cómo correrlo, equipo
 PRIOR_WORK.md    todo lo que no escribimos en el evento
 AI_USAGE.md      qué herramientas de IA usamos y para qué
 LICENSE          MIT recomendado
 .env.example     variables necesarias, sin valores reales
 docs/
   arquitectura.png   diagrama de la solución
   pitch.pdf          presentación del Show and Tell
 n8n/
   *.json             workflows exportados
 data/
   README.md          origen de los datos; confirmar que son sintéticos
 src/                 el código
```

## 3. Reglas de commits
- Commits pequeños y frecuentes; el jurado revisa el historial.
- Todos los integrantes que construyen deben tener commits con su usuario.
- Configurar git con el mismo correo de la cuenta de GitHub: `git config --global user.email`.
- Mensajes descriptivos, por ejemplo `feat: alerta por pensión vencida en flujo n8n`, no `cambios`.
- Nunca subir claves, tokens ni contraseñas. Usar `.env` y `.gitignore`.

## 4. Cómo entregar (antes del sábado 14:00)
Como `main` está protegido (solo Pull Request), no se hace `git push origin main`:
1. Fusionar en `main` el último Pull Request con todo lo de la entrega.
2. Actualizar la copia local y crear y subir solo el tag:
```
git checkout main
git pull
git tag entrega
git push origin entrega
```
Luego, en la plataforma, pestaña **Entregar proyecto**:
- Confirmar la URL del repositorio.
- Pegar el enlace a la demo desplegada, o indicar "ejecución local".
- Subir el PDF del pitch.
- Marcar las declaraciones: datos sintéticos, trabajo previo declarado y uso de IA declarado.
- Pulsar **Entregar proyecto**. Llega un correo con el hash del commit evaluado.

> Si el tag `entrega` se mueve después de las 14:00, el sistema lo detecta y el comité revisa el caso.

## 5. Secciones de la plataforma del equipo
| Sección | Para qué |
| --- | --- |
| Mi equipo | Datos del equipo e integrantes |
| Repositorio | Registrar la URL del repo |
| Pedir mentor | Solicitar mentoría |
| Entregar proyecto | Formulario de entrega |
| Resultado | Resultados del evento |

## 6. Lista de verificación de entrega
- README, PRIOR_WORK.md y AI_USAGE.md presentes y completos.
- `.env.example` sin valores reales; ningún secreto en el historial.
- `/n8n` con los workflows exportados.
- `data/README.md` confirma que los datos son sintéticos.
- `docs/arquitectura.png` y `docs/pitch.pdf` presentes.
- Tag `entrega` creado antes de las 14:00 y no movido.
