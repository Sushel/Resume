FastAPI + Pydantic (Structured Outputs & Async REST APIs): Appears in ~75% of Applied AI Engineer JDs (wrapping your RAG/agent into a production async microservice).
LangGraph (Stateful Multi-Agent Orchestration): Almost every 2026 JD lists LangChain / LangGraph side-by-side—converting one of your two-stage workflows to LangGraph on GitHub unlocks this keyword overnight.
One Named Dedicated Vector Store (pgvector or FAISS or ChromaDB): Recruiters Ctrl+F specific vector DB names alongside Neo4j.
LLM Eval & Observability (RAGAS, LangSmith, or Langfuse): OpenAI, Deloitte, and NTT DATA all explicitly screen for systematic RAG/agent evaluation & token/latency tracing.
PyTorch / Hugging Face basics: Requested in ~50% of hybrid ML + GenAI postings.

"Which exact Claude models did you pick on Bedrock (Haiku vs. Sonnet), and what did a full 321-file or 200-API batch cost in tokens/latency?" (Have a rough token/cost-per-file ballpark and model-choice rationale ready.)
"What was inside the 28% of API rewrites that reviewers edited by hand?" (Great answer: semantic signature/ownership shifts vs. 1-to-1 syntactic deprecations.)
"How did you know your BOM-sync Graph RAG agent wasn't hallucinating root causes?" (Highlight citing exact Kibana log IDs + read-only Oracle PUID rows as verifiable evidence, and prepare a small 20–30 incident offline accuracy check you can speak to.)
"In your 2-stage memory-leak LLM pipeline, why didn't the second LLM rubber-stamp the first LLM's mistakes?" (Explain prompt separation: Stage 1 focused on fixing normal + early-return paths; Stage 2 acted strictly as an adversarial C++ ownership/double-free auditor.)