# AGENTS.md — `jimcostdev-astro`

Guía operativa y mapa de contexto real para agentes de IA que trabajen en `jimcostdev-astro`.

---

## 1. Contexto real del proyecto

- **Ecosistema:** este repositorio es el portafolio principal dentro de un ecosistema de 3 aplicaciones:
  1. `jimcostdev_api` (API REST en FastAPI + MongoDB, producción en `https://jimcostdev-api.fastapicloud.dev`)
  2. `jimcostdev-astro` (este repositorio: Astro + Tailwind CSS v4 + TypeScript estricto)
  3. `jimcostdev_cv` (CV descargable)
- **Ubicación en workspace:** `<RAIZ_JIMCOSTDEV>/jimcostdev-astro`. La documentación transversal de investigaciones, planes y auditorías se guarda en `<RAIZ_JIMCOSTDEV>/docs/`.
- **Stack verificado (`package.json` / `astro.config.mjs`):**
  - `astro` `^7.4.12` con `output: 'server'` y adaptador `@astrojs/vercel` `^11.0.3`
  - `tailwindcss` `^4.3.2` vía `@tailwindcss/vite` `^4.3.2` (sin `tailwind.config.*`; entrada en `src/styles/global.css`)
  - `typescript` `^7.0.2` (`extends: "astro/tsconfigs/strict"`)
  - `@fontsource-variable/onest` `^5.0.4` (fuente variable autohospedada)
  - Node `>=22.12.0` (`engines.node`)
  - **Sin frameworks UI externos:** `integrations: []` (sin React, Vue, Svelte ni Solid). Toda la UI usa componentes `.astro`, Server Islands (`server:defer`), `ClientRouter` (`astro:transitions`) y scripts mínimos del navegador.
- **Calidad y herramientas actualmente ausentes:** no hay ESLint, Prettier, Biome, `@astrojs/check` ni suite de tests configurada en `package.json`.

---

## 2. Arquitectura y estructura clave

```text
src/
├── api/loadData.ts          # Cliente HTTP único: cargarDatos<T>(endpoint, suffix?)
├── components/
│   ├── Header.astro, Footer.astro, ButtonNav.astro, LinkButton.astro,
│   │   SectionContainer.astro, SocialButton.astro, SocialNetworks.astro, TitleSection.astro
│   ├── about/               # Main.astro, AboutData.astro, CardAbout.astro, SkillsPills.astro, ProfessionalGuidance.astro
│   ├── experience/          # Experience.astro, ExperienceItem.astro
│   ├── education/           # Education.astro, EducationItem.astro
│   ├── projects/            # Projects.astro
│   ├── skills/              # Skills.astro, PillSkill.astro (actualmente comentados en index.astro)
│   └── icons/               # 25 componentes SVG .astro (FastAPI.astro sin uso; 9 solo en Skills.astro)
├── layouts/Layout.astro     # Shell HTML, SEO, OG, Twitter, JSON-LD, ClientRouter, Header y Footer (server:defer)
├── pages/
│   ├── index.astro          # Portada única (/) con 5 Server Islands + bloque estático ProfessionalGuidance
│   └── 404.astro            # Página de error (/404) usando Layout.astro
├── styles/global.css        # @import "tailwindcss"; y animación .animate-fade-in-up
├── types/                   # About.ts, Education.ts, Experience.ts, Project.ts, SocialNetwork.ts, User.ts
├── utils/dateUtils.ts       # Formateo de fechas y cálculo de duración para experiencia
└── env.d.ts
public/                      # 404.svg, dev.webp, logo.svg, logo.webp, me.webp (sin uso activo)
```

### Rutas y flujo de datos
- **`/` (`src/pages/index.astro`):** compone las secciones `#principal` (`MainAbout`), `#sobre-mi` (`About`), `#experiencia` (`Experience`), `#estudios` (`Education`), `#proyectos` (`Projects`) y `#professional` (`ProfessionalGuidance`). Las 5 primeras secciones y el `Footer` (en `Layout.astro`) se renderizan con `server:defer`.
- **`/404` (`src/pages/404.astro`):** envuelta en `Layout.astro` (por lo que también dispara `Footer server:defer`).
- **Consumo de API (`src/api/loadData.ts`):** todas las llamadas ocurren en servidor mediante `cargarDatos<T>(endpoint, suffix?)`, que consulta `${BASE}/${endpoint}/p/jimcostdev[/${suffix}]` y devuelve `null` en caso de error.
- **Alias de rutas (`tsconfig.json`):** `@components/*`, `@layouts/*`, `@api/*`, `@utils/*` están activos. `@types/*` está declarado hacia `./src/types/*` pero **no se utiliza** en `src/` (todas las importaciones de tipos son relativas) y comparte prefijo con DefinitelyTyped `@types/*`; no introduzcas usos nuevos de `@types/*` sin renombrarlo primero en una tarea dedicada.

---

## 3. Convenciones del repositorio

- **Idioma:** todos los textos visibles al usuario, metadatos SEO, atributos `alt`/`aria-label` y comentarios técnicos van en **español**.
- **Nombres:** archivos, componentes `.astro` e interfaces en inglés (`Header.astro`, `ExperienceItem.astro`, `Project.ts`), respetando los identificadores ya existentes en español del contrato o dominio (`cargarDatos`, `rol`, `'grado' | 'certificación'`, IDs `#principal`, `#sobre-mi`, `#experiencia`, `#estudios`, `#proyectos`).
- **Sistema visual:** tema claro basado en paleta `sky` (`sky-50` a `sky-950`), fondo con trama radial de puntos y tarjetas translúcidas (`bg-white/50 backdrop-blur-sm border border-sky-100 rounded-xl`).
- **Windows / PowerShell:** si la política de ejecución bloquea `npm.ps1` o `npx.ps1`, utiliza `npm.cmd` y `npx.cmd`.

---

## 4. Reglas operativas para agentes de IA

1. **Investigación vs. implementación:**
   - En tareas de análisis, auditoría o diagnóstico, **no modifiques código ni configuración**.
   - En tareas de implementación, aplica el **cambio mínimo necesario** para resolver el objetivo sin mezclar refactorizaciones no solicitadas.
2. **Respeto al alcance y al árbol de trabajo:**
   - No modifiques `astro.config.mjs`, `package.json`, `tsconfig.json` ni contratos de `src/types/` salvo que la tarea lo requiera explícitamente y quede justificado.
   - Respeta siempre cambios locales ajenos y nunca ejecutes `git commit`, `git push` ni comandos destructivos de Git salvo instrucción explícita del usuario.
3. **Prohibido inventar evidencias:**
   - No inventes rutas, números de línea, versiones de paquetes, respuestas de la API ni resultados de compilación o pruebas.
   - Distingue explícitamente **hechos verificados en archivos** de **supuestos pendientes de verificación en ejecución**.
   - Si no se ejecutó `astro build`, `astro check` o una prueba en navegador (por ejemplo, si `node_modules/` no está instalado), decláralo de forma explícita.
4. **Guardrails técnicos específicos de `jimcostdev-astro`:**
   - **Astro + TS estricto:** define `interface Props` en todo componente nuevo o editado; nunca pases `key` estilo React a componentes `.astro`; fusiona `class: className` en componentes wrapper (`LinkButton`, `SectionContainer`, etc.) evitando concatenar `"undefined"`.
   - **Tailwind CSS v4:** usa solo utilidades válidas (no `text-md`, `wf-ull`, `bg-white-50/50`) y no añadas clases `prose*` mientras `@tailwindcss/typography` no esté instalado y registrado en `src/styles/global.css`.
   - **API y seguridad:** evita multiplicar llamadas redundantes a `cargarDatos` (usa paralelismo con `Promise.all` o paso de props cuando proceda), protege accesos a arrays/propiedades opcionales y no introduzcas nuevos usos de `set:html` con contenido remoto sin sanitización.
   - **SSR, Server Islands y `ClientRouter`:** evalúa siempre el impacto en HTML inicial/SEO y CLS al usar `server:defer` (añade `slot="fallback"` cuando corresponda) y vincula cualquier `<script>` de cliente al ciclo `astro:page-load` si debe sobrevivir a transiciones de `ClientRouter`.

---

## 5. Integración de `modern-web-guidance` y `skills/`

Este repositorio combina dos capas complementarias de conocimiento (descubiertas automáticamente por Antigravity mediante `.agents/skills/` y `.agents/skills.json`):

| Capa | Ubicación | Cuándo usarla |
|---|---|---|
| **Modern Web Guidance** (externa, gestionada con `skills-lock.json`) | `.agents/skills/modern-web-guidance/` | **Primero** ante cualquier tarea de plataforma web genérica: HTML semántico, CSS moderno, animaciones, accesibilidad, Core Web Vitals (LCP/CLS/INP), optimización de imágenes, fechas/zonas horarias, sanitización HTML, View Transitions y compatibilidad de navegadores. En Windows ejecutar vía `npx.cmd -y modern-web-guidance@latest ...`. |
| **Skills propias del proyecto** (registradas vía `.agents/skills.json`) | `skills/` | Para procedimientos, convenciones y auditorías específicas de `jimcostdev-astro`:<br>- `skills/astro-tailwind-ts-quality/SKILL.md`: calidad Astro 7, TS estricto y Tailwind v4.<br>- `skills/api-data-typing/SKILL.md`: capa `src/api/loadData.ts`, `src/types/` y manejo de datos/fechas.<br>- `skills/ssr-islands-seo-review/SKILL.md`: revisión de SSR, `server:defer`, `ClientRouter`, SEO y rendimiento. |

### Política de soporte de navegadores (para `modern-web-guidance`)
- **Browser Support:** adopta sin fallback las características **Baseline Widely available**. Se permiten características **Newly available** únicamente si incluyen detección de capacidades o degradación elegante ligera (sin añadir polyfills pesados ni dependencias externas).
