# Development approach

Catalyst is a personal engineering project developed with an **AI-assisted workflow**.

## Responsibilities I keep explicit

I define and iterate on:

- the problem being solved;
- functional requirements;
- constraints and non-goals;
- expected behaviour;
- architecture and responsibility boundaries;
- acceptance criteria;
- test scenarios;
- whether a proposed solution actually matches the intended system behaviour.

AI tools are used to support implementation, debugging, refactoring, documentation and exploration of alternatives.

## Why validation matters

Generated code or suggested architecture is not treated as correct by default.

The Docker showcase was built through repeated end-to-end testing. Several issues only became visible when the complete system was exercised, including:

- unavailable or unsuitable container image variants;
- monorepo paths missing from frontend container builds;
- container images without a shell expected by bootstrap scripts;
- Kubernetes kubeconfig endpoints that behave differently inside Docker;
- loopback binding inside a container versus loopback publishing on the host;
- runtime dependencies that should be installed during image build rather than pod startup;
- UI behaviour around asynchronous node provisioning.

These cases required understanding the actual failure, changing the design or implementation, and testing again.

## Current verification loop

The working development loop is deliberately behavioural:

```text
Define expected outcome
        ↓
Implement / modify
        ↓
Build complete Docker stack
        ↓
Exercise workflow through the UI
        ↓
Inspect logs / Kubernetes state / external client
        ↓
Fix or refine
        ↓
Repeat
```

For the current Subversion showcase, the final verification does not stop when the Kubernetes Pod reports `Running`. The workflow is considered successful only when a repository and user can be created and an external SVN client such as TortoiseSVN can access the repository.

## Scope of the public repository

The full implementation remains private.

This repository exposes the system architecture, exercised workflow, screenshots and engineering rationale so the project can be reviewed without publishing the complete source code.
