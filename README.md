[README.md](https://github.com/user-attachments/files/36688179/README.md)
# ASNM-MedSAM

ASNM-MedSAM 的推理代码与依赖。本仓库提供推理脚本、模型定义及环境配置，用于加载权重并对医学图像进行分割。

## 环境

以下为我们实验所用环境，据此配置即可复现：

| 依赖 | 版本 |
|---|---|
| Python | 3.10.10 |
| PyTorch | 2.9.1+cu128（CUDA 12.8，cuDNN 9.10） |
| numpy | 1.23.0 |
| opencv-python | 4.11.0 |
| matplotlib | 3.10.7 |
| tqdm | 4.67.1 |
| scipy / scikit-image | 1.13.1 / 0.24.0 |
| pandas / nibabel / SimpleITK | 2.3.3 / 5.3.2 / 2.5.3 |

```bash
conda create -n asnm python=3.10 -y
conda activate asnm
pip install torch torchvision --index-url https://download.pytorch.org/whl/cu128
pip install numpy==1.23.0 opencv-python==4.11.0 matplotlib==3.10.7 tqdm==4.67.1
pip install scipy==1.13.1 scikit-image==0.24.0 pandas==2.3.3 nibabel==5.3.2 SimpleITK==2.5.3
```

若本机 CUDA 版本不同，将上面 `cu128` 换成对应的 `cu118` / `cu121` 等。

## 文件说明

| 文件 | 用途 |
|---|---|
| `inference_.py` | 推理脚本（三个路径参数必填） |
| `tiny_vit_sam.py` | TinyViT 图像编码器 |
| `segment_anything/` | SAM 的 MaskDecoder / PromptEncoder / TwoWayTransformer |

`segment_anything/` 为本仓库自带版本，请勿再 `pip install segment-anything` 覆盖，接口可能不一致。

## 运行

三个路径参数为必填，按自己机器填写（脚本里参数是单横线 `-`）：

```bash
python inference_.py \
  -data_root /你自己的路径/数据/CT \
  -pred_save_dir /你自己的路径/预测结果 \
  -medsam_lite_checkpoint_path /你自己的路径/权重.pth \
  -device cuda:0 \
  -num_workers 4 \
  --overwrite
```

| 参数 | 是否必填 | 说明 |
|---|---|---|
| `-data_root` | 必填 | 存放待推理 `*.npz` 的目录 |
| `-pred_save_dir` | 必填 | 分割结果输出目录 |
| `-medsam_lite_checkpoint_path` | 必填 | 权重路径 |
| `-device` | 可选 | 默认 `cuda:1`，单卡机器需改成 `cuda:0`；无 GPU 用 `cpu` |
| `-num_workers` | 可选 | 推理进程数，默认 4 |
| `--save_overlay` | 可选 | 保存叠加图，需同时用 `-png_save_dir` 指定目录 |
| `--overwrite` | 可选 | 覆盖已有结果 |

不带参数运行会报 `required` 错误并提示缺少哪三项。

## 数据格式

每例为一个 npz：2D 含 `imgs`(H, W, 3) 与 `gts`(H, W)；3D 含 `imgs`(D, H, W)、`gts`(D, H, W) 及 `spacing`。数据集下载入口见链接 `testdataset_.csv`——该文件仅为清单，需自行下载原始数据集并预处理成上述格式，本仓库不含图像本体。

## 权重

权重文件体积较大，不随仓库分发，请从链接下载后放到本地，再通过 `-medsam_lite_checkpoint_path` 指定路径。权重为裸 state_dict，脚本用 `load_state_dict` 直接加载。

