# Skills del proyecto `jimcostdev-astro`

Esta carpeta agrupa las skills específicas de `jimcostdev-astro`. Están registradas automáticamente para Antigravity mediante `.agents/skills.json` y complementan —sin duplicar— la skill externa `modern-web-guidance` instalada en `.agents/skills/modern-web-guidance/`.

## Catálogo

| Skill | Archivo | Propósito |
|---|---|---|
| `astro-tailwind-ts-quality` | [`astro-tailwind-ts-quality/SKILL.md`](./astro-tailwind-ts-quality/SKILL.md) | Creación, edición y auditoría de componentes `.astro`, contratos `interface Props`, TypeScript estricto y utilidades Tailwind CSS v4 en `jimcostdev-astro`. |
| `api-data-typing` | [`api-data-typing/SKILL.md`](./api-data-typing/SKILL.md) | Consumo de `jimcostdev_api` vía `src/api/loadData.ts`, mantenimiento de `src/types/`, deduplicación de peticiones, formateo en `src/utils/dateUtils.ts` y seguridad de `set:html`. |
| `ssr-islands-seo-review` | [`ssr-islands-seo-review/SKILL.md`](./ssr-islands-seo-review/SKILL.md) | Revisión de cambios y auditoría de SSR (`output: 'server'`), Server Islands (`server:defer`), `ClientRouter`, SEO (`Layout.astro`, `/404`), accesibilidad y rendimiento (LCP/CLS). |

## Frontera con `modern-web-guidance`
- **Patrones genéricos de plataforma web** (HTML semántico, CSS moderno, animaciones, Core Web Vitals, imágenes, sanitización, zonas horarias, accesibilidad, Baseline): consultar primero `modern-web-guidance` (`npx.cmd -y modern-web-guidance@latest search/retrieve`).
- **Reglas, rutas, contratos y deuda conocida de `jimcostdev-astro`**: consultar las skills de esta carpeta y `AGENTS.md`.

## Cómo añadir una nueva skill
1. Crea `skills/<nombre-en-kebab-case>/SKILL.md` con frontmatter YAML (`name` y `description` en tercera persona indicando qué hace y cuándo activarla).
2. Mantén `SKILL.md` conciso; coloca checklists extensos o material de apoyo en `references/` dentro de la misma skill.
3. No dupliques guías genéricas que ya entregue `modern-web-guidance`.
