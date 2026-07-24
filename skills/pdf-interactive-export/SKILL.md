---
name: pdf-interactive-export
description: Especialista en exportar presentaciones Slidev a PDF interactivo, imágenes PNG y web estática lista para hosting. Úsalo para configurar Playwright, resolver errores de exportación y desplegar en Netlify/Vercel/GitHub Pages.
---

# PDF & Interactive Export

Guía para convertir un `slides.md` de Slidev en **PDF interactivo**, **PNG** y **web estática**.

## 🎯 Cuándo usar esta skill
- Exportar la presentación a PDF (con enlaces clicables).
- Generar imágenes PNG de cada slide.
- Compilar una web estática (`dist/`) y desplegarla.
- Diagnosticar errores de exportación (Playwright/Chromium).

---

## 🧩 Requisito único para PDF: Playwright + Chromium

La exportación a PDF/PNG usa un navegador headless. **Solo la primera vez**:

```bash
# pnpm
pnpm add -D playwright-chromium
pnpm exec playwright install

# npm
npm install -D playwright-chromium
npx playwright install chromium
```

> En este repo `playwright-chromium` ya está en `package.json`, pero el **binario** de Chromium
> hay que descargarlo una vez con `playwright install`.

---

## 📄 Exportar a PDF

```bash
# PDF estándar: 1 slide = 1 página (no separa animaciones)
npm run export
# → pnpm exec slidev export

# PDF con 1 PÁGINA POR PASO (recomendado si usas v-click / animaciones)
npm run export:per-slide
# → npx slidev export --format pdf --per-slide
```

Opciones útiles del CLI:

```bash
slidev export --output mi-presentacion.pdf   # nombre de salida
slidev export --dark                          # forzar tema oscuro
slidev export --range 1-5,8                   # solo ciertas slides
slidev export --with-clicks                   # incluir cada clic (= --per-slide)
slidev export --timeout 60000                 # más margen si va lento
```

### Exportar desde el navegador (sin CLI)
Con `npm run dev` activo, abre `http://localhost:3030/export` y usa **Imprimir → Guardar como PDF**.

---

## 🖼️ Exportar a PNG

```bash
npm run export:png
# → npx slidev export --format png
```

Genera un PNG por slide (útil para miniaturas o incrustar en otros documentos).

---

## 🌐 Web estática para hosting

```bash
npm run build      # genera dist/ (HTML + CSS + JS + assets, 100% estático)
npm run preview    # previsualiza el dist/ en local antes de subir
```

### Desplegar

| Plataforma | Configuración |
|------------|---------------|
| **Netlify** | Ya listo con `netlify.toml` (build `npm run build`, publish `dist`). |
| **Vercel** | Ya listo con `vercel.json`. |
| **GitHub Pages** | Sube `dist/`. Si NO está en la raíz del dominio: `npm run build -- --base /nombre-del-repo/`. |
| **Otro hosting** | Copia la carpeta `dist/` a tu servidor web. |

> ⚠️ El `--base` mal puesto es la causa #1 de webs con iconos rotos en GitHub Pages.

---

## 🛠️ Diagnóstico de errores

| Síntoma | Causa | Solución |
|---------|-------|----------|
| `Cannot find package 'playwright-chromium'` | Falta la dependencia | `pnpm add -D playwright-chromium` |
| `Executable doesn't exist … chromium` | Falta el binario | `pnpm exec playwright install` |
| PDF en blanco / sin iconos | Rutas de imagen incorrectas | Verifica `/images/...` (case-sensitive) |
| Animaciones no se separan | Falta `--per-slide` | `npm run export:per-slide` |
| Export muy lento o timeout | Muchas slides/imágenes | `slidev export --timeout 60000` |
| Web con iconos rotos en GH Pages | `--base` incorrecto | `npm run build -- --base /repo/` |
| Fuentes distintas en el PDF | Fuente no embebida | Usa fuentes del sistema o del tema |

---

## ✅ Flujo recomendado (de cero a entregable)
1. `npm install`
2. `npm run dev` → revisar en `http://localhost:3030`.
3. (1 vez) `pnpm add -D playwright-chromium && pnpm exec playwright install`
4. `npm run export:per-slide` → PDF interactivo.
5. `npm run build && npm run preview` → verificar la web.
6. Desplegar `dist/` (Netlify/Vercel/GitHub Pages).

> Guía ampliada para humanos en `docs/EXPORTAR-PDF.md` y `DEPENDENCIAS PDF.txt`.
