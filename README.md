# clonammsly

Clon estático y fiel de la portada **ammly**, con todas sus animaciones.

Funciona **100% sin conexión**: las librerías de animación y la tipografía están
incluidas en el repositorio, no se cargan desde ningún CDN externo.

## Contenido

```
index.html                 La página (HTML + CSS + JS en línea)
js/                        GSAP, ScrollTrigger, SplitText y Lenis (animaciones)
fonts/                     Inter Tight (woff2) + su CSS @font-face local
img/                       Imágenes de la página
```

## Cómo verla en local

```bash
python3 -m http.server 8137
```

Y abre <http://127.0.0.1:8137> en el navegador.

## Notas

- El formulario de alta de email llama a endpoints de backend (`/api/*`) que no
  forman parte de este clon estático; mostrará un aviso de "sin conexión".
- El acortador y las estadísticas de la página son demostraciones que corren
  por completo en el navegador.
