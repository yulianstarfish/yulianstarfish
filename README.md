# 徐嘉怡 / yulianstarfish

计算机科学与技术 · 2027 届 · 东莞

**方向：AI 测试开发 / LLM 应用开发**

我更关心「一个 AI 功能到底好不好用、稳不稳」，而不只是把它调通。所以我的两个项目都配了可复现的实验、明确的指标口径和如实记录的结论——包括那些结果不如预期的部分。

---

### 项目

**[LLM 驱动的接口测试用例自动生成系统](https://github.com/yulianstarfish/llm-api-test-agent)**

输入接口文档，自动生成测试用例 → 转 pytest 脚本 → 执行 → 出报告 → 失败自动归因。9 个模块 / ~1,100 行 Python。

`Python` `DeepSeek API` `RAG` `pytest` `FastAPI` `Gradio`

- 6 轮 RAG 开关对照实验，JSON 一次解析成功率 100%，需求覆盖率 7.0/10（关 6.7/10）
- 实测记录了一个反直觉结果：RAG 提升了覆盖稳定性，但对缺陷检出没有正向作用

**[葡萄叶片病害智能识别与诊断系统](https://github.com/yulianstarfish/grape-leaf-disease-recognition)**

YOLOv8 四分类识别 + Gradio Web 诊断 + RAG 知识问答，含三组可复现实验。

`Python` `YOLOv8` `ChromaDB` `bge-embedding` `FastAPI` `PyQt5` `Gradio`

- 9,027 张数据集（训练 7,222 / 验证 1,805），CPU 批量推理 5.5 ms/帧
- 自建评测流水线：批量推理 + Top-1/Top-5 统计 + 混淆矩阵，1 分钟跑完全量验证集

---

### 技能

**测试**：等价类 / 边界值 / 场景法 / 判定表 · pytest + requests 接口自动化 · pytest-html 报告 · 缺陷归因
**AI**：LLM API 与 Prompt 工程 · RAG（分块 / 检索 / 重排序）· 结构化输出约束与容错重试 · YOLOv8 训练与评测
**工程**：Python（FastAPI / Gradio / Pandas / OpenCV / PyQt5）· Java 基础 · SQL · Git · Linux 基础

---

### 联系

邮箱：2429786187@qq.com

目前在找 **AI 测试 / 测试开发 / AI 应用** 方向的实习，可每周 5 天、连续 6 个月，接受转正。
