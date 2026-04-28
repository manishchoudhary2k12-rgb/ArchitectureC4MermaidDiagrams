```mermaid
C4Container
  title Container Diagram (Level 2): MedInfo AI Copilot

  Person(msl, "Medical Science Liaison", "Field team member.")
  
  System_Boundary(c1, "MedInfo AI Copilot") {
      Container(web_app, "Web UI", "React.js", "Provides the frictionless interface for MSLs and PharmDs.")
      Container(api, "API Gateway", "Node.js", "Handles routing, authentication, and business logic.")
      Container(ai_service, "AI Drafting Engine", "Python / LangChain", "Executes the RAG workflow and interfaces with the LLM.")
      ContainerDb(vector_db, "Vector Database", "Pinecone", "Stores embedded, approved clinical study reports.")
  }

  Rel(msl, web_app, "Uses", "HTTPS")
  Rel(web_app, api, "Makes API calls to", "JSON/HTTPS")
  Rel(api, ai_service, "Delegates drafting tasks to", "gRPC")
  Rel(ai_service, vector_db, "Retrieves compliance context from", "TCP")