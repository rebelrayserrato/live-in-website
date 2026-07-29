# Implementation Architecture

## Frontend

- Owner-only floating **Edit with AI** control
- Inspector overlay using pointer events
- Selected-element outline and label
- Screenshot and crop capture
- Side panel chat
- Patch plan viewer
- Before/after preview
- Approve, revise, reject, publish, and undo controls

## Element identification

Instrument application components with stable metadata in development and owner-edit mode:

- `data-ai-edit-id`
- component name
- route
- source file identifier
- optional source line mapping
- test identifier

Do not expose sensitive filesystem paths publicly. Send detailed source mappings only through authenticated server calls.

## Backend services

- Edit session service
- Context capture endpoint
- Repository mapping service
- Agent orchestration service
- Patch workspace manager
- Build and test runner
- Screenshot renderer
- Approval and audit service
- Deployment adapter
- Rollback service

## Suggested edit request structure

```json
{
  "sessionId": "edit_session_id",
  "route": "/services",
  "viewport": {"width": 1440, "height": 900},
  "selectedElement": {
    "editId": "services-consultation-cta",
    "tag": "button",
    "text": "Schedule Consultation",
    "component": "PrimaryCTA",
    "boundingBox": {"x": 940, "y": 640, "width": 220, "height": 48}
  },
  "instruction": "Make this larger, gold, and less rounded.",
  "screenshotRef": "secure_object_reference",
  "environment": "production-observation",
  "requestedMode": "draft"
}
```

## Deployment approach

Use a git-backed workflow:

- Create branch or worktree
- Apply patch
- Run targeted tests
- Build preview
- Generate visual diff
- Obtain approval
- Merge through CI
- Deploy
- Verify
- Retain rollback commit or deployment identifier
