# 📄 Exportar a PDF y a Web

Slidev convierte tu `slides.md` en tres formatos finales: **PDF**, **PNG** y **web estática**.

---

## 1. Exportar a PDF (documento interactivo)

El PDF resultante conserva los **enlaces clicables** y el aspecto exacto de las slides.

### 1.1 Instalar el motor de exportación (SOLO la primera vez)

La exportación usa un navegador headless (Chromium vía Playwright). Instálalo una vez:

```bash
# con pnpm
pnpm add -D playwright-chromium
pnpm exec playwright install

# con npm
npm install -D playwright-chromium
npx playwright install chromium
```

> En este repositorio, `playwright-chromium` ya está declarado en `package.json`.
> Aun así, la **primera** vez debes descargar el binario de Chromium con `playwright install`.

### 1.2 Exportar

```bash
# PDF estándar (un slide = una página, sin desglosar animaciones)
npm run export
# equivale a:  pnpm exec slidev export

# PDF con UNA PÁGINA POR PASO (recomendado si usas v-click / animaciones)
npm run export:per-slide
# equivale a:  npx slidev export --format pdf --per-slide
```

El archivo se genera como `slides-export.pdf` (o en la ruta que definas con `--output`).

### 1.3 Exportar desde el navegador (sin CLI)

Con `npm run dev` en marcha, abre:

```
http://localhost:3030/export
```

y usa **Imprimir → Guardar como PDF** del navegador.

---

## 2. Exportar a imágenes PNG

Útil para miniaturas o insertar slides en otros documentos:

```bash
npm run export:png     # genera export/*.png
```

---

## 3. Generar la web estática (para hosting)

```bash
npm run build
```

Crea la carpeta `dist/` con una SPA completa (HTML + CSS + JS + assets). Es 100% estática.

Previsualízala en local antes de subirla:

```bash
npm run preview
```

### Desplegar

| Plataforma | Cómo |
|------------|------|
| **Netlify** | Detecta `netlify.toml`. Build: `npm run build`, publish: `dist`. |
| **Vercel** | Detecta `vercel.json`. Nada más que hacer. |
| **GitHub Pages** | Sube el contenido de `dist/`. Si el repo no está en la raíz del dominio: `npm run build -- --base /nombre-del-repo/`. |
| **Cualquier hosting** | Copia `dist/` a tu servidor web. |

---

## 4. Chuleta de comandos

```bash
node --version                     # comprobar Node ≥ 18
npm install                        # instalar dependencias
npm run dev                        # ver en el navegador (localhost:3030)
pnpm add -D playwright-chromium    # (1 vez) motor de exportación PDF
pnpm exec playwright install       # (1 vez) descargar Chromium
npm run export                     # exportar a PDF
npm run export:per-slide           # PDF: una página por paso
npm run build                      # web estática en dist/
npm run preview                    # previsualizar el dist/
```

---

## 5. Problemas frecuentes

| Síntoma | Solución |
|---------|----------|
| `Cannot find package 'playwright-chromium'` | Ejecuta `pnpm add -D playwright-chromium`. |
| `Executable doesn't exist ... chromium` | Ejecuta `pnpm exec playwright install`. |
| El PDF sale en blanco o sin iconos | Comprueba que las rutas de imagen (`/images/...`) existan y sean correctas. |
| Las animaciones no se separan en el PDF | Usa `--per-slide` (`npm run export:per-slide`). |
