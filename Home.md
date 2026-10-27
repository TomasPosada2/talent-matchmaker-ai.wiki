# Talent Matchmaker AI

Sistema que reemplaza la preselección manual de candidatos por un pipeline que
ingiere hojas de vida, extrae la información con evidencia textual verificable
y compara candidatos contra una vacante devolviendo un ranking justificable
línea por línea.

**Principio de aceptación de todo el producto:** ningún campo se inventa. Si
el dato no está en el documento de origen, queda en `null`.

## Equipo

- Tomás Posada
- Mateo Arango
- Sara Jaramillo

## Enlaces

| Recurso | Enlace |
|---|---|
| Repositorio | https://github.com/TomasPosada2/talent-matchmaker-ai |
| Product Backlog (issues) | https://github.com/TomasPosada2/talent-matchmaker-ai/issues |
| Milestones (por sprint) | https://github.com/TomasPosada2/talent-matchmaker-ai/milestones |
| Tablero (GitHub Projects) | https://github.com/users/TomasPosada2/projects/1 |
| Documentación técnica | https://github.com/TomasPosada2/talent-matchmaker-ai/tree/main/docs |

## Páginas de este wiki

- [Product Goal](Product-Goal) — la meta de producto completa
- [Sprint Goals (1-8)](Sprint-Goals) — qué se propuso y qué se cerró en cada sprint
- [Architecture](Architecture) — arquitectura, cómo funciona el agente y el asistente
- [Future Work](Future-Work) — lo que falta y el backlog priorizado

## Cómo probarlo

`docker compose up -d --build` y luego
`docker compose run --rm api python scripts/seed_demo.py`; el dashboard queda
en http://localhost:8501. Guía completa en el
[runbook](https://github.com/TomasPosada2/talent-matchmaker-ai/blob/main/docs/runbook.md).
