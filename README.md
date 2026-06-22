# 🚗 Mantenimiento Vehicular — PWA

Aplicación web tipo **Progressive Web App (PWA)** para gestionar el mantenimiento de vehículos. Funciona completamente offline, se instala en Android, iPhone y PC, y se puede alojar gratis en **GitHub Pages**.

## ✨ Características

- **Dashboard inteligente** con semáforo de estado (🟢🟡🔴)
- **Múltiples vehículos** (incluye por defecto Fiat Fiorino y Ford EcoSport GNC)
- **Cambio de aceite** con intervalos configurables (km y meses)
- **Gestión de repuestos** (filtro aire, batería, frenos, GNC, etc.)
- **Registro de combustible / GNC** con cálculo de consumo y costo por km
- **Asistente inteligente** que sugiere próximos mantenimientos
- **Estadísticas** y reportes
- **Modo oscuro** y diseño mobile-first
- **Funciona 100% offline**
- **Instalable** como aplicación nativa

## 📲 Cómo instalarla

### En Android (Chrome / Edge)
1. Abre la app en el navegador
2. Toca los tres puntos ⋮ → **Instalar aplicación** o **Añadir a pantalla de inicio**

### En iPhone / iPad (Safari)
1. Abre la app
2. Toca el botón de compartir 📤
3. Selecciona **Añadir a pantalla de inicio**

### En Windows / Mac (Chrome / Edge)
1. Abre la app
2. Haz clic en el icono de instalación en la barra de direcciones

## 🚀 Despliegue en GitHub Pages (gratis)

1. Crea un repositorio nuevo en GitHub (ej: `mantenimiento-vehicular`)
2. Sube estos archivos:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - (Opcional: iconos)
3. Ve a **Settings → Pages**
4. En **Source** selecciona `Deploy from a branch` → `main` → `/ (root)`
5. ¡Listo! Tu app estará disponible en:  
   `https://tuusuario.github.io/mantenimiento-vehicular`

## 🛠️ Archivos incluidos

| Archivo          | Descripción                          |
|------------------|--------------------------------------|
| `index.html`     | Aplicación completa (todo en uno)    |
| `manifest.json`  | Configuración PWA                    |
| `sw.js`          | Service Worker (modo offline)        |
| `README.md`      | Esta documentación                   |

## 📦 Datos y privacidad

- Todos los datos se guardan **localmente** en tu navegador (IndexedDB + localStorage)
- No se envían datos a ningún servidor
- Puedes exportar / importar tus datos en formato JSON desde Ajustes

## 🔧 Personalización

- Edita `state.settings` en el código si quieres cambiar intervalos por defecto
- Puedes agregar más vehículos desde la app
- El intervalo de aceite es configurable desde la sección Aceite

## 📱 Tecnologías

- HTML + Tailwind CSS + JavaScript puro
- Service Worker + Web App Manifest
- 100% sin dependencias externas pesadas (excepto Tailwind CDN para el desarrollo)

---

**Desarrollado siguiendo el prompt original.**  
¡Listo para usar y desplegar!