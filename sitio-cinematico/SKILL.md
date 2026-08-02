---
name: sitio-cinematico
description: >
  Construye un sitio web premium con hero cinematográfico animado por IA usando la
  técnica "referencia → escena → animación → hero → resto del sitio" (método Viktor
  Oddy, probado con Super White ago-2026). Genérico: sirve para cualquier negocio,
  cualquier proveedor de imagen/video IA (Higgsfield, GPT Image 2, Nano Banana,
  Seedance, Veo, Kling) y deploy a Vercel. TRIGGER cuando el usuario pide "hacé un
  sitio como el de Super White", "sitio con hero de video", "replicá esta página
  para <marca>", o entrega una referencia visual (captura/video de un sitio que le
  gusta) + un logo para construir una homepage. NO para landing pages sin hero
  cinematográfico, ediciones a sitios existentes, ni piezas sueltas (una imagen,
  un video) sin sitio.
---

# Sitio Cinematográfico — de una referencia visual a un sitio publicado

Convierte UNA captura de un sitio que le gusta al cliente en SU sitio: escena IA
propia, video de fondo, hero réplica y secciones con datos 100% reales. Publicado
en Vercel en una sola sesión.

## La secuencia (no cambiar el orden)

```
0. Datos verdaderos → 1. Escena IA (desktop+móvil) → 2. Animación →
3. Hero solo → 4. Resto del sitio → 5. QA multi-resolución → 6. Deploy →
7. Dominio propio
```

La lección madre: **el texto del sitio nunca va dentro de la imagen**. La IA
genera solo la ESCENA (el objeto cinematográfico sobre fondo limpio); todo texto,
botón y tarjeta es HTML real encima. Por eso se salta el paso "mockup de página
completa" del tutorial original: se genera la escena directa y cada intento
cuesta la mitad.

## Paso 0 — La verdad del negocio (antes de generar nada)

Reunir y VERIFICAR contra fuentes (nunca inventar):
- **Identidad**: logo (pedirlo en PNG; si viene sobre fondo sólido, extraer a
  transparente — ver §Recetas), paleta (2-3 colores + 1 acento), nombre exacto.
- **Datos duros**: dirección, teléfonos, WhatsApp del sitio (preguntar CUÁL si hay
  varios — suele haber un buzón humano y un carril de automatización; va el
  humano), horarios, correo, redes REALES (verificar los handles: el directorio
  del centro comercial, la ficha de Google Maps o la bio de la pauta son fuentes;
  la memoria no).
- **Material real**: fotos de campañas ya publicadas (la cuenta publicitaria de
  Meta es una mina — vía MCP `ads_get_ad_images` con hashes → URLs), testimonios
  reales (encuestas internas sirven: publicar como nombre de pila + inicial),
  reseñas de Google (solo copiadas por el dueño desde su cuenta; los scrapers
  chocan con muros).
- **Regla de autenticidad (no negociable)**: cero reseñas inventadas, cero
  estadísticas inventadas, cero fotos de stock presentadas como pacientes/clientes
  propios, cero caras IA como personas reales. Si no hay material, la sección se
  diseña con placeholders MARCADOS que digan qué falta.

## Paso 1 — La escena (imagen, no página)

Usar los templates de `references/prompts.md` rellenando los `{{placeholders}}`.
Dos imágenes:

1. **Escena desktop 16:9**: el objeto cinematográfico a la DERECHA, ~45% izquierdo
   de fondo liso y callado (ahí irá el HTML). Adjuntar la captura de referencia
   con la instrucción explícita de ignorar su interfaz y NO generar texto alguno.
2. **Escena móvil 9:16**: recompuesta (nunca recortada): ~42% superior vacío,
   objeto en la mitad inferior. Se genera desde la escena desktop ganadora como
   referencia.

Reglas de selección entre variantes: manos y herramientas correctas (donde más
fallan los modelos), nadie cortado, el objeto impecable, MUCHO aire donde irá el
texto. Generar 4-6 variantes si el presupuesto lo permite; 1-2 si es plan free.

Modelos según presupuesto (costos Higgsfield medidos ago-2026, verificar con
`higgsfield generate cost <modelo>` antes de gastar):
| Calidad | Imagen | Video 10s | Créditos aprox. totales |
|---|---|---|---|
| Máxima | GPT Image 2 (7 cr) | Seedance 2.0 1080p (90 cr) | ~350-450 |
| Media | Nano Banana 2 (2 cr) | Kling 3.0 (20 cr) | ~60-100 |
| Free/mínima | Nano Banana 2 (2 cr) | Veo 3.1 Lite 4s (4 cr) | ~10 |

## Paso 2 — La animación

Image-to-video con la escena limpia como primer frame. El prompt (template en
`references/prompts.md`) exige: **cámara clavada** (sin zoom/pan/dolly),
micro-movimiento (los personajes trabajan, reflejos recorren superficies,
partículas sutiles), el objeto principal NUNCA se deforma, **loop**: primer y
último frame iguales. 10s/1080p ideal; 4s también funciona como fondo.

Verificar el video ANTES de montarlo: extraer 3 frames (inicio/medio/fin) con
ffmpeg y revisar que no haya texto, deformaciones ni cambios de identidad.
Presupuesto de peso: **< 8 MB** (idealmente < 2 MB; un 16:9 de 4s en 720p pesa
~1 MB).

Video móvil 9:16 aparte si hay créditos; si no, el móvil usa la imagen 9:16
estática y el hero ya lo contempla.

## Paso 3 — El hero solo (no construir nada más todavía)

Stack probado: Vite + React + TS + Tailwind v4 (`@tailwindcss/vite`) +
Framer Motion + Lucide. Un componente `Hero.tsx` con:

- `min-h-[100svh]`, fondo del color de la escena, `overflow-hidden`,
  esquina inferior derecha redondeada si la referencia la tiene.
- **Video de fondo**: `<video autoPlay muted playsInline loop poster=...>` solo
  en `md:` con `object-position` hacia el foco; en móvil `<img>` con la escena
  9:16. `useReducedMotion()` → poster en vez de video. Sin overlay oscuro.
- Nav con logo (el transparente), items, y CTA pill con el acento.
- Titular en N líneas con reveal escalonado; elemento de confianza SOLO con
  material real; tarjeta promocional con vigencia.
- CTA a WhatsApp: `https://wa.me/<código país+número>?text=<mensaje urlencoded>`.

Trampas ya pagadas (no repetirlas):
- La tarjeta promocional flotante **solo es `absolute` en `lg:`**; en pantallas
  medianas va en el flujo (a 1024×768 tapa los botones si no).
- Botón secundario outline blanco = ilegible sobre objetos claros en móvil →
  sólido en móvil, outline desde `sm:`.
- Reservar `lg:pb-32` en la columna de contenido para que la tarjeta absoluta no
  pise los CTAs en viewports bajos.

## Paso 4 — El resto del sitio

Secciones estándar: Tratamientos/Servicios (lista editorial, no grid de iconos) ·
Resultados (galería con material real, diseñada para CRECER desde 2-3 fotos) ·
Promoción vigente (con fecha de validez — regla de vigencia) · Testimonios
(reales, con fuente dicha en el sitio) · Ubicación y citas (mapa, horarios
REALES, formulario que abre WhatsApp con mensaje armado, FAQ) · Footer (datos
verificados + política de privacidad).

**Mapa: NUNCA iframe de Google Maps.** Con visitantes en Europa, el muro de
consentimiento de cookies hace frame-bust y secuestra la página entera.
Solución probada: screenshot del mapa → imagen estática + badge con el nombre +
link "Abrir en Google Maps" a la ficha real.

## Paso 5 — QA (obligatorio antes de publicar)

Con agent-browser, capturar y REVISAR VISUALMENTE en: 1440×900, 1366×768,
1024×768, 390×844, 360×800. Checklist:
- El objeto no queda detrás del texto; nadie de la escena queda cortado.
- El video no contiene texto/marcas de la referencia original.
- Poster carga sin video (conexión lenta y reduced-motion).
- WhatsApp abre el número correcto con el mensaje correcto.
- Cero estadísticas/reseñas inventadas en TODO el sitio.
- Video < 8 MB. Scroll: las secciones con `whileInView` disparan al entrar.

## Paso 6 — Deploy

`vercel deploy --prod --yes --name <proyecto>` (agregar `--scope` si el CLI lo
pide). Smoke-check con curl: home 200, video 200 con bytes completos, logo 200.
Captura visual del sitio LIVE antes de reportar. El redeploy con el mismo nombre
conserva la URL — los assets se mejoran después sin tocar código.

## Paso 7 — Dominio propio (lecciones pagadas con superwhite.dentist)

1. **Inventario ANTES de planear**: pedir/listar los registros DNS reales del
   dominio antes de escribir el plan. La realidad casi nunca coincide con lo
   asumido: puede haber DOS registros A en el ápice, un TXT de DMARC, un CNAME
   www→ápice, o un forwarding activo. El plan se escribe sobre el inventario,
   no sobre supuestos.
2. **Vercel — dos movimientos, no uno**: `vercel domains add <dominio>` (y
   `www.<dominio>`) agrega el dominio al proyecto, pero NO lo amarra al
   deployment: queda un 404 de Vercel hasta el siguiente
   `vercel deploy --prod`. La señal de éxito es la línea `Aliased: https://<dominio>`.
3. **Registros destino estándar Vercel**: `A @ → 76.76.21.21` (UNO solo) y
   `CNAME www → cname.vercel-dns.com`, TTL 600. Confirmar contra lo que pida el
   dashboard si difiere.
4. **GoDaddy — el forwarding bloquea los A**: si el dominio tiene "Domain
   Forwarding" activo, los registros A del ápice aparecen bloqueados ("applied
   by a product or service") y son DOS IPs del servicio de forwarding
   (15.197.x.x / 3.33.x.x). Hay que ELIMINAR el forwarding primero; al quitarlo
   los A se vuelven editables. Antes de matar un redirect, ver a dónde apunta y
   asegurarse de que el sitio nuevo enlace ese destino (ej. el linktree pasa al
   footer) — así no se pierde nada.
5. **La trampa del 404 fantasma en la verificación**: tras el cambio, la raíz
   puede seguir devolviendo un 404 plano ("HTTP Status: 404 (not found)") que
   NO es de Vercel — es el viejo servidor de forwarding servido desde caché DNS
   (el TTL viejo, típicamente 1h, sigue vivo en resolvers). Diagnóstico en dos
   comandos: `curl -sv https://<dominio> -o /dev/null 2>&1 | grep Trying`
   (muestra qué IP se está usando de verdad) y
   `curl --resolve <dominio>:443:76.76.21.21 https://<dominio>` (fuerza la IP
   nueva). Si forzado responde 200, TODO está bien: es solo propagación —
   esperar el TTL viejo, no "arreglar" nada.
6. **Registrar sin CLI/API**: si el acceso por CLI está bloqueado (2FA por SMS
   en otro país, permisos de solo-lectura), escribir el plan exacto en un
   archivo (respaldo → cambios → verificación) para que un humano o un agente
   con navegador lo ejecute en el panel web; exigirle el respaldo pegado como
   tabla ANTES de tocar y el "sí" explícito del dueño para cada reemplazo.
   No tocar jamás: NS, SOA, DMARC/TXT, MX ni registros de servicios vivos.

## Recetas rápidas (problemas ya resueltos)

- **Logo sobre fondo sólido → transparente**: PIL: alfa = qué tan blanco es cada
  pixel (`alpha = (lum-0.55)/0.45*255`), luego `img.crop(img.getbbox())` para
  quitar el aire (si no, se ve diminuto en el nav).
- **Recortes de caras para avatares**: recortar con PIL, armar hoja de contactos,
  MIRARLA, y ajustar coordenadas; nunca montar un recorte sin verlo.
- **Higgsfield CLI**: exige `workspace set` tras el login; en macOS no lee
  archivos del Desktop desde el sandbox (copiar al scratchpad primero); los
  screenshots de macOS llevan un espacio invisible U+202F en el nombre (usar
  glob `Screenshot*.png`, no el nombre tipeado).
- **Cuentas publicitarias Meta como banco de fotos**: `ads_get_ad_images` lista
  hashes; re-llamar con `hashes` + `fields:["url"]` para las URLs; bajar y armar
  hoja de contactos para separar lo de la marca de lo demás.
- **Fotos webp**: `PIL .save(..., 'WEBP', quality=82)`; poster ≤1920px,
  avatares ≤400px.
- **agent-browser con varios agentes en la máquina**: usar
  `AGENT_BROWSER_SESSION=<nombre>` para no chocar con otras sesiones.

## Entregable final al usuario

Reporte en lenguaje simple: URL viva, qué es real y qué es placeholder marcado,
qué falta y cómo se consigue (con responsable), y costo/créditos gastados vs.
qué compraría el siguiente nivel de calidad.
