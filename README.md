# Live-In Website Engineer Skill

This skill defines an owner-only AI engineering assistant embedded directly inside a website. It allows the owner to select an element, upload or capture a screenshot, request an edit in chat, preview the exact change, approve it, publish it, and undo it without leaving the website.

## Recommended user experience

1. Owner signs in.
2. Owner turns on **Edit with AI**.
3. Owner clicks a page element.
4. The website records the route, DOM node, component metadata, computed styles, and screenshot crop.
5. Owner describes the change.
6. The agent prepares a tightly scoped patch.
7. The owner sees a preview inside the website.
8. The owner approves and publishes.
9. The system stores the version and rollback point.

## Important distinction

This is not only a prompt for an agent. The website must also implement the embedded editor, element inspector, source mapping, secure agent gateway, preview environment, deployment controller, and rollback system described in the skill.

## Suggested command

Use the included `assets/initial-builder-assignment.md` to have an engineering agent add the live editing system to an existing website.
