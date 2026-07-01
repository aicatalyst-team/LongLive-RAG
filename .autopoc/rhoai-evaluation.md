# RHOAI Evaluation: LongLive-RAG

## Scores (0-20 scale)

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Audience Value | 14 | Video generation is a hot AI topic; the RAG-based approach is novel and relevant to ML researchers |
| Strategic Alignment | 10 | Not directly aligned with Red Hat AI's core products (InstructLab, RHEL AI); tangential to model-serving |
| Strategy Fit | 8 | Video generation is outside the primary strategy areas (model inference, RAG for text, agentic AI) |
| Platform Leverage | 6 | Requires high-end GPU hardware (40GB+ VRAM), which limits platform leverage on standard OpenShift |
| Demo Potential | 12 | Generated videos are visually compelling but require significant compute resources to produce |

**Impact Score**: (14 + 10 + 8 + 6 + 12) / 5 = **10.0 / 20**

## Feasibility (0-20 scale)

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Container Readiness | 6 | No Dockerfile, but has requirements.txt; standard Python ML project structure |
| Dependency Profile | 4 | Heavy dependencies: PyTorch, CUDA, torchvision, transformers, plus custom WAN model code |
| Reproduction Confidence | 4 | Requires multi-GB model downloads from HuggingFace; needs specific CUDA/GPU setup |
| Complexity Sweet Spot | 4 | Complex ML inference pipeline with distributed processing; high barrier to entry |

**Feasibility Score**: (6 + 4 + 4 + 4) / 4 = **4.5 / 20**

## Assessment

- **Relationship**: distant (video generation is not a core Red Hat AI use case)
- **Strategy Areas**: model-serving (inference endpoint potential)
- **Strengths**: Novel retrieval approach, well-documented, active research project
- **Risks**: Massive GPU requirements (40GB+ VRAM), complex distributed inference, large model downloads
