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
- **Formulario de contacto:** Envío directo desde HTML (`POST`) hacia la API externa de Web3Forms (`https://api.web3forms.com/submit`), actualmente con el placeholder `TU_WEB3FORMS_ACCESS_KEY`.
- **SEO y verificación:** `robots.txt`, `sitemap.xml` y archivo de verificación `google93d3b43181bc93f1.html`.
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
├── index.html                           # Landing principal (Hero, Especialidades, Proyectos, Stack, Contacto, Footer)
├── assets/
│   ├── avatar.png
│   └── carousel/                        # Imágenes .webp para slides del carrusel en index.html
│       ├── pos-tablet-zebra.webp
│       └── spec-audit-gui.webp
├── proyectos/                           # Páginas individuales de casos de estudio (narrativa en 4 escenas)
│   ├── ecosistema-pos/
│   │   ├── index.html
│   │   └── assets/                      # 01-hero-tablet-zebra.webp .. 05-ia-ocr-facturas.webp + bg-operacion-pos.webp
│   └── spec-audit/
│       ├── index.html
│       └── assets/                      # 01-hero-gui.webp .. 05-reportes-salida.webp
├── google93d3b43181bc93f1.html          # Token de verificación de Google Search Console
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
- **Páginas de proyecto (`proyectos/<slug>/index.html`):**
  1. Fondo fijo atmosférico con imagen difuminada (`opacity-15 blur-sm scale-105`) y degradado oscuro.
  2. `<header>` sticky con enlace `← Volver al Portafolio` (`../../#proyectos`), marca `EL / LINARES.IT` (`../../`) y barra `.reading-progress`.
  3. Hero del proyecto con badge `font-mono`, `<h1>`, resumen, grid de 3 pilares y captura principal.
  4. `<main>` con 4 escenas numeradas (`01 //` a `04 //`) alternando columnas en desktop (`order-2 lg:order-1` y `order-1 lg:order-2`) usando `.scroll-text` y `.scroll-media`.
  5. Bloque "Stack de la Solución/Herramienta", CTA de cierre, `<nav aria-label="Navegación entre proyectos">` y `<footer>`.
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
   No usar rutas absolutas tipo `/assets/...` que puedan romperse si se sirve bajo un subdirectorio.
4. **Verificar existencia de todo activo referenciado:** Antes de finalizar cambios en HTML, comprobar que cada `src` e `href` local existe exactamente con ese nombre en disco. *(Estado actual conocido: `proyectos/spec-audit/index.html` referencia `./assets/bg-spec-audit.webp`, archivo que actualmente no existe en `proyectos/spec-audit/assets/`).*
5. **Mantener sincronía del carrusel en `index.html`:** El script inline calcula `totalSlides = dots.length`. Si agregas o eliminas un `<article>` dentro de `#projects-carousel`, debes actualizar simultáneamente los botones `data-index` en `#carousel-dots` y el texto inicial de `#carousel-counter` (`01 / 0N`).
6. **Proteger archivos de SEO y verificación:** No eliminar ni alterar `google93d3b43181bc93f1.html`, `robots.txt` ni `sitemap.xml` salvo instrucción expresa (actualizar `sitemap.xml` únicamente al añadir/quitar rutas públicas).
7. **No hardcodear secretos ni inventar claves:** No agregar tokens privados, API keys ni archivos `.env` al repositorio. En el formulario Web3Forms de `index.html`, respetar el placeholder `TU_WEB3FORMS_ACCESS_KEY` a menos que el usuario provea explícitamente la clave pública del formulario.
8. **Accesibilidad y movimiento reducido:** Conservar `aria-label` en botones/enlaces sin texto visible, `alt="" aria-hidden="true"` en imágenes decorativas de fondo, `alt` descriptivo en imágenes informativas y las reglas `@media (prefers-reduced-motion: reduce)` en páginas con animaciones CSS.
9. **No modificar copy de identidad sin permiso:** No alterar datos biográficos, enlaces de contacto (`linares-it`) ni textos de casos de estudio salvo que la tarea lo requiera explícitamente.
