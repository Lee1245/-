# 基于云边协同的个性化跌倒检测系统 (Cloud-Edge Collaboration In Fall Detection)

---

## 📖 项目概述 (Abstract)
为了提升跌倒检测的准确性，并解决实际应用中因用户个体行为差异导致的算法性能退化问题，本项目提出了一种面向用户个性化的**云边协同跌倒检测方法**。

系统在边缘端设计了适用于资源受限设备的轻量级一维卷积神经网络（FD-CNN），用于捕获多通道传感器时序数据的多尺度特征；同时引入云边协同优化机制，利用用户在真实场景下产生的个性化数据进行增量学习，持续扩展模型的实际适用性。

![云边协同优化流程图](fig1.png)
---

## 🚀 核心方法与架构 (Methods & Architecture)

### 1. 轻量级跌倒检测算法 (FD-CNN)
针对智能手机内置惯性传感器（三轴加速度计 + 三轴陀螺仪，共6通道）输出的多维时间序列数据，设计了轻量级网络 FD-CNN。

![数据采集流程图](fig2.png)

### 2. 云边协同用户个性化优化策略
解决传统通用模型在面对不同用户的身体机能、日常活动习惯差异时泛化能力不足的问题：
* **边缘端（智能手机）**：
  * 基于 Unity Sentis 框架部署轻量化 ONNX 模型，实现低功耗实时本地推理。
  * **数据回流机制**：自动高置信度抽样正确样本，并在用户进行误报/漏报纠错交互时自动记录错误样本，闲时批量上传云端。
  ![fig3](fig3.png)
* **云端服务器**：
  * 接收边缘端回传的个性化样本，在通用预训练模型基础上进行小学习率的**增量学习（Incremental Learning）**微调，避免从头训练并保留通用特征。
  ![fig4](fig4.png)
* **模型分发与无感更新**：
  * 云端将优化后的模型转换为 ONNX 格式下发至手机端，后台校验后无缝热替换，不中断正在运行的检测任务。
  ![fig5](fig5.png)

---

## 📊 数据集 (Dataset)
实验基于公共数据集 **MobiAct** 进行验证（包含 66 位志愿者、3200+ 次试验）：
* **4 类跌倒场景**：向前跌倒（FOL/FKL）、侧向跌倒（SDL）、尝试坐椅后向跌倒（BSC）。
* **12 类日常活动 (ADL)**：站立、行走、慢跑、跳跃、上下楼梯、坐下/起立转换、乘车进出等。

---

## 🏆 实验结果与性能对比 (Results)

### 1. 通用算法性能对比（公开测试集）
| 模型架构 | 准确率 (Precision) | 召回率 (Recall) | F1-Score | 推理速度 (samples/s) | 计算量 (FLOPs) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **FD-CNN (本项目)** | **98.63%** | **98.59%** | **98.61%** | **298.71** | **64.422M** |
| ResNet (Baseline) | 98.44% | 82.89% | 90.00% | 48.65 | 812.647M |
| FormerTime | 98.41% | 97.39% | 97.69% | 40.44 | 121.675M |
| TodyNet | 96.90% | 98.42% | 97.65% | 18.62 | 523.879M |

> **结论**：FD-CNN 在保持高 F1-Score 的同时，计算复杂度与推理延迟显著降低，完全满足边缘端实时检测需求。

### 2. 云边协同个性化优化效果（真实环境测试）
在实际设备部署测试中，由于用户剧烈挣扎、久坐/久站等复杂非理想动作，通用基础模型的真实 F1-Score 初始为 **69.7%**：
![fig6](fig6.png)
![fig7](fig7.png)
* 经过 **25 轮** 云端增量优化后：F1-Score 提升至 **81.0%**；
* 经过 **50 轮** 云端增量优化后：F1-Score 提升至 **86.5%**（较基线提升 24.1%），漏报与误报显著降低。

---

## 💻 运行环境 (Environment)
* **硬件平台**：
  * 边缘端：智能手机（如 魅族 20 等搭载惯性传感器的 Android 设备）
  * 云端：通用服务器 / PC（Intel Core i5 或同等配置）
* **软件依赖**：
  * Python 3.8
  * PyTorch 1.10.1 (cpu-only)
  * Unity Sentis（边缘端 ONNX 模型高效推理）
  * ONNX

---

## 📝 引用 (Citation)
本项目在研究中参考了以下相关论文的思路：
* **[MobiAct 数据集]** G. Vavoulas, C. Chatzaki, T. Malliotakis, "The mobiact dataset: Recognition of activities of daily living using smartphones," in *International Conference on Information and Communication Technologies for Ageing Well and e-Health*, pp. 143-151, 2016.
* **[ResNet 残差网络]** K. He, X. Zhang, S. Ren, and J. Sun, "Deep residual learning for image recognition," in *Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR)*, pp. 770-778, 2016.
* **[SPP 空间金字塔池化]** K. He, X. Zhang, S. Ren, and J. Sun, "Spatial pyramid pooling in deep convolutional networks for visual recognition," *IEEE Transactions on Pattern Analysis and Machine Intelligence*, vol. 37, no. 9, pp. 1904-1916, 2015.
* **[FormerTime 对比模型]** M. Cheng, Q. Liu, Z. Liu, et al., "FormerTime: Hierarchical multi-scale representations for multivariate time series classification," in *Proceedings of the ACM Web Conference 2023*, pp. 1437-1445, 2023.
* **[TodyNet 对比模型]** H. Liu, D. Yang, X. Liu, et al., "TodyNet: Temporal dynamic graph neural network for multivariate time series classification," *Information Sciences*, vol. 677, p. 120914, 2024.
* **[时序分类基线]** Z. Wang, W. Yan, and T. Oates, "Time series classification from scratch with deep neural networks: A strong baseline," in *2017 International Joint Conference on Neural Networks (IJCNN)*, pp. 1578-1585, 2017.
* **[增量学习策略]** S. A. Rebuffi, A. Kolesnikov, G. Sperl, and C. H. Lampert, "iCaRL: Incremental classifier and representation learning," in *Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR)*, pp. 2001-2010, 2017.