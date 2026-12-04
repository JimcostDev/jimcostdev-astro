---
name: ssr-islands-seo-review
description: >-
  Review and audit runbook for SSR (output: 'server' + @astrojs/vercel), Server Islands
  (server:defer), ClientRouter (astro:transitions), SEO metadata, accessibility, and Core Web
  Vitals in jimcostdev-astro. Use before finishing UI/layout/routing changes or when auditing
  performance, SEO, or regressions.
---

# Revisión de SSR, Server Islands, SEO y rendimiento (`jimcostdev-astro`)

Usa esta skill al modificar `src/layouts/Layout.astro`, `src/pages/*.astro`, `Header.astro`, `Footer.astro`, cualquier componente con `server:defer`, o al revisar cambios antes de darlos por listos. Para guías actualizadas de LCP/CLS, View Transitions, accesibilidad e imágenes, consulta primero `modern-web-guidance`.

## 1. Checklist de SSR y Server Islands (`server:defer`)

1. **¿Debe ser `server:defer`?**
   - En `index.astro`, el contenido crítico above-the-fold (`MainAbout` con `<h1>` y avatar LCP) y las secciones principales usan `server:defer` sin `slot="fallback"`.
   - Evalúa siempre si el contenido es crítico para SEO/LCP antes de diferirlo con `server:defer`; si se mantiene `server:defer`, añade un `slot="fallback"` con altura/estructura equivalente para evitar CLS.
2. **Impacto en `/404`:**
   - `Layout.astro` incluye `<Footer server:defer />`, lo que dispara llamadas API incluso en `/404`. Comprueba si cambios en `Layout.astro` o `Footer.astro` añaden peticiones innecesarias en páginas de error.
3. **Interacción con `ClientRouter` (`astro:transitions`):**
   - Todo `<script>` de cliente (como la actualización de `#currentYear` en `Footer.astro`) debe manejar navegaciones SPA suscribiéndose a `astro:page-load` o reemplazarse por renderizado en servidor cuando no dependa del navegador.

## 2. Checklist de SEO y accesibilidad (`Layout.astro` y páginas)

1. **Metadatos por ruta:**
   - Evita emitir `robots: index, follow` y `canonical` fijo a `https://www.jimcostdev.com` en `/404`.
   - Comprueba coherencia de MIME/extensión en el favicon (`Layout.astro:37` declara `type="image/svg+xml"` con `href="/logo.webp"`).
   - Evita etiquetas obsoletas (`revisit-after`) y preconexiones sin uso (`fonts.googleapis.com`/`fonts.gstatic.com` mientras la fuente venga de `@fontsource-variable/onest`).
2. **Jerarquía de encabezados y enlaces accesibles:**
   - Mantén orden secuencial `h1 -> h2 -> h3 -> h4` sin saltos (revisar `#principal` y `#sobre-mi`).
   - Todo botón o enlace basado solo en icono SVG (`SocialNetworks.astro`, navegación móvil de `Header.astro`) debe incluir `aria-label` descriptivo en español o texto `sr-only`.

## 3. Checklist de rendimiento e imágenes

1. **Imagen LCP (`Main.astro`):** nunca usar `loading="lazy"` en la imagen principal visible sin scroll; priorizar `loading="eager"` / `fetchpriority="high"` con `width` y `height`.
2. **Imágenes en tarjetas (`Projects.astro`):** especificar dimensiones o `aspect-*` para evitar CLS y mantener `loading="lazy"` fuera del primer pantallazo.
3. **Activos en `public/`:** evitar introducir activos huérfanos (como `public/me.webp`) y preferir formatos ligeros cuando ya exista alternativa (ej. `logo.webp` frente a `logo.svg` de 73 KB).

## 4. Criterio de reporte de verificación

- Ejecuta `git status --short` y `git diff --stat` para confirmar que el alcance modificado coincide estrictamente con la tarea.
- Si el entorno dispone de `node_modules/`, verifica con `npm.cmd run build` (en Windows PowerShell).
- Separa siempre **hechos verificados** de **supuestos no probados en runtime** y declara explícitamente cualquier verificación omitida.
