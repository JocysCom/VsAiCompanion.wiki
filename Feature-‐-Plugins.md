### Feature - Plugins: Tools and Functions

Supplying functions and tools to AI allows it to perform actions and retrieve information through natural English language requests. Below is a list of functions and examples of how you can use natural language to interact with them. 

<img alt="Plugins" src="Feature_-_Plugins/JocysComVsAiCompanion_Plugins.png"  width="600" height="600">

### TOP 5

**GenerateImage**: Generates an image using the specified prompt.

- Create an image of a sunset over mountains.
- Generate a picture of a futuristic city.
- Make an illustration of a robot assistant.

**TranscribeAudio**: Transcribes the provided audio files to text using the OpenAI transcription service.

- Transcribe this audio recording into text.
- Convert my voice memo to words.
- What is being said in this audio file?

**ReadFilesAsPlainText**: Read plain text content from files and documents. Supports reading multiple files at once.

- Read the contents of "notes.txt".
- Show me what's in "report.docx".
- Extract text from these documents.

**GetCurrentDocument** (Visual Studio): Retrieves the Document currently open and active in the editor.

- What's the content of the current document?
- Summarize the file I'm working on.
- Show me the details of the open file.

**CallApi**: Performs an HTTP request to the specified API and returns its JSON response.

- Fetch data from the weather API.
- Get the latest exchange rates.
- Call the API to retrieve user information.

### Other

**AISpeak**: Triggers the AI Avatar to articulate the provided text through speech synthesis.
- Read this message aloud.
- Can you speak the following text?
- Please say "Hello, how are you?" out loud.

**AnalysePictures**: Analyzes visual content (pictures/photos) based on given instructions using an AI model.
- Analyze these images for text.
- What objects are present in this picture?
- Examine this photo and describe what's happening.

**AutoContinue**: Use when you can't provide an answer in one response and need to split the answer.
- Continue with the next part.
- Please keep going.
- Provide more details on the previous topic.

**CallApiAuthenticated**: Performs an HTTP request to the specified API and returns its JSON response using user credentials.
- Fetch my private data from the API.
- Access the authenticated endpoint and get the data.
- Call the API using my credentials.

**CaptureElementImageToFile**: Captures an image of the specified UI element.
- Take a screenshot of this window.
- Capture the image of the button.
- Save a picture of the dialog box.

**CaptureImage**: Capture an image of the screen, window, or defined region.
- Take a screenshot of my screen.
- Capture the active window as an image.
- Grab a snapshot of this area.

**ClearList**: Clears all items from a list.
- Empty the shopping list.
- Clear all tasks from my to-do list.
- Remove all items from the "Books to Read" list.

**CloseDocument**: Close document in the editor.
- Close the current file.
- Exit the document without saving.
- Shut the open document.

**CompareContentsAndReturnChanges**: Compares two contents and returns a textual representation of the changes.
- Compare these two text versions and show differences.
- What has changed between revision A and B?
- Highlight the edits made between these documents.

**CompareFilesAndReturnChanges**: Compares two files and returns a textual representation of the changes.
- Find the differences between file1.txt and file2.txt.
- What changed between the old and new versions?
- Show the changes made to this code file.

**ConvertFile**: Read plain text content from files and documents.
- Convert "report.docx" to a text file.
- Change the format of "data.xlsx" to .txt.
- Read and save "document.pdf" as text.

**ConvertPdfToImage**: Convert PDF to Image.
- Convert this PDF into images.
- Turn each page of "ebook.pdf" into photos.
- Change "slides.pdf" into a series of images.

**ConvertPdfToStructuredJson**: Converts a PDF file to structured JSON format.
- Convert "form.pdf" into JSON data.
- Extract structured data from this PDF.
- Turn this PDF file into a JSON file.

**CountFileTokens**: Counts the tokens in the specified files.
- How many tokens are in "script.py"?
- Count tokens in these files.
- Calculate the token count for "essay.txt".

**CountTokens**: Counts tokens. Does not take into account special tokens.
- How many tokens are in this text?
- Calculate the token usage for this message.
- Count the tokens in the following content.

**CreateList**: Creates a new list.
- Create a new list called "Grocery Items".
- Start a list named "Project Tasks".
- Make a list for "Books to Buy".

**DeleteList**: Deletes an existing list.
- Delete the list "Vacation Ideas".
- Remove the "Old Tasks" list.
- Get rid of the "Archived Notes" list.

**DeleteListItem**: Deletes an item from a list.
- Remove "Milk" from the shopping list.
- Delete "Chapter 3" from the agenda.
- Take "Exercise" off my daily tasks.

**DownloadContent**: Download and return the content of a given URL.
- Download the webpage at this URL.
- Fetch the content from "example.com".
- Get data from the specified link.

**DownloadContentAuthenticated**: Download and return the content of a given URL using default user credentials.
- Access and download protected content from this URL.
- Fetch my private data from the link.
- Retrieve content requiring authentication.

**EditFormatDocument**: Formats the entire content of the currently active Document according to the solution's code style settings.
- Format this code file according to style guidelines.
- Fix the formatting in this document.
- Apply proper styling to the entire text.

**EditFormatSelection**: Formats the currently selected code fragment in the active Document according to the solution's code style settings.
- Format the selected code.
- Fix the indentation in this snippet.
- Apply styling to the highlighted text.

**FindElementsByConditions**: Find UI elements matching specific conditions.
- Find all buttons labeled "Submit".
- Locate UI elements with the class name "InputField".
- Search for windows with the title "Settings".

**GetAllSolutionDocuments**: Retrieves all Documents throughout the entire solution.
- List all files in the project.
- Show me all documents in the solution.
- Retrieve every file associated with this project.

**GetAllTopLevelWindowPaths**: Retrieve paths to all top-level windows on the desktop.
- List all open applications.
- Show me all top-level windows.
- What programs are currently running?

**GetCanvasContent**: Get the content of the canvas.
- Retrieve what's on the canvas.
- Show me the current canvas content.
- What's displayed on the canvas now?

**GetCurrentCanvasPath**: Retrieve current canvas path.
- Where is my canvas saved?
- What's the file path of the current canvas?
- Get the location of the canvas file.

**GetCurrentException**: Retrieves information about the currently caught exception, if any.
- What error just occurred?
- Give me details about the current exception.
- Explain the latest error message.

**GetCurrentSystemInfo**: Get the current system information: Current Date, OS Version, Architecture, Locale, Time Zone, and GPS Geo Location.
- What's today's date and time?
- Provide my system's OS version and locale.
- Tell me my system details.

**GetDisplayInfo**: Get information about all displays, including their rectangles and where the mouse pointer can move from one monitor to another.
- How many monitors are connected?
- Show me the display configurations.
- List all the screens and their resolutions.

**GetDocumentsOfProjectOfCurrentDocument**: Retrieves all Documents within the project of the currently active Document.
- Show me all files in this project.
- List documents related to this file.
- Get all documents from the same project.

**GetDocumentsOfProjectOfSelectedDocument**: Retrieves all Documents within the project of a Document selected by the user.
- Find files associated with the selected document.
- List all documents in the selected project's folder.
- Get project files related to this document.

**GetDocumentsSelectedInExplorer**: Retrieves all Documents currently selected in the Solution Explorer.
- What files have I selected?
- Get the list of selected documents.
- Show me the files highlighted in the explorer.

**GetElementChildren**: Retrieve the child elements of a specified UI element.
- What are the child elements of this window?
- List controls inside this panel.
- Get the elements contained within this UI component.

**GetElementFromPoint**: Retrieves information about the element currently under the point.
- What's under the cursor at position (100, 200)?
- Get the element at these coordinates.
- Identify the UI component at this point.

**GetElementProperties**: Get properties of a UI element specified by its path.
- Show properties of this button.
- Retrieve details about the selected element.
- What are the attributes of this UI component?

**GetElementTree**: Retrieves the UI element hierarchy starting from the specified element.
- Show me the UI tree of this application.
- Get the hierarchy starting from this window.
- List all nested elements under this component.

**GetErrors**: Retrieves a list of errors. Results can be filtered.
- Show me all the errors in the project.
- List recent errors from the code.
- What are the current compilation errors?

**GetList**: Get list information.
- Retrieve the "Wishlist" list.
- Show me details about "Project Ideas".
- Get the items in "Shopping List".

**GetListItem**: Retrieves an item from a list.
- Get "Bananas" from my grocery list.
- Show me the details of "Task 1".
- Find the item "Meeting Notes" in my list.

**GetListItems**: Retrieves all items from a list.
- List all tasks in "To-Do".
- What are all the items in "Reading List"?
- Show me everything in "Favorites".

**GetListNames**: Get List names filtered by an optional regular expression pattern.
- What lists do I have?
- Show me all list names.
- Find lists matching "Project*".

**GetLists**: Get Lists filtered by regular expression pattern.
- Retrieve all lists starting with "Work".
- Show me lists matching "202*".
- Get lists related to "Travel".

**GetMousePosition**: Retrieves the current mouse cursor position.
- Where is my mouse pointer?
- What's the current cursor location?
- Get the coordinates of the mouse.

**GetPdfMetadata**: Counts the pages in the specified PDF files and reads metadata.
- How many pages does "document.pdf" have?
- Get metadata of "ebook.pdf".
- What info is available in this PDF?

**GetSelection**: Retrieves the selection information and data from the current active open Document.
- What's currently highlighted?
- Get the selected text.
- Show me the selection details.

**GetSelectedErrors**: Retrieves errors currently selected in the Error List Window.
- What errors have I selected?
- Show me details of the highlighted errors.
- Get information about chosen errors.

**GetSolution**: Retrieves the solution document.
- Open the main solution file.
- Show me the solution details.
- Get information about the current solution.

**GetSolutionProjects**: Retrieves all projects or a specific project in the solution.
- List all projects in the solution.
- Get details about "ProjectA".
- Show me the projects in this solution.

**GetWebPageContents**: Retrieve content of websites by URL.
- Fetch the content of "http://example.com".
- Show me the HTML of this webpage.
- Get the text from this URL.

**GetWebPageContentsAuthenticated**: Retrieve content of websites by URL using default user credentials.
- Access my private webpage.
- Download content from a protected URL.
- Fetch my authenticated page data.

**IsElementAvailable**: Checks if a UI element specified by its path is currently available.
- Is the "Submit" button available?
- Check if this window is open.
- See if the menu item exists.

**LoadListFromCsv**: Load items into existing list from the CSV file.
- Import data from "contacts.csv" into "Contacts" list.
- Load items from "data.csv" to "Data List".
- Update my list with entries from this CSV file.

**ModifyCurrentDocument**: Modifies text content of the currently open and active Document in the editor.
- Insert this text at line 5.
- Delete lines 3 to 7 in the current file.
- Replace the content starting at line 10.

**ModifyImage**: Modify an image using the specified prompt.
- Edit this image to add a sunset background.
- Change the color of the car in the picture.
- Modify the image to include a text caption.

**ModifySelection**: Modifies text content of the current selection.
- Replace selected text with this.
- Delete the highlighted code.
- Update the selection with new content.

**OpenDocument**: Open document and make it current active document in the editor.
- Open "readme.txt".
- Load "chapter1.docx" in the editor.
- Access the file "config.json".

**PlayText**: Start playing text. This could be used for speaking with the user or narrating books or stories.
- Read this paragraph aloud.
- Play the story for me.
- Start speaking this text.

**ReadFiles**: Read information and contents of files.
- Read "data.csv".
- Show me the content of these files.
- Access file information for "log.txt".

**RunPowerShellScript**: Execute a PowerShell script on user computer.
- Run this PowerShell command.
- Execute "script.ps1".
- Perform this task via PowerShell.

**SaveDocument**: Save open document in the editor.
- Save the current file.
- Save "draft.txt" as "final.txt".
- Store changes to the document.

**SearchAndSaveFilesToTable**: Searches for files and inserts them into a database table with a unique Id column.
- Index all ".txt" files in this directory.
- Save search results to the database.
- Store files matching "report*" in the table.

**SearchEmbeddings**: Search the embedding database for relevant content in files and documents.
- Find documents related to "machine learning".
- Search for similar content.
- What files are relevant to my query?

**Send**: Send mail file text content on user computer.
- Email this message to John.
- Send an email with this subject and body.
- Dispatch the report to the team.

**SetCanvasContent**: Get the content of the canvas.
- Update the canvas with this drawing.
- Change the canvas content to this image.
- Replace canvas items with new content.

**SetCurrentDocumentContents**: Sets the content of the currently open and active Document in the editor.
- Overwrite the current file with this text.
- Replace all content with the following.
- Set the document to contain this data.

**SetSelection**: Sets the selection within the active Document based on the provided data.
- Highlight lines 5 to 10.
- Select the first paragraph.
- Change the selection to this text.

**SortList**: Sort items by key.
- Sort my task list alphabetically.
- Organize the "Contacts" list by name.
- Arrange items in the shopping list.

**StartProcess**: Execute a process on user computer.
- Open "notepad.exe".
- Start the application "calc".
- Run "example.exe" with arguments.

**StopText**: Stop text-to-speech playback.
- Stop reading aloud.
- Halt the narration.
- Pause the text playback.

**TextToSpeech**: Generates an audio using the specified prompt by using OpenAI TTS (text-to-speech) voice models.
- Convert this text to speech.
- Generate audio of the following message.
- Create a voice output for this.

**UndoDocument**: Undo changes of open document in the editor.
- Undo the last change.
- Revert recent edits.
- Roll back the modifications.

**UpdateList**: Updates an existing list.
- Change description of "To-Do" list.
- Update instructions for "Homework" list.
- Modify the "Shopping" list details.

**UpdateListItem**: Sets or adds an item to a list.
- Add "Eggs" to the grocery list.
- Update "Task 1" status to "Completed".
- Set "Meeting" in calendar list to new time.

**Wait**: Wait for a specified amount of time.
- Wait for 5 seconds.
- Pause execution for a minute.
- Hold on until further notice.

**WaitForElement**: Waits for a UI element specified by its path to become available within a given timeout.
- Wait until the "OK" button is clickable.
- Hold on until this element appears.
- Wait for the window to open.

**WriteFileBytes**: Write file byte content on user computer.
- Save this data as "image.jpg".
- Write the binary content to "file.bin".
- Create a file with these bytes.

**WriteFileText**: Write file text content on user computer.
- Write this text to "output.txt".
- Save the following content in "notes.md".
- Create a new file with this message.

---
