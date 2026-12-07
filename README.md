# linares-it.github.io — Portafolio Profesional

Repositorio del portafolio profesional de **Eduardo Linares Peñailillo** ([linares-it.github.io](https://linares-it.github.io/)), construido bajo **Spec-Driven Development (SDD)**. Reúne ingeniería empresarial sobre **SAP (ECC y S/4HANA)**, integraciones, soluciones full stack/móviles (**.NET/Blazor**, **TypeScript/Node.js**, **Kotlin/Android**, **Python**) e **IA aplicada**, junto con herramientas propias de productividad (CLI y escritorio) diseñadas para simplificar y automatizar el flujo de trabajo diario.

El sitio está construido como una aplicación web **100% estática** (sin paso de compilación ni dependencias locales) para servirse directamente desde **GitHub Pages**.

---

## 🛠️ Stack Tecnológico

- **Marcado:** HTML5 semántico (`lang="es"`).
- **Estilos:** Tailwind CSS vía CDN (`cdn.tailwindcss.com`) con configuración `tailwind.config` inline compartida en cada página (`surface` y `brand`).
- **Tipografía:** Google Fonts (`Inter` y `JetBrains Mono`).
- **Iconografía:** SVG inline.
- **Interactividad y animaciones:**
  - JavaScript vanilla inline en `index.html` para el carrusel de proyectos (`#projects-carousel` con Scroll Snap, botones, barra de progreso y dots), count-up accesible en cifras y scroll reveal.
  - Animaciones CSS Scroll-Driven (`animation-timeline: scroll(root)` y `view()`) con respaldo para `prefers-reduced-motion: reduce` en las páginas de casos de estudio (`proyectos/*/index.html`).
- **Formulario de contacto:** Envío HTML `POST` a la API de [Web3Forms](https://web3forms.com/) (sin backend propio).
- **SEO, LLMs y verificación:** `llms.txt`, `robots.txt`, `sitemap.xml`, bloques `JSON-LD` y `google93d3b43181bc93f1.html`.
- **Hosting:** GitHub Pages.

---

## 📂 Estructura del Proyecto

```text
linares-it.github.io/
├── index.html                           # Landing principal (Hero, Especialidades, Proyectos, Cifras, En acción, Stack, Contacto, Footer)
├── AGENTS.md                            # Guía operativa y normativa para agentes de desarrollo
├── README.md                            # Documentación general del repositorio
├── favicon.ico                          # Favicon multi-resolución
├── assets/
│   ├── apple-touch-icon.png
│   ├── avatar.png
│   ├── favicon-48x48.png
│   ├── favicon-96x96.png
│   ├── og-avatar.jpg
│   └── carousel/                        # Capturas .webp para los slides del carrusel en index.html
│       ├── face-audit-card.webp
│       ├── fiori-cap-hours-tracker-card.webp
│       ├── pos-tablet-zebra.webp
│       ├── sap-mt940-card.webp
│       ├── servicio-tecnico-card.webp
│       └── spec-audit-gui.webp
├── proyectos/                           # Páginas individuales de casos de estudio (descripción de funcionalidades del proyecto)
│   ├── ecosistema-pos/
│   │   ├── index.html
│   │   └── assets/                      # 01-hero-tablet-zebra.webp .. 05-ia-ocr-facturas.webp + bg-operacion-pos.webp
│   ├── face-audit/
│   │   ├── index.html
│   │   └── assets/                      # hero-face-audit.webp + escena-01..04.webp
│   ├── fiori-cap-hours-tracker/
│   │   ├── index.html
│   │   └── assets/                      # hero-fiori-cap-hours-tracker.webp + escena-01..04.webp
│   ├── sap-abap-mt940/
│   │   ├── index.html
│   │   └── assets/                      # hero-mt940.webp + escena-01..04.webp
│   ├── servicio-tecnico/
│   │   ├── index.html
│   │   └── assets/                      # hero-servicio-tecnico.webp + escena-01..04.webp
│   └── spec-audit/
│       ├── index.html
│       └── assets/                      # 01-hero-gui.webp .. 05-reportes-salida.webp
├── google93d3b43181bc93f1.html          # Verificación de Google Search Console
├── llms.txt                             # Resumen estructurado del portafolio para LLMs
├── robots.txt                           # Directivas de rastreo y referencia al sitemap
├── sitemap.xml                          # Mapa del sitio XML (landing + páginas de proyectos)
└── .gitignore                           # Exclusiones locales (.env, venvs, cachés Python y .aider*)
```

---

## 🚀 Ejecución en Entorno Local

No requiere instalar paquetes (`npm`, `pip`, etc.) ni ejecutar procesos de build. Para previsualizar el sitio localmente:

1. Clona el repositorio:

```bash
git clone https://github.com/linares-it/linares-it.github.io.git
cd linares-it.github.io
```

2. Levanta un servidor HTTP estático (por ejemplo, con Python 3):

```powershell
# Windows (PowerShell / CMD)
python -m http.server 8000
# o con el launcher de Python:
py -m http.server 8000
```

```bash
# Linux / macOS / WSL
python3 -m http.server 8000
```

3. Abre [http://localhost:8000](http://localhost:8000) en tu navegador.

---

## 📝 Notas de Mantenimiento

- **Formulario de contacto (`index.html`):** El formulario utiliza la clave pública de Web3Forms ya configurada en `access_key`; conservarla intacta en cualquier edición posterior.
- **Sincronía de configuración Tailwind:** Al no haber bundler, cualquier ajuste en `tailwind.config` debe replicarse en `index.html` y en todas las páginas bajo `proyectos/*/index.html`.
- **Rutas, carrusel y SEO:** Utilizar rutas relativas (`./`, `../`, `../../`) para mantener compatibilidad local y en GitHub Pages. Al añadir o retirar páginas bajo `proyectos/`, mantener sincronizados `index.html` (carrusel, `#stack`, `#en-accion` y cadena `SIGUIENTE PROYECTO`), `llms.txt` y `sitemap.xml`.
