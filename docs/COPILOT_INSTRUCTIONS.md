# Steam Library Graph Visualiser — Copilot Instructions

## Project

This is a personal Steam Library Graph Visualiser.

The primary goal is to provide an interactive network graph showing relationships between the user's games, tags, genres, developers, and publishers.

This is **not a recommendation system**.

Do not introduce recommendation scoring, machine-learning recommendations, or "what should I play next?" logic unless the user explicitly changes the project requirements.

## Architecture

```text
Steam
  ↓
Python ingestion
  ↓
Raw/cache data
  ↓
Normalised Pydantic models
  ↓
Neo4j in Docker
  ↓
FastAPI
  ↓
TypeScript/JavaScript frontend
  ↓
Interactive graph
```

### Technologies

* Python
* uv
* Git
* Docker Compose
* Neo4j Community
* Neo4j official Python driver
* Pydantic
* HTTPX
* FastAPI
* TypeScript/JavaScript
* Cytoscape.js as the preferred graph visualisation candidate
* pytest

## Important constraints

1. Neo4j must run through Docker.
2. Do not require a local Neo4j installation.
3. Do not commit secrets.
4. Use environment variables for credentials.
5. Use parameterised Cypher.
6. Use `MERGE` appropriately so imports are idempotent.
7. Do not make the frontend communicate directly with Neo4j.
8. Do not make the frontend communicate directly with Steam.
9. Cache raw Steam data before transforming/importing it.
10. Keep external Steam API models separate from internal domain models.
11. Do not render the entire Neo4j graph by default.
12. Graph exploration must be progressive and bounded.
13. Prefer small, testable functions.
14. Use type hints.
15. Add tests for meaningful functionality.
16. Do not add dependencies without justification.
17. Do not introduce NetworkX or pandas without a concrete requirement.

## Graph model

### Nodes

```text
(:Game)
(:Genre)
(:Tag)
(:Developer)
(:Publisher)
```

### Relationships

```text
(:Game)-[:HAS_GENRE]->(:Genre)
(:Game)-[:HAS_TAG]->(:Tag)
(:Game)-[:DEVELOPED_BY]->(:Developer)
(:Game)-[:PUBLISHED_BY]->(:Publisher)
```

### Game identity

`Game.appid` is the unique identity for a Steam game.

### Initial Game properties

```text
appid
name
release_date
header_image
playtime_minutes
last_played
owned
wishlist
```

Do not introduce a `(:Game)-[:SIMILAR_TO]->(:Game)` relationship unless explicitly requested. Similarity can initially be derived from shared tags and genres.

## Development phases

Work through these phases in order:

1. Requirements and scope
2. Python project bootstrap
3. Neo4j Docker environment
4. Python → Neo4j connectivity
5. Steam library ingestion
6. Steam data normalisation
7. Metadata enrichment
8. Neo4j schema/import
9. Graph query layer
10. FastAPI
11. Interactive frontend
12. Progressive graph exploration
13. Search/filtering
14. Optional wishlist support
15. Automated updates

Do not silently skip prerequisites.

If a requested feature belongs to a later phase, identify that before implementing it.

## Data refresh

Dynamic Steam data:

* owned games
* playtime
* last played

Target frequency: daily.

Relatively static metadata:

* tags
* genres
* developers
* publishers
* release date
* images

Target frequency: weekly/monthly or when missing.

## Graph UX

The graph should support:

* zoom
* pan
* dragging nodes
* node selection
* game search
* centring on selected games
* graph expansion
* tag expansion
* genre expansion
* filtering
* showing selected-game metadata

The graph should normally start from a selected game or search result.

Do not load thousands of nodes into the browser unnecessarily.

## Coding standards

Prefer:

```python
def get_game(appid: int) -> Game:
    ...
```

over untyped or ambiguous functions.

Prefer:

```python
driver.execute_query(
    query,
    appid=appid,
    database_=database,
)
```

over constructing Cypher with string interpolation.

Keep database access behind repository/query functions rather than scattering Cypher throughout the application.

Keep HTTP/Steam concerns separate from Neo4j persistence.

## When modifying existing code

Before changing code:

1. Identify the relevant phase.
2. Inspect existing architecture.
3. Preserve existing interfaces unless there is a strong reason to change them.
4. Add or update tests.
5. Avoid unrelated refactoring.
6. Explain significant architectural changes before implementing them.

## Definition of MVP

MVP is complete when:

* Neo4j runs in Docker.
* Steam owned games can be imported.
* Metadata can be enriched.
* Games/tags/genres/developers/publishers exist in Neo4j.
* Relationships are queryable.
* Imports are idempotent.
* FastAPI exposes graph data.
* The browser renders an interactive network graph.
* Users can zoom, pan, drag and select nodes.
* Users can search for games.
* Users can expand the graph.
* Basic filtering works.
* The entire graph is not rendered by default.
* No recommendation engine exists.
* Secrets are not committed.
