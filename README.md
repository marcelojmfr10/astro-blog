# AstroBlog

Blog estático con Astro, Content Collections y MDX.

## Stack

- Bun
- TypeScript
- Astro 7.1.1
- Tailwind CSS 4.3.3

## Arquitectura

- Ruteo por archivos; `posts/[slug]` genera páginas estáticas desde la colección.
- `pages/posts-old` muestra el enfoque antiguo basado en filesystem.

### Estructura

| Ruta | Contenido |
|---|---|
| `src/pages/` | index, posts/[slug], images, blog-file-system |
| `src/data/blog/` | Posts MDX de la colección |
| `src/content.config.ts` | Esquema de la colección |
| `src/layouts/` | MainLayout, BlogLayout |
| `src/components/` | BlogPost, TypedBlog |
| `src/config/ · src/utils/` | Datos del sitio y formateadores |

## Puesta en marcha

```bash
bun install
bun run dev
```

## Scripts

| Comando | Ejecuta |
|---|---|
| `bun run dev` | `astro dev` |
| `bun run build` | `astro build` |
| `bun run preview` | `astro preview` |
| `bun run astro` | `astro` |
