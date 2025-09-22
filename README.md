# Pokédex Frontend - Kubernetes Configuration

This repository serves as the single source of truth for all Kubernetes and Istio manifests required to deploy the `pokedex` web application. It follows the principles of **Infrastructure as Code (IaC)** and is designed to be the target for a GitOps-style deployment workflow.

This repository is managed separately from the [pokedex application repository](https://github.com/<org>/pokedex) to decouple the application lifecycle from the infrastructure lifecycle and to enforce stricter security controls.

---

## Repository Structure

This repository uses a [Kustomize](https://kustomize.io/)-style structure to manage configurations for different environments in a clean and scalable way.

```
.
├── .github/
│   └── workflows/
│       └── deploy.yaml
│
├── base/
│   ├── istio.yaml
│   ├── kustomization.yaml
│   └── service.yaml
│
└── overlays/
    └── production/
        ├── deployment.yaml
        ├── hpa.yaml
        └── kustomization.yaml
```

-   **`/base`**: Contains the foundational Kubernetes and Istio manifests that are common across all environments. This includes the `Service`, `VirtualService`, and `DestinationRule`.

-   **`/overlays/production`**: Contains the environment-specific configurations. The manifests here are **templates** that define the `Deployment` and `HorizontalPodAutoscaler` (HPA), which are customized by the CI/CD pipeline for each deployment.

---

## Deployment Strategy

The deployment process is fully automated and follows a zero-downtime **Blue/Green Deployment** model orchestrated by Istio.

### Key Features:

-   **Trigger-Based:** The pipeline is triggered remotely by a `repository_dispatch` event from the `pokedex` CI pipeline after a new Docker image has been successfully built and published.
-   **Blue/Green Deployments:** The workflow executes a zero-downtime deployment by creating a new version alongside the old one and only switching traffic once the new version is healthy.
-   **Templated Manifests:** The pipeline uses the manifests in `/overlays/production` as templates, dynamically substituting the correct Docker image tag and deployment color (`blue` or `green`) for each run.
-   **Secure:** Authentication to Google Cloud is handled via Workload Identity Federation, ensuring no long-lived keys are stored.

### How it Works

1.  The CI pipeline in the `pokedex` repository builds a new versioned Docker image.
2.  Upon success, it sends a `deploy-frontend` event to this repository.
3.  The `deploy.yaml` workflow in this repository is triggered by that event.
4.  The workflow checks the current live deployment color in the cluster (e.g., `blue`).
5.  It prepares new manifests targeting the inactive color (e.g., `green`) and applies them to the cluster.
6.  After the `green` deployment is confirmed healthy via Kubernetes readiness probes, the CD pipeline patches the Istio `VirtualService` to switch 100% of live traffic to the new version.
7.  After a grace period, the old `blue` deployment and HPA are automatically removed to conserve resources.

---

## Future Evolution: GitOps

This repository is designed to be the foundation for a future migration to a pull-based GitOps model. The current push-based CD pipeline can be replaced by a GitOps controller (like **GKE Config Management** or **ArgoCD**) that directly monitors this repository.

In that model, the CI pipeline's only job would be to update the image tag in the `deployment.yaml` file and commit it. The in-cluster GitOps agent would then automatically detect this change and synchronize the cluster state, providing an even more secure and declarative deployment process.