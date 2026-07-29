Use the `live-in-website-engineer` skill.

Add an owner-only embedded engineering assistant to the existing website so the owner can edit the site without leaving it.

Build the first complete vertical slice around screenshot-guided button editing:

1. Add an authenticated **Edit with AI** control visible only to the owner.
2. Add an element-selection overlay.
3. Capture the current route, selected DOM element, stable edit ID, component identity, computed styles, viewport, and screenshot crop.
4. Open an in-site chat panel where the owner can describe the desired change.
5. Map the selected element to the exact source component.
6. Generate a narrowly scoped patch in an isolated branch or workspace.
7. Build a preview and show before/after screenshots inside the panel.
8. Run targeted build, visual, responsive, accessibility, and regression checks.
9. Require approval before production deployment.
10. Deploy through the existing CI/CD system, verify production, and create a rollback checkpoint.
11. Add an edit history showing request, files changed, preview, approval, deployment, and undo action.

Do not create a general-purpose production shell. Do not expose repository, deployment, database, or model credentials in the browser. Preserve all currently working website features.

Begin by inspecting the current stack and producing:

- Current-state architecture
- Proposed embedded editor architecture
- Repository and component mapping strategy
- Authentication and authorization plan
- Preview and deployment design
- Threat model
- Implementation backlog
- Acceptance criteria
