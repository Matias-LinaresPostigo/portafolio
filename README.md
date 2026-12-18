# Portafolio de Matias Linares Postigo

Sitio estático de una sola página con perfil, proyectos y contacto. Sin dependencias: solo HTML, CSS y JavaScript.

## Ver en local

Abre `index.html` en el navegador, o sirve la carpeta:

```bash
python -m http.server 8000
```

Luego entra a `http://localhost:8000`.

## Publicar en GitHub Pages

1. Crea el repositorio `portafolio` en la cuenta `Matias-LinaresPostigo`.
2. Sube estos archivos a la rama principal.
3. En **Settings → Pages**, elige **Deploy from a branch**, rama `main` / `/root`.
4. La URL es `https://matias-linarespostigo.github.io/portafolio/` (ya configurada en **Settings → Pages**, rama `main` / `/root`).

## Estructura

- `index.html` — contenido y semántica.
- `styles.css` — tema oscuro, layout responsive y animaciones.
- `script.js` — menú móvil, año del footer y revelado al hacer scroll.
