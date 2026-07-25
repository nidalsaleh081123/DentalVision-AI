<div align="center">

#  DentalVision AI

### AI-Powered Dental Treatment Simulation using Computer Vision, Deep Learning, and Generative AI

<p align="center">

![Python](https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python)
![PyTorch](https://img.shields.io/badge/PyTorch-DeepLearning-red?style=for-the-badge&logo=pytorch)
![FastAPI](https://img.shields.io/badge/FastAPI-API-green?style=for-the-badge&logo=fastapi)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer_Vision-blue?style=for-the-badge&logo=opencv)
![Google Colab](https://img.shields.io/badge/Google-Colab-orange?style=for-the-badge&logo=googlecolab)
![License](https://img.shields.io/badge/License-MIT-purple?style=for-the-badge)

</p>

AI-powered platform for simulating and enhancing post-treatment dental appearance using Computer Vision, Deep Learning, and Generative AI.

---

###  Sample Results

<p align="center">

<img src="assets/images/before_after_1.jpg" width="700">

</p>

</div>

---
# 📱 Android Application

The project includes a native Android application that allows users to interact with the AI model through a simple and user-friendly interface.

## Features

- Upload an image from the gallery or camera.
- Send the image to the AI prediction server.
- View the generated prediction.
- Display the original and predicted images side by side.
- Simple and intuitive user interface.

### APK

The Android application is available in the repository.

```
└── D.V_AI.apk
```

You can install the APK directly on any Android device for testing purposes.

#  Overview

DentalVision AI is an end-to-end AI system designed to simulate dental treatment outcomes before the actual clinical procedure.

The project integrates multiple deep learning models into a unified pipeline that automatically detects the facial region, extracts the mouth, predicts future tooth appearance, restores missing details, and enhances the generated image to produce realistic visualization for dentists and patients.

Unlike traditional approaches that rely on a single neural network, DentalVision AI combines several specialized AI models, where each model performs a dedicated task within the prediction pipeline to improve the final output quality.

---

#  Features

###  Tooth Shape Prediction

Generate realistic post-treatment dental appearance using a trained Pix2Pix model.

---

###  AI Dental Inpainting

Restore missing or damaged dental regions using Stable Diffusion with LoRA fine-tuning.

---

###  Automatic Face Detection

Detect facial landmarks automatically using MediaPipe.

---

###  Mouth Localization

Automatically crop and align the oral region before inference.

---

###  Image Restoration

Enhance generated images using CodeFormer and GFPGAN.

---

###  Image Quality Evaluation

Evaluate generated results using perceptual similarity metrics such as LPIPS.

---

###  REST API

Serve the AI pipeline through a FastAPI backend.

---

###  Google Colab Deployment

Run the complete project on Google Colab with optional public access via ngrok.

---

#  Technologies Used

| Category | Technologies |
|-----------|--------------|
| Programming Language | Python |
| Deep Learning | PyTorch |
| Computer Vision | OpenCV, MediaPipe |
| Image-to-Image Translation | Pix2Pix |
| Generative AI | Stable Diffusion |
| Fine-Tuning | LoRA |
| Image Restoration | CodeFormer, GFPGAN |
| API | FastAPI |
| Deployment | Google Colab, pyngrok |

---

#  System Architecture

               Input Image
                    │
                    ▼
         Face Detection (MediaPipe)
                    │
                    ▼
          Mouth Region Extraction
                    │
                    ▼
          Image Preprocessing
                    │
                    ▼
      Pix2Pix Tooth Prediction
                    │
                    ▼
 Stable Diffusion + LoRA Refinement
                    │
                    ▼
    CodeFormer / GFPGAN Enhancement
                    │
                    ▼
      Image Quality Evaluation
                    │
                    ▼
             Final Prediction
```

---

#  AI Pipeline

flowchart TD

A[Input Image]

A --> B[MediaPipe Face Detection]

B --> C[Mouth Extraction]

C --> D[Image Preprocessing]

D --> E[Pix2Pix Prediction]

E --> F[Stable Diffusion Inpainting]

F --> G[LoRA Refinement]

G --> H[CodeFormer Enhancement]

H --> I[LPIPS Quality Evaluation]

I --> J[Final Result]
```

---

#  Project Highlights

- End-to-end AI pipeline for dental treatment simulation.
- Automatic facial landmark and mouth detection.
- Tooth appearance prediction using Pix2Pix.
- AI-powered dental restoration using Stable Diffusion + LoRA.
- Face enhancement using CodeFormer and GFPGAN.
- FastAPI backend for serving predictions.
- Google Colab compatible.
- Research-oriented architecture suitable for future clinical applications.

---

#  Repository Structure

```text
DentalVision-AI/
│
├── .gitignore
├── LICENSE
├── README.md
├── requirements.txt
├── D.V_AI.apk
│
├── assets/
│   ├── images/
│   └── videos/
│
├── notebook/
│   └── main.ipynb
│
├── models/
│   └── README.md
│
└── Data/
    └── README.md
```

---

#  Dataset

The dataset was manually collected and prepared for research purposes in the field of AI-assisted dental treatment simulation.


# Dataset Availability

 Due to the large size of the dataset, it is not included in this GitHub repository.

 If you would like to obtain the dataset for research or educational purposes, please contact:

 **Email:** nidalsaleh081123@gmail.com


## Dataset Summary

| Property | Value |
|----------|------:|
| Total Images | **3,128** |
| Training Set | ✓ |
| Validation Set | ✓ |
| Masks | ✓ |
| Conditioning Images | ✓ |
| Metadata | JSONL |

The dataset is organized into training and validation subsets following a structure suitable for conditional image generation tasks.

Each sample consists of:

- Original facial image
- Mouth mask
- Conditioning image
- Metadata describing the sample

---

#  AI Models

DentalVision AI combines multiple deep learning models into a unified prediction pipeline.

| Model | Purpose |
|--------|---------|
| Pix2Pix | Tooth appearance prediction |
| Stable Diffusion | Dental image generation |
| LoRA | Fine-tuning Stable Diffusion |
| CodeFormer | Image restoration |
| GFPGAN | Face enhancement |
| MediaPipe | Face & mouth landmark detection |

Rather than relying on a single neural network, each model specializes in one stage of the pipeline to improve the overall quality of the generated result.

---

#  Results

The following examples demonstrate the model's ability to simulate post-treatment dental appearance.

<p align="center">

<img src="assets/images/before_after_1.jpg" width="700">

<br><br>

<img src="assets/images/before_after_2.jpg" width="700">

<br><br>

<img src="assets/images/before_after_3.jpg" width="700">

<br><br>

<img src="assets/images/before_after_4.jpg" width="700">

<br><br>

<img src="assets/images/before_after_5.jpg" width="700">

<br><br>

<img src="assets/images/before_after_6.jpg" width="700">

<br><br>

<img src="assets/images/before_after_7.jpg" width="700">

</p>

Each image shows a side-by-side comparison between the original dental appearance and the AI-generated prediction.

---


#  Research Motivation

Visualizing treatment outcomes before dental procedures can significantly improve communication between dentists and patients.

DentalVision AI was developed to investigate the use of modern Generative AI techniques for realistic dental simulation by combining:

- Computer Vision
- Image-to-Image Translation
- Generative Diffusion Models
- Facial Restoration
- Deep Learning

This research aims to provide an intelligent assistant capable of producing visually convincing treatment predictions while maintaining facial consistency.

---

#  Installation

##  Clone the Repository

```bash
git clone https://github.com/nidalsaleh081123/DentalVision-AI.git

cd DentalVision-AI
```

---

##  Install Dependencies

Install all required Python packages.

```bash
pip install -r requirements.txt
```

---

## Open the Notebook

Open the notebook located in:

```text
notebook/main.ipynb
```

The project was developed and tested using **Google Colab** with GPU acceleration.

---

# Running on Google Colab

The notebook automatically performs the following steps:

- Install required Python packages
- Clone external repositories
- Mount Google Drive
- Load pretrained AI models
- Initialize FastAPI
- Create a public ngrok URL
- Launch the prediction server

Simply execute the notebook cells sequentially.

---

#  Usage

The complete workflow is illustrated below.

```text
Upload Image
      │
      ▼
Face Detection
      │
      ▼
Mouth Extraction
      │
      ▼
Image Preprocessing
      │
      ▼
Pix2Pix Prediction
      │
      ▼
Stable Diffusion + LoRA
      │
      ▼
CodeFormer Restoration
      │
      ▼
Generate Final Result
```

---

## Prediction Steps

1. Upload a facial image.

2. Detect facial landmarks using MediaPipe.

3. Automatically extract the mouth region.

4. Generate an initial dental prediction using Pix2Pix.

5. Refine the generated image using Stable Diffusion with LoRA.

6. Restore image quality using CodeFormer and GFPGAN.

7. Return the enhanced final prediction.

---

# 🌐 REST API

The project provides a FastAPI backend for serving predictions.

Example endpoint:

```http
POST /predict
```

### Request

Upload a facial image.

### Response

- Generated dental prediction
- Enhanced image
- Processed result

---

#  Included Models

The pretrained models are not included in this repository because of their large size.

Researchers and collaborators can request access by contacting:

**Email:** nidalsaleh081123@gmail.com

```

The models are automatically loaded by the notebook during execution.

---

#  Development Environment

| Component | Value |
|-----------|-------|
| Python | 3.x |
| Platform | Google Colab |
| Framework | PyTorch |
| API | FastAPI |
| GPU | CUDA Compatible |

---

#  Main Libraries

The project relies on several modern AI libraries, including:

- PyTorch
- OpenCV
- MediaPipe
- Diffusers
- Transformers
- Accelerate
- PEFT
- CodeFormer
- GFPGAN
- LPIPS
- FastAPI
- xFormers

All required dependencies are listed in:

```text
requirements.txt
```

---

#  Project Scope

DentalVision AI focuses on research in AI-assisted dental treatment visualization.

The current implementation demonstrates how multiple deep learning models can be integrated into a single pipeline capable of producing realistic post-treatment simulations from facial images.

The project is intended for research, educational purposes, and future clinical decision-support applications.

---

#  Current Limitations

Although DentalVision AI produces promising results, there are still several limitations that should be considered.

- The system is optimized for frontal facial images.
- Image quality directly affects prediction accuracy.
- Extreme facial poses or heavy occlusions may reduce performance.
- The current implementation focuses on visual simulation rather than clinical diagnosis.
- Additional validation on larger and more diverse datasets is recommended.

---

#  Future Work

Several improvements are planned for future versions of DentalVision AI.

- Support additional dental treatment scenarios.
- Improve prediction quality using larger datasets.
- Develop a dedicated web application.
- Build a mobile application.
- Optimize inference speed.
- Expand support for multilingual interfaces.
- Investigate 3D dental reconstruction.
- Integrate CAD/CAM workflows.
- Conduct clinical evaluation with dental professionals.

---

#  Contributing

Contributions are welcome and greatly appreciated.

If you would like to improve the project:

1. Fork the repository.
2. Create a new feature branch.

```bash
git checkout -b feature/your-feature
```

3. Commit your changes.

```bash
git commit -m "Add new feature"
```

4. Push your branch.

```bash
git push origin feature/your-feature
```

5. Open a Pull Request.

Please ensure that your code follows good coding practices and includes appropriate documentation.

---

#  License

This project is distributed under the **MIT License**.

See the `LICENSE` file for more information.

---

#  Support

If you found this project useful, please consider giving it a **⭐ Star** on GitHub.

Your support motivates further development and helps the project reach more researchers and developers.

---

#  Contact

**Nidal Saleh**

AI Engineer | Computer Vision & Generative AI

 **Email**

nidalsaleh081123@gmail.com

 **LinkedIn**

https://www.linkedin.com/in/nidalsaleh081123

 **GitHub**

https://github.com/nidalsaleh081123
---

#  Acknowledgments

This project was made possible thanks to several outstanding open-source projects and communities.



<div align="center">

##  DentalVision AI

### AI-Powered Dental Treatment Simulation

**Computer Vision • Deep Learning • Generative AI**

 If you like this project, don't forget to leave a star!

Made with love by **Nidal Saleh**

</div>