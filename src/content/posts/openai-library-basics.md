---
title: "OpenAI 库的基础使用"
published: 2026-12-13
description: "用 openai 库向阿里云百炼上的千问模型提问：获取客户端、调用模型、处理结果，以及流式输出与历史消息。"
image: ""
tags: ["Python", "OpenAI", "大模型"]
category: "学习笔记"
draft: false
lang: "zh_CN"
---

本文用 `openai` 这个 Python 库，向阿里云百炼上的千问模型提问。

`openai` 是 OpenAI 官方的 Python SDK，把 HTTP 请求、身份验证这些底层细节封装好了。它发布得早、用起来也顺手，所以现在很多模型服务商（包括阿里云百炼）都提供兼容它的接口。

一次调用分三步：**获取客户端对象 → 调用模型 → 处理结果**。地址决定请求发到哪里，密钥用于验证身份，模型名决定由哪个模型回答。

```bash
pip install openai
```

## 一、获取客户端对象

```python title="获取客户端对象"
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.getenv("DASHSCOPE_API_KEY"),
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
)
```

只用到两个参数：

| 参数 | 作用 |
| --- | --- |
| `api_key` | 服务商提供的密钥，用于验证身份。在百炼控制台创建，形如 `sk-xxxxxxxx` |
| `base_url` | API 接入地址，决定请求发到哪里。百炼的是 `https://dashscope.aliyuncs.com/compatible-mode/v1` |

密钥放环境变量，不写进源文件：

```bash
# Windows PowerShell（当前窗口有效）
$env:DASHSCOPE_API_KEY = "sk-xxxxxxxx"

# macOS / Linux
export DASHSCOPE_API_KEY="sk-xxxxxxxx"
```

`client` 只创建一次，后面的代码都用这一个。

## 二、调用模型

```python title="对应 02OpenAI库的基础使用.py"
response = client.chat.completions.create(
    model="qwen3-max",
    messages=[
        {"role": "system", "content": "你一个精通python编程的专家, 且不说废话简单回答"},
        {"role": "assistant", "content": "好的, 我是一个精通python编程的专家, 你要问什么? "},
        {"role": "user", "content": "你会什么python技能? "}
    ]
)
```

主要参数两个：`model` 选模型，`messages` 是发给模型的消息列表。

`messages` 是一个 list，每个元素是一个字典，含 `role` 和 `content`。角色有三种：

| 角色 | 含义 | 作用 |
| --- | --- | --- |
| `system` | 系统设定 | 设定身份、回答风格等全局规则，影响后续所有交互 |
| `assistant` | 助手回答 | 代表 AI 说过的话，可以手写，也可以是上一轮的真实返回 |
| `user` | 用户输入 | 真正的问题或指令 |

上面例子里的 `system` 同时规定了两件事：身份（python 专家）和风格（不说废话、简单回答）。同一句提问，加不加这条，回答长度差别很大。`assistant` 那条是手写的开场白，模型会顺着它往下接，像对话已经开始。

## 三、处理结果

```python
print(response.choices[0].message.content)
```

`response` 是一个 `ChatCompletion` 对象，结构如下：

```json
{
  "id": "chatcmpl-xxxx",
  "object": "chat.completion",
  "created": 1735689600,
  "model": "gpt-3.5-turbo-0125",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "生成的回复内容"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 50,
    "completion_tokens": 80,
    "total_tokens": 130
  }
}
```

- `choices` 是列表，因为一次请求可以生成多个候选回答（`n` 参数），平时取第 0 个。
- `message.content` 是文本。
- `finish_reason` 是结束原因：`stop` 正常结束，`length` 达到输出上限被截断，`function_call` 表示要调用函数。
- `usage` 是 token 消耗：输入 `prompt_tokens`、输出 `completion_tokens`、合计 `total_tokens`。

回答只出现半句时，先看 `finish_reason`。如果是 `length`，说明输出长度不够，不是模型不会答。

## 四、流式输出

默认调用要等模型生成完再整体返回，长回答时界面会卡住几秒。流式输出是生成一段返回一段。

```python title="对应 03OpenAI库的流式输出.py"
response = client.chat.completions.create(
    model="qwen3-max",
    messages=[
        {"role": "system", "content": "你一个精通python编程的专家, 且不说废话简单回答"},
        {"role": "user", "content": "你会什么python技能? "}
    ],
    stream=True  # 开启流式输出
)

for chunk in response:
    if not chunk.choices:                 # 结束时有一个 choices 为空的包
        continue
    content = chunk.choices[0].delta.content
    if content:                           # 第一个包只带 role，content 为 None
        print(content, end="", flush=True)
```

改动有两处：加参数 `stream=True`；返回值从完整对象变成一个可迭代的流，用 `for` 逐段取。

取值方式也变了。非流式取 `response.choices[0].message.content`，流式取 `chunk.choices[0].delta.content`。`chunk` 是一个数据包，`delta` 是增量，即这一包新生成的几个字，把每包的 `delta.content` 拼起来才是完整回答。

循环里两个判断不能省。第一个包通常只含 `{"role": "assistant"}`，没有 `content`；结束时还会来一个 `choices` 为空列表的包。不判断会拿到 `None` 或触发 `IndexError`。

`print` 的两个参数也有用：`end=""` 去掉每次打印的换行，文字才能连成一句；`flush=True` 让输出立即刷新，否则缓冲区会攒一批才吐一次，没有打字机效果。

## 五、附带历史消息

`messages` 是列表，可以放入多条历史，模型会把它们当作此前对话的内容。

```python title="对应 04OpenAI库附带历史消息调用模型.py"
response = client.chat.completions.create(
    model="qwen3-max",
    messages=[
        {"role": "system", "content": "你ai助手, 且不说废话简单回答"},
        {"role": "user", "content": "小明有两个宠物? "},
        {"role": "assistant", "content": "好的"},
        {"role": "user", "content": "小红有6个宠物"},
        {"role": "assistant", "content": "好的"},
        {"role": "user", "content": "总共有多少宠物? "}
    ],
    stream=True
)
```

最后一句没提小明也没提小红，但前面两轮对话都在 `messages` 里，模型能算出 2 + 6 = 8。

模型本身没有记忆，每次请求都是独立推理。所谓“记住前面的话”，是把历史每次都重新发一遍。

上面两条 `"assistant": "好的"` 是手写的。真实项目里，历史要用模型上一轮的真实返回：

```python
messages.append({"role": "assistant", "content": response.choices[0].message.content})
```

流式输出时，要等 `delta.content` 拼接完再 append。另外，历史是每次完整重发的，聊到第 20 轮，前 19 轮内容都在这一次请求里重新计费、重新占用上下文窗口。对话越长越慢越贵，最终会超出模型上限。生产环境要把消息存到文件或数据库，每次只带相关的一部分。

## 六、小结

| 步骤 | 要点 |
| --- | --- |
| 获取客户端对象 | `OpenAI(api_key=..., base_url=...)`，密钥走环境变量 |
| 调用模型 | `client.chat.completions.create(model=..., messages=...)` |
| 处理结果 | 非流式取 `message.content`，流式取 `delta.content` |
| 三个角色 | `system` 定规则、`assistant` 是 AI 的话、`user` 是我的话 |
| 历史消息 | 模型没有记忆，每次把 `messages` 完整发一遍 |

## 附：带思考过程的模型

百炼的深度思考模型会把推理过程一并输出，形式是流里的 `reasoning_content` 字段。

```python title="对应 01测试APIKEY的使用.py"
completion = client.chat.completions.create(
    model="qwen3-max",
    messages=[{"role": "user", "content": "你是谁"}],
    extra_body={"enable_thinking": True},
    stream=True
)

is_answering = False  # 是否已进入正式回复
print("\n" + "=" * 20 + "思考过程" + "=" * 20)
for chunk in completion:
    if not chunk.choices:
        continue
    delta = chunk.choices[0].delta
    if hasattr(delta, "reasoning_content") and delta.reasoning_content is not None:
        if not is_answering:
            print(delta.reasoning_content, end="", flush=True)
    if hasattr(delta, "content") and delta.content:
        if not is_answering:
            print("\n" + "=" * 20 + "完整回复" + "=" * 20)
            is_answering = True
        print(delta.content, end="", flush=True)
```

`extra_body={"enable_thinking": True}` 是百炼专有的开关，不属于 OpenAI 标准协议，所以通过 `extra_body` 透传。思考内容在 `delta.reasoning_content`，正式回答在 `delta.content`，两者在同一流里先后到达。`is_answering` 用来在第一次看到 `content` 时打印分隔线并切换到回复阶段，否则两部分会交替刷屏。
