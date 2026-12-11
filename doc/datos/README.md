# Datos abiertos de ImpactU

ImpactU integra información sobre la investigación en Colombia: productos (artículos, libros, tesis…), personas, instituciones y grupos, revistas y otras fuentes, proyectos, patentes y eventos. Esta carpeta explica **qué datos hay, cómo se relacionan y cómo usarlos**. Está pensada para investigadores, analistas y gestores que consultan o descargan los datos; no hace falta saber programar.

## Cómo consultar y descargar

1. Entre a la sección **Datos** del sitio web de ImpactU. Verá una tabla por tema (Productos, Personas, Instituciones y grupos, Fuentes, Proyectos, Patentes, Tópicos y Eventos).
2. Use los **filtros** y el menú **Columnas** para quedarse con lo que le interesa.
3. Pulse **Descargar CSV**. El archivo se abre en Excel, Power BI, R, Python o cualquier programa de hojas de cálculo.
4. Si necesita más detalle (por ejemplo, todos los autores de los productos que filtró), descargue también las **tablas relacionadas** y únalas por las claves de ImpactU. La [guía de descargas](guia_descargas.md) lo explica paso a paso.
5. Si trabaja en Excel o Power BI, pulse **Conectar con Excel o Power BI**: el visor le da las direcciones de todos los archivos de su consulta y un script listo para pegar, y sus tablas se actualizan solas con cada versión nueva. Siga [Conectar Excel y Power BI](conectar_excel_power_bi.md).

Arriba de cada tabla el visor muestra «Datos al …»: es la fecha de corte de la versión que está viendo.

## Índice

| Documento | Para qué sirve |
|---|---|
| [Entidades y cómo se relacionan](entidades.md) | Las ocho entidades, sus claves (`work_id`, `person_id`…) y un diagrama de sus relaciones |
| [Diccionario de datos](diccionario/README.md) | Qué significa cada columna de cada archivo descargable, con ejemplos inventados |
| [Modelo relacional completo](modelo_relacional/README.md) | Todas las tablas públicas y sus columnas, con diagramas de relaciones; útil para consultas y para Power BI |
| [Conectar Excel y Power BI](conectar_excel_power_bi.md) | Armar una consulta en el visor, cargarla en Excel o Power BI con las direcciones o el script de Power Query, relacionar las tablas, actualizar con cada carga nueva, límites y qué hacer si una tabla tarda o falla; ejemplo «producción de Medellín 2016–2026» |
| [Guía de descargas](guia_descargas.md) | Descargar con filtros, unir tablas en Excel y Power BI, ejemplo «productos de Medellín y sus autores», topes de descarga |
| [Reglas de territorio y conteo](reglas_territorio_y_conteo.md) | Cómo se asigna departamento y ciudad, cómo se cuentan los productos de una institución (con y sin dependencias), qué es una fila de Eventos y la fecha de corte |
| [Cobertura y calidad](cobertura_y_calidad.md) | Cuánta información hay, qué tan completa está cada columna, territorio, identificadores y limitaciones conocidas |
| [Guía de uso para analistas](guia_de_uso.md) | Pasos cortos: productos de un departamento o institución, filtros por tipo y año, unir tablas en Excel y Power BI, cómo citar |
| [API de datos](api.md) | Consultar y descargar los datos desde un programa, con ejemplos |
| [Fuentes, cobertura y limitaciones](fuentes_y_limitaciones.md) | De dónde salen los datos, qué no se publica y por qué, y qué tener en cuenta al interpretar las cifras |
| [Versiones de los datos](versiones.md) | Fecha de corte vigente, cantidad de registros y cambios entre versiones |

## Entregables

Dónde encontrar cada cosa:

| Necesito… | Vaya a |
|---|---|
| Entender las tablas, sus claves y relaciones | [Modelo relacional](modelo_relacional/README.md) y [Entidades](entidades.md) |
| Saber qué significa cada columna | [Diccionario de datos](diccionario/README.md) |
| Saber cómo se asigna el territorio y cómo se cuenta | [Reglas de territorio y conteo](reglas_territorio_y_conteo.md) |
| Saber de dónde salen los datos y hasta qué fecha llegan | [Fuentes y limitaciones](fuentes_y_limitaciones.md) y [Versiones](versiones.md) |
| Consultar desde un programa | [API de datos](api.md) |
| Consultar y descargar desde el sitio | La sección **Datos** de ImpactU y la [guía de descargas](guia_descargas.md) |
| Conectar Excel o Power BI y actualizar con cada versión nueva | [Conectar Excel y Power BI](conectar_excel_power_bi.md) y el botón **Conectar con Excel o Power BI** del visor |
| Saber qué tan completos están los datos | [Cobertura y calidad](cobertura_y_calidad.md) |
| Resolver una pregunta concreta paso a paso | [Guía de uso para analistas](guia_de_uso.md) |

## Licencia

Los datos y esta documentación se publican con la licencia **[Creative Commons Atribución 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.es)**: puede copiarlos, redistribuirlos y adaptarlos, incluso con fines comerciales, siempre que dé el crédito correspondiente.

**Los datos sensibles no se publican**: ni documentos de identidad, ni datos de contacto, ni otros datos personales sensibles. Lo que sí se publica viene de fuentes públicas (ver [Fuentes, cobertura y limitaciones](fuentes_y_limitaciones.md)). Si encuentra un dato que no debería estar publicado, avise al equipo de ImpactU.

## Cómo citar

Atribución sugerida:

> Datos de ImpactU, CoLaV – Universidad de Antioquia, CC BY 4.0, versión de los datos *AAAA-MM-DD* (fecha de corte).

Use la fecha de corte que figura en el visor y en el nombre de los archivos, porque las cifras cambian de una versión a otra. Si cita la documentación, agregue la dirección: https://github.com/colav/impactu/tree/main/doc/datos
