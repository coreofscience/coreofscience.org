# Core of Science website

![Build and Deploy Dev Site](https://github.com/coreofscience/coreofscience.org/workflows/Build%20and%20Deploy%20Dev%20Site/badge.svg)
![Build and Deploy Prod Site](https://github.com/coreofscience/coreofscience.org/workflows/Build%20and%20Deploy%20Prod%20Site/badge.svg)

Dev preview site: [coreofscience-dev.web.app](https://coreofscience-dev.web.app).

## Development

This project uses [Vite+] (`vp`) to manage Node.js, `pnpm`, formatting, linting,
and scripts. Install `vp`, then install dependencies and start the development
server:

```console
vp install
vp run dev
```

Common commands:

- `vp run dev` — start the Astro development server
- `vp run build` — build the production site to `dist/`
- `vp run preview` — preview the production build locally
- `vp check` — run formatting, linting, and type checks (`vp check --fix` to autofix)

[Vite+]: https://viteplus.dev/
