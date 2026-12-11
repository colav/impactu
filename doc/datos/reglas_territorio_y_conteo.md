# Reglas de territorio y de conteo

Cómo se asigna un departamento o una ciudad a los productos y a las personas, cómo se cuentan los productos de una institución, qué es una fila de «Eventos» y a qué fecha corresponden los datos. Conviene leerlo antes de comparar cifras.

## Departamento y ciudad

- **El lugar sale de la institución del autor, no del producto.** Un producto no tiene ciudad propia: se le asigna la de las instituciones en las que están afiliados sus autores. Lo mismo vale para las personas: tienen el departamento y la ciudad de sus afiliaciones.
- **Un producto cuenta en cada lugar donde tenga un autor.** Si un producto tiene un autor en Medellín y otro en Cali, aparece al filtrar por Medellín y también al filtrar por Cali. Por eso **la suma de los productos de todos los departamentos o ciudades puede ser mayor que el total de productos**.
- **Ciudad y departamento se aplican por separado.** Con «Ciudad = Cali» y «Departamento = Antioquia» a la vez, el visor trae los productos que tienen algún autor en Cali y algún autor (puede ser otro) en Antioquia.
- **Los productos sin afiliación no aparecen.** Cerca del 40 % de los productos no tiene afiliación de ningún autor; para ellos no hay lugar, así que nunca salen al filtrar por departamento, ciudad o institución. En Personas, cerca del 37 % no tiene una afiliación con ubicación. Las cifras por territorio son un mínimo.
- **Nombres repetidos.** El filtro por lugar no distingue país: algunos departamentos y ciudades de Colombia comparten nombre con lugares de otros países (por ejemplo Madrid, Florencia o Pamplona, y los departamentos Amazonas, Sucre y Bolívar). Si trabaja con un nombre común, combine el filtro con el país de la institución.

## Cómo se cuentan los productos de una institución

El filtro **Institución, facultad, departamento o grupo** cuenta los productos que tienen **al menos un autor** afiliado a la unidad elegida. Hay dos formas de contar, y la casilla **Incluir grupos, facultades y departamentos** elige entre ellas:

| Opción | Qué cuenta | Ejemplo (Universidad de Antioquia, datos al 2026-11-20) |
|---|---|---|
| Casilla marcada (por defecto) | Productos de autores afiliados a la institución **o a cualquiera de sus grupos, facultades y departamentos** | unos 140.000 |
| Casilla desmarcada | Productos de autores afiliados **directamente** a la institución | unos 129.000 |

La opción por defecto coincide con la cifra de productos que muestra el **perfil de ImpactU** de la institución. Un producto se cuenta **una sola vez**, aunque tenga varios autores de la misma institución. Al filtrar Personas pasa lo mismo: se cuentan las personas con alguna afiliación en la unidad (y, si la casilla está marcada, en sus dependencias).

## Eventos: qué es una fila

En **Eventos (participaciones)**, cada fila es la **participación de una persona en un evento**, no un evento. Un congreso con diez participantes registrados aparece diez veces. Para saber cuántos eventos distintos hay no cuente filas. Los datos de eventos no traen la fecha ni el año del evento, así que no se pueden filtrar por año.

## Fecha de corte

Los datos se publican por versiones. La **fecha de corte** es hasta cuándo llegan los datos de las fuentes; el visor la muestra como «Datos al …» y los archivos descargados la llevan en el nombre. Las cifras de esta página corresponden a la versión cuyo corte es el **2026-11-20**; con cada carga nueva cambian. Consulte la versión vigente y el historial en [Versiones de los datos](versiones.md).

Ver también: [Guía de descargas](guia_descargas.md) · [Fuentes, cobertura y limitaciones](fuentes_y_limitaciones.md) · [Entidades](entidades.md).
