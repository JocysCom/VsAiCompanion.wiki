### Communication

Flow diagram, illustrating the communication process within a desktop AI application. It maps out the sequential interactions between the user interface (UI), the application (APP), various external APIs for embedding and chatting purposes, a database, and the operating system for executing function calls.

```
AI COMPANION (C# APP)
│
│    USER (UI)
│◄── prompt text
│
│    EMBEDDING API (TEXT-EMBEDDING-ADA-002, HTTPS, TCP 443)
├──► prompt text
│◄── prompt vectors
│
│    EMBEDDING DATABASE (SQL, File or TCP 1433)
├──► prompt vectors
│◄── relevant documents
│
│    CHAT API (GPT-4, HTTPS, TCP 443)
├──► chat history: prompt text + relevant documents
│◄── function calls 
│
:FC
│    EXECUTION (APP or OS)
├──► function calls
│◄── function results
│
│    CHAT API (GPT-4, HTTPS, TCP 443)
├──► chat history: prompt text + relevant documents + function results
│◄── prompt results or if more function calls, GOTO FC
│
│    USER (UI)
└──► prompt results
```
