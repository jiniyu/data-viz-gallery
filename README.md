# 数据可视化实验集（matplotlib 图谱）

10 个 matplotlib 脚本覆盖折线、柱状、饼图、散点、箱线、子图、热力图、散点矩阵、词云与 3D 图，配一个 gallery 页一览全部效果。**纯代码无外部数据依赖，克隆即可运行。**

## 目录结构

```
├── src/01_line.py … 10_3d.py   # 10 种图表脚本，命名按类型编号
├── src/gallery.html            # 汇总页，一览全部图表效果
├── figures/                    # 预生成的全部输出图
├── docs/                       # 方法说明
└── requirements.txt
```

## 练习数据 · 查看 / 下载

本仓库**不附带数据文件**：所有脚本使用内置示例数据或脚本内生成的随机数据（固定随机种子），无外部数据依赖、无隐私风险。

> 随仓库附带的数据均已脱敏、合成或来自公开数据集，不含个人身份信息、密钥或隐私内容。字段字典、数据来源与许可见 [`docs/DATA.md`](docs/DATA.md)。

## 运行 / 使用

### 环境准备

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 运行步骤

```bash
python src/01_line.py       # 逐个运行，输出到 outputs/
python src/09_wordcloud.py  # 词云需要中文字体，见下方注意事项

# 浏览器打开 src/gallery.html 查看汇总效果
```

> 脚本已把输出目录改为项目内 `outputs/`（相对脚本位置推导），可直接运行。

## 结果摘要

10 类图表各有一组预生成输出（见 `figures/`），其中折线图含基础版与改进版对比。完整效果可在 `src/gallery.html` 一页查看。

## 复现与注意事项

- 词云脚本需要中文字体；缺字时在脚本内指定字体路径（如 `PingFang SC` / `SimHei`）。
- 脚本输出写入 `outputs/`，该目录已被 `.gitignore` 排除；`figures/` 里是预生成的示例结果。
- 所有示例数据均为脚本内生成，随机种子固定。

## 许可

代码与文档采用 [MIT](LICENSE) 许可。原始数据权利归原提供方所有；第三方库与数据集请遵守各自许可与引用要求。
