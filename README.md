# AI DevOps Engineer

A portfolio project demonstrating a containerised Python health API, automated testing, Docker image publishing, and Kubernetes deployment manifests. A companion static project site is published with GitHub Pages.

## Live project site

https://bolarinwaab.github.io/ai-devops-engineer/

## Architecture and components

- `app/` — Flask health API (`/health` returns service health)
- `tests/` — automated API tests
- `Dockerfile` and `docker-compose.yml` — container build and local run
- `.github/workflows/ci.yml` — test, build and publish workflow
- `k8s/` — Kubernetes Deployment and Service manifests
- `.github/workflows/deploy-pages.yml` — deploys the static portfolio site to GitHub Pages
- `index.html` — static project landing page

## CI/CD and container image

The `CI and CD` workflow runs tests on pushes and pull requests. On pushes to `main`, it builds and publishes the image to GitHub Container Registry (GHCR).

Image:
`ghcr.io/bolarinwaab/ai-devops-engineer:latest`

A successful workflow run is available in [GitHub Actions](https://github.com/Bolarinwaab/ai-devops-engineer/actions).

Pull the image:

```bash
docker pull ghcr.io/bolarinwaab/ai-devops-engineer:latest
docker run --rm -p 5000:5000 ghcr.io/bolarinwaab/ai-devops-engineer:latest
```

Then open `http://localhost:5000/health`.

If GHCR reports that the package is private, open the package settings and change package visibility to Public before sharing the image.

## Run locally

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python -m app.main
```

Open `http://localhost:5000/health`.

Run tests:

```bash
pip install -r requirements-dev.txt
pytest -q
```

## Docker

```bash
docker build -t ai-devops-engineer:local .
docker run --rm -p 5000:5000 ai-devops-engineer:local
```

Or run `docker compose up --build`.

## Kubernetes

```bash
kubectl apply -f k8s/
kubectl get deployments,services
kubectl port-forward service/ai-devops-engineer 8080:80
```

Then open `http://localhost:8080/health`. The included service is a ClusterIP; it is not a public cloud endpoint by itself.

## Hosting scope

GitHub Pages hosts the static project website only. It does not execute the Flask API, Docker container or Kubernetes workload. A public API endpoint requires a separate container host or Kubernetes cluster and appropriate runtime configuration. No public production API endpoint is claimed by this repository at present.

## Security and operational notes

- Never commit credentials, API keys, `.env` files, cloud service-account keys or production secrets.
- Store deployment secrets in the hosting provider's encrypted secret manager.
- Review dependency updates and pin production dependencies.
- The current service is a portfolio demonstration, not a production-hardened customer-facing API.
