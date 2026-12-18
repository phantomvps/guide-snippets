# Fix vLLM With CUDA 13: Driver and Wheel Mismatch

vLLM fails with CUDA 13? Check the driver, find the CUDA build of your vllm and torch wheels, and reinstall in a clean venv so all three match.

Full guide: [Fix vLLM With CUDA 13: Driver and Wheel Mismatch](https://phantomvps.com/blog/fix-vllm-cuda-13-mismatch?ref=github)

## Step 1: check the driver

```
nvidia-smi
nvidia-smi --query-gpu=name,driver_version --format=csv,noheader
```

## Step 2: see what Python has installed

```
sudo apt install -y binutils
python -c "import torch; print(torch.__version__, torch.version.cuda, torch.cuda.is_available())"
pip list 2>/dev/null | grep -i -E "^(torch|vllm|nvidia-)"
python -c "import importlib.metadata as m; print([r for r in m.requires('vllm') if r.startswith('torch')])"
VLLM_DIR=$(python -c "import importlib.util as u, os; print(os.path.dirname(u.find_spec('vllm').origin))")
readelf -d "$VLLM_DIR"/_C*.so | grep NEEDED
```

## Step 3: rebuild a clean environment

```
sudo apt update
sudo apt install -y python3-venv python3-pip
rm -rf ~/vllm-env
python3 -m venv ~/vllm-env
source ~/vllm-env/bin/activate
pip install --upgrade pip uv
uv pip install vllm --torch-backend=auto
```

```
rm -rf ~/vllm-env
python3 -m venv ~/vllm-env
source ~/vllm-env/bin/activate
pip install --upgrade pip uv
uv pip install vllm --torch-backend=cu130
```

## Step 4: verify before you serve a model

```
source ~/vllm-env/bin/activate
python -c "import torch; print(torch.version.cuda, torch.cuda.is_available())"
python -c "import vllm; print(vllm.__version__)"
```

## If the driver is too old

```
sudo apt install -y ubuntu-drivers-common
ubuntu-drivers list
```

```
sudo apt install -y nvidia-driver-580-open
sudo reboot
```

---

Taken from the guide above (published 2026-12-18). The guide explains each step; read it before running these.
