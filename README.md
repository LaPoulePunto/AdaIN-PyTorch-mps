# AdaIN Style Transfer Project

## Configuration
To configure the project and install dependencies, use UV:

```bash
uv sync
```

## Source
This project implements the method described in the paper:  
**[Arbitrary Style Transfer in Real-time with Adaptive Instance Normalization](https://arxiv.org/pdf/1703.06868)**

## Training Details
The model was trained using the following datasets, but you can use any dataset you want :
- **Content Images**: [COCO dataset](https://cocodataset.org/) (Common Objects in Context).
- **Style Images**: [WikiArt dataset](https://www.wikiart.org/) (sourced from Kaggle or similar).

### Directory Structure for Training
If you wish to train the model, ensure your data is organized as follows (using the standard `torchvision.datasets.ImageFolder` structure):

```
.
├── content_images/
│   └── coco/            <-- Place COCO images here
├── style_images/
│   └── wikiart/
│       └── images/      <-- Place WikiArt images here
├── modele.ipynb
└── ...
```
