# 轻量实时检测/实例分割部署

## 项目简介
本项目探索了轻量级实例分割模型在低算力设备上的实时推理性能。通过模型压缩与优化，适配嵌入式设备（如 Jetson Nano 和树莓派）以实现工业部署。

## 功能特点
- 实现轻量级实例分割（实时推理）
- 支持模型量化与蒸馏
- 适配低算力设备（CPU/Jetson）

## 数据集
### 数据来源
- COCO 数据集子集：5000 张图片，80 类目标。

### 数据准备
1. 下载并准备 COCO 数据集。
2. 将数据集放置于 `datasets/` 文件夹，并确保标注文件为 COCO 格式。

## 项目结构
```
.
├── configs/                 # 配置文件
├── datasets/                # 数据集文件夹
├── models/                  # 模型定义与训练
├── scripts/                 # 数据处理与推理脚本
├── notebooks/               # 实验记录与可视化
└── demo/                    # 推理演示图片/视频
```

## 环境配置
### 依赖
- Python 3.8+
- PyTorch 1.10+
- YOLACT/CondInst 环境
- ONNX Runtime
- TensorRT

安装依赖：
```bash
pip install -r requirements.txt
```

## 快速开始
### 模型训练
运行以下命令开始训练：
```bash
python train_net.py --config-file configs/lightweight.yaml --num-gpus 1
```

### 模型推理
使用训练好的模型进行推理：
```bash
python demo.py --input demo/input.jpg --output demo/output.jpg --config-file configs/lightweight.yaml --opts MODEL.WEIGHTS outputs/model_final.pth
```

## 实验结果
### 关键指标
| Metric           | Value       |
|-------------------|-------------|
| mAP              | 0.35        |
| FPS (Jetson Nano)| 25          |
| Model Size       | 45 MB       |

### 可视化结果
![分割示例](demo/sample_result.jpg)

## 模型部署
1. 导出为 ONNX 并进行推理：
   ```bash
   python export_model.py --config-file configs/lightweight.yaml --output onnx_model.onnx
   ```
2. 使用 TensorRT 进行优化：
   ```bash
   trtexec --onnx=onnx_model.onnx --saveEngine=model.trt --fp16
   ```

## TODO
- 增加支持 ARM 架构的量化方案。
- 优化后处理以提升延迟。