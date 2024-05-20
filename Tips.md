# Table of Contents

1. [How to Effectively Interact with AI](#how-to-effectively-interact-with-ai)
2. [Practical AI Mastering Tips](#practical-ai-mastering-tips)
3. [GPT-4 Issues](#gpt-4-issues)
4. [Visual Studio](#visual-studio)
5. [Top 5 Practical Tips to Avoid Being Replaced by AI](#top-5-practical-tips-to-avoid-being-replaced-by-ai)
6. [How to Apply These Tips](#how-to-apply-these-tips)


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


### Top 5 Practical Tips to Avoid Being Replaced by AI

1. **Use AI to Make Your Job Easier:**
   - **Explanation:** Find and use easy AI tools to speed up your work, giving you more time for tasks that need human thinking.
   - **Actionable Tip:** Look for tutorial videos or FAQs to learn how to use these tools step-by-step.

2. **Keep Learning Small and Relevant Skills:**
   - **Explanation:** Learn new things bit by bit. Focus on skills that are important for your job.
   - **Actionable Tip:** Set aside 15 minutes a day to read articles or watch short videos about changes in your job or industry.

3. **Combine AI with Your Interests:**
   - **Explanation:** Think about how you can use AI in things you are passionate about, like your hobbies or any special skills.
   - **Actionable Tip:** Try projects that mix AI with what you love doing—for example, using AI for home design or a personal hobby.

4. **Set Practical Goals:**
   - **Explanation:** Use AI’s speed to set realistic and slightly bigger goals for yourself.
   - **Actionable Tip:** Write down one or two achievable goals per month where you can use AI to help you. Keep track of your progress.

5. **Improve Personal Skills AI Can’t Do Well:**
   - **Explanation:** Get better at things like talking to people, solving problems, and making good decisions.
   - **Actionable Tip:** Practice these skills in everyday situations, like being a team player or thinking of solutions at home or work.

### How to Apply These Tips

1. **Use AI to Make Your Job Easier:**
   - **How to Apply:** Start with AI tools relevant to your job. Look for simple applications like scheduling apps, language translators, or customer support bots. Use online resources such as tutorial videos, step-by-step guides, and community forums to learn how to use these tools.

2. **Keep Learning Small and Relevant Skills:**
   - **How to Apply:** Allocate just 15 minutes a day to learning new skills or updates in your industry. Subscribe to industry newsletters, follow influencers on social media, or use learning platforms that offer short courses.

3. **Combine AI with Your Interests:**
   - **How to Apply:** Identify areas where you can merge AI with your hobbies. For example, if you like writing, try AI writing assistants. Explore projects that mix AI with your daily tasks, making them more efficient and fun.

4. **Set Practical Goals:**
   - **How to Apply:** Set achievable goals monthly; for instance, automate one repetitive task using AI each month. Track your progress using a simple planner or digital tool to see how AI helps improve your productivity.

5. **Improve Personal Skills AI Can’t Do Well:**
   - **How to Apply:** Focus on enhancing skills like empathy, problem-solving, and decision-making through everyday practice. Engage in activities that require these skills, such as group projects, volunteer work, or family problem-solving.

These top 5 tips are designed to be simple, manageable, and practical, ensuring that anyone, regardless of their learning curve, can take actionable steps to stay relevant in an AI-driven world.
