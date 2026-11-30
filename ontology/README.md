# The Comedy Ontology

A formal model of comedy: the **classes** (Joke, Setup, Connector, Punchline, Technique…), the **relations** between them (a Setup *creates* a Target Assumption; a Punchline *reveals* a Reinterpretation that *rereads* the Connector), and **case-study individuals** (the four comedians).

📄 **File:** [`comedy-ontology.ttl`](comedy-ontology.ttl) (RDF/OWL in Turtle syntax)

## Core model

```mermaid
flowchart TB
    Comedian -->|performs| Set
    Comedian -->|hasPersona| Persona
    Set -->|containsBit| Bit
    Bit -->|hasPremise| Premise
    Bit -->|containsJoke| Joke
    Joke -->|hasSetup| Setup
    Joke -->|hasPunchline| Punchline
    Joke -->|hasTag| Tag
    Setup -->|creates| TargetAssumption
    Setup -->|containsConnector| Connector
    Punchline -->|reveals| Reinterpretation
    Punchline -->|endsWith| PunchWord
    Reinterpretation -->|rereads| Connector
    Joke -->|violates| Norm
    Joke -->|framedBy| BenignFrame
    Joke -->|dependsOn| Audience
    Audience -->|holdsNorm| Norm
    Audience -->|produces| Laugh
```

## Technique & timing hierarchy

```mermaid
flowchart LR
    T[Technique] --> M[Misdirection]
    T --> R[Reversal]
    T --> E[Exaggeration]
    T --> L[Literalism]
    T --> A[Analogy]
    T --> R3[Rule of three]
    T --> CB[Callback]
    T --> AO[Act-out]
    T --> SFX[Sound effect]
    T --> SV[Saver]
    T --> RF[Recurring format]
    TE[Timing element] --> B[Beat]
    TE --> H[Hold]
    TE --> PC[Pace change]
```

## Using the file

- **Protégé:** File → Open → `comedy-ontology.ttl`
- **Python (rdflib):**
  ```python
  from rdflib import Graph
  g = Graph().parse("ontology/comedy-ontology.ttl")
  q = """
  PREFIX : <https://rifaterdemsahin.github.io/comedy-courses/ontology#>
  PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
  SELECT ?name ?technique WHERE {
    ?c a :Comedian ; rdfs:label ?name ; :usesTechnique ?t .
    ?t a ?tc . ?tc rdfs:label ?technique .
  }"""
  for row in g.query(q):
      print(row.name, "→", row.technique)
  ```

The concepts are explained in [Lesson 1 — The Ontology of Comedy](../lessons/01-ontology-of-comedy.md).
