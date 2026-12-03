# Agentic Value Stream visuals

Reproducible, versioned diagram sources for the Agentic Value Stream concept.

## Why sources are versioned beside the concept

A diagram that cannot be re-rendered is a picture of a concept, not a view of
it. Every diagram here has a source file that renders to the same output on
every machine, so a reader can check the view rather than trust it.

## Layout

| File | View |
|---|---|
| `mermaid/01-semantic-position.mmd` | Semantic position in the enterprise stack |
| `mermaid/02-definition-decomposition.mmd` | The five load-bearing parts of the definition |
| `mermaid/03-eight-characteristics.mmd` | The eight characteristics, ADR-ES-005 section 4 |
| `mermaid/04-concept-properties.mmd` | Required and optional properties |
| `mermaid/05-relationship-model.mmd` | The five canonical relationships |
| `mermaid/06-intervention-model.mmd` | The five intervention models |
| `mermaid/07-invariants.mmd` | The thirteen invariants |
| `mermaid/08-concept-lifecycle.mmd` | The governed semantic lifecycle |
| `mermaid/09-repository-portfolio.mmd` | The repository portfolio map |
| `mermaid/10-catalog-binding.mmd` | Binding to the Value Stream catalog |

## Rendering

```bash
mmdc -i mermaid/01-semantic-position.mmd -o mermaid/01-semantic-position.svg
```

Labels use HTML break tags rather than literal newlines. Mermaid accepts
literal newlines inside quoted labels in some versions and rejects them in
others; the break-tag form renders identically everywhere, including on
GitHub.
