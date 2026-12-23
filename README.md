# ¿Quién paga la Ley de Rescate Económico?

Sitio estático con una guía ciudadana, un mapa de Cali y los datos de una investigación sobre la incidencia de la Ley de Rescate Económico de Colombia (PL 477 de 2026 Cámara, 328 de 2026 Senado).

**Publica:** [Koinos Lab](https://labkoinos.github.io/).

**Autor:** Pablo Angarita Villa, politólogo especialista en desarrollo territorial y gestión pública.

**Fecha de corte:** 22 de diciembre de 2026. El Congreso aprobó la ley el 21 de diciembre; a la fecha de corte faltaba la sanción presidencial.

## Contenido

| Archivo | Qué contiene |
| --- | --- |
| `index.html` | Guía ciudadana y acceso a los documentos |
| `mapa-cali.html` | Mapa interactivo de las 22 comunas, con cinco capas |
| `metodologia.html` | Seis cruces de datos y literatura latinoamericana |
| `docs/fase-1-quien-paga.pdf` | Informe de la Fase 1 |
| `docs/fase-2-anexo-empirico.pdf` | Anexo técnico completo de la Fase 2 |
| `favicon.svg` | Ícono de Koinos Lab |
| `data/matriz-incidencia.csv` | Cifras principales, con fuente y tipo de dato |

## Publicar en GitHub Pages

1. Sube el contenido de esta carpeta a la raíz del repositorio, sin cambiar los nombres.
2. En GitHub, abre **Settings → Pages**.
3. En **Source**, elige **Deploy from a branch**; luego, la rama `main` y la carpeta `/ (root)`.
4. Guarda. GitHub muestra la dirección del sitio cuando termina.

No requiere compilación. Para probarlo en tu equipo, abre una terminal en la carpeta y ejecuta:

```
python -m http.server 8000
```

Luego visita `http://localhost:8000`. El mapa necesita internet para cargar Leaflet y OpenStreetMap.

## Datos

`data/matriz-incidencia.csv` está en UTF-8, separado por comas y con punto decimal.

| Columna | Significado |
| --- | --- |
| `id` | Identificador de la fila |
| `dimension` | Tema |
| `indicador` | Qué se mide |
| `valor` | Número |
| `unidad` | Unidad de medida |
| `periodo` | Año o fecha del dato |
| `ambito` | Grupo o territorio |
| `tipo_dato` | `norma`, `oficial`, `estimacion_externa`, `calculo_propio` o `supuesto` |
| `fuente` y `url` | Origen del dato |
| `nota` | Condiciones de lectura |

«Billones» significa millones de millones de pesos.

## Actualizar el mapa

Los límites de las comunas vienen de IDESC y están simplificados dentro de `mapa-cali.html`. Para usar otra versión, sube el GeoJSON en WGS84 y escribe su nombre en `GEOJSON_OFICIAL_URL`. Los niveles por comuna están en `comunasData`.

## Límites

- El mapa es una **estimación cualitativa, pendiente de cruce SUI–DANE**. Usa datos de estrato y Sisbén III de 2015.
- La carga por grupos de hogares corresponde al texto de la Cámara, anterior a la conciliación.
- Los cálculos propios son estáticos y no predicen cambios de conducta.
- `IVA Cero` es un piloto para personas y municipios seleccionados, no una devolución nacional.

## Fuentes principales

- [Gaceta 2041, informe de conciliación](https://www.minhacienda.gov.co/w/ley-rescate-economico-informe-conciliacion-texto-definitivo)
- [Texto conciliado](https://www.camara.gov.co/wp-content/uploads/2026/12/proyectos-ley/publicaciones/proyecto-36548/FINAL-TEXTO-CONCILIADO_20_12_26_9-PM-1.pdf)
- [DANE](https://www.dane.gov.co/), [CARF](https://www.carf.gov.co/documents/d/guest/pronunciamiento-ley-de-rescate-economico) y [datos.gov.co](https://www.datos.gov.co/)
- [La Silla Vacía](https://www.lasillavacia.com/silla-nacional/asi-quedo-la-tributaria-de-abelardo-cuanto-recoge-y-cuanto-le-toca-a-usted/), carga por grupos para 2028
- Observatorio Fiscal de la Universidad Javeriana, citado en prensa
- [IDESC, Alcaldía de Cali](https://idesc.cali.gov.co/); mapa base de [OpenStreetMap](https://www.openstreetmap.org/copyright)
