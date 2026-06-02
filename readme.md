# Awesome ComfyUI Models [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Tools and resources for managing model files in ComfyUI — finding, organising, deduplicating, cleaning up, hashing, and syncing checkpoints, LoRAs, and VAEs.

ComfyUI installs grow into hundreds of gigabytes of checkpoints and LoRAs spread
across folders, drives, and naming schemes. This list collects the tools that
help you keep that library under control, plus references on how ComfyUI and
Civitai actually identify and locate models. It is about model *files*, not image
generation.

## Contents

- [Model Managers](#model-managers)
- [Civitai Sync and Download Tools](#civitai-sync-and-download-tools)
- [Workflow Tools](#workflow-tools)
- [CLIs and Helpers](#clis-and-helpers)
- [MCP Servers and Agent Integrations](#mcp-servers-and-agent-integrations)
- [Guides and Articles](#guides-and-articles)
- [References](#references)

## Model Managers

- [AIGODLIKE-ComfyUI-Studio](https://github.com/AIGODLIKE/AIGODLIKE-ComfyUI-Studio) - Improves model-loading in ComfyUI and generates model thumbnail previews (no declared license).
- [comfy-cli](https://github.com/Comfy-Org/comfy-cli) - Official command-line tool to install and launch ComfyUI and download, list, or remove models.
- [comfy-vault](https://github.com/comfy-vault/comfy-vault) - Standalone CLI that finds unused models and broken LoRAs in a ComfyUI install.
- [ComfyDownloader](https://github.com/mogurt/ComfyDownloader) - Cross-platform desktop app for downloading and organising ComfyUI models.
- [ComfyUI-Lora-Manager](https://github.com/willmiao/ComfyUI-Lora-Manager) - Organises and previews LoRA models with Civitai metadata sync and workflow integration.
- [ComfyUI-Manager](https://github.com/Comfy-Org/ComfyUI-Manager) - Installs, removes, enables, and disables custom nodes, and includes a model-install hub.
- [ComfyUI-Model-Cleaner](https://github.com/blueraincoatli/ComfyUI-Model-Cleaner) - Scans ComfyUI model directories to find orphan model files left after node removal.
- [comfyui-workspace-manager](https://github.com/11cafe/comfyui-workspace-manager) - Manages workflows and models in one place, with one-click model install from Civitai.
- [StabilityMatrix](https://github.com/LykosAI/StabilityMatrix) - Cross-platform package manager for Stable Diffusion frontends, including ComfyUI model installs.

## Civitai Sync and Download Tools

- [civitai-downloader](https://github.com/ashleykleynhans/civitai-downloader) - Python script that downloads Civitai models to a chosen path using an API key.
- [civitai-python](https://github.com/civitai/civitai-python) - Official Civitai Python client for the generator API, supporting model-linked requests (no declared license).
- [Civicomfy](https://github.com/MoonGoblinDev/Civicomfy) - ComfyUI node that downloads Civitai models directly via URL or model ID.
- [comfy-asset-downloader](https://github.com/ServiceStack/comfy-asset-downloader) - Downloads Hugging Face and Civitai assets referenced in a ComfyUI workflow JSON.
- [comfyui-model-downloader (ciri)](https://github.com/ciri/comfyui-model-downloader) - ComfyUI node that downloads models from Hugging Face or direct URLs into the correct folder.
- [ComfyUI-Civitai-Toolkit](https://github.com/BAIKEMARK/ComfyUI-Civitai-Toolkit) - Browses online models, manages local assets, and applies Civitai recipes inside ComfyUI.
- [ComfyUI-EasyCivitai-XTNodes](https://github.com/X-T-E-R/ComfyUI-EasyCivitai-XTNodes) - Loads checkpoints and LoRAs with previews or imports them directly from a Civitai URL.
- [ComfyUI-Model-Downloader (liuqianhonga)](https://github.com/liuqianhonga/ComfyUI-Model-Downloader) - ComfyUI node that downloads models from Civitai or Hugging Face with path selection.

## Workflow Tools

- [comfyui-model-linker](https://github.com/kianxyzw/comfyui-model-linker) - Scans workflow nodes for missing models and relinks them via fuzzy matching (no declared license).
- [comfyui-model-scanner](https://github.com/gregowahoo/comfyui-model-scanner) - Scans workflow JSON to locate models, detect wrong folders, flag duplicates, and find missing ones (no declared license).
- [ComfyUI-to-Python-Extension](https://github.com/pydn/ComfyUI-to-Python-Extension) - Translates a workflow into a Python script, preserving every node and model reference.

## CLIs and Helpers

- [fclones](https://github.com/pkolaczk/fclones) - Fast duplicate-file finder that locates identical model files across directories by content hash.
- [hf_transfer](https://github.com/huggingface/hf_transfer) - Rust-backed library that speeds up Hugging Face model downloads.
- [huggingface_hub](https://github.com/huggingface/huggingface_hub) - Official Hugging Face client with a CLI for model download, caching, and deletion.
- [safetensors_util](https://github.com/by321/safetensors_util) - Scripts for reading, inspecting, and modifying safetensors model files (no declared license).
- [sd-webui-model-converter](https://github.com/Akegarasu/sd-webui-model-converter) - Converts checkpoints between fp16/bf16, no-ema, and safetensors formats (no declared license).

## MCP Servers and Agent Integrations

- [comfyui-mcp (artokun)](https://github.com/artokun/comfyui-mcp) - MCP server and Claude Code plugin for workflow execution and model management in ComfyUI (no declared license).
- [comfyui-mcp-server (joenorton)](https://github.com/joenorton/comfyui-mcp-server) - Lightweight Python MCP server that exposes ComfyUI workflow execution to AI agents.
- [comfy-vault-mcp](https://github.com/comfy-vault/comfy-vault-mcp) - MCP server exposing comfy-vault's model tools to Claude and Codex.

## Guides and Articles

- [Changing Models Path to External Drive in ComfyUI Desktop](https://medium.com/@sophie_62065/changing-models-path-to-external-drive-in-comfyui-desktop-1cd54f731c66) - Guide to editing the desktop config so models live on an external drive.
- [Clear AI Caches and Files: Optimize Disk Space for ComfyUI](https://zanno.se/clear-ai-caches-files-optimize-disk-space-for-comfyui/) - Walkthrough for reclaiming disk space from caches, duplicate installs, and outputs.
- [How to Change the Models Path in ComfyUI](https://www.youtube.com/watch?v=nkFr81sOehU) - Video tutorial on reconfiguring the model path to keep models on a separate drive.
- [Introducing ComfyUI Lora Manager](https://civitai.com/articles/11012/introducing-comfyui-lora-manager-organize-your-local-lora-collection-effortlessly) - Article on Civitai-metadata sync and preview browsing for local LoRA collections.
- [Saving Your Disk Space From Stable Diffusion](https://www.promptingpixels.com/tutorial/managing-stable-diffusion-assets) - Tutorial on extra_model_paths, symlinks, and deduplication to avoid copying large files.
- [Sharing models and custom nodes in ComfyUI](https://www.magnopus.com/blog/sharing-models-and-custom-nodes-in-comfyui) - Explains pointing several installs at one shared model drive to remove duplicates.

## References

- [Civitai ModelHashType enum](https://github.com/civitai/civitai/blob/main/src/shared/utils/prisma/enums.ts) - Canonical source defining Civitai's AutoV1, AutoV2, AutoV3, SHA256, and CRC32 hash types.
- [ComfyUI extra_model_paths example](https://github.com/comfyanonymous/ComfyUI/blob/master/extra_model_paths.yaml.example) - Annotated YAML showing every folder key used for multi-path model configuration.
- [How to calculate AutoV1](https://github.com/orgs/civitai/discussions/153) - Discussion documenting AutoV1 as a SHA256 of a 64 KB chunk, truncated to eight hex characters.
- [Models — ComfyUI Documentation](https://docs.comfy.org/development/core-concepts/models) - Official docs on model folder structure, extra_model_paths.yaml, and supported extensions.
- [safetensors](https://github.com/huggingface/safetensors) - Reference implementation of the safetensors format: JSON header plus raw tensor buffer, no pickle.
- [Safetensors documentation](https://huggingface.co/docs/safetensors/index) - Official format documentation and binary layout specification for safetensors.
- [Share Models Between ComfyUI and A1111](https://comfyui-wiki.com/en/tutorial/basic/link-models-between-comfyui-and-a1111) - Tutorial on base_path configuration to share checkpoints, LoRAs, and VAEs across UIs.

## Contributing

Contributions are welcome. Read the [contribution guidelines](contributing.md)
first — entries must manage model files, be reachable, and be described honestly.
