# Retro portfolio

My personal website, styled as a Windows desktop.

**[Visit hamzamahjoubi.com](https://hamzamahjoubi.com)**

## Features

- Classic and Windows XP themes, switchable from Settings.
- Desktop apps with draggable windows, a Start menu, and a taskbar.
- Résumé, projects, contact details, and links.
- A travel map with visited countries, city markers, and optional photos.
- A GitHub-powered guest book and Snake.

Built with Vue 3, Vite, Pinia, and [wxp](https://www.npmjs.com/package/@hamza221/wxp).

## Run locally

```sh
npm ci
npm run dev
```

## Commands

```sh
npm run lint     # Check code style
npm run build    # Build the site into docs/
npm run preview  # Preview the production build
```

## Travel map

Travel entries live in `src/data/travels.json`. Set `wentTo` to `true` to highlight
a country. Cities need a name, coordinates, their own `wentTo` flag, and an optional
`image` URL. Existing entries show the format.

## Credits

- Windows icons: [trapd00r/win95-winxp_icons](https://github.com/trapd00r/win95-winxp_icons).
  The map uses the original Windows 98 globe and Windows XP globe icons.
- Windows XP components: [wxp](https://www.npmjs.com/package/@hamza221/wxp)
  (GPL-3.0-or-later).
- Map geography: [Natural Earth via geo-countries](https://github.com/datasets/geo-countries),
  under the [Public Domain Dedication and License](https://opendatacommons.org/licenses/pddl/1.0/).
- City coordinates: [Open-Meteo / GeoNames](https://open-meteo.com/en/docs/geocoding-api).
- Brand assets: [GitHub](https://brand.github.com/foundations/logo),
  [LinkedIn](https://brand.linkedin.com/in-logo), and [Fennec](https://getfennec.app).
