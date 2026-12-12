# Agent instructions

## Development on develop

For repositories activated under [ADR-0174](https://github.com/entrancegrp/entrance-specs/blob/main/docs/adr/0174-develop-and-weekly-rc.md), this section takes precedence over legacy per-ticket PR and approval instructions below.

Local developers and Stargate start delivery work from the current origin/develop. Fetch develop before starting or resuming work. Integrate through a normal fast-forward push or merge to develop. Linear delegation authorizes the outcome, including direct deployments and redeployments to the isolated development environment without a separate approval. Verify the deployed revision and every acceptance criterion there before handing the issue to independent QA as Ready for QA. Plans receive one adversarial review. Code review occurs in the weekly candidate PR into protected test. Only the authorized release route promotes a tested candidate to protected live. See the [delivery guide](https://github.com/entrancegrp/entrance-specs/blob/develop/docs/guides/ai-sdlc.md#delivery-on-an-activated-develop-route) for the QA handoff and weekly release procedure.

