---
layout: default
colorSchema: light
---

# 🏢 Caso Práctico: TecnoSoluciones S.L.

<div class="grid grid-cols-2 gap-4 mt-4">
  <div class="p-3 bg-blue-950 rounded-xl border border-blue-600 shadow-lg">
    <div class="flex items-center gap-2 mb-2"><img src="/images/building-cisco.png" class="w-8 h-8" /><h3 class="font-bold text-blue-200 text-lg">El Problema Actual</h3></div>
    <ul class="text-xs text-gray-300 space-y-1.5 ml-4 list-disc">
      <li>Empresa con una única <strong class="text-white">red plana</strong> para todos.</li>
      <li>Problemas por exceso de tráfico (<strong>broadcast</strong>).</li>
      <li>Deficiencias graves de <strong>seguridad</strong>.</li>
    </ul>
  </div>
  <div class="p-3 bg-emerald-950 rounded-xl border border-emerald-600 shadow-lg">
    <div class="flex items-center gap-2 mb-2"><img src="/images/icons8-wired-network-94.png" class="w-8 h-8" /><h3 class="font-bold text-emerald-200 text-lg">Objetivos de la Práctica</h3></div>
    <ul class="text-[11px] text-gray-300 space-y-1.5 ml-4 list-disc">
      <li>Segmentar red lógicamente usando <strong>VLANs</strong>.</li>
      <li>Implementar enlaces <strong>acceso</strong> y <strong>troncales</strong> (802.1Q).</li>
      <li>Enrutamiento Inter-VLAN (<strong>Router-on-a-stick</strong>).</li>
      <li>Reglas de seguridad para <strong>aislar</strong> Invitados.</li>
    </ul>
  </div>
</div>

<div class="mt-4">
  <svg width="100%" height="180" viewBox="0 0 800 180" class="bg-gray-900 rounded-xl border border-gray-700 shadow-inner">
    <!-- Problema: Red Plana (Izquierda) -->
    <rect x="20" y="20" width="340" height="140" fill="#450a0a" stroke="#ef4444" stroke-width="2" rx="8" stroke-dasharray="4"/>
    <text x="190" y="40" text-anchor="middle" class="text-xs fill-red-400 font-bold">Antes: Dominio de Broadcast Único = Caos y falta de seguridad</text>
    <image href="/images/switch-cisco.png" x="155" y="60" width="70" height="40"/>
    <path d="M 60 120 Q 190 80, 320 120" stroke="#fca5a5" stroke-width="2" fill="none"/>
    <image href="/images/computer.png" x="40" y="100" width="35" height="35"/>
    <image href="/images/server-azul-cisco.png" x="175" y="100" width="35" height="35"/>
    <image href="/images/wireless-router.png" x="305" y="100" width="35" height="35"/>
    <line x1="190" y1="110" x2="310" y2="110" stroke="#ef4444" stroke-width="2" marker-end="url(#arrow-red)"/>
    <line x1="310" y1="120" x2="60" y2="120" stroke="#ef4444" stroke-width="2" marker-end="url(#arrow-red)"/>
    <text x="190" y="145" text-anchor="middle" class="text-[9px] fill-red-300">Todos ven el tráfico de todos</text>
    <!-- Flecha Central -->
    <path d="M 380 90 L 420 90 L 410 80 M 420 90 L 410 100" stroke="#10b981" stroke-width="4" fill="none"/>
    <!-- Solución: Red Segmentada (Derecha) -->
    <rect x="440" y="20" width="340" height="140" fill="#022c22" stroke="#10b981" stroke-width="2" rx="8"/>
    <text x="610" y="40" text-anchor="middle" class="text-xs fill-green-400 font-bold">Ahora: Segmentación Lógica = Dominios Aislados (VLANs)</text>
    <image href="/images/switch-cisco.png" x="575" y="60" width="70" height="40"/>
    <path d="M 520 90 L 610 90 L 700 90" stroke="#d1d5db" stroke-width="2" stroke-dasharray="4,2"/>
    <rect x="465" y="95" width="80" height="45" fill="#1e3a8a" rx="4"/>
    <image href="/images/computer.png" x="485" y="100" width="35" height="35"/>
    <text x="505" y="145" text-anchor="middle" class="text-[9px] fill-blue-200 font-bold">VLAN 10 Admin</text>
    <rect x="565" y="95" width="80" height="45" fill="#581c87" rx="4"/>
    <image href="/images/server-azul-cisco.png" x="585" y="100" width="35" height="35"/>
    <text x="605" y="145" text-anchor="middle" class="text-[9px] fill-purple-200 font-bold">VLAN 30 Soport</text>
    <rect x="665" y="95" width="80" height="45" fill="#78350f" rx="4"/>
    <image href="/images/wireless-router.png" x="685" y="100" width="35" height="35"/>
    <text x="705" y="145" text-anchor="middle" class="text-[9px] fill-orange-200 font-bold">VLAN 40 Wi-Fi</text>
    <!-- Muros de fuego separando vlans -->
    <line x1="555" y1="95" x2="555" y2="135" stroke="#10b981" stroke-width="3"/>
    <line x1="655" y1="95" x2="655" y2="135" stroke="#10b981" stroke-width="3"/>
    <!-- Definición de flecha roja -->
    <defs>
      <marker id="arrow-red" markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto">
        <path d="M0,0 L0,6 L6,3 z" fill="#ef4444"/>
      </marker>
    </defs>
  </svg>
</div>

---
layout: default
---

# 🗺️ Topología y Requisitos

<div class="grid grid-cols-5 gap-3 mt-4">
  <div class="col-span-2 space-y-3">
    <div class="p-2 bg-slate-800 rounded-lg border border-slate-600">
      <h3 class="font-bold text-white text-sm mb-1 flex items-center gap-1"><img src="/images/folder.png" class="w-4 h-4" /> Asignación de VLANs</h3>
      <table class="w-full text-[10px]">
        <tr class="border-b border-gray-700"><td class="text-gray-400 font-bold py-1">VLAN</td><td class="text-gray-400 font-bold">Departamento</td><td class="text-gray-400 font-bold">Red (/24)</td></tr>
        <tr class="border-b border-gray-700/50"><td class="text-blue-400 font-mono font-bold">10</td><td class="text-gray-300">Administración</td><td class="text-gray-300 font-mono">192.168.10.0</td></tr>
        <tr class="border-b border-gray-700/50"><td class="text-green-400 font-mono font-bold">20</td><td class="text-gray-300">Ventas</td><td class="text-gray-300 font-mono">192.168.20.0</td></tr>
        <tr class="border-b border-gray-700/50"><td class="text-purple-400 font-mono font-bold">30</td><td class="text-gray-300">Soporte Técnico</td><td class="text-gray-300 font-mono">192.168.30.0</td></tr>
        <tr><td class="text-amber-400 font-mono font-bold">40</td><td class="text-gray-300">Invitados (Wi-Fi)</td><td class="text-gray-300 font-mono">192.168.40.0</td></tr>
      </table>
    </div>
    <div class="p-2 bg-slate-800 rounded-lg border border-slate-600">
      <h3 class="font-bold text-white text-sm mb-1 flex items-center gap-1"><img src="/images/cpu.png" class="w-4 h-4" /> Hardware</h3>
      <ul class="text-[10px] text-gray-300 space-y-1 ml-4 list-disc">
        <li><strong>Router ISP</strong>: Enrutador de servicios.</li>
        <li><strong>Switch-Core</strong>: 48 ptos. Aloja Admin y Soporte.</li>
        <li><strong>Switch-Piso1</strong>: 24 ptos. Aloja Ventas, Soporte, AP.</li>
      </ul>
    </div>
  </div>
  <div class="col-span-3">
    <svg width="100%" height="320" viewBox="0 0 500 320" class="bg-gray-900 rounded-xl border border-gray-700 shadow-inner">
      <path d="M 250 50 L 250 130" stroke="#f43f5e" stroke-width="3" stroke-dasharray="4,2"/>
      <rect x="220" y="80" width="60" height="15" fill="#1f2937" rx="3" stroke="#f43f5e" stroke-width="1"/>
      <text x="250" y="90" text-anchor="middle" class="text-[8px] fill-rose-300 font-bold">Trunk (802.1Q)</text>
      <path d="M 250 170 L 250 240" stroke="#f43f5e" stroke-width="3" stroke-dasharray="4,2"/>
      <rect x="220" y="195" width="60" height="15" fill="#1f2937" rx="3" stroke="#f43f5e" stroke-width="1"/>
      <text x="250" y="205" text-anchor="middle" class="text-[8px] fill-rose-300 font-bold">Trunk (802.1Q)</text>
      <image href="/images/router-azul-cisco.png" x="220" y="15" width="60" height="40"/>
      <text x="250" y="65" text-anchor="middle" class="text-[10px] fill-white font-bold">Router</text>
      <image href="/images/switch-cisco.png" x="215" y="130" width="70" height="45"/>
      <text x="250" y="185" text-anchor="middle" class="text-[10px] fill-white font-bold">Switch-Core</text>
      <image href="/images/switch-cisco.png" x="215" y="240" width="70" height="45"/>
      <text x="250" y="295" text-anchor="middle" class="text-[10px] fill-white font-bold">Switch-Piso1</text>
      <path d="M 120 150 Q 150 150, 215 150" stroke="#3b82f6" stroke-width="2"/>
      <image href="/images/computer.png" x="70" y="130" width="50" height="50"/>
      <rect x="65" y="180" width="60" height="12" fill="#1e3a8a" rx="2"/><text x="95" y="189" text-anchor="middle" class="text-[8px] fill-blue-200 font-bold">VLAN 10 Admin</text>
      <path d="M 380 150 Q 350 150, 285 150" stroke="#a855f7" stroke-width="2"/>
      <image href="/images/server-azul-cisco.png" x="380" y="130" width="50" height="50"/>
      <rect x="375" y="180" width="60" height="12" fill="#581c87" rx="2"/><text x="405" y="189" text-anchor="middle" class="text-[8px] fill-purple-200 font-bold">VLAN 30 Soporte</text>
      <path d="M 120 260 Q 150 260, 215 260" stroke="#22c55e" stroke-width="2"/>
      <image href="/images/computer.png" x="70" y="240" width="50" height="50"/>
      <rect x="65" y="290" width="60" height="12" fill="#14532d" rx="2"/><text x="95" y="299" text-anchor="middle" class="text-[8px] fill-green-200 font-bold">VLAN 20 Ventas</text>
      <path d="M 380 260 Q 350 260, 285 260" stroke="#fbbf24" stroke-width="2"/>
      <image href="/images/wireless-router-azul-cisco.png" x="380" y="240" width="50" height="50"/>
      <rect x="375" y="290" width="60" height="12" fill="#78350f" rx="2"/><text x="405" y="299" text-anchor="middle" class="text-[8px] fill-amber-200 font-bold">VLAN 40 Invitados</text>
      <text x="250" y="10" text-anchor="middle" class="text-[7px] fill-gray-500 italic">ISP / Internet</text>
    </svg>
  </div>
</div>

---
layout: two-cols
---

# 🛠️ Creación de VLANs y Puertos

<div class="space-y-3 mt-4">
  <div class="p-3 bg-blue-950 rounded-lg border-l-4 border-blue-500 shadow-md">
    <h3 class="font-bold text-blue-200 text-sm flex items-center gap-1"><img src="/images/switch-cisco.png" class="w-5 h-5" /> 1. Crear VLANs</h3>
    <p class="text-xs text-gray-300 mt-1">Primero creamos las VLANs (10, 20, 30 y 40) en la base de datos de cada Switch y les asignamos un nombre descriptivo.</p>
  </div>
  <div class="p-3 bg-emerald-950 rounded-lg border-l-4 border-emerald-500 shadow-md">
    <h3 class="font-bold text-emerald-200 text-sm flex items-center gap-1"><img src="/images/ethernet.png" class="w-5 h-5" /> 2. Asignar Puertos de Acceso</h3>
    <p class="text-xs text-gray-300 mt-1">Definir los puertos de conexión de PCs o APs en "modo acceso" y asignarlos a la VLAN adecuada de cada departamento.</p>
  </div>
</div>

::right::

<div class="mt-4 ml-4">
  <div class="mockup-code bg-gray-900 text-green-400 text-sm rounded-xl border border-gray-700 shadow-lg">
    <div class="flex gap-2 p-2 bg-gray-800 border-b border-gray-700"><div class="w-3 h-3 rounded-full bg-red-500"></div><div class="w-3 h-3 rounded-full bg-yellow-500"></div><div class="w-3 h-3 rounded-full bg-green-500"></div><span class="ml-2 text-xs text-gray-400">Switch-Core Config</span></div>
    <div class="p-4 font-mono space-y-1.5 text-[10px]">
      <div class="text-gray-500 italic">!-- Creación de VLANs</div>
      <div><span class="text-gray-400">Switch-Core(config)# </span>vlan 10</div>
      <div><span class="text-gray-400">Switch-Core(config-vlan)# </span>name Administracion</div>
      <div><span class="text-gray-400">Switch-Core(config-vlan)# </span>vlan 30</div>
      <div><span class="text-gray-400">Switch-Core(config-vlan)# </span>name Soporte</div>
      <div><span class="text-gray-400">Switch-Core(config-vlan)# </span>exit</div>
      <div class="text-gray-500 italic mt-3">!-- Asignación de puerto (Admin: FastEthernet0/1 a 0/25)</div>
      <div><span class="text-gray-400">Switch-Core(config)# </span>interface range fa0/1-25</div>
      <div><span class="text-gray-400">Switch-Core(config-if-range)# </span>switchport mode access</div>
      <div><span class="text-gray-400">Switch-Core(config-if-range)# </span>switchport access vlan 10</div>
      <div><span class="text-gray-400">Switch-Core(config-if-range)# </span>exit</div>
    </div>
  </div>
</div>

---
layout: two-cols
---

# 🔗 Configuración de Trunks (802.1Q)

<div class="space-y-3 mt-4">
  <div class="p-3 bg-purple-950 rounded-lg border-l-4 border-purple-500 shadow-md">
    <h3 class="font-bold text-purple-200 text-sm flex items-center gap-1"><img src="/images/cable.png" class="w-5 h-5"/> Enlaces Troncales</h3>
    <p class="text-[11px] text-gray-300 mt-1">Los enlaces troncales transportan el tráfico de <strong>múltiples VLANs</strong> añadiendo una etiqueta (Tag) a las tramas según el estándar IEEE 802.1Q.</p>
  </div>
  <svg width="100%" height="150" viewBox="0 0 250 150" class="bg-gray-900 rounded-lg border border-gray-700 mt-2">
    <rect x="15" y="40" width="100" height="40" fill="#1e293b" rx="4" stroke="#475569" stroke-width="2"/>
    <text x="65" y="65" text-anchor="middle" class="text-[10px] fill-white font-bold">Switch-Core</text>
    <rect x="135" y="40" width="100" height="40" fill="#1e293b" rx="4" stroke="#475569" stroke-width="2"/>
    <text x="185" y="65" text-anchor="middle" class="text-[10px] fill-white font-bold">Switch-Piso1</text>
    <path d="M 65 80 L 65 110 L 185 110 L 185 80" stroke="#f43f5e" stroke-width="4" stroke-dasharray="4,2" fill="none"/>
    <rect x="95" y="95" width="60" height="15" fill="#e11d48" rx="2"/><text x="125" y="105" text-anchor="middle" class="text-[8px] fill-white font-bold">TRUNK 802.1Q</text>
    <circle cx="95" cy="110" r="5" fill="#3b82f6"/><text x="95" y="122" text-anchor="middle" class="text-[6px] fill-blue-300">V10</text>
    <circle cx="125" cy="110" r="5" fill="#22c55e"/><text x="125" y="122" text-anchor="middle" class="text-[6px] fill-green-300">V20</text>
    <circle cx="155" cy="110" r="5" fill="#a855f7"/><text x="155" y="122" text-anchor="middle" class="text-[6px] fill-purple-300">V30</text>
  </svg>
</div>

::right::

<div class="mt-4 ml-4">
  <div class="mockup-code bg-gray-900 text-green-400 text-sm rounded-xl border border-gray-700 shadow-lg">
    <div class="flex gap-2 p-2 bg-gray-800 border-b border-gray-700"><div class="w-3 h-3 rounded-full bg-red-500"></div><div class="w-3 h-3 rounded-full bg-yellow-500"></div><div class="w-3 h-3 rounded-full bg-green-500"></div><span class="ml-2 text-xs text-gray-400">Switch-Core GigabitEthernet0/1</span></div>
    <div class="p-4 font-mono space-y-1.5 text-[10px]">
      <div class="text-gray-500 italic">!-- Interfaz que conecta hacia Switch-Piso1</div>
      <div><span class="text-gray-400">Switch-Core(config)# </span>interface gi0/1</div>
      <div class="text-gray-500 italic mt-3">!-- Configuración del protocolo dot1q (si el switch lo requiere)</div>
      <div><span class="text-gray-400">Switch-Core(config-if)# </span>switchport trunk encapsulation dot1q</div>
      <div class="text-gray-500 italic mt-3">!-- Establecer el modo del puerto a troncal</div>
      <div><span class="text-gray-400">Switch-Core(config-if)# </span>switchport mode trunk</div>
      <div class="text-gray-500 italic mt-3">!-- Permitir el paso de las VLANs</div>
      <div><span class="text-gray-400">Switch-Core(config-if)# </span>switchport trunk allowed vlan 10,20,30,40</div>
    </div>
  </div>
</div>

---
layout: two-cols
---

# 🔀 Enrutamiento Inter-VLAN

<div class="space-y-3 mt-4">
  <div class="p-3 bg-blue-950 rounded-lg border-l-4 border-blue-500 shadow-md">
    <h3 class="font-bold text-blue-200 text-sm flex items-center gap-1"><img src="/images/virtual-router-cisco.png" class="w-5 h-5" /> Router-on-a-stick</h3>
    <p class="text-xs text-gray-300 mt-1">Permite la comunicación entre distintas VLANs utilizando una única interfaz física dividida en <strong>subinterfaces lógicas</strong>.</p>
  </div>
  <svg width="100%" height="220" viewBox="0 0 350 220" class="bg-gray-900 rounded-lg border border-gray-700 mt-2">
    <!-- Enlace Troncal y Router -->
    <path d="M 175 60 L 175 110" stroke="#f43f5e" stroke-width="4" stroke-dasharray="4,2"/>
    <rect x="145" y="75" width="60" height="15" fill="#e11d48" rx="2"/>
    <text x="175" y="85" text-anchor="middle" class="text-[8px] fill-white font-bold">Trunk G0/0</text>
    <!-- Router ISP -->
    <image href="/images/router-azul-cisco.png" x="150" y="10" width="50" height="35"/>
    <text x="175" y="55" text-anchor="middle" class="text-[10px] fill-white font-bold">Router ISP</text>
    <!-- Subinterfaces representation (flechas lógicas) -->
    <path d="M 160 55 Q 100 80, 70 140" stroke="#3b82f6" stroke-width="2" fill="none" stroke-dasharray="2,2"/>
    <text x="90" y="100" text-anchor="middle" class="text-[8px] fill-blue-300 font-bold">G0/0.10</text>
    <path d="M 190 55 Q 250 80, 280 140" stroke="#78350f" stroke-width="2" fill="none" stroke-dasharray="2,2"/>
    <text x="260" y="100" text-anchor="middle" class="text-[8px] fill-orange-300 font-bold">G0/0.40</text>
    <!-- Switch-Core -->
    <image href="/images/switch-cisco.png" x="150" y="110" width="50" height="35"/>
    <text x="175" y="155" text-anchor="middle" class="text-[10px] fill-gray-400 font-bold">Switch-Core</text>
    <!-- Enlaces de acceso a equipos finales -->
    <path d="M 145 130 L 70 160" stroke="#3b82f6" stroke-width="2"/>
    <path d="M 205 130 L 280 160" stroke="#78350f" stroke-width="2"/>
    <!-- Dispositivos Finales -->
    <image href="/images/computer.png" x="45" y="150" width="30" height="30"/>
    <rect x="35" y="185" width="50" height="12" fill="#1e3a8a" rx="2"/>
    <text x="60" y="194" text-anchor="middle" class="text-[7px] fill-blue-200 font-bold">VLAN 10 Admin</text>
    <!-- AP Invitados -->
    <image href="/images/wireless-router-azul-cisco.png" x="265" y="150" width="30" height="30"/>
    <rect x="255" y="185" width="50" height="12" fill="#78350f" rx="2"/>
    <text x="280" y="194" text-anchor="middle" class="text-[7px] fill-orange-200 font-bold">VLAN 40 WLAN</text>
  </svg>
</div>

::right::

<div class="mt-4 ml-4">
  <div class="mockup-code bg-gray-900 text-green-400 text-sm rounded-xl border border-gray-700 shadow-lg">
    <div class="flex gap-2 p-2 bg-gray-800 border-b border-gray-700"><div class="w-3 h-3 rounded-full bg-red-500"></div><div class="w-3 h-3 rounded-full bg-yellow-500"></div><div class="w-3 h-3 rounded-full bg-green-500"></div><span class="ml-2 text-xs text-gray-400">Router Config</span></div>
    <div class="p-4 font-mono space-y-1.5 text-[9px]">
      <div class="text-gray-500 italic">!-- Activar interfaz física</div>
      <div><span class="text-gray-400">Router(config)# </span>interface g0/0</div>
      <div><span class="text-gray-400">Router(config-if)# </span>no shutdown</div>
      <div class="text-gray-500 italic mt-2">!-- Crear subinterfaz VLAN 10</div>
      <div><span class="text-gray-400">Router(config)# </span>interface g0/0.10</div>
      <div><span class="text-gray-400">Router(config-subif)# </span>encapsulation dot1Q 10</div>
      <div><span class="text-gray-400">Router(config-subif)# </span>ip address 192.168.10.1 255.255.255.0</div>
      <div class="text-gray-500 italic mt-2">!-- Crear subinterfaz VLAN 40 (Invitados)</div>
      <div><span class="text-gray-400">Router(config)# </span>interface g0/0.40</div>
      <div><span class="text-gray-400">Router(config-subif)# </span>encapsulation dot1Q 40</div>
      <div><span class="text-gray-400">Router(config-subif)# </span>ip address 192.168.40.1 255.255.255.0</div>
    </div>
  </div>
</div>

---
layout: two-cols
---

# 🛡️ Seguridad y Aislamiento (ACL)

<div class="space-y-3 mt-4">
  <div class="p-3 bg-red-950 rounded-lg border-l-4 border-red-500 shadow-md">
    <h3 class="font-bold text-red-200 text-sm flex items-center gap-1"><img src="/images/firewall-cisco.png" class="w-5 h-5" /> Política de Invitados</h3>
    <p class="text-xs text-gray-300 mt-1">La VLAN 40 (Invitados) <strong>NO</strong> debe comunicarse con las redes internas (10, 20, 30), pero sí debe tener acceso a Internet.</p>
  </div>
  <svg width="100%" height="220" viewBox="0 0 350 220" class="bg-gray-900 rounded-lg border border-gray-700 mt-2">
    <!-- Router/FW in center -->
    <image href="/images/router-with-firewall-cisco.png" x="150" y="80" width="50" height="40"/>
    <rect x="145" y="125" width="60" height="12" fill="#b91c1c" rx="2"/>
    <text x="175" y="133" text-anchor="middle" class="text-[7px] fill-white font-bold">Router (ACL 100)</text>
    <!-- Internet -->
    <image href="/images/nube-cisco.png" x="150" y="10" width="50" height="35"/>
    <path d="M 175 45 L 175 80" stroke="#10b981" stroke-width="3"/>
    <text x="195" y="65" text-anchor="middle" class="text-[8px] fill-emerald-300 font-bold">Permit</text>
    <!-- Guest Network (VLAN 40) -->
    <image href="/images/computer.png" x="30" y="150" width="35" height="35"/>
    <rect x="20" y="190" width="60" height="15" fill="#78350f" rx="3"/>
    <text x="50" y="200" text-anchor="middle" class="text-[8px] fill-orange-200 font-bold">VLAN 40</text>
    <!-- Path from Guest to Router -->
    <path d="M 65 165 L 145 110" stroke="#10b981" stroke-width="2"/>
    <text x="100" y="130" text-anchor="middle" class="text-[8px] fill-emerald-300 font-bold">Inbound</text>
    <!-- Internal Networks (VLAN 10, 20, 30) -->
    <image href="/images/server-azul-cisco.png" x="280" y="130" width="35" height="35"/>
    <image href="/images/computer.png" x="280" y="170" width="35" height="35"/>
    <rect x="260" y="210" width="80" height="15" fill="#1e3a8a" rx="3"/>
    <text x="300" y="220" text-anchor="middle" class="text-[7px] fill-blue-200 font-bold">VLANs Internas</text>
    <!-- Path from Router to Internals (BLOCKED) -->
    <path d="M 205 110 L 275 145" stroke="#ef4444" stroke-width="3" stroke-dasharray="4,2"/>
    <image href="/images/minus.png" x="230" y="115" width="20" height="20"/>
    <text x="240" y="145" text-anchor="middle" class="text-[8px] fill-red-400 font-bold">Deny</text>
  </svg>
</div>

::right::

<div class="mt-4 ml-4">
  <div class="mockup-code bg-gray-900 text-green-400 text-sm rounded-xl border border-gray-700 shadow-lg">
    <div class="flex gap-2 p-2 bg-gray-800 border-b border-gray-700"><div class="w-3 h-3 rounded-full bg-red-500"></div><div class="w-3 h-3 rounded-full bg-yellow-500"></div><div class="w-3 h-3 rounded-full bg-green-500"></div><span class="ml-2 text-xs text-gray-400">ACL Config</span></div>
    <div class="p-4 font-mono space-y-1.5 text-[8px]">
      <div class="text-gray-500 italic">!-- Lista de Control de Acceso (ACL 100)</div>
      <div><span class="text-gray-400">Router(config)# </span>access-list 100 deny ip 192.168.40.0 0.0.0.255 192.168.10.0 0.0.0.255</div>
      <div><span class="text-gray-400">Router(config)# </span>access-list 100 deny ip 192.168.40.0 0.0.0.255 192.168.20.0 0.0.0.255</div>
      <div><span class="text-gray-400">Router(config)# </span>access-list 100 deny ip 192.168.40.0 0.0.0.255 192.168.30.0 0.0.0.255</div>
      <div class="text-gray-500 italic mt-2">!-- Permitir el resto del tráfico (Internet)</div>
      <div><span class="text-gray-400">Router(config)# </span>access-list 100 permit ip any any</div>
      <div class="text-gray-500 italic mt-2">!-- Aplicar ACL en la subinterfaz de Invitados (Inbound)</div>
      <div><span class="text-gray-400">Router(config)# </span>interface g0/0.40</div>
      <div><span class="text-gray-400">Router(config-subif)# </span>ip access-group 100 in</div>
    </div>
  </div>
</div>

---
layout: default
---

# 🕵️ Verificación y Pruebas
<div class="text-sm text-gray-400 -mt-4 mb-2">Comprobando la configuración de la red</div>

<div class="grid grid-cols-2 gap-4 -mt-2 items-start">

<div>
  <h3 class="font-bold text-blue-300 text-sm">💻 1. Pruebas de Conectividad (Ping)</h3>
  <div class="mockup-code bg-gray-900 text-green-400 text-sm rounded-xl border border-gray-700 shadow-lg mt-1">
    <div class="flex gap-2 p-2 bg-gray-800 border-b border-gray-700"><div class="w-3 h-3 rounded-full bg-red-500"></div><div class="w-3 h-3 rounded-full bg-yellow-500"></div><div class="w-3 h-3 rounded-full bg-green-500"></div><span class="ml-2 text-xs text-gray-400">PC-VLAN10 (192.168.10.10)</span></div>
    <div class="p-3 font-mono space-y-1.5 text-[8px]">
      <div class="text-gray-500 italic">!-- Ping a su Puerta de Enlace (éxito)</div>
      <div><span class="text-gray-400">C:\> </span>ping 192.168.10.1</div>
      <div><span class="text-white">Respuesta desde 192.168.10.1: bytes=32 tiempo&#60;1m TTL=255</span></div>
      <div class="text-gray-500 italic mt-2">!-- Ping a PC en VLAN 20 (Inter-VLAN routing)</div>
      <div><span class="text-gray-400">C:\> </span>ping 192.168.20.10</div>
      <div><span class="text-white">Respuesta desde 192.168.20.10: bytes=32 tiempo=2ms TTL=127</span></div>
      <div class="text-gray-500 italic mt-2">!-- Desde VLAN 40 (Invitados) a VLAN 10 (ACL)</div>
      <div><span class="text-gray-400">C:\> </span>ping 192.168.10.10 <span class="text-red-400 italic"># (PC-Invitado)</span></div>
      <div><span class="text-red-400">Host de destino inaccesible.</span></div>
    </div>
  </div>
</div>

<div>
  <h3 class="font-bold text-emerald-300 text-sm">⚙️ 2. Diagnóstico en CLI</h3>
  <div class="mockup-code bg-gray-900 text-green-400 text-sm rounded-xl border border-gray-700 shadow-lg mt-1">
    <div class="flex gap-2 p-2 bg-gray-800 border-b border-gray-700"><div class="w-3 h-3 rounded-full bg-red-500"></div><div class="w-3 h-3 rounded-full bg-yellow-500"></div><div class="w-3 h-3 rounded-full bg-green-500"></div><span class="ml-2 text-xs text-gray-400">Verificaciones en Switch y Router</span></div>
    <div class="p-2 font-mono space-y-1 text-[7.5px] overflow-hidden">
      <div class="text-gray-500 italic">!-- Verificar VLANs (Switch-Core)</div>
      <div><span class="text-gray-400">Switch-Core# </span>show vlan brief</div>
      <div class="text-indigo-300">10   ADMINISTRACION   active    Fa0/1-25</div>
      <div class="text-indigo-300">30   SOPORTE          active    Fa0/26-30</div>
      <div class="text-gray-500 italic mt-1.5">!-- Verificar troncales (Switch-Core)</div>
      <div><span class="text-gray-400">Switch-Core# </span>show interfaces trunk</div>
      <div class="text-indigo-300">Port   Mode       Encapsulation  Status   Native vlan</div>
      <div class="text-indigo-300">Gi0/1  on         802.1q         trunking 1</div>
      <div class="text-indigo-300">Gi0/2  on         802.1q         trunking 1</div>
      <div class="text-gray-500 italic mt-1.5">!-- Verificar rutas (Router)</div>
      <div><span class="text-gray-400">Router# </span>show ip route</div>
      <div class="text-indigo-300">C 192.168.10.0/24 is directly connected, G0/0.10</div>
      <div class="text-indigo-300">C 192.168.20.0/24 is directly connected, G0/0.20</div>
      <div class="text-indigo-300">C 192.168.30.0/24 is directly connected, G0/0.30</div>
      <div class="text-indigo-300">C 192.168.40.0/24 is directly connected, G0/0.40</div>
    </div>
  </div>
</div>

</div>

---
layout: default
---

<div class="text-sm font-bold text-gray-300 mb-2">📄 Anexo 1: Archivos de Configuración (Core y Router)</div>
<div class="grid grid-cols-2 gap-4">
<div>
  <div class="text-xs text-blue-300 mb-1">Switch-Core</div>
  <div class="mockup-code bg-gray-900 text-gray-400 text-[9.5px] leading-[1.3] rounded-md border border-gray-700 shadow-lg p-3 font-mono">
<pre><code>hostname Switch-Core
vlan 10
 name Administracion
vlan 30
 name Soporte
interface range FastEthernet0/1 - 25
 switchport mode access
 switchport access vlan 10
interface range FastEthernet0/26 - 30
 switchport mode access
 switchport access vlan 30
interface GigabitEthernet0/1
 description TRUNK HACIA SWITCH-PISO1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40
interface GigabitEthernet0/2
 description TRUNK HACIA ROUTER
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40
end</code></pre>
  </div>
</div>
<div>
  <div class="text-xs text-blue-300 mb-1">Router ISP</div>
  <div class="mockup-code bg-gray-900 text-gray-400 text-[9.5px] leading-[1.3] rounded-md border border-gray-700 shadow-lg p-3 font-mono">
<pre><code>hostname Router
interface GigabitEthernet0/0
 no ip address
 no shutdown
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
interface GigabitEthernet0/0.40
 encapsulation dot1Q 40
 ip address 192.168.40.1 255.255.255.0
 ip access-group 100 in
access-list 100 deny ip 192.168.40.0 0.0.0.255 192.168.10.0 0.0.0.255
access-list 100 deny ip 192.168.40.0 0.0.0.255 192.168.20.0 0.0.0.255
access-list 100 deny ip 192.168.40.0 0.0.0.255 192.168.30.0 0.0.0.255
access-list 100 permit ip any any
end</code></pre>
  </div>
</div>
</div>

---
layout: default
---

<div class="text-sm font-bold text-gray-300 mb-2">📄 Anexo 2: Archivos de Configuración (Acceso)</div>
<div class="grid grid-cols-2 gap-4">
<div>
  <div class="text-xs text-blue-300 mb-1">Switch-Piso1</div>
  <div class="mockup-code bg-gray-900 text-gray-400 text-[9.5px] leading-[1.3] rounded-md border border-gray-700 shadow-lg p-3 font-mono">
<pre><code>hostname Switch-Piso1
vlan 10
 name Administracion
vlan 20
 name Ventas
vlan 30
 name Soporte
vlan 40
 name Invitados
interface range FastEthernet0/1 - 10
 switchport mode access
 switchport access vlan 20
interface range FastEthernet0/11 - 15
 switchport mode access
 switchport access vlan 30
interface FastEthernet0/24
 description CONEXION AP INVITADOS
 switchport mode access
 switchport access vlan 40
interface GigabitEthernet0/1
 description TRUNK HACIA SWITCH-CORE
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40
end</code></pre>
  </div>
</div>
<div>
  <div class="flex flex-col items-center justify-center h-full bg-emerald-50 rounded-xl border-2 border-emerald-400 p-3 shadow-xl">
    <h3 class="text-lg font-bold text-emerald-700 mb-0">🎉 Práctica Completada</h3>
    <p class="text-xs text-gray-600 mb-2">Realizado por: <span class="font-bold text-gray-900">Jose Alberto Trujillo Plaza</span></p>
    <svg width="100%" height="260" viewBox="0 0 300 260" class="drop-shadow">
      <rect x="0" y="0" width="300" height="260" fill="#f0fdf4" rx="8"/>
      <rect x="110" y="8" width="80" height="28" rx="5" fill="#1e3a8a" stroke="#3b82f6" stroke-width="2"/>
      <text x="150" y="26" text-anchor="middle" class="text-[10px] fill-white font-bold">Router ISP</text>
      <line x1="150" y1="36" x2="150" y2="55" stroke="#6b7280" stroke-width="2" stroke-dasharray="3,2"/>
      <rect x="100" y="55" width="100" height="28" rx="5" fill="#064e3b" stroke="#10b981" stroke-width="2"/>
      <text x="150" y="73" text-anchor="middle" class="text-[10px] fill-white font-bold">Switch-Core</text>
      <line x1="150" y1="83" x2="150" y2="100" stroke="#dc2626" stroke-width="2" stroke-dasharray="3,2"/>
      <text x="180" y="95" text-anchor="middle" class="text-[7px] fill-red-600 font-bold">Trunk 802.1Q</text>
      <rect x="100" y="100" width="100" height="28" rx="5" fill="#064e3b" stroke="#10b981" stroke-width="2"/>
      <text x="150" y="118" text-anchor="middle" class="text-[10px] fill-white font-bold">Switch-Piso1</text>
      <line x1="100" y1="114" x2="45" y2="145" stroke="#3b82f6" stroke-width="1.5"/>
      <line x1="130" y1="128" x2="100" y2="155" stroke="#22c55e" stroke-width="1.5"/>
      <line x1="170" y1="128" x2="200" y2="155" stroke="#a855f7" stroke-width="1.5"/>
      <line x1="200" y1="114" x2="255" y2="145" stroke="#f59e0b" stroke-width="1.5"/>
      <rect x="15" y="145" width="60" height="50" rx="6" fill="#dbeafe" stroke="#3b82f6" stroke-width="1.5"/>
      <text x="45" y="160" text-anchor="middle" class="text-[8px] fill-blue-800 font-bold">VLAN 10</text>
      <text x="45" y="170" text-anchor="middle" class="text-[7px] fill-blue-700">Administración</text>
      <text x="45" y="182" text-anchor="middle" class="text-[6.5px] fill-gray-600 font-mono">192.168.10.0/24</text>
      <text x="45" y="192" text-anchor="middle" class="text-[6px] fill-gray-500">GW: .1</text>
      <rect x="80" y="155" width="60" height="50" rx="6" fill="#dcfce7" stroke="#22c55e" stroke-width="1.5"/>
      <text x="110" y="170" text-anchor="middle" class="text-[8px] fill-green-800 font-bold">VLAN 20</text>
      <text x="110" y="180" text-anchor="middle" class="text-[7px] fill-green-700">Ventas</text>
      <text x="110" y="192" text-anchor="middle" class="text-[6.5px] fill-gray-600 font-mono">192.168.20.0/24</text>
      <text x="110" y="202" text-anchor="middle" class="text-[6px] fill-gray-500">GW: .1</text>
      <rect x="160" y="155" width="60" height="50" rx="6" fill="#f3e8ff" stroke="#a855f7" stroke-width="1.5"/>
      <text x="190" y="170" text-anchor="middle" class="text-[8px] fill-purple-800 font-bold">VLAN 30</text>
      <text x="190" y="180" text-anchor="middle" class="text-[7px] fill-purple-700">Soporte</text>
      <text x="190" y="192" text-anchor="middle" class="text-[6.5px] fill-gray-600 font-mono">192.168.30.0/24</text>
      <text x="190" y="202" text-anchor="middle" class="text-[6px] fill-gray-500">GW: .1</text>
      <rect x="225" y="145" width="60" height="50" rx="6" fill="#fef3c7" stroke="#f59e0b" stroke-width="1.5"/>
      <text x="255" y="160" text-anchor="middle" class="text-[8px] fill-amber-800 font-bold">VLAN 40</text>
      <text x="255" y="170" text-anchor="middle" class="text-[7px] fill-amber-700">Invitados</text>
      <text x="255" y="182" text-anchor="middle" class="text-[6.5px] fill-gray-600 font-mono">192.168.40.0/24</text>
      <text x="255" y="192" text-anchor="middle" class="text-[6px] fill-gray-500">GW: .1</text>
      <rect x="40" y="215" width="220" height="35" rx="8" fill="#065f46" stroke="#10b981" stroke-width="2"/>
      <text x="150" y="230" text-anchor="middle" class="text-[8px] fill-white font-bold">✅ Segmentación + Trunking + Inter-VLAN + ACL</text>
      <text x="150" y="243" text-anchor="middle" class="text-[7px] fill-emerald-200">Red segura y organizada por departamentos</text>
    </svg>
  </div>
</div>
</div>
