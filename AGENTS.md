# 🤖 AGENTS.md — Guía para agentes de IA

> Este archivo enseña a cualquier agente de IA (Claude, Gemini, GPT, Qoder, etc.) a trabajar con este
> repositorio y generar presentaciones Slidev profesionales **sin errores**.

## 📂 Qué es este proyecto

`SOSISLIDE.DEV` es una plantilla de **Slidev** (Markdown + Vue + Tailwind) para producir:

- 🗺️ **Diagramas de red** (SVG + iconos) estilo Cisco Packet Tracer.
- 📄 **PDF interactivos** con enlaces clicables.
- 🌐 **Sitios web estáticos** espectaculares (`dist/`).

Todo se escribe en `slides.md` usando Markdown, HTML y componentes Vue.

## 🗺️ Mapa del repositorio

| Ruta | Para qué sirve |
|------|----------------|
| `slides.md` | Presentación principal. Edita aquí. |
| `ejemplos/slides.md` | Ejemplo completo de referencia (caso VLAN). Cópialo como base. |
| `public/images/` | 207 iconos Cisco/red. Úsalos con `/images/nombre.png`. |
| `public/images_cloud/` | 787 iconos AWS/Azure/Google Cloud. |
| `components/` | Componentes Vue (`<Counter/>`, `<StatCard/>`). |
| `skills/slidev-expert/` | Reglas de HTML, layouts, mockup-code, Tailwind. |
| `skills/network-diagram-architect/` | Cómo dibujar topologías con SVG. |
| `skills/pdf-interactive-export/` | Cómo exportar a PDF/web sin fallos. |

## 🚨 REGLAS DE ORO (léelas antes de editar)

### 1. NUNCA dejes líneas en blanco dentro de elementos HTML
El parser de Slidev rompe el HTML si hay una línea vacía dentro de un `<div>`. Provoca el error
`[plugin:vite:vue] Element is missing end tag` o muestra el HTML como texto plano.

```html
<!-- ❌ MAL -->
<div class="card">

  <span>Texto</span>
</div>

<!-- ✅ BIEN -->
<div class="card">
  <span>Texto</span>
</div>
```

### 2. Los nombres de archivo son *case-sensitive*
`LOCK-CISCO.png` ✅ · `lock-cisco.png` ❌. **Verifica siempre** que el icono existe en `public/images/`
antes de referenciarlo (lista los archivos si dudas). Para nombres con espacios usa `%20`.

### 3. Rutas de imagen absolutas
Empiezan en `/`: `/images/router.png`. En SVG usa `<image href="/images/...">`.

### 4. Separa slides con `---`
Tres guiones en una línea propia separan diapositivas. El frontmatter YAML también usa `---`.

### 5. No uses URLs externas para fondos
`source.unsplash.com` puede fallar por timeout. Usa gradientes CSS
(`bg-gradient-to-br from-slate-900 to-blue-950`) o imágenes locales.

## 🧭 Flujo de trabajo recomendado

1. **Explora** los iconos disponibles: mira `public/images/` para elegir los correctos.
2. **Estructura** la presentación (portada → escenario → teoría → configuración paso a paso → diagrama final → cierre).
3. **Escribe** cada slide siguiendo `skills/slidev-expert/SKILL.md`.
4. **Diagramas**: sigue `skills/network-diagram-architect/SKILL.md` (capas: fondo → conexiones → dispositivos → etiquetas).
5. **Verifica en local**: `npm run dev` y revisa que no haya HTML mostrado como texto ni desbordes.
6. **Exporta** solo cuando el usuario lo pida: `npm run export` (PDF) o `npm run build` (web).

## 🎨 Patrones rápidos

**Tarjeta informativa por color** (fondos sólidos oscuros para legibilidad):

| Tipo | Fondo | Borde | Título |
|------|-------|-------|--------|
| Éxito | `bg-emerald-950` | `border-emerald-600` | `text-emerald-200` |
| Info | `bg-blue-950` | `border-blue-600` | `text-blue-200` |
| Aviso | `bg-amber-950` | `border-amber-600` | `text-amber-200` |
| Error | `bg-red-950` | `border-red-600` | `text-red-200` |

**Terminal (mockup-code):** header con 3 círculos rojo/amarillo/verde + `font-mono` + prompt coloreado.
Ver ejemplo en `slides.md` y `skills/slidev-expert/SKILL.md`.

## ⚙️ Comandos

```bash
npm install            # instalar dependencias
npm run dev            # ver en navegador (localhost:3030)
npm run build          # generar web estática en dist/
npm run export         # exportar a PDF (requiere playwright-chromium)
```

## ✅ Checklist antes de terminar

- [ ] Sin líneas en blanco dentro de `<div>`.
- [ ] Todos los `<img>`/`<image>` apuntan a archivos que existen (nombre exacto).
- [ ] Slides separadas con `---`.
- [ ] Texto legible (`text-xs` o mayor) y sin desbordes.
- [ ] Contraste alto (fondos `-950`, texto claro).
- [ ] Si se pidió PDF/web, la exportación se ejecutó sin errores.

> ⛔ **No hagas `git push` ni despliegues sin autorización explícita del usuario.**
