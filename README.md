# VigíaCam — Versión 100% HTML + PWA (Sin Servidor)

Esta carpeta contiene la aplicación completa en **solo 4 archivos estáticos** (`index.html`, `manifest.json`, `sw.js`, `icon.svg`). **No necesita Node.js ni ningún servidor backend** para funcionar.

---

## Cómo abrirla y compartirla en celulares en 30 segundos

Como Android (Chrome) e iPhone (Safari) requieren **HTTPS** para abrir la cámara y permitir instalar la PWA, la forma más rápida de usarla es subir esta carpeta a un hosting estático gratuito:

### Opción 1 (La más fácil — Sin crear código ni terminal): Netlify Drop
1. Entra a **https://app.netlify.com/drop** desde tu PC.
2. Arrastra y suelta la carpeta `vigia-cam-html-pwa` completa en la página.
3. En 5 segundos te dará un enlace `https://tu-app.netlify.app`.
4. Envíate ese enlace por WhatsApp a los dos celulares e instálala como App (**Instalar App** / *Agregar a pantalla de inicio*).

### Opción 2: GitHub Pages / Vercel / Cloudflare Pages
Sube los 4 archivos (`index.html`, `manifest.json`, `sw.js`, `icon.svg`) a cualquier repositorio y activa GitHub Pages (todas las rutas son relativas `./`, así que funciona en cualquier subcarpeta).

---

## Cómo usarla (sin videollamada)

1. **Celular 1 (Cámara)**: abre el enlace → **Usar como Cámara** → toca **Iniciar Cámara de Vigilancia**. Te mostrará un **código de 6 letras** y un **código QR**.
2. **Celular 2 (Monitor)**: escanea el QR (o abre el mismo enlace → **Usar como Monitor** e ingresa el código). Verás en vivo lo que capta el Celular 1 **sin activar tu cámara ni micrófono**, tanto en la misma red Wi-Fi como desde datos móviles 4G/5G.
