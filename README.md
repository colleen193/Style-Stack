# Style Stack

An AI-powered virtual closet application featuring automated clothing classification, dominant color detection, digital wardrobe management, and mannequin-based virtual try-on.

Style Stack explores how computer vision, machine learning, and generative AI can improve wardrobe organization and outfit visualization through an interactive application.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/colleen193/Style-Stack/blob/main/Style_Stack_v2_Final.ipynb)

[View the Application Notebook](./Style_Stack_v2_Final.ipynb)

## Features

- **Upload Clothing:** Upload clothing images and automatically predict their clothing category and dominant color.
- **My Closet:** View and filter saved clothing by category or color.
- **Manage Clothing:** Edit clothing information and delete existing clothing items.
- **Outfits:** Generate, visualize, save, and manage virtual outfits on a mannequin.
- **Manual Prediction Correction:** Correct automatic predictions or manually select Multicolor.
- **Persistent Storage:** Save clothing images, outfit previews, and inventory records in Google Drive.
- **Password Protection:** Protect access to the running application with a temporary password.

## Technologies and Models

| Technology | Purpose |
|---|---|
| Python | Application development |
| Google Colab | Development and execution environment |
| Gradio | Interactive user interface |
| CLIP ViT-B/32 | Zero-shot clothing classification |
| U²-Net | Clothing background removal |
| OpenCV | Custom HSV-based color detection |
| Pillow | Image preparation and accessory placement |
| FASHN VTON v1.5 | AI-powered virtual try-on |
| Hugging Face | Pretrained model access and hosted inference |
| Google Drive | Persistent clothing and outfit storage |

## Computer Vision Methodology

### Clothing Classification

Style Stack uses the pretrained CLIP ViT-B/32 model for zero-shot clothing classification. Uploaded images are compared against 14 clothing descriptions, and the highest-ranking prediction is mapped to one of four main clothing categories:

- Tops
- Bottoms
- Shoes
- Accessories

Users can review and manually correct classification results before saving clothing items.

### Color Detection

A custom dominant color detection algorithm was developed through multiple iterations involving:

- Center-region HSV analysis
- GrabCut segmentation
- K-means clustering
- CLIP-based color classification
- Alternative image regions
- Neural background removal

After evaluating ISNet and U²-Net for background removal, U²-Net was selected for the final implementation.

Version 6.1 combines U²-Net foreground extraction with OpenCV HSV thresholding to classify clothing into 10 dominant color categories. Multicolor is available as a manual selection.

The final algorithm uses foreground pixel percentages to distinguish colorful garments from neutral colors while reducing interference from the surrounding background.

### Virtual Try-On

Virtual try-on development involved evaluating traditional image overlays, CatVTON, and FASHN VTON v1.5.

FASHN was selected following visual comparisons of generated outfits. Although originally designed for human-based virtual try-on, the model was adapted to generate outfits on a mannequin.

Outfit generation follows a sequential process:

1. Prepare the selected clothing images using background removal, cropping, and resizing.
2. Generate the selected top on the mannequin using FASHN.
3. Use the resulting image as input to generate the selected bottom.
4. Optionally add a hat using Pillow.
5. Display the completed outfit and allow the user to save it.

The portfolio version includes a prepared mannequin image created for Style Stack, which is automatically downloaded from the repository during application setup.

## Experimental Results

### Clothing Classification

CLIP correctly classified all 80 images in a selected evaluation dataset containing 20 images per clothing category.

| Evaluation Images | Correct Predictions | Accuracy |
|---:|---:|---:|
| 80 | 80 | 100% |

### Color Detection

Color detection algorithms were developed and evaluated using 300 images across three datasets.

| Evaluation Dataset | Images | Version 6 | Version 6.1 |
|---|---:|---:|---:|
| Original evaluation dataset | 80 | 71.25% | 71.25% |
| Standalone tuning dataset | 20 | 70% | 85% |
| Additional evaluation dataset | 200 | 63.5% | 64.5% |

Version 6.1 improved the distinction between blue and purple garments using hue and saturation thresholds and introduced an additional range for dark olive-green clothing.

The final algorithm achieved a one-percentage-point improvement over Version 6 on the additional 200-image dataset.

These results reflect the selected project datasets and experimental conditions rather than guaranteed performance across all clothing images. The standalone tuning dataset was used during development and does not represent an independent evaluation.

## Getting Started

### Running in Google Colab

1. Select the **Open in Colab** badge at the top of this README.
2. Select **Runtime → Run all**.
3. Authorize access to Google Drive when prompted.
4. Allow the notebook to install dependencies, load models, and initialize the required folders.
5. Set a temporary application password containing at least 12 characters.
6. Open the generated Gradio link.
7. Sign in using the username `style` and your chosen password.

The application automatically creates the required folders and CSV files under `MyDrive/Style_Stack_Project/`. Existing clothing and outfit records are preserved.

To use a separate wardrobe, change the `project_folder` variable in Section 2 of the notebook.

### Generating Virtual Outfits

1. Upload and save a top and a bottom.
2. Open the **Outfits** tab.
3. Select **Refresh Clothing Choices**.
4. Select the desired clothing items.
5. Click **Generate My Look**.
6. Enter an outfit name and select **Save My Look**.

An optional hat can be added by saving a clothing item under Accessories with "hat" in its name.

The prepared mannequin is automatically downloaded during setup. Users do not need to provide their own mannequin image.

### Optional Hugging Face Authentication

Style Stack attempts to access the public FASHN service without requiring authentication.

Users may optionally add a Hugging Face access token to Google Colab Secrets under the name `HF_TOKEN` for increased usage quotas and improved queue priority.

Access tokens should never be included directly in the notebook or repository.

Virtual outfit generation is subject to the availability and usage limits of the externally hosted FASHN service. Clothing classification, color detection, and closet management remain available independently.

## Repository Structure

```text
Style-Stack/
├── README.md
├── .gitignore
├── Style_Stack_v2_Final.ipynb
└── assets/
    └── prepared_avatar_portfolio.png
```

## Privacy and Data Storage

Clothing images, inventory records, and saved outfits are stored in the user's own Google Drive.

The repository contains the prepared Style Stack mannequin but excludes personal clothing photographs, saved outfits, wardrobe records, private credentials, and evaluation images.

Virtual outfit generation sends selected garment images, the mannequin, and intermediate outfit previews to the externally hosted FASHN service.

Users should keep their temporary Gradio link and password private and disconnect the Colab runtime when finished.

Style Stack is designed as a single-user prototype rather than a production multi-user application.

## Limitations

- Lighting, shadows, patterns, and background removal can affect color detection accuracy.
- Similar colors can be difficult to distinguish using fixed HSV thresholds.
- Automatic multicolor detection is not implemented in the final application.
- Virtual outfit generation depends on hosted model availability and GPU usage limits.
- Optional hat placement uses fixed image proportions, which may affect alignment.
- Shoes can be stored in the digital closet but are not currently supported by mannequin-based outfit generation.
- Virtual try-on previews illustrate clothing combinations and do not establish physical fit or garment sizing.

## Future Improvements

- Improve color detection across varying lighting conditions.
- Expand and diversify evaluation datasets.
- Develop more reliable automatic multicolor detection.
- Expand virtual try-on support to additional clothing categories.
- Improve accessory placement and alignment.
- Introduce customizable mannequin options.
- Reduce dependence on externally hosted inference services.

## Author & Acknowledgments

**Colleen Moore — Project Developer**

Led the research, design, development, implementation, and testing of Style Stack, including computer vision algorithms, model integration, experimental evaluation, virtual try-on functionality, and user interface development.

Originally developed as a computer vision course project at Texas State University and subsequently refined for public release as a personal portfolio project.

**Acknowledgment:** Bianca Borrego assisted with initial project planning, final documentation, and the academic presentation.

## References and Resources

- [OpenAI CLIP ViT-B/32](https://huggingface.co/openai/clip-vit-base-patch32)
- [U²-Net](https://github.com/xuebinqin/U-2-Net)
- [rembg Background Removal](https://github.com/danielgatis/rembg)
- [OpenCV HSV Thresholding](https://docs.opencv.org/4.x/da/d97/tutorial_threshold_inRange.html)
- [FASHN VTON v1.5 Model]([https://huggingface.co/fashn-ai/fashn-vton-1.5])
- [FASHN Virtual Try-On Space](https://huggingface.co/spaces/fashn-ai/fashn-vton-1.5)
- [CatVTON Research Paper](https://arxiv.org/abs/2407.15886)
- [Fashion Product Images Dataset](https://huggingface.co/datasets/hgjun/fashion-product-images-small)
- [Gradio](https://www.gradio.app/)
- [Pillow](https://python-pillow.org/)
