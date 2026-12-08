# Miketronic Web

Web oficial de **Miketronic**, portfolio profesional de electrónica automotriz, diagnosis, programación, reparación de módulos y cerrajería. El sitio usa HTML, CSS y JavaScript y se publica con GitHub Pages en un dominio personalizado.

## Páginas

- [Inicio](https://miketronic.es/) — presentación, especialidades, proyectos, contenidos recientes y contacto.
- [Servicios](https://miketronic.es/servicios/) — información ampliada sobre los servicios de electrónica automotriz.
- [MT ODIS Project Finder](https://miketronic.es/mt-odis-project-finder/) — ficha del buscador offline de proyectos ODIS para vehículos del grupo VAG, con captura, funciones, requisitos y descarga para Windows. Las versiones del software tienen su [propio repositorio de publicaciones](https://github.com/miketronice/MT-OPF-Releases/releases).
- [Electromecánikos](https://www.electromecanikos.es/) — proyecto externo de divulgación y contenido técnico enlazado desde la portada.

## Estructura y mantenimiento

| Ruta | Contenido |
| --- | --- |
| [`index.html`](index.html) | Portada, tarjeta de MT ODIS Project Finder y sección de contacto. |
| [`servicios/index.html`](servicios/index.html) | Página de servicios. La ruta anterior, `servicios.html`, redirige a `/servicios/`. |
| [`mt-odis-project-finder/index.html`](mt-odis-project-finder/index.html) | Ficha del software, enlaces de descarga y metadatos de la página. |
| [`styles.css`](styles.css), [`script.js`](script.js) e [`icons.js`](icons.js) | Estilos compartidos, interacciones e iconos SVG locales. |
| [`content-config.js`](content-config.js) | Configuración de los contenidos destacados de la portada, incluida la galería de trabajos y el vídeo de YouTube. |
| [`assets/`](assets/) | Imágenes, iconos, favicons y recursos de las páginas. |
| [`sitemap.xml`](sitemap.xml), [`robots.txt`](robots.txt), [`site.webmanifest`](site.webmanifest) y [`CNAME`](CNAME) | Indexación, configuración del navegador y dominio personalizado. |

Para actualizar la descarga del software, comprueba el ejecutable en GitHub Releases y actualiza en la ficha el texto visible, el enlace y los datos estructurados de la versión. Si añades una página pública, incluye su URL canónica en el sitemap y revisa sus metadatos para buscadores y redes sociales.

## Vista previa local

Desde la raíz del repositorio, inicia un servidor estático con Python 3.

```sh
python -m http.server 8000
```

Abre [http://localhost:8000/](http://localhost:8000/) para comprobar las rutas y los recursos. La web se sirve directamente desde los archivos del repositorio y no requiere un paso de compilación.
