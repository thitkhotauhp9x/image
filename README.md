# Personal Local AI Studio

Self-hosted image generation and personal dataset / LoRA training workspace. Private images, model weights, credentials, generated outputs and training artifacts stay on the operator's storage and must never be committed.

## Architecture

- `apps/web`: React + TypeScript + Vite.
- `services/api`: FastAPI control plane, dataset catalog, ComfyUI adapter, model registry and training-job validation.
- `services/training`: isolated boundary for model-specific training recipes.
- `configs/comfyui`: example workflow contract.
- `infra/docker`: API and web images, Nginx configuration.
- `.github/workflows`: CI, GHCR publishing, manual deployment and CodeQL.

## Quick start

```zsh
cp .env.example .env
# Set API_SECRET_KEY to a long random value.
./scripts/studio.zsh up
```

Open http://localhost:8080 and API docs at http://localhost:8000/docs.

The default stack is a control-plane development environment. It does not download model weights. Image generation requires a running ComfyUI endpoint and a workflow compatible with the installed checkpoint. Replace `YOUR_CHECKPOINT.safetensors` in the example workflow before use.

## GPU deployment

Requirements: Linux, Docker Engine + Compose plugin, NVIDIA driver, NVIDIA Container Toolkit and a compatible NVIDIA GPU.

```zsh
cp .env.example .env
# Set API_SECRET_KEY and COMFYUI_URL=http://comfyui:8188.
./scripts/studio.zsh up-gpu
```

Model weights are not bundled. Place licensed model files in the persistent `data/models` directory and configure a compatible ComfyUI workflow.

## GHCR

GitHub Actions is configured to publish API and web images to GHCR after pushes to `main` and version tags. On the GPU server, configure `IMAGE_OWNER` and `IMAGE_TAG` in `.env`, then run:

```zsh
./scripts/studio.zsh pull
./scripts/studio.zsh deploy
```

## Personal datasets

The API supports local dataset creation, image upload, captions, tags and manifests. Data is stored under `DATA_ROOT`. Keep this directory outside Git and back it up separately.

## Training status — important

The current training service is a control-plane foundation only. It validates a training request and records an immutable job record with status `validated_not_started`. It does **not** yet execute a model-specific LoRA training run. A Diffusers/PEFT recipe, GPU integration tests, checkpoint-resume behavior and end-to-end evaluation are required before enabling real training.

## Security and privacy

- Change `API_SECRET_KEY` before exposing the API.
- Use localhost, VPN or a TLS reverse proxy; do not expose ComfyUI directly.
- `.env`, `data/`, model weights, datasets, checkpoints and generated outputs are git-ignored.
- Only use data and model weights you are authorized to use. Review each model and LoRA license.
- Do not use identity datasets to impersonate people or create non-consensual intimate imagery.

## Development and checks

API tests:

```zsh
cd services/api
python -m venv .venv && source .venv/bin/activate
pip install -e '.[dev]'
pytest
```

Frontend:

```zsh
cd apps/web
npm install
npm run typecheck
npm run build
```

Root check helper: `./scripts/check.sh`.

## CI/CD

- `ci.yml`: API lint, typecheck and tests; web typecheck/build; Docker build validation.
- `publish.yml`: publish containers to GHCR.
- `deploy.yml`: manually triggered SSH deployment. Configure `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_SSH_KEY` and `DEPLOY_PATH` as repository secrets.
- `security.yml`: CodeQL.

Production deployment is manual. No workflow deploys automatically from a pull request.

## Current acceptance status

This is an MVP control-plane and deployment scaffold, not yet a production-verified end-to-end image generation and LoRA training product. Docker build, live ComfyUI inference, GPU execution and actual LoRA training must be validated on the target GPU server. See [BUILD_REPORT.md](BUILD_REPORT.md) and [docs/ROADMAP.md](docs/ROADMAP.md).
