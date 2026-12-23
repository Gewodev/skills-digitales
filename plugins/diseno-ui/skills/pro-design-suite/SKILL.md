---
name: pro-design-suite
description: Paquete completo obligatorio de diseño web profesional, 3D híbrido (Blender 5.3 + Three.js r186), UI interactivo multi-registro, anti-slop determinista, micro-interacciones a 60fps y video 4K local con HyperFrames. Activar SIEMPRE que el usuario pida diseñar, rediseñar, animar, renderizar 3D o construir cualquier página web, landing, dashboard o app visual.
compatibility: Requiere Node.js; Blender, HyperFrames y los MCP de shadcn y Blender solo en las fases que los usan
---

> **Requisitos:** Node.js; Blender, HyperFrames y los MCP de shadcn y Blender solo en las fases que los usan. Si falta algo en este entorno, dilo, haz la parte que no lo necesita y explica cómo completarla. No simules resultados.

# Pro Design Suite — Paquete Completo Integrado (Uso Obligatorio)

**REGLA FUNDAMENTAL:** Nunca ejecutes una skill de diseño de forma aislada ni improvises una interfaz genérica de IA. Todo trabajo visual, web, 3D o de movimiento debe seguir este **paquete completo integrado** en el orden exacto de sus 6 fases, combinando las skills globales y los servidores MCP configurados.

## Stack y Reglas Globales del Entorno

* **Gestor de paquetes:** Usa SIEMPRE `pnpm` (`pnpm add`, `pnpm dlx`, `pnpm exec`). Nunca uses `npm install` salvo donde el lanzador interno de HyperFrames lo invoque por sí mismo.
* **Fuente única de verdad visual:** Mantén un único `DESIGN.md` en la raíz del proyecto (junto con `PRODUCT.md`). No mezcles `design-system/MASTER.md` ni `.interface-design/system.md` en paralelo.
* **Costo cero ($0):** Usa exclusivamente las herramientas, registros y activos gratuitos configurados (sin APIs de pago salvo autorización explícita del usuario).

## Flujo Obligatorio en 6 Fases

### Fase 1 — Identidad y Dirección de Arte (Cero Estética Genérica)

1. Ejecuta la lógica de **`impeccable` (`init` / `document`)** para leer el proyecto y crear o actualizar `PRODUCT.md` y `DESIGN.md` (o adopta una semilla de `awesome-design-md` / `TweakCN` y adáptala a la marca).
2. Aplica **`design-taste-frontend` (`Leonxlnx/taste-skill`)** para definir dirección editorial, tipografía con carácter, jerarquía, encuadre fotográfico seguro y prohibición estricta de clichés de IA (nada de gradientes morado/neón por defecto, trios de tarjetas genéricas, etiquetas `01/02`, eyebrows en mayúsculas o glows decorativos).

### Fase 2 — Componentes Interactivos Reales (MCP `shadcn` Multi-Registro)

Antes de programar botones, fondos animados, shaders o bloques desde cero, consulta el servidor MCP **`shadcn`** conectado a `components.json` y toma solo piezas puntuales que luego debes **re-estilizar 100% con los tokens de `DESIGN.md`**:

* **Fondos WebGL/shaders, textos cinéticos y efectos de cursor:** `@react-bits` (solicita SIEMPRE la variante **`-TS-TW`** para TypeScript + Tailwind) o `@paper-design/shaders-react` (versión fija).
* **Botones interactivos, iconos animados y primitivos:** `@animate-ui` (apoyado en la skill `imskyleen/animate-ui`) y `motion-primitives`.
* **Bloques hero, bento grids y micro-efectos selectivos:** `@tailark-oss`, `@cult-ui`, `@magicui` (máximo 1–2 efectos llamativos por página) y `@aceternity` (respetando `prefers-reduced-motion`).
* **Componentes base conscientes del proyecto:** usa la skill oficial `shadcn` (`shadcn@latest info --json`) antes de añadir o modificar componentes.

### Fase 3 — Pipeline Híbrido 3D de Máxima Calidad (Blender 5.3 + Three.js r186)

Cuando el proyecto incluya escenas 3D, renders de producto o gráficos inmersivos, combina SIEMPRE ambos motores:

1. **Assets y HDRIs gratuitos:** consulta el MCP **`free-3d-assets`** (`https://assets.codepawl.com/mcp`) para obtener modelos/texturas/HDRIs CC0 (Poly Haven, ambientCG, NASA, SimReady). Descárgalos y alójalos localmente en `public/` para evitar errores CORS en producción.
2. **Producción y baking en Blender 5.3 local (MCP `blender` + `@el4cteo/blender-skills`):**
   * Aplica `blender-core`, `blender-lighting-lookdev`, `blender-pbr-materials`, `blender-rendering` y `blender-asset-qa`.
   * Usa **Cycles** con color management **AgX** (fotográfico) o **Khronos PBR Neutral** (producto), denoising y baking de luz/AO cuando el activo vaya a la web.
   * Para renders estáticos/video, usa preset `product` (fondo transparente alpha). Para 3D interactivo, exporta un único `.glb` limpio con `blender-export-pipelines`.
3. **Optimización e integración web (`CloudAI-X/threejs-skills` + `viettranx/3dviz-pro-max`):**
   * Comprime cada `.glb` con `gltf-transform` (**Draco o Meshopt** + texturas **KTX2** máx. 2048px en móvil).
   * Escribe código **Three.js r186 / R3F 9.8 / WebGPU + TSL** (`HDRLoader`, `Timer`, `InstancedMesh` para mantener <100 draw calls en móvil, `.dispose()` al desmontar).
   * Captura frames reales con **Playwright** (`3dviz-pro-max`) para inspeccionar encuadre, iluminación y consola antes de aprobar la escena.

### Fase 4 — Ingeniería de Movimiento y Rendimiento GPU (60fps)

1. Aplica **`emilkowalski/skills` (`animate` y `review-animations`)**: nunca `ease-in` al entrar, nunca `scale(0)` (usa `0.9–0.97`), cero animaciones en acciones frecuentes (>100/día) o atajos de teclado, y soporte obligatorio para `prefers-reduced-motion`.
2. **Rendimiento de movimiento**: audita que solo se animen propiedades de compositor (`transform`, `opacity`), blur ≤ 8px, cero layout thrashing e higiene de `will-change`.

### Fase 5 — Blindaje Técnico, Accesibilidad y Anti-Slop Determinista

Ejecuta SIEMPRE esta secuencia de cierre antes de declarar terminada cualquier pantalla:

1. **`erkamyaman/unslop-anything`**: corre `record` antes de refactorizar para garantizar que no se pierda ningún enlace, formulario o handler; luego ejecuta `review` / detector determinista (57 reglas; pasa `--platform web` en sitios HTML/CSS puros).
2. **`vercel-labs/agent-skills` (`web-design-guidelines`)**: valida accesibilidad (ARIA, teclado, `focus-visible`, contraste ≥ 4.5:1, áreas táctiles ≥ 44px, tipografía `tabular-nums`, dark mode `color-scheme`).
3. **`pbakaus/impeccable`**: ejecuta `critique` → `polish` (y ofrece `/impeccable live` en localhost para iteración visual directa).

### Fase 6 — Video de Lanzamiento y Motion Graphics (Opcional al Finalizar)

Cuando el usuario pida demo, teaser o video promocional de la web ya terminada, usa **`heygen-com/hyperframes`** (Core Skills: `/hyperframes`, `/hyperframes-cli`, `/hyperframes-registry`, `/media-use`):

* Captura el sitio real (`capture <url> --json`), reutiliza bloques del registro (~450 componentes), valida con `check --json` y renderiza localmente en **4K sin marca de agua** con FFmpeg.

## Criterio de Salida (Verificación Obligatoria)

Ninguna entrega visual se considera terminada hasta confirmar:

* Cero errores de consola, compilación o TypeScript.
* Sin avisos bloqueantes de `unslop-anything`, `impeccable audit` ni `web-design-guidelines`.
* Rendimiento fluido (60fps, `.glb` comprimido, `prefers-reduced-motion` respetado) y estética 100% alineada a `DESIGN.md`.
