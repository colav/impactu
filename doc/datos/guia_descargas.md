# Guía de descargas

Cómo descargar datos de ImpactU con filtros, y cómo relacionar los archivos en Excel y Power BI. Si quiere que Excel o Power BI **se actualicen solos** con cada versión nueva de los datos, vea la guía [Conectar Excel y Power BI](conectar_excel_power_bi.md).

## 1. Descargar con filtros

1. En la sección **Datos**, elija el tema (por ejemplo Productos).
2. Aplique filtros. El número total de registros aparece arriba de la tabla. Los más usados en Productos:
   - **Año de publicación** (no hay filtro por fecha exacta ni por DOI; el DOI es una columna que puede descargar).
   - **Tipo de producto**: la clasificación de ImpactU (columna `impactu_type`), con 25 tipos —artículo de revista, tesis de pregrado, tesis de posgrado, capítulo de libro, libro, conjunto de datos y otros— más «Sin información». Junto a cada tipo el visor muestra cuántos productos tiene; cerca de una cuarta parte no tiene tipo (ver [cobertura y calidad](cobertura_y_calidad.md)).
   - **Acceso abierto**: Dorado, Verde, Híbrido, Bronce, Diamante, Cerrado, Desconocido o Sin información.
   - **Departamento y ciudad** de la institución de algún autor (ver [reglas de territorio y conteo](reglas_territorio_y_conteo.md)).
   - **Institución, facultad, departamento o grupo**: escriba el nombre y elíjalo de la lista; hay un selector para Instituciones, otro para Facultades, otro para Departamentos y otro para Grupos. La casilla **Incluir grupos, facultades y departamentos** decide si se cuentan también las dependencias (ver más abajo).

   Los conteos junto a cada opción incluyen siempre el grupo **Sin información**, para que la suma coincida con el total. No hay filtros por ID: la clave de cada registro viene en el archivo.
3. Si quiere ordenar, pulse el **encabezado** de la columna: una vez para ascendente, otra para descendente y otra para quitar el orden. El archivo que descargue sale con el mismo orden.
4. Con el menú **Columnas** elija las que quiere ver y descargar; allí están también **Seleccionar todas** y **Quitar todas**. Al abrir un tema ya vienen marcadas **todas las columnas** del diccionario (quite las que no necesite). La clave del tema y el título van siempre.
5. Pulse **Descargar CSV**. Si el archivo es grande, el visor le avisa cuántas filas y megabytes son y le pide **confirmar la descarga**.
6. Para cargar la consulta en Excel o Power BI y mantenerla actualizada, pulse **Conectar con Excel o Power BI**: muestra todos los archivos de la consulta con sus direcciones, y los scripts para pegar (ver [Conectar Excel y Power BI](conectar_excel_power_bi.md)).

El archivo se llama `impactu_<tema>_<filtros>_<fecha>.csv`, donde `<fecha>` es la fecha de corte de los datos.

### Formato del archivo

- CSV con codificación **UTF-8** y una marca al inicio, para que Excel muestre bien tildes y eñes.
- Los saltos de línea dentro de una celda se reemplazan por un espacio, para que cada registro ocupe una sola línea.
- Los textos que empezarían con `=`, `+`, `-` o `@` llevan un apóstrofo delante, para que Excel no los trate como fórmulas.
- Hay dos opciones de separador: **coma** (por defecto) y **punto y coma**. Si su Excel está en español y usa el punto y coma como separador de listas, marque la casilla **Para Excel en español (punto y coma)**, junto a los botones de descarga: el visor la recuerda en su navegador y la aplica al archivo principal, a las tablas relacionadas y al diccionario.

## 2. Descargar también las tablas relacionadas

Un archivo principal tiene una fila por registro (por ejemplo, por producto). Los datos que se repiten, como los autores de un producto, van en **tablas relacionadas**. Junto a **Descargar CSV** está el botón **Descargar tablas relacionadas**: abre una lista con las tablas disponibles del tema, cada una con sus filas y megabytes estimados, usando los **mismos filtros** que aplicó en la vista. Marque las que quiere y el visor las descarga una por una, como archivos aparte; si hay otras descargas en curso, espera su turno y le muestra la cuenta regresiva. Las tablas que no caben en los topes aparecen desactivadas, con el motivo. Su navegador puede pedirle permiso para descargar varios archivos seguidos. Cada tabla trae en la primera columna la clave del registro principal.

| En Productos | Qué trae | Clave para unir |
|---|---|---|
| Autores | Una fila por producto y autor, con `position`, `full_name`, `person_id` y `role` | `work_id` |
| Afiliaciones de los autores | Una fila por producto, autor e institución | `work_id` (y `position` para saber el autor) |
| Tipos | Tipo de producto en cada clasificación | `work_id` |
| Tópicos | Tópicos del producto, con su puntaje, campo y dominio | `work_id` |
| Títulos | Títulos del producto, uno por idioma o fuente | `work_id` |
| Identificadores externos | Identificadores del producto en otros sistemas (DOI, OpenAlex, entre otros) | `work_id` |

Si prefiere no descargar uno por uno, **Conectar con Excel o Power BI** lista todas las tablas de la consulta de una vez, con sus direcciones y, si alguna pasa del máximo, partida por años (ver [Conectar Excel y Power BI](conectar_excel_power_bi.md)).

Los demás temas tienen sus propias tablas relacionadas; el [diccionario](diccionario/README.md) las lista. En la sección **Documentación** de la página principal de Datos, el botón **Diccionario de datos** descarga en un CSV todas las columnas de todos los temas; sus dos primeras líneas traen la licencia y una nota para relacionar los archivos. Los títulos, los nombres alternativos y los identificadores externos también se descargan como tablas relacionadas; los resúmenes se ven en la ficha de cada registro pero no se descargan por separado.

## 3. Abrir los archivos en Excel

**Con la casilla «Para Excel en español (punto y coma)» marcada** (Excel con configuración regional en español), puede abrir el archivo con doble clic: las columnas quedan separadas y las tildes y eñes se ven bien.

**Si descargó con coma**, no haga doble clic:

1. Abra Excel y vaya a **Datos > Obtener datos > Desde un archivo > Desde texto o CSV**.
2. Elija el archivo. En «Origen del archivo» deje **65001: Unicode (UTF-8)**.
3. En «Delimitador» elija **Coma**.
4. Pulse **Cargar**. Repita con cada archivo; cada uno queda en su propia hoja.

**Una hoja de Excel admite 1.048.576 filas.** Los archivos con más filas (es normal en las tablas relacionadas: varios autores por producto) solo sirven en **Power Query o Power BI**; en una hoja de Excel se cortarían. Si su descarga supera ese número, agregue filtros (por ejemplo, por año) o cárguela en Power Query.

## 4. Ejemplo: productos de Medellín y sus autores

Queremos los productos de un año cuyos autores están afiliados a instituciones de Medellín, con la lista de autores y las instituciones. Usamos un año porque **todo Medellín no cabe en una hoja de Excel**: con la versión de los datos al 2026-11-20, Medellín suma más de 300.000 productos y más de 3,2 millones de filas de autores, y una hoja admite 1.048.576. Con **2023** son unos 16.700 productos, 294.000 filas de autores y 354.000 de afiliaciones: las dos tablas relacionadas se cargan mejor en Power Query o Power BI que en una hoja de Excel. **Cuando su filtro pasa del máximo por archivo, divídalo por años** (por ejemplo, un año por descarga o tres años por descarga) y junte los archivos después en Power Query. Para un rango largo, como 2016–2026, es más cómodo **Conectar con Excel o Power BI**, que arma las partes por usted: ese ejemplo, completo, está en [Conectar Excel y Power BI](conectar_excel_power_bi.md).

**Paso 1 — Filtrar y descargar los productos.** En Productos, filtre **Ciudad de la institución de un autor = Medellín** y **Año de publicación = 2023** (desde 2023 hasta 2023). Descargue el archivo principal, que trae la columna `work_id`.

**Paso 2 — Descargar las tablas relacionadas.** Con los mismos filtros pulse **Descargar tablas relacionadas** y marque **Autores** y **Afiliaciones de los autores**.

- *Autores:* `work_id`, `position`, `full_name`, `person_id`, `role`. Una fila por autor de cada producto.
- *Afiliaciones de los autores:* `work_id`, `position`, `person_id`, `affiliation_id`, `affiliation_name`.

> La tabla de afiliaciones trae *todas* las instituciones de esos autores, no solo las de Medellín: el filtro selecciona productos, no instituciones. Para quedarse solo con las de Medellín, descargue el tema **Instituciones y grupos** con el filtro **Ciudad = Medellín** (trae `affiliation_id`) y úselo en el paso 4.

**Paso 3 — Comprobar.** Las tres descargas deben tener el mismo número de productos distintos: cada `work_id` de los autores y de las afiliaciones aparece en el archivo de productos, y viceversa.

**Paso 4 — Unir en Power Query (Excel o Power BI).**

1. Cargue los archivos como consultas (Datos > Obtener datos > Desde texto o CSV > **Transformar datos**). Revise que las columnas de clave (`work_id`, `person_id`, `affiliation_id`) tengan tipo **Texto**.
2. Para ver los autores de cada producto: en la consulta de productos, **Inicio > Combinar consultas > Combinar**; elija la consulta de autores, marque `work_id` en las dos y deje el tipo de unión **Izquierda externa**. Expanda las columnas que necesite.
3. Para que el autor coincida con su afiliación, cree en las consultas «Autores» y «Afiliaciones de los autores» una columna personalizada que junte las dos partes de la clave: `[work_id] & "|" & Text.From([position])`. Combine las dos consultas por esa columna.
4. Para quedarse solo con las instituciones de Medellín, combine «Afiliaciones de los autores» con la consulta de instituciones por `affiliation_id` con unión **Interna**.

**Paso 4 alternativo — Relaciones en Power BI.** En vez de combinar, cargue las tablas y vaya a **Vista de modelo**: relacione `work_id` de productos con `work_id` de autores (uno a varios) y `affiliation_id` de instituciones con `affiliation_id` de afiliaciones (uno a varios). Como la unión autor–afiliación necesita dos columnas, cree la columna combinada del punto 3 y relacione por ella. Después puede construir tablas y gráficos con campos de cualquiera de las tablas.

## Filtrar por institución: con o sin dependencias

(Más explicación en [reglas de territorio y conteo](reglas_territorio_y_conteo.md).)

Al filtrar Productos o Personas por **institución, facultad, departamento o grupo**, el visor incluye por defecto los **grupos, facultades y departamentos** de esa institución, igual que la cifra que muestra el perfil de ImpactU. La casilla **Incluir grupos, facultades y departamentos** viene marcada; si la desmarca, el filtro cuenta solo la **afiliación directa**. Por ejemplo, para la Universidad de Antioquia el filtro da unos 140.000 productos con dependencias y unos 129.000 solo con la afiliación directa.

## 5. Topes de descarga

- Hay un **máximo de filas por descarga**; el visor le avisa el número exacto antes de descargar. Hoy es de **5.000.000 de filas por archivo** (principal o relacionada) y un tamaño máximo de **400 MB** sin comprimir (estos valores pueden cambiar; el visor siempre muestra los vigentes). Si su filtro lo supera, agregue filtros —por ejemplo, un rango de años— y descargue por partes, o use **Conectar con Excel o Power BI**, que parte por años las tablas que no caben.
- Las descargas grandes (más de 10.000 filas) se limitan para que todos puedan usar el visor: **una a la vez por persona** y dos en total. Si no hay cupo, ImpactU **lo hace esperar hasta 2 minutos**: el visor muestra la cuenta regresiva y reintenta. Si pasa ese tiempo, o si hay demasiadas descargas en espera, aparece un aviso de que hay otras descargas en curso: espere unos minutos y vuelva a intentarlo.
- Para lo demás, el visor limita la cantidad de consultas por minuto; si lo alcanza, espere unos segundos.
- Si carga varias tablas en Power BI o Excel y alguna falla o tarda, vea «Si una tabla tarda o falla» en [Conectar Excel y Power BI](conectar_excel_power_bi.md#5-si-una-tabla-tarda-o-falla).

## 6. Consejos

- Descargue siempre con la **misma versión**: la fecha de corte está en el nombre de los archivos. Si cambia la versión entre dos descargas, las claves de una pueden no coincidir con las de la otra.
- Antes de interpretar una cifra, lea las [limitaciones](fuentes_y_limitaciones.md): por ejemplo, el filtro por ciudad no incluye productos sin afiliación de autores.
