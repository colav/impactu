# Tópicos

Jerarquía de tópicos (dominio, campo, subcampo y tópico) que se usa para clasificar productos, personas, proyectos y patentes.

Cada archivo se identifica con la clave `topic_id`. Las columnas de la tabla de abajo llevan el mismo nombre que verá en el archivo CSV.

## Archivos de descarga

| Archivo | Qué contiene |
|---|---|
| `impactu_topicos_<filtros>_<fecha>.csv` | Una fila por registro de «Tópicos». |

`<filtros>` y `<fecha>` los pone el visor: los filtros que usó y la fecha de corte de los datos.

## Archivo principal: `impactu_topicos_<filtros>_<fecha>.csv`

| Columna | Etiqueta en el visor | Tipo | Descripción | Ejemplo |
|---|---|---|---|---|
| `topic_id` | ID del tópico | identificador | Identificador del tópico. Es la llave para unir con las tablas de tópicos de productos, personas, proyectos y patentes. |  |
| `title` | Título | texto | Título del registro; la descarga lo incluye siempre. |  |
| `name` | Tópico | texto | Nombre del tópico. |  |
| `subfield_name` | Subcampo | texto | Subcampo al que pertenece el tópico. |  |
| `field_name` | Campo | texto | Campo al que pertenece el tópico. |  |
| `domain_name` | Dominio | texto | Dominio al que pertenece el tópico. |  |
| `subfield_id` | ID del subcampo | identificador | Identificador del subcampo. |  |
| `field_id` | ID del campo | identificador | Identificador del campo. |  |
| `domain_id` | ID del dominio | identificador | Identificador del dominio. |  |

Los ejemplos son inventados, solo muestran la forma del dato.

[Volver al diccionario](README.md) · [Guía de descargas](../guia_descargas.md)
