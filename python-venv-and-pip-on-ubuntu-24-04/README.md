# How to install Python venv on Ubuntu 24.04 (tested)

Set up Python virtual environments and pip on Ubuntu 24.04: install python3-venv, create a venv and install packages without the pip error. Tested.

Full guide: [How to install Python venv on Ubuntu 24.04 (tested)](https://phantomvps.com/blog/python-venv-and-pip-on-ubuntu-24-04?ref=github)

## Install

```
python3 -m venv /tmp/probe
```

```
sudo apt update
sudo apt install -y python3-venv python3-pip
pip3 --version
```

## Check that it works

```
pip3 install requests
```

```
mkdir -p ~/myapp && cd ~/myapp
python3 -m venv .venv
source .venv/bin/activate
which python
pip install requests
python -c "import requests; print(requests.__version__)"
```

## Basic configuration

```
pip freeze > requirements.txt
cat requirements.txt
deactivate
```

```
cat > hello.py <<'PY'
import requests
print("requests", requests.__version__)
PY
.venv/bin/python hello.py
```

```
python3 -m venv .venv2
.venv2/bin/pip install -r requirements.txt -q
.venv2/bin/pip list | head -5
```

## Update and remove

```
sudo apt update
sudo apt install --only-upgrade -y python3-venv python3-pip
```

```
cd ~; rm -rf ~/myapp
sudo apt purge -y python3-venv python3-pip build-essential
sudo apt autoremove -y --purge
```

---

Taken from the guide above (published 2026-12-11). The guide explains each step; read it before running these.
