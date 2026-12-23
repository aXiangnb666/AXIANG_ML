# AXIANG_ML

<p align="center">
  <b>QHM5703 机器学习课程作业合集</b> · 音频特征提取 · 多分类 · 模型对比与误差分析
</p>

---

## 仓库内容

```
AXIANG_ML/
├── README.md
├── submission/
│   └── QHM5703_miniproject_final.ipynb   # 最终提交版（推荐阅读）
├── drafts/
│   ├── QHM5703_miniproject_submission_2526.ipynb   # 前一版提交稿
│   └── 1.ipynb                                     # 初稿
└── coursework/
    └── MLEnd_2025_Starter_kit.ipynb      # 课程提供的起始代码（非本人编写）
```

| 文件 | 说明 |
|---|---|
| `submission/QHM5703_miniproject_final.ipynb` | **最终提交版** mini-project：哼唱/吹哨音频 → 歌曲名识别（Random Forest 为主，含 SVM 对比） |
| `drafts/QHM5703_miniproject_submission_2526.ipynb` | 前一版提交稿（含 RF 与单模型分析） |
| `drafts/1.ipynb` | 初稿版本 |
| `coursework/MLEnd_2025_Starter_kit.ipynb` | 课程提供的起始代码：数据下载、解包与音频特征提取工具 |

## 项目简介

**QHM5703 Mini-Project** —— 给定一段 10 秒的哼唱或吹哨音频，用机器学习模型预测它对应的歌曲名称。

这是一个**多分类（multi-class classification）**任务：
- **输入**：从 10 秒音频中提取的低维特征
- **输出**：歌曲名
- 数据处理：标准化（StandardScaler）后训练，80% / 20% 分层划分（stratified split），固定 `random_state` 保证可复现

## 技术栈

| 技术 | 用途 |
|---|---|
| Python + Jupyter | 实验与报告 |
| librosa | 音频加载与特征提取（音高、功率、有声段占比等） |
| pandas / numpy | 数据处理 |
| scikit-learn | RandomForestClassifier、SVM、StandardScaler、train_test_split |
| matplotlib / seaborn | 混淆矩阵与特征重要性可视化 |

## 方法流程

```
音频下载并解包（MLEnd 数据集）
        │
        ▼
特征提取（10 秒音频 → 低维度特征）
        │
        ▼
80% / 20% 分层划分（随机种子固定）
        │
        ▼
StandardScaler 标准化
        │
        ▼
模型训练：RandomForestClassifier（附 SVM 对比）
        │
        ▼
评估：accuracy / confusion matrix / feature importance
```

## 结果

在 **400 条样本子集** 上，使用 `Power`、`Pitch Mean`、`Pitch Std`、`Voiced Fraction` 四类特征、Random Forest 模型达到 **约 70% 准确率**。

分析内容包括：
- 整体性能、混淆矩阵（哪些歌曲容易混淆）
- 特征重要性（哪些特征对预测贡献最大）
- 低准确率原因分析（数据量小、特征表达能力有限等）
- 改进建议（更大数据集、加入频谱特征等）

## 运行环境

依赖（Notebook 开头已写）：

```bash
pip install librosa spkit scikit-learn pandas numpy matplotlib seaborn tqdm
```

数据来源：`MLEnd Hums and Whistles II` 公开数据集（Notebook 内含下载与解包代码）。

## 说明

- 本仓库为课程作业，仅用于学习与展示。
- `coursework/MLEnd_2025_Starter_kit.ipynb` 为课程提供的起始代码，非本人编写；`submission/` 与 `drafts/` 下三个 Notebook 为本人提交稿。
