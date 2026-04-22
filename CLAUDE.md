# Krang: Personal Second Brain — LLM Wiki

Mode: D (Personal / Second Brain)
Purpose: Segundo cerebro personal — metas, aprendizaje, proyectos
Owner: logiaide61
Created: 2026-04-22

## Structure

```
wiki/
├── goals/         # metas personales y profesionales con seguimiento
├── learning/      # conceptos en proceso de dominio, desarrollo de habilidades
├── people/        # relaciones, contexto compartido, follow-ups
├── areas/         # áreas de vida: salud, finanzas, carrera, creatividad
└── resources/     # libros, cursos, herramientas de referencia
_meta/
├── index.md       # catálogo maestro de todas las páginas
├── log.md         # registro cronológico (append-only, nuevas entradas arriba)
└── hot-cache.md   # resumen de contexto reciente (~500 palabras)
_templates/        # plantillas para cada tipo de nota
.raw/              # fuentes originales sin modificar
```

## Conventions

- All notes use YAML frontmatter: type, status, created, updated, tags (minimum)
- Wikilinks use [[Note Name]] format: filenames are unique, no paths needed
- .raw/ contains source documents: never modify them
- _meta/index.md is the master catalog: update on every ingest
- _meta/log.md is append-only: never edit past entries
- New log entries go at the TOP of the file

## Operations

- Ingest: drop source in .raw/, say "ingest [filename]"
- Query: ask any question — Claude reads index first, then drills in
- Lint: say "lint the wiki" to run a health check
- Save: say "save this" or run /save to file the current conversation
- Research: run /autoresearch [topic] for a full research loop
- Canvas: run /canvas to generate a visual map

## Wiki Knowledge Base

When starting a new session, read in this order:
1. _meta/hot-cache.md first (~500 words, recent context)
2. _meta/index.md if more context needed (full catalog)
3. wiki/<area>/_index.md for domain specifics
4. Individual wiki pages only as needed
