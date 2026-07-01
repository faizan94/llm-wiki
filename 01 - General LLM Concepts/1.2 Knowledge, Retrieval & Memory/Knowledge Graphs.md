---
author: Faizan Khan
ecosystem: "General LLM Concepts"
category: "Knowledge, Retrieval & Memory"
importance: "Very Important"
tags:
  - ai-architecture
  - knowledge-graph
---

# Knowledge Graphs

> [!abstract]
> A knowledge graph encodes information as typed entities (nodes) connected by typed relationships (edges), making structure and multi-hop paths first-class queryable objects. It is the backbone of [[GraphRAG]] and [[Codebase Knowledge Graphs]], and the structured complement to the unstructured recall of [[Vector Databases]] — where vectors answer "what is similar," the graph answers "what is connected."

## Architectural Core
A knowledge graph is a set of `(subject, predicate, object)` triples over a schema (ontology) that defines valid node and edge types. Two properties make it architecturally distinct from a [[Vector Databases|vector index]]:

- **Explicit relationships:** edges are typed and traversable, so multi-hop questions ("which services depend on a library owned by team X?") become graph walks, not similarity guesses.
- **Symbolic precision:** a node is one canonical entity, established by [[Entity Resolution]], so joins are exact rather than approximate.

The graph is durable, mutable state. Writes are triple upserts; reads are traversals or pattern matches (Cypher, SPARQL, Gremlin). It sits alongside — not instead of — vector retrieval: the graph gives structure and provenance, the vectors give fuzzy recall.

## Implementation & Orchestration
Define the ontology first — node labels, edge types, required properties — because a loose schema turns the graph into an unqueryable blob. Populate it by LLM extraction over documents or by parsing structured sources, resolving duplicates via [[Entity Resolution]], then query with a graph language:

```cypher
MATCH (t:Team)-[:OWNS]->(l:Library)<-[:DEPENDS_ON]-(s:Service)
WHERE t.name = 'data-eng'
RETURN s.name, l.name
```

Attach [[Embeddings]] to node descriptions so [[Semantic Search]] can locate an entry point, then traverse edges from there — this is the hybrid recall pattern [[GraphRAG]] formalizes. Expose graph queries to agents as an [[Model Context Protocol|MCP]] tool, and stamp every edge with [[Source Provenance]] so extracted facts remain auditable.

> [!important]
> For agentic systems, a knowledge graph is durable, structured [[Long-Term Memory Stores|long-term memory]] that survives across sessions. Storing agent-discovered facts as typed triples (rather than free-text notes) makes them re-queryable and lets [[Entity Resolution]] merge new observations into existing entities instead of accreting duplicates.

## Design Trade-offs
- **Structure vs. ingestion cost:** LLM extraction to build the graph is expensive and error-prone, the same tax [[GraphRAG]] pays.
- **Schema rigidity vs. flexibility:** a tight ontology enables clean queries but resists messy real-world data; a loose one queries poorly.
- **Freshness:** incremental updates are harder than a [[Vector Databases|vector upsert]]; drift demands re-extraction (see [[Memory Refresh & Drift Detection]]).
- **Failure mode:** poor [[Entity Resolution]] fractures one real entity into many nodes, silently breaking every traversal that should pass through it.
- **Operational burden:** graph stores add a distinct system to run, scale, and back up.

## References
- [Neo4j knowledge graph docs](https://neo4j.com/docs/getting-started/appendix/graphdb-concepts/)
- [Microsoft GraphRAG](https://microsoft.github.io/graphrag/)
- [RDF / SPARQL W3C spec](https://www.w3.org/TR/sparql11-query/)

---
*Part of the [[LLM Wiki Home|LLM Wiki]].*
