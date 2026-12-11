# Conectar Excel y Power BI a los datos de ImpactU

Esta guía explica cómo armar una consulta en el visor de ImpactU y cargarla en **Excel** o **Power BI** para que se **actualice sola** cuando haya una versión nueva de los datos, sin volver a descargar archivos a mano. No hace falta saber programar ni tener cuenta.

Resumen:

1. Arme la consulta en la sección **Datos** (tema, filtros, orden y columnas).
2. Pulse **Conectar con Excel o Power BI**: el visor le muestra los archivos de esa consulta y sus direcciones.
3. Copie las direcciones (o el script de Power Query) y péguelas en Excel o Power BI.
4. Relacione las tablas y, cuando haya datos nuevos, actualice.

## 1. Armar la consulta en el visor

1. En **Datos**, abra el tema (Productos, Personas, Instituciones y grupos, Fuentes, Proyectos, Patentes, Tópicos o Eventos).
2. Aplique los **filtros**, el **orden** y las **columnas** que necesita (ver la [guía de descargas](guia_descargas.md)).
3. Pulse **Conectar con Excel o Power BI**. Se abre una página con la lista de archivos de esa consulta. La primera vez puede tardar hasta un minuto en prepararse; después es inmediata.

Para cada archivo la página muestra el número de filas y el tamaño estimado, y un botón **Copiar URL**. Además trae:

- **Cómo se relacionan los archivos**: qué clave une cada tabla con la principal.
- **Copiar script de Power Query** y **Copiar script de Python**, que cargan todos los archivos de una vez.
- **Copiar enlace de esta vista** y **Copiar URL de la API (JSON)**.
- La casilla **Para Excel en español (punto y coma)**, si su Excel usa el punto y coma como separador de listas.

Cada dirección devuelve los datos de esa consulta en CSV, con las mismas reglas del visor ([API de datos](api.md)). No pide clave ni registro. Si pide credenciales, elija **Anónimo**.

### Archivos que se parten solos

Hay un máximo de filas y de tamaño por archivo (hoy **5.000.000 de filas y 400 MB**; el visor muestra los vigentes). Si una tabla pasa del máximo, ImpactU la **parte por año** y la página muestra una dirección por cada parte, con su rango de años y sus filas. Los scripts de Power Query y de Python ya **unen las partes** en una sola tabla; si carga las direcciones a mano, cárguelas todas y únalas (en Power Query: **Anexar consultas**). Las partes nunca repiten filas, y la suma de sus filas es el total de la tabla.

Si un tema no tiene año (por ejemplo Personas) y la consulta no cabe, la página sugiere un filtro para acotarla, como departamento, ciudad o institución.

## 2. Ejemplo completo: producción de Medellín 2016–2026

Queremos los productos cuyos autores están en instituciones de Medellín, publicados entre 2016 y 2026, con sus autores, sus afiliaciones y sus tipos.

1. En **Productos** filtre **Ciudad = Medellín** y **Año de publicación** desde **2016** hasta **2026**.
2. Pulse **Conectar con Excel o Power BI**. Con los datos al 2026-11-20 la página muestra cinco archivos:

| Archivo | Filas | Tamaño estimado | Se une con |
|---|---|---|---|
| Productos | 180.079 | 31 MB | `work_id` (clave principal) |
| Autores | 2.905.376 | 176 MB | `work_id`; `person_id` identifica a la persona |
| Afiliaciones de los autores | 3.605.385 | 314 MB | `work_id`; `affiliation_id` identifica a la institución |
| Tipos | 1.051.343 | 64 MB | `work_id` |
| Tópicos | 287.815 | 34 MB | `work_id` |

Cada archivo cabe en una sola parte, pero **no cabe en una hoja de Excel** (una hoja admite 1.048.576 filas): en Excel cárguelos al modelo de datos, como se explica abajo. Con un tope menor, o con un rango de años más amplio, las tablas grandes saldrían en partes por año.

### En Power BI

1. **Inicio › Obtener datos › Consulta en blanco**.
2. **Editor avanzado**: borre el contenido, pegue el script que copió y pulse **Listo**. Si pide credenciales, elija **Anónimo**.
3. El resultado es un registro con una tabla por archivo. Haga clic derecho en cada valor **Table** y elija **Agregar como nueva consulta**.
4. En cada consulta nueva revise que las columnas de clave (`work_id`, `person_id`, `affiliation_id`) tengan tipo **Texto**. Pulse **Cerrar y aplicar**.
5. En la **Vista de modelo** relacione `work_id` de Productos (uno) con `work_id` de cada tabla relacionada (varios). Para que un autor coincida con su afiliación hace falta `work_id` y `position` juntos; cree en las dos tablas una columna `[work_id] & "|" & Text.From([position])` y relaciónelas por ella.
6. Cuente productos con **recuento distinto de `work_id`**, no filas de autores: un producto tiene varias filas en la tabla de autores.

Si prefiere no usar el script: **Inicio › Obtener datos › Web**, pegue la dirección de un archivo, y repita con cada uno.

### En Excel

1. **Datos › Obtener datos › De otras fuentes › Consulta en blanco**.
2. **Editor avanzado**: pegue el script y pulse **Listo**. Si pide credenciales, elija **Anónimo**.
3. Haga clic derecho en cada valor **Table** y elija **Agregar como nueva consulta**.
4. En **Inicio › Cerrar y cargar en…** elija **Solo crear conexión** y marque **Agregar estos datos al modelo de datos**. Así las tablas grandes no se cortan por el límite de filas de la hoja.
5. Cree una **tabla dinámica** sobre el modelo de datos y, en **Administrar relaciones**, relacione las tablas por `work_id` (como en Power BI).

Para un archivo pequeño (menos de 1.048.576 filas), más simple: **Datos › Obtener datos › Desde otras fuentes › Desde la web**, pegue la dirección y acepte. Si las columnas salen juntas en una sola, marque **Para Excel en español (punto y coma)** en la página, copie la dirección otra vez y repita.

## 3. Actualizar cuando haya datos nuevos

Las direcciones no cambian. Cuando ImpactU publica una carga nueva:

- **Excel:** **Datos › Actualizar todo**.
- **Power BI:** **Inicio › Actualizar**.

La fecha de corte de los datos está en el nombre de cada archivo y en `GET /datos/version` ([API de datos](api.md)); anótela en sus reportes ([cómo citar](README.md#cómo-citar)).

Si una carga nueva cambia el tamaño de una tabla, las partes por año pueden dejar de ser las mismas. Después de una carga nueva, vuelva a abrir la página **Conectar con Excel o Power BI** y copie otra vez el script si ve que cambió la lista de partes.

## 4. Límites y cómo partir por años

- **Máximo por archivo:** 5.000.000 de filas y 400 MB (sin comprimir). Antes de cargar, la página muestra las filas y el tamaño de cada archivo.
- **Consultas por minuto:** 120 por persona. Cargar una consulta cuenta una vez por archivo.
- **Descargas grandes** (más de 10.000 filas): una a la vez por persona y dos en total.
- **Hoja de Excel:** 1.048.576 filas. Use el modelo de datos o Power BI para lo que pase de ahí.

Para partir una consulta por años a mano, use el filtro de año del tema: **año de publicación** en Productos, **año de inicio** en Proyectos y **año de solicitud** en Patentes. Cada parte es la misma consulta con un rango distinto; después se unen en Power Query con **Anexar consultas**. Los registros que no tienen año quedan fuera de los rangos: la página los lista como una parte aparte cuando existen. Personas, Fuentes, Tópicos y Eventos no tienen año, e Instituciones y grupos solo tiene el año de fundación, que no sirve para partir; acote esos temas con otros filtros (departamento, ciudad, institución).

## 5. Si una tabla tarda o falla

ImpactU atiende a mucha gente a la vez y las descargas grandes comparten un cupo limitado. Lo normal es que una tabla grande tarde unos segundos o minutos.

- **Desactive la carga en paralelo.** En **Power BI**: **Archivo › Opciones y configuración › Opciones › Archivo actual › Carga de datos**, y desmarque **Habilitar la carga en paralelo de tablas**. En **Excel**: en **Datos › Consultas y conexiones**, clic derecho en cada consulta › **Propiedades**, y desmarque **Habilitar actualización en segundo plano**. Así las tablas se cargan una tras otra y no se bloquean entre sí.
- **El script ya espera.** El script de Power Query trae un tiempo de espera de 15 minutos por archivo, mayor que el de 100 segundos que usa Power Query por defecto.
- **La API hace esperar.** Si no hay cupo, ImpactU mantiene la petición en espera hasta **2 minutos** antes de rechazarla; por eso a veces una tabla parece detenida y luego carga.
- **Error 429 («límite»):** hay demasiadas descargas en curso o superó el límite por minuto. Espere los segundos que indique el mensaje y vuelva a actualizar.
- **Error 503 («servidor»):** el servicio está ocupado. Espere unos minutos y vuelva a actualizar.
- Si una tabla falla siempre, acótela con más filtros (por ejemplo, un rango de años menor) o pruebe cargarla sola.

## Para ir más lejos

- [Guía de descargas](guia_descargas.md): filtros, formato de los archivos y tablas relacionadas.
- [API de datos](api.md): todas las rutas, parámetros y límites.
- [Modelo relacional](modelo_relacional/README.md) y [diccionario](diccionario/README.md): claves y significado de cada columna.
- [Reglas de territorio y conteo](reglas_territorio_y_conteo.md): cómo se asigna el territorio y cómo se cuenta.
- [Cobertura y calidad](cobertura_y_calidad.md): qué tan completos están los datos.
