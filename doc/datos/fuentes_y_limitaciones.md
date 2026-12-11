# Fuentes, cobertura y limitaciones

## De dónde salen los datos

ImpactU integra datos de varias fuentes y los unifica en un solo identificador por producto, persona, institución, fuente, proyecto, patente y evento. Entre las fuentes están:

- **OpenAlex**: productos, citas, tópicos, instituciones y fuentes.
- **Minciencias** (ScienTI, CvLAC y GrupLAC): investigadores, grupos, proyectos, productos y su medición.
- **Google Scholar**: citas y perfiles.
- **ORCID**: identificadores de personas y sus productos.
- **ROR**: identificadores de instituciones.
- **DOAJ, Scimago y Publindex**: información de revistas (acceso abierto, cuartiles, clasificación).
- **Lens (patentes)**: patentes.
- **Repositorios institucionales** (DSpace) y sistemas de información de las universidades, como SIIU.

En cada tabla, la columna «Fuente» (o «Fuentes de datos») indica de qué fuente viene cada registro. Un mismo producto puede venir de varias fuentes: ImpactU las junta y conserva el origen de cada dato.

## Qué no se publica y por qué

Los datos son abiertos, pero no todo lo que se recoge se publica. No se publican:

- **Datos personales sensibles**: documentos de identidad, fechas de nacimiento, estado civil, edad y lugar de nacimiento no están en las descargas.
- **Números largos en los nombres**: si en el nombre de una persona aparece un número de seis o más dígitos (que podría ser un documento de identidad), el número se omite del nombre, y la búsqueda por nombre no admite dígitos.
- **NIT de personas naturales**: el NIT de una persona natural es su cédula. De las instituciones solo se publica el NIT con forma de persona jurídica (nueve dígitos que empiezan por 8 o por 9); los demás se ocultan.
- **Identificadores de personas y proyectos de fuentes no revisadas**: de cada tabla de identificadores externos solo salen las fuentes revisadas como públicas (por ejemplo ORCID, OpenAlex, CvLAC, Scopus y Google Scholar para personas).

Algunas columnas son públicas porque vienen de fuentes públicas. Por ejemplo, **el sexo de una persona** viene de los CvLAC públicos de Minciencias. Quien no quiera que se asocie puede retirarlo de su CvLAC o poner su perfil como privado; el cambio llega a ImpactU en la siguiente carga.

## Cobertura y limitaciones conocidas

- **Casi el 40 % de los productos no tiene afiliación de autores.** Sin afiliación no hay ciudad, departamento ni institución, de modo que esos productos **no aparecen** al filtrar por ubicación o por institución. Del total de 3,2 millones de productos, cerca de 1,3 millones están en esa situación. En Personas, cerca del 37 % no tiene una afiliación con ubicación. Las cifras por institución o ciudad son, por tanto, un mínimo.
- **Los filtros de ciudad y departamento se aplican por separado.** Un filtro «Ciudad = Cali» y «Departamento = Antioquia» a la vez trae los productos que tienen algún autor en Cali y algún autor —que puede ser otro— en Antioquia; no exige que sea la misma persona ni la misma institución.
- **Nombres de lugares repetidos.** El filtro por ubicación no distingue país. Varios nombres colombianos existen también en otros países (por ejemplo, Madrid, Florencia o Pamplona, y los departamentos Amazonas, Sucre y Bolívar). Si analiza una ciudad con nombre común, combine el filtro con el país de la institución.
- **Eventos son participaciones y no tienen fecha.** Cada fila es una persona en un evento; un evento con diez participantes aparece diez veces. Las descargas de eventos no incluyen la fecha ni el año del evento, así que no se pueden filtrar por año.
- **Autores sin identificar.** Algunos autores no se pudieron asociar a una persona de ImpactU: su `person_id` queda vacío y el nombre es el que figura en el producto.
- **Una persona puede aparecer con nombres distintos** en productos diferentes, y dos personas distintas pueden compartir nombre. Use `person_id`, no el nombre, para contar personas.
- **Citas.** Las columnas «Citas (OpenAlex)» y «Citas (Google Scholar)» son cifras de fuentes distintas y no se suman. Cambian con cada versión de los datos.
- **Filtro por institución y perfil de ImpactU.** Al filtrar por institución o grupo, el visor incluye por defecto los grupos, facultades y departamentos de esa institución, como el perfil de ImpactU (por ejemplo, unos 140.000 productos para la Universidad de Antioquia, frente a unos 129.000 con solo la afiliación directa). Si desmarca **Incluir grupos, facultades y departamentos**, obtiene la afiliación directa. Aun así, el 40 % de los productos sin afiliación de autores no aparece en ninguno de los dos casos, y los totales de otras vistas pueden diferir por sus propias reglas de conteo. Cuando necesite una cifra de referencia, indique de dónde la tomó y la fecha de corte.
- **Facultades y departamentos académicos: solo de siete universidades.** ImpactU no tiene todas las facultades ni los departamentos académicos de Colombia, sino los de las universidades que participan en el proyecto y los entregan. Hoy hay **80 facultades en 7 instituciones y 404 departamentos en 6**: Universidad de Antioquia (24 facultades y 128 departamentos), Universidad FUCS (9 y 86), Universidad del Valle (11 y 80), Universidad Icesi (6 y 76), Universidad Externado de Colombia (18 y 22), Universidad Pedagógica Nacional (5 y 12) y Universidad Autónoma Latinoamericana (7 facultades y ningún departamento). Para cualquier otra institución los selectores de Facultades y Departamentos no tienen opciones: **filtre por la institución** (selector de Instituciones). Las cifras corresponden a la versión de los datos del 2026-11-20 y pueden cambiar con cada carga.
- **Títulos y resúmenes en varios idiomas.** Un producto puede tener varios títulos (por idioma o fuente). La tabla principal muestra uno, con preferencia por el español y luego el inglés.
- **Texto de las fuentes.** Los datos se muestran tal como los informan las fuentes; pueden traer errores de escritura, caracteres extraños o campos vacíos.

## Licencia y atribución

Los datos y la documentación se publican con la licencia **CC BY 4.0** ([texto de la licencia](https://creativecommons.org/licenses/by/4.0/deed.es)). Se pide la siguiente atribución:

> Datos de ImpactU, CoLaV – Universidad de Antioquia, CC BY 4.0, versión de los datos *AAAA-MM-DD* (fecha de corte).

**Los datos sensibles no se publican**: documentos de identidad, datos de contacto y demás datos personales sensibles quedan fuera de las descargas, como se explica en «Qué no se publica y por qué». La licencia de ImpactU no cambia las condiciones de uso de las fuentes originales: si va a redistribuir datos de una fuente concreta, revise también sus condiciones.

Ver también [cómo citar](README.md#cómo-citar).
