### Embedding

The embedding feature enables searching for content based on its meaning. AI can utilize an embedding database to find relevant information and files.

Applications can store embedding data in two types of databases:

1. Microsoft SQL Server - An enterprise-grade database.<br />
   https://www.microsoft.com/en-us/sql-server/sql-server-downloads
   
   Microsoft SQL Server Management Studio (SSMS) - For management and administration.<br />
   https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms

2. SQLite - The most widely used portable database engine globally.<br />
   https://www.sqlite.org
   
   To browse and edit SQLite database files, you can use SQLite Studio.<br />
   https://sqlitestudio.pl
   
### Create AI Embeddings Database

To create an Embeddings Database, go to the [Embeddings] tab.

<img alt="Add new Embeddings" src="Feature---Embeddings/Embeddings.jpg" width="510" height="330" />

1. Click the [+] button in the list to create a new Embeddings Item.
2. Rename the new item.
3. Select an AI service.
4. Select an AI embedding model.
5. Browse to the folder containing the context data. Supported file types include plain text, Word documents, Excel, and PDF files.
6. Specify a unique Group Name for your data.
7. Assign a unique Group flag to customize which data will be used for the specified group name.
8. Click the [Process] button.
9. Optionally provide additional instructions for the data.

Testing:

10. Enter a user message.
11. Click the [Search] button to find the most relevant data to tailor the AI's answer.   

### Chat with AI that use Embeddings Database

To create a chat with an embeddings database, follow these steps:

<img alt="Add new Embeddings Task" src="Feature---Embeddings/Embeddings_Task.jpg" width="510" height="330" />

1. Go to the [Tasks] tab.
2. Click on the [Chat] button or click the [+] button in the list to create a new task item.
3. Optionally, you can rename the chat item.
4. Inside the Chat panel, select the [Embeddings] tab.
5. Check the box that says "[x] Use Embeddings" to enable it.
6. Type in the same Group Name that you used when creating the embedding database.

From this moment onwards, the app will provide the AI with the most relevant information from the embeddings database for processing.