# How to Use the write-the-docs Skill on claude.ai (Free Plan)

## Summary

By following these steps, you will add the `write-the-docs` skill to a claude.ai Project and use it to write documentation pages that follow the instructor's guidelines. This works on the free claude.ai plan — no installation required.

## Prerequisites

- You have a free account on [claude.ai](https://claude.ai).
- You have access to the internet and a browser.

## Steps

### Part 1: Create a Project

1. Go to [claude.ai](https://claude.ai) and sign in.
2. In the left sidebar, click the **Projects** icon.
3. Click **New project**.
4. Give your project a name, for example: `Technical Writer Course`.
5. Click **Create project**.

### Part 2: Add the write-the-docs Skill

1. Inside your project, click the **+** button at the bottom left of the chat input box.
2. In the menu that appears, hover over **Skills**.
3. In the submenu, click **skill-creator**.
4. A new chat opens with the skill creator assistant.
5. When prompted, paste the full contents of the `write-the-docs.md` file from the course repository:
   - Open [write-the-docs.md](https://github.com/JordanStanchev/Getting-Started-as-User-Assistance-Developer/blob/master/skill-for-technical-writers/write-the-docs.md) in your browser.
   - Click the **Raw** button to see the plain text.
   - Select all the text (Ctrl+A / Cmd+A) and copy it (Ctrl+C / Cmd+C).
   - Paste it into the skill creator chat.
6. Follow the skill creator's prompts to save the skill. Name it `write-the-docs`.

### Part 3: Use the Skill

1. Go back to your project chat.
2. Click the **+** button again, hover over **Skills**, and click **Manage skills**.
3. Enable the `write-the-docs` skill so it is active for this session.
4. In the chat, tell Claude what you want to write. Include:
   - The **information type**: Concept, Task, or Reference.
   - The **target audience**: for example, "a new user who has never used the app".
   - The **topic**: the feature or procedure you want to document.

## Result

Claude produces a complete documentation page that follows the correct structure for the information type you chose. All required sections are present and no placeholder text remains.

## Example

You want to write a Task page explaining how to divide numbers in the Calculator app.

1. You open your `Technical Writer Course` project on claude.ai.
2. You activate the `write-the-docs` skill via **+** > **Skills** > **Manage skills**.
3. You type in the chat:
   > Write a Task page for new users of the Calculator app explaining how to divide two numbers.
4. Claude produces a page with the headings: Summary, Prerequisites, Steps, Result, and Example — all filled with real content about dividing numbers.
5. You copy the output into a new page in your GitHub wiki.
