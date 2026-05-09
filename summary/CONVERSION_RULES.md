# AA-LCR 适配器转换规则

## 一、概述
本规则定义了如何将 [AA-LCR 数据集](https://huggingface.co/datasets/ArtificialAnalysis/AA-LCR) 转换为 Harbor 可执行的任务格式，确保所有转换后的任务满足 Harbor 的测试和评分规范。

---

## 二、数据集来源与原始结构
### 2.1 数据源
| 项 | 说明 |
| --- | --- |
| 仓库 | `https://huggingface.co/datasets/ArtificialAnalysis/AA-LCR` |
| 数据集文件 | `AA-LCR_Dataset.csv` |
| 文档包 | `extracted_text/AA-LCR_extracted_text.zip` |
| 原始任务数 | 100 |
| 适配后任务数 | 99（排除 1 个原始数据错误的任务） |

### 2.2 原始数据结构
```csv
# AA-LCR_Dataset.csv 字段
| 字段 | 说明 |
| --- | --- |
| question_id | 任务ID（数字） |
| question | 用户问题文本 |
| answer | 参考答案 |
| document_category | 文档类别（7大类：company, academia, government, legal, industry, marketing, survey） |
| document_set_id | 文档集ID |
| data_source_filenames | 关联文档文件名列表（分号分隔） |
| input_tokens | 文档总token数 |
```

---

## 三、转换规则
### 3.1 任务过滤规则
#### 3.1.1 排除规则
- **永久排除任务**：`question_id = 2`
  - 原因：原始问题要求返回3个法律案例，但参考答案只提供2个，无法修复
- **可选排除规则**：无（所有其他99个任务都符合要求）

#### 3.1.2 修复规则
已知原始数据错误修复（见 `adapter.py` 中 `GROUND_TRUTH_FIXES`）：
| question_id | 原始错误值 | 修复后值 | 原因 |
| --- | --- | --- | --- |
| 40 | `45444`（Excel序列号） | `June 2024` | 问题要求月份格式而非序列号 |
| 94 | `0.14` | `14%` | 问题要求百分比格式 |

### 3.2 任务命名规则
```
Harbor 任务ID = "aa-lcr-" + str(question_id)
```
示例：
- question_id = 1 → task ID = `aa-lcr-1`
- question_id = 99 → task ID = `aa-lcr-99`

### 3.3 任务目录结构
每个生成的任务目录严格遵循以下结构：
```
aa-lcr-{question_id}/
├── task.toml               # Harbor 任务配置
├── instruction.md          # 发送给Agent的完整指令
├── environment/
│   ├── Dockerfile          # 运行环境定义
│   └── documents/          # 该任务关联的所有文档文件（从zip中提取）
│       ├── doc1.txt
│       ├── doc2.txt
│       └── ...
├── tests/
│   ├── test.sh             # 评分入口脚本
│   ├── llm_judge.py        # LLM评分逻辑
│   └── ground_truth.json   # 参考答案元数据
└── solution/
    └── solve.sh            # Oracle解决方案（验证用）
```

### 3.4 配置文件生成规则
#### 3.4.1 `task.toml`
严格遵循 Harbor 任务配置规范，模板：
```toml
version = "1.0"

[task]
name = "aa-lcr/{task_id}"
authors = [{ name = "Artificial Analysis" }]

[metadata]
difficulty = "hard"
category = "long-context-reasoning"
tags = ["aa-lcr", "long-context", "reasoning", "{category_tag}"]

[verifier]
timeout_sec = 600.0

[verifier.env]
OPENAI_API_KEY = "${OPENAI_API_KEY}"
OPENAI_BASE_URL = "${OPENAI_BASE_URL}"
MODEL_NAME = "gpt-5-mini"

[agent]
timeout_sec = 3600.0

[environment]
build_timeout_sec = 300.0
cpus = 1
memory_mb = 4096
storage_mb = 10240
```
**变量替换规则**：
- `{task_id}` → 当前任务ID（如 `aa-lcr-1`）
- `{category_tag}` → 文档类别小写，空格替换为横线（如 `company-reports`）

#### 3.4.2 `instruction.md`
模板：
```markdown
You are given a set of documents in the `/workspace/documents/` directory. Read all documents carefully, then answer the question that follows.

## Documents

There are {num_documents} documents from the category "{document_category}" located in `/workspace/documents/`. Read all of them thoroughly before answering the question.

---

## Question

{question}

---

## Instructions

Write your answer to `/workspace/answer.txt`. Your answer should be:
- A direct, factual response to the question
- As concise as possible while being complete
- Based on reasoning across the documents provided above

**Important:**
- You should ONLY interact with the environment provided to you AND NEVER ASK FOR HUMAN HELP.
- The answer file should contain your response as plain text.
```
**变量替换规则**：
- `{num_documents}` → 该任务关联文档总数
- `{document_category}` → 文档类别全称
- `{question}` → 原始问题文本

#### 3.4.3 `ground_truth.json`
结构：
```json
{
  "question": "原始问题文本",
  "expected_answer": "修复后的参考答案",
  "question_id": "1",
  "document_category": "company",
  "document_set_id": "1",
  "num_documents": 3,
  "input_tokens": 98765
}
```

#### 3.4.4 `environment/Dockerfile`
统一使用 Python 3.11 基础镜像，预安装依赖：
```dockerfile
FROM python:3.11-slim

WORKDIR /workspace

# 复制所有文档到容器
COPY documents/ /workspace/documents/

# 安装评分依赖
RUN pip install --no-cache-dir openai>=1.0.0
```

#### 3.4.5 `solution/solve.sh`
Oracle 解决方案，直接写入正确答案：
```bash
#!/bin/bash
echo '{escaped_answer}' > /workspace/answer.txt
```
- `{escaped_answer}` → 转义后的参考答案（单引号转义为 `'\''`）

### 3.5 文档处理规则
#### 3.5.1 解压规则
- 从 `AA-LCR_extracted_text.zip` 中提取所有 `.txt` 文件
- 文件名编码修复：Python `zipfile` 默认将 UTF-8 文件名解码为 CP437，需要反向转码：
  ```python
  # 编码修复逻辑
  try:
      filename = filename.encode("cp437").decode("utf-8")
  except UnicodeError:
      pass  # 已经是正确编码
  filename = unicodedata.normalize("NFC", filename)
  ```
- 路径简化：只保留最后三级路径：`category/document_set_id/filename.txt`

#### 3.5.2 文档复制规则
每个任务只复制其关联的文档到 `environment/documents/` 目录
- 关联关系由 `data_source_filenames` 字段定义
- 确保文档在容器中路径为 `/workspace/documents/{filename}`

### 3.6 评分系统规则
#### 3.6.1 `tests/test.sh`
评分入口脚本，统一逻辑：
```bash
#!/bin/bash
set -euo pipefail
python /tests/llm_judge.py
```

#### 3.6.2 `tests/llm_judge.py`
LLM 评分逻辑，严格遵循官方 AA-LCR 评估标准：

##### 3.6.2.1 评分 Prompt
与官方完全一致：
```
Assess whether the following CANDIDATE ANSWER is CORRECT or INCORRECT.
For the CANDIDATE ANSWER to be correct, it must be consistent with the OFFICIAL ANSWER.

The question, for reference only: {question}
The OFFICIAL ANSWER: {correct_answer}
CANDIDATE ANSWER TO ASSESS: {predicted_answer}

Reply only with CORRECT or INCORRECT.
```

##### 3.6.2.2 评分规则
| 情况 | 奖励 |
| --- | --- |
| judge 返回 "CORRECT" | 1.0 |
| judge 返回 "INCORRECT" 或无有效结果 | 0.0 |
| `/workspace/answer.txt` 不存在或为空 | 0.0 |

##### 3.6.2.3 输出规则
- 必须写入 `/logs/verifier/reward.txt`，值为 `1` 或 `0`
- 必须写入 `/logs/verifier/grading_details.json`，结构：
  ```json
  {
    "grade": "CORRECT" | "INCORRECT",
    "reward": 1.0 | 0.0,
    "is_correct": true | false,
    "question_id": "1",
    "document_category": "company"
  }
  ```

#### 3.6.3 Judge 模型配置
- 默认使用 `gpt-5-mini`（与官方保持一致）
- 模型可通过 `MODEL_NAME` 环境变量覆盖
- 必须设置 `max_output_tokens = 1024`，预留 reasoning tokens
- `reasoning.effort = "low"`，与官方评分逻辑对齐

---

## 四、验证规则
所有转换后的任务必须通过以下验证：

### 4.1 结构验证
1. 每个任务目录必须包含所有必填文件（无缺失）
2. `task.toml` 必须是合法 TOML 格式
3. `ground_truth.json` 必须是合法 JSON 格式
4. 所有关联文档必须存在于 `environment/documents/` 目录

### 4.2 功能验证
1. **Oracle 测试**：Oracle agent 运行所有任务必须全部通过（reward = 1.0）
2. **Judge 一致性测试**：相同输入必须返回相同评分结果
3. **超时验证**：所有任务必须在 `timeout_sec` 内完成

### 4.3 质量验证
1. 每个任务平均文档长度 ≥ 10k tokens（符合长上下文测试要求）
2. 问题必须基于文档内容，没有依赖外部知识
3. 参考答案唯一且可验证

---

## 五、运行环境要求
### 5.1 系统要求
- Python 3.11+
- Docker 24.0+
- 至少 16GB 内存（支持 128k 上下文模型运行）
- 网络访问：访问 LLM API 服务

### 5.2 环境变量
| 变量 | 说明 | 必需 |
| --- | --- | --- |
| `OPENAI_API_KEY` | OpenAI API Key（用于 LLM Judge） | 是 |
| `OPENAI_BASE_URL` | OpenAI API 端点（可选，用于代理） | 否 |
| `MODEL_NAME` | Judge 模型名称（可选，默认 gpt-5-mini） | 否 |

---

## 六、已知限制与注意事项
1. **长上下文要求**：所有任务要求 Agent 支持 ≥ 128k 上下文窗口
2. **文档大小**：每个任务包含 ~300-500KB 文档文本
3. **时间要求**：每个任务 Agent 运行超时为 3600 秒，评分超时为 600 秒
4. **不可控因素**：LLM Judge 可能存在一定的误判率，建议至少运行3次取均值

---

## 七、参考示例
### 7.1 任务示例
- 任务ID：`aa-lcr-40`
- 类别：`company-reports`
- 问题："What is the reporting period of the Q2 financial report?"
- 修复后答案："June 2024"
- 文档数：3

### 7.2 评分示例
```
Agent 输出 → "June 2024" → Judge 返回 "CORRECT" → reward = 1.0
Agent 输出 → "45444" → Judge 返回 "INCORRECT" → reward = 0.0
Agent 输出 → "July 2024" → Judge 返回 "INCORRECT" → reward = 0.0
```
