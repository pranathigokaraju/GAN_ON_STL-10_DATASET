# STL-10 DCGAN Image Generation using Google Colab

This project implements a **Deep Convolutional Generative Adversarial Network (DCGAN)** using the **STL-10 dataset** in PyTorch.

The project was developed and run in **Google Colab**, which provides free access to GPU runtime for faster training.

The model learns to generate 64x64 RGB images similar to objects in the STL-10 dataset.

## Dataset

This project uses the **STL-10 dataset**, which contains color images from 10 object classes:

- Airplane
- Bird
- Car
- Cat
- Deer
- Dog
- Horse
- Monkey
- Ship
- Truck

Original STL-10 images are 96x96 RGB images. In this project, they are resized and center-cropped to 64x64.

## Project Structure

```text
stl10-dcgan-github/
│
├── main.py              # Main training script
├── requirements.txt     # Required Python libraries
├── README.md            # Project documentation
├── .gitignore           # Files/folders ignored by Git
└── LICENSE              # MIT License
```

After training, these folders will be created automatically:

```text
outputs/                 # Generated sample images
checkpoints/             # Saved Generator and Discriminator models
data/                    # Downloaded STL-10 dataset
```

## What is GAN?

A **GAN**, or **Generative Adversarial Network**, has two neural networks:

### 1. Generator

The Generator takes random noise and creates fake images.

### 2. Discriminator

The Discriminator receives real and fake images and tries to classify them correctly.

The Generator tries to fool the Discriminator, while the Discriminator tries to detect fake images. This competition helps the Generator produce better images over time.

## Model Architecture

This project uses a **DCGAN** architecture.

### Generator

The Generator uses transposed convolution layers to upsample random noise into an image.

Input shape:

```text
(batch_size, 100, 1, 1)
```

Output shape:

```text
(batch_size, 3, 64, 64)
```

### Discriminator

The Discriminator uses convolution layers to classify whether an image is real or fake.

Input shape:

```text
(batch_size, 3, 64, 64)
```

Output shape:

```text
(batch_size, 1)
```

## Running in Google Colab

This project was executed in **Google Colab**.

### Step 1: Open Google Colab

Go to Google Colab and create a new notebook.

### Step 2: Enable GPU

In Colab, go to:

```text
Runtime -> Change runtime type -> Hardware accelerator -> GPU -> Save
```

### Step 3: Check GPU Availability

Run this cell:

```python
import torch

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
print("Using device:", device)
```

If GPU is enabled, the output should show:

```text
Using device: cuda
```

### Step 4: Upload Project Files

You can upload the project folder or clone the GitHub repository inside Colab.

Using GitHub:

```bash
git clone https://github.com/your-username/stl10-dcgan-github.git
cd stl10-dcgan-github
```

Or upload `main.py` manually using the Colab file upload option.

### Step 5: Install Requirements

Run:

```bash
pip install -r requirements.txt
```

In many Colab environments, PyTorch and Torchvision are already installed. If they are already available, this step may finish quickly.

### Step 6: Train the Model

Run:

```bash
python main.py --epochs 50 --batch_size 64
```

For a faster test run, use fewer epochs:

```bash
python main.py --epochs 5 --batch_size 64
```

### Step 7: View Generated Images

Generated images are saved in:

```text
outputs/
```

In Colab, you can display a generated image using:

```python
from IPython.display import Image, display

display(Image("outputs/epoch_1.png"))
```

### Step 8: Save Results to Google Drive

To save generated images and checkpoints permanently, mount Google Drive:

```python
from google.colab import drive
drive.mount('/content/drive')
```

Then copy the output folders:

```bash
cp -r outputs /content/drive/MyDrive/stl10-dcgan-outputs
cp -r checkpoints /content/drive/MyDrive/stl10-dcgan-checkpoints
```

Without saving to Google Drive, Colab files may be deleted when the runtime disconnects.

## Installation

Clone this repository:

```bash
git clone https://github.com/your-username/stl10-dcgan-github.git
cd stl10-dcgan-github
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment.

For Windows:

```bash
venv\Scripts\activate
```

For macOS/Linux:

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Training

Run the training script:

```bash
python main.py
```

For Google Colab, you can also run:

```bash
python main.py --epochs 50 --batch_size 64
```

The STL-10 dataset will be downloaded automatically.

## Custom Training Options

You can change the number of epochs:

```bash
python main.py --epochs 100
```

Change batch size:

```bash
python main.py --batch_size 32
```

Train on CPU only:

```bash
python main.py --cpu
```

Change output folder:

```bash
python main.py --output_dir generated_images
```

Example with multiple options:

```bash
python main.py --epochs 100 --batch_size 64 --learning_rate 0.0002
```

## Output

Generated images are saved in:

```text
outputs/
```

Example:

```text
outputs/epoch_1.png
outputs/epoch_2.png
outputs/epoch_3.png
```

Model checkpoints are saved in:

```text
checkpoints/
```

Example:

```text
checkpoints/generator_epoch_10.pth
checkpoints/discriminator_epoch_10.pth
```

## Requirements

Main libraries used:

- Python 3.8+
- PyTorch
- Torchvision
- Pillow
- NumPy
- Matplotlib

Install all requirements using:

```bash
pip install -r requirements.txt
```

## Results

At early epochs, generated images may look like random noise.

After more training, the Generator should start producing colorful object-like images.

For better results:

- Train for more epochs
- Use GPU if available
- Use a larger batch size if memory allows
- Tune learning rate carefully

## Notes

This project is suitable for running in **Google Colab**. Using GPU runtime is recommended because GAN training on CPU can be slow.

This is an **unconditional GAN**, which means it does not generate a specific class such as only dogs or only cars.

It learns the general image distribution of the STL-10 dataset.

## License

This project is licensed under the MIT License.
