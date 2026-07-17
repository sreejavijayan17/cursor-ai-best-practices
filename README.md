# Cursor AI Best Practices: How to Save Tokens and Work Faster

## Purpose
This guide will help our team use Cursor AI effectively, stop wasting tokens on unnecessary tasks, and keep our daily development work consistent.

---

## 1. Pick the Right Mode
Always use the simplest tool for the job you are doing.

| Task | Recommended Mode | Rationale |
| :--- | :--- | :--- |
| **Understand code** | Ask | High comprehension, zero generation overhead. |
| **Plan a feature** | Plan | Architecture blueprinting without generating files. |
| **Debug an issue** | Debug | Specifically tuned for error logs and stack traces. |
| **Implement code** | Agent | Multi-file execution and code generation. |
| **Independent tasks** | Multi-Task | Only use when managing parallel, decoupled changes. |

> **Recommended Pipeline:** Plan ➔ Ask ➔ Agent ➔ Debug
> 
> Do not launch the Agent mode unless immediate, multi-file code generation is strictly required.

---

## 2. Write Short, Direct Prompts
Don't treat the AI like a human you are chatting with. Keep your instructions short and get straight to the point.

* **Too vague:** "Please improve this module."
* **Much better:** "Update PaymentService.cs to apply the discount before tax."

**Always include:**
* The exact file name.
* The specific function or class.
* Exactly what you need it to do.
* What the final result should look like.

### Take Small Steps
Do not ask Cursor to build a massive feature all at once. Break the work down.
* Instead of saying "Build an authentication module," ask it to create the user model first.
* Then, ask it to create the login API, then add JWT, and finally write the tests.

### Share Only What It Needs to See
Cursor reads every file you attach, which eats up tokens fast.
* **Do:** Share the current file, related files, and helpful documentation.
* **Don't:** Attach the entire project folder or files that have nothing to do with your task.

---

## 3. Keep AI Answers Short
The more the AI talks, the more tokens we burn. Tell it exactly what to give back to you.

**Good things to tell the AI:**
* "Return only the modified code."
* "Only update the Login() function."
* "Stop after completing the task."
* "Don't explain the code."

**If you are updating one part of a file:**
Never let the AI rewrite the whole file just to change a few lines. Ask it to give you only the changed lines or the specific updated component.

---

## 4. Work Smarter with Cursor Features

### Use the Inline Edit Tool
For small fixes, just use Inline Edit (`Ctrl/Cmd + K`) instead of opening the side chat.
* It is perfect for renaming things, updating a quick function, or fixing a bug.
* It is much faster and saves a lot of tokens.
* Save the main Chat or Agent for when you need to change multiple files or need the AI to explain something complex.

### Store Our Rules
We don't need to remind the AI about our coding standards every single time. Put things like folder structures, naming rules, and preferred libraries into the `.cursor/rules` file so the AI automatically knows them.

### Start Fresh Often
Start a brand new chat when:
* You finish a task.
* You move to a different module.
* The chat gets really long, or the AI starts repeating itself.

---

## 5. When NOT to Use AI
Don't waste tokens on simple manual work.

**Do it yourself if you are:**
* Fixing simple typos.
* Adding small comments.
* Formatting code or renaming variables.

**Use AI for the heavy lifting:**
* Complex logic and API integrations.
* Deep bug fixes.
* Writing unit tests and complex SQL queries.

---

## Quick Pre-Check
Before you hit enter, ask yourself:
- [ ] Is this a small, manageable task?
- [ ] Did I name the file and give only the necessary context?
- [ ] Could I just fix this manually in two seconds?
- [ ] Did I tell it to only give me the exact code I need?
