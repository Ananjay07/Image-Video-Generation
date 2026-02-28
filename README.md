# � GENPro AI ─ Cinematic Text-to-Image & Video Studio

Welcome to **GENPro AI**, a professional, Netflix-inspired dashboard powered by Stable Diffusion and Gradio. 
Easily generate high-resolution images and dynamic short videos from simple text descriptions using our production-ready UI.

---

## ✨ Core Features

### 🖼️ Advanced Image Synthesis
* **Powered by Stable Diffusion v1.5**
* **Intelligent Prompt Enhancer:** Automatically improves your prompts for better results.
* **Granular Control:** Supports negative prompts to refine outputs.
* **Curated Style Presets:** Choose from Realistic, Anime, Cyberpunk, Fantasy, and more.
* **Precision Tools:** Full control over Seed and Resolution for exact reproducibility.
* **Turbo Generation Mode:** Lightning-fast rendering.
* **Session Gallery:** Keep track of your creations with one-click downloads.

### 🎬 Motion & Video (Lite)
* **Multi-frame Synthesis:** Create short, diffusion-based video sequences.
* **Cinematic Prompts:** Built-in prompt injection for dynamic motion.
* **MP4 Export:** Save your videos directly.
* **Colab Ready:** Optimized for Google Colab GPUs.

### 🎨 Premium User Interface
* **Sleek Dark Mode:** A stunning, Netflix-inspired aesthetic.
* **Glassmorphism Design:** Modern, translucent UI cards.
* **Dual-Panel Workflow:** A professional layout for effortless generation.
* **Responsive & Shareable:** Built on Gradio with easy public link sharing.

---

## 🛠️ Technology Stack

* **Python 3**
* **Hugging Face Diffusers & Transformers**
* **Stable Diffusion v1.5**
* **PyTorch**
* **Gradio**
* **ImageIO & ImageIO-FFMPEG**

---

## 🚀 How It Works

```text
Your Text Prompt
       ↓
AI Prompt Enhancement
       ↓
Stable Diffusion Engine
       ↓
Image / Video Generation
       ↓
View in Gallery & Download
```

---

## � Installation Guide

### ✅ Recommended: Run on Google Colab

1. Create a new Google Colab notebook.
2. Activate the GPU:
   * Navigate to `Runtime` → `Change runtime type` → select `GPU`.
3. Install the required libraries:

```bash
pip install diffusers transformers accelerate torch gradio pillow imageio imageio-ffmpeg
```

---

## ▶️ Getting Started

### 1️⃣ Download Models
The notebook will automatically download the required models (e.g., Stable Diffusion v1.5, approx. 4GB) on its first run. This may take a few minutes.

### 2️⃣ Start the Dashboard
Run the following in your notebook cell:
```python
demo.launch(share=True)
```
You will receive both a local URL and a public Gradio link to access the UI.

### 3️⃣ Create Art
1. Type in your prompt and negative prompt.
2. Select your desired artistic style.
3. Fine-tune settings like Steps, Guidance Scale, and Resolution.
4. Hit **Generate** and watch the magic happen!

---

## ⚙️ Parameter Guide

| Parameter       | Description                                  |
| --------------- | -------------------------------------------- |
| **Prompt**      | Describe the image you want to create.       |
| **Negative**    | Describe what you want the AI to avoid.      |
| **Style**       | Apply an artistic filter (e.g., Anime, 3D).  |
| **Steps**       | More steps = better quality, but slower.     |
| **Guidance**    | How strictly the AI follows your prompt.     |
| **Seed**        | Set a specific number to reproduce an image. |
| **Turbo**       | Toggle for faster generation speeds.         |

---

## ⚡ Hardware Optimization

### 🟢 T4 GPU (Standard Colab)
* **Steps:** 20–30
* **Resolution:** 512×512
* **Turbo Mode:** ON

### 🔵 A100 GPU (Colab Pro)
* **Steps:** 30–40+
* **Resolution:** 768×768 or higher
* **Turbo Mode:** OFF (Focus on Quality)

---

## � Project Structure

```text
genpro-studio/
│
├── App.ipynb
├── README.md
├── requirements.txt
└── assets/
```

---

## 🚧 Roadmap

- [ ] Support for SDXL
- [ ] AnimateDiff for smoother videos
- [ ] ControlNet integration for precise posing
- [ ] Image Inpainting & Outpainting
- [ ] Batch processing mode
- [ ] Automated LLM prompt expansion
- [ ] Cloud deployment (Hugging Face Spaces)
- [ ] User login and account system

---

## ⚠️ Known Limitations

* The video feature is currently lightweight (not full-fledged continuous diffusion video).
* Initial setup requires a ~4GB model download.
* A dedicated GPU is highly recommended for acceptable performance.
* Relies on a pretrained diffusion model.

---

## � Credits & Acknowledgements

* [Stability AI](https://stability.ai/)
* [Hugging Face Diffusers](https://huggingface.co/docs/diffusers/)
* [Gradio](https://gradio.app/)

---

## � License & Usage

This application is provided primarily for **educational and research purposes**. 
Please verify the individual model licenses (e.g., Stable Diffusion) before employing them for commercial use.

---

## 🌟 Support the Project

If you found this tool helpful, please consider giving it a star ⭐ on GitHub!

<div align="center">
  <b>Built with ❤️ for AI creators, artists, and developers.</b>
</div>
