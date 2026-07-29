# Safety and Scope Rules

## Never silently change

- Authentication
- Authorization
- Billing or pricing
- Legal terms or privacy notices
- Data retention
- Database schemas
- Production secrets
- Analytics collection
- User roles
- External integrations
- Deployment infrastructure

These require an expanded change plan and explicit approval.

## Avoid wrong-target edits

Require a confidence score based on:

- selected element ID
- route
- component name
- screenshot location
- visible text
- source map
- test ID

Below the configured confidence threshold, request another click or show candidate components. Do not guess.

## Limit blast radius

- Prefer component-scoped styles
- Show usage count before modifying shared components
- Show impacted routes before changing global tokens
- Run regression checks on all affected consumers
- Stop when visual changes spread beyond the selected region
