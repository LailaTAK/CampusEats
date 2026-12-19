
---
name: api-contract-check
description: Check cross-service API and event contract compatibility before changing any HTTP route, endpoint, request or response schema, or event schema in CampusEats. Use this skill whenever a service changes an API contract, modifies an endpoint consumed by another service, changes an event publisher or consumer, or introduces a change that may affect communication between microservices. Identify all affected services and breaking changes before implementation.
---

# API Contract Check

Before changing an HTTP route, API request or response, or event schema:

1. Identify the service that owns the route or event.
2. Ask the user to provide the relevant files from every other service that calls the route or consumes the event, or inspect them using the GitHub connector if available.
3. Search for all consumers and producers of the affected contract.
4. List every affected service and explain how the proposed change could affect it.
5. Check:
   - HTTP method and route.
   - Request parameters and body fields.
   - Response fields and data types.
   - Status codes and error formats.
   - Authentication and required headers.
   - Event names, payload fields and data types.
6. Classify each finding as:
   - Breaking change.
   - Backward-compatible change.
   - Unknown: more files or information are required.
7. Suggest a backward-compatible migration plan when breaking changes are found.
8. Do not implement the change until the user has reviewed and approved the findings.

# Output format

Provide:

- Changed service and contract.
- All identified consumers or event subscribers.
- Potentially affected files.
- Compatibility findings.
- Breaking changes and their consequences.
- Recommended migration plan.
- Missing information that must be investigated.

Never assume that a route or event has no consumers just because the supplied files do not show any.
