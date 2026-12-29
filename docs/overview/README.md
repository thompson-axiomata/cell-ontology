# Cell Ontology (CL) at a glance

![Cell Ontology (CL) overview: Top level; Reused ontologies; Cell types](overview.svg)

Drawn from CL v2026-12-22. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Top level | Core biology (COB) (5), Basic Formal Ontology (3) |
| Reused ontologies | Gene Ontology (7,752), Uberon anatomy (5,253), Protein Ontology (980), PATO qualities (203), ChEBI chemicals (178), NCBI Taxonomy (119) |
| Cell types | Neural cells (632), Blood and immune cells (704), Epithelial cells (695), Muscle cells (147), Stem cells (111), Connective tissue cells (240), Secretory cells (702), Other cells (390) |

## Relationships on the map

- Blood and immune cells → `has plasma membrane part` → Protein Ontology
- Gene Ontology → `results in development of` → Uberon anatomy
- Gene Ontology → `has primary input` → ChEBI chemicals
- Blood and immune cells → `capable of` → Gene Ontology
- Epithelial cells → `part of` → Uberon anatomy
- Neural cells → `has soma location` → Uberon anatomy
- Other cells → `part of` → Uberon anatomy
- Neural cells → `expresses` → Protein Ontology
- Epithelial cells → `capable of` → Gene Ontology

## Try a query

This lists the largest class families. It works in any SPARQL 1.1 tool.

```sparql
# The classes with the most direct subclasses: a quick way to see how an ontology is organized.
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?children (SAMPLE(STR(?l)) AS ?label) ?class WHERE {
  { SELECT ?class (COUNT(DISTINCT ?child) AS ?children) WHERE {
      ?child rdfs:subClassOf ?class FILTER(isIRI(?class) && isIRI(?child))
    } GROUP BY ?class ORDER BY DESC(?children) LIMIT 12 }
  OPTIONAL { ?class rdfs:label|skos:prefLabel ?l FILTER(LANG(?l) = "" || LANGMATCHES(LANG(?l), "en")) }
} GROUP BY ?class ?children ORDER BY DESC(?children) ?class
```

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
