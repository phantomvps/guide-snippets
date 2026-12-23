# Fix: 'nvcc' is not recognized on Windows (CUDA PATH)

Windows says 'nvcc' is not recognized? Check that the CUDA Toolkit is installed, add its bin folder to PATH, and fix the cl.exe error that often follows.

Full guide: [Fix: 'nvcc' is not recognized on Windows (CUDA PATH)](https://phantomvps.com/blog/fix-nvcc-not-recognized-windows?ref=github)

## Check what is installed

```
nvidia-smi
where.exe nvcc
$env:CUDA_PATH
Get-ChildItem "C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA"
```

## Install the CUDA Toolkit if the folder is missing

```
nvcc --version
```

## Add the bin folder to PATH

```
Test-Path "$env:CUDA_PATH\bin\nvcc.exe"
```

```
$env:Path += ";$env:CUDA_PATH\bin"
nvcc --version
```

```
& "C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v12.x\bin\nvcc.exe" --version
```

```
$bin = "$env:CUDA_PATH\bin"
$old = [Environment]::GetEnvironmentVariable("Path", "User")
[Environment]::SetEnvironmentVariable("Path", "$old;$bin", "User")
```

## Several CUDA versions installed

```
where.exe nvcc
nvcc --version
```

---

Taken from the guide above (published 2026-12-23). The guide explains each step; read it before running these.
