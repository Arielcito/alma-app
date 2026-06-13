# ALMA — El cuidado que acompaña

Prototipo navegable de **ALMA**, una app móvil de cuidado y emergencias para
adultos mayores y sus familias. Demo fiel de producto dentro de un marco de
iPhone realista, con dos perspectivas conmutables: **Adherido** (la persona
cuidada) y **Familiar** (quien la cuida).

## Qué incluye

**Vista Adherido**
- Onboarding en 4 pasos (datos personales → médicos → contacto prioritario → guardado).
- Home con botón **SOS** (mantener pulsado → cuenta regresiva → "ayuda en camino").
- Signos vitales en vivo del ALMA Watch (pulso/ECG, presión, SpO₂, temperatura, pasos).
- QR médico, historia clínica con filtros, carga de documentos, ubicación y alertas.

**Vista Familiar / cuidador**
- Home "cuidando a Rosa" con estado, ubicación y vitales en vivo.
- Pantalla de emergencia activa, perfil médico de solo lectura e historial de avisos.

El conmutador **Ver como · Adherido / Familiar** vive fuera del marco del teléfono
(es un control de demo, no parte del producto), junto a un botón para reiniciar la demo.

## Stack

- HTML + CSS + JS estático. React vía Babel en el browser (sin build step).
- Runtime de Claude Design (`support.js`) que compila la plantilla `<x-dc>` y el
  componente importado `ios-frame.jsx`.
- Tipografía: Bricolage Grotesque + Hanken Grotesk. Paleta aqua/coral/arena.

## Cómo correrlo

Babel resuelve los `.jsx` por fetch, así que necesita servirse por http (no `file://`):

```bash
python3 -m http.server 8000
# abrir http://127.0.0.1:8000/index.html
```

En Vercel funciona directo: es estático puro, sin configuración.

## Páginas

- `index.html` — la app (demo principal).
- `brand-board.html` / `brand-board-print.html` — brand board de ALMA.
