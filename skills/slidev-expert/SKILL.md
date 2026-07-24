---
name: slidev-expert
description: Especialista en presentaciones Slidev. Guía completa para crear slides.md, reglas de HTML, componentes Vue/Tailwind, diagramas SVG y solución de problemas comunes.
---

# Guía Completa para Trabajar con Slidev (slides.md)

## 📋 CONTEXTO
Slidev es un framework para crear presentaciones usando Markdown + HTML + Vue. Los archivos `.md` combinan markdown estándar con componentes HTML/Vue y configuración YAML.

---

## 🎯 REGLAS CRÍTICAS PARA HTML EN SLIDEV

### ⚠️ REGLA #1: NO USAR LÍNEAS EN BLANCO DENTRO DE ELEMENTOS HTML
**PROBLEMA MÁS COMÚN**: Cuando hay líneas en blanco dentro de elementos `<div>`, Slidev interpreta el contenido siguiente como Markdown en lugar de HTML, mostrando el código HTML como texto plano.

❌ **INCORRECTO** (mostrará HTML como texto):
```html
<div class="container">
  <div class="item">
    Contenido aquí
  </div>

  <div class="item">
    Más contenido
  </div>
</div>
```

✅ **CORRECTO** (renderiza HTML correctamente):
```html
<div class="container">
  <div class="item">Contenido aquí</div>
  <div class="item">Más contenido</div>
</div>
```

**SOLUCIÓN**: Mantén el contenido en la misma línea que las etiquetas de apertura/cierre, o asegúrate de NO tener líneas completamente vacías dentro del contenedor HTML.

---

## 🖥️ VENTANAS DE TERMINAL/CMD (mockup-code)

### Estructura Correcta
```html
<div class="mockup-code bg-gray-900 text-green-400 text-sm rounded-xl shadow-2xl overflow-hidden border border-gray-700">
  <div class="flex gap-2 p-2 bg-gray-800 border-b border-gray-700">
    <div class="w-3 h-3 rounded-full bg-red-500"></div>
    <div class="w-3 h-3 rounded-full bg-yellow-500"></div>
    <div class="w-3 h-3 rounded-full bg-green-500"></div>
    <span class="ml-2 text-xs text-gray-400">Título de la ventana</span>
  </div>
  <div class="p-3 font-mono space-y-1.5">
    <div class="text-gray-500 text-xs italic">!-- Comentario</div>
    <div><span class="text-gray-500">Switch(config)#</span> comando aquí</div>
    <div class="text-gray-500 text-xs italic mt-2">!-- Otro comentario</div>
    <div><span class="text-gray-500">Switch(config-if)#</span> otro comando</div>
  </div>
</div>
```

### Clases de Espaciado para Ventanas CMD
- **Header (barra superior)**: `p-2` (normal), `p-3` (más grande)
- **Contenido**: `p-2` (compacto), `p-3` (normal), `p-4` (espacioso)
- **Entre líneas**: `space-y-0.5` (muy compacto), `space-y-1` (compacto), `space-y-1.5` (normal), `space-y-2` (espacioso)
- **Margen entre secciones**: `mt-1` (pequeño), `mt-2` (normal), `mt-3` (grande)

### Tamaños de Texto
- `text-[8px]` - Muy pequeño (comentarios, notas)
- `text-[9px]` - Pequeño (ventanas compactas)
- `text-[10px]` - Normal pequeño
- `text-xs` - Extra pequeño (Tailwind)
- `text-sm` - Pequeño (Tailwind)

---

## 📐 ESTRUCTURA DE DIAPOSITIVAS

### Diapositiva Simple
```markdown
---
layout: default
---

# Título de la Diapositiva

Contenido en markdown...
```

### Diapositiva con Dos Columnas
```markdown
---
layout: two-cols
---

# Título

Contenido de la columna izquierda...

::right::

Contenido de la columna derecha...
```

### Separador de Diapositivas
```markdown
---
```
Tres guiones separan diapositivas.

---

## 🎨 COMPONENTES HTML COMUNES

### Tarjetas con Bordes de Color
```html
<div class="p-2 bg-blue-50 rounded-lg border-l-4 border-blue-500">
  <h3 class="font-bold text-blue-800">Título</h3>
  <p class="text-xs text-gray-600">Contenido aquí</p>
</div>
```

### Grid de 2 Columnas
```html
<div class="grid grid-cols-2 gap-2">
  <div>Columna 1</div>
  <div>Columna 2</div>
</div>
```

### Grid de 3 Columnas
```html
<div class="grid grid-cols-3 gap-2">
  <div>Col 1</div>
  <div>Col 2</div>
  <div>Col 3</div>
</div>
```

### Flex con Iconos
```html
<div class="flex items-center gap-2">
  <img src="/images/icon.png" class="w-8 h-8" />
  <div>
    <p class="font-bold">Título</p>
    <p class="text-xs">Descripción</p>
  </div>
</div>
```

---

## 🖼️ DIAGRAMAS SVG

### Estructura Básica
```html
<svg width="100%" height="300" viewBox="0 0 500 300" xmlns="http://www.w3.org/2000/svg" class="bg-gray-50 rounded-lg">
  <!-- Imágenes -->
  <image href="/images/router.png" x="10" y="10" width="60" height="60"/>
  
  <!-- Texto -->
  <text x="40" y="80" text-anchor="middle" class="text-xs font-bold fill-gray-700">Router</text>
  
  <!-- Líneas -->
  <line x1="70" y1="40" x2="120" y2="40" stroke="#3b82f6" stroke-width="3"/>
  
  <!-- Rectángulos -->
  <rect x="120" y="10" width="80" height="80" fill="#fee2e2" stroke="#ef4444" stroke-width="3" rx="8"/>
  
  <!-- Flechas (necesitan definición) -->
  <line x1="200" y1="50" x2="250" y2="50" stroke="#666" stroke-width="3" marker-end="url(#arrow)"/>
  
  <!-- Definición de flechas -->
  <defs>
    <marker id="arrow" markerWidth="10" markerHeight="10" refX="9" refY="3" orient="auto">
      <path d="M0,0 L0,6 L9,3 z" fill="#666"/>
    </marker>
  </defs>
</svg>
```

### Diagrama SVG Complejo (Estilo Diapositiva 14)

Para diagramas de red complejos con múltiples elementos:

```html
<svg width="100%" height="600" viewBox="0 0 400 600" xmlns="http://www.w3.org/2000/svg" class="bg-gradient-to-br from-gray-50 to-blue-50 rounded-xl shadow-lg">
  
  <!-- SWITCH CENTRAL -->
  <image href="/images/switch-cisco.png" x="165" y="155" width="70" height="60"/>
  <rect x="165" y="155" width="70" height="60" fill="none" stroke="#8b5cf6" stroke-width="2" rx="5"/>
  <text x="200" y="225" text-anchor="middle" class="text-xs fill-purple-700 font-bold">Switch-Principal</text>
  <text x="200" y="238" text-anchor="middle" class="text-[8px] fill-gray-600">192.168.1.254</text>
  
  <!-- ICONOS DE CONFIGURACIÓN (círculos alrededor) -->
  <circle cx="130" cy="180" r="15" fill="#e0e7ff" stroke="#6366f1" stroke-width="2"/>
  <text x="130" y="185" text-anchor="middle" class="text-xs">🏷️</text>
  <text x="130" y="205" text-anchor="middle" class="text-[7px] fill-gray-600">Hostname</text>
  
  <circle cx="270" cy="180" r="15" fill="#dbeafe" stroke="#3b82f6" stroke-width="2"/>
  <text x="270" y="185" text-anchor="middle" class="text-xs">🔐</text>
  <text x="270" y="205" text-anchor="middle" class="text-[7px] fill-gray-600">SSH</text>
  
  <!-- VLAN 10 - Sección completa -->
  <rect x="40" y="300" width="140" height="110" fill="#dbeafe" stroke="#3b82f6" stroke-width="2" rx="8"/>
  <text x="110" y="318" text-anchor="middle" class="text-xs font-bold fill-blue-700">VLAN 10 - Admin</text>
  
  <!-- Puerto del switch -->
  <rect x="85" y="325" width="50" height="20" fill="#1e40af" rx="3"/>
  <text x="110" y="338" text-anchor="middle" class="text-[8px] fill-white font-bold">Fa0/1-10</text>
  
  <!-- Dispositivos (3 PCs) -->
  <image href="/images/computer.png" x="50" y="355" width="35" height="35"/>
  <image href="/images/computer.png" x="95" y="355" width="35" height="35"/>
  <image href="/images/computer.png" x="140" y="355" width="35" height="35"/>
  
  <!-- Icono de seguridad -->
  <image href="/images/LOCK-CISCO.png" x="155" y="325" width="20" height="20"/>
  
  <!-- LÍNEAS CURVAS (paths) -->
  <!-- Conexión Switch a VLAN 10 (curva) -->
  <path d="M 200 240 Q 150 270, 110 300" stroke="#3b82f6" stroke-width="3" fill="none"/>
  
  <!-- Conexión Switch a Router (curva punteada) -->
  <path d="M 315 75 Q 260 120, 225 160" stroke="#ef4444" stroke-width="3" fill="none" stroke-dasharray="5,3"/>
  
  <!-- LÍNEA DIVISORIA -->
  <line x1="50" y1="270" x2="350" y2="270" stroke="#d1d5db" stroke-width="2" stroke-dasharray="5,5"/>
  <text x="200" y="285" text-anchor="middle" class="text-[9px] fill-gray-500 font-bold">VLANs y Seguridad</text>
  
  <!-- BADGE/ETIQUETA DE COMPLETADO -->
  <rect x="100" y="530" width="200" height="35" fill="#10b981" rx="8"/>
  <text x="200" y="552" text-anchor="middle" class="text-sm font-bold fill-white">✅ Configuración Completa</text>
  
</svg>
```

### Elementos SVG Clave

#### 1. **Paths Curvos (Q = Quadratic Bezier)**
```html
<!-- Sintaxis: M startX startY Q controlX controlY, endX endY -->
<path d="M 200 240 Q 150 270, 110 300" stroke="#3b82f6" stroke-width="3" fill="none"/>
```
- `M 200 240` = Punto inicial
- `Q 150 270` = Punto de control (curvatura)
- `110 300` = Punto final

#### 2. **Círculos con Iconos**
```html
<circle cx="130" cy="180" r="15" fill="#e0e7ff" stroke="#6366f1" stroke-width="2"/>
<text x="130" y="185" text-anchor="middle" class="text-xs">🏷️</text>
```

#### 3. **Rectángulos con Esquinas Redondeadas**
```html
<rect x="40" y="300" width="140" height="110" fill="#dbeafe" stroke="#3b82f6" stroke-width="2" rx="8"/>
```
- `rx="8"` = Radio de esquinas redondeadas

#### 4. **Líneas Punteadas**
```html
<line x1="50" y1="270" x2="350" y2="270" stroke="#d1d5db" stroke-width="2" stroke-dasharray="5,5"/>
```
- `stroke-dasharray="5,5"` = Patrón de guiones (5px línea, 5px espacio)

#### 5. **Imágenes Posicionadas**
```html
<image href="/images/computer.png" x="50" y="355" width="35" height="35"/>
```

### Consejos para Diagramas Complejos

1. **Organización por capas**: Dibuja primero el fondo, luego elementos intermedios, finalmente texto
2. **ViewBox**: Usa `viewBox="0 0 400 600"` para definir el sistema de coordenadas
3. **Colores consistentes**: Usa la misma paleta para elementos relacionados
4. **Espaciado**: Deja al menos 40-50px entre secciones principales
5. **Texto legible**: Usa `text-[8px]` como mínimo, preferible `text-xs`
6. **Grupos lógicos**: Agrupa VLANs, dispositivos, etc. visualmente

---

## 📊 DIAGRAMAS MERMAID

```markdown
```mermaid
graph LR
    A[💻 PC] -->|Cable| B[🔌 Console]
    B --> C[⚙️ Switch]
    
    style A fill:#3b82f6,color:#fff
    style B fill:#f59e0b,color:#fff
    style C fill:#8b5cf6,color:#fff
\`\`\`
```

---

## 🎨 COLORES Y ESTILOS TAILWIND

### Colores de Fondo
- `bg-gray-50` a `bg-gray-900` (grises)
- `bg-blue-50` a `bg-blue-900` (azules)
- `bg-red-50` a `bg-red-900` (rojos)
- `bg-green-50` a `bg-green-900` (verdes)
- `bg-yellow-50` a `bg-yellow-900` (amarillos)
- `bg-purple-50` a `bg-purple-900` (morados)
- `bg-orange-50` a `bg-orange-900` (naranjas)

### Bordes
- `border` - Borde simple
- `border-2` - Borde doble
- `border-l-4` - Borde izquierdo grueso
- `border-blue-500` - Color del borde
- `rounded` - Esquinas redondeadas
- `rounded-lg` - Esquinas más redondeadas
- `rounded-xl` - Esquinas muy redondeadas
- `rounded-full` - Círculo completo

### Espaciado
- `p-1` a `p-8` - Padding (interno)
- `m-1` a `m-8` - Margin (externo)
- `gap-1` a `gap-8` - Espacio entre elementos flex/grid
- `space-y-1` a `space-y-8` - Espacio vertical entre hijos

### Tamaños
- `w-8 h-8` - Ancho y alto (8 = 2rem = 32px)
- `w-full` - Ancho completo
- `max-w-[450px]` - Ancho máximo personalizado

---

## 🔧 DEBUGGING: CÓMO IDENTIFICAR PROBLEMAS

### Síntoma: HTML se muestra como texto
**Causa**: Líneas en blanco dentro de elementos HTML
**Solución**: Eliminar todas las líneas vacías dentro de `<div>` containers

### Síntoma: Elementos se salen de la diapositiva
**Causa**: Padding/margin demasiado grande
**Solución**: Reducir `p-4` a `p-2`, `space-y-2` a `space-y-1`, etc.

### Síntoma: Texto muy pequeño/grande
**Causa**: Clases de tamaño incorrectas
**Solución**: Ajustar `text-[9px]`, `text-xs`, `text-sm`, etc.

### Síntoma: Diapositiva no se separa correctamente
**Causa**: Falta el separador `---`
**Solución**: Agregar tres guiones entre diapositivas

---

## 📝 EJEMPLO COMPLETO DE DIAPOSITIVA

```markdown
---
layout: two-cols
---

# 🔧 Configuración del Switch

<div class="space-y-2">

## 📋 Pasos Principales

<div class="p-2 bg-blue-50 rounded-lg border-l-4 border-blue-500">
  <h3 class="font-bold text-blue-800 text-sm">Paso 1: Conexión</h3>
  <p class="text-xs text-gray-600">Conectar cable de consola al puerto azul</p>
</div>

<div class="p-2 bg-green-50 rounded-lg border-l-4 border-green-500">
  <h3 class="font-bold text-green-800 text-sm">Paso 2: Configuración</h3>
  <p class="text-xs text-gray-600">Ejecutar comandos de configuración</p>
</div>

</div>

::right::

<div class="mt-2">

## 💻 Comandos

<div class="mockup-code bg-gray-900 text-green-400 text-sm rounded-xl shadow-2xl overflow-hidden border border-gray-700">
  <div class="flex gap-2 p-2 bg-gray-800 border-b border-gray-700">
    <div class="w-3 h-3 rounded-full bg-red-500"></div>
    <div class="w-3 h-3 rounded-full bg-yellow-500"></div>
    <div class="w-3 h-3 rounded-full bg-green-500"></div>
    <span class="ml-2 text-xs text-gray-400">Terminal</span>
  </div>
  <div class="p-3 font-mono space-y-1.5">
    <div class="text-gray-500 text-xs italic">!-- Entrar a modo privilegiado</div>
    <div><span class="text-gray-500">Switch></span> enable</div>
    <div><span class="text-gray-500">Switch#</span> configure terminal</div>
    <div class="text-gray-500 text-xs italic mt-2">!-- Configurar hostname</div>
    <div><span class="text-gray-500">Switch(config)#</span> hostname MiSwitch</div>
  </div>
</div>

</div>

---
```

---

## ✅ CHECKLIST DE CALIDAD

Antes de finalizar, verifica:

- [ ] No hay líneas en blanco dentro de elementos `<div>`
- [ ] Todas las etiquetas HTML están correctamente cerradas
- [ ] Los separadores `---` están entre diapositivas
- [ ] Las imágenes tienen rutas correctas (`/images/...`)
- [ ] Los tamaños de texto son legibles (`text-xs` o mayor)
- [ ] El contenido cabe en la diapositiva (no se desborda)
- [ ] Los colores tienen buen contraste
- [ ] Las ventanas CMD usan `mockup-code` como clase principal
- [ ] Los emojis usan formato `&#x1F4BB;` o directo `🔧`

---

## 🚀 PROMPT PARA IA

Usa este prompt cuando trabajes con archivos Slidev:

```
Estoy trabajando con un archivo slides.md de Slidev. Necesito que sigas estas reglas estrictas:

1. NUNCA uses líneas en blanco dentro de elementos HTML <div>
2. Mantén el contenido en la misma línea que las etiquetas: <div>contenido</div>
3. Para ventanas de terminal, usa la clase "mockup-code" con esta estructura exacta:
   - Header con 3 círculos de colores (rojo, amarillo, verde)
   - Contenedor con font-mono y comandos en líneas separadas
   - Sin líneas en blanco entre comandos
4. Usa Tailwind CSS para estilos (bg-, text-, p-, m-, etc.)
5. Separa diapositivas con exactamente tres guiones: ---
6. Para dos columnas usa layout: two-cols y ::right::
7. Las rutas de imágenes deben empezar con /images/
8. Usa text-xs o text-sm para texto legible
9. Ajusta padding (p-2, p-3) y spacing (space-y-1, space-y-1.5) según necesidad

Si ves HTML mostrándose como texto, busca líneas en blanco dentro de <div> y elimínalas.
Si el contenido se desborda, reduce padding y spacing.
Si necesitas más espacio vertical, aumenta padding y spacing.

¿Entendido? Procede con la tarea.
```

---

## 📚 RECURSOS ADICIONALES

- **Tailwind CSS**: https://tailwindcss.com/docs
- **Slidev Docs**: https://sli.dev/
- **Emojis HTML**: https://www.w3schools.com/charsets/ref_emoji.asp
- **SVG Reference**: https://developer.mozilla.org/en-US/docs/Web/SVG

---

**Creado**: 2025-11-21  
**Versión**: 1.1  
**Propósito**: Guía de referencia para trabajar con Slidev y evitar errores comunes

---

## 🎓 APRENDIZAJES DEL PROYECTO SOSISLIDE (Servidores de Archivos)

### 📊 Tablas Compactas en Cuadros Informativos
Cuando necesites mostrar información estructurada (permisos, usuarios, configuraciones), usa tablas HTML en lugar de múltiples divs anidados:

```html
<div class="p-1.5 bg-blue-950 rounded-lg border border-blue-600 text-[9px]">
  <p class="font-bold text-blue-200 mb-1">🔗 Título</p>
  <table class="w-full">
    <tr><td class="text-gray-400 w-16">Usuario:</td><td class="text-green-400 font-mono">Valor</td><td class="text-green-300">Estado</td></tr>
  </table>
</div>
```

**Ventajas**:
- Más compacto que divs anidados
- Mejor alineación de columnas
- Menos código HTML

### 🎨 Colores Legibles sobre Fondos Oscuros
**PROBLEMA**: Colores con opacidad (`bg-blue-900/30`) no son legibles.

**SOLUCIÓN**: Usar colores sólidos oscuros:
- ❌ `bg-blue-900/30` (muy claro, no legible)
- ✅ `bg-blue-950` (sólido, legible)
- ✅ `bg-purple-950` (sólido, legible)

**Texto sobre fondos oscuros**:
- ❌ `text-gray-300` (poco contraste)
- ✅ `text-white` (alto contraste)
- ✅ `text-blue-200` (contraste con color)

### 🖼️ Diagramas SVG con Iconos Cisco/Oficiales
Para presentaciones técnicas de redes, usa SVG con imágenes externas:

```html
<svg width="100%" height="90" viewBox="0 0 320 90" class="bg-slate-800/50 rounded-lg">
  <!-- Servidor con caja -->
  <rect x="120" y="5" width="80" height="40" fill="#1e3a5f" stroke="#3b82f6" stroke-width="2" rx="5"/>
  <image href="/images/server-azul-cisco.png" x="140" y="10" width="30" height="30"/>
  <text x="160" y="55" text-anchor="middle" class="text-[7px] fill-blue-300">Servidor</text>
  <!-- Conexiones con etiquetas -->
  <path d="M 55 75 Q 100 50, 140 45" stroke="#10b981" stroke-width="2" fill="none"/>
  <rect x="80" y="50" width="40" height="14" fill="#f97316" rx="3"/>
  <text x="100" y="60" text-anchor="middle" class="text-[7px] fill-white font-bold">SMB</text>
</svg>
```

**Elementos clave**:
- `<rect>` para cajas/contenedores con `rx` para bordes redondeados
- `<image>` con `href="/images/nombre.png"` para iconos
- `<path>` con curvas Bézier (`Q`) para conexiones elegantes
- `<text>` con `text-anchor="middle"` para centrar texto

### 📐 Estructura de Presentaciones Técnicas
Orden recomendado para presentaciones de configuración:

1. **Portada** - Título, subtítulo, autor, caso práctico
2. **Escenario** - Contexto, infraestructura, usuarios/grupos
3. **Teoría** - Protocolos, comparativas, arquitectura inicial
4. **Configuración paso a paso** - Una diapositiva por tarea principal
5. **Diagrama final** - Arquitectura completa con todas las conexiones
6. **Conclusiones** - Resumen, mejores prácticas, errores a evitar

### 🔧 Cuadros de Información por Tipo
Usa colores consistentes para tipos de información:

| Tipo | Fondo | Borde | Texto título |
|------|-------|-------|--------------|
| Éxito/OK | `bg-emerald-950` | `border-emerald-600` | `text-emerald-200` |
| Info/Datos | `bg-blue-950` | `border-blue-600` | `text-blue-200` |
| Advertencia | `bg-amber-950` | `border-amber-600` | `text-amber-200` |
| Error/Evitar | `bg-red-950` | `border-red-600` | `text-red-200` |
| Configuración | `bg-purple-950` | `border-purple-600` | `text-purple-200` |
| Neutral | `bg-slate-800` | `border-slate-600` | `text-white` |

### 📏 Tamaños Recomendados para Contenido Denso
Cuando hay mucha información en una diapositiva:

- **Padding cuadros**: `p-1.5` o `p-2` (no `p-3` o `p-4`)
- **Espaciado entre cuadros**: `space-y-2` (no `space-y-3`)
- **Tamaño texto contenido**: `text-[9px]` o `text-[10px]`
- **Tamaño texto terminal**: `text-[8px]` o `text-[9px]`
- **Iconos pequeños**: `w-8 h-8` o `w-6 h-6`

### 💡 Tips de Legibilidad
1. **Títulos siempre visibles**: Usar emojis + texto en negrita
2. **Códigos/rutas**: Usar `font-mono` y color diferenciado
3. **Estados**: Usar badges con fondos de color (`bg-green-600 text-white px-2 py-0.5 rounded`)
4. **Listas**: Usar `space-y-0.5` para listas compactas
5. **Evitar**: Cuadros dentro de cuadros (máximo 1 nivel de anidación)

---
