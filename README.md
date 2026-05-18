# Mis Apuntes

Convertí imágenes (PNG, JPG, WEBP, GIF, HEIC) a un PDF — una imagen por página.
Todo corre en el navegador: las fotos **no salen del dispositivo**.

→ Live: https://hpmaxi.github.io/misapuntes/

## Opciones

- Tamaño de página: A4 · Letter · A5
- Orientación: Auto · Vertical · Horizontal
- Ajuste: Encajar (contain) · Llenar (cover)
- Margen: 0–40 mm
- Calidad: 150 / 200 / 300 dpi

## Stack

- HTML/CSS/JS, sin build.
- [jsPDF 3.0.3](https://github.com/parallax/jsPDF) — generación del PDF.
- [heic2any 0.0.4](https://github.com/alexcorvi/heic2any) — decodificación HEIC/HEIF (lazy load).
- CDNs pineados con **SRI** (`integrity` + `crossorigin`).

## Deploy

GitHub Pages, branch `main`, carpeta `/` (raíz).
