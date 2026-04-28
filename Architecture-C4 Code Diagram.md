```mermaid
classDiagram
  direction RL
  class WorkflowController {
    +receiveQuery(queryId: UUID)
    -buildPrompt(context: List) String
  }
  class RAGContextRetriever {
    +fetchContext(queryText: String) List
    -connectToPinecone() Boolean
  }
  class LLMInterface {
    +generateDraft(prompt: String) String
  }

  WorkflowController --> RAGContextRetriever : uses
  WorkflowController --> LLMInterface : uses