---
# ===================================================================
#  SOSISLIDE.DEV — Presentación flagship / demo
#  Edítala libremente. Reglas de oro en README.md y skills/slidev-expert
# ===================================================================
theme: seriph
colorSchema: dark
background: '#0f172a'
title: SOSISLIDE.DEV
info: |
  ## SOSISLIDE.DEV
  Plantilla profesional de Slidev para diagramas de red, PDF interactivos
  y sitios HTML espectaculares. +990 iconos incluidos.
class: text-center
highlighter: shiki
drawings:
  persist: false
transition: slide-left
mdc: true
fonts:
  sans: Inter
  mono: Fira Code
---

<div class="absolute inset-0 bg-gradient-to-br from-slate-900 via-blue-950 to-indigo-950"></div>

<div class="relative z-10 flex flex-col items-center justify-center h-full">
  <div class="text-7xl mb-2">🎛️</div>
  <h1 class="!text-6xl !font-extrabold bg-gradient-to-r from-cyan-300 via-blue-300 to-indigo-300 bg-clip-text text-transparent">SOSISLIDE.DEV</h1>
  <p class="!text-lg text-slate-300 mt-2 max-w-2xl">Diagramas de red, <strong class="text-cyan-300">PDF interactivos</strong> y <strong class="text-indigo-300">HTML espectacular</strong> — todo desde Markdown.</p>
  <div class="flex flex-wrap items-center justify-center gap-2 mt-6">
    <span class="px-3 py-1 rounded-full bg-slate-800 border border-slate-600 text-xs text-slate-200">⚡ Slidev</span>
    <span class="px-3 py-1 rounded-full bg-slate-800 border border-slate-600 text-xs text-slate-200">🎨 Tailwind + Vue</span>
    <span class="px-3 py-1 rounded-full bg-slate-800 border border-slate-600 text-xs text-slate-200">🖼️ +990 iconos</span>
    <span class="px-3 py-1 rounded-full bg-slate-800 border border-slate-600 text-xs text-slate-200">📄 Export PDF</span>
    <span class="px-3 py-1 rounded-full bg-slate-800 border border-slate-600 text-xs text-slate-200">🌐 Web estática</span>
  </div>
  <p class="text-xs text-slate-500 mt-8">Pulsa <kbd class="px-2 py-0.5 bg-slate-800 rounded border border-slate-600">espacio</kbd> para avanzar · <kbd class="px-2 py-0.5 bg-slate-800 rounded border border-slate-600">f</kbd> pantalla completa</p>
</div>

<!--
Esta es la portada. Las notas del presentador (como esta) NO aparecen en las slides
pero SÍ se ven en el modo presentador (tecla `p`).
-->

---
layout: default
---

# 🚀 ¿Qué puedes crear con esta plantilla?

<div class="grid grid-cols-3 gap-4 mt-6">
  <div class="p-4 bg-blue-950 rounded-xl border border-blue-600 shadow-lg">
    <div class="text-3xl mb-2">🗺️</div>
    <h3 class="font-bold text-blue-200 text-lg">Diagramas de red</h3>
    <p class="text-xs text-slate-300 mt-1">Topologías tipo Cisco Packet Tracer con SVG + iconos oficiales. Líneas, VLANs, trunks y leyendas.</p>
  </div>
  <div class="p-4 bg-emerald-950 rounded-xl border border-emerald-600 shadow-lg">
    <div class="text-3xl mb-2">📄</div>
    <h3 class="font-bold text-emerald-200 text-lg">PDF interactivos</h3>
    <p class="text-xs text-slate-300 mt-1">Exporta con enlaces clicables, índice y una página por slide. Ideal para entregas y documentación.</p>
  </div>
  <div class="p-4 bg-indigo-950 rounded-xl border border-indigo-600 shadow-lg">
    <div class="text-3xl mb-2">🌐</div>
    <h3 class="font-bold text-indigo-200 text-lg">Web espectacular</h3>
    <p class="text-xs text-slate-300 mt-1"><code>npm run build</code> genera una SPA estática en <code>dist/</code> lista para Netlify, Vercel o GitHub Pages.</p>
  </div>
</div>

<div class="grid grid-cols-4 gap-3 mt-6">
  <StatCard value="+990" label="Iconos incluidos" icon="/images/switch-cisco.png" color="border-cyan-600 bg-cyan-950" />
  <StatCard value="207" label="Iconos Cisco / red" icon="/images/router-azul-cisco.png" color="border-blue-600 bg-blue-950" />
  <StatCard value="787" label="Iconos Cloud" icon="/images/nube-cisco.png" color="border-purple-600 bg-purple-950" />
  <StatCard value="3" label="Skills para IA" icon="/images/sosi-worker.png" color="border-amber-600 bg-amber-950" />
</div>

---
layout: default
---

# 🖼️ Biblioteca de iconos lista para usar

<div class="text-sm text-slate-400 -mt-3 mb-3">Todos viven en <code>public/images/</code> y se referencian con <code>/images/nombre.png</code></div>

<div class="grid grid-cols-8 gap-3">
  <div class="flex flex-col items-center gap-1 p-2 bg-slate-800 rounded-lg border border-slate-700"><img src="/images/router-azul-cisco.png" class="w-12 h-12 object-contain" /><span class="text-[9px] text-slate-400">Router</span></div>
  <div class="flex flex-col items-center gap-1 p-2 bg-slate-800 rounded-lg border border-slate-700"><img src="/images/switch-cisco.png" class="w-12 h-12 object-contain" /><span class="text-[9px] text-slate-400">Switch</span></div>
  <div class="flex flex-col items-center gap-1 p-2 bg-slate-800 rounded-lg border border-slate-700"><img src="/images/firewall-cisco.png" class="w-12 h-12 object-contain" /><span class="text-[9px] text-slate-400">Firewall</span></div>
  <div class="flex flex-col items-center gap-1 p-2 bg-slate-800 rounded-lg border border-slate-700"><img src="/images/server-azul-cisco.png" class="w-12 h-12 object-contain" /><span class="text-[9px] text-slate-400">Servidor</span></div>
  <div class="flex flex-col items-center gap-1 p-2 bg-slate-800 rounded-lg border border-slate-700"><img src="/images/computer.png" class="w-12 h-12 object-contain" /><span class="text-[9px] text-slate-400">PC</span></div>
  <div class="flex flex-col items-center gap-1 p-2 bg-slate-800 rounded-lg border border-slate-700"><img src="/images/nube-cisco.png" class="w-12 h-12 object-contain" /><span class="text-[9px] text-slate-400">Nube</span></div>
  <div class="flex flex-col items-center gap-1 p-2 bg-slate-800 rounded-lg border border-slate-700"><img src="/images/database-cisco.png" class="w-12 h-12 object-contain" /><span class="text-[9px] text-slate-400">BBDD</span></div>
  <div class="flex flex-col items-center gap-1 p-2 bg-slate-800 rounded-lg border border-slate-700"><img src="/images/LOCK-CISCO.png" class="w-12 h-12 object-contain" /><span class="text-[9px] text-slate-400">Seguridad</span></div>
  <div class="flex flex-col items-center gap-1 p-2 bg-slate-800 rounded-lg border border-slate-700"><img src="/images/wireless-router-azul-cisco.png" class="w-12 h-12 object-contain" /><span class="text-[9px] text-slate-400">Wi-Fi</span></div>
  <div class="flex flex-col items-center gap-1 p-2 bg-slate-800 rounded-lg border border-slate-700"><img src="/images/cisco-nexus-9300-series.png" class="w-12 h-12 object-contain" /><span class="text-[9px] text-slate-400">Nexus L3</span></div>
  <div class="flex flex-col items-center gap-1 p-2 bg-slate-800 rounded-lg border border-slate-700"><img src="/images/phone-azul-cisco.png" class="w-12 h-12 object-contain" /><span class="text-[9px] text-slate-400">VoIP</span></div>
  <div class="flex flex-col items-center gap-1 p-2 bg-slate-800 rounded-lg border border-slate-700"><img src="/images/LAPTOP-AZUL-CISCO.png" class="w-12 h-12 object-contain" /><span class="text-[9px] text-slate-400">Portátil</span></div>
  <div class="flex flex-col items-center gap-1 p-2 bg-slate-800 rounded-lg border border-slate-700"><img src="/images/satelite-cisco.png" class="w-12 h-12 object-contain" /><span class="text-[9px] text-slate-400">Satélite</span></div>
  <div class="flex flex-col items-center gap-1 p-2 bg-slate-800 rounded-lg border border-slate-700"><img src="/images/printer-cisco.png" class="w-12 h-12 object-contain" /><span class="text-[9px] text-slate-400">Impresora</span></div>
  <div class="flex flex-col items-center gap-1 p-2 bg-slate-800 rounded-lg border border-slate-700"><img src="/images/building-cisco.png" class="w-12 h-12 object-contain" /><span class="text-[9px] text-slate-400">Edificio</span></div>
  <div class="flex flex-col items-center gap-1 p-2 bg-slate-800 rounded-lg border border-slate-700"><img src="/images/modem-cisco.png" class="w-12 h-12 object-contain" /><span class="text-[9px] text-slate-400">Módem</span></div>
</div>

<div class="mt-4 p-2 bg-slate-800/60 rounded-lg border border-slate-700 text-[11px] text-slate-300">💡 ¿Falta un icono? Descárgalo (ver <code>docs/ICONOS-Y-RECURSOS.md</code>), colócalo en <code>public/images/</code> y úsalo al instante. También tienes iconos de <strong>AWS</strong>, <strong>Azure</strong> y <strong>Google Cloud</strong> en <code>public/images_cloud/</code>.</div>

---
layout: default
---

# 🗺️ Diagrama de red (SVG + iconos)

<div class="text-sm text-slate-400 -mt-3 mb-2">Topología estilo Cisco Packet Tracer dibujada con SVG puro — 100% editable y exportable a PDF</div>

<svg width="100%" height="340" viewBox="0 0 820 340" class="bg-slate-900 rounded-xl border border-slate-700 shadow-inner">
  <!-- Zona Internet / ISP -->
  <rect x="20" y="15" width="780" height="70" fill="#0c4a6e" stroke="#0ea5e9" stroke-width="1.5" rx="8" stroke-dasharray="5,3"/>
  <text x="40" y="35" class="text-[11px] fill-sky-300 font-bold">☁️ Internet / ISP</text>
  <image href="/images/nube-cisco.png" x="370" y="28" width="55" height="45"/>
  <!-- Núcleo -->
  <image href="/images/router-with-firewall-cisco.png" x="365" y="105" width="60" height="45"/>
  <text x="395" y="165" text-anchor="middle" class="text-[10px] fill-white font-bold">Router + Firewall</text>
  <path d="M 397 73 L 397 105" stroke="#22c55e" stroke-width="3"/>
  <text x="415" y="95" class="text-[9px] fill-emerald-300 font-bold">WAN</text>
  <!-- Switch core -->
  <image href="/images/switch-cisco.png" x="360" y="185" width="70" height="45"/>
  <text x="395" y="245" text-anchor="middle" class="text-[10px] fill-white font-bold">Switch-Core</text>
  <path d="M 397 150 L 397 185" stroke="#f43f5e" stroke-width="3" stroke-dasharray="4,2"/>
  <rect x="405" y="158" width="60" height="14" fill="#e11d48" rx="2"/>
  <text x="435" y="168" text-anchor="middle" class="text-[8px] fill-white font-bold">TRUNK 802.1Q</text>
  <!-- Ramas VLAN -->
  <path d="M 360 210 Q 220 240, 110 265" stroke="#3b82f6" stroke-width="2.5" fill="none"/>
  <path d="M 385 230 Q 320 270, 300 285" stroke="#22c55e" stroke-width="2.5" fill="none"/>
  <path d="M 410 230 Q 480 270, 520 285" stroke="#a855f7" stroke-width="2.5" fill="none"/>
  <path d="M 435 210 Q 600 240, 710 265" stroke="#f59e0b" stroke-width="2.5" fill="none"/>
  <!-- VLAN 10 Admin -->
  <rect x="45" y="258" width="130" height="70" fill="#1e3a8a" rx="8"/>
  <image href="/images/computer.png" x="60" y="268" width="38" height="38"/>
  <image href="/images/LAPTOP-AZUL-CISCO.png" x="105" y="270" width="40" height="34"/>
  <text x="110" y="322" text-anchor="middle" class="text-[9px] fill-blue-100 font-bold">VLAN 10 · Admin</text>
  <!-- VLAN 20 Ventas -->
  <rect x="235" y="285" width="130" height="45" fill="#14532d" rx="8"/>
  <image href="/images/computer.png" x="255" y="290" width="34" height="34"/>
  <image href="/images/phone-azul-cisco.png" x="300" y="290" width="30" height="34"/>
  <text x="300" y="326" text-anchor="middle" class="text-[9px] fill-green-100 font-bold">VLAN 20 · Ventas</text>
  <!-- VLAN 30 Servidores -->
  <rect x="455" y="285" width="130" height="45" fill="#581c87" rx="8"/>
  <image href="/images/server-azul-cisco.png" x="475" y="290" width="34" height="34"/>
  <image href="/images/database-cisco.png" x="520" y="290" width="34" height="34"/>
  <text x="520" y="326" text-anchor="middle" class="text-[9px] fill-purple-100 font-bold">VLAN 30 · Servidores</text>
  <!-- VLAN 40 Wi-Fi -->
  <rect x="645" y="258" width="130" height="70" fill="#78350f" rx="8"/>
  <image href="/images/wireless-router-azul-cisco.png" x="660" y="268" width="40" height="38"/>
  <image href="/images/3d-wifi.png" x="710" y="268" width="40" height="38"/>
  <text x="710" y="322" text-anchor="middle" class="text-[9px] fill-amber-100 font-bold">VLAN 40 · Wi-Fi</text>
</svg>

<div class="mt-3 text-[11px] text-slate-400">La guía completa de SVG (paths curvos, marcadores de flecha, capas) está en <code>skills/network-diagram-architect/SKILL.md</code>.</div>

---
layout: two-cols
---

# 💻 Ventanas de terminal realistas

<div class="space-y-3 mt-4 mr-3">
  <div class="p-3 bg-blue-950 rounded-lg border-l-4 border-blue-500 shadow-md">
    <h3 class="font-bold text-blue-200 text-sm">Clase <code>mockup-code</code></h3>
    <p class="text-xs text-slate-300 mt-1">Reproduce una terminal con los 3 botones de macOS, prompt coloreado y comentarios. Perfecta para CLI de Cisco, Linux o cualquier consola.</p>
  </div>
  <div class="p-3 bg-emerald-950 rounded-lg border-l-4 border-emerald-500 shadow-md">
    <h3 class="font-bold text-emerald-200 text-sm">Resaltado de sintaxis</h3>
    <p class="text-xs text-slate-300 mt-1">Los bloques ```` ```bash ```` usan Shiki para colorear el código automáticamente.</p>
  </div>
</div>

::right::

<div class="mt-4 ml-2">
  <div class="mockup-code bg-gray-900 text-green-400 text-sm rounded-xl border border-gray-700 shadow-lg">
    <div class="flex gap-2 p-2 bg-gray-800 border-b border-gray-700"><div class="w-3 h-3 rounded-full bg-red-500"></div><div class="w-3 h-3 rounded-full bg-yellow-500"></div><div class="w-3 h-3 rounded-full bg-green-500"></div><span class="ml-2 text-xs text-gray-400">Switch-Core — configuración</span></div>
    <div class="p-4 font-mono space-y-1.5 text-[11px]">
      <div class="text-gray-500 italic">!-- Crear VLAN y asignar puertos</div>
      <div><span class="text-gray-400">Switch(config)# </span>vlan 10</div>
      <div><span class="text-gray-400">Switch(config-vlan)# </span>name Administracion</div>
      <div><span class="text-gray-400">Switch(config)# </span>interface range fa0/1-24</div>
      <div><span class="text-gray-400">Switch(config-if)# </span>switchport mode access</div>
      <div><span class="text-gray-400">Switch(config-if)# </span>switchport access vlan 10</div>
    </div>
  </div>
</div>

```bash
# Y bloques de código con resaltado automático
ip route add 192.168.40.0/24 via 10.0.0.1
tcpdump -i eth0 'port 443' -w captura.pcap
```

---
layout: default
---

# ☁️ Multi-Cloud: AWS · Azure · Google Cloud

<div class="text-sm text-slate-400 -mt-3 mb-4">787 iconos oficiales en <code>public/images_cloud/</code> para arquitecturas cloud</div>

<div class="grid grid-cols-3 gap-4">
  <div class="p-4 bg-slate-800 rounded-xl border-2 border-orange-500 shadow-lg">
    <h3 class="font-bold text-orange-400 text-center mb-3">Amazon Web Services</h3>
    <div class="flex justify-center gap-3">
      <img src="/images_cloud/asw_images/Arch_Amazon-EFS_64.png" class="w-12 h-12 object-contain" />
      <img src="/images_cloud/asw_images/AWS-Account_32.png" class="w-12 h-12 object-contain" />
      <img src="/images_cloud/asw_images/Auto-Scaling-group_32.png" class="w-12 h-12 object-contain" />
    </div>
    <p class="text-[10px] text-slate-400 text-center mt-3">49 iconos de arquitectura</p>
  </div>
  <div class="p-4 bg-slate-800 rounded-xl border-2 border-blue-500 shadow-lg">
    <h3 class="font-bold text-blue-400 text-center mb-3">Microsoft Azure</h3>
    <div class="flex justify-center items-center h-12">
      <span class="text-5xl">🔷</span>
    </div>
    <p class="text-[10px] text-slate-400 text-center mt-3">693 iconos SVG por categoría</p>
  </div>
  <div class="p-4 bg-slate-800 rounded-xl border-2 border-emerald-500 shadow-lg">
    <h3 class="font-bold text-emerald-400 text-center mb-3">Google Cloud</h3>
    <div class="flex justify-center gap-3">
      <img src="/images_cloud/google-cloud/Apigee-512-color.png" class="w-12 h-12 object-contain" />
      <img src="/images_cloud/google-cloud/AlloyDB-512-color.png" class="w-12 h-12 object-contain" />
      <img src="/images_cloud/google-cloud/Anthos-512-color.png" class="w-12 h-12 object-contain" />
    </div>
    <p class="text-[10px] text-slate-400 text-center mt-3">45 iconos color</p>
  </div>
</div>

<div class="mt-5 p-3 bg-indigo-950 rounded-lg border border-indigo-600 text-xs text-slate-300">📁 Los iconos de Azure están organizados en subcarpetas por categoría (con espacios en el nombre). Referéncialos codificando el espacio como <code>%20</code>, p. ej. <code>/images_cloud/azure_icons_svg/compute/...svg</code>.</div>

---
layout: two-cols
---

# 🎮 Slides interactivas (Vue)

<div class="mt-4 mr-3 space-y-3">
  <div class="p-3 bg-purple-950 rounded-lg border-l-4 border-purple-500">
    <h3 class="font-bold text-purple-200 text-sm">Componentes reales</h3>
    <p class="text-xs text-slate-300 mt-1">Cualquier <code>.vue</code> en <code>components/</code> se usa directamente en las slides. Estado, clics y reactividad funcionan en el navegador.</p>
  </div>
  <div class="text-center mt-6">
    <p class="text-xs text-slate-400 mb-2">Pruébalo (haz clic):</p>
    <Counter :min="0" :max="48" :step="2" label="puertos" />
  </div>
</div>

::right::

<div class="mt-4 ml-2 space-y-3">
  <div class="p-3 bg-slate-800 rounded-lg border border-slate-600">
    <h3 class="font-bold text-white text-sm">✨ Animaciones por clic</h3>
    <p class="text-xs text-slate-300 mt-1">Usa <code>v-click</code> para revelar elementos paso a paso:</p>
  </div>
  <div class="space-y-2">
    <div v-click class="p-2 bg-blue-950 rounded border border-blue-600 text-sm text-blue-100">1️⃣ Aparece primero</div>
    <div v-click class="p-2 bg-emerald-950 rounded border border-emerald-600 text-sm text-emerald-100">2️⃣ Después este</div>
    <div v-click class="p-2 bg-amber-950 rounded border border-amber-600 text-sm text-amber-100">3️⃣ Y por último este</div>
  </div>
</div>

---
layout: default
---

# 📊 Diagramas Mermaid integrados

<div class="grid grid-cols-2 gap-6 mt-4">
<div>

```mermaid {scale: 0.7}
flowchart TD
    A[💻 Cliente] -->|HTTPS| B{Firewall}
    B -->|permitido| C[⚙️ Switch-Core]
    B -->|denegado| X[🚫 Drop]
    C --> D[🖥️ Servidor Web]
    C --> E[(🗄️ Base de datos)]
    style A fill:#3b82f6,color:#fff
    style B fill:#ef4444,color:#fff
    style C fill:#8b5cf6,color:#fff
    style D fill:#10b981,color:#fff
    style E fill:#f59e0b,color:#fff
```

</div>
<div>

```mermaid {scale: 0.65}
sequenceDiagram
    participant PC as 💻 PC
    participant R as 🔀 Router
    participant S as 🖥️ Server
    PC->>R: DNS query
    R->>S: forward
    S-->>R: 200 OK
    R-->>PC: respuesta
```

<div class="mt-3 p-3 bg-slate-800 rounded-lg border border-slate-600 text-xs text-slate-300">Mermaid viene incluido: <code>flowchart</code>, <code>sequenceDiagram</code>, <code>gantt</code>, <code>classDiagram</code>… todo dentro de un bloque ```` ```mermaid ````.</div>

</div>
</div>

---
layout: default
---

# 📦 De Markdown a producto final

<div class="grid grid-cols-3 gap-4 mt-6">
  <div class="p-4 bg-slate-800 rounded-xl border border-cyan-600 shadow-lg">
    <div class="flex items-center gap-2 mb-2"><span class="text-2xl">🖥️</span><h3 class="font-bold text-cyan-300">Ver en navegador</h3></div>
    <div class="mockup-code bg-gray-900 text-xs rounded-lg border border-gray-700 mt-2">
      <div class="p-2 font-mono text-green-400">$ npm run dev</div>
    </div>
    <p class="text-[11px] text-slate-300 mt-2">Abre <code>localhost:3030</code> con recarga en vivo mientras editas.</p>
  </div>
  <div class="p-4 bg-slate-800 rounded-xl border border-emerald-600 shadow-lg">
    <div class="flex items-center gap-2 mb-2"><span class="text-2xl">📄</span><h3 class="font-bold text-emerald-300">Exportar a PDF</h3></div>
    <div class="mockup-code bg-gray-900 text-xs rounded-lg border border-gray-700 mt-2">
      <div class="p-2 font-mono text-green-400">$ npm run export</div>
    </div>
    <p class="text-[11px] text-slate-300 mt-2">Genera un PDF con enlaces clicables. Detalles en <code>DEPENDENCIAS PDF.txt</code>.</p>
  </div>
  <div class="p-4 bg-slate-800 rounded-xl border border-indigo-600 shadow-lg">
    <div class="flex items-center gap-2 mb-2"><span class="text-2xl">🌐</span><h3 class="font-bold text-indigo-300">Web para hosting</h3></div>
    <div class="mockup-code bg-gray-900 text-xs rounded-lg border border-gray-700 mt-2">
      <div class="p-2 font-mono text-green-400">$ npm run build</div>
    </div>
    <p class="text-[11px] text-slate-300 mt-2">Crea <code>dist/</code>, una SPA lista para Netlify, Vercel o GitHub Pages.</p>
  </div>
</div>

<div class="mt-6 p-3 bg-gradient-to-r from-blue-950 to-indigo-950 rounded-lg border border-blue-700">
  <p class="text-sm text-slate-200">🤖 <strong>Para agentes de IA:</strong> lee <code>AGENTS.md</code> y las <code>skills/</code>. Contienen las reglas de HTML de Slidev, patrones de diagramas y el flujo de exportación — todo para generar presentaciones sin errores.</p>
</div>

---
layout: center
class: text-center
---

<div class="flex flex-col items-center justify-center">
  <img src="/images/sosi-worker.png" class="w-24 h-24 mb-4" />
  <h1 class="!text-5xl !font-extrabold bg-gradient-to-r from-cyan-300 to-indigo-300 bg-clip-text text-transparent">¡Empieza ya!</h1>
  <div class="mockup-code bg-gray-900 text-green-400 text-sm rounded-xl border border-gray-700 shadow-lg mt-6 text-left">
    <div class="p-4 font-mono space-y-1">
      <div><span class="text-gray-500">$</span> npm install</div>
      <div><span class="text-gray-500">$</span> npm run dev</div>
      <div class="text-gray-500 italic"># edita slides.md y observa la magia ✨</div>
    </div>
  </div>
  <p class="text-sm text-slate-400 mt-6">📖 README.md · 📄 DEPENDENCIAS PDF.txt · 🧠 skills/ · 🖼️ ejemplos/</p>
  <p class="text-xs text-slate-600 mt-2">SOSISLIDE.DEV — hecho para compartir, exportar y desplegar.</p>
</div>
