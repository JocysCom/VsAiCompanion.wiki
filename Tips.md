We're living in a time where knowing how to effectively interact with AI is crucial to harnessing its full potential.

1. Ask the right questions.
2. Give the right hints.
3. Provide the right data.
4. Provide the right tools.

### Practical AI mastering tips

**Problem**: AI provides subpar solutions or fails to resolve the issue.<br/>
**Solution**: Ask AI, "What specific information or data is needed to fix this problem?"

**Problem**: AI stumbles on multi-layered tasks requiring decomposition into manageable steps.<br/>
**Solution**: Hint AI, "Please break down this problem into a series of step-by-step actions."

**Problem**: Initial AI-generated responses may sometimes lack depth, precision, or full alignment with user expectations.<br/>
**Solution**: Use this prompt after the first answer: "Revise and improve your response to the prompt."

**Problem**: AI lacks understanding of the project's core or file system layout.<br/>
**Solution**: Create WIKI page with project overview, its structure, and aims. Hint AI:

   "Analyze this project documentation at:"
   - https://company.com/solution/wiki/home.md
   - C:\Projects\Company\Solution.wiki\home.md

**Problem**: AI develops solutions that don't align with the environment or project technology stack.<br/>
**Solution**: Hint AI:

   "Analyze these resources for a bespoke solution:"
   - Solution File: C:\Projects\Company\Solution\Company.Solution.sln
   - Project File: C:\Projects\Company\Solution\Project\Company.Solution.Project.csproj
   - Coding Standards: C:\Projects\Company\Solution\.editorconfig

**Problem**: AI generates code that's hard to understand or maintain.<br/>
**Solution**: Supply AI with examples of well-documented company code from previous projects. Hint AI:

   "Refer to these examples of clean and well-documented code for crafting your solution:"
   - Repository Link: https://company.com/solution/repo/clean-code-examples
   - Local Directory: C:\Projects\Company\clean-code-examples

**Problem**: AI generates code suggestions that do not match the current code.<br/>
**Solution**: Provide AI with multiple relevant files.

   - Hint AI in VS Extension: "Analyze all open documents."
   - Hint AI in Application: "Analyze all of these files:"
     - UI: C:\Projects\Company\Solution\Project\Controls\MyUserControl.xaml
     - Code: C:\Projects\Company\Solution\Project\Controls\MyUserControl.xaml.cs

### GPT-4 Issues

**Problem**: The AI only processes the beginning of the file when the input context is large.<br />
**Solution**: Hint AI, "Analyze the entire file until the end."

### Visual Studio

**Problem**: The AI generates generic and self-explanatory code comments.<br/>
**Solution**: To improve the quality of comments, follow these steps:

1. Enable the `GetSelection` and `GetOpenDocuments` functions on the `[Plugins]\[VisualStudio]` tab in Visual Studio.
2. Open the relevant files in Visual Studio.
3. Select the code block that you want to comment.
4. Paste the prompt below and click the "Send" button.

```text
Task 1:

   Get current selection. Get open documents.

Task 2:

   a) Analyze the selected code block within the open documents.

   b) Determine the business context of the code.

   c) Comment directly on the selected code block, focusing on the underlying business logic and its interactions with other system components. Ensure comments are insightful, avoiding the explanation of self-evident technical details. Comments must be clear, succinct, and free of superfluous technical terms.

   d) Output the updated selection with the newly added comments.
```

Note: This request may slow down the response time of the AI and incur higher costs, depending on the size of the relevant files
