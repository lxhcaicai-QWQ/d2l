## 目录

1.  [环境搭建](#环境搭建)
2.  [学习流程](#学习流程)
3.  [常见问题排查](#常见问题排查)

## 环境搭建

我们推荐使用 `Miniforge` + `conda` 的组合，这是在 Apple Silicon Mac 上管理 Python 环境的最佳实践，可以确保所有库都原生运行在 ARM64 架构上。

### 1. 安装 Homebrew
打开终端，运行以下命令安装 Homebrew 包管理器。
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### 2. 安装 Miniforge
使用 Homebrew 安装 Miniforge，一个为 Conda-forge 社区优化的 Conda 发行版。
```bash
brew install miniforge
```
安装完成后，重启终端。

### 3. 创建 Conda 虚拟环境
创建一个隔离的环境来存放 D2L 项目的所有依赖。
```bash
# 创建一个名为 d2l 的环境
conda create --name d2l python=3.10 -y

# 激活环境
conda activate d2l
```
> **提示：** 每次开始学习前，请先运行 `conda activate d2l`。

### 4. 安装 PyTorch (MPS 支持)
安装为 Apple Silicon 优化的 PyTorch 版本，以启用 M4 芯片的 GPU 加速。
```bash
conda install pytorch torchvision torchaudio -c pytorch
```

**验证安装：**
在终端输入 `python` 并执行以下代码：
```python
import torch
print(torch.__version__)
print(f"MPS Available: {torch.backends.mps.is_available()}") # 应为 True
print(f"MPS Built: {torch.backends.mps.is_built()}")         # 应为 True
```
如果两条都返回 `True`，则表示配置成功。

### 5. 安装 D2L 依赖库
```bash
pip install d2l matplotlib pandas jupyterlab
```

## 学习流程

1.  **启动 JupyterLab**
    ```bash
    cd d2l/pytorch
    jupyter notebook
    ```
    浏览器将自动打开 Jupyter 界面。

2.  **高效学习四步法**
    *   **阅读：** 仔细阅读 Notebook 中的文字和代码注释。
    *   **运行：** 逐个执行代码块，观察输出和结果。
    *   **修改：** 尝试修改超参数（学习率、批大小等），观察其对结果的影响。
    *   **练习：** 动手完成每章末尾的练习题，这是巩固知识的关键。

## 常见问题排查

### 运行代码时出现 `libjpeg.9.dylib` 相关警告

**错误信息：**
```
UserWarning: Failed to load image Python extension: ... tried: '.../libjpeg.9.dylib' (no such file)
```

**原因：**
`torchvision` 库在处理图片时需要 `libjpeg` 依赖库，但当前环境中缺失。

**解决方案：**
在激活的 `conda` 环境中，使用 `conda` 安装缺失的依赖。
```bash
conda activate d2l
conda install jpeg libpng
```
安装完成后，**重启 Jupyter 内核** (`Kernel` -> `Restart Kernel`) 即可。


祝你学习愉快！