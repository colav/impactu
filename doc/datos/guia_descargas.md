# Guía de descargas

Cómo descargar datos de ImpactU con filtros, y cómo relacionar los archivos en Excel y Power BI.

## 1. Descargar con filtros

1. En la sección **Datos**, elija el tema (por ejemplo Productos).
2. Aplique filtros: año, tipo de acceso, ciudad, institución, etc. El número total de registros aparece arriba de la tabla.
3. Con el menú **Columnas** elija las que quiere ver y descargar. Hay opciones para seleccionar todas o quitar todas. La clave del tema y el título van siempre.
4. Pulse **Descargar CSV**. Si el archivo es grande, el visor le avisa cuántas filas y megabytes son y le pide **confirmar la descarga**.

El archivo se llama `impactu_<tema>_<filtros>_<fecha>.csv`, donde `<fecha>` es la fecha de corte de los datos.

### Formato del archivo

- CSV con codificación **UTF-8** y una marca al inicio, para que Excel muestre bien tildes y eñes.
- Los saltos de línea dentro de una celda se reemplazan por un espacio, para que cada registro ocupe una sola línea.
- Los textos que empezarían con `=`, `+`, `-` o `@` llevan un apóstrofo delante, para que Excel no los trate como fórmulas.
- Hay dos opciones de separador: **coma** (por defecto) y **punto y coma**. Si su Excel está en español y usa el punto y coma como separador de listas, elija punto y coma o use la importación de la sección 3.

## 2. Descargar también las tablas relacionadas

Un archivo principal tiene una fila por registro (por ejemplo, por producto). Los datos que se repiten, como los autores de un producto, van en **tablas relacionadas**: el visor las ofrece con los **mismos filtros** que usó en el archivo principal. Cada una trae en la primera columna la clave del registro principal.

| En Productos | Qué trae | Clave para unir |
|---|---|---|
| Autores | Una fila por producto y autor, con `position`, `full_name`, `person_id` y `role` | `work_id` |
| Afiliaciones de los autores | Una fila por producto, autor e institución | `work_id` (y `position` para saber el autor) |
| Tipos | Tipo de producto en cada clasificación | `work_id` |
| Tópicos | Tópicos del producto, con su puntaje, campo y dominio | `work_id` |

Los demás temas tienen sus propias tablas relacionadas; el [diccionario](diccionario/README.md) las lista. Títulos, nombres y resúmenes se ven en la ficha de cada registro pero no se descargan por separado.

## 3. Abrir los archivos en Excel

1. No haga doble clic en el archivo. Abra Excel y vaya a **Datos > Obtener datos > Desde un archivo > Desde texto o CSV**.
2. Elija el archivo. En «Origen del archivo» deje **65001: Unicode (UTF-8)**.
3. En «Delimitador» elija **Coma** (o **Punto y coma**, si descargó con esa opción).
4. Pulse **Cargar**. Repita con cada archivo; cada uno queda en su propia hoja.

Una hoja de Excel admite 1.048.576 filas. Las tablas relacionadas suelen tener más filas que la principal (varios autores por producto), así que para volúmenes grandes conviene usar Power Query o Power BI y no cargarlas en hojas.

## 4. Ejemplo: productos de Medellín y sus autores

Queremos los productos cuyos autores están afiliados a instituciones de Medellín, con la lista de autores y las instituciones.

**Paso 1 — Filtrar y descargar los productos.** En Productos, filtre **Ciudad de la institución de un autor = Medellín**. Descargue el archivo principal. Tendrá, entre otras, la columna `work_id`.

**Paso 2 — Descargar los autores.** Con el mismo filtro, descargue la tabla relacionada **Autores**. Columnas: `work_id`, `position`, `full_name`, `person_id`, `role`. Cada fila es un autor de un producto.

**Paso 3 — Descargar las afiliaciones de los autores.** Con el mismo filtro, descargue **Afiliaciones de los autores**. Columnas: `work_id`, `position`, `person_id`, `affiliation_id`, `affiliation_name`.

> Esta tabla trae *todas* las instituciones de esos autores, no solo las de Medellín: el filtro selecciona productos, no instituciones. Para quedarse solo con las de Medellín, descargue el tema **Instituciones y grupos** con el filtro **Ciudad = Medellín** (trae `affiliation_id`) y úselo en el paso 4.

**Paso 4 — Unir en Power Query (Excel o Power BI).**

1. Cargue los cuatro archivos como consultas (Datos > Obtener datos > Desde texto o CSV > **Transformar datos**). Revise que las columnas de clave (`work_id`, `person_id`, `affiliation_id`) tengan tipo **Texto**.
2. Para ver los autores de cada producto: en la consulta de productos, **Inicio > Combinar consultas > Combinar**; elija la consulta de autores, marque `work_id` en las dos y deje el tipo de unión **Izquierda externa**. Expanda las columnas que necesite.
3. Para que el autor coincida con su afiliación, cree en las consultas «Autores» y «Afiliaciones de los autores» una columna personalizada que junte las dos partes de la clave: `[work_id] & "|" & Text.From([position])`. Combine las dos consultas por esa columna.
4. Para quedarse solo con las instituciones de Medellín, combine «Afiliaciones de los autores» con la consulta de instituciones por `affiliation_id` con unión **Interna**.

**Paso 4 alternativo — Relaciones en Power BI.** En vez de combinar, cargue las tablas y vaya a **Vista de modelo**: relacione `work_id` de productos con `work_id` de autores (uno a varios) y `affiliation_id` de instituciones con `affiliation_id` de afiliaciones (uno a varios). Como la unión autor–afiliación necesita dos columnas, cree la columna combinada del punto 3 y relacione por ella. Después puede construir tablas y gráficos con campos de cualquiera de las tablas.

## 5. Topes de descarga

- Hay un **máximo de filas por descarga**; el visor le avisa el número exacto antes de descargar. Hoy es de 500.000 filas para el archivo principal y de 3.000.000 para una tabla relacionada, con un tamaño máximo cercano a 300 MB sin comprimir. Si su filtro lo supera, agregue filtros (por ejemplo, por año) y descargue por partes.
- Las descargas grandes se limitan para que todos puedan usar el visor: **una descarga grande a la vez por persona** y un número reducido en total. Si hay otras en curso, el visor le dice cuántos segundos esperar.
- Para lo demás, el visor limita la cantidad de consultas por minuto; si lo alcanza, espere unos segundos.

## 6. Consejos

- Descargue siempre con la **misma versión**: la fecha de corte está en el nombre de los archivos. Si cambia la versión entre dos descargas, las claves de una pueden no coincidir con las de la otra.
- Antes de interpretar una cifra, lea las [limitaciones](fuentes_y_limitaciones.md): por ejemplo, el filtro por ciudad no incluye productos sin afiliación de autores.
