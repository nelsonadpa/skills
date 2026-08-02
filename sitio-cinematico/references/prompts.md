# Templates de prompts — rellenar {{placeholders}} antes de usar

Variables:
- `{{MARCA}}` — nombre del negocio (ej. "Super White")
- `{{RUBRO}}` — qué es (ej. "modern cosmetic dental clinic in Multiplaza, San Salvador")
- `{{OBJETO}}` — el objeto cinematográfico (ej. "a giant, perfectly polished, glossy white molar mounted on a reflective chrome implant screw base")
- `{{PERSONAJES}}` — quiénes trabajan la escena (ej. "miniature dental specialists in cobalt-blue medical uniforms with professional polishing drills")
- `{{COLOR_FONDO}}` — hex del fondo (ej. "#76B5DC sky blue")
- `{{PALETA}}` — colores permitidos (ej. "sky blue #76B5DC, deep blue accents, pure white, chrome silver")
- `{{PROHIBIDOS}}` — qué no puede aparecer (ej. "extra teeth, toothbrushes, braces, mouths, floating medical icons")

---

## 1. Escena desktop (16:9) — imagen, SIN texto

> Adjuntar la captura de referencia. Modelo fuerte (GPT Image 2 / Nano Banana Pro).

```
Create a photorealistic miniature scene for a premium {{RUBRO}} website background,
closely matching the style of the scene in the attached reference image (ignore all
text and interface elements in the reference — generate ONLY the scene, with no
text, no logos, no buttons, no UI of any kind).

The scene: {{OBJETO}}, standing against a soft {{COLOR_FONDO}} background.
{{PERSONAJES}} work on it — some standing ON TOP of the object, one working from a
miniature chrome scaffold platform with a ladder leaning against its side. Fine
polishing dust and subtle white sparkles rise from the contact points.

The object must look premium, pristine and realistic — never damaged, dirty or
artificial. The miniature people must be realistic and anatomically correct, with
correct hands and well-formed tools, and none of them cropped.

Composition: place the entire scene on the RIGHT side of the frame; leave
approximately 45% of the LEFT side completely empty — pure, quiet background —
because website text will be placed there in HTML. Soft floor reflection under
the base.

Palette: {{PALETA}}. No other colors.

Premium commercial art direction, soft studio lighting, realistic reflections,
precise shadows, subtle sparkling particles, ultra-clean surfaces, 8K quality,
16:9 aspect ratio.

Do not add: {{PROHIBIDOS}}, text of any kind, watermarks, distorted hands,
duplicated people or malformed tools.
```

---

## 2. Escena móvil (9:16) — recomposición, no recorte

> Adjuntar la escena desktop ganadora.

```
Recompose this exact miniature scene for a vertical 9:16 mobile website background.

Preserve the same {{OBJETO}}, the miniature people on top and on the scaffold with
its ladder, the {{COLOR_FONDO}} background, the lighting and the premium
photorealistic style.

Vertical composition: the upper 42% of the frame must be completely empty —
nothing but soft background — because the headline and buttons will be placed
there in HTML. Position the full scene in the lower half of the frame, slightly
toward the right, with breathing room around it. All miniature people must remain
visible and uncropped.

Do not simply crop the horizontal image — recompose it. Absolutely no text,
logos, buttons, cards or interface elements.

9:16 aspect ratio, 1080 × 1920, ultra-high detail, photorealistic commercial
lighting, 8K quality.
```

---

## 3. Animación (image-to-video)

> Primer frame = escena limpia. 10s/1080p ideal (Seedance 2.0 / Kling 3.0);
> 4s (Veo 3.1 Lite) también sirve. Si el modelo acepta video de referencia,
> adjuntarlo SOLO como referencia de ritmo.

```
Animate the first attached image. [If reference video attached: Use the attached
reference video only to understand the desired rhythm, subtle movement and
cinematic smoothness. Do not reproduce any text, logo, navigation or interface
visible in the reference video.]

Keep the camera completely locked: no camera movement, no zoom, no dolly, no pan,
no crop.

Create subtle, premium micro-animation: the miniature people gently and
continuously work on the object; their tools move with small, controlled,
realistic motions; very small white sparkling particles appear around the work
areas; light reflections travel slowly across the glossy surfaces; the base
produces subtle moving reflections; clothing and bodies have minimal natural
motion; the main object and its base remain completely stable; preserve the exact
composition, proportions, colors and lighting.

The animation must feel elegant, controlled and luxurious — never comedic or
chaotic.

Do not allow: people to disappear, multiply, teleport or change identity;
distorted hands or tools; the main object to deform, rotate, breathe or melt;
aggressive damage or pieces breaking away; sudden lighting changes; camera shake;
zoom; new objects; text, logos, buttons or interface elements.

Create a smooth seamless loop: the first and final frames should match as closely
as possible.

Photorealistic premium commercial, subtle motion, 10 seconds, 1080p, 16:9.
```

Para la versión móvil: mismo prompt con la escena 9:16 como primer frame y
"9:16, 1080×1920" al final.

---

## 4. (Opcional) Mockup de página completa — solo para VENDER el concepto

Si el cliente necesita VER el sitio imaginado antes de aprobar (con textos y
botones pintados), usar el prompt de escena + este bloque extra. Recordar: esta
imagen es para la presentación, NUNCA para el sitio real.

```
Present it as a full-screen website hero mockup: minimal top navigation with the
brand name "{{MARCA}}"; a large left-aligned three-line headline in white; a
white pill-shaped call-to-action button in the upper-right with a small
electric-lime arrow; a small white promotional card in the bottom-left corner.
Typeset all text cleanly. Desktop composition.
```
