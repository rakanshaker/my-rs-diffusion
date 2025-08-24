# Rolling Shutter Correction with RS-Diffusion

This project is a modified and ready-to-use version of the RS-Diffusion model for correcting rolling shutter distortion in images and videos.

This package includes helper scripts to automate the entire pipeline, from data preparation to training and inference.

## Part 1: Initial Setup

This section covers the one-time setup to get your environment ready.

### Step 1: Install Prerequisites

Before you begin, you need to install some essential software.

1.  **Python 3.11:** Download and install Python 3.11 (64-bit) from the [official website](https://www.python.org/downloads/windows/). **IMPORTANT:** During installation, make sure to check the box that says **"Add python.exe to PATH"**.
2.  **Git:** Download and install Git for Windows from the [official website](https://git-scm.com/download/win). Use the default options during installation.
3.  **Git LFS (Large File Storage):** After installing Git, open a new terminal (PowerShell or Command Prompt) and run this command once to install the LFS extension:
    ```bash
    git lfs install
    ```

### Step 2: Set Up the Python Environment

Now we will create a dedicated virtual environment for this project.

1.  Unzip the project folder you received.
2.  Open a terminal and navigate into the project folder:
    ```bash
    cd path/to/RS-Diffusion
    ```
3.  Create the virtual environment (this uses the Python 3.11 you just installed):
    ```bash
    py -3.11 -m venv venv
    ```
4.  Activate the environment. You must do this every time you open a new terminal to work on this project.
    ```bash
    .\venv\Scripts\activate
    ```
    Your terminal prompt should now start with `(venv)`.

### Step 3: Install Required Libraries (for GPU)

This project is configured to train on a compatible NVIDIA GPU.

1.  **Install PyTorch:** First, we install the most important library with a direct command. This version is for CUDA 11.8, which is broadly compatible with most NVIDIA cards (10-series and newer).
    ```bash
    pip install --no-cache-dir torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
    ```
2.  **Verify GPU Access:** After installation, run this command. The output **must be `True`**.
    ```bash
    python -c "import torch; print(torch.cuda.is_available())"
    ```
    If it's `False`, something went wrong. Make sure you have the latest NVIDIA drivers installed.
3.  **Install Remaining Libraries:** Now, install all the other required packages using the `requirements.txt` file.
    ```bash
    pip install -r requirements.txt
    ```

**You are now fully set up and ready to train or use the model!**

---

## Part 2: Training Your Own Model

Follow these steps to download the official dataset and train a new `.pt` model file from scratch.

### Step 1: Download the Dataset

The official training data is hosted on Hugging Face and must be downloaded using Git.

1.  In your terminal (from the main project folder), run the `git clone` command. This will download the entire dataset (this will take a long time and requires a lot of disk space).
    ```bash
    git clone https://huggingface.co/datasets/Yzl-code/RS-Diffusion
    ```
    This will create a new folder `RS-Diffusion` inside your project, containing the training data.

### Step 2: Start the Training

Everything is pre-configured. You just need to run the training script.

1.  Make sure your `(venv)` is activated.
2.  Run the training command:
    ```bash
    python train_RS_real.py --config config/train_official_data_config.yaml
    ```
    Training will now begin. This is a very long process that can take many hours or days. It will save checkpoint files (`model-1.pt`, `model-2.pt`, etc.) every 5,000 steps into a new folder named `my_trained_models`. You can stop the training at any time with `Ctrl+C`, and it will automatically save a final checkpoint.

---

## Part 3: Using a Pre-Trained Model

Once you have a `.pt` model file (either the original `RS_Real.pt` or one you trained), you can use these helper scripts to fix your own images or videos.

**Make sure the `.pt` file you want to use is inside the `checkpoint` folder.**

### To Fix a Single Image:

Use the `image_fixer.py` script. The model was trained on 256x256 images, so `--model_size 256` will give the best quality.

```bash
python image_fixer.py --input_path "path/to/your/image.jpg" --output_path "path/for/your/fixed_image.png" --model_size 256
```

### To Fix a Video:

Use the `video_fixer.py` script. For best results, save the output as an `.mp4`.

```bash
python video_fixer.py --video_path "path/to/your/video.mov" --output_path "path/for/your/fixed_video.mp4" --model_size 256
```

That's it!````

---
