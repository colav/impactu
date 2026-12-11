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

Filtros más comunes: `columna=valor` (igualdad; repetido significa «cualquiera de estos»), `columna__no=valor` (excluir), `columna=__null__` (sin información), `columna__gte` y `columna__lte` (rangos) y `columna__contiene=texto` (búsqueda de texto, de 3 a 100 caracteres). Las columnas que se pueden usar están en el catálogo; un parámetro que no existe da error 400.

## Ejemplos

**1. Productos con un autor en un departamento, por años** (departamento y años como filtros):

```bash
curl -s -G "$API/datos/productos" --data-urlencode state=Antioquia \
  --data-urlencode year_published__gte=2020 --data-urlencode year_published__lte=2024 --data-urlencode max=20
```

**2. Productos por tipo** (el valor es el nombre del tipo; `__null__` es «Sin información»):

```bash
curl -s -G "$API/datos/productos" --data-urlencode "type=Tesis de pregrado" --data-urlencode max=20
curl -s -G "$API/datos/productos" --data-urlencode "type=__null__" --data-urlencode max=20
```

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
| Filas por descarga CSV | 1.000.000 por archivo |
| Tamaño por descarga | 300 MB estimados sin comprimir |
| Descargas grandes (más de 10.000 filas) | 2 a la vez en total y 1 por visitante |

Antes de descargar, `GET /datos/<tema>/csv/estimar` (con los mismos filtros) dice cuántas filas y megabytes serían. Si se pasa de un tope, use más filtros —por ejemplo, un rango de años— y descargue por partes.

## Errores

La respuesta de error trae un mensaje y un tipo: `validacion` (400 o 404: corrija la consulta), `limite` (429: espere los segundos que indica `Retry-After`), `pesada` (503: pida menos columnas o filtre más) y `servidor` (500 o 503: el servicio está ocupado; reintente más tarde).

## Referencia completa

Todos los parámetros, el formato de cada respuesta y más ejemplos están en la referencia completa de la API de ImpactU. Para las reglas de los datos, vea [reglas de territorio y conteo](reglas_territorio_y_conteo.md).
