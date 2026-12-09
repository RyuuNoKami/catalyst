# Architecture

Catalyst separates the application layer, infrastructure bootstrap and managed runtime workloads.

## Application path

```mermaid
flowchart LR
    U[Browser] --> C[Caddy]
    C --> R[React UI]
    C --> G[Go API]
    G --> K[Kubernetes API]
    K --> S[Subversion workload]
    S --> V[Persistent Volume Claim]
```

### Caddy

Caddy is the public edge of the local application. It serves the compiled React frontend and proxies API requests to the Go service, allowing the browser to use one application endpoint.

### React dashboard

The dashboard exposes the control-plane workflow: node design, provisioning status, runtime inspection and service-specific operations such as Subversion repository and user management.

### Go control plane

The Go API owns application state and the orchestration workflow. It interacts with Kubernetes through `kubectl` and the generated kubeconfig rather than managing the Docker host directly.

## Bootstrap path

```mermaid
flowchart TD
    D[Docker Compose] --> B[Bootstrap container]
    D --> API[Catalyst API image]
    D --> WEB[Catalyst Web image]
    D --> SVN[SVN runtime image]

    B --> K3D[Create or reuse k3d cluster]
    SVN --> IMP[Import local image]
    IMP --> K3D
    K3D --> CFG[Export kubeconfig]
    CFG --> API
```

The bootstrap container is short-lived. Its responsibilities are limited to preparing the local Kubernetes environment and making the locally built runtime image available to k3d.

## Managed Subversion node

A Catalyst Subversion node is represented by Kubernetes resources rather than by a standalone process owned by the web application.

The exercised runtime shape includes:

- a Kubernetes Deployment for the Subversion runtime;
- a Service for network access inside the cluster;
- a PersistentVolumeClaim for repository data;
- managed port forwarding for local client access.

The runtime provides `svnserve` and restricted SSH-based access.

## Provisioning state

Node creation is asynchronous.

```text
Request accepted
      ↓
Queued / provisioning
      ↓
Kubernetes resources converge
      ↓
Running or failed
```

The UI closes the designer after the request is successfully queued and refreshes the runtime state while the node is being provisioned.

## Local access boundary

The application distinguishes Kubernetes-internal networking from host exposure.

For the verified local flow, the client-facing endpoints are:

```text
svn://localhost:3690/<repository>
svn+ssh://<user>@localhost:2222/<repository>
```

The container-internal forwarding layer may listen on a container interface, while Docker determines whether the corresponding host port is restricted to loopback or intentionally published to a wider network.

This separation is important: container bind address, Docker host publishing and the endpoint shown to the user are different concerns.
