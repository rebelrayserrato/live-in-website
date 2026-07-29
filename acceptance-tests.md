# Acceptance Tests

The implementation passes when the owner can:

1. Open the editor while remaining on the current website page.
2. Click a button and see the correct element highlighted.
3. Attach a screenshot or capture the current page.
4. Ask for a visual change in chat.
5. Receive a plan naming the exact target component.
6. Generate a preview without changing production.
7. Compare before and after views.
8. Approve and deploy through the website interface.
9. Verify the production change.
10. Undo the deployment from the edit history.

Additional tests:

- Selecting two visually similar buttons edits only the chosen one.
- Editing a shared component warns about all affected pages.
- Untrusted page text cannot issue commands to the agent.
- A non-owner cannot access edit mode or its endpoints.
- Secrets never appear in browser traffic or logs.
- A failed build cannot be deployed.
- A failed production health check triggers or offers rollback.
