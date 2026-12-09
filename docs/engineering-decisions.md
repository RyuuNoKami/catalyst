# Engineering decisions

This document summarizes several architectural decisions behind the current Catalyst showcase.

## 1. Use k3d for the containerized showcase

**Decision:** run k3s through k3d instead of requiring a host-installed Kubernetes distribution.

**Reasoning:** the showcase should be reproducible from a Docker-capable machine without asking the user to install Go, Node.js, kubectl or k3s separately.

**Trade-off:** k3d adds another abstraction layer and the resulting networking is different from a native cluster, so host/container boundaries need to be handled explicitly.

## 2. Build the Subversion runtime locally

**Decision:** build `catalyst-subversion-runtime:local` from the private source repository and import it directly into k3d.

**Reasoning:** the demo does not need to depend on a public Catalyst image or a private container registry.

**Trade-off:** the first local build takes longer and requires the runtime source to be available, but the workflow remains self-contained.

## 3. Limit Docker socket access to bootstrap

**Decision:** the long-running Go API does not receive `/var/run/docker.sock`.

**Reasoning:** Docker socket access effectively grants broad control over the Docker host. Catalyst only needs this level of access while creating the local k3d environment and importing runtime images.

**Result:** the bootstrap service performs the privileged host-level preparation and exits; the control plane then talks to Kubernetes.

## 4. Use Caddy as the web edge

**Decision:** serve the React build through Caddy and proxy API requests to the Go service.

**Reasoning:** this keeps frontend delivery and reverse-proxy concerns outside the control-plane API and gives the browser a single application origin.

**Result:** the runtime does not need the Vite development server and the showcase avoids unnecessary browser CORS complexity.

## 5. Make stateful services Kubernetes workloads

**Decision:** Subversion is provisioned as Kubernetes resources with persistent storage rather than launched directly by the Catalyst process.

**Reasoning:** the goal of the project is to explore lifecycle, storage, diagnostics and orchestration of stateful development infrastructure.

**Result:** repository data is decoupled from the application container and the service can be inspected through standard Kubernetes concepts.

## 6. Localhost first

**Decision:** managed services are local-only by default.

**Reasoning:** development services should not become reachable from the LAN simply because a user starts Catalyst.

**Result:** local access is explicit and predictable. Wider network exposure is treated as an opt-in configuration concern.

## 7. Treat provisioning as asynchronous

**Decision:** accepting a node creation request is separate from the node reaching `Running`.

**Reasoning:** Kubernetes convergence takes time and may fail independently of the API request.

**Result:** after a successful enqueue, the Node Designer closes immediately and the dashboard refreshes while the node is pending/provisioning until it becomes running or failed.

## 8. Demonstrate one complete path before broadening scope

**Decision:** the public showcase currently focuses on Subversion instead of listing every experimental integration from the private repository.

**Reasoning:** a smaller end-to-end workflow that has actually been exercised is stronger evidence than a long feature list containing partially validated components.

**Verified path:**

```text
Docker bootstrap
→ Kubernetes
→ Subversion node
→ persistent storage
→ repository
→ user
→ credentials
→ TortoiseSVN
```
