# ComfyUI + FLUX.2 Dev (FP8) Setup (ROCm / Docker)

Local ComfyUI installation running in a standalone Docker container on Ubuntu with AMD ROCm (`HIP_VISIBLE_DEVICES=0`) and persistent storage under `/mnt/dev-storage/comfyui`.

---

## 1. Create Persistent Storage Directories

Create the host directories ahead of time so your user account owns them (preventing Docker from creating them as `root`):

```bash
mkdir -p /mnt/dev-storage/comfyui/{app,models,output}
mkdir -p /mnt/dev-storage/comfyui/models/{diffusion_models,text_encoders,vae,loras}
sudo chown -R USER:USER /mnt/dev-storage/comfyui

## clone comfy ui
git clone https://github.com/Comfy-Org/ComfyUI.git /mnt/dev-storage/comfyui/app
```

---

## 2. Docker Compose Configuration (`docker-compose-comfyui.yml`)

Ensure `docker-compose-comfyui.yml` uses `$${COMFY_REPO}` (double dollar sign) so Docker Compose passes the variable into the container shell cleanly:

---

## 3. Start ComfyUI & Verify GPU Access

1. Launch the container from the directory containing `docker-compose-comfyui.yml`:
```bash
echo "VIDEO_GID=$(getent group video | cut -d: -f3)" > .env
echo "RENDER_GID=$(getent group render | cut -d: -f3)" >> .env
docker compose -f docker-compose-comfyui.yml up -d
```

2. Monitor the initial `git clone` and Python dependency installation:
   ```bash
   docker logs -f comfyui
   ```
   Wait until the logs display: `To see the GUI go to: http://0.0.0`.

3. Verify the container detects your Radeon AI PRO R9700 GPU:
   ```bash
   docker exec -it comfyui rocm-smi
   ```

---

## 4. Download FLUX.2 Dev (FP8) Model Files

FLUX.2 Dev requires **three separate files** downloaded from Hugging Face (`Comfy-Org/flux2-dev` under `split_files/`) and placed into their matching model folders:

| Component | Filename | Destination Folder |
| :--- | :--- | :--- |
| **Diffusion Model** | `flux2_dev_fp8mixed.safetensors` | `/mnt/dev-storage/comfyui/models/diffusion_models/` |
| **Text Encoder** | `mistral_3_small_flux2_fp8.safetensors` | `/mnt/dev-storage/comfyui/models/text_encoders/` |
| **VAE** | `flux2-vae.safetensors` | `/mnt/dev-storage/comfyui/models/vae/` |

### Download via CLI (`wget`)

```bash
mkdir -p /mnt/dev-storage/comfyui/models/{diffusion_models,text_encoders,vae,loras}

# Pull down the imaging models into the ComfyUI container
docker exec -it comfyui bash -c "
pip install -q -U huggingface_hub &&
hf download Comfy-Org/Flux-2-Dev split_files/diffusion_models/flux2_dev_fp8mixed.safetensors --local-dir /tmp/hf &&
mv /tmp/hf/split_files/diffusion_models/flux2_dev_fp8mixed.safetensors /workspace/ComfyUI/models/diffusion_models/ &&
hf download Comfy-Org/Flux-2-Dev split_files/text_encoders/mistral_3_small_flux2_fp8.safetensors --local-dir /tmp/hf &&
mv /tmp/hf/split_files/text_encoders/mistral_3_small_flux2_fp8.safetensors /workspace/ComfyUI/models/text_encoders/ &&
hf download Comfy-Org/Flux-2-Dev split_files/vae/flux2-vae.safetensors --local-dir /tmp/hf &&
mv /tmp/hf/split_files/vae/flux2-vae.safetensors /workspace/ComfyUI/models/vae/ &&
rm -rf /tmp/hf"

# Also give ownership to your user
sudo chown -R $USER:$USER /mnt/dev-storage/comfyui/models
```

*(Note: After downloading, refresh the ComfyUI browser tab or press `R` inside the UI so the new model files appear in the dropdown menus.)*

---

## 5. Load the FLUX.2 Workflow & Generate

1. Open ComfyUI in your browser at **`http://localhost:8188`**.
2. Open the left sidebar **Templates** menu (or top menu **Workflow → Browse Templates**), search for **Flux.2**, and select **Flux.2 Dev Text to Image**.
3. Confirm the three loader nodes point to your downloaded files:
   - **Load Diffusion Model:** `flux2_dev_fp8mixed.safetensors`
   - **Load CLIP / Text Encoder:** `mistral_3_small_flux2_fp8.safetensors` (Type: `flux2`)
   - **Load VAE:** `flux2-vae.safetensors`
4. Enter your prompt in the **CLIP Text Encode (Positive Prompt)** node and click **Run** (or `Ctrl + Enter`).
5. Rendered images are saved automatically to `/mnt/dev-storage/comfyui/output/`.

---

## 6. VRAM Management Alongside Ollama

Both Ollama (`11434`) and ComfyUI (`8188`) share the 32GB GPU VRAM. Before running a batch of image generations after using an LLM in Ollama, unload the active Ollama model so ComfyUI has full VRAM headroom:

```bash
# Check what is currently loaded in Ollama
ollama ps

# Unload an active model immediately
ollama stop <model-name>
```

---

## Common Container Commands

```bash
# Start ComfyUI
docker compose -f docker-compose-comfyui.yml up -d

# Stop ComfyUI
docker compose -f docker-compose-comfyui.yml down
# or to unload models
docker compose -f docker-compose-comfyui.yml stop 

# View live logs
docker logs -f comfyui

# Update ComfyUI to the latest commit
git -C /mnt/dev-storage/comfyui/app pull
docker compose -f docker-compose-comfyui.yml restart
```

## Load the Workflow in ComfyUI

1. Open **`http://localhost:8188`** in your browser and press **`R`** (or refresh the page) so ComfyUI indexes the newly downloaded `.safetensors` files.
2. Open the **Templates** menu on the left sidebar (or **Workflow → Browse Templates** in the top bar), search for **`Flux.2`**, and select **Flux.2 Dev Text to Image**.
3. Verify that the three loader nodes point to your downloaded files:
   - **Load Diffusion Model (`UNETLoader`):** `flux2_dev_fp8mixed.safetensors`
   - **Load CLIP (`CLIPLoader`):** `mistral_3_small_flux2_fp8.safetensors` *(with **Type** set to `flux2`)*
   - **Load VAE (`VAELoader`):** `flux2-vae.safetensors`
4. Set your desired resolution in the **EmptySD3LatentImage** (or **EmptyFlux2LatentImage**) node (any dimensions divisible by `16`, e.g., `1024 × 1024` for 1:1 square or `896 × 1120` for 4:5 portrait).

---

## Run a Test Cocktail Render

1. Paste a prompt into the **CLIP Text Encode (Positive Prompt)** node:

   ```text
   Editorial food and drink photography of an Old Fashioned cocktail in a heavy cut-crystal rocks glass with a single large crystal-clear ice cube and an expressed orange peel twist, resting on a dark aged walnut bar top, fine condensation droplets on the glass, warm golden-hour backlighting refracting amber caustics onto the wood, 85mm macro lens, f/2.0, shallow depth of field, natural film grain
   ```

2. Click **Run** (or press `Ctrl + Enter`).
   - **First run (cold start):** ~45–60 seconds while the text encoder and diffusion weights load onto the GPU.
   - **Subsequent runs (warm):** ~15–25 seconds per image.
3. Rendered PNGs are saved automatically to `/mnt/dev-storage/comfyui/output/`.
