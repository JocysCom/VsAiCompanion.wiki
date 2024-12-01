### Feature - Plugins: Tools and Functions

Supplying functions and tools to AI allows it to perform actions and retrieve information through natural English language requests. Below is a list of functions and examples of how you can use natural language to interact with them.

<img alt="Plugins" src="Feature_-_Plugins/JocysComVsAiCompanion_Plugins.png"  width="600" height="600">
<img alt="Source Files" src="Feature_-_Fine-Tuning/SourceFiles.jpg" width="591" height="203">
---

**CountTokens**: Counts tokens. Does not take into account special tokens.
- How many tokens are in this text?
- Calculate the token count of this content.
- What's the token length of this passage?

---

**CountFileTokens**: Counts the tokens in the specified files, excluding special tokens. Returns an array of token counts, where each count position corresponds to the file's position in the `paths` array.
- How many tokens are in 'document1.txt'?
- Calculate the token counts for these files.
- Tell me the token count for each of these documents.

---

**AutoContinue**: Use when you can't provide an answer in one response and need to split the answer. Use after reply when user asks to generate answers with permission to continue. Continue with the next part of the reply after this function call return "Please continue".
- Provide a detailed explanation of the theory of relativity.
- Give me an in-depth analysis of the French Revolution.
- Tell me everything you know about the human genome.

---

**Wait**: Wait for a specified amount of time.
- Pause for 5 seconds before proceeding.
- Wait for a moment before giving me the answer.
- Delay the response by 10 seconds.

---

**GetCurrentSystemInfo**: Get the current system information: Current Date, OS Version, Architecture, Locale, Time Zone, and GPS Geo Location.
- What's my system information?
- Tell me about the current system specs.
- Provide details about my computer's configuration.

---

**StartProcess**: Execute a process on the user's computer. Use `System.Diagnostics.ProcessStartInfo`.
- Open Notepad.
- Launch the calculator.
- Start the 'example.exe' application.

---

**RunPowerShellScript**: Execute a PowerShell script on the user's computer.
- Run this PowerShell script for me.
- Execute the PowerShell commands in 'script.ps1'.
- Can you run the following PowerShell commands?

---

**ConvertFile**: Read plain text content from files and documents. Supported source formats: .docx, .xlsx, .xls, .pdf. Supported target formats: .txt.
- Convert 'report.pdf' to text.
- Change 'data.xlsx' to a plain text file.
- Read 'document.docx' and save it as a text file.

---

**ReadFilesAsPlainText**: Read plain text content from files and documents. Supported document formats include: .docx, .xlsx, .xls, .pdf. Supports reading multiple files at once.
- Read the contents of 'file.pdf'.
- Show me the text from 'notes.docx' and 'summary.pdf'.
- Load the text from these documents.

---

**ReadFiles**: Read information and contents of files.
- Read 'example.txt' and tell me what's inside.
- Show me the metadata and content of 'data.csv'.
- Get the details of these files.

---

**WriteFileText**: Write file text content on the user's computer.
- Save the following text to 'output.txt'.
- Write this content to 'notes.txt'.
- Create a file 'message.txt' with this text.

---

**WriteFileBytes**: Write file byte content on the user's computer.
- Save these bytes to 'image.png'.
- Write binary data to 'file.bin'.
- Create 'document.dat' with this base64 content.

---

**CompareFilesAndReturnChanges**: Compares two files and returns a textual representation of the changes.
- Compare 'original.txt' and 'modified.txt' and show me the differences.
- What changes are between 'file1.docx' and 'file2.docx'?
- Show the differences between these two files.

---

**CompareContentsAndReturnChanges**: Compares two contents and returns a textual representation of the changes.
- Compare these two texts and tell me what's different.
- Show the changes between the old and new versions.
- What's the difference between this paragraph and that one?

---

**GetWebPageContents**: Retrieve content of websites by URL.
- Get the content of 'https://example.com'.
- Read the webpage at this URL.
- Fetch the text from 'https://news.site/article'.

---

**GetWebPageContentsAuthenticated**: Retrieve content of websites by URL. Use default credentials of the user.
- Access the secured page at 'https://intranet.company.com'.
- Retrieve content from this protected site.
- Get the webpage at this URL using my credentials.

---

**DownloadContent**: Download and return the content of a given URL.
- Download the file from 'https://example.com/file.pdf'.
- Get the content at this URL.
- Fetch data from 'https://api.service.com/data'.

---

**DownloadContentAuthenticated**: Download and return the content of a given URL. Use default credentials of the user.
- Download the secure file from 'https://secure.site.com/report.pdf'.
- Access content from this URL using my credentials.
- Retrieve data from the protected API endpoint.

---

**CallApi**: Performs an HTTP request to the specified API and returns its JSON response.
- Make a GET request to 'https://api.example.com/data'.
- Call the API at this URL and get the response.
- Send a POST request to this API endpoint.

---

**CallApiAuthenticated**: Performs an HTTP request to the specified API and returns its JSON response.
- Access the secured API at 'https://api.secure.com/data' using my credentials.
- Make an authenticated API call to this endpoint.
- Get data from this protected API.

---

**Send**: Send mail file text content on the user's computer.
- Send an email to 'john@example.com' with this subject and body.
- Email 'team@company.com' the following message.
- Compose an email to these recipients with the specified content.

---

**GetSolution**: Retrieves solution document.
- Show me the current solution information.
- Get details about the solution I'm working on.
- Provide information about the open solution.

---

**GetSolutionProjects**: Retrieves all projects or a specific project in the solution.
- List all projects in the solution.
- Get the project named 'MyProject'.
- Show me the details of all solution projects.

---

**EditFormatDocument**: Formats the entire content of the currently active Document according to the solution's code style settings.
- Format the current document.
- Apply code formatting to this file.
- Reformat the entire code in this document.

---

**EditFormatSelection**: Formats the currently selected code fragment in the active Document according to the solution's code style settings.
- Format the selected code.
- Apply formatting to this code block.
- Reformat this section of code.

---

**GetCurrentDocument**: Retrieves the Document currently open and active in the editor.
- Show me the current document.
- Get details about the file I'm editing.
- What's the open document?

---

**OpenDocument**: Open document and make it current active document in the editor.
- Open 'Program.cs'.
- Load the file 'example.txt' in the editor.
- Open the document at this path.

---

**SaveDocument**: Save open document in the editor.
- Save the current document.
- Save 'Document1.txt' as 'Document2.txt'.
- Save this file with a new name.

---

**CloseDocument**: Close document in the editor.
- Close 'file.txt' without saving.
- Close the current document and save changes.
- Close this document.

---

**UndoDocument**: Undo changes of open document in the editor.
- Undo the last changes in this document.
- Revert changes in 'script.js'.
- Undo edits in the current file.

---

**GetAllSolutionDocuments**: Retrieves all Documents throughout the entire solution.
- List all documents in the solution.
- Show me every file in this solution.
- Get all the solution documents.

---

**GetCurrentException**: Retrieves information about the currently caught exception, if any.
- What exception just occurred?
- Tell me about the current error.
- Get details of the recent exception.

---

**GetDocumentsOfProjectOfCurrentDocument**: Retrieves all Documents within the project of the currently active Document.
- List all files in this project.
- Show me the documents in this project.
- Get all documents in the current project.

---

**GetDocumentsOfProjectOfSelectedDocument**: Retrieves all Documents within the project of a Document selected by the user.
- Give me the files in the project containing 'Module.cs'.
- List documents in the project of this file.
- Show all files in the selected document's project.

---

**GetDocumentsSelectedInExplorer**: Retrieves all Documents currently selected in the Solution Explorer.
- What files have I selected?
- Get the documents I've selected in Solution Explorer.
- List the selected files.

---

**GetOpenDocuments**: Retrieves all Documents that are currently open in the editor.
- Which documents are open now?
- List all open files.
- Show me the open documents.

---

**GetErrors**: Retrieves a list of errors. Results can be filtered.
- Show me all errors in the project.
- List the errors in 'file.cs'.
- Get the error list filtered by severity.

---

**GetSelectedErrors**: Retrieves errors currently selected in the Error List Window.
- What errors have I selected?
- Get the details of the selected errors.
- Show me the errors I've highlighted.

---

**GetSelection**: Retrieves the selection information and data from the current active open Document.
- What's currently selected in the document?
- Show me the selected text.
- Get the details of my current selection.

---

**SetCurrentDocumentContents**: Sets the content of the currently open and active Document in the editor.
- Replace the entire content of this file with the following text.
- Overwrite the current document with this content.
- Set this text as the content of the open document.

---

**ModifyCurrentDocument**: Modifies text content of the currently open and active Document in the editor.
- Starting from line 10, delete 5 lines and insert this text.
- At line 20, replace the next 3 lines with this code.
- Insert this content at line 15.

---

**SetSelection**: Sets the selection within the active Document based on the provided data.
- Select all text in the document.
- Highlight lines 5 to 10.
- Change the selection to this range.

---

**ModifySelection**: Modifies text content of the current selection.
- Replace the selected text with this code.
- Delete the current selection and insert this content.
- Update the selected lines with this text.

---

**SearchAndSaveFilesToTable**: Searches for files and inserts them into a database table with a unique Id column.
- Search for all '.txt' files and save them to the database.
- Index files in the 'Documents' folder.
- Find files matching this pattern and store them.

---

**SearchEmbeddings**: Search the embedding database for relevant content in files and documents.
- Find documents related to 'machine learning'.
- Search for content about 'climate change' in the embeddings.
- Retrieve documents matching this query.

---

**AISpeak**: Triggers the AI Avatar to articulate the provided text through speech synthesis.
- Read this message aloud.
- Speak the following text.
- Say this out loud.

---

**PlayText**: Start playing text. This could be used for speaking with the user or narrating books or stories.
- Play this text using the voice of 'Emma'.
- Narrate this story.
- Read the following passage.

---

**StopText**: Stop text-to-speech playback.
- Stop speaking.
- Cancel the narration.
- Stop the playback.

---

**TextToSpeech**: Generates audio using the specified prompt by using OpenAI TTS (text-to-speech) voice models.
- Generate speech from this text.
- Convert this text to audio.
- Create an audio file of this message.

---

**TranscribeAudio**: Transcribes the provided audio files to text using the OpenAI transcription service.
- Transcribe the audio file 'interview.mp3'.
- Convert 'speech.wav' to text.
- What is said in this audio file?

---

**AnalysePictures**: Analyzes visual content (pictures/photos) based on given instructions using an AI model.
- Analyze this image and describe what's happening.
- Tell me what's in 'photo.jpg'.
- Examine 'diagram.png' and provide insights.

---

**CaptureImage**: Capture an image of the screen, window, or a defined region based on supplied parameters.
- Take a screenshot of my screen.
- Capture the active window.
- Take a snapshot of this region.

---

**GenerateImage**: Generates an image using the specified prompt.
- Create an image of a sunset over the mountains.
- Generate a picture of a futuristic city.
- Make an image based on this description.

---

**ModifyImage**: Modify an image using the specified prompt.
- Edit 'picture.jpg' to add a rainbow.
- Modify 'image.png' to make it black and white.
- Change the background of 'photo.jpg' to a beach scene.

---

**GetPdfMetadata**: Counts the pages in the specified PDF files and reads metadata.
- How many pages are in 'document.pdf'?
- Get metadata from 'report.pdf'.
- Tell me about this PDF file.

---

**ConvertPdfToImage**: Convert PDF to Image.
- Convert 'document.pdf' to images.
- Turn each page of 'ebook.pdf' into a JPG.
- Make images from the PDF file.

---

**ConvertPdfToStructuredJson**: Converts a PDF file to structured JSON format.
- Convert 'form.pdf' to JSON data.
- Extract structured data from 'invoice.pdf'.
- Turn this PDF into a JSON format.

---

**GetList**: Get list information.
- Show me the list named 'Tasks'.
- Get details about the 'Shopping' list.
- Retrieve information about the 'ProjectIdeas' list.

---

**GetListNames**: Get list names filtered by an optional regular expression pattern.
- List all my lists.
- Show me lists that start with 'A'.
- What lists do I have that match this pattern?

---

**GetLists**: Get lists filtered by regular expression pattern.
- Get all lists matching 'Work.*'.
- Show me lists that contain '2021'.
- Retrieve lists that follow this pattern.

---

**LoadListFromCsv**: Load items into existing list from a CSV file.
- Import items to 'Contacts' list from 'contacts.csv'.
- Load data into 'Inventory' list from this CSV file.
- Update 'Employees' list with 'staff.csv'.

---

**CreateList**: Creates a new list.
- Create a new list called 'BooksToRead'.
- Make a list named 'Ideas'.
- Set up a list with this name and description.

---

**UpdateList**: Updates an existing list.
- Update the 'BooksToRead' list's description.
- Change the instructions for the 'Tasks' list.
- Modify the 'Goals' list.

---

**DeleteList**: Deletes an existing list.
- Delete the 'OldProjects' list.
- Remove the list named 'Temporary'.
- Get rid of 'TestList'.

---

**ClearList**: Clears all items from a list.
- Clear all items from the 'Shopping' list.
- Empty the 'Tasks' list.
- Remove all entries from the 'Reminders' list.

---

**SortList**: Sort items by key.
- Sort the 'Contacts' list alphabetically.
- Organize the 'Tasks' list by priority.
- Arrange the 'Items' list in order.

---

**UpdateListItem**: Sets or adds an item to a list.
- Add 'Buy milk' to the 'Shopping' list.
- Set the status of 'Task1' in the 'Tasks' list to 'Completed'.
- Update item 'Book A' in the 'Reading' list with this value.

---

**GetListItem**: Retrieves an item from a list.
- Get 'Item1' from the 'Inventory' list.
- Show me details of 'Task2' in the 'Tasks' list.
- Retrieve 'Note3' from the 'Notes' list.

---

**DeleteListItem**: Deletes an item from a list.
- Remove 'Buy eggs' from the 'Shopping' list.
- Delete 'Task5' in the 'Tasks' list.
- Erase 'Entry1' in the 'Journal' list.

---

**GetListItems**: Retrieves all items from a list.
- List all items in the 'Wishlist'.
- Show me the contents of the 'ToDo' list.
- Get items from the 'Projects' list.

---

**GetCurrentCanvasPath**: Retrieve current canvas path.
- What's the path of the current canvas?
- Get the location of the canvas I'm working on.
- Where is the active canvas stored?

---

**GetCanvasContent**: Get the content of the canvas.
- Show me the content of the current canvas.
- What's on the canvas right now?
- Retrieve the canvas data.

---

**SetCanvasContent**: Set the content of the canvas.
- Update the canvas with this content.
- Set the canvas to display this.
- Change the content of the current canvas.

---

**GetDisplayInfo**: Get information about all displays.
- Tell me about my monitors.
- Get display information.
- How many screens are connected?

---

**GetAllTopLevelWindowPaths**: Retrieve paths to all top-level windows on the desktop.
- List all open applications.
- What windows are currently open?
- Show me all top-level windows.

---

**GetElementProperties**: Get properties of a UI element specified by its path.
- Get properties of this UI element.
- Tell me about the element at this path.
- Retrieve information on this control.

---

**FindElementsByConditions**: Find UI elements matching specific conditions.
- Find elements with name 'Submit'.
- Locate UI components that match these conditions.
- Search for controls with these properties.

---

**GetElementChildren**: Retrieve the child elements of a specified UI element.
- What are the child elements of this window?
- List the controls inside this panel.
- Get the elements within this container.

---

**WaitForElement**: Waits for a UI element specified by its path to become available within a given timeout.
- Wait for the 'Login' button to appear.
- Pause until this element is available.
- Wait up to 10 seconds for this control.

---

**IsElementAvailable**: Checks if a UI element specified by its path is currently available.
- Is the 'Submit' button currently visible?
- Check if this element is present.
- Is this control available now?

---

**GetElementTree**: Retrieves the UI element hierarchy starting from the specified element.
- Show me the UI tree starting at this window.
- Get the hierarchy of elements from this point.
- Retrieve the element structure here.

---

**CaptureElementImageToFile**: Captures an image of the specified UI element.
- Take a screenshot of the 'Settings' window.
- Capture an image of this UI element.
- Save a picture of this control.

---

**GetElementFromPoint**: Retrieves information about the element currently under the point.
- What's under the cursor at position (100,200)?
- Get the UI element at these coordinates.
- Tell me about the element at this point.

---

**GetMousePosition**: Retrieves the current mouse cursor position.
- Where is my mouse cursor?
- Get the current position of the mouse.
- What are the coordinates of the cursor?

---

