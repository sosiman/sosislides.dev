# 📥 Instalación

Guía paso a paso para dejar el proyecto funcionando desde cero.

## 1. Requisitos previos

- **Node.js ≥ 18** — descárgalo en <https://nodejs.org/en/download>.
- (Opcional) **pnpm**, el gestor que recomienda Slidev.

Comprueba que Node está instalado:

```bash
node --version   # v18.x / v20.x / v22.x
npm --version
```

Instala pnpm si quieres usarlo (opcional):

```bash
npm install -g pnpm
```

## 2. Instalar dependencias

Desde la carpeta del proyecto, elige tu gestor:

```bash
# con npm
npm install

# o con pnpm (recomendado)
pnpm install
```

Esto instala Slidev, Vue, los temas (`default`, `seriph`), `@iconify/vue` y el motor de exportación.

## 3. Arrancar en modo desarrollo

```bash
npm run dev
```

Se abre en <http://localhost:3030>. Edita `slides.md` y la página se recarga automáticamente.

### Atajos útiles del navegador

| Tecla | Acción |
|-------|--------|
| `espacio` / `→` | Siguiente paso |
| `←` | Anterior |
| `f` | Pantalla completa |
| `o` | Vista general de todas las slides |
| `p` | Modo presentador (con notas) |
| `d` | Modo oscuro/claro |

## 4. ¿Empezar una presentación desde cero?

Si prefieres partir de una instalación limpia de Slidev en otra carpeta:

```bash
pnpm create slidev
```

Pero en **este** repositorio ya está todo listo: edita `slides.md` directamente o copia
`ejemplos/slides.md` como punto de partida.

## Solución de problemas

| Problema | Causa | Solución |
|----------|-------|----------|
| `command not found: slidev` | No se instalaron dependencias | Ejecuta `npm install` |
| Puerto 3030 ocupado | Otro proceso lo usa | `npm run dev -- --port 3040` |
| Una imagen no aparece | Nombre mal escrito (mayúsculas) | Verifica el nombre exacto en `public/images/` |
| HTML se ve como texto | Línea en blanco dentro de un `<div>` | Elimínala (ver `skills/slidev-expert`) |
