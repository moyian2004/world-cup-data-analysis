# 🏆 世界杯历史数据分析项目

<div align="center">

**基于 Python 的世界杯历史数据深度挖掘与可视化分析**

[![Python](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

</div>

---

## 📖 项目简介

世界杯是全球影响力最大的体育赛事之一。本项目利用 Python 大数据分析技术，对 **1930 年至 2018 年共 21 届世界杯** 的历史数据进行全面深入的分析，挖掘赛事发展趋势、球队表现规律、进球特征等关键信息，并建立预测模型对未来世界杯核心指标进行预测。

---

## 🔬 分析方法

| 方法 | 说明 |
|------|------|
| **描述性统计分析** | 历届参赛队伍数、比赛场数、总进球数、各洲夺冠次数等统计汇总 |
| **数据可视化** | 折线图、柱状图、饼图、散点图等多维度图表展示 |
| **相关性分析** | 皮尔逊相关系数，分析变量间线性相关程度 |
| **线性回归** | 多元线性回归 + 多项式回归，探究进球数影响因素 |
| **模型评估** | R² 决定系数、MSE 均方误差、MAE 平均绝对误差 |

---

## 📊 分析内容

| 序号 | 分析主题 | 可视化输出 |
|:---:|------|------|
| 1 | 世界杯总进球数趋势回归分析 | `1_Trend_Analysis.png` |
| 2 | 世界杯总进球数多元回归拟合 | `2_Champions.png` |
| 3 | 比赛结果统计（主客平分布） | `3_Match_Results.png` |
| 4 | 单场进球数分布 | `4_Goals_Distribution.png` |
| 5 | 各国家队总进球数排行 | `5_Team_Goals.png` |
| 6 | 球队胜率分析 | `6_Team_Win_Rate.png` |
| 7 | 历史最佳射手排行 | `7_Top_Scorers.png` |
| 8 | 球员位置进球效率对比 | `8_Position_Analysis.png` |
| 9 | 变量相关性热力图 | `9_Correlation_Heatmap.png` |

---

## 🔑 核心发现

1. **赛事规模持续扩张**：世界杯呈扩容发展趋势，参赛球队数、比赛场数逐届增加，但场均进球数长期稳定——进球增长本质是"总量驱动"而非"效率提升"。

2. **主场效应显著**：主队胜场占比显著高于客胜与平局，主场观众支持、场地熟悉度等因素形成稳定竞技加成。

3. **冠军梯队固化**：巴西、德国、意大利、阿根廷等传统强队稳居夺冠第一梯队，马太效应明显。

4. **位置职能分化清晰**：前锋进球效率大幅领先中场和后卫，顶级射手具备极强稀缺性。

---

## 📁 项目结构

```
├── 2318140629-2-final-project.ipynb   # 主分析 Notebook
├── dataset-prj/
│   ├── WorldCupMatches.csv             # 原始比赛数据
│   ├── WorldCupPlayers.csv             # 原始球员数据
│   ├── WorldCupsSummary.csv            # 原始摘要数据
│   ├── new WorldCupMatches.csv         # 处理后比赛数据
│   ├── new WorldCupPlayers.csv         # 处理后球员数据
│   └── new WorldCupsSummary.csv        # 处理后摘要数据
├── output_images/                      # 可视化图表输出
├── .gitignore
└── README.md
```

---

## 🚀 快速开始

### 环境要求

- Python 3.8+
- Jupyter Notebook / JupyterLab

### 依赖库

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 运行

```bash
git clone https://github.com/moyian2004/world-cup-data-analysis.git
cd world-cup-data-analysis
jupyter notebook 2318140629-2-final-project.ipynb
```

在 Notebook 中依次运行所有单元格即可复现完整分析流程。

---

## 📈 部分可视化预览

<div align="center">

| 趋势回归分析 | 球队进球排行 |
|:---:|:---:|
| ![趋势分析](output_images/1_Trend_Analysis.png) | ![球队进球](output_images/5_Team_Goals.png) |

| 相关性热力图 | 冠军分布 |
|:---:|:---:|
| ![热力图](output_images/9_Correlation_Heatmap.png) | ![冠军](output_images/2_Champions.png) |

</div>

---

## 📝 数据来源

数据来源于 Kaggle 世界杯历史数据集，涵盖 1930-2018 年共 21 届世界杯的比赛、球员和赛事摘要信息。

---

<div align="center">
Made with ❤️ and Python 🐍
</div>
