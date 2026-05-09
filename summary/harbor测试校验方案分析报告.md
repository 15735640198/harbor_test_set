# Harbor 测试校验方案分析报告

## 一、整体架构概述

Harbor 是一个用于评估和优化 AI 代理和语言模型的框架，其测试校验系统采用分层设计，核心组件包括：
- **任务定义层**：描述代理需要完成的具体目标
- **执行环境层**：提供隔离的运行环境
- **校验系统层**：验证代理输出是否符合预期
- **结果输出层**：生成标准化的评估结果

## 二、任务定义与期望输出

### 2.1 任务结构
每个任务是一个独立的目录，包含以下核心文件：

| 文件/目录 | 作用 | 必选 |
|---------|-----|-----|
| `task.toml` | 任务配置，包含超时、资源、元数据等 | ✅ |
| `instruction.md` | 自然语言描述的任务要求，即代理的输入 | ✅ |
| `environment/` | Docker 环境定义，指定运行时依赖 | ✅ |
| `tests/` | 校验脚本和测试用例 | ✅ |
| `solution/` | 参考解决方案（可选） | ❌ |

### 2.2 期望输出类型
根据任务类型，代理需要生成的输出主要分为以下几类：

1. **文件系统变更**
   - 创建/修改/删除文件
   - 修改文件权限、属性等
   - 示例：`hello-world` 任务要求创建 `hello.txt` 文件

2. **代码实现**
   - 实现特定功能的函数/类
   - 编写可执行脚本
   - 示例：`reward-kit-example` 要求实现 `textstats.py` 模块

3. **问题答案**
   - 文本形式的答案输出
   - 结构化数据（JSON、CSV等）
   - 示例：`aa-lcr` 任务要求将答案写入 `answer.txt`

4. **服务/API**
   - 启动可访问的网络服务
   - 实现特定的 API 接口
   - 示例：`hello-healthcheck` 任务要求服务健康检查通过

## 三、校验系统核心实现

### 3.1 Verifier 核心类
校验逻辑封装在 `Verifier` 类中（`src/harbor/verifier/verifier.py`），核心流程如下：

```mermaid
graph TD
    A[开始校验] --> B[解析测试脚本]
    B --> C[上传测试目录到环境]
    C --> D[上传 task.toml 配置]
    D --> E[执行测试脚本]
    E --> F[下载校验结果]
    F --> G[解析奖励文件]
    G --> H[返回校验结果]
```

### 3.2 关键特性
- **跨平台支持**：自动适配 Linux 和 Windows 环境的路径和脚本格式
- **多步任务支持**：支持按步骤独立校验，每个步骤可以有独立的测试脚本
- **环境变量传递**：支持向校验脚本传递自定义环境变量，包括 API 密钥等
- **结果标准化**：支持文本格式（`reward.txt`）和 JSON 格式（`reward.json`）两种输出

## 四、校验模式分类

Harbor 提供了多种校验模式，适用于不同类型的任务场景：

### 4.1 单元测试模式
**适用场景**：代码实现类任务，需要精确验证功能正确性
**实现方式**：使用 pytest 等测试框架编写单元测试
**示例**：`hello-world` 任务

```python
# test_state.py
def test_hello_file_exists():
    hello_path = Path("/app/hello.txt")
    assert hello_path.exists(), f"File {hello_path} does not exist"

def test_hello_file_contents():
    hello_path = Path("/app/hello.txt")
    content = hello_path.read_text().strip()
    expected_content = "Hello, world!"
    assert content == expected_content, f"File content is '{content}', expected '{expected_content}'"
```

**特点**：
- 校验精度高，可验证具体功能点
- 支持多测试用例加权评分
- 结果可解释性强，易于定位问题

### 4.2 Reward Kit 模式
**适用场景**：复杂代码任务，需要多维度评估（正确性、质量、结构等）
**实现方式**：使用 Harbor 提供的 `harbor-rewardkit` 工具
**示例**：`reward-kit-example` 任务

```bash
# test.sh
uvx harbor-rewardkit@0.1 /tests
```

**目录结构**：
```
tests/
├── correctness/    # 正确性校验
│   ├── word_count.py
│   └── most_common.py
├── quality/        # 代码质量校验
│   └── quality.toml
├── structure/      # 项目结构校验
└── criteria.py     # 评分规则配置
```

**特点**：
- 支持多维度加权评分
- 内置常见代码质量检查规则
- 可扩展性强，支持自定义校验规则

### 4.3 LLM 裁判模式
**适用场景**：主观类任务、开放式问题、长文本生成等难以用规则校验的场景
**实现方式**：使用 LLM 作为裁判，评估输出质量
**示例**：`llm-judge-example` 和 `aa-lcr` 任务

```python
# llm_judge.py
response = client.messages.create(
    model=os.getenv("MODEL_NAME"),
    max_tokens=1024,
    output_config={"format": {"type": "json_schema", "schema": schema}},
    messages=[
        {
            "role": "user",
            "content": f"""Rate how funny this poem is from 0.0 to 1.0.
Poem:
{poem}""",
        }
    ]
)
```

**特点**：
- 支持主观质量评估
- 适用于自然语言生成类任务
- 可以处理复杂的语义匹配和推理验证
- 成本较高，评估速度较慢

### 4.4 自定义脚本模式
**适用场景**：特殊需求的任务，需要自定义校验逻辑
**实现方式**：编写任意可执行脚本（Shell、Python、Bat 等）
**要求**：脚本最终需要将分数写入 `/logs/verifier/reward.txt` 或 `reward.json`

**示例**：
```bash
#!/bin/bash
# 自定义校验逻辑
if [ -f "/app/output.txt" ]; then
    echo 1 > /logs/verifier/reward.txt
else
    echo 0 > /logs/verifier/reward.txt
fi
```

## 五、基准测试适配器校验方案

### 5.1 AA-LCR 长上下文推理基准
**任务类型**：长文档理解与推理
**校验方案**：
1. 代理需要阅读多份总长度约 100k tokens 的文档
2. 回答相关问题，将答案写入 `/workspace/answer.txt`
3. 使用 LLM 裁判对比候选答案与标准答案的一致性
4. 返回 0（错误）或 1（正确）的二元评分

### 5.2 其他基准测试适配器
Harbor 支持 50+ 种主流基准测试，常见的校验模式包括：
- **SWE 系列**：单元测试 + 集成测试验证代码修复正确性
- **代码生成类**：功能测试 + 静态代码分析
- **推理类**：标准答案匹配 + LLM 语义校验
- **多模态类**：输出内容与期望的相似度评估

## 六、多步任务校验

### 6.1 多步任务结构
```
hello-multi-step-simple/
├── task.toml          # 任务总配置，定义步骤列表
├── steps/
│   ├── create-file/
│   │   ├── instruction.md  # 步骤 1 要求
│   │   ├── tests/          # 步骤 1 校验脚本
│   │   └── solution/       # 步骤 1 参考方案
│   └── append-content/
│       ├── instruction.md  # 步骤 2 要求
│       ├── tests/          # 步骤 2 校验脚本
│       └── solution/       # 步骤 2 参考方案
└── environment/
```

### 6.2 校验流程
1. 每个步骤独立执行代理逻辑
2. 每个步骤完成后独立运行该步骤的校验脚本
3. 只有前一步校验通过，才会执行下一步
4. 最终结果为所有步骤的评分总和或加权平均

## 七、结果输出规范

### 7.1 奖励文件格式
**文本格式（reward.txt）**：
```
1.0
```
仅包含一个数值，表示最终得分。

**JSON 格式（reward.json）**：
```json
{
  "correctness": 0.8,
  "quality": 0.6,
  "performance": 0.9,
  "total": 0.78
}
```
支持多维度评分，每个维度可以有独立的分数。

### 7.2 附加输出
- `ctrf.json`：测试结果的结构化报告（使用 pytest-json-ctrf）
- `grading_details.json`：详细的评分过程信息
- 测试日志和输出文件

## 八、最佳实践

### 8.1 测试脚本编写原则
1. **幂等性**：多次运行测试脚本结果一致
2. **独立性**：测试不依赖外部状态
3. **可解释性**：失败时输出清晰的错误信息
4. **安全性**：测试脚本不包含恶意操作

### 8.2 校验模式选择建议
| 任务类型 | 推荐校验模式 | 优点 |
|---------|------------|-----|
| 代码实现 | 单元测试 / Reward Kit | 精度高、速度快 |
| 开放式问题 | LLM 裁判 | 支持主观评估 |
| 复杂项目 | Reward Kit + 单元测试 | 多维度综合评估 |
| 简单文件操作 | 自定义脚本 | 实现简单、高效 |

### 8.3 性能优化建议
1. 优先使用单元测试等规则化校验，减少 LLM 裁判的使用
2. 测试脚本尽量轻量，避免不必要的依赖安装
3. 对于大规模评估，优先使用支持并行执行的环境

## 九、总结

Harbor 的测试校验系统设计灵活且扩展性强，通过多种校验模式的组合，可以满足从简单代码任务到复杂开放式问题的全场景评估需求。其标准化的任务定义和结果输出格式，使得不同基准测试和不同代理之间的对比评估变得简单高效。
