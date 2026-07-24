# 🎨 Iconos y recursos gráficos

Este proyecto incluye una **biblioteca de casi 1000 iconos e imágenes** ya lista para usar,
además de soporte para iconos vectoriales infinitos vía `@iconify/vue`.

---

## 1. ¿Dónde están las imágenes?

Todo vive dentro de `public/`. En Slidev, cualquier cosa en `public/` se sirve desde la **raíz** (`/`).

```
public/
├── images/            → 207 iconos PNG/JPG (equipos de red estilo Cisco Packet Tracer)
└── images_cloud/
    ├── asw_images/        → 49 iconos AWS   (arquitectura Amazon Web Services)
    ├── azure_icons_svg/   → 693 iconos Azure (Microsoft)
    └── google-cloud/      → 45 iconos Google Cloud (color)
```

> Nota: la carpeta se llama `asw_images` (con la errata "asw" en lugar de "aws") tal como venía
> en la biblioteca original. Respeta ese nombre EXACTO al referenciarla.

---

## 2. Cómo referenciar una imagen

Usa **siempre rutas absolutas** que empiezan por `/` (NO uses `./` ni rutas relativas):

```md
<!-- Markdown -->
![Router](/images/router-azul-cisco.png)

<!-- HTML con tamaño -->
<img src="/images/switch-cisco.png" class="w-24 h-24" />

<!-- Dentro de un diagrama SVG -->
<image href="/images/firewall-cisco.png" x="100" y="50" width="64" height="64" />
```

### Iconos de nube

```md
<img src="/images_cloud/asw_images/AWS-Account_32.png" class="w-16" />
<img src="/images_cloud/google-cloud/Apigee-512-color.png" class="w-16" />
```

Los iconos de **Azure** están en subcarpetas cuyos nombres pueden contener **espacios**.
En una URL, cada espacio se escribe como `%20`:

```md
<img src="/images_cloud/azure_icons_svg/Nombre%20De%20Carpeta/icono.svg" class="w-16" />
```

> Consejo: si un icono de nube tiene un nombre incómodo, cópialo/renómbralo a `public/images/`
> con un nombre limpio (sin espacios) y referéncialo desde ahí.

---

## 3. Regla de oro: mayúsculas y minúsculas

Los nombres de archivo **distinguen mayúsculas de minúsculas** durante `npm run build`
(aunque en Windows funcionen en desarrollo). Copia el nombre EXACTO:

| ✅ Correcto | ❌ Falla en build |
|-------------|-------------------|
| `/images/LOCK-CISCO.png` | `/images/lock-cisco.png` |
| `/images/switch-cisco.png` | `/images/Switch-Cisco.png` |

Para ver el nombre exacto de un archivo:

```bash
# PowerShell
Get-ChildItem public/images -File | Select-String -Pattern "router"

# bash / mac / linux
ls public/images | grep -i router
```

---

## 4. Iconos vectoriales con Iconify (opcional, infinitos)

Además de los PNG, puedes usar **más de 200.000 iconos vectoriales** con `@iconify/vue`
(ya está en las dependencias):

```md
<script setup>
import { Icon } from '@iconify/vue'
</script>

<Icon icon="mdi:router-network" class="text-4xl text-sky-400" />
<Icon icon="logos:aws" class="text-4xl" />
<Icon icon="carbon:network-3" class="text-4xl text-emerald-400" />
```

Busca iconos en <https://icon-sets.iconify.design/>.

---

## 5. ¿Añadir más iconos?

1. Descarga el PNG/SVG desde cualquiera de estas webs.
2. Cópialo en `public/images/` (o en la subcarpeta de nube correspondiente).
3. Referéncialo con `/images/tu-nuevo-icono.png`.

### Bancos de iconos recomendados

| Fuente | URL |
|--------|-----|
| Flaticon — pack Networking | <https://www.flaticon.com/packs/networking-50> |
| Icons8 — Router | <https://icons8.com/icons/set/router> |
| Icons8 — Network Switch | <https://icons8.com/icons/set/network-switch> |
| Icons8 — Server | <https://icons8.com/icons/set/server> |
| Iconify (vectoriales) | <https://icon-sets.iconify.design/> |

> Comprueba siempre la licencia de cada icono antes de publicarlo.

---

## 6. Catálogo rápido de iconos de red incluidos

Algunos de los más usados (todos en `/images/`):

- **Routers**: `router-azul-cisco.png`, `router-with-firewall-cisco.png`, `ATM-ROUTER-CISCO-AZUL.png`, `content-service-router.png`
- **Switches**: `switch-cisco.png`, `cisco-nexus-9300-series.png`, `cisco-nexus-7000.png`
- **Seguridad**: `firewall-cisco.png`, `LOCK-CISCO.png`
- **Servidores**: `server-azul-cisco.png`, `file-server-azul-cisco.png`, `database-cisco.png`
- **Puntos de acceso / Wi-Fi**: `acces-point-cisco.png`, `3d-wifi.png`, `wireless-router-azul-cisco.png`
- **Terminales**: `computer.png`, `LAPTOP-AZUL-CISCO.png`, `phone-azul-cisco.png`, `printer-cisco.png`
- **Edificios / genéricos**: `building-cisco.png`, `blueprint.png`, `cable.png`

Para el listado completo, abre la carpeta `public/images/`.
