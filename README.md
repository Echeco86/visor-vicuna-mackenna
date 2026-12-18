# Consulta urbanística · Vicuña Mackenna (demo)

Visor web para consultar, terreno por terreno, qué permite el Código de Urbanización de Vicuña Mackenna (Ord. 1067/2015): cuánto se puede construir, qué hay que dejar libre, para qué actividades se puede usar y si se puede dividir. Incluye volumen 3D orientativo con retiros.

**Ver online:** https://echeco86.github.io/visor-vicuna-mackenna/

Es una demostración. Información orientativa: no reemplaza al certificado de uso del suelo ni a la consulta en la oficina municipal.

## Diseño
Colores y tipografía de la página de la Municipalidad (mvm.gob.ar): turquesa #2DB9BA como acento, petróleo #0A4D69 en botones y en el 3D, azul pizarra #4C6085 para el texto, fondo #F9FBFF y tarjetas blancas con esquinas de 12 px. En textos chicos el turquesa se oscurece a #177A7B para que se lea bien (contraste 5:1). Tipografías: Raleway para títulos y Fira Sans para el texto, las mismas del sitio (Google Fonts; sin internet se usan las del sistema).

La ficha se lee en tres tarjetas: **1 · Tu terreno** (designación, superficie, zona, nomenclatura y cuenta), **2 · Lo principal** (cuánto se puede construir, altura, ocupación y subdivisión) y **3 · En detalle**, con pestañas Construir, Usos (incluye el patrón de actividades económicas) y Técnico. Los botones del 3D, imprimir y copiar enlace, y la leyenda del 3D, están sobre el mapa.

## Fuentes
- Zonificación y patrones de actividades económicas: Mapas Córdoba (IDECOR).
- Parcelario: Catastro de la Provincia de Córdoba (2019). Se publican solo nomenclatura, número de cuenta, designación oficial y superficie.
- Mapa de fondo: Argenmap (IGN).

## Archivos
| Archivo | Contenido |
|---|---|
| `index.html`, `app.js`, `estilos.css` | La aplicación (sitio estático, sin servidor) |
| `config.js` | Títulos, aviso, colores, patrones y terreno de ejemplo |
| `datos/` | Parcelas, normativa por zona y patrones, generados por el script |
| `fuentes/` | Capas de zonificación y patrones, y `exportar_visualizador.py`, que genera `datos/` |
| `vendor/` | MapLibre GL JS 4.7.1 y qrcode-generator 1.4.4 |

## Actualizar los datos
```
pip install pyshp shapely numpy
python fuentes/exportar_visualizador.py fuentes/vic_mack_zonificacion.json fuentes/vic_mack_patron.json ruta/parcelas.shp
```
El script escribe en `Visualizador/datos` relativo a la carpeta superior; si se corre desde este repositorio, copiar después la carpeta generada a `datos/`.

Hecho por Físico Político.
