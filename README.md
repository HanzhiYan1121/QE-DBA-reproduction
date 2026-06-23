# QE-DBA (Query-Efficient Bayesian Optimization Decision Based Adversarial Attacks) ✏️

### Here is a brief introduction of what this project is about:
* QE-DBA is - Query-Efficient Decision-Based Adversarial Attacks via Bayesian Optimization.
* Whenever Adversarial examples are concerned, the goal is to always minimize the distance between the original image and the perturbated image, subject to the constraint that we use the same model on both images.
* So in this project we are aiming to do so by using Bayesian Optimization.
* The result should be categorising the two images, different from each other, even if they look alike to the human eye.


## Now getting back to the project implementation-

### ⚙️ Setup

**Step 1: Create an isolated Python environment:**

The supported baseline is CPython 3.10 on Linux x86_64. On Ubuntu/Debian,
install the environment and build prerequisites first (the `noise` package
contains a small C extension):

```bash
sudo apt-get install python3.10-venv python3.10-dev build-essential
```

Create the environment from the repository root and install the direct,
reproducible dependencies:

```
python3.10 -m venv .venv
source .venv/bin/activate
python -m pip install pip==25.1.1 setuptools==80.9.0 wheel==0.45.1
python -m pip install -r requirements.txt
```

Verify the installed dependency set without loading the dataset or model
weights:

```bash
python - <<'PY'
import cv2, GPy, GPyOpt, keras, lpips, matplotlib, noise
import numpy, scipy, skimage, tensorflow, torch, torchvision, yaml
print("QE-DBA dependencies imported successfully")
PY
```

The default requirements use CPU-only TensorFlow and PyTorch packages so the
environment also works on machines without CUDA. GPU setup is platform- and
driver-specific and should be added only after the CPU environment passes the
verification above.

`python_files/Bayes.py` is not used by `Demo.ipynb` and is intentionally not
included in this environment. It uses PyTorch/BoTorch APIs that have been
removed and requires a source migration before it can be supported on Python
3.10. The Bayesian optimizer used by the main demo is
`python_files/BODBA.py`, backed by GPy/GPyOpt.

**Step 2: Accessing Dataset**

* You can download the ImageNet test dataset required for this project from here ➡️[ILSVRC2012_img_val.tar](https://academictorrents.com/details/5d6d0df7ed81efd49ca99ea4737e0ae5e3a5f2e5).
* Put the archive at `DataSet/downloads/ILSVRC2012_img_val.tar`.
* Extract it into `DataSet/ILSVRC2012_img_val/`.

**Step 3: Data Preparation**

The validation-label mapping is included in `DataSet/`. From the repository
root, run:

```bash
mkdir -p DataSet/ILSVRC2012_img_val
tar -xf DataSet/downloads/ILSVRC2012_img_val.tar -C DataSet/ILSVRC2012_img_val
python DataSet/preprocess_imagenet_validation_data.py \
  DataSet/ILSVRC2012_img_val \
  DataSet/imagenet_2012_validation_synset_labels.txt
```
## 📄Configuration
In Configuration.yaml, set mod "Inception" or "ResNet" to choose targeted classifier.

For configuration examples, see `Demo.ipynb`.

## 💻Running
Launch the demo from the repository root:

```bash
source .venv/bin/activate
python -m notebook Demo.ipynb
```

The notebook contains BO-DBA and baseline attack examples. Evaluation notebooks
are available under `Evaluation/`.
## 💡Authors

- [@prashantjadiya](https://github.com/prashantjadiya)
- [@zzs1324](https://github.com/zzs1324)
- [@nmcdermo](https://github.com/nmcdermo)
