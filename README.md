# Image Captioning Project

## Code Execution Steps
1. We have used the Flickr30k dataset for training, so it is important that this dataset is present in executing the project code. The dataset is available on Kaggle in the [Link](https://www.kaggle.com/datasets/hsankesara/flickr-image-dataset). Upon downloading the dataset place the dataset within the same direcory as the code files and make sure the folder will be named as `data`. Upon extracting the code files and data the folder structure should look like -
```
.
├── data
│   ├── flickr30k_images
│   └── results.csv
├── exp-baseline-12-layesr.ipynb
├── exp-basline.ipynb
├── exp-effb0.ipynb
├── exp-effb1.ipynb
├── exp-effb2.ipynb
├── exp-effb3.ipynb
├── exp-inc-v3.ipynb
├── exp-inc-v4.ipynb
├── exp-long-seq-baseline.ipynb
├── exp-long-seq-resnet34.ipynb
├── exp-small-vocab-12-layers.ipynb
├── exp-small-vocab-baseline.ipynb
├── exp-small-vocab-freq-filter.ipynb
├── exp-swin.ipynb
├── exp-vit.ipynb
├── final-model.ipynb
├── README.md
└── requirements.txt
```

2. To run the program first make sure that the required packages are installed. The required packages are present in the file `requirements.txt`. To install the packages run the command - `pip3 install -r requirements.txt`.

3. Upon installing the packages to run these files as they are present in Jupyter Notebook format you either use Jupyter Lab or Jupyter Notebook environment to execute the code. In the `requirements.txt` file we have mentioned the `jupyterlab` package, so I would recommend to run these notebooks in a Jupyter Lab environment. So to run the Jupyter Lab run command - `jupyter lab`

4. You can run the cells and after the model training is complete you should see the resulting weights file (`.pth`) and execution runs generated captions



# Image Generation for Captions

## Code Execution Steps

1. Download the dataset from Kaggle which is available under the [link](https://www.kaggle.com/datasets/jessicali9530/celeba-dataset/data). And make sure that this folder will be present in the folder `data`. Another file that is required for the model training is the labels / annotations file, which is present can be downloaded from [link](https://drive.google.com/file/d/1wAAZwDsHKhotxFkOYJAI57Z-LHxkiyBA/view?usp=drive_link). Place the annotations file in the `data` folder as well. So upon completing downlaod and code extraction the folder structure should look like -
```
.
├── data
│   ├── img_align_celeba
│   └── text_labels.json
├── CLIP.ipynb
├── UNet.ipynb
└── VAE.ipynb
```

2. Now once this step is complete the required packages must be installed. The required packages for the project are available in the `requirements.txt` file. So to install these packages run the command - `pip3 install -r requirements.txt`.

3. Upon completing the installtion an additional package must be installed the `clip` package. This can only be downloaded from the OpenAI GitHub repository so run the command - `pip3 install git+https://github.com/openai/CLIP.git`

4. Now all the necessary packages will be installed and we can execute the code. First run the `CLIP.ipynb` notebook to run obtain the CLIP model weights.

5. Now run the `VAE.ipynb` notebook and which also generate weights for the LDM model.

6. And finally in the `LDM.ipynb` file the weights generated will be used to run the entire model. So in the model code we have adjusted such that the model will load the weights obtained. And upon execution of this file the complete model should be trained.












---

# Image Captioning and Text-to-Image Generation

A comprehensive computer vision project implementing bidirectional image-text generation using state-of-the-art deep learning architectures. This project demonstrates both **Image Captioning** (generating natural language descriptions from images) and **Text-to-Image Generation** (synthesizing images from textual descriptions).

---

## 🎯 Overview

This project explores the intersection of Computer Vision (CV) and Natural Language Processing (NLP) through two complementary tasks:

### **Project 1: Image Captioning**
Automatically generates descriptive captions for images using advanced encoder-decoder architectures with attention mechanisms.

### **Project 2: Text-to-Image Generation**
Synthesizes high-quality images from textual descriptions using Stable Diffusion and CLIP embeddings.

Both projects utilize the **Flickr30k dataset** containing 31,783 images with five human-written captions each, providing rich training data for multimodal learning.

---

## ✨ Project Highlights

### Image Captioning
- **Multiple Feature Extractors Tested**: EfficientNet (B0-B3), Inception (v2-v4), ResNet-34, Vision Transformers (ViT), and Swin Transformers
- **Advanced Caption Generation**: Comparison of LSTM, GRU, and Transformer-based decoders
- **Soft Attention Mechanism**: Dynamic focus on relevant image regions during caption generation
- **Comprehensive Optimization**: Vocabulary size tuning (15,000 → 5,466 → 3,894 words), sequence length adjustment (15 → 35 tokens)
- **Best Performance**: BLEU score of **0.309** using ResNet-34 encoder + Transformer decoder
- **Contextual Understanding**: Successfully captures object relationships, actions, and scene descriptions

### Text-to-Image Generation
- **Stable Diffusion Integration**: Latent diffusion process for high-quality image synthesis
- **CLIP Embeddings**: Semantic alignment between text and generated images
- **Forward/Reverse Diffusion**: Iterative denoising process for image reconstruction
- **Diverse Outputs**: Generates varied images from simple to complex prompts
- **Evaluation Metrics**: Inception Score (IS), Fréchet Inception Distance (FID), and CLIP Similarity Score
- **Fine-tuning**: Model adapted to Flickr30k dataset for improved semantic alignment

---

## 🏗️ Architecture

### Image Captioning Pipeline

```
Input Image → Feature Extraction (ResNet-34) → Transformer Decoder → Generated Caption
                                                      ↑
                                              Attention Mechanism
```

**Key Components:**
1. **Encoder (ResNet-34)**
   - Removes fully connected and pooling layers
   - Extracts spatial and semantic features
   - Normalized using ImageNet parameters (mean: [0.485, 0.456, 0.406], std: [0.229, 0.224, 0.225])

2. **Transformer Decoder**
   - Multi-head attention mechanism
   - Positional embeddings for sequence understanding
   - Parallel processing for efficiency
   - Superior long-term dependency handling

3. **Attention Mechanism**
   - Soft attention weights for image regions
   - Dynamic focus adjustment per word generation
   - Combines encoder output with decoder state

### Text-to-Image Generation Pipeline

```
Text Prompt → CLIP Encoder → Text Embeddings → Stable Diffusion → Generated Image
                                                      ↓
                                          Latent Space Diffusion
                                          (Forward + Reverse)
```

**Key Components:**
1. **CLIP Encoder**
   - Processes text prompts into high-dimensional embeddings
   - Provides semantic guidance for image synthesis

2. **Stable Diffusion**
   - Latent representation processing
   - Gaussian noise addition (forward diffusion)
   - Iterative denoising (reverse diffusion)
   - Time embeddings for diffusion step control

3. **VAE (Variational Autoencoder)**
   - Efficient latent space representation
   - High-resolution output generation

---

## 📊 Datasets

### Flickr30k Dataset
- **Size**: 31,783 images
- **Annotations**: 5 human-written captions per image
- **Content**: Diverse objects, actions, and scenes
- **Source**: [Kaggle - Flickr30k](https://www.kaggle.com/datasets/hsankesara/flickr-image-dataset)

### CelebA Dataset (for Text-to-Image)
- **Size**: Large-scale celebrity faces dataset
- **Annotations**: Custom text labels for attributes
- **Source**: [Kaggle - CelebA](https://www.kaggle.com/datasets/jessicali9530/celeba-dataset/data)
- **Labels**: [Google Drive - text_labels.json](https://drive.google.com/file/d/1wAAZwDsHKhotxFkOYJAI57Z-LHxkiyBA/view?usp=drive_link)

---

**Key Dependencies:**
- PyTorch (with CUDA support)
- torchvision
- transformers
- spacy
- PIL (Pillow)
- numpy, pandas
- matplotlib, seaborn
- jupyterlab


---

## 🔬 Experiments

### Image Captioning Experiments

#### Feature Extraction Comparison
| Model | Feature Dimensions | Performance | Computational Cost |
|-------|-------------------|-------------|-------------------|
| **ResNet-34**  | Moderate | **Best Balance** | Medium |
| EfficientNet B0-B3 | Large (requires 1×1 CNN) | High | High Memory |
| Inception v2-v4 | Large (requires 1×1 CNN) | High | High Memory |
| ViT | (197, 768) | Good | Very High |
| Swin Transformer | (7×7×768) | Slight improvement | Very High |

#### Caption Generation Architecture Comparison
| Model | Training Speed | Long Dependencies | BLEU Score |
|-------|---------------|------------------|------------|
| LSTM | Slow | Poor | ~0.20 |
| GRU | Slow | Poor | ~0.20 |
| **Transformer**  | **Fast (Parallel)** | **Excellent** | **0.309** |

#### Vocabulary Size Impact
- **15,000 words**: Complex, high memory, best coverage
- **5,466 words** (freq ≥5): Balanced performance 
- **3,894 words** (freq ≥10): Efficient but performance drop

#### Sequence Length Optimization
- **15 tokens**: Limited context, higher loss
- **25 tokens**: Improved dependencies
- **35 tokens** : **Loss reduced by 50%**, best results

### Text-to-Image Experiments

#### Prompt Complexity Testing
- **Simple Prompts**: "A red apple on a table" → High accuracy
- **Complex Prompts**: "A group of people playing soccer in a park" → Good semantic alignment
- **Attribute Combinations**: "Young woman wearing glasses smiling" → Diverse, coherent outputs

#### Optimization Experiments
- Diffusion steps tuning (50-1000 steps)
- CLIP embedding weight adjustment
- Text conditioning strength variation
- Latent space dimension optimization

---

## 📈 Results

### Image Captioning Results

#### Quantitative Performance
- **Final BLEU Score**: **0.309**
- **Intermediate BLEU**: ~0.20 (baseline models)
- **Loss Reduction**: 50% improvement with sequence length = 35

#### Qualitative Examples

**Accurate Common Scenarios:**
- Input: [Image of dog jumping over hurdle]
- **Generated**: "A brown dog jumps over a hurdle."

- Input: [Image of man on grassy field]
- **Generated**: "A man in a red shirt is standing on a grassy hill."

**Contextual Understanding:**
- Input: [Couple near fountain]
- **Generated**: "A man and a woman are sitting in a fountain."

**Long Sequence Improvement:**
- **Before** (15 tokens): "A brown dog is running."
- **After** (35 tokens): "A brown dog is running through a field chasing a ball."

#### Limitations
- Rare objects occasionally replaced with `<oov>` token
- Limited performance on underrepresented concepts
- Minor errors in complex multi-object scenes

### Text-to-Image Generation Results

#### Evaluation Metrics
- **Inception Score (IS)**: Measures quality and diversity
- **Fréchet Inception Distance (FID)**: Assesses distribution similarity
- **CLIP Similarity Score**: Evaluates text-image semantic alignment

#### Qualitative Performance
 **Strengths:**
- Accurate gender, age, and accessory representation
- Strong semantic alignment (e.g., "smiling", "wearing glasses")
- High diversity within prompt categories
- Coherent facial structures and features


#### Sample Outputs
The model successfully generates:
- Various facial expressions (smiling, neutral)
- Different accessories (glasses, hats)
- Age variations (young, elderly)
- Gender-specific features
- Diverse hairstyles and facial structures

---

## 🎓 Technical Details

### Image Captioning Preprocessing

**Image Normalization:**
```python
mean = [0.485, 0.456, 0.406]
std = [0.229, 0.224, 0.225]
image_size = 256 × 256
```

**Caption Tokenization:**
- Library: SpaCy
- Special tokens: `<start>`, `<end>`, `<pad>`, `<oov>`
- Rare word threshold: 5 occurrences
- Lowercase conversion
- Character cleaning

### Attention Mechanism Details

The soft attention mechanism computes weights α for each image region:

1. Combines encoder output with decoder hidden state
2. Calculates importance weights for spatial regions
3. Dynamically adjusts focus per word generation
4. Enables contextually grounded captions

### Diffusion Process

**Forward Diffusion:**
- Progressively adds Gaussian noise
- Degrades image representation over time steps
- Creates noisy latent representation

**Reverse Diffusion:**
- Iteratively removes noise
- Reconstructs image from latent space
- Guided by CLIP text embeddings
- Produces final high-resolution output

---

## 🔮 Future Improvements

### Image Captioning
- Incorporate larger datasets (COCO, Visual Genome)
- Implement beam search for caption generation
- Add reinforcement learning for caption optimization
- Fine-tune ViT/Swin models with more computational resources
- Explore cross-attention between multiple image regions

### Text-to-Image Generation
- Expand dataset diversity for rare concepts
- Optimize training efficiency with mixed precision
- Implement conditional generation controls (style, color)
- Add multi-resolution synthesis
- Enhance handling of complex compositional prompts

---

