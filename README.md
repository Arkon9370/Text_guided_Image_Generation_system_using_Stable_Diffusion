# 🎨 Text-Guided Image Generation with Stable Diffusion

A text-to-image generation system powered by **[`runwayml/stable-diffusion-v1-5`](https://huggingface.co/runwayml/stable-diffusion-v1-5)**. Type any English description and the model generates a corresponding high-quality image using latent diffusion — fully interactive in a single Jupyter Notebook cell, with GPU-accelerated inference via `torch.float16`.

---

## 🖼️ Example

| Prompt | Output |
|---|---|
| `"cute bunnies"` | A photorealistic / illustrated image of cute bunnies |
| `"A futuristic city skyline with flying cars, neon lights, and towering skyscrapers"` | Cinematic sci-fi cityscape |

```
Type your text here-> cute bunnies
[Image displayed inline in notebook output]
```

---

## 🧠 Model: Stable Diffusion v1.5

**Stable Diffusion** is a latent text-to-image diffusion model that generates photo-realistic images from any text prompt. It operates in **latent space** (via a VAE), making it significantly faster and less memory-intensive than pixel-space diffusion models.

| Property | Details |
|---|---|
| Model | `runwayml/stable-diffusion-v1-5` |
| Architecture | Latent Diffusion Model (LDM) |
| Text encoder | CLIP ViT-L/14 |
| Image decoder | VAE |
| Denoising backbone | U-Net |
| Output resolution | 512 × 512 px (default) |
| Precision | `torch.float16` (half precision, GPU) |
| Framework | PyTorch + Hugging Face `diffusers` |
| Recommended runtime | Google Colab (T4 / A100 GPU) |

> **Paper:** [High-Resolution Image Synthesis with Latent Diffusion Models](https://arxiv.org/abs/2112.10752) (Rombach et al., 2022)

---

## ⚙️ How It Works

```
 ┌──────────────────────┐
 │   Text Prompt        │  e.g. "cute bunnies"
 └──────────┬───────────┘
            │
            ▼
 ┌──────────────────────────────────────┐
 │  CLIP Text Encoder (ViT-L/14)        │
 │  • Tokenize prompt                   │
 │  • Encode to text embeddings         │
 └──────────┬───────────────────────────┘
            │  text conditioning
            ▼
 ┌──────────────────────────────────────┐
 │  U-Net Denoising Loop                │
 │  • Start from random Gaussian noise  │
 │  • Iteratively denoise (PLMS/DDIM)   │
 │  • Guided by text embeddings         │──► Denoised latent tensor
 └──────────┬───────────────────────────┘
            │
            ▼
 ┌──────────────────────────────────────┐
 │  VAE Decoder                         │
 │  • Decode latent → pixel space       │
 │  • Output: 512×512 RGB image         │
 └──────────┬───────────────────────────┘
            │
            ▼
 ┌──────────────────────┐
 │  PIL Image           │  Displayed with image.show() + display()
 └──────────────────────┘
```

**Step-by-step in the notebook:**

1. **Load pipeline** — `StableDiffusionPipeline.from_pretrained()` downloads model weights from Hugging Face Hub (cached after first run)
2. **Move to GPU** — `pipe.to("cuda")` loads the model in `float16` for fast half-precision inference
3. **Enter prompt** — User types any English text description
4. **Generate** — `pipe(prompt).images[0]` runs the full encode → denoise → decode pipeline
5. **Display** — `image.show()` opens in the system viewer; `display(image)` renders inline in the notebook

---

## 📁 Repository Structure

```
.
├── code.ipynb      # Single-cell notebook: load → prompt → generate → display
└── README.md       # Project documentation
```

---

## 🚀 Getting Started

### Option 1 — Google Colab (Recommended)

> ⚠️ A GPU runtime is **required**. The model will not run on CPU in reasonable time.

1. Upload `code.ipynb` to [Google Colab](https://colab.research.google.com)
2. Enable GPU: *Runtime → Change runtime type → T4 GPU*
3. Install dependencies (add a cell before the main cell):
   ```python
   !pip install diffusers transformers accelerate torch pillow
   ```
4. Run the main cell, type your prompt when asked, and view the generated image inline

### Option 2 — Local Jupyter

**Prerequisites:** Python 3.8+, CUDA-capable GPU (NVIDIA, 4GB+ VRAM recommended)

```bash
# Clone the repository
git clone https://github.com/<your-username>/Text_guided_Image_Generation_system_using_Stable_Diffusion.git
cd Text_guided_Image_Generation_system_using_Stable_Diffusion

# Install dependencies
pip install diffusers transformers accelerate torch pillow

# Launch notebook
jupyter notebook code.ipynb
```

---

## 📦 Dependencies

| Package | Purpose |
|---|---|
| `diffusers` | `StableDiffusionPipeline` and scheduler implementations |
| `torch` | PyTorch GPU inference backend (`float16`) |
| `Pillow` | Image handling and display |
| `transformers` | CLIP text encoder (required by `diffusers`) |
| `accelerate` | Optimized model loading and device management |

Install all at once:

```bash
pip install diffusers transformers accelerate torch pillow
```

---

## 🔧 Configuration

Customize the generation by modifying parameters directly in the notebook:

```python
# Change the model — swap to SDXL or a community fine-tune
model_id = "runwayml/stable-diffusion-v1-5"
# e.g. "stabilityai/stable-diffusion-xl-base-1.0"
# e.g. "prompthero/openjourney"  (Midjourney-style)

# Use a hardcoded prompt instead of interactive input
prompt = "A futuristic city skyline with flying cars, neon lights, and towering skyscrapers."

# Control output size, steps, and guidance scale
image = pipe(
    prompt,
    height=512,
    width=512,
    num_inference_steps=50,     # more steps → higher quality, slower
    guidance_scale=7.5,         # higher → more prompt-adherent, less diverse
).images[0]

# Generate multiple images in one call
images = pipe(prompt, num_images_per_prompt=4).images
```

---

## ✍️ Prompting Tips

| Goal | Tip |
|---|---|
| More photorealistic | Add `"photorealistic, 8K, DSLR"` |
| Artistic style | Add `"digital art by Greg Rutkowski"` or `"oil painting"` |
| Negative prompting | Use `pipe(prompt, negative_prompt="blurry, low quality")` |
| Consistent results | Set `generator = torch.Generator("cuda").manual_seed(42)` |
| Faster generation | Reduce `num_inference_steps` to 20–25 |

---

## 🔮 Potential Extensions

- **Negative prompts** — pass `negative_prompt=` to suppress unwanted elements (blur, watermarks, extra limbs)
- **Batch generation** — loop over a list of prompts and save all outputs as a grid
- **Img2img** — use `StableDiffusionImg2ImgPipeline` to edit an existing image guided by a text prompt
- **Inpainting** — use `StableDiffusionInpaintPipeline` to modify only a masked region of an image
- **Gradio UI** — wrap the pipeline in a `gr.Interface` for a shareable, no-code web demo
- **LoRA fine-tuning** — load a community LoRA adapter for a specific art style or subject
- **SDXL upgrade** — swap to `stabilityai/stable-diffusion-xl-base-1.0` for 1024×1024 native resolution

---

## 📚 References

- Rombach et al. (2022). *High-Resolution Image Synthesis with Latent Diffusion Models.* [arXiv:2112.10752](https://arxiv.org/abs/2112.10752)
- Hugging Face Model Card: [runwayml/stable-diffusion-v1-5](https://huggingface.co/runwayml/stable-diffusion-v1-5)
- Hugging Face `diffusers` Docs: https://huggingface.co/docs/diffusers
- Stable Diffusion CompVis GitHub: https://github.com/CompVis/stable-diffusion

---

## ⚠️ Responsible Use

Stable Diffusion includes a **safety checker** that filters harmful content by default. Please use this system responsibly and in accordance with the [Hugging Face Acceptable Use Policy](https://huggingface.co/policies/acceptable-use-policy) and the model's [CreativeML Open RAIL-M License](https://huggingface.co/spaces/CompVis/stable-diffusion-license).

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).  
The Stable Diffusion model weights are licensed under the [CreativeML Open RAIL-M License](https://huggingface.co/spaces/CompVis/stable-diffusion-license).
