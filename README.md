# linares-it.github.io — Portafolio Profesional

Repositorio del portafolio profesional de **Eduardo Linares Peñailillo** ([linares-it.github.io](https://linares-it.github.io/)), orientado a ingeniería de software sobre **SAP (ECC y S/4HANA)**, integraciones backend, aplicaciones móviles **Android** e **IA aplicada** a procesos operativos.

El sitio está construido como una aplicación web **100% estática** (sin paso de compilación ni dependencias locales) para servirse directamente desde **GitHub Pages**.

---

## 🛠️ Stack Tecnológico

- **Marcado:** HTML5 semántico (`lang="es"`).
- **Estilos:** Tailwind CSS vía CDN (`cdn.tailwindcss.com`) con configuración `tailwind.config` inline compartida en cada página (`surface` y `brand`).
- **Tipografía:** Google Fonts (`Inter` y `JetBrains Mono`).
- **Iconografía:** SVG inline.
- **Interactividad y animaciones:**
  - JavaScript vanilla inline en `index.html` para el carrusel de proyectos (`#projects-carousel` con Scroll Snap, botones y dots).
  - Animaciones CSS Scroll-Driven (`animation-timeline: scroll(root)` y `view()`) con respaldo para `prefers-reduced-motion: reduce` en las páginas de casos de estudio (`proyectos/*/index.html`).
- **Formulario de contacto:** Envío HTML `POST` a la API de [Web3Forms](https://web3forms.com/) (sin backend propio).
- **SEO y verificación:** `robots.txt`, `sitemap.xml` y `google93d3b43181bc93f1.html`.
- **Hosting:** GitHub Pages.

---

## 📂 Estructura del Proyecto

```text
linares-it.github.io/
├── index.html                           # Landing principal (Hero, Especialidades, Proyectos, Stack, Contacto, Footer)
├── AGENTS.md                            # Guía operativa y normativa para agentes de desarrollo
├── README.md                            # Documentación general del repositorio
├── assets/
│   ├── avatar.png
│   └── carousel/                        # Capturas .webp para el carrusel en index.html
│       ├── pos-tablet-zebra.webp
│       └── spec-audit-gui.webp
├── proyectos/                           # Páginas individuales de casos de estudio (descripción de funcionalidades del proyecto)
│   ├── ecosistema-pos/
│   │   ├── index.html
│   │   └── assets/                      # 01-hero-tablet-zebra.webp .. 05-ia-ocr-facturas.webp + bg-operacion-pos.webp
│   └── spec-audit/
│       ├── index.html
│       └── assets/                      # 01-hero-gui.webp .. 05-reportes-salida.webp
├── google93d3b43181bc93f1.html          # Verificación de Google Search Console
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

- **Formulario de contacto (`index.html`):** El campo oculto `access_key` utiliza actualmente el placeholder `TU_WEB3FORMS_ACCESS_KEY`. Reemplazar por la clave pública de Web3Forms antes de habilitar envíos en producción.
- **Sincronía de configuración Tailwind:** Al no haber bundler, cualquier ajuste en `tailwind.config` debe replicarse en `index.html` y en todas las páginas bajo `proyectos/*/index.html`.
- **Rutas y SEO:** Utilizar rutas relativas (`./`, `../`, `../../`) para mantener compatibilidad local y en GitHub Pages. Al añadir o retirar páginas bajo `proyectos/`, actualizar `sitemap.xml` y los controles del carrusel en `index.html`.
