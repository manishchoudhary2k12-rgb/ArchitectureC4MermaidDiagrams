```mermaid
C4Component
  title Component Diagram (Level 3): AI Drafting Engine

  Container_Boundary(ai_service, "AI Drafting Engine") {
      Component(controller, "Workflow Controller", "FastAPI", "Receives requests and orchestrates the AI drafting process.")
      Component(rag_engine, "RAG Context Retriever", "Python", "Fetches relevant, approved context from the Vector DB.")
      Component(guardrail, "Guardrail Validator", "Python", "Checks output against source text to prevent hallucination.")
      Component(llm_client, "LLM Interface", "REST API", "Sends zero-temperature prompts to the frozen GenAI model.")
  }
  
  ContainerDb(vector_db, "Vector Database", "Pinecone", "Stores embedded documents.")

  Rel(controller, rag_engine, "Requests context for MSL query")
  Rel(rag_engine, vector_db, "Queries vector embeddings from")
  Rel(controller, llm_client, "Sends augmented prompt to")
  Rel(llm_client, guardrail, "Passes generated draft to")
  Rel(guardrail, controller, "Returns validated draft")