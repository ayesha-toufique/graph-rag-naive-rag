# Project 4 — Graph RAG vs Naïve RAG

## Topics covered
- Naïve/vector RAG baseline
- Knowledge graph concepts: entities, relations and triples
- Entity and relationship extraction (small curated graph in starter notebook)
- Graph traversal and neighborhood retrieval
- Hybrid graph + vector retrieval concept
- Multi-hop and relationship-oriented questions
- Comparative evaluation: retrieval hit rate, answer evidence and latency
- Fine-tuning vs RAG decision considerations (summarized in final manual)

## Implementation
Run `04_graph_rag_vs_naive_rag.ipynb`. The notebook uses a small explicit knowledge graph and a vector index over the same text corpus. The graph triples are curated for transparency; a production system would need a validated entity/relation extraction pipeline.

## Expected artifacts
- Graph nodes and edges
- Naïve retrieval outputs
- Graph retrieval outputs
- Side-by-side evaluation and timing
- `project4_results.json`

## Limitations
This starter Graph RAG is a compact educational graph-retrieval prototype, not a reproduction of Microsoft's full GraphRAG indexing and community-summary pipeline. The final report must state this distinction clearly.
