### Communication

Flow diagram, illustrating the communication process within a desktop AI application. It maps out the sequential interactions between the user interface (UI), the application (APP), various external APIs for embedding and chatting purposes, a database, and the operating system for executing function calls.

```
    AI COMPANION (C# DESKTOP APP)
    │
    │    USER (UI)
    │◄── prompt text
    │
    │    EMBEDDING API (TEXT-EMBEDDING-ADA-002, https://api.openai.com/v1/)
    ├──► prompt text
    │◄── prompt embedding vectors
    │
    │    EMBEDDING DATABASE (SQL, File or tcp://sql.company.local:1433)
    ├──► prompt embedding vectors
    │◄── relevant documents
    │
    │    CHAT API (GPT-4, HTTPS, https://api.openai.com/v1/)
    ├──► chat history: prompt text + relevant documents
    │◄── function calls 
    │
    │    EXECUTION (APP or OS)
┌──►├──► function calls
│   │◄── function results
│   │
│   │    CHAT API (GPT-4, https://api.openai.com/v1/)
│   ├──► chat history: prompt text + relevant documents + function results
└───│◄── prompt results or more function calls
    │
    │    USER (UI)
    └──► prompt results

AI COMPANION - Intelligent assistance application
USER - End-user interface
EMBEDDING API - Translates words into numbers that represents meaning.
EMBEDDING DATABASE - Storage for embeddings
CHAT API - Conversational language model
EXECUTION - Command execution service
```
