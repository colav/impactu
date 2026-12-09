# Diccionario de datos

Describe cada columna de los archivos que puede descargar desde el visor.

## Cómo leerlo

- Hay **una página por tema** y un archivo con todo junto, [`diccionario.csv`](diccionario.csv), que puede abrir en Excel para buscar una columna.
- Cada tema tiene un **archivo principal** (una fila por registro) y **tablas relacionadas** (varias filas por registro, por ejemplo los autores de un producto). Las tablas relacionadas empiezan siempre con la clave del archivo principal, para poder unirlas.
- «Tipo» indica cómo interpretar el valor: texto, número entero, número decimal, fecha (`AAAA-MM-DD`), sí/no (`true` o `false`), identificador o lista de valores.
- Las columnas marcadas como **solo sirven para filtrar** se pueden usar en el visor pero no salen en el archivo.
- Los **ejemplos son inventados**; muestran la forma del dato, no un dato real.
- Un valor vacío significa que la fuente no lo informa.

## Temas

| Tema | Página |
|---|---|
| Productos | [productos.md](productos.md) |
| Personas | [personas.md](personas.md) |
| Instituciones y grupos | [afiliaciones.md](afiliaciones.md) |
| Fuentes | [fuentes.md](fuentes.md) |
| Proyectos | [proyectos.md](proyectos.md) |
| Patentes | [patentes.md](patentes.md) |
| Tópicos | [topicos.md](topicos.md) |
| Eventos (participaciones) | [eventos.md](eventos.md) |

Para saber cómo se relacionan los temas, vea [Entidades](../entidades.md); para unir archivos, la [guía de descargas](../guia_descargas.md).
