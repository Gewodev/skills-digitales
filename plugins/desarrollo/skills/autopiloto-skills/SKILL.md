---
name: autopiloto-skills
description: Elige sola qué skills usar y en qué orden al construir, corregir, revisar o lanzar webs, apps, software, 3D, video o firmware. Usar al empezar cualquier tarea de desarrollo o diseño con más de un paso, o cuando no esté claro qué skill corresponde.
---

# Autopiloto de skills

Muchas skills aparecen en el listado solo con su nombre. Esta tabla dice cuándo invocarlas.

## Regla

La tabla orienta; la petición manda. Si otra combinación encaja mejor, úsala.

1. Busca la fila que más se parece a la tarea.
2. Invoca la skill principal. Añade una de apoyo solo cuando llegues al paso que la necesita, no por adelantado.
3. Procura no pasar de 3 skills por tarea. Un cambio de pocas líneas o una pregunta no necesita ninguna.
4. Si una skill no existe en este equipo, sigue sin ella y dilo. No la instales sin permiso.
5. Si dos skills se contradicen, manda en este orden: usuario, CLAUDE.md/AGENTS.md, `DESIGN.md` del proyecto, skill principal, skill de apoyo.

## Tabla

| Tarea | Principal | Apoyo, según el paso |
|---|---|---|
| Idea o función sin definir | `brainstorming` | `writing-plans` |
| Proyecto nuevo, elegir tecnología, "¿es posible?" | `viabilidad-proyectos` | `brainstorming`, `writing-plans` |
| Firmware, placas, sensores | `firmware-embebido` | `systematic-debugging` |
| Error, test roto, comportamiento raro | `systematic-debugging` | `windows-app-debugging` si es de Windows |
| Función nueva con lógica | `test-driven-development` | `verification-before-completion` |
| Web o pantalla nueva | `impeccable` | `shadcn`, `tailwind-design-system` |
| Web completa con 3D o video | `pro-design-suite` | las que indique cada fase |
| UI que parece hecha por IA | `unslop-anything` | `web-design-guidelines` |
| Revisión de accesibilidad o UX | `web-design-guidelines` | `impeccable` (audit) |
| Estilo visual concreto | una de: `minimalist-ui`, `high-end-visual-design`, `design-taste-frontend`, `frontend-design`, `ui-design-aesthetics` | `css-expert` |
| Diseño que parte de Figma | `figma` | `shadcn` |
| Animación de interfaz | `animate` | `animate-ui` si usa shadcn o Radix; `review-animations` al terminar |
| Escena 3D en web | `threejs-fundamentals` o `threejs-react-three-fiber` | una sola `threejs-*` del tema; `3dviz-pro-max` para datos en 3D |
| Modelo o render 3D | `blender-core` | una sola `blender-*` del tema |
| API, auth, base de datos | `backend-api-security` | `test-driven-development` |
| App de escritorio Tauri | `tauri-secure-bridge` | `security-review-frontend` |
| Clonar o replicar una app | `replica-recon` | la siguiente `replica-*` del flujo |
| Video | `hyperframes` | `media-use`, `hyperframes-registry`; `slideshow`, `reverse-any-video`, `style-sampling` o `remotion-to-hyperframes` si es justo eso |
| Revisar cambios antes de unir | `ponytail-review` | `security-review` si toca auth, datos o pagos |
| Plan escrito, listo para ejecutar | `executing-plans` | `subagent-driven-development` si las tareas son independientes |
| Terminar una rama | `finishing-a-development-branch` | `requesting-code-review` |
| Responder a una revisión | `receiving-code-review` | |
| Código de más o dependencias innecesarias | `ponytail` | `ponytail-audit` para todo el repositorio |
| Tareas paralelas independientes | `dispatching-parallel-agents` | `using-git-worktrees` |
| Trabajo dentro de Orca | `orca-cli` | `orchestration` |
| Texto para personas | `humanizer` | |
| Qué se dice de un tema últimamente | `last30days` | |
| Física IB: aprender / investigación interna | `ib-fisica-nm-aprender` / `ib-fisica-nm-investigacion` | |
| Crear o corregir una skill | `writing-skills` | `find-skills` antes, por si ya existe |
| Mejorar algo por ciclos, o fallo repetido | `mejora-recursiva` | `skill-creator` si es una skill |

## Delegar para ahorrar

Un subagente empieza sin contexto y relee lo que necesita. Delega solo si el trabajo generaría mucha lectura o salida que la conversación principal no necesita, y si el usuario o las reglas del proyecto lo permiten.

| Trabajo | Dónde |
|---|---|
| Una pregunta, un archivo, menos de unas 5 lecturas | Aquí, sin delegar |
| Localizar código en muchos archivos | `Explore` (Haiku) |
| Arreglo pequeño ya diagnosticado | Aquí; `quick-fix` solo si hay varios independientes |
| Ejecutar pruebas o builds con salida larga | `qa-tester` o `devops-build` (Haiku) |
| Implementar una parte completa y separada | `web-builder` o `backend-api` (Sonnet) |
| Revisar arquitectura, seguridad o un cambio grande | `architect-reviewer` (Sonnet) |

- Máximo 3 a la vez y nunca dos sobre los mismos archivos.
- El encargo lleva objetivo, rutas exactas, límites, qué comprobar y un informe de 15 líneas como máximo.
- No repitas su búsqueda; comprueba el resultado final. Si falta algo, continúa el mismo subagente en vez de abrir otro.

## Cierre

Antes de decir "listo", ejecuta la comprobación real (test, build, captura) con `verification-before-completion`. Di qué no se comprobó.
