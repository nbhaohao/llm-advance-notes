# Prompt Caching 学习笔记

## 一、什么是 Prompt Caching

Prompt Caching（提示缓存）是大模型 API 提供的一种推理优化功能，允许缓存提示中重复使用的部分，在后续请求中显著降低成本和延迟。

- **成本**：缓存命中约为正常输入价格的 **10%**（写入约 1.25 倍）
- **延迟**：长上下文场景下响应速度大幅提升
- **TTL**：Anthropic 默认 5 分钟，每次命中自动续期；也支持 1 小时扩展缓存

---

## 二、底层原理（关键！）

### 大模型处理输入的完整流程

```
用户输入文本
    ↓
① Tokenization（分词）       "你好世界" → [你好, 世界] → [101, 202]
    ↓
② Embedding（词向量化）      [101, 202] → [[0.1, 0.3, ...], [0.5, 0.2, ...]]
    ↓                       每个 token 变成一个高维向量
③ Transformer 多层计算       经过几十层注意力计算，产生 KV Cache
    ↓                       ← Prompt Caching 缓存的就是这一步！
④ 输出层 + Decode            逐 token 生成回复
    ↓
⑤ Detokenization             token ID → 文本
    ↓
返回给用户
```

### 推理的两个阶段

1. **Prefill（预填充）**：处理完整输入，算出每层 KV 向量 —— **慢、贵**
2. **Decode（解码）**：基于 KV 向量逐 token 生成 —— 相对快

Prompt Caching 的本质：**把 Prefill 阶段产生的 KV Cache 存下来，下次遇到相同前缀直接复用，跳过 Prefill**。

### 重要澄清：Embedding 的两种含义

| 含义 | 位置 | 说明 |
|---|---|---|
| 模型内部的 Embedding 层 | 推理流程第 ② 步 | 每次推理必经，极快，不需要缓存 |
| Embedding API（独立服务） | 专门的向量化服务 | 把整段文本压缩成一个固定向量，用于相似度搜索 |

**两者不是一回事**。Prompt Caching 缓存的既不是 tokens，也不是 embedding 向量，而是第 ③ 步经过多层 Transformer 后的 **KV Cache**。

---

## 三、命中的硬性条件

1. **前缀一字不差**（包括空格、标点、模型版本）
2. **同一个 organization / API key 所属组织**
3. **缓存未过期**（默认 5 分钟，命中续期）
4. **超过最小长度**：Sonnet/Opus 1024 tokens，Haiku 2048 tokens

---

## 四、工程设计黄金法则

**"稳定的放前面，变化的放后面"**

```
[系统提示 + 工具定义 + 公共知识库]  ← 缓存(所有用户共享)
         ↓
[用户级上下文 / 个人文档]            ← 可选缓存(单用户专属)
         ↓
[会话历史 + 当前问题]               ← 不缓存
```

- 最多 **4 个缓存断点**
- 按"从共享到私有"的层级放置

### 代码示例

```python
import anthropic
client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-sonnet-4-5",
    max_tokens=1024,
    system=[
        {
            "type": "text",
            "text": "你是一位专业的文档分析助手。"
        },
        {
            "type": "text",
            "text": long_document,
            "cache_control": {"type": "ephemeral"}  # 👈 缓存断点
        }
    ],
    messages=[
        {"role": "user", "content": "这篇文档讲了什么？"}
    ]
)

# 查看缓存情况
print("缓存写入:", response.usage.cache_creation_input_tokens)
print("缓存命中:", response.usage.cache_read_input_tokens)
```

---

## 五、多用户 SaaS 场景

### 核心结论

- 同一 API key 下，**所有用户共享缓存池**（这是收益，不是问题）
- **数据隔离是天然的**：命中别人的缓存只是复用计算，不会看到原始内容
- **不同 organization 之间不共享**缓存

### 设计模式

```python
system=[
    {"type": "text", "text": "公共系统提示..."},
    {
        "type": "text",
        "text": "<公共知识库>",
        "cache_control": {"type": "ephemeral"}   # 断点 1：所有用户共享
    },
    {
        "type": "text",
        "text": f"<用户 {user_id} 的私人文档>",
        "cache_control": {"type": "ephemeral"}   # 断点 2：该用户专属
    }
]
```

### 关键原则

**用户专属信息（user_id、用户名、时间戳）必须放在缓存断点之后**，否则：
- 每个用户前缀都不同 → 缓存永远不命中
- 或者污染缓存池

```python
# ❌ 错误：用户名在缓存前缀里
system = f"你在为{user_name}服务。\n<长文档>"

# ✅ 正确：个性化内容放在 messages 里
system = [
    {"type": "text", "text": "<长文档>", "cache_control": {"type": "ephemeral"}},
]
messages = [{"role": "user", "content": f"我是{user_name}，问题是：..."}]
```

---

## 六、Embedding vs Completion 服务

| 特性 | Embedding 服务 | Completion 服务 |
|---|---|---|
| 用途 | 文本 → 固定长度向量 | 生成文本回复 |
| 是否有 Prompt Caching | ❌ 服务端无 | ✅ 有 |
| 计算模式 | 一次 Prefill 得向量 | Prefill + 多步 Decode |
| 缓存建议 | 应用层自己存向量即可 | 用好服务端缓存可大幅省钱 |
| 多用户影响 | 天然隔离 | 需合理设计提示结构 |

### 为什么 Embedding 不需要 Prompt Caching

- Embedding 只需一次 Prefill，没有 Decode 阶段
- 每段文本都不同，没有"前缀复用"场景
- 结果是确定的，应用层缓存向量即可（存向量数据库）

---

## 七、和 Tool Calling 的类比

| 特性 | Tool Calling | Prompt Caching |
|---|---|---|
| 需要模型训练支持 | ✅ | ❌（架构层面支持） |
| 需要推理基础设施支持 | ✅ | ✅ |
| 需要 API 层暴露接口 | ✅ | ✅ |
| 各厂商实现不同 | ✅ | ✅ |

**各家支持情况**：
- **Anthropic**：手动 `cache_control` 标记，5 分钟 / 1 小时 TTL
- **OpenAI**：自动缓存，超过 1024 tokens 前缀自动生效
- **Gemini**：显式 `CachedContent` API
- **DeepSeek**：自动缓存，命中价格降到 10%
- **开源**：vLLM、SGLang 支持 Prefix Caching

---

## 八、容易踩的坑

1. ❌ 把 `user_id`、时间戳、用户名放进缓存前缀 → 永远不命中
2. ❌ 以为换个模型缓存还在 → KV 向量和模型强绑定，不能跨模型
3. ❌ 以为缓存能永久存 → 默认 5 分钟 TTL
4. ❌ 提示长度低于最小值 → 不会生成缓存
5. ❌ 修改了缓存前缀里的任何字符（包括空格）→ 全部失效

---

## 九、一句话总结

> Prompt Caching 是一种"复用模型中间计算状态（KV Cache）"的推理优化，
> 核心是**让稳定的长前缀只算一次、被所有请求反复用**，
> 工程上的关键就是设计好提示的**分层结构**：稳定的放前，变化的放后。