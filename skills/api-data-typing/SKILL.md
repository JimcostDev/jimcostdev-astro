---
name: api-data-typing
description: >-
  Procedures and guardrails for consuming jimcostdev_api through src/api/loadData.ts, maintaining
  src/types/*.ts interfaces, handling src/utils/dateUtils.ts, and sanitizing remote HTML in
  jimcostdev-astro. Use when adding or modifying API calls, TypeScript domain types, or data
  transformations.
---

# Consumo de API, tipado y datos (`jimcostdev-astro`)

Usa esta skill al tocar `src/api/loadData.ts`, `src/types/*.ts`, `src/utils/dateUtils.ts` o cualquier componente `.astro` que consuma endpoints de `jimcostdev_api`. Para buenas prácticas genéricas de sanitización HTML o manejo de fechas/zonas horarias en JavaScript, consulta primero `modern-web-guidance`.

## 1. Contrato actual de `src/api/loadData.ts`

- Función única: `cargarDatos<T>(endpoint: string, suffix?: string): Promise<T | null>`.
- Patrón de URL actual: `https://jimcostdev-api.fastapicloud.dev/${endpoint}/p/jimcostdev[/${suffix}]`.
- Todos los consumos se ejecutan en servidor (frontmatter de componentes `.astro`).
- Endpoints actualmente consumidos: `users`, `profile`, `social_networks`, `contact`, `work_experience`, `work_experience` (suffix `total_years`), `education`, `certifications`, `projects`.

## 2. Reglas para evitar regresiones y cuellos de botella

1. **No multipliques llamadas redundantes ni secuenciales:**
   - Estado conocido: `/` realiza actualmente 14 llamadas HTTP secuenciales (`social_networks` ×3, `contact` ×3, `profile` ×2).
   - Al editar o crear componentes que requieran múltiples endpoints independientes, paralelizalos con `Promise.all` y evalúa pasar datos ya cargados por props en lugar de volver a llamar a `cargarDatos` en subcomponentes.
2. **Tipado defensivo y validación de payloads:**
   - `cargarDatos<T>` hace cast implícito de `await response.json()` a `T` y devuelve `null` ante errores.
   - Protege siempre propiedades y colecciones antes de iterar o transformar (`Array.isArray(...)`, `project.stack ?? []`, `year != null ? String(year) : ''`) para evitar excepciones 500 en SSR.
   - Mantén coherencia en `src/types/*.ts`: usa `id: number | string` de forma consistente (revisa `SocialNetwork.ts`, actualmente solo `string`) y alinea comentarios con los nombres reales de endpoints (`profile`, no `/perfil`).
3. **Configuración por entorno y resiliencia:**
   - Si modificas `loadData.ts` en una tarea dedicada, parametriza la URL base y el usuario con variables de entorno (`import.meta.env`) en lugar de mantener `urlAPIDev` muerto, y considera `AbortSignal.timeout(...)` para evitar bloqueos SSR si la API tarda en responder.
4. **Fechas (`src/utils/dateUtils.ts`):**
   - Ten presente que `new Date('YYYY-MM-DD')` parsea en UTC y `getMonth()`/`getFullYear()` leen en zona local, pudiendo desplazar un mes atrás en zonas UTC negativas.
   - Valida siempre `Number.isNaN(date.getTime())` antes de indexar `MONTHS_FULL`/`MONTHS_SHORT`.
5. **Seguridad de contenido remoto (`set:html`):**
   - `ExperienceItem.astro` usa `set:html={activities}` con datos externos. No introduzcas nuevos usos de `set:html` con datos de API sin sanitización explícita previa.

## 3. Verificación

1. Cuenta cuántas llamadas a `cargarDatos` se ejecutan en la ruta afectada (`/` o `/404`) antes y después del cambio.
2. Verifica todos los fallbacks cuando `cargarDatos` retorna `null` o arrays vacíos `[]`.
3. Comprueba que todos los campos consumidos en plantillas existen en `src/types/*.ts` y no se inventan propiedades no confirmadas en la API.
