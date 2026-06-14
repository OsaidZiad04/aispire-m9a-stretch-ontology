# Sample SPARQL Queries

This file contains three sample SPARQL queries for the AI Project Portfolio Ontology.

## Query 1 — Subclass-aware project lookup

**Goal:** Return all projects that are instances of `:AIProject` or any subclass of `:AIProject`.

```sparql
PREFIX : <http://aispire.example.org/portfolio/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?project ?type
WHERE {
  ?project a ?type .
  ?type rdfs:subClassOf* :AIProject .
}
ORDER BY ?project
```

## Query 2 — SKOS-disambiguated project lookup

**Goal:** Find the SOC Copilot project even when the search label matches an alternative SKOS label instead of the canonical label.

```sparql
PREFIX : <http://aispire.example.org/portfolio/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

SELECT ?project ?labelPredicate
WHERE {
  ?project ?labelPredicate "SOC Copilot" .

  FILTER (
    ?labelPredicate = skos:prefLabel ||
    ?labelPredicate = skos:altLabel
  )
}
```

## Query 3 — Projects with optional GitHub URLs

**Goal:** List all AI projects and return their GitHub URL only when it is available.

```sparql
PREFIX : <http://aispire.example.org/portfolio/>

SELECT ?project ?githubUrl
WHERE {
  ?project a :AIProject .

  OPTIONAL {
    ?project :githubUrl ?githubUrl .
  }
}
ORDER BY ?project
```
