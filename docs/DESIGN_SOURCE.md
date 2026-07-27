# Design Source: Ruta C — Logística Premium

## Overview
Este documento detalla la fuente de verdad visual y el sistema de diseño implementado para el prototipo corporativo de **CONSERSA**, basado en la **Ruta C — Logística Premium** exportada desde Google Stitch.

## Visual Direction Principles
- **Estética Editorial Corporativa:** Composición espaciosa, amplia en márgenes superiores e inferiores, sobria y silenciosa visualmente.
- **Tipografía Dual:**
  - **IBM Plex Sans:** Utilizada exclusivamente para titulares (`display-lg`, `headline-lg`, `headline-md`, `label-bold`). Transmite un carácter técnico, estructurado y corporativo.
  - **Inter:** Utilizada para textos de cuerpo (`body-lg`, `body-md`, `label-sm`) debido a su alta legibilidad en párrafos extensos y datos.
- **Paleta de Color (Maritime Industrial Standard):**
  - `Navy Deep (#001A35)`: Fondo de header, footer, bloques principales y hero.
  - `Primary Navy (#002B5C)`: Botones primarios, titulares y acentos de navegación.
  - `Safety Yellow (#FFD700 / #FFDD00)`: Acento de alta visibilidad para CTAs principales, bordes superiores de tarjetas al hacer hover y badges institucionales.
  - `Gris Industrial (#212529)` & `Text Muted (#43474F)`: Texto principal sobre fondos claros.
  - `Background (#F8F9FA)` & `Surface Alt (#EDF0F2)`: Fondos claros con contraste sutil.
  - `Blanco (#FFFFFF)`: Superficies de tarjetas y texto sobre navy.

## Components & Layout Guidelines
1. **Hero Cinematic:**
   - Reproducción de video portuario en bucle (`autoplay`, `muted`, `loop`, `playsinline`).
   - Gradient overlay suave para garantizar contraste tipográfico.
   - Respeto a `prefers-reduced-motion` mostrando imagen poster estática.
2. **Cards & Containers:**
   - Bordes finos (`1px solid #DEE2E6`).
   - Ausencia de sombras pesadas o difusas (principios B2B industrial).
   - Animación de subrayado en amarillo (`#FFD700`) de 4px al hacer hover en tarjetas de servicio.
3. **Navegación:**
   - Header fijo con fondo translúcido y desenfoque `backdrop-filter`.
   - Botón CTA prominente hacia la plataforma externa (`https://www.consersa-gua.com/`).
   - Menú móvil desplegable con bloqueo de scroll, trampa de foco y soporte para tecla `Escape`.
