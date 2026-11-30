# Comedy Courses — How Comedy Works & How to Make It

A practical, six-session class on **making comedy**: what humor *is* (the ontology), how a joke is built, how to **tell** it (timing and delivery), and how to **design** bits and full sets.

> 🌐 **Website:** https://rifaterdemsahin.github.io/comedy-courses/ has a shared menu, playable embedded videos, and rendered diagrams.
> On GitHub, each lesson shows video thumbnails that link to YouTube.

---

## Who this is for

- Beginners who want to write and perform their first 5 minutes of stand-up
- Speakers, teachers, and presenters who want humor that lands
- Writers who want a shared vocabulary for *why* something is funny

No experience needed. Bring a notebook and something that annoys you.

## Course map

| # | Session | Core question | You leave with |
|---|---------|---------------|----------------|
| 1 | [What Is Comedy? — The Ontology](lessons/01-ontology-of-comedy.md) | Why do we laugh at all? | A model of humor: incongruity, violation, benign frame |
| 2 | [Anatomy of a Joke](lessons/02-anatomy-of-a-joke.md) | What are the parts of a joke? | Setup, target assumption, connector, reinterpretation, punch, tag |
| 3 | [Writing Jokes](lessons/03-writing-jokes.md) | Where do jokes come from? | 20 raw premises → 5 working jokes |
| 4 | [Timing & Delivery](lessons/04-timing-and-delivery.md) | How do I *tell* it? | Pause, rhythm, word order, act-outs, laugh handling |
| 5 | [Designing Bits & Sets](lessons/05-designing-a-set.md) | How do jokes become a show? | Rule of three, callbacks, a 5-minute set list |
| 6 | [Workshop & Showcase](lessons/06-workshop-and-showcase.md) | Does it work on real people? | A performed, recorded, reviewed set |

## Comedian case studies

| Comedian | Engine | Study for |
|----------|--------|-----------|
| [Jimmy Carr](comedians/jimmy-carr.md) 🇬🇧 | Dark one-liners | Word economy, misdirection, punch word last |
| [Johnny Carson](comedians/johnny-carson.md) 🇺🇸 | Monologue & Carnac | The hold, savers, format design |
| [Eddie Murphy](comedians/eddie-murphy.md) 🇺🇸 | Act-out storytelling | Characters, voices, energy |
| [Cem Yılmaz](comedians/cem-yilmaz.md) 🇹🇷 | Observational caricature | Sound effects, physicality, callbacks |

Supporting material:

- 🧠 [`ontology/`](ontology/README.md): the comedy ontology as a machine-readable RDF/OWL file, with diagrams
- 🎬 [`videos.md`](videos.md) — the full video library, grouped by topic
- 👩‍🏫 [`class/instructor-guide.md`](class/instructor-guide.md) — minute-by-minute session plans for teaching this as a class
- 📝 [`class/worksheets.md`](class/worksheets.md) — printable exercises, joke map template, and the set-review rubric

## The whole course on one page

```mermaid
flowchart LR
    A[Observation /<br/>Pain / Truth] --> B[Premise<br/>'X is weird because Y']
    B --> C[Setup<br/>builds an assumption]
    C --> D{Connector<br/>ambiguous element}
    D --> E[Punchline<br/>reveals 2nd meaning]
    E --> F[Tags<br/>extra laughs]
    F --> G[Bit]
    G --> H[Set<br/>opener · body · closer · callbacks]
    E -. timing: pause,<br/>punch word last .-> E
```

**The one-sentence theory:** a joke leads you to *one* interpretation, then reveals a *second*, surprising-but-valid one — and the surprise is safe enough to enjoy.

## How to use this repo

- **Self-study:** do one lesson per week; complete the "Do this" exercise at the end of each lesson before moving on.
- **Teaching:** follow [`class/instructor-guide.md`](class/instructor-guide.md). Each session is 2 hours.
- **Local preview:** `bundle exec jekyll serve` (with the `github-pages` gem), then open http://localhost:4000/comedy-courses/

## A note on the videos

All videos are third-party YouTube content, linked and embedded for educational purposes. Credit belongs to their creators. If a link goes dead, search the title — and open an issue so it can be replaced.
