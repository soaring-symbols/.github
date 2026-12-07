<p align="center">
  <a href="https://soaringsymbols.org">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/soaring-symbols/brand/main/marks/logo-dark.svg">
      <img src="https://raw.githubusercontent.com/soaring-symbols/brand/main/marks/logo.svg" alt="Soaring Symbols" height="64">
    </picture>
  </a>
</p>

<p align="center">
  Airline logos, icons and tail designs in SVG, drawn to one set of rules, with brand colors and airline data.<br>
  For travelers, aviation enthusiasts, designers and developers.
</p>

<p align="center">
  <a href="https://soaringsymbols.org">Website</a> ·
  <a href="https://soaringsymbols.org/ecosystem">Ecosystem</a> ·
  <a href="https://github.com/soaring-symbols/soaring-symbols/blob/main/API.md">API</a> ·
  <a href="https://github.com/soaring-symbols/soaring-symbols/blob/main/CONTRIBUTING.md">Contributing</a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/soaring-symbols"><img src="https://img.shields.io/npm/v/soaring-symbols?logo=npm&color=ffc20e&logoColor=white&labelColor=1f242b" alt="npm version"></a>
  <a href="https://www.jsdelivr.com/package/npm/soaring-symbols"><img src="https://img.shields.io/jsdelivr/npm/hm/soaring-symbols?logo=jsdelivr&color=ffc20e&logoColor=white&labelColor=1f242b" alt="jsDelivr hits"></a>
  <a href="https://app.unpkg.com/soaring-symbols"><img src="https://img.shields.io/npm/v/soaring-symbols?label=unpkg&logo=unpkg&color=ffc20e&logoColor=white&labelColor=1f242b" alt="unpkg"></a>
</p>

## What's here

- **Logos, icons and tails** for 200+ airlines around the world, with stacked lockups, monochrome versions in `currentColor` and versions for dark backgrounds.
- **Airline data**: IATA and ICAO codes, callsign, country, hubs, alliance, founding year and brand color, with renames, mergers and earlier logos kept.
- **Alliance marks** for oneworld, SkyTeam and Star Alliance.
- **A JSON and image API**, no key needed: [`/api/airlines/VN`](https://soaringsymbols.org/api/airlines/VN) for an airline's data, [`/api/airlines/VN/icon.png`](https://soaringsymbols.org/api/airlines/VN/icon.png) for a mark as SVG or PNG.
- **React, Vue and Svelte components**, in beta: [`@soaring-symbols/react`](https://www.npmjs.com/package/@soaring-symbols/react), [`@soaring-symbols/vue`](https://www.npmjs.com/package/@soaring-symbols/vue) and [`@soaring-symbols/svelte`](https://www.npmjs.com/package/@soaring-symbols/svelte) show any airline's or alliance's mark by its code or name.
- **draw.io libraries** of every mark, searchable by name or code, opened in draw.io in one click.
- **An MCP server** at `soaringsymbols.org/mcp`, so AI assistants can look airlines up and fetch their marks.
- **Apps and plugins** for design tools, whiteboards and launchers; the [ecosystem page](https://soaringsymbols.org/ecosystem) lists them all with how to use each.

## Repositories

| Repository | What it is | Package |
| :--- | :--- | :--- |
| [soaring-symbols](https://github.com/soaring-symbols/soaring-symbols) | The collection: SVGs, airline and alliance data and the JS API | <a href="https://www.npmjs.com/package/soaring-symbols"><img src="https://img.shields.io/npm/v/soaring-symbols?label=npm&logo=npm&color=ffc20e&logoColor=white&labelColor=1f242b" alt="soaring-symbols version"></a> <a href="https://www.npmjs.com/package/soaring-symbols"><img src="https://img.shields.io/npm/dm/soaring-symbols?logo=npm&color=ffc20e&logoColor=white&labelColor=1f242b" alt="soaring-symbols downloads"></a> |
| [packages/react](https://github.com/soaring-symbols/soaring-symbols/tree/main/packages/react) | React components, in beta | <a href="https://www.npmjs.com/package/@soaring-symbols/react"><img src="https://img.shields.io/npm/v/@soaring-symbols/react?label=react&logo=react&color=61dafb&logoColor=white&labelColor=1f242b" alt="@soaring-symbols/react version"></a> <a href="https://www.npmjs.com/package/@soaring-symbols/react"><img src="https://img.shields.io/npm/dm/@soaring-symbols/react?logo=react&color=61dafb&logoColor=white&labelColor=1f242b" alt="@soaring-symbols/react downloads"></a> |
| [packages/vue](https://github.com/soaring-symbols/soaring-symbols/tree/main/packages/vue) | Vue components, in beta | <a href="https://www.npmjs.com/package/@soaring-symbols/vue"><img src="https://img.shields.io/npm/v/@soaring-symbols/vue?label=vue&logo=vuedotjs&color=4fc08d&logoColor=white&labelColor=1f242b" alt="@soaring-symbols/vue version"></a> <a href="https://www.npmjs.com/package/@soaring-symbols/vue"><img src="https://img.shields.io/npm/dm/@soaring-symbols/vue?logo=vuedotjs&color=4fc08d&logoColor=white&labelColor=1f242b" alt="@soaring-symbols/vue downloads"></a> |
| [packages/svelte](https://github.com/soaring-symbols/soaring-symbols/tree/main/packages/svelte) | Svelte components, in beta | <a href="https://www.npmjs.com/package/@soaring-symbols/svelte"><img src="https://img.shields.io/npm/v/@soaring-symbols/svelte?label=svelte&logo=svelte&color=ff3e00&logoColor=white&labelColor=1f242b" alt="@soaring-symbols/svelte version"></a> <a href="https://www.npmjs.com/package/@soaring-symbols/svelte"><img src="https://img.shields.io/npm/dm/@soaring-symbols/svelte?logo=svelte&color=ff3e00&logoColor=white&labelColor=1f242b" alt="@soaring-symbols/svelte downloads"></a> |
| [packages/drawio](https://github.com/soaring-symbols/soaring-symbols/tree/main/packages/drawio) | draw.io libraries | <a href="https://www.npmjs.com/package/@soaring-symbols/drawio"><img src="https://img.shields.io/npm/v/@soaring-symbols/drawio?label=draw.io&logo=diagramsdotnet&color=f08705&logoColor=white&labelColor=1f242b" alt="@soaring-symbols/drawio version"></a> <a href="https://www.npmjs.com/package/@soaring-symbols/drawio"><img src="https://img.shields.io/npm/dm/@soaring-symbols/drawio?logo=diagramsdotnet&color=f08705&logoColor=white&labelColor=1f242b" alt="@soaring-symbols/drawio downloads"></a> |
| [website](https://github.com/soaring-symbols/website) | [soaringsymbols.org](https://soaringsymbols.org): browse and download marks, validate SVGs, the JSON and image API and the MCP server | |
| [raycast](https://github.com/soaring-symbols/raycast) | [Raycast extension](https://www.raycast.com/anhthang/soaring-symbols) to look airlines up and grab their marks | |
| [figma](https://github.com/soaring-symbols/figma) | [Figma and FigJam plugin](https://www.figma.com/community/plugin/1701522206126108009) | |
| [framer](https://github.com/soaring-symbols/framer) | [Framer plugin](https://www.framer.com/marketplace/plugins/soaring-symbols/) | |
| [penpot](https://github.com/soaring-symbols/penpot) | Penpot plugin, inserting marks as vector layers | |
| [sketch](https://github.com/soaring-symbols/sketch) | Sketch plugin, in beta | |
| [webflow](https://github.com/soaring-symbols/webflow) | Webflow Designer extension | |
| [miro](https://github.com/soaring-symbols/miro) | Miro app for boards | |
| [brand](https://github.com/soaring-symbols/brand) | The project's own mark: two split-flap tiles, like a departure board | |

## Contributing

Missing an airline, or spotted a mark that's out of date? Read the [contribution guidelines](https://github.com/soaring-symbols/soaring-symbols/blob/main/CONTRIBUTING.md), check your SVG on the [validate page](https://soaringsymbols.org/validate), and open a pull request.

---

<sub>The code and the airline data are MIT licensed. The logos, icons and tail designs belong to their airlines and alliances and are not covered by that license: read the <a href="https://github.com/soaring-symbols/soaring-symbols/blob/main/DISCLAIMER.md">disclaimer</a> before using them.</sub>
