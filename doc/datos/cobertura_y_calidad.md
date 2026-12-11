# Cobertura y calidad de los datos

Esta página dice **cuánta información hay** en ImpactU y **qué tan completa está**, para que sepa qué esperar antes de analizar. Las cifras corresponden a la versión de los datos con **fecha de corte 2026-11-20** (ver [versiones](versiones.md)); cambian en cada actualización. Son conteos y porcentajes agregados: no hay datos individuales.

## Cuánto hay

| Tema | Registros | Rango de años |
|---|---|---|
| Productos | 3.184.119 | publicación 1800–2027 |
| Personas | 1.713.144 | |
| Instituciones y grupos | 58.588 | fundación 970–2026 |
| Fuentes (revistas, editoriales y similares) | 361.603 | |
| Proyectos | 651.168 | inicio 1948–2026 |
| Patentes | 7.756 | solicitud 1977–2026; publicación 1997–2026 |
| Tópicos (temas) | 4.413 | |
| Eventos (participaciones) | 306.155 | |

Los años muy antiguos o futuros (por ejemplo productos de 1800 o de 2027) son valores atípicos de las fuentes; si analiza series de tiempo, delimite el rango de años.

## Qué tan completo está cada tema

El porcentaje indica cuántos registros del tema tienen el dato. Un porcentaje bajo **no significa que el dato sea malo**: significa que las fuentes no lo traen para todos los registros. Los datos que no aparecen en las tablas (identificador, nombre y recuento de autores) están completos en todos los registros.

### Productos

| Dato | Con información |
|---|---|
| Año de publicación | 89,1 % |
| Fecha completa de publicación | 42,1 % |
| Tipo de producto | 75,8 % |
| Acceso abierto (estado) | 33,2 % |
| DOI | 25,4 % |
| Nombre de la revista o fuente | 42,0 % |
| Fuente enlazada a la tabla de Fuentes | 30,5 % |
| Editorial | 15,8 % |
| Volumen | 26,9 % |
| Número | 23,1 % |
| Páginas | 17,5 % |
| Número de referencias | 33,1 % |
| Tema principal | 55,8 % |
| Palabras clave | 9,8 % |
| Citas según Google Scholar | 11,0 % |

### Personas

| Dato | Con información |
|---|---|
| Nombre completo | 100,0 % |
| Sexo | 12,8 % |
| Citas según Google Scholar | 37,6 % |
| Tema principal | 33,3 % |

### Instituciones y grupos

| Dato | Con información |
|---|---|
| Año de fundación | 97,0 % |
| Estado (activa, inactiva…) | 84,4 % |
| Siglas | 84,5 % |
| Citas según Google Scholar | 53,3 % |

### Fuentes

| Dato | Con información |
|---|---|
| Editorial | 16,2 % |
| País de la editorial | 24,8 % |
| Acceso abierto | 91,9 % |
| Cuartil Scimago | 20,9 % |
| Costo de procesamiento (APC) | 9,1 % |

### Proyectos

| Dato | Con información |
|---|---|
| Año de inicio | 94,3 % |
| Fecha de inicio | 91,0 % |
| Año de finalización | 59,8 % |
| Resumen | 57,4 % |
| Tema principal | 97,7 % |

### Patentes

| Dato | Con información |
|---|---|
| Jurisdicción | 81,2 % |
| Año de solicitud | 52,9 % |
| Año de publicación | 33,8 % |
| Tema principal | 77,8 % |

Los **tópicos** y los **eventos** tienen completos sus datos principales; los eventos no traen resumen.

## Tipos de producto

Es la clasificación de ImpactU (columna `impactu_type`, «Tipo de producto» en el visor). Cifras de la carga publicada el 2026-12-11 (corte 2026-11-20); el visor y la API (`conteos?by=impactu_type`) las muestran siempre al día.

| Tipo | Productos | % |
|---|---|---|
| Artículo de revista | 932.650 | 29,3 % |
| Tesis de pregrado | 688.505 | 21,6 % |
| Tesis de posgrado | 214.384 | 6,7 % |
| Capítulo de libro | 171.001 | 5,4 % |
| Resultado de conferencia | 82.727 | 2,6 % |
| Libro | 66.925 | 2,1 % |
| Otro | 57.290 | 1,8 % |
| Documento de trabajo | 54.231 | 1,7 % |
| Publicaciones editoriales no especializadas | 34.105 | 1,1 % |
| Innovación y apropiación | 32.913 | 1,0 % |
| Audiovisual | 19.488 | 0,6 % |
| Conjunto de datos | 11.236 | 0,4 % |
| Recursos electrónicos | 9.863 | 0,3 % |
| Secuencia genética | 3.791 | 0,1 % |
| Demás tipos (modelo, código fuente, norma, variedad vegetal o animal, producción artística, material cartográfico, documento legal y otros) | menos de 2.000 cada uno | |
| **Sin información de tipo** | **770.139** | **24,2 %** |

Una cuarta parte de los productos no tiene tipo; si filtra por «Tipo de producto», esos productos no aparecen.

## Identificadores

Los identificadores permiten cruzar ImpactU con otras bases. Cobertura sobre el total de cada tema:

| Tema | Identificador | Con identificador |
|---|---|---|
| Personas | OpenAlex | 90,6 % |
| Personas | ORCID | 39,6 % |
| Personas | Scienti (CvLAC) | 13,6 % |
| Personas | Google Scholar | 6,3 % |
| Instituciones | ROR | 82,9 % |
| Instituciones | NIT (solo organizaciones; no se publica el de personas naturales) | 2,0 % |
| Productos | DOI | 25,4 % (808.283 productos) |
| Productos | OpenAlex | 33,2 % (1.057.188 productos) |

## Territorio

Hay **10.254 instituciones de Colombia**; 10.191 tienen departamento y 10.190 tienen ciudad. **1.733.034 productos** tienen al menos un autor en una institución colombiana, y **346.996 personas** tienen una afiliación en Colombia. Las reglas con las que se asigna el territorio están en [Reglas de territorio y conteo](reglas_territorio_y_conteo.md).

Productos por departamento, contando los de las instituciones ubicadas en él, sin sumar las dependencias (facultades, departamentos y grupos) de otras instituciones:

| Departamento | Productos con al menos un autor en una institución del departamento |
|---|---|
| Bogotá D.C. | 855.234 |
| Antioquia | 318.945 |
| Valle del Cauca | 174.495 |
| Santander | 112.579 |
| Atlántico | 95.662 |
| Cundinamarca | 56.947 |
| Boyacá | 49.665 |
| Caldas | 46.039 |
| Bolívar | 42.953 |
| Risaralda | 37.739 |
| Córdoba | 28.732 |
| Norte de Santander | 27.629 |
| Cauca | 23.771 |
| Tolima | 21.897 |
| Nariño | 18.582 |
| Magdalena | 13.762 |
| Meta | 12.848 |
| Sucre | 12.488 |
| Huila | 10.924 |
| Quindío | 10.181 |
| Cesar | 8.568 |
| La Guajira | 7.323 |
| Caquetá | 5.094 |
| Chocó | 2.653 |
| Amazonas | 1.822 |
| Casanare | 927 |
| San Andrés | 350 |
| Guaviare | 89 |
| Arauca | 87 |
| Putumayo | 42 |
| Vaupés | 4 |
| Vichada | 0 |
| Guainía | 0 |

Cómo leer la tabla:

- Un producto con autores de varios departamentos se cuenta **en cada uno**; por eso las cifras no suman el total de productos del país.
- Al incluir las dependencias, las cifras casi no cambian: solo Bogotá D.C. pasa a 855.585 y Córdoba a 28.732.
- Vichada y Guainía aparecen en cero: ninguna institución de esos departamentos tiene productos en esta versión.
- El departamento viene como texto de las fuentes y hay 35 valores distintos para Colombia, entre ellos «No disponible» y «No aplica». Los departamentos pequeños pueden tener variaciones de escritura.

## Autoría y afiliación

- **2.391.760 productos** (75,1 %) tienen al menos un autor identificado como persona de ImpactU.
- **1.904.184 productos** (59,8 %) tienen al menos un autor con institución.
- Los otros **1.279.935 productos (40,2 %)** no tienen ningún autor con institución: no se pueden ubicar por institución ni por territorio, y no aparecen cuando filtra por institución, ciudad o departamento.
- Hay 8.255 grupos de investigación, y todos están asociados a una institución.

## Limitaciones conocidas

- **Tesis:** la marca de «es tesis» solo existe para 853.839 productos (26,8 %), porque proviene de un único tipo de repositorio; no la use para filtrar tesis. Use el «Tipo de producto».
- **Tipo de producto:** 24,2 % de los productos no tiene tipo.
- **Acceso abierto:** solo 33,2 % de los productos tiene estado de acceso abierto; el resto figura como «Sin información» o «Desconocido».
- **Sexo de las personas:** solo 12,8 % de las personas lo tiene, por lo que no sirve para análisis de género a nivel general.
- **Productos sin autor con institución:** 40,2 %, ver arriba.
- **Eventos:** cada fila es una participación, no un evento único, y no trae fecha.
- **Años atípicos** en productos (1800–2027) y en instituciones.
- **Datos personales:** los nombres no contienen números largos y el NIT de personas naturales no se publica.

Para saber de dónde sale cada dato, consulte [Fuentes, cobertura y limitaciones](fuentes_y_limitaciones.md).

Si usa estas cifras, cite la versión: «Datos de ImpactU, CoLaV – Universidad de Antioquia, CC BY 4.0, versión de los datos 2026-11-20».
