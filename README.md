<div align="center">

# 🎛️ SOSISLIDE.DEV

**Plantilla profesional de [Slidev](https://sli.dev) para crear diagramas de red, documentos PDF interactivos y sitios HTML espectaculares — todo escribiendo Markdown.**

Incluye una biblioteca de **+990 iconos** (Cisco/redes, AWS, Azure, Google Cloud) y **skills listas para agentes de IA**.

![Slidev](https://img.shields.io/badge/Slidev-v52-42b883?logo=vite&logoColor=white)
![Node](https://img.shields.io/badge/Node-%E2%89%A518-339933?logo=node.js&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue)

</div>

---

## ✨ ¿Qué puedes hacer con esto?

| Capacidad | Descripción |
|-----------|-------------|
| 🗺️ **Diagramas de red** | Topologías tipo Cisco Packet Tracer usando SVG + los iconos incluidos (VLANs, trunks, firewalls, leyendas). |
| 📄 **PDF interactivos** | Exporta a PDF con enlaces clicables, índice y una página por slide. Ideal para entregas y documentación. |
| 🌐 **Web espectacular** | `npm run build` genera una SPA estática en `dist/` lista para Netlify, Vercel o GitHub Pages. |
| 🖥️ **Presentación en vivo** | `npm run dev` abre la presentación en el navegador con recarga en caliente. |
| 🤖 **Listo para IA** | Las `skills/` enseñan a cualquier agente a generar slides sin errores. |

---

## 🚀 Inicio rápido (3 comandos)

> Necesitas **Node.js ≥ 18**. Descárgalo en <https://nodejs.org/en/download>.

```bash
# 1. Instalar dependencias (usa npm, pnpm o yarn)
npm install

# 2. Ver la presentación en el navegador (http://localhost:3030)
npm run dev

# 3. Editar slides.md y guardar → se recarga solo ✨
```

<details>
<summary>¿Prefieres <b>pnpm</b>? (recomendado por Slidev)</summary>

```bash
npm install -g pnpm      # si aún no lo tienes
pnpm install
pnpm dev
```
</details>

---

## 📦 Comandos disponibles

| Comando | Qué hace |
|---------|----------|
| `npm run dev` | Servidor de desarrollo en `localhost:3030` con recarga en vivo. |
| `npm run build` | Genera la **web estática** en `dist/` (lista para hosting). |
| `npm run preview` | Sirve localmente el `dist/` ya construido. |
| `npm run export` | Exporta la presentación a **PDF** (`slides-export.pdf`). |
| `npm run export:per-slide` | PDF con **una página por slide** (recomendado para clics/animaciones). |
| `npm run export:png` | Exporta cada slide como imagen PNG en `export/`. |
| `npm run example:dev` | Abre el ejemplo completo de `ejemplos/slides.md`. |

> ⚠️ **La exportación a PDF necesita un paso extra la primera vez.** Consulta [`DEPENDENCIAS PDF.txt`](./DEPENDENCIAS%20PDF.txt) o [`docs/EXPORTAR-PDF.md`](./docs/EXPORTAR-PDF.md).

---

## 📁 Estructura del proyecto

```
sosislide.dev/
├── slides.md               # ⭐ Presentación principal (demo flagship) — EMPIEZA AQUÍ
├── package.json            # Dependencias y scripts
├── components/             # Componentes Vue reutilizables (Counter, StatCard)
├── public/
│   ├── images/             # 207 iconos Cisco / redes  → /images/nombre.png
│   └── images_cloud/       # 787 iconos AWS · Azure · Google Cloud
├── ejemplos/
│   ├── slides.md           # Ejemplo real: caso práctico de VLANs
│   ├── slides-export.pdf   # PDF de ejemplo ya exportado
│   └── ejemplo-web.html    # HTML standalone espectacular (ábrelo sin instalar nada)
├── skills/                 # 🧠 Conocimiento para agentes de IA
│   ├── slidev-expert/            # Reglas de HTML, layouts, componentes
│   ├── network-diagram-architect/# Cómo dibujar diagramas de red con SVG
│   └── pdf-interactive-export/   # Cómo exportar a PDF/web sin fallos
├── docs/
│   ├── INSTALACION.md
│   ├── EXPORTAR-PDF.md
│   └── ICONOS-Y-RECURSOS.md
├── AGENTS.md               # 🤖 Guía para agentes de IA
├── DEPENDENCIAS PDF.txt    # Comandos de instalación y exportación (resumen)
├── netlify.toml            # Config de despliegue Netlify
└── vercel.json             # Config de despliegue Vercel
```

---

## 🖼️ Usar los iconos

Los iconos están en `public/`. Se referencian con una ruta **absoluta** que empieza en `/`:

```html
<!-- En cualquier slide (HTML directo) -->
<img src="/images/router-azul-cisco.png" class="w-12 h-12" />

<!-- Dentro de un diagrama SVG -->
<image href="/images/switch-cisco.png" x="10" y="10" width="60" height="60"/>
```

- **Iconos de red / Cisco** → `public/images/` (routers, switches, firewalls, servidores, VoIP…).
- **Iconos cloud** → `public/images_cloud/` (`asw_images/`, `azure_icons_svg/`, `google-cloud/`).
- ¿Falta uno? Descárgalo (ver [`docs/ICONOS-Y-RECURSOS.md`](./docs/ICONOS-Y-RECURSOS.md)), colócalo en `public/images/` y úsalo al instante.

> 🔠 **Ojo con mayúsculas y espacios.** Los nombres de archivo son *case-sensitive* en el build. `LOCK-CISCO.png` ≠ `lock-cisco.png`. Para nombres con espacios, codifícalos como `%20`.

---

## 🌐 Desplegar como web

`npm run build` deja todo en `dist/`. Opciones de hosting:

- **Netlify** → detecta `netlify.toml` automáticamente (build `npm run build`, publish `dist`).
- **Vercel** → detecta `vercel.json` automáticamente.
- **GitHub Pages** → sube el contenido de `dist/`. Si el repo no está en la raíz del dominio, construye con base: `npm run build -- --base /nombre-del-repo/`.

---

## 🤖 Para agentes de IA

Este repositorio está preparado para que **cualquier agente** genere presentaciones profesionales:

1. Lee [`AGENTS.md`](./AGENTS.md) — reglas de oro y flujo de trabajo.
2. Consulta las [`skills/`](./skills/) — patrones probados de HTML, SVG y exportación.
3. Usa [`ejemplos/slides.md`](./ejemplos/slides.md) como referencia de estilo.

---

## 📚 Recursos

- Documentación de Slidev: <https://sli.dev/>
- Tailwind CSS: <https://tailwindcss.com/docs>
- Iconos: <https://icons8.com> · <https://www.flaticon.com/packs/networking-50>

---

<div align="center">
<sub>Hecho con ❤️ y Slidev · Licencia MIT · Contribuciones bienvenidas</sub>
</div>
