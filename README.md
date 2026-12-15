# Context-Aware Digital Twin Prototype for Coffee Fermentation

A knowledge graph–based digital twin prototype for traceable, context-aware monitoring of post-harvest coffee fermentation. The prototype links simulated bioreactor readings with the **Bioreactor Fermentation Process Ontology (BFPO)** and a provenance-annotated knowledge graph (KG). Each observation is classified against reference ranges and explained with the domain knowledge behind it.

This repository accompanies the undergraduate thesis *Gemelos digitales con capacidades de contexto para bioprocesos de fermentación* (Context-aware digital twins for fermentation bioprocesses), Electronics and Telecommunications Engineering, Universidad del Cauca, Colombia (2026), and a related journal article that is currently under review.

**Author:** Karen Viviana Muñoz Portilla

## Repository structure

| Folder | Content |
| --- | --- |
| [`01_ontology`](01_ontology) | BFPO version 1.3 (OWL) and the ontology formalization matrix (Excel, in Spanish) |
| [`02_knowledge_graph`](02_knowledge_graph) | Domain relationships (Turtle), RML mapping, reference experimental data (CSV) and the full KG export with its named graphs (TriG) |
| [`03_implementation`](03_implementation) | Bioreactor simulator (Python), Kestra workflow, Eclipse Ditto deployment, example Ditto thing, Docker Compose files and web interface |
| [`04_queries`](04_queries) | SPARQL queries used by the workflow and in the evaluation |
| [`05_evidence`](05_evidence) | Archived Ditto snapshots of the evaluated executions and the simulated trajectories of scenarios E1–E4 |

## Architecture

The prototype is organized in five layers, orchestrated by Kestra:

1. **Data acquisition.** A Python simulator reproduces a reference self-induced anaerobic fermentation (SIAF) and generates pH, °Brix, temperature and elapsed time.
2. **Transmission.** The simulator writes one reading every 10 s to InfluxDB through its HTTP API.
3. **Digital twin.** InfluxDB stores the reading history, and Eclipse Ditto keeps the current state of the bioreactor in three features: sensors, KG context and actuator.
4. **Semantic layer.** GraphDB hosts BFPO and the KG, with OWL 2 RL reasoning.
5. **Visualization.** A web interface reads the twin state from Ditto every 5 s.

Every minute (one simulated process hour), the Kestra workflow reads the latest reading, replaces the current observation in the KG, runs queries Q1–Q3, classifies the process state, builds an interpretive summary and publishes the result in Ditto.

## Software versions

| Component | Version |
| --- | --- |
| GraphDB | 11.5 (OWL 2 RL, Optimized ruleset) |
| Eclipse Ditto | 3.9.7 |
| InfluxDB | 2.9.1 |
| Kestra | 2.0 |
| Protégé | 5.6.4 |
| Morph-KGC | 2.10 |
| Python | 3.13 with `influxdb-client` |
| Web interface | React 19, TypeScript 5.8, Vite 6, Three.js |
| Runtime | Windows 11 with Docker Desktop |

## Getting started

1. **Start InfluxDB and Kestra.**
   ```bash
   cd 03_implementation
   docker compose up -d
   ```
2. **Start Eclipse Ditto.**
   ```bash
   cd 03_implementation/ditto
   docker compose up -d
   ```
3. **Configure InfluxDB.** Create the organization `cafe` and the bucket `biorreactor`, and generate an API token. Replace the placeholder `nombre_token` in `bioreactor_simulator.py` and in the `influx_token` variable of `kestra_flow.yml`. Do not commit real tokens.
4. **Load the knowledge graph.** In GraphDB, create a repository named `bfpo` with the OWL 2 RL (Optimized) ruleset and import `02_knowledge_graph/kg_bfpo.trig`, which already contains the named graphs.
5. **Create the Ditto thing** `org.cafe:biorreactor-kg`. `03_implementation/ditto_thing_example.json` shows its structure.
6. **Import the workflow.** Import `03_implementation/kestra_flow.yml` into Kestra (namespace `cafe`, flow `cdt_fermentacion`) and set the `escenario` input to the scenario being evaluated (1–4).
7. **Run the simulator.** Set `ESCENARIO` (1–4) in the script, then:
   ```bash
   pip install influxdb-client
   python 03_implementation/bioreactor_simulator.py
   ```
8. **Open the web interface.**
   ```bash
   cd 03_implementation/web_interface
   cp .env.example .env
   npm install
   npm run dev
   ```

## Named graphs

| Named graph | Content | Triples | How it is loaded |
| --- | --- | --- | --- |
| `ontology` | BFPO version 1.3 | 1,087 | OWL import |
| `expert_knowledge` | 97 domain relationships among 32 concepts | 222 | Turtle (`domain_relationships.ttl`) |
| `provenance` | PROV-O sources of the 97 relationships (literature, expert, SCA protocol) | 1,096 | Turtle |
| `experimental_data` | Nine observations of the reference SIAF batch | 340 | RML mapping with Morph-KGC |
| `current_observation` | Latest observation of the running twin | Replaced every cycle | SPARQL Update from Kestra |

Graph IRIs follow the pattern `http://w3id.org/bfpo/<name>`.

## Queries

| File | Purpose | Inference |
| --- | --- | --- |
| `Q1_variable_state.rq` | Current values with their optimal ranges and critical thresholds | Off |
| `Q2_contextual_paths.rq` | Relationship paths (up to three hops) from the measured variables | Off |
| `Q2_entity_categories.rq` | Semantic category and label of each entity reached by Q2 | Off |
| `Q3_out_of_range_relationships.rq` | Relationships of the variables outside their optimal range | Off and on |
| `KG_influences_relationships.rq` | All relationships under the general property `bfpo:influences` | Off and on |
| `KG_subPropertyOf_relationships.rq` | Subproperty hierarchy of `bfpo:influences` | Off |

Run each query against the `bfpo` repository with `infer=false` or `infer=true` as indicated.

## Simulation scenarios

| Scenario | Condition |
| --- | --- |
| E1 | Reference SIAF trajectory |
| E2 | pH evolution accelerated 1.5 times; from 64 h, linear drop to 3.5 at 96 h (overfermentation) |
| E3 | Temperature rise from 23 to 27 °C between 24 and 30 h |
| E4 | E2 acceleration without the final drop, combined with the E3 temperature rise |

## Evidence

`05_evidence` contains the six archived Ditto snapshots analyzed in the evaluation (E1 at 3 and 72 h, E2 at 50 and 89 h, E3 at 50 h and E4 at 55 h) and the simulated trajectory of each scenario (`trajectories/`). These files were recorded before the identifiers were translated, so they keep the original Spanish graph names (see the table below).

## Language and identifiers

The interpretive summary and the web interface are in Spanish, the language of the intended users. Code identifiers are kept as implemented. The main Spanish identifiers are:

| Identifier | Meaning |
| --- | --- |
| `sensores`, `contexto_kg`, `actuador` | Ditto features: sensors, KG context, actuator |
| `MEDIDO`, `KG`, `KESTRA`, `INFERIDO` | Provenance tags in the summary: measured, KG, Kestra rule, inferred |
| `procedencia` | Provenance of an alert criterion |
| `construir_contexto` | Workflow task that builds the context for the user |
| `escenario` | Scenario (1–4) |
| `conocimiento_experto`, `procedencia`, `observacion_actual` | Original names of the `expert_knowledge`, `provenance` and `current_observation` graphs, as recorded in `05_evidence` |

## License

- BFPO and the knowledge graph: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Source code: MIT License (see [`LICENSE`](LICENSE)). The web interface was built on an MIT-licensed template (see `03_implementation/web_interface/LICENSE`).

## Citation

If you use this repository, please cite the thesis:

> Muñoz Portilla, K. V. (2026). *Gemelos digitales con capacidades de contexto para bioprocesos de fermentación* [Undergraduate thesis, Universidad del Cauca].

The citation of the journal article will be added after publication.
