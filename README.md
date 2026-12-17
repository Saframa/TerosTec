# TerosTec Web

[![CI](https://github.com/Saframa/TerosTec/actions/workflows/ci.yml/badge.svg)](https://github.com/Saframa/TerosTec/actions/workflows/ci.yml)

Sitio web institucional bilingüe (`es` / `en`) de **TerosTec**, construido con **Astro**, **React**, **TypeScript** y **Tailwind CSS**, y publicado en **[terostec.netlify.app](https://terostec.netlify.app)**.

## Mi parte en el proyecto

El sitio nació como una web de presentación en equipo entre los cofundadores. Dentro del repositorio estuve a cargo de casi toda la arquitectura e implementación técnica (27 de 29 commits), incluyendo:

- **Migración a Astro con HTML prerenderizado (`/` y `/en/`):** generación estática por idioma y páginas dinámicas de servicios (`/servicios/[slug]`) optimizadas para búsquedas en Montevideo y Uruguay.
- **Componentes e interfaces interactivas (`src/components/`):** secciones principales y widgets en React + TypeScript + Framer Motion (pipeline de flujos, sincronización omnicanal, estimador y panel BI).
- **Seguridad, performance y SEO (`netlify.toml`, `SeoHead.astro`):** tipografía `Inter` autoalojada, política **CSP estricta** sin `unsafe-inline` en scripts, headers de seguridad y caché, `sitemap.xml`, `robots.txt`, página `404` real y correcciones de accesibilidad/contraste.

## Desarrollo local

Requiere **Node.js 22.22+** (configurado en `.node-version` / `netlify.toml` con Node 24).

```bash
npm install
npm run dev
```

Para validar tipos (`tsc -b`) y generar el build estático en `dist/`:

```bash
npm run build
npm run preview
```

## Despliegue

El sitio se construye y publica automáticamente en **Netlify** con la configuración de `netlify.toml` (`npm run build` -> `dist/`).
