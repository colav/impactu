# API de datos de ImpactU

Además del visor, ImpactU ofrece una **API pública y de solo lectura** para consultar y descargar los mismos datos desde un programa (Python, R, Power Query, `curl`) o desde un enlace. No necesita registro ni clave. Sirve para:

- repetir una consulta con los mismos filtros cada vez que haya una versión nueva de los datos,
- descargar archivos CSV sin abrir el visor,
- alimentar un tablero o una hoja de cálculo.

Todo lo que ve y descarga en el visor sale de esta API, con las mismas reglas: solo están las columnas y los filtros del [diccionario](diccionario/README.md), y los datos sensibles no se publican ([fuentes y limitaciones](fuentes_y_limitaciones.md)).

## Dirección base y temas

En los ejemplos, `$API` es la dirección base de la API de ImpactU; todas las rutas empiezan por `/datos`. Los temas son `productos`, `personas`, `afiliaciones`, `fuentes`, `proyectos`, `patentes`, `topicos` y `eventos`.

Los valores con espacios o tildes van codificados en la dirección. Con `curl`, la opción `-G --data-urlencode` lo hace por usted.

## Endpoints principales

| Ruta | Qué devuelve |
|---|---|
| `GET /datos/version` | Fecha de corte y de publicación de los datos |
| `GET /datos/catalogo` | Temas, columnas, etiquetas y filtros disponibles |
| `GET /datos/<tema>` | Filas del tema, con filtros, orden y páginas |
| `GET /datos/<tema>/conteos?by=<columna>` | Cuántos registros hay por valor de una columna |
| `GET /datos/<tema>/detalle?id=<clave>` | Un registro con sus listas (autores, tópicos…) |
| `GET /datos/<tema>/csv` | Descarga en CSV, con los mismos filtros |
| `GET /datos/<tema>/descargas` | Lista de todos los archivos CSV de una consulta (el tema y sus tablas relacionadas), con sus direcciones, y scripts de Power Query y Python |

Filtros más comunes: `columna=valor` (igualdad; repetido significa «cualquiera de estos»), `columna__no=valor` (excluir), `columna=__null__` (sin información), `columna__gte` y `columna__lte` (rangos) y `columna__contiene=texto` (búsqueda de texto, de 3 a 100 caracteres). Las columnas que se pueden usar están en el catálogo; un parámetro que no existe da error 400.

## Ejemplos

**1. Productos con un autor en un departamento, por años** (departamento y años como filtros):

```bash
curl -s -G "$API/datos/productos" --data-urlencode state=Antioquia \
  --data-urlencode year_published__gte=2020 --data-urlencode year_published__lte=2024 --data-urlencode max=20
```

**2. Productos por tipo** (la columna es `impactu_type`, «Tipo de producto» en el visor; el valor es el nombre del tipo y `__null__` es «Sin información»):

```bash
curl -s -G "$API/datos/productos" --data-urlencode "impactu_type=Tesis de pregrado" --data-urlencode max=20
curl -s -G "$API/datos/productos" --data-urlencode "impactu_type=__null__" --data-urlencode max=20
curl -s -G "$API/datos/productos/conteos" --data-urlencode by=impactu_type
```

La última consulta devuelve cuántos productos hay de cada tipo (26 grupos con la versión del 2026-11-20, desde «Artículo de revista», con 932.650, hasta «Programa de curso», con 3, más 770.139 sin tipo). El filtro `type` de Productos ya no existe: use `impactu_type`.

**3. Cuántos productos hay por año de publicación** (conteos):

```bash
curl -s -G "$API/datos/productos/conteos" --data-urlencode by=year_published --data-urlencode state=Antioquia
```

**4. Productos de una institución, con y sin sus grupos, facultades y departamentos** (reemplace el identificador por el de su institución):

```bash
curl -s -G "$API/datos/productos" --data-urlencode affiliation_id=<id-de-la-institucion> --data-urlencode max=20
curl -s -G "$API/datos/productos" --data-urlencode affiliation_id=<id-de-la-institucion> \
  --data-urlencode affiliation_id__dependencias=false --data-urlencode max=20
```

Para encontrar el identificador por nombre, use `GET /datos/afiliaciones/sugerir?q=<texto>` (de 3 a 100 caracteres); devuelve hasta 20 opciones con su `id`.

**5. CSV para Excel en español**, de los productos de Medellín de 2023 y de sus autores:

```bash
curl -s -G --compressed "$API/datos/productos/csv" --data-urlencode city=Medellín --data-urlencode year_published=2023 \
  --data-urlencode sep=punto_y_coma -o productos.csv
curl -s -G --compressed "$API/datos/productos/csv" --data-urlencode city=Medellín --data-urlencode year_published=2023 \
  --data-urlencode tabla=work_authors --data-urlencode sep=punto_y_coma -o autores.csv
```

`sep=punto_y_coma` es para Excel con configuración regional en español (sin él, el separador es la coma). El parámetro `tabla=` descarga una tabla relacionada con los mismos filtros; se une con el archivo principal por la clave (`work_id`). Cómo unir los archivos: [guía de descargas](guia_descargas.md).

**6. Todos los archivos de una consulta, para Excel o Power BI** (los productos de Medellín de 2016 a 2026 y sus tablas relacionadas):

```bash
curl -s -G "$API/datos/productos/descargas" --data-urlencode city=Medellín \
  --data-urlencode year_published__gte=2016 --data-urlencode year_published__lte=2026
```

Con los mismos filtros, orden (`sort`) y columnas (`fields`) de la vista, la respuesta trae:

- `archivos`: el tema y cada tabla relacionada, con su etiqueta, sus columnas, sus filas y tamaño estimados, y la lista de `partes`; cada parte tiene `url_csv` y `url_csv_excel` (con `sep=punto_y_coma`), el rango de años (`desde`, `hasta`) y sus filas. Si una tabla pasa del máximo por archivo, se parte por años (`year_published` en Productos, `year_init` en Proyectos, `year_filed` en Patentes) y puede haber una parte de registros sin año; la suma de las filas de las partes es el total de la tabla. Si el tema no tiene año y la consulta no cabe, no hay partes y viene una `sugerencia` de filtro.
- `relaciones`: qué columna de cada tabla se une con qué columna de otra (por ejemplo `work_authors.work_id` con `productos.work_id`), y su cardinalidad.
- `power_query` y `python`: scripts listos para pegar en «Consulta en blanco › Editor avanzado» de Excel o Power BI, o para ejecutar con `pandas`; cargan todos los archivos y unen las partes.
- `licencia` y `fecha_corte`.

Paso a paso para Excel y Power BI: [conectar Excel y Power BI](conectar_excel_power_bi.md). El visor muestra lo mismo en el botón **Conectar con Excel o Power BI**.

## Respuesta

Las filas llegan en JSON, con los datos y un bloque `meta` (total de registros, página y versión de los datos):

```json
{ "data": [ { "title": "Un título de ejemplo", "work_id": "…", "year_published": 2021 } ],
  "meta": { "count": 105751, "page": 1, "max": 20 } }
```

## Límites

| Límite | Valor |
|---|---|
| Consultas por minuto por visitante | 120 (no cuentan las respuestas que ya estaban guardadas) |
| Filas por página (`max`) | 10, 20, 50 o 100; se pueden recorrer hasta 100.000 filas |
| Filas por descarga CSV | 5.000.000 por archivo |
| Tamaño por descarga | 400 MB estimados sin comprimir |
| Descargas grandes (más de 10.000 filas) | 2 a la vez en total y 1 por visitante |
| Espera para una descarga | Hasta 2 minutos en cola; pasado ese tiempo, o con demasiadas descargas en cola, la petición se rechaza |

Antes de descargar, `GET /datos/<tema>/csv/estimar` (con los mismos filtros) dice cuántas filas y megabytes serían. Si se pasa de un tope, use más filtros —por ejemplo, un rango de años— o pida `GET /datos/<tema>/descargas`, que ya devuelve el archivo partido por años.

### La cola de descargas

Cuando una descarga grande no tiene cupo (hay otras en curso) o el servicio de datos está ocupado, la API **hace esperar la petición hasta 2 minutos** en vez de rechazarla de inmediato. Si pasa ese tiempo sin cupo, o si ya hay demasiadas descargas en espera, responde con error 429 o 503 (ver más abajo). Por eso una descarga grande puede tardar en empezar. Los programas que descargan varios archivos (Power Query, `pandas`) deben usar un tiempo de espera de varios minutos y cargar las tablas **una tras otra**, no en paralelo: el script de Power Query de `/descargas` ya trae un tiempo de espera de 15 minutos.

## Errores

La respuesta de error trae un mensaje y un tipo: `validacion` (400 o 404: corrija la consulta), `limite` (429: no hubo cupo después de la espera, o superó el límite por minuto; espere los segundos que indica `Retry-After` y vuelva a pedir), `pesada` (503: pida menos columnas o filtre más) y `servidor` (500 o 503: el servicio está ocupado; reintente más tarde).

## Referencia completa

Todos los parámetros, el formato de cada respuesta y más ejemplos están en la referencia completa de la API de ImpactU. Para las reglas de los datos, vea [reglas de territorio y conteo](reglas_territorio_y_conteo.md).
