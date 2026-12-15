# Context-Aware Digital Twin for Coffee Fermentation

A knowledge graph–based digital twin prototype for traceable, context-aware monitoring of post-harvest coffee fermentation. Simulated bioreactor readings are linked with the **Bioreactor Fermentation Process Ontology (BFPO)** and a provenance-annotated knowledge graph (KG), so that each observation is classified against reference ranges and explained with the domain knowledge behind it.

Developed by Karen Viviana Muñoz Portilla as part of the undergraduate thesis *Gemelos digitales con capacidades de contexto para bioprocesos de fermentación* (Universidad del Cauca, Colombia, 2026). A related journal article is under review.

## Overview

A Python simulator writes pH, °Brix and temperature readings to InfluxDB. Eclipse Ditto holds the current state of the twin, and GraphDB hosts BFPO and the KG with OWL 2 RL reasoning. Every minute (one simulated process hour), a Kestra workflow queries the KG, classifies the process state and publishes an interpretive summary that the web interface displays.

## Repository structure

| Folder | Content |
| --- | --- |
| `01_ontology` | BFPO version 1.3 (OWL) and its formalization matrix |
| `02_knowledge_graph` | Domain relationships, RML mapping, reference experimental data and the full KG export (TriG) |
| `03_implementation` | Simulator, Kestra workflow, Eclipse Ditto deployment, Docker Compose files and web interface |
| `04_queries` | SPARQL queries Q1–Q3 and two auxiliary queries |
| `05_evidence` | Archived twin snapshots and simulated trajectories of scenarios E1–E4 |


## Knowledge graph

`kg_bfpo.trig` contains five named graphs: `ontology` (BFPO 1.3), `expert_knowledge` (97 domain relationships), `provenance` (the source of each relationship), `experimental_data` (reference SIAF batch) and `current_observation` (replaced at every cycle).

## Software versions

GraphDB 11.5 · Eclipse Ditto 3.9.7 · InfluxDB 2.9.1 · Kestra 2.0 · Protégé 5.6.4 · Morph-KGC 2.10 · Python 3.13 · React 19 with TypeScript and Vite.



## License

BFPO and the knowledge graph are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The source code is released under the MIT License (see `LICENSE`).

## Citation

Muñoz Portilla, K. V. (2026). *Gemelos digitales con capacidades de contexto para bioprocesos de fermentación* [Undergraduate thesis, Universidad del Cauca].
