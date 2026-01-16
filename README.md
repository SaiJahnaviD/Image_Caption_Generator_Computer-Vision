# Image Generation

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