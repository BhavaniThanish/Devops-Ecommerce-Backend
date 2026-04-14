# CI/CD Setup for DevOps Ecommerce Backend

This project now includes a GitHub Actions CI/CD pipeline with support for:
- build and test
- Docker Hub image build and push
- Kubernetes deployment

## What was added

- `Dockerfile`
- `.dockerignore`
- `.github/workflows/ci.yml`
- `k8s/deployment.yaml`
- `k8s/service.yaml`

## GitHub Actions workflow

The workflow runs on pushes and pull requests to `main`.

### Jobs

1. `build-and-test`
   - checks out code
   - sets up JDK 21
   - runs `mvn -B clean test`

2. `docker-build`
   - runs when `main` is updated and Docker Hub secrets are configured
   - packages the app and pushes Docker images to Docker Hub

3. `deploy-k8s`
   - runs when `main` is updated and Kubernetes config is provided
   - applies the manifests in `k8s/`

## Required GitHub repository secrets

### Docker Hub
- `DOCKERHUB_USERNAME`
- `DOCKERHUB_TOKEN`

The workflow pushes images to:
- `${{ secrets.DOCKERHUB_USERNAME }}/devops-ecommerce-backend:latest`
- `${{ secrets.DOCKERHUB_USERNAME }}/devops-ecommerce-backend:${{ github.sha }}`

### Kubernetes
- `KUBE_CONFIG_DATA`

This should be a Base64-encoded kubeconfig file for the target cluster.

## How to set up secrets in GitHub

1. Go to your repository on GitHub.
2. Click `Settings` → `Secrets and variables` → `Actions`.
3. Click `New repository secret`.
4. Add the secrets listed above.

## Docker Hub setup

1. Create a Docker Hub account if needed.
2. Create a repository named `devops-ecommerce-backend`.
3. Generate an access token in Docker Hub under `Account Settings` → `Security`.
4. Save the token as `DOCKERHUB_TOKEN` in GitHub secrets.
5. Save your Docker Hub username as `DOCKERHUB_USERNAME`.

## SonarCloud setup

1. Sign in to [SonarCloud](https://sonarcloud.io) with GitHub.
2. Create a new organization or use an existing one.
3. Import your GitHub repository.
4. Create a SonarCloud project.
5. Copy the `projectKey` and `organization` values.
6. Generate a token in SonarCloud user settings.
7. Add `SONAR_PROJECT_KEY`, `SONAR_ORGANIZATION`, and `SONAR_TOKEN` to GitHub secrets.

## Kubernetes setup

If you want Kubernetes deployment, you need:
- a cluster (EKS, GKE, AKS, or other)
- kubeconfig file with access credentials

Encode the kubeconfig as Base64 and store it in `KUBE_CONFIG_DATA`.

## Next recommended steps

1. Add GitHub Secrets.
2. Create the Docker Hub repo and configure Docker Hub secrets.
3. Optionally, add Kubernetes credentials if you want deployment automation.

Once secrets are configured, push to `main` and GitHub Actions will run automatically.
