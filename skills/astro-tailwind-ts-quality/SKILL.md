---
name: astro-tailwind-ts-quality
description: >-
  Project-specific authoring and quality checklist for Astro 7 components, strict TypeScript
  props/imports, and Tailwind CSS v4 utilities in jimcostdev-astro. Use when creating, editing,
  or auditing .astro components, src/styles/global.css, or component prop contracts in this repo.
---

# Calidad Astro 7, TypeScript estricto y Tailwind CSS v4 (`jimcostdev-astro`)

Usa esta skill al crear, modificar o auditar componentes `.astro`, estilos Tailwind CSS v4 o contratos de props dentro de `jimcostdev-astro`. Para primitivas HTML/CSS genéricas y soporte Baseline, consulta primero `modern-web-guidance`.

## 1. Contratos de componentes `.astro` y TypeScript estricto

1. **Declara siempre `interface Props`:**
   - Evita leer `Astro.props` sin tipado o con aserciones manuales `Astro.props as { ... }` en componentes nuevos o modificados.
   - Si el componente envuelve una etiqueta HTML (`<a>`, `<svg>`, `<section>`), extiende `HTMLAttributes<'a'>` / `HTMLAttributes<'svg'>` desde `astro/types` cuando corresponda.
2. **Elimina patrones de React inexistentes en Astro:**
   - Nunca pases `key={...}` a componentes `.astro` (por ejemplo `<SocialButton>`, `<CardAbout>`, `<Skill>`). Si un componente usa `...rest`, `key` se serializa como atributo HTML inválido.
3. **Evita props fantasma y spreads descontrolados:**
   - No pases props ignoradas (como `cvUrl` en `<SocialNetworks />`) ni hagas `{...obj}` pasando campos internos no declarados en `Props` (como `_original` en `Experience.astro`).
4. **Alias de `tsconfig.json`:**
   - Usa `@components/*`, `@layouts/*`, `@api/*`, `@utils/*` de forma coherente.
   - No introduzcas usos nuevos de `@types/*` mientras siga apuntando a `./src/types/*` (colisiona con el prefijo `@types/*` de DefinitelyTyped y actualmente tiene 0 usos en `src/`).

## 2. Tailwind CSS v4 y fusión segura de clases

1. **Entrada única:** Tailwind CSS v4 se carga vía `@tailwindcss/vite` y `@import "tailwindcss";` en `src/styles/global.css` (sin `tailwind.config.*`).
2. **Solo utilidades reales y plugins instalados:**
   - No uses clases inexistentes detectadas previamente (`text-md`, `bg-white-50/50`, `wf-ull`).
   - No añadas clases `prose*` salvo que `@tailwindcss/typography` se instale y registre explícitamente con `@plugin` en `src/styles/global.css`.
   - Evita utilidades conflictivas en el mismo elemento (por ejemplo `hover:scale-[1.02]` y `hover:scale-105` simultáneamente).
3. **Fusión de `class` en wrappers:**
   - Extrae `const { class: className = '', ...rest } = Astro.props;` y usa `class:list={[baseClasses, className]}` para evitar tanto `"undefined"` en el HTML (como ocurre en `SectionContainer.astro`) como sobrescrituras por spread previo (como en `LinkButton.astro`).
4. **Reglas CSS en `<style>`:**
   - Recuerda que `<style>` sin `is:global` se aplica solo al componente actual (con scoping de Astro). No escribas selectores dinámicos que oculten accidentalmente enlaces propios del componente (caso `Main.astro:124-131`).
   - No coloques `font-display: swap` fuera de `@font-face`.

## 3. Verificación antes de cerrar cambios

1. Confirma con lectura de archivos que no quedaron imports ni variables sin uso (caso `Skills` en `index.astro` o `urlAPIDev` en `loadData.ts`).
2. Si `node_modules/` está instalado, ejecuta la compilación para validar sintaxis y resolución de clases/tipos:
   - En Windows PowerShell: `npm.cmd run build` (y `npx.cmd astro check` solo si `@astrojs/check` está instalado).
3. Si `node_modules/` no existe o no se ejecutó el build, indícalo explícitamente en el informe sin asumir que compila.
