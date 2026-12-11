# Guía de uso para analistas

Pasos cortos para las preguntas más frecuentes. Para el detalle de cada botón y de los formatos, vea la [guía de descargas](guia_descargas.md); para entender cómo se asigna el territorio y cómo se cuenta, vea las [reglas de territorio y conteo](reglas_territorio_y_conteo.md).

## 1. Encontrar los productos de un departamento o una ciudad

1. En la sección **Datos**, abra el tema **Productos**.
2. En los filtros de territorio elija el **departamento** (y, si quiere, la **ciudad**). Se cuentan los productos que tienen al menos un autor en una institución de ese lugar.
3. Agregue **año de publicación** y **tipo de producto** si necesita acotar.
4. Revise el total que aparece arriba de la tabla. Recuerde que cerca de **40 % de los productos no tiene autor con institución** y por eso no aparece en ningún filtro de territorio (ver [cobertura y calidad](cobertura_y_calidad.md)).
5. Pulse **Descargar CSV**.

## 2. Encontrar los productos de una institución

1. En **Productos**, escriba el nombre en el selector de **Instituciones** y elíjalo de la lista.
2. Decida si quiere incluir sus **facultades, departamentos y grupos** con la casilla **Incluir grupos, facultades y departamentos**. Con la casilla marcada se cuentan también los productos de esas dependencias, y el total es mayor. Anote cuál opción usó, para poder repetir la consulta.
3. Si quiere solo una facultad, un departamento o un grupo, use el selector correspondiente.
4. Descargue el CSV.

## 3. Filtrar por tipo y por año

1. En **Año de publicación** deje el rango que le interesa. Evite los extremos: hay años atípicos (por ejemplo 1800 o 2027).
2. En **Tipo de producto** marque uno o varios tipos; junto a cada uno el visor muestra cuántos productos hay. Los productos «Sin información» (cerca de una cuarta parte) quedan fuera si marca tipos concretos.
3. Para ver solo acceso abierto, use el filtro **Acceso abierto** (Dorado, Verde, Híbrido, Bronce o Diamante) y tenga presente que solo un tercio de los productos tiene ese dato.

## 4. Tener los autores de esos productos

1. Con los mismos filtros, pulse **Descargar tablas relacionadas** y marque **Autores** (y **Afiliaciones de los autores**, si necesita su institución).
2. Cada tabla trae `work_id` en la primera columna: es la clave para unirla con el archivo principal.

## 5. Relacionar las tablas en Excel

> Para cargar todas las tablas de una consulta de una vez y actualizarlas con cada versión nueva, use **Conectar con Excel o Power BI** y siga [Conectar Excel y Power BI](conectar_excel_power_bi.md). Lo que sigue sirve para archivos que ya descargó.

1. Abra el CSV de productos y el de autores (si su Excel está en español, descárguelos con la casilla **Para Excel en español (punto y coma)**).
2. En la pestaña **Datos** elija **Obtener datos** y cargue cada archivo con **Desde un archivo de texto o CSV**.
3. Con **Combinar consultas** (o con **BUSCARV**/**XLOOKUP** en hojas pequeñas), una las tablas por `work_id`.
4. Recuerde que Excel admite 1.048.576 filas por hoja; si el archivo es mayor, cárguelo al **modelo de datos** y use tablas dinámicas.

## 6. Relacionar las tablas en Power BI

> Con **Conectar con Excel o Power BI** no necesita descargar: Power BI lee las direcciones y se actualiza solo ([guía](conectar_excel_power_bi.md)).

1. Con **Obtener datos → Texto/CSV** cargue cada archivo.
2. En la vista **Modelo** relacione las tablas por la clave (`work_id`, `person_id`, `affiliation_id`…): del archivo principal (uno) a las tablas relacionadas (varios).
3. Use las claves únicas para contar: cuente `work_id` distintos para contar productos, no filas de autores, porque un producto tiene varias filas en la tabla de autores.

El [modelo relacional](modelo_relacional/README.md) muestra todas las claves y los diagramas de cada tema.

## 7. Citar

Cite siempre la **fecha de corte** que aparece en el visor y en el nombre del archivo:

> Datos de ImpactU, CoLaV – Universidad de Antioquia, CC BY 4.0, versión de los datos *AAAA-MM-DD*.

## 8. Antes de publicar una cifra

- Verifique si el filtro depende de la institución del autor: los productos sin autor con institución no se cuentan.
- Anote si incluyó o no las dependencias.
- Recuerde que un producto con autores de varios lugares se cuenta en cada uno; las cifras por territorio no se suman.
- Consulte las [limitaciones conocidas](cobertura_y_calidad.md#limitaciones-conocidas).
