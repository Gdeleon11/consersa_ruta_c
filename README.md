# CONSERSA — Website Corporativo (Ruta C: Logística Premium)

Prototipo funcional y navegable del nuevo sitio web corporativo de **CONSERSA**, desarrollado sobre la dirección visual **Ruta C — Logística Premium** exportada desde Google Stitch.

---

## 1. Objetivo del Proyecto

Este prototipo tiene como propósito exclusivo la **evaluación visual y funcional** de la propuesta de rediseño web corporativo bajo el sistema visual *Maritime Industrial Standard* (Ruta C). 

> [!NOTE]
> Esta fase no incluye integración con Odoo, Odoo.sh, CRM ni APIs corporativas internas. Constituye la maqueta estática navegable de alta fidelidad que servirá de referencia posterior para la reconstrucción en Odoo 17 Website.

---

## 2. Diferenciación Estricta: Ruta C vs. Ruta A

- **Ruta C (Logística Premium):** Presenta una composición marcadamente editorial, sobria, con amplios márgenes de respiración visual, fotografías de gran formato, líneas finas, tipografía expresiva (IBM Plex Sans + Inter) y foco en presencia institucional.
- **Ruta A:** Es una línea más densa e industrial orientada a métricas y tarjetas compactas.
- **Exclusión:** Este repositorio (`consersa_ruta_c`) contiene **únicamente** código y assets pertenecientes a la Ruta C. No se ha incluido código ni estilos de la Ruta A.

---

## 3. Tecnología Utilizada

- **Core Framework:** [Astro v5](https://astro.build/)
- **Lenguaje:** TypeScript (`strict`)
- **Estilos:** Vanilla CSS con variables nativas de diseño (`tokens.css`, `global.css`, `components.css`)
- **Fuentes & Iconos:** Google Fonts (`IBM Plex Sans`, `Inter`) y `Material Symbols Outlined`
- **Sin Dependencias Pesadas:** Sin Tailwind CDN, sin React para componentes estáticos, sin librerías pesadas de animación ni Canvas WebGL.

---

## 4. Estructura del Proyecto

```
/
├── docs/
│   ├── DESIGN_SOURCE.md       # Documentación del sistema de diseño Ruta C
│   ├── ASSET_MANIFEST.md      # Inventario de imágenes y assets locales
│   ├── CONTENT_NOTES.md       # Verificación de contenidos oficiales
│   ├── DEPLOYMENT.md          # Pasos para despliegue en Vercel y GitHub
│   └── reference_screens/     # Capturas de referencia exportadas de Stitch
├── public/
│   ├── images/
│   │   ├── brand/             # Logotipos vectoriales SVG y PNG (CONSERSA, Ultramar)
│   │   └── pages/             # Imágenes editoriales locales descargadas
│   ├── video/                 # Video portuario local (port_hero.mp4)
│   ├── favicon.svg            # Favicon del sitio
│   └── robots.txt             # Directivas SEO
├── src/
│   ├── components/
│   │   ├── Header.astro       # Navegación fija, marca y CTA a plataforma
│   │   ├── Footer.astro       # Pie de página institucional y respaldo Ultramar
│   │   ├── PremiumHero.astro  # Hero principal con video background y poster
│   │   ├── ServiceBlock.astro # Tarjetas de los 4 servicios oficiales
│   │   ├── DepotBlock.astro   # Tarjetas de Puerto Quetzal y Santo Tomás
│   │   ├── PlatformAccess.astro # Banner destacado de acceso a plataforma
│   │   └── ContactForm.astro  # Formulario interactivo demo con honeypot
│   ├── layouts/
│   │   └── BaseLayout.astro   # Layout HTML5 semántico con metatags SEO y fuentes
│   ├── pages/
│   │   ├── index.astro        # Inicio (Homepage Ruta C)
│   │   ├── quienes-somos.astro # Quiénes somos
│   │   ├── servicios.astro    # Servicios (Adaptación oficial 4 servicios)
│   │   ├── depots.astro       # Depots (Ubicaciones sin cifras falsas)
│   │   ├── contacto.astro     # Contacto (Formulario demo)
│   │   └── 404.astro          # Página de error 404
│   └── styles/
│       ├── tokens.css         # Variables CSS Maritime Industrial Standard
│       ├── global.css         # Reset y utilidades tipográficas
│       └── components.css     # Estilos de componentes
├── astro.config.mjs
├── package.json
├── README.md
└── vercel.json
```

---

## 5. Rutas Navegables

- `/` — Inicio (Homepage)
- `/quienes-somos` — Quiénes somos
- `/servicios` — Servicios
- `/depots` — Depots y Terminales
- `/quienes-somos#grupo-ultramar` — Enlace institucional a Grupo Ultramar
- `/contacto` — Formulario de contacto
- `/404` — Página 404

---

## 6. Instrucciones de Instalación y Desarrollo

### Requisitos previos
- Node.js `v18.0.0` o superior
- npm `v9.0.0` o superior

### Pasos
```bash
# 1. Clonar o acceder al repositorio
git clone https://github.com/Gdeleon11/consersa_ruta_c.git
cd consersa_ruta_c

# 2. Cambiar a la rama de trabajo
git checkout build/ruta-c

# 3. Instalar dependencias
npm install

# 4. Iniciar servidor de desarrollo
npm run dev

# 5. Compilar para producción
npm run build
```

---

## 7. Edición y Mantenimiento

### Edición de Textos
Los textos se encuentran organizados directamente en los archivos `.astro` dentro de `src/pages/` y `src/components/`.

### Reemplazo de Imágenes
Sustituya los archivos ubicados en `public/images/pages/` conservando los nombres de archivo (`quienes_somos_hero.jpg`, `servicios_hero.jpg`, `depot_quetzal.jpg`, `depot_santo_tomas.jpg`, `contacto_bg.jpg`).

### Reemplazo de Video
Reemplace el archivo `public/video/port_hero.mp4` por la nueva versión optimizada en formato MP4.

### Plataforma Externa
El botón *"Acceso a plataforma"* apunta universalmente a `https://www.consersa-gua.com/` abriéndose en una pestaña nueva mediante `target="_blank" rel="noopener noreferrer"`.

### Formulario Demo y Activación Futura
El formulario en `src/components/ContactForm.astro` funciona actualmente en **Modo Demostración** realizando validación completa en el cliente y protección antibot con honeypot.

Para activar el envío real en el futuro:
1. Reemplazar la simulación `await new Promise(...)` en el script del componente por un llamado `fetch()` a una API Route de Astro o un servicio de backend (e.g. Odoo API, Resend, Formspree).
2. Configurar las variables de entorno necesarias en `.env`.

---

## 8. Despliegue en Vercel

Este proyecto se compila como un sitio estático compatible con Vercel.

1. Conectar el repositorio `Gdeleon11/consersa_ruta_c` en Vercel.
2. Asegurar que la rama de producción sea `main`.
3. El archivo `vercel.json` incluye las reglas de caché de assets y encabezados de seguridad.

---

## 9. Contenido Pendiente de Confirmación

- **Datos de contacto:** Teléfono directo y direcciones físicas exactas de los predios (marcados en la interfaz como *"pendientes de confirmación"*).
- **Fotografía corporativa final:** Imágenes reales en alta resolución de las operaciones en Puerto Quetzal y Santo Tomás de Castilla.
