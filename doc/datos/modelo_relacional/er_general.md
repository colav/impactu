# Modelo general

Las ocho entidades de ImpactU, cada una con su tabla principal y sus tablas relacionadas. Las flechas entre entidades muestran qué clave de una entidad lleva a otra. Para ver las columnas, abra la página de la entidad.

```mermaid
flowchart LR
    subgraph g_works["Productos"]
        works["works"]
        work_abstracts["work_abstracts"]
        work_author_affiliations["work_author_affiliations"]
        work_authors["work_authors"]
        work_citations_by_year["work_citations_by_year"]
        work_external_ids["work_external_ids"]
        work_external_urls["work_external_urls"]
        work_groups["work_groups"]
        work_minciencias_measurements["work_minciencias_measurements"]
        work_rankings["work_rankings"]
        work_references["work_references"]
        work_rights["work_rights"]
        work_subjects["work_subjects"]
        work_titles["work_titles"]
        work_topics["work_topics"]
        work_types["work_types"]
    end
    subgraph g_person["Personas"]
        person["person"]
        person_affiliations["person_affiliations"]
        person_degrees["person_degrees"]
        person_external_ids["person_external_ids"]
        person_rankings["person_rankings"]
        person_subjects["person_subjects"]
        person_topics["person_topics"]
    end
    subgraph g_affiliations["Instituciones y grupos"]
        affiliations["affiliations"]
        affiliation_addresses["affiliation_addresses"]
        affiliation_descriptions["affiliation_descriptions"]
        affiliation_external_ids["affiliation_external_ids"]
        affiliation_external_urls["affiliation_external_urls"]
        affiliation_names["affiliation_names"]
        affiliation_rankings["affiliation_rankings"]
        affiliation_relations["affiliation_relations"]
        affiliation_subjects["affiliation_subjects"]
        affiliation_types["affiliation_types"]
    end
    subgraph g_sources["Fuentes"]
        sources["sources"]
        source_external_ids["source_external_ids"]
        source_external_urls["source_external_urls"]
        source_licenses["source_licenses"]
        source_names["source_names"]
        source_rankings["source_rankings"]
        source_subjects["source_subjects"]
        source_topics["source_topics"]
        source_types["source_types"]
    end
    subgraph g_projects["Proyectos"]
        projects["projects"]
        project_author_affiliations["project_author_affiliations"]
        project_authors["project_authors"]
        project_external_ids["project_external_ids"]
        project_external_urls["project_external_urls"]
        project_groups["project_groups"]
        project_rankings["project_rankings"]
        project_titles["project_titles"]
        project_topics["project_topics"]
        project_types["project_types"]
    end
    subgraph g_patents["Patentes"]
        patents["patents"]
        patent_abstracts["patent_abstracts"]
        patent_applicants["patent_applicants"]
        patent_author_affiliations["patent_author_affiliations"]
        patent_authors["patent_authors"]
        patent_external_ids["patent_external_ids"]
        patent_external_urls["patent_external_urls"]
        patent_groups["patent_groups"]
        patent_rankings["patent_rankings"]
        patent_titles["patent_titles"]
        patent_topics["patent_topics"]
        patent_types["patent_types"]
    end
    subgraph g_events["Eventos (participaciones)"]
        events["events"]
        event_author_affiliations["event_author_affiliations"]
        event_authors["event_authors"]
        event_external_ids["event_external_ids"]
        event_groups["event_groups"]
        event_rankings["event_rankings"]
        event_titles["event_titles"]
        event_types["event_types"]
    end
    subgraph g_topics["Tópicos y materias"]
        topics["topics"]
        subject_external_ids["subject_external_ids"]
    end
    works --- work_abstracts
    works --- work_author_affiliations
    works --- work_authors
    works --- work_citations_by_year
    works --- work_external_ids
    works --- work_external_urls
    works --- work_groups
    works --- work_minciencias_measurements
    works --- work_rankings
    works --- work_references
    works --- work_rights
    works --- work_subjects
    works --- work_titles
    works --- work_topics
    works --- work_types
    person --- person_affiliations
    person --- person_degrees
    person --- person_external_ids
    person --- person_rankings
    person --- person_subjects
    person --- person_topics
    affiliations --- affiliation_addresses
    affiliations --- affiliation_descriptions
    affiliations --- affiliation_external_ids
    affiliations --- affiliation_external_urls
    affiliations --- affiliation_names
    affiliations --- affiliation_rankings
    affiliations --- affiliation_relations
    affiliations --- affiliation_subjects
    affiliations --- affiliation_types
    sources --- source_external_ids
    sources --- source_external_urls
    sources --- source_licenses
    sources --- source_names
    sources --- source_rankings
    sources --- source_subjects
    sources --- source_topics
    sources --- source_types
    projects --- project_author_affiliations
    projects --- project_authors
    projects --- project_external_ids
    projects --- project_external_urls
    projects --- project_groups
    projects --- project_rankings
    projects --- project_titles
    projects --- project_topics
    projects --- project_types
    patents --- patent_abstracts
    patents --- patent_applicants
    patents --- patent_author_affiliations
    patents --- patent_authors
    patents --- patent_external_ids
    patents --- patent_external_urls
    patents --- patent_groups
    patents --- patent_rankings
    patents --- patent_titles
    patents --- patent_topics
    patents --- patent_types
    events --- event_author_affiliations
    events --- event_authors
    events --- event_external_ids
    events --- event_groups
    events --- event_rankings
    events --- event_titles
    events --- event_types
    topics --- subject_external_ids
    affiliation_subjects -.-> subjects
    event_author_affiliations -.-> affiliations
    event_author_affiliations -.-> person
    event_authors -.-> person
    event_groups -.-> affiliations
    patent_applicants -.-> affiliations
    patent_author_affiliations -.-> affiliations
    patent_author_affiliations -.-> person
    patent_authors -.-> person
    patent_groups -.-> affiliations
    patent_topics -.-> topics
    patents -.-> topics
    person -.-> topics
    person_affiliations -.-> affiliations
    person_subjects -.-> subjects
    person_topics -.-> topics
    project_author_affiliations -.-> affiliations
    project_author_affiliations -.-> person
    project_authors -.-> person
    project_groups -.-> affiliations
    project_topics -.-> topics
    projects -.-> topics
    source_subjects -.-> subjects
    source_topics -.-> topics
    work_author_affiliations -.-> affiliations
    work_author_affiliations -.-> person
    work_authors -.-> person
    work_external_urls -.-> affiliations
    work_groups -.-> affiliations
    work_minciencias_measurements -.-> affiliations
    work_subjects -.-> subjects
    work_topics -.-> topics
    works -.-> sources
    works -.-> topics
```

Línea continua: una tabla relacionada pertenece a un registro de la tabla principal. Línea punteada: una columna de la tabla lleva a un registro de otra entidad.

## Entidades

| Entidad | Tabla principal | Clave | Diagrama |
|---|---|---|---|
| Productos | [`works`](tablas/works.md) | `work_id` | [er_works.md](er_works.md) |
| Personas | [`person`](tablas/person.md) | `person_id` | [er_person.md](er_person.md) |
| Instituciones y grupos | [`affiliations`](tablas/affiliations.md) | `affiliation_id` | [er_affiliations.md](er_affiliations.md) |
| Fuentes | [`sources`](tablas/sources.md) | `source_id` | [er_sources.md](er_sources.md) |
| Proyectos | [`projects`](tablas/projects.md) | `project_id` | [er_projects.md](er_projects.md) |
| Patentes | [`patents`](tablas/patents.md) | `patent_id` | [er_patents.md](er_patents.md) |
| Eventos (participaciones) | [`events`](tablas/events.md) | `event_id` | [er_events.md](er_events.md) |
| Tópicos y materias | [`topics`](tablas/topics.md) | `topic_id` | [er_topics.md](er_topics.md) |

[Inicio del modelo](README.md)
