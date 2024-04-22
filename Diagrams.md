### Communication

```
APP
│    USER (UI)
│◄── prompt text
│
│    EMBEDDING API (HTTPS, TEXT-EMBEDDING-ADA-002)
├──► prompt text
│◄── prompt vectors
│
│    EMBEDDING DATABASE (SQL)
├──► prompt vectors
│◄── relevant documents
│
│    CHAT API (HTTPS, GPT-4)
├──► prompt text + relevant documents
│◄── function calls 
│
:FC
│    EXECUTION (OS)
├──► function calls
│◄── function results
│
│    CHAT API (HTTPS, GPT-4)
├──► prompt text + relevant documents + function results
│◄── prompt results or if more function calls, GOTO FC
│
│    USER (UI)
└──► prompt results
```
