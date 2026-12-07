# Hi, I'm Amin (David) Fadaeinejad

**Senior ML Researcher @ Huawei Canada | Video Diffusion · 3D/4D Reconstruction · VLMs**

I am a Senior Machine Learning Researcher in Huawei Canada's 3D Vision Team (Noah's Ark Lab) in Toronto.
My main focus is **video diffusion models**: DiT-based architectures (Wan2.1, HunyuanVideo, CogVideoX),
both bidirectional and **autoregressive** generation, flow matching at the training level, and
**diffusion distillation** for fast inference. I also work on 3D/4D Gaussian Splatting, feed-forward
reconstruction, and post-training of Vision-Language Models.

Before Huawei, I was an ML Researcher at **Ubisoft La Forge**, where I worked on generative 3D head models
and differentiable shading for digital avatars. I completed my MSc in Computer Science at
**York University** (BioMotion Lab, Vector Institute), advised by Prof. Niko Troje and Prof. Marcus A. Brubaker.

---

### 🔬 Recent Work

- **Video model distillation:** distilled a video diffusion model with up to **~100× inference speedup**.
- **Autoregressive video generation:** fine-tuned AR diffusion models for **12× longer videos** while keeping high temporal consistency.
- **4D reconstruction:** built a pipeline that combines point cloud generators with video diffusion models ([talk](https://youtu.be/2ooAaq-a_3s?t=57m30s)).
- **Real-time face reenactment** on mobile devices with diffusion models and 3D Gaussian Splatting, for a product line with 10M+ users.
- **On-device 3D gaze estimation** ([GazeTorch](https://github.com/7thChord/GazeTorch)).
- **VLM post-training** (Qwen, Gemma) for automatic quality evaluation of images and videos.

---

### 📄 Publications

- **Agreement Is Not Fidelity: Auditing VLM Personas as a Synthetic Visual Audience**
  S. Pakdamansavoji, **A. Fadaeinejad**
  *arXiv 2026* | [Paper](https://arxiv.org/abs/2611.38245)

- **Real-time Appearance-based Gaze Estimation for Open Domains**
  Z. Li, Z. Liu, S. Lee, **A. Fadaeinejad**, Y. Yu
  *arXiv 2026* | [Paper](https://arxiv.org/abs/2603.26945) | [Code](https://github.com/7thChord/GazeTorch)

- **Geometry-Aware Texture Generation for 3D Head Modeling with Artist-driven Control**
  **A. Fadaeinejad**, A. Dib, L. G. Hafemann, E. Got, T. Anderson, A. Depierre, N. F. Troje, M. A. Brubaker, M.-A. Carbonneau
  *CVPR Workshops (CVEU) 2025* | [Project Page](https://ubisoft-laforge.github.io/character/GeoAwareTextures3D/index.html) | [Paper](https://arxiv.org/abs/2505.04387)

- **MoSAR: Monocular Semi-Supervised Model for Avatar Reconstruction Using Differentiable Shading**
  A. Dib, L. G. Hafemann, E. Got, T. Anderson, **A. Fadaeinejad**, R. M. O. Cruz, M.-A. Carbonneau
  *CVPR 2024* | [Project Page](https://ubisoft-laforge.github.io/character/mosar/) | [Paper](https://arxiv.org/abs/2312.13091)

*More work on autoregressive video generation is currently under review.*

**Technical reports**

- **Reproducing CycleGAN** — reproducibility study of CycleGAN on the image ↔ segmentation task (2022) | [PDF](https://aminfadaei116.github.io/assets/pdf/Projects-Reports/CycleGAN-Report.pdf)
- **Anomaly Detection in Images using Deep Encoder-Decoder Models** — unsupervised defect detection with VAEs | [Web Page](https://aminfadaei116.github.io/projects/Deep-Learning-Course/Anomaly-Detection-Encoder/index.html)

---

### 🛠️ Selected Projects

- **[TensorVis3D](https://github.com/aminfadaei116/TensorVis3D)** — a fully differentiable PyTorch Gaussian Splatting renderer
  (gradients through point positions, colours, camera pose, point size, depth-of-field and colour grading) with an
  interactive viewer for 3D Gaussian Splats and point clouds.
- **[FrameFixer](https://github.com/aminfadaei116/FrameFixer1.4)** — VLM reasoning + feed-forward Gaussian Splatting + diffusion-based
  editing to improve a single photo (camera, lighting, post-processing).
- **[published-tutorials](https://github.com/aminfadaei116/published-tutorials)** — code for my Medium posts on video diffusion,
  distillation, KV caching, RoPE and more.

---

### 🧭 Research Interests

- **Video Diffusion:** DiT architectures, autoregressive / streaming generation, KV caching, flow matching, distillation (DMD, consistency models)
- **3D / 4D Vision:** 3D & 4D Gaussian Splatting, feed-forward reconstruction (DUSt3R, MASt3R, VGGT), novel view synthesis
- **Faces & Avatars:** face reenactment, talking heads, geometry-aware texture generation, differentiable shading
- **Vision-Language Models:** VLM post-training, VLMs as evaluators / reasoning modules in generation pipelines, auditing VLM personas as synthetic audiences

---

### 💻 Tech Stack

- **Languages:** Python, C/C++, Java
- **Deep Learning:** PyTorch, JAX, TensorFlow, Diffusers, HuggingFace, LoRA / PEFT
- **Training & Infra:** multi-GPU distributed training (FSDP, DeepSpeed, Accelerate), Docker, Azure, GCP, Terraform
- **3D & Vision:** 3DGS, DUSt3R / MASt3R, OpenCV, Blender (Python)

---

<div align="left">
<a href="https://aminfadaei116.github.io/">
<img src="https://img.shields.io/badge/Personal_Website-000000?style=for-the-badge&logo=About.me&logoColor=white" />
</a>
<a href="https://scholar.google.com/citations?user=8Fp5h20AAAAJ">
<img src="https://img.shields.io/badge/Google_Scholar-4285F4?style=for-the-badge&logo=google-scholar&logoColor=white" />
</a>
<a href="https://medium.com/@aminfadaeinejad.edu">
<img src="https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white" />
</a>
<a href="https://www.youtube.com/@aminfadaeinejad1754">
<img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" />
</a>
<a href="https://www.linkedin.com/in/amin-fadaeinejad/">
<img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>
<a href="https://x.com/AFadaeinejad">
<img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" />
</a>
</div>
