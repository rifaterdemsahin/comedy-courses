# Lesson 1 — What Is Comedy? The Ontology of Humor

> **Goal:** build a shared model of *what humor is* and *what things exist in a joke*, so we can talk about comedy precisely instead of "that was funny / that wasn't."

An **ontology** is a map of the things that exist in a domain and how they relate. For comedy, that means: what are the building blocks, what kinds of comedy are there, and what causes the laugh?

---

## 1. Four theories of why we laugh

| Theory | Core idea | Good at explaining | Weak at explaining |
|--------|-----------|--------------------|--------------------|
| **Superiority** (Plato, Hobbes) | We laugh at others' misfortune or foolishness — a "sudden glory" | Roasts, slapstick, mockery | Puns, absurdism, laughing at yourself |
| **Relief** (Spencer, Freud) | Laughter releases built-up nervous energy | Taboo jokes, tension-breaking, dark humor | Mild, gentle humor |
| **Incongruity** (Kant, Schopenhauer) | We laugh when expectation and reality don't match | Almost all joke *structure* | Why some incongruities are scary, not funny |
| **Benign Violation** (McGraw & Warren, 2010) | Humor = something is *wrong* (a violation) **and** *okay* (benign) **at the same time** | Why jokes "go too far" or "fall flat" | Still debated, but the most useful for writers |

### The benign violation model — the one to remember

```mermaid
flowchart TB
    subgraph V[Violation — something is wrong]
      direction TB
      v1[Breaks a norm:<br/>social, logical, linguistic, physical, moral]
    end
    subgraph B[Benign — it's okay]
      direction TB
      b1[Distance · Low stakes ·<br/>Alternate norm · Play frame]
    end
    V --> H((HUMOR<br/>overlap))
    B --> H
    V -. only violation .-> X1[Offense / Disgust / Fear]
    B -. only benign .-> X2[Boring / Nothing]
```

Three ways to make a violation benign:

1. **Psychological distance** — it happened long ago, far away, to someone fictional, or it's hypothetical ("tragedy + time = comedy").
2. **Weak commitment to the violated norm** — the audience doesn't care much about the rule being broken.
3. **An alternative norm** that makes it acceptable — wordplay is "wrong" language that is still "right" by another meaning.

**Diagnostic tool:** when a joke fails, ask —
- *Nobody laughed, nobody winced* → not enough **violation**. Make it sharper, more specific, more surprising.
- *People winced or groaned* → not **benign** enough. Add distance, aim at yourself or at power, lower the stakes.

🎬 **Watch**

[![What makes things funny — Peter McGraw, TEDxBoulder](https://img.youtube.com/vi/ysSgG5V-R3U/hqdefault.jpg)](https://www.youtube.com/watch?v=ysSgG5V-R3U)
**What makes things funny** — Peter McGraw (TEDxBoulder), the benign violation theory from its co-creator.

[![The Benign Violation Theory of Humor](https://img.youtube.com/vi/-GNy4c1RX5I/hqdefault.jpg)](https://www.youtube.com/watch?v=-GNy4c1RX5I)
**The Benign Violation Theory of Humor** — a short explainer.

---

## 2. The comedy ontology: what exists, and how it connects

Think of comedy as nested objects. Each level is built from the one below.

```mermaid
classDiagram
    direction LR
    class Comedian {
      persona
      point_of_view
      voice
    }
    class Set {
      duration
      opener
      closer
    }
    class Bit {
      topic
      premise
    }
    class Joke {
      form
    }
    class Setup
    class TargetAssumption
    class Connector
    class Reinterpretation
    class Punchline
    class Tag
    class Audience {
      shared_knowledge
      norms
    }
    class Laugh {
      size
      timing
    }

    Comedian "1" --> "*" Set : performs
    Set "1" *-- "*" Bit : contains
    Bit "1" *-- "*" Joke : contains
    Joke *-- Setup
    Joke *-- Punchline
    Joke o-- "0..*" Tag
    Setup --> TargetAssumption : creates
    Setup --> Connector : contains
    Punchline --> Reinterpretation : reveals
    Reinterpretation --> Connector : re-reads
    Joke --> Audience : depends on
    Audience --> Laugh : produces
    Set ..> Joke : callback references
```

### Glossary of entities

| Entity | Definition | Example |
|--------|------------|---------|
| **Comedian / Persona** | The character on stage; their attitude makes jokes believable | "Anxious overthinker," "smug know-it-all" |
| **Point of view** | The opinion the comedian holds about a topic | "Gyms are churches for people who worship mirrors" |
| **Set** | A complete performance, ordered for momentum | A 5-minute open-mic set |
| **Bit** | A cluster of jokes on one topic/premise | 90 seconds about self-checkout machines |
| **Premise** | The funny *idea* or attitude behind a bit | "Self-checkout made me an unpaid employee who gets yelled at by the register" |
| **Joke** | One complete laugh unit: setup + punchline | — |
| **Setup** | Words that lead the audience to an assumption | "I told my doctor I broke my arm in two places." |
| **Target assumption** | What the audience *believes* after the setup | "Two places" = two locations on the arm |
| **Connector** | The ambiguous element that can be read two ways | "places" |
| **Reinterpretation** | The *second* meaning of the connector | "places" = physical locations in the world |
| **Punchline** | Words that reveal the reinterpretation | "He told me to stop going to those places." |
| **Tag** | An extra punch after the punchline, no new setup | "...so I stopped going to the gym. Doctor's orders." |
| **Callback** | A later reference to an earlier joke | Mentioning "those places" again at the end of the set |
| **Act-out** | Physically/vocally playing a character or moment | Doing the voice of the self-checkout machine |
| **Audience** | Their shared knowledge and norms decide what's a violation and what's benign | Same joke kills at a nurses' party, dies at a kids' party |

The arm joke is a classic (traditional) used to show structure; you'll write your own in Lesson 3.

---

## 3. A taxonomy of comedic forms

```mermaid
mindmap
  root((Comedy))
    Verbal
      One-liner
      Pun / wordplay
      Observational
      Storytelling / anecdote
      Satire & parody
      Irony & sarcasm
    Physical
      Slapstick
      Act-outs
      Mime & clowning
    Situational
      Sitcom
      Farce / misunderstanding
      Cringe comedy
    Improvised
      Improv scenes
      Crowd work
    Conceptual
      Absurdism / surreal
      Anti-humor
      Meta-comedy
```

Every form above still runs on the same engine: **expectation → violation → safe resolution.**

---

## 4. Machine-readable ontology

The model above is also published as an RDF/OWL file you can load into Protégé, a graph database, or a knowledge base: [`../ontology/comedy-ontology.ttl`](../ontology/comedy-ontology.ttl).

---

## ✅ Do this before Lesson 2

1. Find **three** things that made you laugh this week (a video, a friend, a sign).
2. For each one, write: *What was the violation? What made it benign?*
3. Find one thing that **didn't** land (a joke that offended or bored someone). Diagnose it: too much violation, or not enough?

➡️ Next: [Lesson 2 — Anatomy of a Joke](02-anatomy-of-a-joke.md)
