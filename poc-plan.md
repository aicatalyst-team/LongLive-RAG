# PoC Plan: LongLive-RAG

## Project Classification
- **Type:** training (video generation inference / batch processing)
- **Key Technologies:** PyTorch, torchvision, CUDA, HuggingFace transformers, OmegaConf, CLIP, Flask
- **ODH Relevance:** Demonstrates GPU-accelerated ML inference on OpenShift AI; validates that complex multi-model video generation pipelines can be containerized and deployed on the platform

## PoC Objectives
1. Validate that the LongLive-RAG inference pipeline can be containerized with UBI-based images
2. Verify all Python dependencies install correctly in a container environment
3. Confirm the container starts correctly and can import all required modules
4. Test that the configuration system loads properly

## Infrastructure Requirements
- **Resource Profile:** large (4Gi RAM, 2 CPU)
- **GPU Required:** yes (for full inference), no (for PoC validation)
- **Persistent Storage:** none (PoC validation only)
- **Sidecar Containers:** none
- **Deployment Model:** job
- **Listens on Port:** false
- **Test Strategy:** cli

## Test Scenarios

### Scenario 1: module-import-check
- **Description:** Verify all critical Python modules import successfully
- **Type:** cli
- **Input:** `python -c "import torch; import omegaconf; import einops; import pipeline; import ae; import wan; print('ALL_IMPORTS_OK')"`
- **Expected:** Exits 0, prints ALL_IMPORTS_OK
- **Timeout:** 120 seconds

### Scenario 2: config-load-check
- **Description:** Verify OmegaConf can load a configuration YAML
- **Type:** cli
- **Input:** `python -c "from omegaconf import OmegaConf; c = OmegaConf.load('configs/causal_forcing_latentmem.yaml'); print(f'CONFIG_OK model={c.model_name}')"`
- **Expected:** Exits 0, prints CONFIG_OK with model name
- **Timeout:** 30 seconds

### Scenario 3: requirements-consistency
- **Description:** Verify pip can resolve all dependencies without conflicts
- **Type:** cli
- **Input:** `pip check`
- **Expected:** Exits 0, no broken requirements
- **Timeout:** 30 seconds

## Dockerfile Considerations
- Use `registry.access.redhat.com/ubi9/python-312` as base image
- Install CPU-only PyTorch variants (GPU inference not tested in PoC)
- Install all requirements from requirements.txt with appropriate index URLs
- Some packages require git (CLIP installs from GitHub)
- Use `--extra-index-url https://download.pytorch.org/whl/cpu` for CPU PyTorch

## Deployment Considerations
- Deploy as a Kubernetes Job (not a Deployment) since this is a batch process
- No Service or port exposure needed
- Each test scenario runs as a separate Job with specific commands
- Resource limits should be generous (4Gi RAM) due to large ML libraries
