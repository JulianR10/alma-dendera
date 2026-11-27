# Alma Dendera — AGENTS

Única fuente de verdad. Fusiona base universal + específico del proyecto. Si hay conflicto, manda lo específico.

## Filosofía

Código senior, simple, mantenible. Sin parches (`!important`/`any`/`setTimeout` para esperar). Claridad > cleverness. No dar por terminado sin verificar que nada se rompió.

## Stack

Astro SSG, GSAP v3 + ScrollTrigger, Lenis (smooth scroll), TypeScript strict. `lint`/`format`/`build` deben pasar limpios. `tsc --noEmit` sin errores.

## Convenciones código

| Área             | Regla                                                                                                                                                                                                                                                                                                                      |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Separación**   | `.astro` solo HTML + `data-animate`. Lógica en `src/lib/*.ts`. `<script>` solo importa e inicializa.                                                                                                                                                                                                                       |
| **Animaciones**  | `data-animate="nombre"` — nunca ID/clase. `define(nombre, fn)` en `registry.ts`, `init()` después. `(el)=>gsap.fromTo(el,…)`                                                                                                                                                                                               |
| **Canvas/Audio** | `src/lib/canvas/` → `init(canvas)` · `src/lib/audio/` → clase con IDs por constructor                                                                                                                                                                                                                                      |
| **TS**           | Strict, sin `any` ni `{}`                                                                                                                                                                                                                                                                                                  |
| **HTML/CSS**     | Sin `!important` ni `style=""` (salvo var CSS runtime). Semántico (`nav/main/section/button`). Kebab para clases/IDs/data, Pascal para `.astro`. Sin anidado >3 niveles. Mobile-first, corte único: mobile `max-width: 767px` / desktop `min-width: 768px` (CSS, `matchMedia` y `sizes`; un var CSS no sirve en `@media`). |
| **JS**           | Mínimo indispensable (evaluar `<details>`, `:has()`, validación nativa antes). Islands estricto `client:load/visible/idle`, nunca global. Sin código muerto/`console.log`/`TODO` sin explicar. Nombres en inglés descriptivos. Comentarios solo si no es obvio.                                                            |
| **Componentes**  | Responsabilidad única, props tipadas. Si se repite 2× → componente. No "todo terreno" con 15 props.                                                                                                                                                                                                                        |

## Estructura

```
public/audio/ambiente.mp3
src/components/ Preloader, Hero, Sessions, SessionDialog, BenefitChips, EnLaSala, SobreMi, QuoteBand, Contacto, Footer, WhatsAppFloat, Incense, MusicToggle, ResonanceColumn
src/images/ logo.webp, magaEscritorio.webp, magaMobile.webp, fondoSoundhealing.webp, fondoReiki.webp, silueta.webp, siluetaSentada.mp4 (+Poster.webp), instrumentos.webp, sound.webp, magaEncuentros.webp
src/lib/animations/registry, preloader, titleReveal, hero, heroSessions, about, aboutRipplesCursor, room, sessions, quote, contact, resonance, reducedMotion, srText | ui/sessionDialog, cursor, microInteractions | audio/controller | canvas/incense | scroll/smooth + spotlight, navigation, site
src/pages/index.astro · src/styles/global.css + tokens/base/preloader/cursor/hero/session-dialog/sobre-mi/sessions/quote-band/en-la-sala/contacto/footer/incense/music-toggle/resonance/whatsapp-float
```

## Estado

**Hecho:** Hero (foto real por dispositivo vía `<picture>`: `magaEscritorio` ≥768px, `magaMobile` debajo; `cover` + degradé; borde inferior en onda; la de escritorio también es la imagen OG; nav + MusicToggle, tagline + eyebrow en una línea también en mobile + CTA (en mobile en 2 líneas a propósito: no tapa la cara) a #sesiones, menú mobile). Transición hero→sesiones seamless con Lenis + scrub (parallax maga/center/logo, rise de header y cards, sin hueco). Servicios "Tres maneras de volver a vos" (título Cinzel): cards Soundhealing/Reiki semitransparentes (sin `backdrop-filter`: detrás hay color plano y costaba en scroll) con foto en blob (`--radius-blob-a` y su espejo `-b`; Reiki además con `clip-path` porque en mobile WebKit ignoraba el `border-radius` sobre la foto animada) con copy corto voseo y texto a la izquierda en todos los viewports, cierre "Encuentros grupales" + Incense canvas a su derecha (varilla diagonal 12° sobre cuenco, humo topo, ciclo 8 min, top-fade, static/reduced-motion, pausa offscreen). SobreMi "Soy Maga" (sin punto, como los demás títulos) (`silueta.webp` + 4 aros `about__ripples` anclados al pie con `bottom:0` + `translate(-50%,20.5%)`, 100% visibles con `margin-bottom` reservado; onda ancha `about__field` eliminada por decisión). QuoteBand (frase Magali 2 líneas cursiva + firma). Isla nav `.resonance--nav` (se oculta bajando 200px, reaparece subiendo con blur; el fade del hero apunta a `.hero__logo-wrap` para no taparla). Deploy GitHub Pages (`site` + `base:/alma-dendera/`, workflow `deploy.yml` en cada push a `main`). Favicon set completo desde `favicon.webp` 512 (`favicon.ico`, webp importado, `apple-touch-icon.png` 180 sobre hueso, `icon-192/512.png` + `manifest.webmanifest`). Terapeuta: **Magali · CABA**.
Escala de radios en tokens; píldora CTA única `.cta` con modificadores `--solid`/`--outline`. "En la sala" (¿Cómo es una sesión?): tarjeta hueso en 2 columnas (título + intro + silueta | 3 pasos como recorrido vertical: número en círculo con aro de resonancia unidos por una línea fina, sin cajas); en mobile apilado. Contacto (`#contacto`, WA/IG con logo SVG en marrón/CABA) y Footer (marca, IG, ciudad, disclaimer, firma linkeada). Preloader (logo + aros, solo con JS y sin reduced-motion; el hero arranca al retirarse). Títulos `data-animate="title-reveal"` (palabras que suben desde máscara). Cursor-aro y CTAs con onda al click + imán (solo puntero fino). En la sala: los números son cuencos con halo que respira y aro que se expande, desfasados por paso. Siluetas nuevas: Sobre mí de pie con samafones (aros al pie, sin margen transparente abajo) y En la sala sentada con cuenco. Columna de resonancia con **waypoints de sección** (`SECTION_WAYPOINTS`, 5) separada del menú completo (`NAV_LINKS`, 6); en mobile aparece recién pasado el hero, alineada a la izquierda y solo con puntos. En la sala: la silueta sentada es un **video** (`siluetaSentada.mp4`, loop ida y vuelta, sin watermark, figura sobre blanco fundida con `mix-blend-mode: multiply` en el `figure`); solo corre en pantalla y sin reduced-motion, si no queda el póster. Textos partidos en letras (respiro, frase) exponen su texto a lectores con `srText()` (`aria-label` en span/p no se lee). Sobre mí mobile: silueta con el centro en el borde derecho (`translateX(50%)`) para no tapar el texto; aros completos (se cortan solo por el borde de pantalla): el recorte horizontal va en `main` (`overflow-x: clip`), no en `.about`, porque ahí también cortaba su mitad de abajo. Ancho del texto (`padding-right: 30%`) y silueta (`520px`) elegidos por el cliente: no achicar aunque el samafón quede cerca del texto.
**Revisión pre-cliente (2026-11-13):** Lighthouse mobile 96/100/100/100, sin jank al scrollear con CPU x4, sin scroll horizontal.
**Revisión pre-presentación (2026-11-27):** WhatsApp oficial cargado; UI/UX, animaciones y marca revisadas en desktop + mobile, publicado en Pages. Falta confirmar en un iPhone real que no quedan líneas en las uniones de las ondas.
**Pendiente:** confirmar `@almadendera`, dominio propio (`site`/`base`), fuentes self-hosted.

## Checklist validación (auto — antes de dar por hecho)

Antes de marcar cualquier entrega como hecha, verificar sin que lo pidas:

- [ ] Contenedores: 1 por responsabilidad, sin `div` envolventes extra (`section.hero > img + nav + div.center + svg + audio`)
- [ ] Semántica: un solo `h1`, estructura `h1>a>img`, `nav[aria-label]`, `aria-*` en toggle, sin `h1>a` invertido
- [ ] Layout: `hero` en `grid` (`auto 1fr auto 3fr` + `gap 0`), `center` `width:min(50vw,46ch)` `margin:0 0 0 var(--wrap-inline)` (no `top:vh` absoluto), `safe-area-inset-*` + `viewport-fit=cover`, alturas `100vh→100svh→100dvh` (dvh último), `clamp()` siempre con min<max, **sin scroll horizontal en ningún viewport**
- [ ] Contraste: cada texto chico (≤14px) sobre su superficie real ≥ 4.5:1, contando el `opacity` y las capas semitransparentes (backdrop del rail, `opacity` del footer)
- [ ] Estilo: sin `!important`/`any`/`setTimeout`/`console.log`, sin código muerto (tokens e selectores sin uso incluidos)
- [ ] Build: `npm run build` + `lint/format` limpios, `grep` sin `TODO`/`magaFondo` residual

## Diseño

**Paleta y tipografía:** la fuente de verdad es `readme.md` (secciones "Paleta de color" y "Tipografía"). No dupliques hex ni nombres de fuentes acá: si cambia un token en `tokens.css`, actualizá la tabla del readme y listo.
**Ritmo de fondos:** cálido `--color-primary-light` (hero, sesiones, en la sala, sobre mí, contacto) → noche `--color-deep` (frase, footer). Sin cortes rectos: cada borde claro↔oscuro es una onda (`--wave-solid-above/below` + `--wave-h` en `tokens.css`, pintada como labio claro sobre la banda oscura). La máscara de onda tiene el borde suavizado: nunca apoyarla tope con tope contra otra capa (queda una línea). Los labios sobresalen 1px (`top/bottom: -1px`) y su contenedor recorta solo en x (`overflow-x: clip`, nunca `overflow: hidden`); en `.wave-card` el rectángulo central se mete 1px en cada onda. En la sala y Contacto son tarjetas hueso `.wave-card` (base.css) sobre el claro; dentro de Contacto, la **trama de puntos** (`.contacto::after`).
**Copy:** cálido, frases cortas, sin jerga, aclara "acompaña no reemplaza tratamiento".
**Recorrido scroll:** Hero → Sesiones → En la sala → Frase → Sobre mí → Contacto → Footer.
**Movimiento:** Transición cresta onda SVG, ambient 6s loop no distractivo, solo columna progresa, un momento de riesgo, `prefers-reduced-motion`.

**Columna resonancia:** rail de progreso con los waypoints de sección (Inicio / Sesiones / La sesión / Sobre mí / Contacto). Progreso discreto (carga en Hero, avanza/retrocede 0.5s por sección, no pasa el último). Solo desktop: en mobile la isla está oculta y queda únicamente el nav de la hamburguesa. Waypoints clickeables. `ScrollTrigger onEnter/onEnterBack`.
**Naming:** Componentes PascalCase, módulos camelCase, data/clases/IDs kebab (`data-animate="hero-title"`).

## Mobile / iOS

`100dvh`+`100vh`/`svh`/`lvh` (nunca `100vh` solo). `overscroll-behavior: none/contain`. Todo iPhone es WebKit → probar en Safari real. `position:fixed` verificar con teclado. Inputs ≥16px (evita zoom). `env(safe-area-inset-*)`, tap ≥44×44px.

## SEO

**Clásico:** `title`+`description` únicos, un `h1` con jerarquía correcta, URLs limpias, OG/Twitter, `alt`/`alt=""`, `sitemap.xml`+`robots.txt`, JSON-LD (FAQ/HowTo/Article/Organization), canónicas.
**IA/AEO:** Responder preguntas concretas (Q&A), schema `FAQPage/HowTo/Article/Organization` para citación IA, datos concretos + autoría, complementa no reemplaza SEO clásico.

## Imágenes/Recursos — Performance — a11y

**Imgs:** siempre `<Image>` de `astro:assets` con `widths` + `sizes` (nunca `<img src={x.src}>`), `loading=lazy` fuera de fold. OG en JPG 1200 vía `getImage` con URL absoluta.
**Perf:** INP≤200ms LCP≤2.5s CLS<0.1 · JS no bloqueante, `font-display:swap`, code splitting, medir Lighthouse/CrUX.
**a11y:** Contraste AA, teclado + focus visible (no `outline:none` sin reemplazo), labels en inputs, ARIA solo si semántica no alcanza.

## Formularios · Estados UI · Testing · Seguridad · Legal · Config

**Forms:** Validación realtime, `autocomplete` correcto, no perder datos, errores claros.
**UI:** Todo async con carga/vacío/error + feedback visual (nunca blanco/spinner infinito).
**Testing:** Chrome/Safari/Firefox + mobile real (no solo resize).
**Seguridad:** Sin secrets en cliente, sanitizar inputs (XSS), validar cliente+servidor, deps sin vulns.
**Legal UE:** GDPR banner bloquea tracking hasta consentimiento + privacidad enlazada.
**Analytics:** Diferido con consentimiento, no duplicar tags (un GTM).
**Config:** Env por ambiente, `.env.example`, sin hardcodear URLs.
**Favicon/PWA:** Set completo + `manifest.json`.
**Git:** Commits atómicos descriptivos, sin `node_modules/.env/dist` (`.gitignore`).
