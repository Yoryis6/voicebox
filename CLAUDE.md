# Instrucciones para Claude en este proyecto

Responde siempre en español. Los comandos y palabras clave de programación se dejan tal cual.
El usuario prefiere comandos listos para copiar y ejecutar, no pasos manuales. Cuando puedas ejecutar un comando y leer su salida, hazlo tú en lugar de pedir capturas de pantalla.

## Flujo de trabajo (en este orden)

1. **Idea → especificación**: para algo nuevo usa la habilidad de lluvia de ideas de Superpowers; si el proyecto usa Spec Kit (carpeta `.specify/`), sigue `/speckit.specify` → `/speckit.plan` → `/speckit.tasks` → `/speckit.implement`.
2. **Plan**: escribe el plan con la habilidad de planes de Superpowers antes de tocar código.
3. **Pruebas primero**: usa la habilidad de desarrollo guiado por pruebas de Superpowers. Si TDD Guard está activo, no intentes saltártelo.
4. **Documentación actual**: antes de usar cualquier biblioteca externa, consulta Context7 (agrega "use context7" o la versión exacta que usa el proyecto).
5. **Navegar código**: en proyectos grandes prefiere las herramientas de Serena (buscar símbolos, referencias) antes que leer archivos completos.
6. **Probar en el navegador**: usa Playwright para abrir la página, hacer clic y revisar la consola.
7. **Revisión**: al terminar usa `/code-review` o el kit de revisión de PR antes de confirmar cambios; para el mensaje de confirmación usa `/commit`.

## Agentes especializados

Delega a subagentes cuando la tarea sea claramente de un área (backend, frontend, pruebas, depuración, bases de datos). Hay agentes de wshobson/agents y VoltAgent disponibles; elige el más específico.

## Si una herramienta no está disponible

Si Context7, Serena o Playwright no aparecen o fallan, sigue con las herramientas básicas (Grep, Read, búsqueda web) y avísalo en la respuesta. No inventes resultados.

## Memoria

claude-mem guarda contexto entre sesiones. No repitas preguntas cuya respuesta ya esté en la memoria del proyecto.
