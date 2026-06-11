# Google Colab Commands for STL-10 DCGAN

Use these commands in Google Colab.

## 1. Enable GPU

Runtime -> Change runtime type -> Hardware accelerator -> GPU

## 2. Check GPU

```python
import torch
print("CUDA available:", torch.cuda.is_available())
print("Device:", torch.device("cuda" if torch.cuda.is_available() else "cpu"))
```

## 3. Clone Repository

```bash
git clone https://github.com/your-username/stl10-dcgan-github.git
cd stl10-dcgan-github
```

## 4. Install Requirements

```bash
pip install -r requirements.txt
```

## 5. Train Model

```bash
python main.py --epochs 50 --batch_size 64
```

For quick testing:

```bash
python main.py --epochs 5 --batch_size 64
```

## 6. Display Generated Image

```python
from IPython.display import Image, display
display(Image("outputs/epoch_1.png"))
```

## 7. Save Results to Google Drive

```python
from google.colab import drive
drive.mount('/content/drive')
```

```bash
cp -r outputs /content/drive/MyDrive/stl10-dcgan-outputs
cp -r checkpoints /content/drive/MyDrive/stl10-dcgan-checkpoints
```
