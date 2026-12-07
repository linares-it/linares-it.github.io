# AGENTS.md

Guía operativa y normativa para agentes que trabajen en `linares-it.github.io`.

> **Fuente de verdad:** El código estático vigente vive en la raíz (`index.html`) y bajo `proyectos/`. En el commit `93dba43` (`chore: migrate portfolio to static HTML and update bio`) se eliminó la arquitectura anterior (Web Components, `specs/`, `agent.md`, `skills/diseno.md`, Aider y suite Docker/Python).

---

## 1. Arquitectura y Stack Tecnológico

Sitio web estático de portafolio profesional para **GitHub Pages** (`https://linares-it.github.io/`), sin backend ni paso de compilación.

- **Lenguaje y marcado:** HTML5 semántico (`<html lang="es" class="scroll-smooth">`).
- **Estilos:** Tailwind CSS cargado vía CDN (`https://cdn.tailwindcss.com`) con bloque inline `tailwind.config` replicado en cada página HTML.
- **Tipografía:** Google Fonts (`Inter` en pesos `400;500;600;700` y `JetBrains Mono` en pesos `400;500`).
- **Iconografía:** SVG inline (sin librerías externas de iconos como FontAwesome).
- **Interactividad y animaciones:**
  - `index.html`: JavaScript vanilla inline mínimo para el carrusel de proyectos (`#projects-carousel`, Scroll Snap + botones + indicadores).
  - `proyectos/*/index.html`: Animaciones CSS nativas Scroll-Driven (`animation-timeline: scroll(root)` y `animation-timeline: view()`) con fallback para `prefers-reduced-motion: reduce`.
- **Formulario de contacto:** Envío directo desde HTML (`POST`) hacia la API externa de Web3Forms (`https://api.web3forms.com/submit`), con la clave pública (`access_key`) ya configurada en `index.html`, la cual **no debe modificarse ni reemplazarse**.
- **SEO, LLMs y verificación:** `robots.txt`, `sitemap.xml`, `llms.txt`, bloques `JSON-LD` (`<script type="application/ld+json">`) y archivo de verificación `google93d3b43181bc93f1.html`.
- **Hosting:** GitHub Pages servido directamente desde los archivos estáticos del repositorio.

---

## 2. Comandos de Instalación, Build, Linting y Pruebas

### Instalación
No existe gestor de paquetes ni dependencias locales (`package.json`, `requirements.txt`, `pyproject.toml` no existen). Basta con clonar el repositorio:

```bash
git clone https://github.com/linares-it/linares-it.github.io.git
cd linares-it.github.io
```

### Servidor Local de Desarrollo / Previsualización
Usar el servidor HTTP integrado de Python (verificado localmente con Python 3.12.9):

```powershell
# Windows (PowerShell / CMD)
python -m http.server 8000
# o mediante el launcher de Windows:
py -m http.server 8000
```

```bash
# Linux / macOS / WSL
python3 -m http.server 8000
```

Abrir `http://localhost:8000` en el navegador.

### Build
**No aplica.** El sitio se sirve tal cual en HTML/CSS/JS estático sin transpilación, bundling ni minificación.

### Linting y Pruebas
**No hay linters, pre-commit hooks ni pruebas automatizadas configuradas actualmente.** (No ejecutar los comandos `docker run --rm repo-test ...` documentados en `README.md`, ya que `test/python/` y los workflows de CI fueron eliminados).

Tras cualquier cambio, realizar verificación manual sobre `http://localhost:8000`:
1. Confirmar en DevTools que no hay errores de consola ni recursos `404` (especialmente imágenes `.webp` y enlaces relativos).
2. Probar navegación en móvil y escritorio, controles del carrusel (`#carousel-prev`, `#carousel-next`, `#carousel-dots` y scroll táctil) y enlaces entre `index.html` y `proyectos/*/index.html`.
3. Verificar que las animaciones de `proyectos/*/index.html` respetan `prefers-reduced-motion: reduce`.

---

## 3. Convenciones de Estilo, Patrones y Estructura de Directorios

### Estructura de Directorios Actual

```text
linares-it.github.io/
├── index.html                           # Landing principal (Hero, Especialidades, Proyectos, Cifras, En acción, Stack, Contacto, Footer)
├── favicon.ico                          # Favicon multi-resolución (16x16, 32x32, 48x48)
├── assets/
│   ├── avatar.png
│   ├── favicon-48x48.png
│   ├── favicon-96x96.png
│   ├── apple-touch-icon.png
│   └── carousel/                        # Imágenes .webp para slides del carrusel en index.html
│       ├── servicio-tecnico-card.webp
│       ├── spec-audit-gui.webp
│       ├── sap-mt940-card.webp
│       ├── face-audit-card.webp
│       └── pos-tablet-zebra.webp
├── proyectos/                           # Páginas individuales de casos de estudio (descripción de funcionalidades del proyecto)
│   ├── servicio-tecnico/
│   │   ├── index.html
│   │   └── assets/                      # hero-servicio-tecnico.webp + escena-01..04.webp
│   ├── spec-audit/
│   │   ├── index.html
│   │   └── assets/                      # 01-hero-gui.webp .. 05-reportes-salida.webp
│   ├── sap-abap-mt940/
│   │   ├── index.html
│   │   └── assets/                      # hero-mt940.webp + escena-01..04.webp
│   ├── face-audit/
│   │   ├── index.html
│   │   └── assets/                      # hero-face-audit.webp + escena-01..04.webp
│   └── ecosistema-pos/
│       ├── index.html
│       └── assets/                      # 01-hero-tablet-zebra.webp .. 05-ia-ocr-facturas.webp + bg-operacion-pos.webp
├── google93d3b43181bc93f1.html          # Token de verificación de Google Search Console
├── llms.txt                             # Resumen estructurado del portafolio para LLMs
├── robots.txt                           # Directivas de rastreo y URL del sitemap
├── sitemap.xml                          # Mapa del sitio XML (landing y proyectos)
├── README.md                            # Documentación general del repositorio
└── .gitignore                           # Ignora .git/, .env, venvs, cachés Python y .aider*
```

### Tokens de Diseño (Tailwind Inline)
Cada archivo HTML define exactamente el mismo objeto `tailwind.config`:
- **Fuentes:**
  - `font-sans`: `['Inter', 'system-ui', 'sans-serif']`
  - `font-mono`: `['JetBrains Mono', 'monospace']`
- **Colores custom:**
  - `surface`: `950: '#080D1A'`, `900: '#0B1120'`, `800: '#131C31'`, `700: '#1C2742'`
  - `brand`: `400: '#60A5FA'`, `500: '#3B82F6'`, `600: '#2563EB'`
- **Colores de apoyo:** `slate-200` / `slate-300` / `slate-400` / `slate-500` para jerarquía tipográfica, `slate-800` / `slate-700` para bordes, y `amber-400` / `emerald-400` para badges e indicadores de estado.

### Patrones de UI y Código
- **Cuerpo base:** `bg-surface-900 text-slate-200 font-sans antialiased selection:bg-brand-500/30 selection:text-white`.
- **Contenedores y ritmo:** `mx-auto max-w-6xl px-6` en secciones principales (`max-w-5xl` / `max-w-4xl` en héroes y bloques centrados de proyectos). Encabezados de sección en `index.html` con acento `h-0.5 w-8 bg-brand-500`.
- **Tarjetas:** `rounded-xl` o `rounded-2xl`, `border border-slate-800`, fondos `bg-surface-800/60` (o `/70`, `/50`, `/40`).
- **Marca, metadatos y tono editorial:**
  - Identidad oficial: usar siempre `Linares-it` en textos y metadatos (`og:site_name`, `JSON-LD`) y `LINARES-IT` en `<header>` / `<footer>`. En páginas de proyecto, `<title>`, `og:title` y `twitter:title` deben cerrar con `| Linares-it`. **Prohibido** usar `Linares.IT` o `Linares IT`.
  - Tono editorial (anti-humo): redacción técnica, directa y verificable; evitar lenguaje inflado o pretencioso (ej. "Consultor Senior", "Consultoría regional", títulos grandilocuentes o métricas no defendibles).
- **Carrusel en `index.html` (`#projects-carousel`) y galería `#en-accion`:**
  - Badges superiores: siempre `rounded-md font-mono` con color por categoría (`brand` para sistemas corporativos/producción, `emerald` para Open Source MIT, `amber` para piloto/repo privado).
  - Listas `<ul>`: siempre `text-slate-400`, viñetas `h-1.5 w-1.5` y encabezado en negrita (`<strong class="text-slate-200">...</strong>`) al inicio de cada ítem.
  - Etiqueta de stack al pie de cada slide: siempre `font-mono text-xs text-slate-500`.
  - Galería `#en-accion`: muestra 4 tarjetas; el proyecto que abre el carrusel (Slide 1) no debe repetirse en `#en-accion` para evitar imágenes duplicadas en el primer recorrido.
- **Páginas de proyecto (`proyectos/<slug>/index.html`):**
  1. Fondo fijo atmosférico: usar un degradado radial CSS acorde a la categoría (`rgba(59,130,246,0.12)` para proyectos corporativos; `rgba(16,185,129,0.10)` para Open Source) sobre el degradado oscuro base, más un slot opcional (comentado o activo) para foto ambiental dedicada (`./assets/bg-<slug>.webp` con `opacity-15 blur-sm scale-105`). **Prohibido reutilizar capturas de interfaz (`hero-*.webp` / `01-hero-gui.webp`) como fondo difuminado.**
  2. `<header>` sticky con enlace `← Volver al Portafolio` (`../../#proyectos`), marca `EL / LINARES-IT` (`../../`) y barra `.reading-progress`.
  3. Hero del proyecto con badge `font-mono` (mismo código de color por categoría que el carrusel: `brand`, `emerald` o `amber`), `<h1>`, resumen, grid de pilares y captura principal.
  4. `<main>` precedido por el comentario `<!-- DESCRIPCIÓN DE FUNCIONALIDADES DEL PROYECTO (SCROLL-DRIVEN) -->` con 4 escenas numeradas (`01 //` a `04 //`, delimitadas con `<!-- ESCENA 01 -->`..`<!-- ESCENA 04 -->`) alternando columnas en desktop (`order-2 lg:order-1` y `order-1 lg:order-2`) usando `.scroll-text` y `.scroll-media`. Las imágenes de las 4 escenas deben usar siempre `aspect-video w-full rounded-xl object-cover` (prohibido usar alturas fijas como `h-64 sm:h-80`). Cada párrafo `<p>` de escena debe mantenerse entre **30 y 38 palabras** para alinear verticalmente con la imagen; el detalle técnico va en los bullets `<ul>`, evitando repetir lo que ya dice el `<h2>` o los bullets.
  5. Bloque "Stack de la Solución/Herramienta", bloque "Resumen Técnico y Arquitectura" (`<!-- Resumen Técnico / Arquitectura -->` con encabezado `Resumen Técnico y Arquitectura`, `<h2>` descriptivo y grilla `grid gap-5 sm:grid-cols-2 text-left` de 4 tarjetas temáticas con `text-left`), CTA de cierre, `<nav aria-label="Navegación entre proyectos">` con cadena secuencial cerrada (`SIGUIENTE PROYECTO →` en el orden exacto del carrusel) y `<footer>`.
- **Imágenes:** Preferir formato `.webp`, bordes `rounded-xl`, `object-cover` y `loading="lazy"` en imágenes fuera del primer pantallazo. En `proyectos/<slug>/assets/`, numerar las imágenes de escenas (`01-*.webp`, `02-*.webp`, etc.).
- **Iconos y enlaces externos:** Usar `<svg>` inline con `fill="currentColor"` o `stroke="currentColor"`. Todo enlace externo debe incluir `target="_blank" rel="noopener noreferrer"`.
- **Idioma:** Todo el contenido visible, textos alternativos (`alt`), `aria-label` y comentarios HTML van en **español**.

---

## 4. Reglas y Restricciones Importantes

1. **Mantener arquitectura 100% estática:** No introducir `npm`, bundlers (Vite/Webpack), frameworks JS compilados ni dependencias de build sin instrucción explícita del usuario. El sitio debe funcionar abriendo archivos estáticos servidos directamente por GitHub Pages.
2. **Sincronizar `tailwind.config` en todas las páginas:** Al no existir configuración compartida, cualquier token nuevo o modificado en `tailwind.config` debe replicarse de forma idéntica en `index.html` y en todos los `proyectos/*/index.html`.
3. **Usar rutas relativas consistentes:**
   - Desde `index.html`: `./assets/...`, `./proyectos/<slug>/`.
   - Desde `proyectos/<slug>/index.html`: `./assets/...`, `../../#proyectos`, `../../#contacto`, `../<otro-slug>/`.
   No usar rutas absolutas tipo `/assets/...` para enlaces internos o imágenes de contenido que puedan romperse si se sirve bajo un subdirectorio (excepción: las etiquetas de favicon en `<head>` usan `/favicon.ico` y `/assets/...`).
4. **Verificar existencia de todo activo referenciado:** Antes de finalizar cambios en HTML, comprobar que cada `src` e `href` local activo existe exactamente con ese nombre en disco.
5. **Mantener sincronía del carrusel, `#stack` y `#en-accion` en `index.html`:**
   - El script inline calcula `totalSlides = dots.length`. Si agregas o eliminas un `<article>` dentro de `#projects-carousel`, actualizar simultáneamente los botones `data-index` en `#carousel-dots` y el texto inicial de `#carousel-counter` (`01 / 0N`).
   - Respetar la uniformidad visual de los slides (`rounded-md font-mono` con color por categoría, `<ul>` con `text-slate-400`, viñetas `h-1.5 w-1.5` y `<strong class="text-slate-200">`, y stack al pie con `font-mono text-xs text-slate-500`).
   - Al agregar un nuevo proyecto con tecnologías nuevas, reflejarlas también en la sección `#stack` de `index.html`.
   - Mantener la regla de no duplicación en `#en-accion` (4 tarjetas, excluyendo el Slide 1 del carrusel).
6. **Proteger archivos de SEO y validar JSON-LD:** No eliminar ni alterar `google93d3b43181bc93f1.html`, `robots.txt`, `sitemap.xml` ni `llms.txt` salvo instrucción expresa (actualizar `sitemap.xml` únicamente al añadir/quitar rutas públicas). Tras cualquier edición en metadatos, validar que todos los bloques `<script type="application/ld+json">` sean JSON válido.
7. **No hardcodear secretos y preservar la clave pública de Web3Forms:** No agregar tokens privados, API keys ni archivos `.env` al repositorio. En el formulario Web3Forms de `index.html`, preservar intacta la `access_key` pública ya configurada (`6d4209bf-aebe-4a6a-8936-41f51c8616ad`).
8. **Accesibilidad y movimiento reducido:** Conservar `aria-label` en botones/enlaces sin texto visible, `alt="" aria-hidden="true"` en imágenes decorativas de fondo, `alt` descriptivo en imágenes informativas y las reglas `@media (prefers-reduced-motion: reduce)` en páginas con animaciones CSS.
9. **Cumplir estándar de marca, tono editorial y páginas de proyecto:**
   - Respetar estrictamente la marca `Linares-it` / `LINARES-IT` y cierres `| Linares-it` en `<title>`, `og:title` y `twitter:title` (nunca `Linares.IT` ni `Linares IT`).
   - Mantener tono técnico directo (sin humo ni adjetivos grandilocuentes).
   - En `proyectos/<slug>/index.html`: usar fondo con gradiente radial por categoría más slot opcional `./assets/bg-<slug>.webp` (sin reutilizar `hero-*.webp`), badge del Hero con el color de categoría del carrusel, imágenes de las 4 escenas con `aspect-video w-full rounded-xl object-cover`, párrafos `<p>` de **30 a 38 palabras**, y mantener la cadena cerrada de `SIGUIENTE PROYECTO →` en el orden exacto del carrusel (sin bucles rotos ni proyectos huérfanos).
   - Al refactorizar o agregar nuevos proyectos, los únicos literales y comentarios válidos para identificar el bloque principal `<main>` y su documentación son `"descripción de funcionalidades del proyecto"` y `"DESCRIPCIÓN DE FUNCIONALIDADES DEL PROYECTO"`; para cada sub-bloque individual y su atributo `alt` deben usarse únicamente las palabras `"escena"` y `"ESCENA"` (`<!-- ESCENA 01 -->`..`<!-- ESCENA 04 -->`, `alt="Escena ..."`).
10. **No modificar copy de identidad sin permiso:** No alterar datos biográficos, enlaces de contacto (`linares-it`) ni textos de casos de estudio salvo que la tarea lo requiera explícitamente.
11. **Estructura base obligatoria para "Resumen Técnico y Arquitectura" en proyectos:** Todo archivo `proyectos/<slug>/index.html` (existente o nuevo) debe heredar la estructura base unificada entre el bloque `Stack de la Solución / Herramienta` y la tarjeta CTA final (`¿Conversemos?` / equivalente, tomando `proyectos/fiori-cap-hours-tracker/index.html` como plantilla de referencia):
    - Contenedor `mt-10 rounded-2xl border border-slate-800 bg-surface-800/50 p-6 sm:p-8 text-left backdrop-blur-sm` precedido por `<!-- Resumen Técnico / Arquitectura -->`.
    - Eyebrow `font-mono text-xs uppercase tracking-wider text-brand-400` con el literal `Resumen Técnico y Arquitectura` y subtítulo `<h2>` (`mt-2 text-lg font-bold text-white sm:text-xl`) que resuma la arquitectura o flujo técnico.
    - Grilla 2×2 (`mt-5 grid gap-5 sm:grid-cols-2 text-left`) con 4 tarjetas temáticas (`rounded-xl border border-slate-800/80 bg-surface-900/60 p-4 text-left`), cada una con `<h3>` (`font-mono text-xs font-semibold uppercase tracking-wider text-white`) y `<p>` (`mt-2 text-sm leading-relaxed text-slate-300`), sin etiquetas de estado operacional.
    - **Prohibido** omitir la grilla o sustituirla por un párrafo único o una nota aislada: las aclaraciones de `Enfoque y alcance`, `Alcance técnico` o `Privacidad y uso responsable` deben integrarse en una de las 4 tarjetas temáticas (o, excepcionalmente, como franja inferior `mt-5 rounded-xl border border-slate-800/80 bg-surface-900/40 px-4 py-3 text-left` dentro del mismo contenedor).
12. **Regla de alineación tipográfica y uniformidad de casos de estudio:**
    - **Prohibido `text-justify`:** Nunca utilizar alineación justificada en bloques web para evitar espacios irregulares ("ríos" blancos) y pérdida de legibilidad en pantallas móviles.
    - **Uso de `text-center`:** Reservar el centrado exclusivamente para elementos simétricos y breves (títulos `<h1>`/`<h2>`, badges, párrafos introductorios cortos de Hero con `max-w-2xl mx-auto`, pilares métricos, chips de stack y tarjetas de CTA final).
    - **Uso obligatorio de `text-left`:** Todo párrafo de lectura técnica, viñetas explicativas, notas de alcance y contenido interno de tarjetas (`rounded-xl` / `rounded-2xl`) debe llevar alineación explícita a la izquierda (`text-left`), incluso cuando el `<section>` contenedor tenga `text-center`.
    - **Uniformidad de cierre técnico en `proyectos/*/index.html`:** Todas las páginas de casos de estudio deben incluir, entre el listado de *Stack* y la tarjeta de CTA final (`¿Conversemos?`), la caja de **Resumen Técnico y Arquitectura** con grilla 2×2 (`grid gap-5 sm:grid-cols-2 text-left`) de 4 tarjetas temáticas con `text-left` explícito tanto en el contenedor como en cada tarjeta interna.
