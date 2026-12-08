## Development

When starting the dev server, use background mode:

```
astro dev --background
```

Manage the background server with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Documentation

Full documentation: https://docs.astro.build

Consult these guides before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)

<!-- docs:arquitectura -->

# AGENTS.md — AstroBlog

Blog estático con Astro, Content Collections y MDX.

## Stack

- Bun
- TypeScript
- Astro 7.1.1
- Tailwind CSS 4.3.3

## Comandos

Gestor de paquetes: `bun`.

| Comando | Ejecuta |
|---|---|
| `bun run dev` | `astro dev` |
| `bun run build` | `astro build` |
| `bun run preview` | `astro preview` |
| `bun run astro` | `astro` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/pages/` | index, posts/[slug], images, blog-file-system |
| `src/data/blog/` | Posts MDX de la colección |
| `src/content.config.ts` | Esquema de la colección |
| `src/layouts/` | MainLayout, BlogLayout |
| `src/components/` | BlogPost, TypedBlog |
| `src/config/ · src/utils/` | Datos del sitio y formateadores |

## Arquitectura

- Ruteo por archivos; `posts/[slug]` genera páginas estáticas desde la colección.
- `pages/posts-old` muestra el enfoque antiguo basado en filesystem.

## Convenciones

- Post nuevo → `src/data/blog/*.mdx` respetando el esquema.
- Tailwind 4 vía plugin Vite.

Más detalle en [README.md](./README.md).
