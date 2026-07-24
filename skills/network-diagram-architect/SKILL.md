---
name: network-diagram-architect
description: Especialista en crear diagramas de red y arquitectura (estilo Cisco Packet Tracer) dentro de slides Slidev usando SVG e iconos PNG. Úsalo para topologías de red, VLANs, diagramas multi-nube (AWS/Azure/GCP) y esquemas técnicos.
---

# Network Diagram Architect

Guía para construir **diagramas de red y de arquitectura profesionales** dentro de Slidev,
usando SVG + la biblioteca de iconos incluida en `public/images/`.

## 🎯 Cuándo usar esta skill
- Topologías de red (LAN, WAN, VLANs, DMZ).
- Diagramas de arquitectura multi-nube (AWS, Azure, Google Cloud).
- Esquemas técnicos con dispositivos conectados por enlaces.

---

## 🧱 REGLA DE ORO: orden de capas del SVG

Dibuja **siempre** en este orden (de atrás hacia delante), o los elementos se taparán:

1. **Fondo** (zonas, rectángulos de VLAN/subred, nubes).
2. **Conexiones** (`<line>` / `<path>` entre dispositivos).
3. **Dispositivos** (`<image>` con los PNG de `/images/`).
4. **Etiquetas** (`<text>` con nombres, IPs, VLAN IDs).

Si un cable aparece por encima de un router, es que dibujaste la línea después del icono.

---

## 📐 Plantilla base de un diagrama SVG

Regla Slidev crítica: **sin líneas en blanco dentro del bloque** `<svg>` / `<div>`.

```html
<div class="flex justify-center">
  <svg viewBox="0 0 800 450" class="w-full max-w-4xl">
    <!-- 1) FONDO: zonas -->
    <rect x="40" y="60" width="340" height="160" rx="12" fill="#0ea5e9" opacity="0.08" stroke="#0ea5e9" />
    <text x="60" y="90" fill="#38bdf8" font-size="16" font-weight="bold">VLAN 10 · Ventas</text>
    <!-- 2) CONEXIONES -->
    <line x1="400" y1="225" x2="210" y2="140" stroke="#64748b" stroke-width="2" />
    <line x1="400" y1="225" x2="600" y2="140" stroke="#64748b" stroke-width="2" />
    <!-- 3) DISPOSITIVOS -->
    <image href="/images/switch-cisco.png" x="360" y="190" width="72" height="72" />
    <image href="/images/computer.png" x="175" y="105" width="64" height="64" />
    <image href="/images/server-azul-cisco.png" x="565" y="105" width="64" height="64" />
    <!-- 4) ETIQUETAS -->
    <text x="360" y="285" fill="#e2e8f0" font-size="13">Switch Core</text>
    <text x="175" y="185" fill="#e2e8f0" font-size="13">PC Ventas</text>
    <text x="560" y="185" fill="#e2e8f0" font-size="13">Servidor</text>
  </svg>
</div>
```

### Notas del SVG
- `viewBox="0 0 800 450"` define un lienzo lógico; escala solo cambiando la clase (`w-full max-w-4xl`).
- En `<image>` usa `href` (no `xlink:href`).
- Las rutas de iconos son **absolutas**: `/images/...` (case-sensitive).
- Colores sugeridos (tema oscuro): texto `#e2e8f0`, líneas `#64748b`, acentos `#38bdf8`/`#34d399`/`#f59e0b`.

---

## 🖧 Iconos recomendados por rol

| Rol | Icono (`/images/…`) |
|-----|---------------------|
| Router | `router-azul-cisco.png`, `router-with-firewall-cisco.png` |
| Switch | `switch-cisco.png`, `cisco-nexus-9300-series.png` |
| Firewall | `firewall-cisco.png` |
| Servidor | `server-azul-cisco.png`, `file-server-azul-cisco.png` |
| Base de datos | `database-cisco.png` |
| PC / Portátil | `computer.png`, `LAPTOP-AZUL-CISCO.png` |
| Wi-Fi / AP | `acces-point-cisco.png`, `3d-wifi.png`, `wireless-router-azul-cisco.png` |
| Teléfono IP | `phone-azul-cisco.png` |
| Impresora | `printer-cisco.png` |
| Seguridad | `LOCK-CISCO.png` |
| Nube AWS | `/images_cloud/asw_images/*.png` |
| Nube Google | `/images_cloud/google-cloud/*-color.png` |

> Verifica el nombre EXACTO en `public/images/` antes de usarlo (mayúsculas incluidas).

---

## 🌐 Diagrama de conexión (línea con etiqueta de enlace)

Para etiquetar un enlace (p.ej. una IP o un ancho de banda), pon el `<text>` en el punto medio:

```html
<svg viewBox="0 0 600 200" class="w-full max-w-3xl">
  <line x1="120" y1="100" x2="480" y2="100" stroke="#34d399" stroke-width="3" />
  <text x="300" y="90" fill="#34d399" font-size="12" text-anchor="middle">1 Gbps · 192.168.1.0/24</text>
  <image href="/images/router-azul-cisco.png" x="70" y="65" width="72" height="72" />
  <image href="/images/firewall-cisco.png" x="460" y="65" width="72" height="72" />
</svg>
```

Usa `stroke-dasharray="6 4"` para enlaces lógicos/inalámbricos.

---

## ☁️ Diagrama multi-nube

Combina PNGs de nube con tarjetas. Mantén cada bloque en una sola línea o sin líneas vacías:

```html
<div class="grid grid-cols-3 gap-6 mt-8">
  <div class="p-4 rounded-xl bg-orange-500/10 border border-orange-500/30 text-center">
    <img src="/images_cloud/asw_images/AWS-Account_32.png" class="w-14 mx-auto" />
    <div class="mt-2 font-bold text-orange-300">AWS</div>
  </div>
  <div class="p-4 rounded-xl bg-sky-500/10 border border-sky-500/30 text-center">
    <div class="text-4xl">🔷</div>
    <div class="mt-2 font-bold text-sky-300">Azure</div>
  </div>
  <div class="p-4 rounded-xl bg-emerald-500/10 border border-emerald-500/30 text-center">
    <img src="/images_cloud/google-cloud/Apigee-512-color.png" class="w-14 mx-auto" />
    <div class="mt-2 font-bold text-emerald-300">Google Cloud</div>
  </div>
</div>
```

> Los iconos de Azure viven en subcarpetas con espacios → codifícalos con `%20` en la URL.

---

## 🔀 Alternativa: Mermaid (para flujos, no para topología física)

Slidev trae Mermaid integrado. Úsalo para diagramas de flujo/secuencia, no para topología con iconos:

````md
```mermaid
flowchart LR
  A[Cliente] --> B{Firewall}
  B -->|permitido| C[Servidor Web]
  B -->|bloqueado| D[Log de seguridad]
```
````

---

## ✅ Checklist antes de dar por bueno un diagrama
- [ ] Orden de capas correcto (fondo → conexiones → dispositivos → etiquetas).
- [ ] Sin líneas en blanco dentro de `<svg>`/`<div>`.
- [ ] Rutas `/images/...` con nombre EXACTO (case-sensitive).
- [ ] `viewBox` proporcionado y `class` para el tamaño responsive.
- [ ] Etiquetas legibles sobre fondo oscuro (`fill="#e2e8f0"`).
- [ ] Probado con `npm run dev` antes de exportar.
