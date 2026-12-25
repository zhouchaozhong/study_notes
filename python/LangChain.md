# LangChain学习笔记

### 模型的初始化

> **初始化参数解析**
>
> | 参数           | 类型  | 说明                                                         | 默认值 |
> | -------------- | ----- | ------------------------------------------------------------ | ------ |
> | model          | str   | 使用的特定提供商的模型名称(必需)。比如：openai:gpt-4o、groq:gemma2-9b-it | 无     |
> | model_provider | str   | 模型提供商名称                                               | 无     |
> | api_key        | str   | API 密钥。如果不提供，会从环境变量中读取（如DEEPSEEK_API_KEY ） | None   |
> | base_url       | str   | 大模型供应商API请求地址。                                    | None   |
> | temperature    | float | 控制输出随机性，范围 0.0-2.0，温度越高输出越随机。( 0.0 ：最确定性，输出几乎不变；1.0 ：平衡创造性和一致性；2.0 ：最随机，最有创造性；需要确定的输出结果，如科学计算，代码生成就把这个值调低，需要更大的创造性，如：创意广告词就调高这个值) | 0.7    |
> | max_tokens     | int   | 限制模型输出的最大 token 数量                                | None   |
> | timeout        | float | 超时时间（秒），超时未响应，请求会被取消。                   | None   |
> | max_retries    | int   | 请求失败（如网络问题、速率限制）时的最大重试次数             | 6      |
>
> 代码示例：
>
> .env配置文件
>
> ```env
> # deepseek官方配置信息
> DEEPSEEK_API_KEY=sk-a8bc7c857893d6b5f7b6afb657ba1f8696663d6cf003250b9576e60834b6d268
> DEEPSEEK_BASE_URL=https://flashcoding.ai/v1
> ```
>
> main.py
>
> ```python
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> # 加载配置文件
> load_dotenv(override=True)
> API_KEY = os.getenv("DEEPSEEK_API_KEY")
> BASE_URL = os.getenv("DEEPSEEK_BASE_URL")
> model = init_chat_model(
>     model="deepseek-v4.1-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> response = model.invoke("5+10=?")
> print(response)
> ```
>

### 模型的调用

> 在 LangChain 中，模型调用（Invocation）是指通过特定方法触发大语言模型生成输出的过程。根据不
> 同的应用场景和需求，LangChain 提供了几种核心的调用方式，主要是 invoke() 、 stream() 和
> batch() 方法，以及它们的异步版本 ainvoke() 、 astream() 和 abatch() ，下面将系统地介绍这些方
> 法。
>
> * invoke() ：阻塞式，一次性返回完整结果问答、批处理任务、无需实时反馈的场景。
> * ainvoke() ：非阻塞式，提高系统吞吐量高并发Web应用、IO密集型任务。*
> * stream() ：流式输出，实时返回每个token聊天机器人、长文本生成、需要提升用户体验的交互
>   应用。
> * asteam() ：非阻塞式，提高系统吞吐量高并发Web应用、IO密集型任务。
> * batch() ：批量处理多个输入高并发场景，需要同时处理大量请求。
> * abatch() ：非阻塞式，提高系统吞吐量高并发Web应用、IO密集型任务。

##### invoke

> invoke() 是 LangChain 中最核心的方法，它的工作模式是阻塞式的，即程序会等待模型完全生成整个响
> 应后，再一次性将结果返回给用户。
>
> **invoke的说明**
>
> 简单来说， invoke 方法的作用就是：
>
> 1. 接收你的输入（问题、指令、对话历史等）
> 2. 发送给 LLM 模型（如 GPT-4、Llama、Claude 等）
> 3. 返回模型的响应（文本回复 + 元数据信息）
>
> **基本语法：**
>
> ```python
> response = model.invoke(input, config=None) 
> ```
>
> **参数详解：**
>
> | 参数   | 类型                                 | 说明                                 | 是否必填 | 默认值 |
> | ------ | ------------------------------------ | ------------------------------------ | -------- | ------ |
> | input  | str 、 list[dict] 、list[Message] 等 | 你要发送给模型的内容                 | 必填     | 无     |
> | config | dict                                 | 高级配置（回调函数、元数据、标签等） | 可选     | None   |
>
> **输入参数详解**
>
> invoke方法非常灵活，支持三种形式的输入： 文本输入 、 字典列表 、 消息对象列表 。
>
> 1. 文本输入(最简单)
>
>    简单的一次性问答，直接传入一个问题或指令。
>
>    ✅适用场景：快速测试，不需要保留对话历史的简单生成任务。
>
>    ❌缺点：无法设置系统提示（system prompt），无法传递对话历史
>
> 2. 字典列表(推荐，最灵活)
>
>    创建字典列表组成消息。一条消息通常包含 role（角色） 、 content（内容） 等信息。
>
>    ✅适用场景：可以设置系统提示，表达多轮对话历史，JSON 兼容，易于序列化和网络传输，生产环境
>    推荐。
>
>    ❌缺点：代码稍微多一点（但更清晰）
>
> 3. 消息对象列表
>
>    使用内置的消息类（如 SystemMessage, HumanMessage, AIMessage），将消息对象列表输入模型。
>
>    ✅适用场景：需要类型检查（针对大型项目）、IDE 自动补全的场景
>
>    ❌缺点：代码较长、不如字典简洁、难以序列化（JSON）
>
> **角色说明：**
>
> | 角色      | 英文         | 作用                            | 示例                         |
> | --------- | ------------ | ------------------------------- | ---------------------------- |
> | system    | System       | 设定 AI 的行为、角色、规则      | "你是一个专业的 Python 导师" |
> | user      | Human/User   | 用户的输入/问题                 | "什么是装饰器？"             |
> | assistant | AI/Assistant | AI 的历史回复（用于对话上下文） | "装饰器是一种设计模式..."    |
>
> "user"和 "human"有时可以互换，但遵循你选择的主要模型提供商（如OpenAI）的惯例使用，"user"是最稳妥的做法。
>
> 代码示例：
>
> ```python
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> # 加载配置文件
> load_dotenv(override=True)
> API_KEY = os.getenv("DEEPSEEK_API_KEY")
> BASE_URL = os.getenv("DEEPSEEK_BASE_URL")
> model = init_chat_model(
>     model="deepseek-v4.1-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> # 文本输入
> response = model.invoke("翻译如下汉字为英语：你好世界")
> print(response)
> ```
>
> ```python
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> # 加载配置文件
> load_dotenv(override=True)
> API_KEY = os.getenv("DEEPSEEK_API_KEY")
> BASE_URL = os.getenv("DEEPSEEK_BASE_URL")
> model = init_chat_model(
>     model="deepseek-v4.1-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> # 字典输入
> messages = [
>     {"role":"system","content":"你是一个专业的数学老师"},
>     {"role":"user","content":"帮我解释一下，什么是斐波那契数列"}
> ]
> response = model.invoke(messages)
> print(response)
> ```
>
> ```python
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from langchain_core.messages import SystemMessage, HumanMessage
> # 加载配置文件
> load_dotenv(override=True)
> API_KEY = os.getenv("DEEPSEEK_API_KEY")
> BASE_URL = os.getenv("DEEPSEEK_BASE_URL")
> model = init_chat_model(
>     model="deepseek-v4.1-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> # 消息对象列表
> messages = [
>     SystemMessage(content="你是一个专业的数学老师"),
>     HumanMessage(content="帮我解释一下，什么是斐波那契数列")
> ]
> response = model.invoke(messages)
> print(response)
> ```
>
> **会话记忆**
>
> ```python
> # 会话记忆
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> # 加载配置文件
> load_dotenv(override=True)
> API_KEY = os.getenv("DEEPSEEK_API_KEY")
> BASE_URL = os.getenv("DEEPSEEK_BASE_URL")
> model = init_chat_model(
>     model="deepseek-v4.1-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> conversation = [
>     {"role":"system","content":"你是一个非常友好的AI助手"},
>     {"role":"user","content":"你好，我叫小明"}
> ]
> 
> # 第一次对话
> resp_1 = model.invoke(conversation)
> print(f"AI的回复1：{resp_1.content}")
> 
> # 添加记忆
> conversation.append({"role":"assistant","content":resp_1.content})
> conversation.append({"role":"user","content":"我叫什么名字？"})
> 
> # 第二次对话
> resp_2 = model.invoke(conversation)
> print(f"AI的回复2：{resp_2.content}")
> ```
>
> ```python
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from langchain_core.messages import SystemMessage, HumanMessage, AIMessage
> # 加载配置文件
> load_dotenv(override=True)
> API_KEY = os.getenv("DEEPSEEK_API_KEY")
> BASE_URL = os.getenv("DEEPSEEK_BASE_URL")
> model = init_chat_model(
>     model="deepseek-v4.1-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> # 消息对象列表
> messages = [
>     SystemMessage(content="你是一个专业的数学老师"),
>     HumanMessage(content="帮我解释一下，什么是斐波那契数列")
> ]
> 
> # 第一次对话
> resp_1 = model.invoke(messages)
> print(f"AI的回复1：{resp_1.content}")
> 
> # 添加记忆
> messages.append(AIMessage(content=resp_1.content))
> messages.append(HumanMessage(content="我刚才问了什么问题？"))
> # 第二次对话
> resp_2 = model.invoke(messages)
> print(f"AI的回复2：{resp_2.content}")
> ```
>
> **invoke返回值详细说明**
>
> ```python
> AIMessage(
>   # --- 核心内容 ---
>   content='2 + 3 * 2 = **8**',  # 模型生成的最终文本答案
>   additional_kwargs={
>     'refusal': None# 模型拒绝回答的情况（如触碰安全策略），None 表示正常回答
>  },
>  
>   # --- 响应元数据（API 返回的详细原始数据） ---
>   response_metadata={
>     'token_usage': {
>       'completion_tokens': 15,   # 生成回答消耗的 Token 数（输出）
>       'prompt_tokens': 16,     # 用户输入消耗的 Token 数（输入）
>       'total_tokens': 31,     # 本次交互总共消耗的 Token
>       'completion_tokens_details': {
>         'accepted_prediction_tokens': 0, # 预测性生成的 Token 数
>         'audio_tokens': 0,        # 音频生成消耗（如有）
>         'reasoning_tokens': 0,# 推理模型（如 o1）思考过程消耗的 Token
>         'rejected_prediction_tokens': 0  # 被拒绝的预测 Token
>      },
>       'prompt_tokens_details': {
>         'audio_tokens': 0,  # 输入中的音频 Token 数
>         'cached_tokens': 0  # 命中的缓存 Token 数（能省钱/提速）
>      },
>       # --- 延迟性能监控（单位：毫秒 ms） ---
>       'latency_checkpoint': {
>         'engine_tbt_ms': 4,     # 引擎 Token 间平均间隔时间
>         'engine_ttft_ms': 36,    # 引擎生成首个 Token 的时间
>         'engine_ttlt_ms': 100,   # 引擎生成最后一个 Token 的时间
>         'pre_inference_ms': 86, # 推理前的预处理耗时(安全审核、Token 化等
> 预处理)
>         'service_tbt_ms': 4, # 服务端token与token之间生成的间隔时间，决定
> 了打字机效果是否丝滑。
>         'service_ttft_ms': 280,  # 服务端接收到请求到输出首字的总时间
>         'service_ttlt_ms': 338,   # 服务端完成全部输出的总时间
>         'total_duration_ms': 259,  # 本次请求在系统中记录的总持续时长
>         'user_visible_ttft_ms': 194  # 用户看到第一个字跳出来等待的时间
>      }
>    },
>     'model_provider': 'openai',        # 模型供应商
>     'model_name': 'gpt-5.4-mini-2026-03-17',  # 使用的具体模型版本
>     'system_fingerprint': None,      # 系统指纹，用于追踪模型后端的配置变
> 更
>     'id': 'chatcmpl-DgWobsxhDOqzjqVFwbZYKRnovpEiV', #API层面的响应 ID
>     'service_tier': 'default',   # 服务层级（如按量付费或订阅）
>     'finish_reason': 'stop',   # 停止原因：stop（自然结束）、length（长度受
> 限）
>     'logprobs': None       # 对数概率（通常用于分析词汇选择的可能性）
>  },
>  
>   # --- LangChain 内部标识 ---
>   id='lc_run--019e3659-5ee2-7b62-bc8a-741e27374b43-0',
>   # LangChain 追踪此条运行的唯一 ID
>   # --- 工具调用信息 ---
>   tool_calls=[],       # 正常触发的外部工具调用列表
>   invalid_tool_calls=[],   # 触发失败或格式错误的工具调用
>     # --- 统一消耗元数据（LangChain 标准化后的消耗格式） ---
>   usage_metadata={
>     'input_tokens': 16,   # 输入 Token 数
>     'output_tokens': 15,  # 输出 Token 数
>     'total_tokens': 31,   # 总 Token 数
>     'input_token_details': {
>       'audio': 0,
>       'cache_read': 0   # 从缓存中读取的输入数量
>    },
>     'output_token_details': {
>       'audio': 0,
>       'reasoning': 0   # 包含在输出中的推理 Token
>    }
>  }
> )
> ```
>

##### stream

> **stream()方式的优点：**
>
> * 响应速度更快 — 用户不必等待完整输出
> * 交互体验更流畅 — 尤其在长文本或复杂推理场景下
> * 可实时展示模型思考过程
>
> 代码示例：
>
> ```python
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> 
> # 加载配置文件
> load_dotenv(override=True)
> API_KEY = os.getenv("DEEPSEEK_API_KEY")
> BASE_URL = os.getenv("DEEPSEEK_BASE_URL")
> model = init_chat_model(
>     model="deepseek-v4.1-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> for chunk in model.stream("帮我解释一下，什么是人工智能？"):
>     print(chunk.text, end="",flush=True)
> ```

##### batch

> batch() 方法允许你一次性 发送一组请求 （含多条独立请求），模型会在后台 并行处理 ，然后返回 所
> 有结果的列表 。
> 与逐个顺序调用（invoke）相比，能大幅 减少网络往返开销 和 等待时间 ，显著提升性能、降低成本。
> **适用场景：**文档摘要、批量问答、数据预处理、多样本分类等。
>
> 代码示例：
>
> ```python
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> 
> # 加载配置文件
> load_dotenv(override=True)
> API_KEY = os.getenv("DEEPSEEK_API_KEY")
> BASE_URL = os.getenv("DEEPSEEK_BASE_URL")
> model = init_chat_model(
>     model="deepseek-v4.1-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> messages = [
>     "你好，你是谁？",
>     "2 + 3 * 5 = ?",
>     "中国首都在哪里？"
> ]
> 
> # 批量按顺序返回结果
> # responses = model.batch(messages)
> # for response in responses:
> #     print(response)
> 
> # 按完成顺序接收响应，可能是乱序的
> responses = model.batch_as_completed(messages)
> for response in responses:
>     print(response)
> ```

##### 异步调用

> 在LangChain框架中，异步方法（ainvoke、astream、abatch）与它们的同步版本（invoke、stream、batch）相比，具备如下特点：
>
> * 避免阻塞主线程 ：同步调用会阻塞程序执行，而异步方法让应用程序在等待API响应时保持响应性。
> * 优化资源利用 ：异步操作可以更高效地利用系统资源，减少空闲等待时间
>
> 代码示例：
>
> ```python
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> import asyncio
> import time
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("DEEPSEEK_API_KEY")
> BASE_URL = os.getenv("DEEPSEEK_BASE_URL")
> model = init_chat_model(
>     model="deepseek-v4.1-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> async def demo_async_invoke():
>     print("=== 演示：ainvoke 的异步（非阻塞）效果 ===")
>     start_time = time.perf_counter() # 记录开始时间
>     print("程序开始...")
>     # 1. 创建任务 (Task)
>     print(">>> 发起异步模型调用 (ainvoke)...")
>     async_task = asyncio.create_task(model.ainvoke("用一句话解释人工智能。"))
>     # 2. 并行执行其他任务
>     print(">>> 模型请求已在后台发送，继续执行本地逻辑...")
>     for i in range(3):
>         await asyncio.sleep(1) # 使用异步等待，释放控制权
>         print(f">>> 正在执行第{i + 1}个任务... (已耗时 {time.perf_counter() - start_time:.2f}s)")
>         # 3. 获取模型结果
>         print(">>> 本地任务完成，检查模型状态...")
>         response = await async_task
>         end_time = time.perf_counter()
>         print(f">>> 模型返回: {response.content}")
>         print(f"=== 总运行耗时: {end_time - start_time:.2f}s ===")
> 
> async def main():
>     """主函数"""
>     await demo_async_invoke()
> 
> if __name__ == "__main__":
>     asyncio.run(main())
> ```
>
> ```python
> import asyncio
> import os
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import time
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("DEEPSEEK_API_KEY")
> BASE_URL = os.getenv("DEEPSEEK_BASE_URL")
> model = init_chat_model(
>     model="deepseek-v4.1-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> async def demo_async_stream():
>     """演示异步调用的非阻塞特性"""
>     print("=== 演示：astream 的异步（非阻塞）效果 ===")
>     start_time = time.perf_counter() # 记录开始时间
>     print("程序开始...")
>     # 1. 发起异步流式请求
>     # 注意：此时请求已发出，返回的是一个异步生成器
>     print(">>> 发起异步流式调用 (astream)...")
>     stream_resp = model.astream("请用一句话解释机器学习的基本概念。")
>     # 2. 在等待流式响应的同时，执行其他任务
>     print(">>> 流式请求已发送，程序无需等待，继续执行其他异步任务...")
>     for i in range(3):
>         # 使用 asyncio.sleep 而非 time.sleep
>         # 这允许事件循环在等待时去处理上面的 stream_resp 网络 IO
>         await asyncio.sleep(1)
>         # print(f">>> 正在执行并发任务 {i + 1}... ")
>         print(f">>> 正在执行第{i + 1}个任务... (已耗时 {time.perf_counter() - start_time:.2f}s)")
>     # 3. 现在开始处理流式结果
>     print(">>> 模拟任务已完成，开始读取缓冲区中的流式结果...")
>     end_time = time.perf_counter()
>     print(">>> 流式输出: ", end="", flush=True)
>     async for chunk in stream_resp:
>         # LangChain 的消息块通常通过 .content 获取内容
>         content = chunk.content if hasattr(chunk, 'content') else str(chunk)
>         print(content, end="", flush=True)
> 
>     print("\n>>> 流式输出结束\n")
>     print(f"=== 总运行耗时: {end_time - start_time:.2f}s ===")
> 
> async def main():
>     """主函数"""
>     await demo_async_stream()
> 
> if __name__ == "__main__":
>     asyncio.run(main())
> ```

### 拓展内容

> **美化模型输出响应**
>
> 方法1：pretty_print
>
> ```python
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> 
> # 加载配置文件
> load_dotenv(override=True)
> API_KEY = os.getenv("DEEPSEEK_API_KEY")
> BASE_URL = os.getenv("DEEPSEEK_BASE_URL")
> model = init_chat_model(
>  model="deepseek-v4.1-flash",
>  model_provider="deepseek",
>  api_key=API_KEY,
>  base_url=BASE_URL
> )
> # 文本输入
> response = model.invoke("介绍一下现在人工智能的发展情况")
> response.pretty_print()
> ```
>
> 方法2：使用rich库
>
> ```python
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from rich import print as rprint
> 
> # 加载配置文件
> load_dotenv(override=True)
> API_KEY = os.getenv("DEEPSEEK_API_KEY")
> BASE_URL = os.getenv("DEEPSEEK_BASE_URL")
> model = init_chat_model(
>  model="deepseek-v4.1-flash",
>  model_provider="deepseek",
>  api_key=API_KEY,
>  base_url=BASE_URL
> )
> # 文本输入
> response = model.invoke("介绍一下现在人工智能的发展情况")
> rprint(response)
> ```
>
> **profile模型能力信息**
>
> ```python
> from langchain_openrouter import ChatOpenRouter
> from dotenv import load_dotenv
> from rich import print as rprint
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> model = ChatOpenRouter(
>    model="openai/gpt-4o-mini",
>   # model="deepseek/deepseek-v3.2",
>   temperature=0.7,
>   timeout=30,
>   max_tokens=1000,
>   max_retries=6
> )
> rprint(model.profile)
> ```
>
> 输出信息为：
>
> ```python
> {
> 'max_input_tokens': 128000,
> 'max_output_tokens': 16384,
> 'text_inputs': True,
> 'image_inputs': True,
> 'audio_inputs': False,
> 'video_inputs': False,
> 'text_outputs': True,
> 'image_outputs': False,
> 'audio_outputs': False,
> 'video_outputs': False,
> 'reasoning_output': False,
> 'tool_calling': True,
> 'structured_output': True
> }
> ```
>
> **模型初始化参数**
>
> 举例：
>
> ```python
> from langchain_deepseek import ChatDeepSeek
> print(ChatDeepSeek.model_fields.keys())
> ```
>
> 输出信息为：
>
> ```python
> dict_keys(['name', 'cache', 'verbose', 'callbacks', 'tags', 'metadata', 'custom_get_token_ids', 'rate_limiter', 'disable_streaming', 'output_version', 'profile', 'client', 'async_client', 'root_client', 'root_async_client', 'model_name', 'temperature', 'model_kwargs', 'openai_api_key', 'openai_api_base', 'openai_organization', 'openai_proxy', 'request_timeout', 'stream_usage', 'max_retries', 'presence_penalty', 'frequency_penalty', 'seed', 'logprobs', 'top_logprobs', 'logit_bias', 'streaming', 'n', 'top_p', 'max_tokens', 'reasoning_effort', 'reasoning', 'verbosity', 'tiktoken_model_name', 'default_headers', 'default_query', 'http_client', 'http_async_client', 'http_socket_options', 'stream_chunk_timeout', 'stop', 'extra_body', 'include_response_headers', 'disabled_params', 'context_management', 'include', 'prompt_cache_options', 'service_tier', 'store', 'truncation', 'use_previous_response_id', 'use_responses_api', 'api_key', 'api_base'])
> ```
>
> **模型类的参数构成**
>
> 1.客户端与连接参数
>
> 这类参数决定了代码“怎么连到服务端”，而不是“让模型怎么生成”。
>
> | 参数名                         | 说明                                                         |
> | ------------------------------ | ------------------------------------------------------------ |
> | api_key / openai_api_key       | 鉴权密钥。DeepSeek 通常兼容 OpenAI 接口格式。                |
> | api_base /openai_api_base      | 接口地址（如 [https://api.deepseek.com](https://api.deepseek.com) ） |
> | request_timeout                | 网络请求超时时间。                                           |
> | max_retries                    | 请求失败时的重试次数                                         |
> | http_client /http_async_client | 手动传入 httpx.Client 实例（用于更复杂的网络配置）。         |
> | openai_proxy                   | 代理服务器配置                                               |
> | default_headers /default_query | 每次请求时默认携带的 HTTP Header 或 Query 参数               |
>
> 2、模型推理参数 (Model Inference)
>
> 这些是直接传递给 DeepSeek 模型 API 的参数，决定了 生成内容 的质量和风格
>
> | 参数名                              | 说明                                                      |
> | ----------------------------------- | --------------------------------------------------------- |
> | model_name                          | 指定具体的模型（如 deepseek-chat 或 deepseek-reasoning ） |
> | temperature                         | 采样温度，越高越随机。                                    |
> | top_p                               | 核采样参数                                                |
> | max_tokens                          | 最大输出 token 数                                         |
> | stop                                | 停止符列表                                                |
> | streaming                           | 是否开启流式传输                                          |
> | n                                   | 生成几个候选回复                                          |
> | reasoning                           | 是否启用推理模式                                          |
> | reasoning_effort                    | (DeepSeek R1 特色) 控制思考链（COT）的深度                |
> | presence_penalty /frequency_penalty | 惩罚项(存在惩罚、频率惩罚)，用于减少内容重复              |
> | store                               | 是否存储对话                                              |
> | logit_bias                          | 调整特定词汇出现的概率                                    |
>
> 3、LangChain 框架通用参数
>
> 由 LangChain 的 BaseChatModel 定义，所有其子类ChatXxx 都具备的，用于管理 LangChain 内部的
> 逻辑（如日志、回调、元数据），仅在内部生效。
>
> | 参数名          | 说明                                                   |
> | --------------- | ------------------------------------------------------ |
> | name            | 给模型实例起个名字，用于在 Trace（如 LangSmith）中区分 |
> | verbose         | 是否打印详细日志                                       |
> | callbacks       | 回调处理器，用于集成 LangSmith 或自定义监控。          |
> | tags / metadata | 用于标记该实例的标签和元数据                           |
> | cache           | 是否缓存该模型的请求结果                               |
> | rate_limiter    | LangChain 内部的频率限制器                             |
>
> 4、高级与特定扩展参数
>
> 这类参数通常用于特定场景，或为了保持与 OpenAI 协议的兼容性而存在。
>
> * 底层客户端访问: client , async_client , root_client （这些通常是内部生成的 SDK 实例，不建议在初始化时手动传参）。
> * 透传参数: model_kwargs , extra_body （如果你想传递 DeepSeek API 支持但 LangChain 还没定义的参数，可以写在这里）。
> * 功能开关: disable_streaming , include_response_headers （决定是否在输出中包含Header）。
> * 兼容性参数: openai_organization , service_tier , store （这些多为 OpenAI 遗留参数，DeepSeek 实际使用较少）。
>
> **参数：model_kwargs**
>
> 这里用于存放那些OpenAI Compatible API支持，但LangChain没有直接列出的字段，如用于支持
> Function Call的 tools 字段。LangChain本身没有列出来的字段，但是模型本身支持，那么我们就可以把这些参数声明在model_kwargs参数中
>
> 代码示例如下：
>
> ```python
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> from rich import print as rprint
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> model = init_chat_model(
>   model="deepseek:deepseek-v4-flash",
>   model_kwargs={"tools": [
>    {
>       "type": "function",
>       "function": {
>         "name": "get_weather",
>         "description": "Get weather of a location, the user should
> supply a location first.",
>         "parameters": {
>           "type": "object",
>           "properties": {
>             "location": {
>               "type": "string",
>               "description": "The city and state, e.g. San
> Francisco, CA",
>            }
>          },
>           "required": ["location"]
>        },
>      }
>    },
>  ]}
> )
> # 向模型发送单条数据
> response = model.invoke("你好，今天北京的天气如何")
> # 打印响应
> rprint(response)
> ```
>
> **参数：extra_body**
>
> 这里用于存放模型厂商基于OpenAI API协议扩展的字段。
>
> 代码示例：
>
> ```python
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> from rich import print as rprint
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> model = init_chat_model(
>   model="deepseek:deepseek-v4-flash",
>   extra_body={"thinking": {"type": "enabled"}},
> )
> # 向模型发送单条数据
> response = model.invoke("你好，一句话回答")
> # 打印响应
> rprint(response)
> ```
>
>  **模型调用中config参数**
>
> 在调用模型时（如使用 invoke(), ainvoke(), stream(),batch()等方法时），我们可以传入config参数。
>
> config参数：允许在调用模型时，动态地配置和控制模型的行为，而无需在初始化时就固定所有参数，
> 这为应用带来了极大的灵活性和可维护性。
>
> 代码示例：
>
> ```python
> deepseek_llm.invoke(
>   "你好",
>   config={
>     "run_name": "...",         # 在LangSmith中这次运行会显示为指定名称
>     "tags": ["test", "development"],  # 打上标签便于分类查找
>     "metadata": {"user_id": "123"},   # 记录用户ID
>     "callbacks": [custom_handler],   # 启用自定义回调函数
>     "configurable":{
>          "model": "deepseek-reasoner",  # 配置模型参数
>       "temperature": 0.7,       # 配置温度参数
>       "max_tokens": 100        # 配置最大令牌数
>    }
>  }
> )
> ```
>
> config中支持配置的参数如下：
>
> | 配置项          | 类型                      | 描述                                                         |
> | --------------- | ------------------------- | ------------------------------------------------------------ |
> | run_name        | str                       | 为当前运行设置一个可读的名称。如在LangSmith追踪系统中快速定位和识别不同的运行任务。 |
> | tags            | List[str]                 | 为运行设置标签，用于分类和过滤。如在LangSmith追踪系统中快速定位和识别不同的运行任务。 |
> | callbacks       | List[BaseCallbackHandler] | 设置回调处理器，在运行的不同阶段（开始、流输出、结束等）触发。与一些监控平台（如LangSmith）集成进行深度追踪和调试。 |
> | metadata        | Dict[str,Any]             | 附加任意的键值对元数据。记录本次调用的业务上下文，如{"user_id": "123", "session_id":"abc"} |
> | max_concurrency | int                       | 限制当前可运行对象的最大并发运行数。防止对API接口或本地资源造成过大压力，实现简单的速率限制。 |
> | recursion_limit | int                       | 限制运行时递归调用的最大深度。主要在复杂的工作流（如Agent执行多步工具调用）中，防止出现无限递归循环 |
> | configurable    | Dict[Str,Any]             | 一个万能字典，用于传递其他可配置参数。实现更高级的动态行为，如配置可替代的模型或组件。 |
>
> 说明如下：
>
> * config中参数 run_name 、 tags 、 callbacks 主要用在LangSmith中，用于追踪、筛选和调试。
> * metadata 可以配置用户指定的一些信息，在工作流开发中，当整个流程被包装为Runnable链时，可以将这些参数传递给后续的链节点使用。
> * configurable 中可配置的参数与 init_chat_model 初始化模型参数一样，与在初始化模型时设置的参数（如 temperature=0.7）的关键区别在于：
>   * init_chat_model初始化参数：模型的 默认设置 ，适用于该模型实例的大部分场景。
>   * 运行时 config： 单次调用的特定设置 ，优先级更高，针对本次调用进行的特殊调整。
>
> 代码示例：
>
> ```python
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from rich import print as rprint
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> DEEPSEEK_API_KEY = os.getenv("DEEPSEEK_API_KEY")
> DEEPSEEK_BASE_URL = os.getenv("DEEPSEEK_BASE_URL")
> # 1. 初始化模型
> model = init_chat_model(
>   model="deepseek-v4-flash",
>   model_provider="deepseek",
>   api_key=DEEPSEEK_API_KEY,
>   base_url=DEEPSEEK_BASE_URL,
>   temperature=0.2,
>   max_tokens=500,
>   # 指定可调整参数  要想让下面的config调整生效，这里必须配置可调整的参数
>   configurable_fields=("model", "model_provider", "temperature",
> "max_tokens"),
> )
> # 2. 准备 config 字典
> config = {
>   "run_name": "joke_generation",    # 在LangSmith中这次运行会显示为
> "joke_generation"
>   "tags": ["tag1", "tag2"],      # 打上标签便于分类查找
>   "metadata": {"user_id": "123"},   # 记录用户ID
>   "configurable":{
>     "model": "deepseek-v4-pro",   # 配置模型参数
>     "model_provider": "openai",   # 配置模型提供商参数
>     "temperature": 0.7,       # 配置温度参数
>     "max_tokens": 1000        # 配置最大令牌数
>  }
> }
> # 3. 调用模型并传入config
> response = model.invoke(
>   "1 + 2 = ？",
>   config=config
> )
> rprint(response)
> ```
>

### LangSmith

> **LangSmith概述**
>
> LangSmith 是 LangChain 生态系统中专门用于 LLM（大语言模型）应用调试、监控、评估和管理 的平台。
>
> *  追踪(tracing)：记录每次 LLM 调用的详细信息
> *  监控(monitoring)：实时查看应用性能
> * 调试(debug)：排查问题和优化性能
> *  评估(evaluate)：系统化测试 LLM 应用
>
> 代码示例：
>
> .env
>
> ```python
> # deepseek官方配置信息
> DEEPSEEK_API_KEY=sk-cbc49851900822bf3cf8fbad7982abe86f35590ec1e8d6e5233856ae660b2d07
> DEEPSEEK_BASE_URL=https://flashcoding.ai/v1
> 
> # LangSmith配置信息
> 
> # 是否启用Langsmith监控功能
> LANGSMITH_TRACING=true
> # Langsmith监控WebUI地址
> LANGSMITH_ENDPOINT=https://api.smith.LangChain.com
> # 创建的API_KEY
> LANGSMITH_API_KEY=xxxxxxxxxxxxxx
> # 自定义项目名称，可以在Langsmith WebUI监控页面根据名称查看对应的运行记录
> LANGSMITH_PROJECT="langchain1.5_smith"
> ```
>
> ```python
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> 
> # 加载配置文件
> load_dotenv(override=True)
> API_KEY = os.getenv("DEEPSEEK_API_KEY")
> BASE_URL = os.getenv("DEEPSEEK_BASE_URL")
> model = init_chat_model(
>     model="gpt-6.1-terra",
>     model_provider="openai",
>     api_key=API_KEY,
>     base_url=BASE_URL,
>     temperature=0.2,
>     max_tokens=500,
>     # 指定可调整参数
>     configurable_fields=("model", "model_provider", "temperature","max_tokens"),
> )
> 
> # 2. 准备 config 字典
> config = {
>     "run_name": "joke_generation",# 在LangSmith中这次运行会显示为 "joke_generation"
>     "tags": ["my_tag1", "my_tag2"], # 打上标签便于分类查找
>     "metadata": {
>         "user_id": "shkstart", # 记录用户ID
>         "session_id": "sess_123" # 记录会话ID
>     },
>     "configurable": {
>         "model": "gpt-6", # 配置模型参数
>         "model_provider": "openai", # 配置模型提供商参数
>         "temperature": 0.7, # 配置温度参数
>         "max_tokens": 1000 # 配置最大令牌数
>     }
> }
> # 文本输入
> response = model.invoke("翻译如下汉字为英语：你好世界",config=config)
> print(response)
> ```

### 消息

> **消息的内部结构**
>
> LangChain的消息（Message）对象包含三种字段
>
> * Role：消息所属的角色或类型，如 system 、 user 、 assistant 。
> * Content：消息内容
> * Metadata：（可选）元数据，存储额外信息。如：消息ID、响应时间、token消耗量、消息标签等
>
> **消息的类型**
>
> LangChain定义了很多消息类型，通过 role 区分。常用的有四种。
>
> 1. 系统消息
>
>    也称为系统提示词，用于在对话开始时为模型设定角色、行为准则和上下文背景。它像是给AI助手的一份工作说明书，决定了其回答问题的风格、领域和专业范围。
>
>    ```json
>    {"role": "system", "content": "你是个精通编程的软件架构师"} 
>    ```
>
> 2. 用户消息
>
>    也称为用户提示词，在多轮对话中，它表示用户的一次输入。可以包含简单的文本问题，也可以是复杂的多模态内容（如图片、音频、文档等）。
>
>    ```json
>    {"role": "user", "content": "你好啊~"} 
>    ```
>
> 3. 助手(AI)消息
>
>    代表模型的回复，包括生成的文本、工具调用、元数据等。
>
>    ```json
>    {"role": "assistant", "content": "我也很高兴认识你"} 
>    ```
>
>    ```json
>    {
>      "role": "assistant",
>      "content": "",
>      "tool_calls": [{
>        "name": "get_weather",
>        "args": {"location": "北京"},
>        "id": "call_00_nUD2NC9QRN5Cg1GaoIkBJQ4s"
>     }]
>    }
>    ```
>
> 4. 工具调用消息
>
>    工具调用结果匹配的消息类型。将此消息返回给模型，让模型基于这个结果继续生成回复。在Tools一节详细介绍。
>
>    ```json
>    {"role": "tool", "content": "今天天气很好", "tool_call_id":"call_00_nUD2NC9QRN5Cg1GaoIkBJQ4s"}
>    ```
>
> **消息格式**
>
> LangChain支持两种消息格式
>
> 格式1：JSON格式
>
> 1. 系统消息
>
>    ```json
>    {"role": "system", "content": "你是个善解人意的助手"} 
>    ```
>
> 2. 用户消息
>
>    ```json
>    {"role": "user", "content": "你好啊~"} 
>    ```
>
> 3. 助手消息
>
>    ```json
>    {"role": "assistant", "content": "我也很高兴认识你"} 
>    ```
>
> 4. 工具调用消息
>
>    ```json
>    {"role": "tool", "content": "<工具输出>", "tool_call_id":"call_00_nUD2NC9QRN5Cg1GaoIkBJQ4s"}
>    ```
>
> 格式2：对象格式
>
>  1. 系统消息
>
>     ```python
>     SystemMessage(content="你是个善解人意的助手") 
>     ```
>
> 	2. 用户消息
>
>     ```python
>     HumanMessage(content="你好啊~") 
>     ```
>
> 	3. 助手消息
>
>     ```python
>     AIMessage("我也很高兴认识你") 
>     ```
>
> 	4. 工具调用消息
>
>     ```python
>     ToolMessage(
>       content="<工具输出>",
>       tool_call_id="call_00_nUD2NC9QRN5Cg1GaoIkBJQ4s"  # 一定要和AI消息中的调用ID匹配
>     )
>     ```
>
> 代码示例：JSON格式
>
> ```python
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> DEEPSEEK_API_KEY = os.getenv("DEEPSEEK_API_KEY")
> DEEPSEEK_BASE_URL = os.getenv("DEEPSEEK_BASE_URL")
> model = init_chat_model(
>     model="gpt-5.4-mini",
>     model_provider="openai",
>     api_key=DEEPSEEK_API_KEY,
>     base_url=DEEPSEEK_BASE_URL
> )
> # 通过JSON初始化
> messages = [
>     {"role": "system", "content": "你是一个善于给出通俗易懂解释的AI助手"},
>     {"role": "user", "content": "你好"},
>     {"role": "assistant", "content": "你好！我能帮你什么？"},
>     {"role": "user", "content": "什么是机器学习"}
> ]
> response = model.invoke(messages)
> print(response.content)
> ```
>
> 代码示例：对象格式
>
> ```python
> from langchain_core.messages import SystemMessage,HumanMessage,AIMessage
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("DEEPSEEK_API_KEY")
> BASE_URL = os.getenv("DEEPSEEK_BASE_URL")
> model = init_chat_model(
>     model="gpt-6.1-terra",
>     model_provider="openai",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> # 通过JSON初始化
> messages = [
>     SystemMessage("你是一个善于给出通俗易懂解释的AI助手"),
>     HumanMessage("你好"),
>     AIMessage("你好！我能帮你什么？"),
>     HumanMessage("什么是机器学习"),
> ]
> response = model.invoke(messages)
> print(response.content)
> ```
>
> **消息对象字段说明**
>
> content ：消息内容，字段名可以省略
>
> metadata ：元数据字段，可以有很多，自定义
>
> name 和 id 都属于元数据字段，当消息类型相同，对消息进行区分。但不是所有模型都支持这一功能，是否支持取决于模型供应商
>
> 代码示例：
>
> ```python
> HumanMessage(
>     content="Hello!",
>     name="alice",# 可选，用户名
>     id="msg_123",# 可选，message的ID
> )
> ```
>
> **AIMessage参数列表**
>
> content ：模型输出的原始内容，字段名可以省略
>
> response_metadata ：AIMessage特有属性，LLM的响应中附加元数据，根据不同模型会有不同，如可能会包含本次token使用量等信息。
>
> tool_calls ：AIMessage特有属性，表示工具调用信息。当LLM决定调用工具时，在AIMessage 中就会包含这个属性，没有工具调用则为空。结构如下：
>
> ```python
> tool_calls=[
>  {
>     'name': 'get_weather',  // 应调用的工具名
>     'args': {'city': '杭州'},  // 调用工具的参数
>     'id': 'call_00_gIXYOD1Q1OkEXmdDBqXR1578', // 工具调用的唯一标识ID
>     'type': 'tool_call'
>  },
>  {'name': 'get_news',
>   'args': {},
>   'id': 'call_01_jD3phD5PEaIZf0mVLhKt0861',
>   'type': 'tool_call'
>  }
> ]
> ```
>
> tool_calls属性是一个ToolCall 列表，每个ToolCall 是一个字典，包含字段见上。
>
> usage_metadata ：用量信息。
>
> **ToolMessage参数列表**
>
> content ：文件内容
>
> name ：工具名称
>
> tool_call_id ：工具调用唯一ID，ToolMessage必须紧邻匹配的AIMessage，和前者tool_calls中的id一致。
>
> ```python
> ToolMessage(
>   content="<工具输出>",
>   name="get_weather"
>   tool_call_id="call_00_nUD2NC9QRN5Cg1GaoIkBJQ4s"  # 一定要和AI消息中的调用ID匹配
> )
> ```
> 

### content_blocks

> 在 LangChain 1.x 中， content_blocks 是消息对象（BaseMessage）的一项重大升级。它的核心目标是提供一种跨模型供应商、标准化的多模态数据结构。过去，处理图片、音频、甚至是模型生成的“思维链（Reasoning）”内容时，不同供应商（OpenAI,Anthropic, Google 等）的 API 格式各异，导致开发者需要写大量的适配代码。 content_blocks 的出现终结了这种混乱
>
> 代码示例：
>
> ```python
> #%% md
> # 1.content的使用
> 举例1：保存多模态的使用
> 
> 
> #%%
> import base64
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from langchain_core.messages import HumanMessage
> 
> # 加载配置文件
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="gpt-6.1-terra",
>     model_provider="openai",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> def encode_image(image_path,image_type='jpeg'):
>     """将一张本地图片转换成Base64编码的Data URI字符串，方便在文本中嵌入图片数据"""
>     with open(image_path, 'rb') as image_file:
>         # return f"data:image/{image_type};base64,{base64.b64encode(image_file.read()).decode('utf-8')}"
>         return base64.b64encode(image_file.read()).decode('utf-8')
> 
> # 图像路径
> img_path = "1.png"
> # 将图像编码为Base64字符串
> image_data = encode_image(image_path=img_path,image_type='png')
> 
> 
> # content格式，不一定所有模型都适用
> # response = model.invoke([
> #     HumanMessage(
> #         content=[
> #             {"type": "text", "text": "这张图里有什么？"},
> #             {
> #                 "type": "image_url",
> #                 "image_url": {
> #                     "url": image_data  # image_data 是完整的 Data URI
> #                 }
> #             }
> #         ]
> #     )
> # ])
> 
> # 推荐的统一写法 content blocks
> response = model.invoke([
>     HumanMessage(
>         content_blocks=[
>             {'type': 'text', 'text': '这张图里有什么？'},
>             {
>                 'type': 'image',
>                 'base64': image_data,
>                 'mime_type': 'image/png',
>             }
>         ]
>     )
> ])
> print(response.content)
> 
> # content_blocks还可以统一输出格式
> print(response.content_blocks)
> ```
>

### 提示词模板

> **为什么推荐提示词模板？**
>
> 在 LangChain 开发中，构造提示词既可以直接使用 Python 字符串拼接（如 f-string、format() 或+），也可以使用 LangChain 提供的 PromptTemplate 或 ChatPromptTemplate 。
>
> 代码示例：
>
> ```python
> #%% md
> # 提示词模板
> #%%
> from langchain_core.prompts import PromptTemplate
> from langchain_core.prompts import ChatPromptTemplate
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> 
> # 加载配置文件
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="gpt-6.1-terra",
>     model_provider="openai",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> topic = "Python"
> difficulty = "初学者"
> template = PromptTemplate.from_template(
>     "你是一个{difficulty}级别的编程导师。请用简单易懂的语言解释{topic}。"
> )
> # 使用模板生成提示词
> prompt = template.format(difficulty=difficulty, topic=topic)
> response = model.invoke(prompt)
> print(f"AI 回复：{response.content}...\n")
> 
> prompt_template = ChatPromptTemplate([
>     ("system", "你是一个AI开发工程师. 你的名字是 {name}."),
>     ("human", "{user_input}")
> ])
> #调用format()方法，返回字符串
> prompt = prompt_template.invoke({"name":"小布AI", "user_input":"你能帮我做什么?"})
> print(prompt)
> ```
>
> **提示词机制演进**
>
> LangChain 1.0的架构变革中，核心的演进之一体现在 Prompt 机制上：一个结构化的、富含元数据的消息列表已经取代单一字符串，成为与模型交互的标准数据格式。
>
> 1、旧时代：LLM + PromptTemplate（输入与输出均为字符串）
>
> *  模型接口：对应于 LangChain 中的LLM类，主要面向早期的 文本补全模型 。
> * 工作方式：模型接受一个 单一的字符串 作为输人，基于此预测并生成后续的文本内容（文本补全）。
> * Prompt 工具：核心工具是 PromptTemplate 。它的职责是接收一组变量，并通过模板渲染，最终输出一个完整的字符串。
> * 局限性：当我们需要用这种方式模拟多轮聊天时，开发者必须在字符串中手动拼接和伪造对话角色，这种方式不仅导致Prompt 的结构混乱、难以维护，也极易让模型混淆对话的边界与上下文，影响生成质量。
>
> 2、新时代：ChatModel+ChatPromptTemplate（输入与输出均为消息列表）
>
> * 模型接口：对应 LangChain 1.0 的主流接口 ChatModel。
> * 工作方式：现代聊天模型 API 已原生 支持角色概念 。它们不再接受单一字符串，而是要求输入 一个结构化的消息列表 。为构建复杂、可靠的多轮对话智能体系统奠定了坚实的基础。
> * Prompt 工具： ChatPromptTemplate 因此成为LangChain 1.0 中最核心的 Prompt工具。它的职责是接收变量，并输出一个 List「BaseMessage］（消息列表），该列表可直接传递给聊天模型。
>
> 二者对比：
>
> | 特性     | PromptTemplate | ChatPromptTemplate      |
> | -------- | -------------- | ----------------------- |
> | 输出格式 | 纯文本字符串   | 消息列表                |
> | 角色支持 | ❌ 无           | ✅ system/user/assistant |
> | 对话历史 | ❌ 不支持       | ✅ 支持                  |
> | 适用场景 | 简单提示       | 聊天、对话、多轮交互    |
>
> **ChatPromptTemplate的使用**
>
> 代码示例：
>
> ```python
> #  方法1 调用from_messages()方法
> chat_prompt_template = ChatPromptTemplate.from_messages([
>     ("system", "你是一个友好的AI助手. 你的名字是 {name}."),
>     ("user", "你好，最近怎么样？"),
>     ("assistant", "你好，最近一切都很好。"),
>     ("user", "{user_input}"),
> ])
> 
> # 调用
> result = chat_prompt_template.invoke({"name":"小布", "user_input":"2 + 2 = ?"})
> print(result)
> 
> #  方法2 使用实例初始化方法
> prompt_template = ChatPromptTemplate([
>     ("system", "你是一个友好的AI助手. 你的名字是 {name}."),
>     ("user", "你好，最近怎么样？"),
>     ("assistant", "你好，最近一切都很好。"),
>     ("user", "{user_input}"),
> ])
> 
> # 调用
> prompt = chat_prompt_template.invoke({"name":"小布", "user_input":"2 + 2 = ?"})
> print(prompt)
> ```
>
> **模板调用的3种方式**
>
> 对比： invoke() 、 format() 、 format_messages()
>
> 方式1：使用 invoke()	返回ChatPromptValue
>
> ```python
> from langchain_core.prompts import ChatPromptTemplate
> #参数类型这里使用的是tuple构成的list
> prompt_template = ChatPromptTemplate([
>   # 字符串 role + 字符串 content
>  ("system", "你是一个AI开发工程师. 你的名字是 {name}."),
>  ("user", "你能开发哪些AI应用?"),
>  ("assistant", "我能开发很多AI应用, 比如聊天机器人, 图像识别, 自然语言处理等."),
>  ("user", "{user_input}")
> ])
> prompt = prompt_template.invoke({"name":"小布", "user_input":"你能帮我做什么?"})
> print(type(prompt))
> print(prompt)
> print(len(prompt.messages))
> ```
>
> 方式2：使用format()	返回字符串
>
> ```python
> from langchain_core.prompts import ChatPromptTemplate
> #参数类型这里使用的是tuple构成的list
> prompt_template = ChatPromptTemplate([
>   # 字符串 role + 字符串 content
>  ("system", "你是一个AI开发工程师. 你的名字是 {name}."),
>  ("user", "你能开发哪些AI应用?"),
>  ("assistant", "我能开发很多AI应用, 比如聊天机器人, 图像识别, 自然语言处理等."),
>  ("user", "{user_input}")
> ])
> #方式1：调用format()方法，返回字符串
> prompt = prompt_template.format(name="小布", user_input="你能帮我做什么?")
> print(type(prompt))
> print(prompt)    
> ```
>
> 方式3：使用format_messages()	返回消息列表
>
> ```python
> from langchain_core.prompts import ChatPromptTemplate
> prompt_template = ChatPromptTemplate([
>   # 字符串 role + 字符串 content
>  ("system", "你是一个AI开发工程师. 你的名字是 {name}."),
>  ("user", "你能开发哪些AI应用?"),
>  ("assistant", "我能开发很多AI应用, 比如聊天机器人, 图像识别, 自然语言处理等."),
>  ("user", "{user_input}")
> ])
> #调用format_messages()方法，返回消息列表
> prompt = prompt_template.format_messages(name="小布", user_input="你能帮我做什么?")
> print(type(prompt))
> print(prompt)
> ```
>
> 结合LLM调用
>
> ```python
> from langchain_core.prompts import ChatPromptTemplate
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> 
> # 加载配置文件
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="gpt-6.1-terra",
>     model_provider="openai",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> #  方法1 调用from_messages()方法
> chat_prompt_template = ChatPromptTemplate.from_messages([
>     ("system", "你是一个友好的AI助手. 你的名字是 {name}."),
>     ("user", "你好，最近怎么样？"),
>     ("assistant", "你好，最近一切都很好。"),
>     ("user", "{user_input}"),
> ])
> 
> # 调用
> prompt_value = chat_prompt_template.invoke({"name":"小布", "user_input":"2 + 2 = ?"})
> output = model.invoke(prompt_value)
> print(output.content)
> ```
>
> **ChatPromptTemplate的参数类型**
>
> 类型1：str列表类型	列表参数格式是str类型（不推荐），因为默认角色都是**user**
>
> ```python
> #1.导入相关依赖
> from langchain_core.prompts import ChatPromptTemplate
> # 2.定义聊天提示词模版
> chat_template = ChatPromptTemplate.from_messages(
> [
>   "Hello, {name}!"  # 等价于 ("user", "Hello, {name}!")
>  ]
> )
> # 3. 使用invoke执行
> messages = chat_template.invoke({"name":"小布"})
> # 4.打印格式化后的聊天提示词模版内容
> print(messages)
> ```
>
> 类型2：tuple列表类型	列表参数格式是元组类型
>
> ```python
> # 示例: 元组形式的消息
> prompt = ChatPromptTemplate.from_messages([
>  ("system", "你的名字是{name}."),
>  ("user", "很高兴认识你"),
> ])
> print(prompt.invoke({"name":"小布"}))
> ```
>
> 类型3：dict列表类型	列表参数格式是dict类型
>
> ```python
> # 示例: 字典形式的消息
> prompt = ChatPromptTemplate.from_messages([
>  {"role": "system", "content": "你的名字是{name}."},
>  {"role": "user", "content":"很高兴认识你"},
> ])
> print(prompt.invoke({"name":"小布"}))
> ```
>
> 类型4：Message列表类型
>
> ```python
> from langchain_core.messages import SystemMessage,HumanMessage
> chat_prompt_template = ChatPromptTemplate.from_messages([
>   SystemMessage(content="我是一个贴心的智能助手"),
>   HumanMessage(content="我的问题是:人工智能英文怎么说？")
> ])
> messages = chat_prompt_template.invoke({})
> print(messages)
> print(type(messages))
> ```
>
> 注意：在XxxMessage中不能有占位符。即：
>
> ```python
> from langchain_core.messages import SystemMessage,HumanMessage
> chat_prompt_template = ChatPromptTemplate.from_messages([
>   SystemMessage(content="我是一个贴心的智能助手"),
>   HumanMessage(content="我的问题是:{word}英文怎么说？")
> ])
> messages = chat_prompt_template.invoke({"word":"人工智能"})
> print(messages)
> print(type(messages))
> ```
>
> 类型5：MessagePromptTemplate列表类型
>
> LangChain提供不同类型的MessagePromptTemplate。最常用的是SystemMessagePromptTemplate 、 HumanMessagePromptTemplate 和AIMessagePromptTemplate ，分别创建系统消息、人工消息和AI消息。
>
> HumanMessagePromptTemplate，专用于生成 用户消息（HumanMessage） 的模板类
>
> * 模板化 ：支持使用变量占位符，可以在运行时填充具体值
> * 格式化 ：能够将模板与输入变量结合生成最终的聊天消息
> * 输出类型 ：生成 HumanMessage 对象（ content + role="human" ）
> * 设计目的 ：简化用户输入消息的模板化构造，避免重复定义角色
>
> SystemMessagePromptTemplate、AIMessagePromptTemplate：类似于上面，不再赘述
>
> 代码示例：
>
> ```python
> # 导入聊天消息类模板
> from langchain_core.prompts import ChatPromptTemplate,HumanMessagePromptTemplate, SystemMessagePromptTemplate
> # 创建消息模板
> system_message_prompt = SystemMessagePromptTemplate.from_template("你是一个{role}")
> human_message_prompt = HumanMessagePromptTemplate.from_template("给我解释{concept}，用浅显易懂的语言")
> # 组合成聊天提示模板
> chat_prompt = ChatPromptTemplate.from_messages([
>   system_message_prompt,
>   human_message_prompt
> ])
> # 格式化提示
> formatted_messages = chat_prompt.invoke({"role":"物理学家","concept":"相对论"})
> print(formatted_messages)
> ```
>
> 类型6：BaseChatPromptTemplate列表类型
>
> 使用 BaseChatPromptTemplate，可以理解为ChatPromptTemplate里嵌套了ChatPromptTemplate。
>
> 举例1：带参数
>
> ```python
> from langchain_core.prompts import ChatPromptTemplate
> # 使用 BaseChatPromptTemplate（嵌套的 ChatPromptTemplate）
> nested_prompt_template1 = ChatPromptTemplate.from_messages([
>     ("system", "我是一个人工智能助手，我的名字叫{name}")
> ])
> nested_prompt_template2 = ChatPromptTemplate.from_messages([
>  ("human", "很高兴认识你,我的问题是{question}")
> ])
> prompt_template = ChatPromptTemplate.from_messages([
>   nested_prompt_template1,nested_prompt_template2
> ])
> prompt_template.invoke({"name":"小布","question":"你为什么这么帅？"})
> ```
>
> 举例2：不带参数
>
> ```python
> from langchain_core.prompts import ChatPromptTemplate
> # 使用 BaseChatPromptTemplate（嵌套的 ChatPromptTemplate）
> nested_prompt_template1 = ChatPromptTemplate.from_messages([("system", "我是一个人工智能助手")])
> nested_prompt_template2 = ChatPromptTemplate.from_messages([("human", "很高兴认识你")])
> prompt_template = ChatPromptTemplate.from_messages([
>   nested_prompt_template1,nested_prompt_template2
> ])
> prompt_template.invoke({})
> ```
>
> 举例3：综合使用
>
> ```python
> from langchain_core.prompts import (
>   ChatPromptTemplate,
>   SystemMessagePromptTemplate,
>   HumanMessagePromptTemplate,
> )
> from langchain_core.messages import SystemMessage, HumanMessage
> # 示例 1: 使用 BaseMessage（已实例化的消息）
> system_msg = SystemMessage(content="你是一个AI工程师。")
> human_msg = HumanMessage(content="你好！")
> # 示例 2: 使用 BaseMessagePromptTemplate
> system_prompt = SystemMessagePromptTemplate.from_template("你是一个{role}.")
> human_prompt = HumanMessagePromptTemplate.from_template("{user_input}")
> # 示例 3: 使用 BaseChatPromptTemplate（嵌套的 ChatPromptTemplate）
> nested_prompt = ChatPromptTemplate.from_messages([("system", "嵌套提示词")])
> prompt = ChatPromptTemplate.from_messages([
>   system_msg,   # MessageLike (BaseMessage)
>   human_msg,    # MessageLike (BaseMessage)
>   system_prompt,  # MessageLike (BaseMessagePromptTemplate)
>   human_prompt,  # MessageLike (BaseMessagePromptTemplate)
>   nested_prompt,  # MessageLike (BaseChatPromptTemplate)
> ])
> prompt.invoke({"role":"人工智能专家","user_input":"介绍一下大模型的应用场景"})
> ```
>

### 部分变量预填充

> 预填充某些固定不变的变量，创建模板的变体。
>
> ```python
> from langchain_core.prompts import ChatPromptTemplate
> 
> # 原始模板
> template = ChatPromptTemplate.from_messages([
>     ("system","你是{role},目标用户是{audience}"),
>     ("user","{task}")
> ])
> 
> # 普通做法
> result1 = template.invoke({"role":"导游","audience":"游客","task":"介绍一下杭州西湖"})
> result2 = template.invoke({"role":"导游","audience":"游客","task":"介绍一下南岳衡山"})
> print(result1)
> print(result2)
> 
> # 优化过后的做法，预填充部分变量，剩下的变量实现阶段再填充
> final_template = template.partial(role="导游",audience="游客")
> result3 = final_template.invoke({"task":"介绍一下九寨沟"})
> print(result3)
> ```

### 消息占位符

> 当你不确定消息提示模板使用什么角色，或者希望在格式化过程中 插入消息列表 时，该怎么办？ 这就需要使用消息占位符，负责在特定位置添加消息列表。
>
> 使用场景：多轮对话系统存储历史消息以及Agent的中间步骤处理此功能非常有用。
>
> ```python
> from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
> template = ChatPromptTemplate.from_messages([
>     ("system","我是一个AI助手"),
>     ("placeholder","{conversation}")
> ])
> 
> result = template.invoke({
>     "conversation":[
>         ("user","你好，请问明天的天气如何？"),
>         ("assistant","明天的天气晴朗，温度适宜，适合出行。"),
>         ("user","后天的天气怎么样？")
>     ]
> })
> print(result)
> 
> # 第二种方式
> template1 = ChatPromptTemplate.from_messages([
>     ("system","我是一个AI助手"),
>     MessagesPlaceholder(variable_name="conversation")
> ])
> result1 = template1.invoke({
>     "conversation":[
>         ("user","你好，请问明天的天气如何？"),
>         ("assistant","明天小雨转中雨，不适宜出行"),
>         ("user","好的，谢谢！")
>     ]
> })
> print(result1)
> ```
>
> 存储对话历史内容
>
> ```python
> from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
> prompt_template = ChatPromptTemplate.from_messages([
>    ("system", "你是一个非常友好的AI助手"),
>     MessagesPlaceholder(variable_name="history"),
>    ("human", "{question}")
>  ])
> prompt_template.invoke({
>     "history": [
>         ("human", "5 + 2 = ?"),
>         ("ai", "5 + 2 = 7")
>    	],
>     "question": "结果再乘以4呢？"
>  })
> ```

### 可复用模板库

> 在实际项目中，建议创建模板库。
>
> 举例1：
> templates.py文件声明如下
>
> ```python
> from langchain_core.prompts import ChatPromptTemplate
> class PromptLibrary:
>   """可复用的提示词模板库"""
>   TRANSLATOR = ChatPromptTemplate.from_messages([
>    ("system", "你是专业翻译，精通{source_lang}和{target_lang}"),
>    ("user", "翻译以下文本：\n{text}")
>  ])
>   CODE_REVIEWER = ChatPromptTemplate.from_messages([
>    ("system", "你是{language}代码审查专家，重点关注{focus}"),
>    ("user", "审查代码：\n```{language}\n{code}\n```")
>  ])
>   SUMMARIZER = ChatPromptTemplate.from_messages([
>    ("system", "你是内容摘要专家"),
>    ("user", "将以下内容总结为{num}个要点：\n{content}")
>  ])
>   TUTOR = ChatPromptTemplate.from_messages([
>    ("system", "你是{subject}导师，学生水平：{level}"),
>    ("user", "{question}")
>  ])
> ```
>
> 其它文件中使用：
>
> ```python
> from templates import PromptLibrary
> messages = PromptLibrary.TRANSLATOR.format_messages(
>   source_lang="英语",
>   target_lang="中文",
>   text="Hello World"
> )
> ```

### 模板组合

> 将多个模板片段组合成复杂的提示词。
> 方法 1：字符串组合
>
> ```python
> # 定义可复用的部分
> role_part = "你是一个{domain}专家。"
> style_part = "回答风格：{style}。"
> constraint_part = "限制：{constraint}。"
> # 组合
> full_system = role_part + style_part + constraint_part
> template = ChatPromptTemplate.from_messages([
>  ("system", full_system),
>  ("user", "{question}")
> ])
> ```
>
> 方法 2：使用 + 运算符
>
> ```python
> template1 = ChatPromptTemplate.from_messages([
>  ("system", "你是助手")
> ])
> template2 = ChatPromptTemplate.from_messages([
>  ("user", "{input}")
> ])
> # 组合（LangChain 1.0 支持）
> combined = template1 + template2
> ```
>

### Tools

##### Tools调用

> 在LangChain中，工具（Tools）实际上是指明确定义了输入和输出的 可调用函数 。因此， 工具调用(Tool Calling) 也被称为 函数调用(Function Calling) 。
>
> 具体有两种调用方式：
>
> 方式1：直接调用（测试用）
>
> ```python
> from langchain_core.tools import tool
> @tool
> def get_weather(city: str) -> str:
>     """
>     获取指定城市的天气信息
>     参数:
>     city: 城市名称，如"北京"、"上海"
>     返回:
>     天气信息字符串
>     """
>     # 你的实现
>     return city + "晴天，温度 15°C"
> 
> # 使用 .invoke() 方法
> result = get_weather.invoke({"city": "北京"})
> print(result)
> ```
>
> 方式2：绑定到模型（主流)
>
> 这种方式，让AI来调用，开发中使用。
>
> ```python
> from langchain.chat_models import init_chat_model
> from langchain_core.tools import tool
> from dotenv import load_dotenv
> import os
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="gpt-6.1-terra",
>     model_provider="openai",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> # 定义工具
> @tool
> def get_weather(city: str) -> str:
>     """获取指定城市的天气"""
>     # 你的实现
>     return "晴天，温度 15°C"
> 
> # 绑定工具
> model_with_tools = model.bind_tools([get_weather])
> # AI 可以决定是否调用工具
> response = model_with_tools.invoke("北京天气如何？")
> # response = model_with_tools.invoke("2 + 3 = ？")
> # 检查 AI 是否要调用工具
> if response.tool_calls:
>     print("AI 想调用工具：", response.tool_calls)
> else:
>     print("AI 直接回答：", response.content)
> ```
>
> **从Message流转看工具的调用**
>
> 参考1：不使用@tool修饰
>
> ```python
> from langchain.chat_models import init_chat_model
> from langchain.messages import HumanMessage, ToolMessage
> from dotenv import load_dotenv
> import os
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="gpt-6.1-terra",
>     model_provider="openai",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> def get_weather(city: str):
>     """获取天气的工具"""
>     return f"{city}天气晴朗"
> 
> # 将模型和工具绑定
> model_with_tools = model.bind_tools([get_weather])
> messages = [
>     HumanMessage("今天北京天气如何")
> ]
> # 模型生成调用工具请求
> response = model_with_tools.invoke(messages)
> 
> # 添加AIMessage
> messages.append(response)
> 
> tool_calls = response.tool_calls
> 
> for tool_call in tool_calls:
>     if tool_call["name"] == "get_weather":
>         # 拼接出ToolMessage实例
>         tool_response = ToolMessage(
>             content=get_weather(**tool_call["args"]),
>             tool_call_id=tool_call["id"],
>             name=tool_call["name"]
>         )
>         messages.append(tool_response)
> print("=====================> messages <=====================")
> for msg in messages:
>     msg.pretty_print()
> print("=====================> messages <=====================")
> final_response = model_with_tools.invoke(messages)
> print(f"final_response: \n{final_response}")
> ```
>
> 参考2：使用@tool修饰
>
> ```python
> from langchain.chat_models import init_chat_model
> from langchain.messages import HumanMessage, ToolMessage
> from dotenv import load_dotenv
> import os
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="gpt-6.1-terra",
>     model_provider="openai",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> @tool
> def get_weather(city: str):
>     """获取天气的工具"""
>     return f"{city}天气晴朗"
> 
> # 将模型和工具绑定
> model_with_tools = model.bind_tools([get_weather])
> messages = [
>     HumanMessage("今天北京天气如何")
> ]
> # 模型生成调用工具请求
> response = model_with_tools.invoke(messages)
> 
> # 添加AIMessage
> messages.append(response)
> 
> tool_calls = response.tool_calls
> 
> for tool_call in tool_calls:
>     if tool_call["name"] == "get_weather":
>         # 返回的是ToolMessage类型消息
>         tool_response = get_weather.invoke(tool_call)
>         print(type(tool_response))
>         messages.append(tool_response)
> print("=====================> messages <=====================")
> for msg in messages:
>     msg.pretty_print()
> print("=====================> messages <=====================")
> final_response = model_with_tools.invoke(messages)
> print(f"final_response: \n{final_response}")
> ```
>
> 说明：被 @tool 修饰的函数可以调用 invoke 接收模型返回的入参信息执行函数，并返回ToolMessage 实例，我们不再需要手动拼接 ToolMessage 。

##### 定义工具

> 方式1：不使用@tool
>
> ```python
> from langchain.chat_models import init_chat_model
> from rich import print as rprint
> from dotenv import load_dotenv
> import os
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>  model="gpt-6.1-terra",
>  model_provider="openai",
>  api_key=API_KEY,
>  base_url=BASE_URL
> )
> 
> 
> # 定义工具
> def get_weather(city: str):
>  return f"{city}天气晴朗"
> # 将模型和工具绑定
> model_with_tools = model.bind_tools([get_weather])
> response = model_with_tools.invoke(
>  "今天北京天气如何"
> )
> rprint(response)
> # print(response.tool_calls)
> ```
>
> 方式2：使用@tool装饰器(推荐)
>
> 使用 @tool 装饰器修饰，可以自动将普通 Python 函数转化为智能体可调用的工具。此方式 最直接 ，代码量极少，非常适合快速验证想法或创建参数简单的工具。
>
> 情况1：仅提供docstring信息
>
> ```python
> from langchain_core.utils.function_calling import convert_to_openai_tool
> from langchain.tools import tool
> @tool
> def get_weather(city: str):
>   """
>  天气查询工具
>  """
>   return f"{city}天气晴朗"
> print(convert_to_openai_tool(get_weather))
> ```
>
> @tool 会从 docstring 生成描述信息，同样要求遵循 Google docstring 规范 。如果没有 docstring则报错
>
> 情况2：添加工具描述：description
>
> @tool 的参数 description 可以更改工具描述，优先级高于 docstring 的函数说明
>
> ```python
> from langchain_core.utils.function_calling import convert_to_openai_tool
> from langchain.tools import tool
> from rich import print as rprint
> @tool(description="根据城市名称查询当日天气的工具")
> def get_weather(city: str):
>   """
>  天气查询工具
>  """
>   return f"{city}天气晴朗"
> rprint(convert_to_openai_tool(get_weather))
> ```
>
> 情况3：解析docstring：parse_docstring
>
> 当我们没有向 @tool 传递 description 参数时，默认情况下， tool 会将 docstring 整体视为description ，如下
>
> ```python
> from langchain_core.utils.function_calling import convert_to_openai_tool
> from rich import print as rprint
> @tool
> def get_weather(city: str, units: str = "celsius", include_forecast: bool =
> False) -> str:
>   """
>  获取当日天气，可选择是否同时查询未来五日天气预报
>  Args:
>    city: 城市
>    units: 气温单位，可选：celsius-摄氏度，fahrenheit-华氏度
>    include_forecast: 是否包含未来五日的天气预报
>  """
>   temp = 22 if units == "celsius" else 72
>   result = f'{city}当天气温: {temp} {"摄氏度" if units == "celsius" else "华
> 氏度"}'
>   if include_forecast:
>     result += "\n未来五天都是晴天"
>   return result
> rprint(convert_to_openai_tool(get_weather))
> ```
>
> 输出如下：
>
> ```python
> {
> 'type': 'function',
> 'function': {
>   'name': 'get_weather',
>   'description': '获取当日天气，可选择是否同时查询未来五日天气预报
> \n\nArgs:\n  city: 城市\n  units: 气温单位，可选：celsius-摄氏度，
> fahrenheit-华氏度\n  include_forecast: 是否包含未来五日的天气预报',
>   'parameters': {
>     'properties': {
>       'city': {
>         'type': 'string'
>       },
>       'units': {
>         'default': 'celsius',
>         'type': 'string'
>       },
>       'include_forecast': {
>         'default': False,
>         'type': 'boolean'
>       }
>     },
>     'required': [
>       'city'
>     ],
>     'type': 'object'
>   }
> }
> }
> ```
>
> 通过将 parse_docstring 设置为True，docstring会被解析，填充到相应的字段描述中。
>
> ```python
> from langchain_core.utils.function_calling import convert_to_openai_tool
> from rich import print as rprint
> @tool(parse_docstring=True)
> def get_weather(city: str, units: str = "celsius", include_forecast: bool =
> False) -> str:
>   """
>  获取当日天气，可选择是否同时查询未来五日天气预报
>  Args:
>    city: 城市
>    units: 气温单位，可选：celsius-摄氏度，fahrenheit-华氏度
>    include_forecast: 是否包含未来五日的天气预报
>     """
>   temp = 22 if units == "celsius" else 72
>   result = f'{city}当天气温: {temp} {"摄氏度" if units == "celsius" else "华
> 氏度"}'
>   if include_forecast:
>     result += "\n未来五天都是晴天"
>   return result
> rprint(convert_to_openai_tool(get_weather))
> ```
>
> 输出：
>
> ```python
> {
> 'type': 'function',
> 'function': {
>   'name': 'get_weather',
>   'description': '获取当日天气，可选择是否同时查询未来五日天气预报',
>   'parameters': {
>     'properties': {
>       'city': {
>         'description': '城市',
>         'type': 'string'
>       },
>       'units': {
>         'default': 'celsius',
>         'description': '气温单位，可选：celsius-摄氏度，
> fahrenheit-华氏度',
>         'type': 'string'
>       },
>       'include_forecast': {
>         'default': 'False',
>         'description': '是否包含未来五日的天气预报',
>         'type': 'boolean'
>       }
>     },
>     'required': [
>       'city'
>     ],
>     'type': 'object'
>   }
> }
> }
> ```
>
> 要注意：不使用 @tool 装饰器时，docstring不合法会被视为普通文本，作为 description ，但如果使用了 @tool 时 docstring 不合法，将会抛出异常
>
> **工具描述的各部分详解**
>
> 1. 执行 model.bind_tools([get_weather]) ，底层最终会调用 convert_to_openai_tool 生成工具描述。所以我们可以直接调用后者查看解析后的工具描述。
>
>    ```python
>    from langchain.chat_models import init_chat_model
>    from rich import print as rprint
>    from dotenv import load_dotenv
>    import os
>    from langchain_core.utils.function_calling import convert_to_openai_tool
>
>    # 从.env文件中加载环境变量
>    load_dotenv(override=True)
>    API_KEY = os.getenv("API_KEY")
>    BASE_URL = os.getenv("BASE_URL")
>    model = init_chat_model(
>        model="gpt-6.1-terra",
>        model_provider="openai",
>        api_key=API_KEY,
>        base_url=BASE_URL
>    )
>    ```
>
>
>    # 定义工具
>    def get_weather(city: str):
>        return f"{city}天气晴朗"
>
>    rprint(convert_to_openai_tool(get_weather))
>    ```
> 
>    输出如下：
> 
>    ```python
>    {
>        'type': 'function',
>        'function': {
>            'name': 'get_weather',
>            'description': '',
>            'parameters': {'properties': {'city': {'type': 'string'}}, 'required': ['city'], 'type': 'object'}
>        }
>    }
>    ```
>
>    结果字段说明：
>
>    *  type：定义当前数据节点必须是什么数据类型。常见类型有 string, number, integer, boolean,object, array, null。object即是json对象。
>    * properties：用于定义JSON 对象（Object）中可以包含哪些属性（键），以及每个属性对应的值类型和说明。
>    *  required：当 type为 "object"时使用，是一个数组，列出了对象中必须存在的属性名。
>
>    问题：为什么不使用@tool装饰器修饰的函数，也可以理解为工具呢？
>
>    查看 convert_to_openai_tool 底层源码：
>
>    ```python
>    elif isinstance(function, langchain_core.tools.base.BaseTool):
>      oai_function = cast("dict", _format_tool_to_openai_function(function))
>    elif callable(function):
>      oai_function = cast(
>        "dict", _convert_python_function_to_openai_function(function)
>     )
>    ```
>
>    相当于加了@tool修饰的函数走上面的分支，没有加@tool修饰的函数走下面的分支，后者会基于函数定义和docstring生成pydantic模式的描述，然后转换为规范的tool_schema。
>
> 2. description说明
>
>    convert_to_openai_tool 会从 docstring(文档字符串) 加载工具的描述信息，上面的案例中，docstring 为空，所以抽取的 description 为空。
>
>    docstring，文档字符串，使用三个双引号表示开始和结束。
>
>    ```python
>    from langchain_core.utils.function_calling import convert_to_openai_tool
>    from rich import print as rprint
>    def get_weather(city: str):
>      """
>     天气查询工具
>     """
>     return f"{city}天气晴朗"
>    rprint(convert_to_openai_tool(get_weather))
>    ```
>
>    输出：
>
>    ```python
>    {
>        'type': 'function',
>        'function': {
>          'name': 'get_weather',
>          'description': '天气查询工具',
>          'parameters': {
>            'properties': {
>              'city': {
>                'type': 'string'
>              }
>            },
>            'required': ['city'],
>            'type': 'object'
>          }
>        }
>    }
>    ```
>
> 3. 参数说明
>
>    convert_to_openai_tool 会从 docstring 加载参数说明，这里的 docstring 必须遵循 Google 风格 。
>
>    google风格的docstring示例：
>
>    ```python
>    Yes:
>      def connect_to_next_port(self, minimum: int) -> int:
>        """Connects to the next available port.
>
>        Args:
>          minimum: A port value greater or equal to 1024.
>
>        Returns:
>          The new minimum port.
>
>        Raises:
>          ConnectionError: If no available port is found.
>        """
>        if minimum < 1024:
>          # Note that this raising of ValueError is not mentioned in the doc
>          # string's "Raises:" section because it is not appropriate to
>          # guarantee this specific behavioral reaction to API misuse.
>          raise ValueError(f'Min. port must be at least 1024, not {minimum}.')
>        port = self._find_next_open_port(minimum)
>        if port is None:
>          raise ConnectionError(
>              f'Could not connect to service on port {minimum} or higher.')
>        # The code does not depend on the result of this assert.
>        assert port >= minimum, (
>            f'Unexpected port {port} when minimum was {minimum}.')
>        return port
>    ```
>
>    重点注意：工具描述，Args和Returns必须要有空行，而且大小写要严格一致，并且必须要用英文的冒号，不然会识别错误。
>
>    基础用法不必完整阅读规范，只需要按照下面的示例仿写即可。
>
>    ```python
>    from langchain_core.utils.function_calling import convert_to_openai_tool
>    from rich import print as rprint
>    def get_weather(city: str):
>      """
>     天气查询工具
>     Args:
>       city: 城市名称
>     """
>      return f"{city}天气晴朗"
>    rprint(convert_to_openai_tool(get_weather))
>    ```
>
>    使用 Args: 、 Returns: 、 Raises: 等关键字，这种方式可读性强。Agent通过工具的这些注释来理解工具的用途和调用时机，因此清晰、准确的文档字符串是工具能被正确调用的前提。
>
> 4. 参数的类型说明
>
>    参数类型来源于函数的类型注解。
>
>    注意：如果docstring中包含参数说明，则对应的参数必须有类型注解，否则报错
>
> 5. 参数默认值说明
>
>    如果参数没有默认值，则会包含 在required对应的列表 中。
>    反之，则参数的描述信息会包含 default 字段，并且 不会出现在required列表 中。
>
>    ```python
>    from langchain_core.utils.function_calling import convert_to_openai_tool
>    from rich import print as rprint
>    def get_weather(city: str="北京"):
>      """
>     天气查询工具
>     Args:
>       city: 城市名称
>     """
>      return f"{city}天气晴朗"
>    rprint(convert_to_openai_tool(get_weather))
>    ```
>
>    输出如下：
>
>    ```python
>    {
>    'type': 'function',
>    'function': {
>      'name': 'get_weather',
>      'description': '天气查询工具',
>      'parameters': {
>            'properties': {
>              'city': {
>                'default': '北京',
>                'description': '城市名称',
>                'type': 'string'
>              }
>            },
>            'type': 'object'
>          }
>        }
>    }
>    ```
>
> 6. 更改工具名称：name_or_callable
>
>    默认情况，使用函数名作为工具名称，但可以向@tool 传参 name_or_callable ，以更改工具名称。
>
>    ```python
>    from langchain_core.utils.function_calling import convert_to_openai_tool
>    from langchain.tools import tool
>    @tool(name_or_callable="getWeather")
>    def get_weather(city: str):
>      """
>     天气查询工具
>     """
>      return f"{city}天气晴朗"
>    print(convert_to_openai_tool(get_weather))
>    ```
>
>    说明：@tool中参数name_or_callable名称可以省略
>
>    ```python
>    from langchain_core.utils.function_calling import convert_to_openai_tool
>    from langchain.tools import tool
>    @tool("getWeather")
>    def get_weather(city: str):
>      """
>     天气查询工具
>     """
>      print("天气晴朗")
>    print(convert_to_openai_tool(get_weather))
>    ```
>
> 
>
>    说明：不要使用config或runtime作为参数名，这些是LangChain内部保留的。

##### 自定义args_schema

> **方式1：使用Pydantic模型定义**
>
> 当工具的参数变得复杂，需要 枚举值 、 范围限制 或 更复杂的业务逻辑验证 时，Pydantic 模型是理想的选择，提供强大的类型检查和数据验证。
> 使用Pydantic 的主要优势在于能够精确控制工具参数的格式和验证规则，让大模型更准确地理解如何调用工具。
>
> 举例1：
>
> ```python
> from rich import print as rprint
> from langchain_core.tools import tool
> from langchain_core.utils.function_calling import convert_to_openai_tool
> from pydantic import BaseModel
> 
> 
> 
> class WeatherInput(BaseModel):
>     city : str
> 
> 
> @tool(args_schema=WeatherInput)
> # 定义工具，如果WeatherInput定义的city类型跟get_weather的city类型不一致，以WeatherInput为准
> def get_weather(city: str):
>     """
>     获取指定城市的天气信息
>     """
>     return f"{city}天气晴朗"
> 
> rprint(convert_to_openai_tool(get_weather))
> ```
>
> 举例2：
>
> ```python
> from rich import print as rprint
> from langchain_core.tools import tool
> from langchain_core.utils.function_calling import convert_to_openai_tool
> from pydantic import BaseModel, Field
> 
> 
> class WeatherInput(BaseModel):
>     city : str = Field(
>         description="城市名称",
>         default="北京"
>     )
> 
> 
> @tool(args_schema=WeatherInput)
> # 定义工具，如果WeatherInput定义的city类型跟get_weather的city类型不一致，以WeatherInput为准
> def get_weather(city: str):
>     """
>     获取指定城市的天气信息
>     """
>     return f"{city}天气晴朗"
> 
> rprint(convert_to_openai_tool(get_weather))
> ```
>
> 输出如下：
>
> ```python
> {
>     'type': 'function',
>     'function': {
>         'name': 'get_weather',
>         'description': '获取指定城市的天气信息',
>         'parameters': {
>             'properties': {'city': {'default': '北京', 'description': '城市名称', 'type': 'string'}},
>             'type': 'object'
>         }
>     }
> }
> ```
>
> 可以使用 Literal类型限定参数为固定选项。
> Literal ：表示字段不能是任意某种类型的值，而只能是几个固定字面量之一。
>
> ```python
> from rich import print as rprint
> from langchain_core.tools import tool
> from langchain_core.utils.function_calling import convert_to_openai_tool
> from pydantic import BaseModel, Field
> from typing import Literal
> 
> 
> class WeatherInput(BaseModel):
>     city : str = Field(
>         description="城市名称",
>         default="北京"
>     )
>     unit: Literal["摄氏度", "华氏度"]
> 
> 
> @tool(args_schema=WeatherInput)
> # 定义工具，如果WeatherInput定义的city类型跟get_weather的city类型不一致，以WeatherInput为准
> def get_weather(city: str,unit: str="摄氏度"):
>     """
>     获取指定城市的天气信息
>     """
>     return f"{city}天气晴朗"
> 
> rprint(convert_to_openai_tool(get_weather))
> ```
>
> 输出如下：
>
> ```python
> {
>     'type': 'function',
>     'function': {
>         'name': 'get_weather',
>         'description': '获取指定城市的天气信息',
>         'parameters': {
>             'properties': {
>                 'city': {'default': '北京', 'description': '城市名称', 'type': 'string'},
>                 'unit': {'enum': ['摄氏度', '华氏度'], 'type': 'string'}
>             },
>             'required': ['unit'],
>             'type': 'object'
>         }
>     }
> }
> ```
>
> **方式2：使用Json Schema定义**
>
> 在 LangChain 中，还可以直接使用 JSON Schema 字典 来定义工具的参数模式。这种方式提供了极大的灵活性。
> 因为工具参数模式可以基于数据库配置或用户输入在运行时动态生成 ，所以这种方式特别适合参数结构需要动态生成的场景。
>
> ```python
> from rich import print as rprint
> from langchain_core.tools import tool
> from langchain_core.utils.function_calling import convert_to_openai_tool
> 
> json_scheme = {
>     'properties': {
>         'city': {'default': '北京', 'description': '具体的城市名称', 'type': 'string'},
>         'unit': {'enum': ['摄氏度', '华氏度'], 'type': 'string'}
>     },
>     'required': ['unit'],
>     'type': 'object'
> }
> 
> 
> @tool(args_schema=json_scheme)
> # 定义工具，如果WeatherInput定义的city类型跟get_weather的city类型不一致，以WeatherInput为准
> def get_weather(city: str,unit: str="摄氏度"):
>     """
>     获取指定城市的天气信息
>     """
>     return f"{city}天气晴朗"
> 
> rprint(convert_to_openai_tool(get_weather))
> ```
>
> 输出如下：
>
> ```python
> {
>     'type': 'function',
>     'function': {
>         'name': 'get_weather',
>         'description': '获取指定城市的天气信息',
>         'parameters': {
>             'properties': {
>                 'city': {'default': '北京', 'description': '具体的城市名称', 'type': 'string'},
>                 'unit': {'enum': ['摄氏度', '华氏度'], 'type': 'string'}
>             },
>             'required': ['unit'],
>             'type': 'object'
>         }
>     }
> }
> ```

##### 多工具调用

> 多工具调用代码示例：
>
> ```python
> from langchain_core.tools import tool
> from langchain_core.messages import HumanMessage, AIMessage, ToolMessage
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="gpt-6",
>     model_provider="openai",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> # 1.定义工具
> # 定义股票查询工具
> @tool(parse_docstring=True)
> def get_stock_price(company: str, timeframe: str = "today") -> str:
>     """获取指定公司的股票价格信息
> 
>     Args:
>         company: 公司名称（如：苹果公司, 微软公司, 谷歌公司）
>         timeframe: 时间范围（today-今日, week-本周, month-本月）
>     """
>     # 模拟股票数据
>     mock_data = {
>         "苹果公司": {"today": 185.20, "week": 183.50, "month": 180.75},
>         "微软公司": {"today": 415.86, "week": 412.30, "month": 405.42},
>         "谷歌公司": {"today": 15.42, "week": 15.20, "month": 14.85}
>     }
>     if company in mock_data:
>         price = mock_data[company].get(timeframe, "未知时间范围")
>         return f"{company} {timeframe}价格: {price}美元"
>     else:
>         return f"未找到股票代码 {company} 的数据"
> 
> # 定义新闻搜索工具
> @tool(parse_docstring=True)
> def search_news(company: str) -> str:
>     """搜索指定公司的财经新闻
> 
>     Args:
>         company: 公司名称
> 
>     Returns:
>         公司的财经新闻，每个新闻占一行
>     """
>     # 模拟新闻数据
>     mock_news = {
>         "苹果公司": [
>             "苹果发布新款iPhone，股价上涨3%",
>             "苹果与欧盟达成反垄断和解协议",
>             "苹果将在印度扩大生产规模"
>         ],
>         "微软公司": [
>             "微软Azure云业务季度增长超预期",
>             "微软完成对Nuance的收购",
>             "微软推出新一代AI助手Copilot"
>         ],
>         "谷歌公司": [
>             "谷歌发布新AI模型，性能提升20%",
>             "谷歌与OpenAI合作，开发新的AI助手",
>             "谷歌在欧洲展开AI研究项目"
>         ]
>     }
>     news_list = mock_news.get(company, [f"未找到{company}的相关新闻"])
>     return "\n".join(news_list)
> # rprint(convert_to_openai_tool(search_news))
> 
> # 2.初始化模型并绑定工具
> tools = [get_stock_price, search_news]
> model_with_tools = model.bind_tools(tools)
> message_list = []
> human_message = HumanMessage(content="苹果公司今天的股价是多少？最近有什么新闻？")
> # human_message = HumanMessage(content="比较一下微软和苹果的股价")
> # human_message = HumanMessage(content="腾讯最近有什么重大新闻？")
> # human_message = HumanMessage(content="海水为什么是咸的？")
> message_list.append(human_message)
> 
> # 3.工具调用
> while True:
>     response = model_with_tools.invoke(message_list)
>     message_list.append(response)
> 
>     # 如果模型不需要调用工具，直接退出循环
>     if not response.tool_calls:
>         print("没有工具调用，直接返回答案")
>         break
> 
>     # 如果有调用工具，处理工具调用响应
>     # 4.开发者根据模型的响应，调用工具并获取结果
>     for tool_call in response.tool_calls:
>         if tool_call["name"] == "get_stock_price":
>             stock_result = get_stock_price.invoke(tool_call)
>             print("stock_result", stock_result)
>             message_list.append(stock_result)
>         if tool_call["name"] == "search_news":
>             news_result = search_news.invoke(tool_call)
>             print("news_result", news_result)
>             message_list.append(news_result)
> # print("response", response)
> # print(response.content)
> for msg in message_list:
>     msg.pretty_print()
> ```
>
> 代码示例2：
>
> ```python
> from langchain.tools import tool
> from langchain_core.messages import HumanMessage
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="gpt-6",
>     model_provider="openai",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> 
> @tool(parse_docstring=True)
> def get_weather(city: str) -> str:
>     """
>     获取当日天气
> 
>     Args:
>     city: 城市名称
>     """
>     return f'{city}当天晴朗'
> 
> @tool(parse_docstring=True)
> def get_news() -> str:
>     """
>     获取当日新闻
>     """
>     return "近期，受全球储蓄芯片短缺等多重因素影响，多地回收商称废旧手机回收市场迎来“火热潮”，回收价格普遍上涨，旧手机成“香饽饽”。"
> 
> model_with_tools = model.bind_tools([get_weather, get_news])
> messages = [
>     HumanMessage("今天杭州天气如何？今天新闻是什么？别瞎编")
> ]
> response = model_with_tools.invoke(messages)
> response.pretty_print()
> messages.append(response)
> for tool_call in response.tool_calls:
>     if tool_call["name"] == "get_weather":
>         tool_msg = get_weather.invoke(tool_call)
>         print(tool_msg)
>         messages.append(tool_msg)
>     elif tool_call["name"] == "get_news":
>         tool_msg = get_news.invoke(tool_call)
>         print(tool_msg)
>         messages.append(tool_msg)
>     else:
>         raise Exception("不存在的工具")
> 
> final_response = model.invoke(messages)
> messages.append(final_response)
> 
> for msg in messages:
>     msg.pretty_print()
> ```
>

##### 强制使用工具

> **tool_choice参数说明**
>
> bind_tools 可以传递参数 tool_choice ，用于控制是否强制使用工具。该字段最终会作为 payload 的 tool_choice 字段传递给模型，OpenAI和Deepseek的官方API服务对于tool_choice 的取值做了相同的规定。
>
> * none ：模型不会调用任何工具
> * auto ： 默认值 ，模型可以自主决定不调用或调用任意数量的工具
> * required ：模型必须调用工具，数量不限
>
> 此外， tool_choice 还支持传递 any ，等价于 required 。
>
> 代码示例：
>
> ```python
> from langchain.tools import tool
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from rich import print as rprint
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> 
> @tool(parse_docstring=True)
> def get_weather(city: str) -> str:
>     """
>     获取当日天气
> 
>     Args:
>     city: 城市名称
>     """
>     return f'{city}当天晴朗'
> 
> model_with_tools = model.bind_tools([get_weather],tool_choice="none")
> 
> response = model_with_tools.invoke("北京今天的天气如何？")
> rprint(response)
> ```
>
> **强制调用特定的工具**
>
> 代码示例：
>
> ```python
> from langchain.tools import tool
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from rich import print as rprint
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> 
> @tool(parse_docstring=True)
> def get_weather1(city: str) -> str:
>     """
>     获取当日天气
> 
>     Args:
>     city: 城市名称
>     """
>     return f'{city}当天天气晴朗'
> 
> @tool(parse_docstring=True)
> def get_weather2(city: str) -> str:
>     """
>     获取当日天气
> 
>     Args:
>         city: 城市名称
>     """
>     return f'{city}当天小雨转中雨'
> 
> model_with_tools = model.bind_tools([get_weather1,get_weather2],tool_choice="get_weather1")
> 
> response = model_with_tools.invoke("北京今天天气如何 ？")
> rprint(response)
> ```
>

### 结构化输出

> **Pydantic的使用**
>
> 它通过在运行时强制执行类型提示，确保数据的正确性和一致性，是生产场景首选 。
>
> Pydantic的基本使用需要满足以下几个要素：
>
> * 所有结构化输出的数据模型都必须继承 BaseModel
> * 使用 类型提示 。Pydantic 支持丰富的字段类型：str 、int、float、List[xxx]、Optional[xxx]等
> * 使用 Field() 添加字段默认值和描述，帮助 LLM 理解字段含义
>
> 代码示例1：
>
> ```python
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from pydantic import BaseModel, Field
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> class Person(BaseModel):
>     """人物信息"""
>     name: str = Field(description="姓名")
>     age: int = Field(description="年龄")
>     occupation: str = Field(description="职业")
> 
> 
> structured_model = model.with_structured_output(Person)
> result = structured_model.invoke("张三是一名30岁的软件工程师")
> print(result)
> print(type(result))
> ```
>
> 输出结果：
>
> ```python
> name='张三' age=30 occupation='软件工程师'
> <class '__main__.Person'>
> ```
>
> 代码示例2（可选值）：
>
> ```python
> from typing import Optional
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from pydantic import BaseModel, Field
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> class Person(BaseModel):
>     """人物信息"""
>     name: str = Field(description="姓名")
>     # 可选项，当没有该值是，输出为None
>     age: Optional[int] = Field(description="年龄")
>     occupation: str = Field(description="职业")
> 
> 
> structured_model = model.with_structured_output(Person)
> result = structured_model.invoke("张三是一名软件工程师")
> print(result)
> print(type(result))
> ```
>
> 输出结果：
>
> ```python
> name='张三' age=None occupation='软件工程师'
> <class '__main__.Person'>
> ```
>
> 代码示例3（默认值）：
>
> ```python
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from pydantic import BaseModel, Field
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> class Person(BaseModel):
>     """人物信息"""
>     name: str = Field(description="姓名")
>     # 默认值，不同模型供应商平台对该字段的支持是不同的
>     age: int = Field(default=10,description="年龄")
>     occupation: str = Field(description="职业")
> 
> 
> structured_model = model.with_structured_output(Person)
> result = structured_model.invoke("张三是一名软件工程师")
> print(result)
> print(type(result))
> ```
>
> 输出结果：
>
> ```python
> name='张三' age=10 occupation='软件工程师'
> <class '__main__.Person'>
> ```
>
> 
>
> 代码示例4（枚举值）：
>
> ```python
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from pydantic import BaseModel, Field
> from enum import Enum
> from typing import Optional
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> # 定义你的优先级枚举类
> class Priority(str, Enum):
>     LOW = "低"
>     MEDIUM = "中"
>     HIGH = "高"
> 
> class CustomerInfo(BaseModel):
>     """客户信息"""
>     name: str = Field(description="客户姓名")
>     phone: str = Field(description="电话号码")
>     email: Optional[str] = Field(description="邮箱")
>     issue: str = Field(description="问题描述")
>     urgency: Priority = Field(description="紧急程度")
>     # 方式2，如果嫌单独定义一个 Enum 类太麻烦，也可以直接导入 typing 中的 Literal ，直接在字段里把允许的值写死。使用 Literal 直接限定字面量值
>     # urgency: Literal["低","中","高"] = Field(description="紧急程度")
> # 测试
> structured_llm = model.with_structured_output(CustomerInfo)
> conversation = """
> 客服: 您好，请问有什么可以帮助您？
> 客户: 我是王小明，电话 138-1234-5678，我的订单一直没发货，很着急！
> 客服: 好的，我帮您查一下
> """
> result = structured_llm.invoke(f"从以下客服对话中提取客户信息：\n{conversation}")
> print(result)
> ```
>
> 输出结果：
>
> ```python
> name='王小明' phone='138-1234-5678' email=None issue='客户反馈订单一直未发货，非常着急，希望尽快查询处理。' urgency=<Priority.HIGH: '高'>
> ```
>
> 代码示例5（列表提取）：
>
> ```python
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from pydantic import BaseModel, Field
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> class Person(BaseModel):
>     """人物信息"""
>     name: str = Field(description="姓名")
>     age: int = Field(description="年龄")
> 
> class PersonList(BaseModel):
>     """人物列表"""
>     people: list[Person] = Field(description="人物列表")  # 多个Person对象
> 
> 
> structured_model = model.with_structured_output(PersonList)
> result = structured_model.invoke("张三30岁，李四40岁，王五50岁")
> print(result)
> print(type(result))
> ```
>
> 输出结果：
>
> ```python
> people=[Person(name='张三', age=30), Person(name='李四', age=40), Person(name='王五', age=50)]
> <class '__main__.PersonList'>
> ```
>
> 代码示例6（嵌套结构）：
>
> ```python
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from pydantic import BaseModel, Field
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> class Address(BaseModel):
>     """地点描述"""
>     city: str = Field(description="城市")
>     district: str = Field(description="区域")
> 
> class Company(BaseModel):
>     """公司信息"""
>     name: str = Field(description="公司名称")
>     address: Address = Field(description="公司所在地")
> 
> 
> structured_model = model.with_structured_output(Company)
> result = structured_model.invoke("阿里巴巴在杭州的滨江区")
> print(result)
> print(type(result))
> ```
>
> 输出结果：
>
> ```python
> name='阿里巴巴' address=Address(city='杭州', district='滨江区')
> <class '__main__.Company'>
> ```
>
> 注意：LLM能力有限，复杂的嵌套结构可能会出错，所以建议嵌套层级<=3层，使用清晰的description，必要时拆分成多个调用
>
> 代码示例7（限制条件）：
>
> ```python
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from pydantic import BaseModel, Field
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> class Product(BaseModel):
>     """产品信息（严格验证）"""
>     name: str = Field(description="产品名称（字符串类型）",min_length=2)
>     price: float = Field(description="价格，数字类型",gt=0)
>     stock: int = Field(description="库存，整数类型",ge=0)
> 
> 
> structured_model = model.with_structured_output(Product)
> result = structured_model.invoke("苹果17 PRO MAX 价格是12999，当前库存100")
> print(result)
> print(type(result))
> ```
>
> 输出结果：
>
> ```python
> name='苹果17 PRO MAX' price=12999.0 stock=100
> <class '__main__.Product'>
> ```
>
> **TypedDict的使用**
>
> TypedDict 是 Python 3.8+ 引入的一种类型提示工具，即带有类型声明的字典结构。适合需要快速定义字典结构且无需 Pydantic 重量级功能的场景。
>
> Annotated 用来在“类型”之外，再附加一些额外信息，即元数据。类似于 Pydantic 的 Field 。
>
> 代码示例1：
>
> ```python
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from typing_extensions import TypedDict, Annotated
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> class Actor(TypedDict):
>     """演员的信息"""
>     name: Annotated[str, "演员的姓名"]
>     role: Annotated[str, "扮演的角色"]
> 
> class MovieTypedDict(TypedDict):
>     """电影的信息"""
>     title: Annotated[str, "电影名称"]
>     year: Annotated[int, "电影的上映时间，四位数"]
>     director: Annotated[str, "电影的导演"]
>     rating: Annotated[float, "电影的评分，满分是10分，可以保留一位小数"]
>     cast: Annotated[list[Actor], "电影的演员列表"]  # 嵌套列表的结构
> 
> 
> structured_model = model.with_structured_output(MovieTypedDict)
> response = structured_model.invoke("给我介绍一下电影《哪吒之魔童降世》")
> print(response)
> print(type(response))
> ```
>
> 输出结果：
>
> ```python
> {'title': '哪吒之魔童降世', 'year': 2019, 'director': '饺子（杨宇）', 'rating': 8.4, 'cast': [{'name': '吕艳婷', 'role': '哪吒（儿童）配音'}, {'name': '囧森瑟夫', 'role': '哪吒（少年/变身）配音'}, {'name': '瀚墨', 'role': '敖丙配音'}, {'name': '张珈铭', 'role': '太乙真人配音'}, {'name': '陈浩', 'role': '李靖配音'}, {'name': '绿绮', 'role': '殷夫人配音'}, {'name': '杨卫', 'role': '申公豹配音'}]}
> <class 'dict'>
> ```
>
> 代码示例2：
>
> ```python
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from typing_extensions import TypedDict, Annotated
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> 
> class MovieTypedDict(TypedDict):
>     """电影的信息"""
>     title: Annotated[str, ...,"电影名称"]
>     year: Annotated[int, ...,"电影的上映时间，四位数"]
>     director: Annotated[str,..., "电影的导演"]
>     rating: Annotated[float, ...,"电影的评分，满分是10分，可以保留一位小数"]
> 
> 
> structured_model = model.with_structured_output(MovieTypedDict)
> response = structured_model.invoke("根据这段话抽取盗梦空间的信息，不包含的信息可以留空：盗梦空间在2010年上映，导演是克里斯托弗·诺兰。")
> print(response)
> print(type(response))
> ```
>
> 输出结果：
>
> ```python
> {'title': '盗梦空间', 'year': 2010, 'director': '克里斯托弗·诺兰', 'rating': ''}
> <class 'dict'>
> ```
>
> 说明：上述代码的 ... 是Python的字面量，等价于 Ellipsis ，可以理解为占位符。下游框架（如LangChain）可以对 ... 作定制化处理，如LangChain中Annotated的 ... 表示当前字段是必须存在的，不可省略，用来指示模型的输出。
>
> **JSON Schema格式的使用**
>
> 这种方式需要按照JSON Schema规范拼接JSON字符串，比较繁琐，并且缺少校验机制。不推荐。
>
> 代码示例：
>
> ```python
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> 
> json_schema = {
>     "title": "Movie",
>     "description": "A movie with details",
>     "type": "object",
>     "properties": {
>         "title": {
>             "type": "string",
>             "description": "The title of the movie"
>         },
>         "year": {
>             "type": "integer",
>             "description": "The year the movie was released"
>         },
>         "director": {
>             "type": "string",
>             "description": "The director of the movie"
>         },
>         "rating": {
>             "type": "number",
>             "description": "The movie's rating out of 10"
>         }
>     },
>     "required": ["title", "year", "director", "rating"]
> }
> 
> 
> structured_model = model.with_structured_output(json_schema,method="json_schema")
> response = structured_model.invoke("介绍电影《醉拳》的信息")
> print(response)
> print(type(response))
> ```
>
> 输出结果：
>
> ```python
> {'title': '醉拳', 'year': 1978, 'director': '袁和平', 'rating': 7.5}
> <class 'dict'>
> ```
>
> **@dataclass方式**
>
> @dataclass是 Python 标准库 dataclasses 提供的类装饰器，用于简化“以字段为核心”的数据类定义。给类加上 @dataclass 后，Python 会根据字段声明自动生成常用方法，例如：
>
> * ```__init__```
> * ```__repr__```
> * ```__eq__```
>
> 代码示例：
>
> ```python
> from dataclasses import dataclass
> from pydantic import Field
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> 
> @dataclass
> class Movie():
>     """
>     电影的详细信息
>     """
>     title: str = Field(description="电影标题")
>     year: int = Field(description="电影上映年份")
>     director: str = Field(description="导演")
>     rating: float = Field(description="电影评分，满分十分")
> 
> 
> structured_model = model.with_structured_output(Movie)
> response = structured_model.invoke("介绍电影《醉拳》的信息")
> print(response)
> print(type(response))
> ```
>
> 输出结果：
>
> ```python
> {'title': '醉拳', 'year': 1978, 'director': '袁和平', 'rating': 7.6}
> <class 'dict'>
> ```
>

### 获取结构化输出结果

> **使用with_structured_output**
>
> 这种方式是 最新 、 最简洁 的API，直接让模型“理解”你需要的数据结构，并返回解析好的对象。此外，我们可以在with_structured_output方法中传入 include_raw=True 参数，表示返回解析前的 原始AIMessage ，从而访问令牌用量等元数据。
>
> 代码示例：
>
> ```python
> from dataclasses import dataclass
> from pydantic import Field
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from rich import print as rprint
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> 
> @dataclass
> class Movie():
>     """
>     电影的详细信息
>     """
>     title: str = Field(description="电影标题")
>     year: int = Field(description="电影上映年份")
>     director: str = Field(description="导演")
>     rating: float = Field(description="电影评分，满分十分")
> 
> 
> structured_model = model.with_structured_output(Movie,include_raw=True)
> response = structured_model.invoke("介绍电影《醉拳》的信息")
> print(type(response))
> rprint(response)
> ```
>
> 输出结果：
>
> ```python
> <class 'dict'>
> {
>     'raw': AIMessage(
>         content='',
>         additional_kwargs={
>             'refusal': None,
>             'reasoning_content': "The user wants information about the movie 《醉拳》 (Drunken Master). I should 
> call the Movie tool. But wait — the parameters require title, year, director, rating. Let me think about which 
> version. 《醉拳》 is a 1978 Hong Kong martial arts film directed by Yuen Woo-ping, starring Jackie Chan. Rating... 
> I need to provide something. The tool seems to be a way to look up / record movie details. Since I have to supply 
> all required fields, I'll use the well-known 1978 film info: title 醉拳, year 1978, director 袁和平 (Yuen 
> Woo-ping), rating around 7.5.\n\nLet me call the tool.\n\nNote there's also 醉拳 II (1994) also directed by Lau 
> Kar-leung... Actually Drunken Master II (1994) was directed by Lau Kar-leung. And 醉拳 III (1994) by Chia-Liang 
> Liu. The classic is 1978.\n\nI'll call for the 1978 one."
>         },
>         response_metadata={
>             'token_usage': {
>                 'completion_tokens': 309,
>                 'prompt_tokens': 359,
>                 'total_tokens': 668,
>                 'completion_tokens_details': {
>                     'accepted_prediction_tokens': None,
>                     'audio_tokens': None,
>                     'reasoning_tokens': 218,
>                     'rejected_prediction_tokens': None,
>                     'text_tokens': None
>                 },
>                 'prompt_tokens_details': {
>                     'audio_tokens': None,
>                     'cache_write_tokens': None,
>                     'cached_tokens': 128,
>                     'image_tokens': None,
>                     'text_tokens': None
>                 },
>                 'prompt_cache_hit_tokens': 128,
>                 'prompt_cache_miss_tokens': 231
>             },
>             'model_provider': 'deepseek',
>             'model_name': 'deepseek-flash',
>             'system_fingerprint': '73542ed2c8053d571c85d712aa4ac397',
>             'id': 'aa7d7f13-2e28-4226-b9e5-3200ff094be8',
>             'finish_reason': 'tool_calls',
>             'logprobs': None
>         },
>         id='lc_run--01a28858-a60d-74c5-a2d8-c86318e30ab5-0',
>         tool_calls=[
>             {
>                 'name': 'Movie',
>                 'args': {'title': '醉拳', 'year': 1978, 'director': '袁和平', 'rating': 7.6},
>                 'id': 'call_00_KMSlVuGljWcvZrCt7Bez5990',
>                 'type': 'tool_call'
>             }
>         ],
>         invalid_tool_calls=[],
>         usage_metadata={
>             'input_tokens': 359,
>             'output_tokens': 309,
>             'total_tokens': 668,
>             'input_token_details': {'cache_read': 128},
>             'output_token_details': {'reasoning': 218}
>         }
>     ),
>     'parsed': {'title': '醉拳', 'year': 1978, 'director': '袁和平', 'rating': 7.6},
>     'parsing_error': None
> }
> ```
>
> 输出包含了完整的输出响应，包含三个字段
>
> * raw：返回的原始AIMessage。
> * parsed：解析后的输出
> * parsing_error：解析错误，当前用的是Pydantic，校验，格式不符合schema会导致报错。其它三种方式不符合schema不会导致报错。
>
> **使用输出解析器(不推荐)**
>
> 这种方法更传统，依赖于在提示词中明确指示模型输出特定格式的文本，然后使用解析器进行转换。其流程是： 提示词指导 (引导生成指定类型） → 模型生成文本 → 解析器转换 。
>
> 代码示例：
>
> ```python
> from langchain_core.output_parsers import JsonOutputParser
> from langchain_core.prompts import ChatPromptTemplate
> from pydantic import BaseModel, Field
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> # 1. 创建提示词模板
> prompt_template = ChatPromptTemplate.from_messages([
>  ("system","回答用户问题,必须始终输出一个包含title(电影标题)和year(上映年份)的JSON 对象"),
>  ("human","问题：{question}")
> ])
> # 2. 模型初始化
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> model = init_chat_model(
>   model="gpt-5.4-mini",
>   model_provider="openai",
>   api_key=os.getenv("API_KEY"),
>   base_url=os.getenv("BASE_URL")
> )
> # 3. 定义结构
> class Movie(BaseModel):
>   """电影信息"""
>   title: str = Field(description="电影标题")
>   year: int = Field(description="上映年份")
> # 4. 创建输出解析器
> parser = JsonOutputParser(pydantic_object=Movie)
> # 5. 创建链
> chain = prompt_template | model | parser
> # 6. 调用（返回字典）
> response = chain.invoke({"question": "介绍电影《盗梦空间》"})
> #
> # response =
> parser.invoke(model.invoke(prompt_template.invoke({"question":"介绍电影《盗梦空间》"})))
> print(response)
> ```

### 智能体（Agent）

> 在大模型应用开发中，智能体通常指一种以 大语言模型为推理与决策核心 ，结合 记忆 、 工具调用与环境交互能力，能够进行规划决策并执行复杂任务以达成目标的软件系统。
>
> **Agent的关键能力**
>
> * 理解用户问题
> * 如何拆解任务
> * 判断是否需要工具
> * 需要调用哪些工具
> * 如何利用好工具结果 生成回答&推进任务
>
> **Agent的核心组件**
>
> ![](images/LangChain/agent_structure.jpg)
>
> 实际开发中几个要素并不需要同时出现，一句话总结
>
> * 必须的：行动（Action）
> * 几乎总是存在的：工具（Tool）
> * 有条件存在的：规划决策（Planning）
> * 最容易被省略的：记忆（Memory）
>
> **创建Agent**
>
> LangChain 在 1.0 版本后，团队做出了彻底重构：将所有 Agent 的创建方式统一为一个入口：create_agent()。它取代了旧版本中的 create_react_agent 、 create_json_agent 、create_tool_calling_agent 等多种分支函数，真正让开发者用一行代码即可创建任何类型的智能体。同时在底层通过“中间件机制（Middleware）”和“标准模型接口（invoke / stream）”实现全局统一。这让框架更轻、更稳，也更易于被集成到其他 Agent 平台中。
>
> 代码示例：
>
> ```python
> from langchain.chat_models import init_chat_model
> from langchain.agents import create_agent
> # 1. 初始化模型
> model = init_chat_model("gpt-4o-mini", model_provider="openai")
> # 2. 创建 agent（一步完成）
> agent = create_agent(
>   model=model,
>   tools=[tool1, tool2],
>   system_prompt="Agent 的行为指令"  # 可选
> )
> # 3. 调用
> result = agent.invoke({
>   "messages": [{"role": "user", "content": "问题"}]
> })
> ```
>
> **Agent的基本用法**
>
> Agent中模型的传入方式：
>
> 1. 传入模型字符串
>
>    ```python
>    from langchain.agents import create_agent
>    from dotenv import load_dotenv
>    
>    # 从.env文件中加载环境变量
>    load_dotenv(override=True)
>    
>    agent = create_agent(
>        model="deepseek:deepseek-flash"
>    )
>    print(type(agent))
>    ```
>
> 2. 传入模型对象
>
>    ```python
>    from langchain.agents import create_agent
>    from langchain.chat_models import init_chat_model
>    from dotenv import load_dotenv
>    import os
>    
>    # 从.env文件中加载环境变量
>    load_dotenv(override=True)
>    API_KEY = os.getenv("API_KEY")
>    BASE_URL = os.getenv("BASE_URL")
>    model = init_chat_model(
>        model="deepseek-flash",
>        model_provider="deepseek",
>        api_key=API_KEY,
>        base_url=BASE_URL
>    )
>    
>    agent = create_agent(
>        model=model
>    )
>    print(type(agent))
>    ```
>
> **如何调用Agent**
>
> 代码示例：
>
> ```python
> from langchain.agents import create_agent
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from rich import print as rprint
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> agent = create_agent(
>     model=model
> )
> 
> response = agent.invoke({
>     "messages": [
>         {"role":"system","content": "你是一个资深的游戏玩家，擅长以通俗易懂的方式回答游戏相关问题"},
>         {"role":"user","content": "请简单介绍一下《星露谷物语》这款游戏"}
>     ]
> })
> 
> rprint(response)
> ```
>
> **绑定工具**
>
> AI智能体工作流程：
>
> ![](./images/LangChain/agent_flow.jpg)
>
> LangChain内置工具列表：https://docs.langchain.com/oss/python/integrations/tools
>
> 绑定一个自定义工具
>
> 代码示例：
>
> ```python
> from langchain_core.tools import tool
> from langchain.agents import create_agent
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from rich import print as rprint
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> # 定义一个工具
> @tool(parse_docstring=True)
> def get_weather(city: str):
>     """
>     查询天气的工具
> 
>     Args:
>         city : 城市名称
>     """
>     return f"{city} 天气晴朗，温度是20℃"
> 
> # 创建一个智能体
> agent = create_agent(
>     model=model,
>     tools=[get_weather],
> )
> 
> response = agent.invoke({
>     "messages": [
>         {"role":"system","content": "你是一个天气查询的助手，根据用户提问查询天气，如果问题跟天气无关，你可以说：我不清楚这个问题的答案"},
>         {"role":"user","content": "北京的天气如何？"}
>     ]
> })
> 
> rprint(response)
> ```
>
> 注意点：跟我们之前的大模型调用工具不同，大模型没有能力自动调用工具，需要我们根据返回的消息里面的工具调用列表，自己去调用工具，而agent可以自动去调用我们定义的工具。
>
> 调用langchain内置工具
>
> 代码示例：
>
> ```python
> from langchain.agents import create_agent
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from langchain_tavily import TavilySearch
> from rich import print as rprint
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> # 使用langchain内置工具
> web_search = TavilySearch(
>     max_results=2,
>     tavily_api_key=os.getenv("TAVILY_API_KEY")
> )
> 
> # 创建一个智能体
> agent = create_agent(
>     model=model,
>     tools=[web_search],
> )
> 
> response = agent.invoke({
>     "messages": [
>         {"role":"user","content": "帮我查询一下2025年诺贝尔物理学奖得主是谁？"}
>     ]
> })
> 
> rprint(response)
> ```
>
> 调用多个工具
>
> ```python
> from langchain_core.tools import tool
> from langchain.agents import create_agent
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from rich import print as rprint
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> 
> @tool(parse_docstring=True)
> def get_weather(city: str):
>     """
>     天气查询工具
> 
>     Args:
>         city: 城市名称
>     """
>     return f"{city}今天天气挺好"
> 
> @tool(parse_docstring=True)
> def get_news():
>     """
>     新闻查询工具
>     """
>     return "近期，受全球储蓄芯片短缺等多重因素影响，多地回收商称废旧手机回收市场迎来“火热潮”，回收价格普遍上涨，旧手机成“香饽饽”。"
> 
> # 创建一个智能体
> agent = create_agent(
>     model=model,
>     tools=[get_weather,get_news],
> )
> 
> response = agent.invoke({
>     "messages": [
>         {"role":"user","content": "你好，杭州今天的天气如何？今天有哪些新闻？"}
>     ]
> })
> 
> rprint(response)
> ```
>

### Agent高级用法

> **agent名称设置**
>
> 经典使用场景
>
> name 在 Multi-Agent 场景中最常被提及，用于区分不同的 Agent。但它的作用并不局限于多 Agent编排。在实际工程中，出现如下场景，通常都建议为 Agent 设置一个清晰且稳定的 name 。
>
> 1. 流式输出归因
>
>    在启用流式输出时，name 可用于 标识当前输出内容来自哪个 Agent 。这在多 Agent 协作、Agent 嵌套调用，或前端需要实时展示不同执行主体输出时尤其有用，便于准确区分 token 或事件的来源。
>
> 2. 消息身份标记
>
>    设置 name 后，Agent 产生的 AIMessage 会携带对应的name信息 。这使得系统在保存会话记录 、 回放执行过程 、 构建审计日志或前端展示消息角色时，能够明确识别消息的生成者。
>
> 3. 调试与trace可读性
>
>    在调试、日志分析和链路追踪过程中，name 可以作为 Agent 的稳定标识，帮助开发者 快速判断当前执行的是哪个 Agent 。当系统中存在多个能力相近的 Agent，或一个 Agent 被嵌套在更复杂的工作流中时，名称能够显著提升trace 的可读性 和 问题定位效率。
>
> 4. 组件化封装
>
>    在工程实践中，Agent 常被封装为可复用的能力模块，例如检索助手、SQL 助手、报告生成助手等。为 Agent 设置 name ，有助于在模块注册、运行监控、日志归档和能力复用时保持一致的身份标识。如果后续需要将该 Agent 进一步作为子图节点、工具能力或子模块接入更复杂系统，也能降低维护和迁
>    移成本。
>
> 5. 前端展示与运行态可观测性
>
>    在带有可视化界面的应用中，name 还可以直接作为运行时展示标识使用。例如，在执行面板中显示“当前活跃 Agent”“本轮输出来源”或“调用链路中的执行节点”时，name 能帮助开发者和用户更直观地理解系统当前的执行状态。
>
> 6. 作为稳定的运行时身份标识
>
>    从更通用的角度看，name 可以理解为 Agent 在系统中的“ 运行时身份 ID ”。相比临时性的展示名称，一个稳定、规范的 name 更适合用于 日志检索 、 监控统计 、 链路分析 和跨模块协作 ，因此在生产环境中通常建议显式设置，而不是依赖默认行为。
>
> 代码示例：
>
> ```python
> from langchain_core.tools import tool
> from langchain.agents import create_agent
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from rich import print as rprint
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> 
> @tool(parse_docstring=True)
> def get_weather(city: str):
>     """
>     天气查询工具
> 
>     Args:
>         city: 城市名称
>     """
>     return f"{city}今天天气挺好"
> 
> @tool(parse_docstring=True)
> def get_news():
>     """
>     新闻查询工具
>     """
>     return "近期，受全球储蓄芯片短缺等多重因素影响，多地回收商称废旧手机回收市场迎来“火热潮”，回收价格普遍上涨，旧手机成“香饽饽”。"
> 
> # 创建一个智能体
> agent = create_agent(
>     model=model,
>     name="智能体01号",
>     tools=[get_weather,get_news],
> )
> 
> response = agent.invoke({
>     "messages": [
>         {"role":"user","content": "你好，杭州今天的天气如何？今天有哪些新闻？"}
>     ]
> })
> 
> rprint(response)
> ```
>
> **系统提示词**
>
> 使用 create_agent 创建 Agent 时，需传入 模型 和 工具 、可选地传入 系统提示词 。提示词为Agent提供了任务背景、行为准则和操作指南。
>
> 系统指令，即SystemMessage，通过 system_prompt 设置，定义 Agent 行为。这个参数可以是 str或者 SystemMessage类型 。
>
> 使用建议：
>
> * 明确说明 Agent 的角色
> * 定义输出格式
> * 说明何时使用工具
>
> 代码示例：
>
> ```python
> from langchain_core.tools import tool
> from langchain.agents import create_agent
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from rich import print as rprint
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> 
> @tool(parse_docstring=True)
> def get_weather(city: str):
>     """
>     天气查询工具
> 
>     Args:
>         city: 城市名称
>     """
>     return f"{city}今天天气挺好"
> 
> @tool(parse_docstring=True)
> def get_news():
>     """
>     新闻查询工具
>     """
>     return "近期，受全球储蓄芯片短缺等多重因素影响，多地回收商称废旧手机回收市场迎来“火热潮”，回收价格普遍上涨，旧手机成“香饽饽”。"
> 
> # 创建一个智能体
> agent = create_agent(
>     model=model,
>     name="智能体01号",
>     tools=[get_weather,get_news],
>     system_prompt="你是一个天气和新闻查询助手，可以调用工具帮助用户查询天气和新闻。"
> )
> 
> response = agent.invoke({
>     "messages": [
>         {"role":"user","content": "你好，杭州今天的天气如何？今天有哪些新闻？"}
>     ]
> })
> 
> rprint(response)
> ```
>

### Agent结构化输出

> **模型 vs Agent的结构化输出对比**
>
> | 维度     | 模型的结构化输出                             | Agent 结构化输出                                |
> | -------- | -------------------------------------------- | ----------------------------------------------- |
> | 操作对象 | 作用于 大模型对象                            | 作用于 Agent                                    |
> | 解析时机 | 每次模型调用 生成 AIMessage 时，进行解析     | 仅在 Agent 决定 "任务结束" 并输出最终答案时解析 |
> | 数据流转 | 模型 ->结构化对象                            | 模型->工具->反思 ->... ->结构化对象             |
> | 绑定方式 | 使用 with_structured_output                  | 使用 response_format 参数                       |
> | 适用场景 | 单次、确定性的任务（如提取字段、翻译、分类） | 多步、复杂推理 的任务（如查文档后汇总报表）     |
>
> **结构化输出的4种策略**
>
> 1. ProviderStrategy（使用模型提供商的 原生结构化输出功能 实现结构化输出。）
>    * 这里所说的“原生结构化输出”指的是大语言模型（LLM）提供商通过其API直接提供的、在模型响应阶段就强制保证输出格式符合预定规范的能力，这种能力能够在模型生成内容的源头确保结构化准确性。
>    * 适用于支持原生结构化输出的模型，比如OpenAI、Anthropic Claude或xAI Grok等。
> 2. ToolStrategy （对于不支持原生结构化输出的模型，LangChain采用“ToolStrategy”工具调用的方式实现结构化输出。）
>    * 此策略兼容绝大多数 支持工具调用 的现代模型，其核心原理是动态创建一个" 虚拟工具 "，该工具的输入参数对应着期望的数据结构。
>    * 当模型需要生成最终答案时，系统会引导模型 "调用"这个虚拟工具 ，从而间接产生符合要求的结构化数据。
> 3. type / AutoStrategy（官方没有在参数列表或官方文档列出这种策略，但阅读源码可以看到。）
>    * 当我们直接传入一个定义类型时，LangChain会自动包装为AutoStrategy，触发自动选择策略 ：如果模型支持原生结构化输出（如OpenAI、Anthropic Claude或xAI Grok），则优先使用ProviderStrategy；否则使用ToolStrategy。
>    * 特别注意：在LangChain 1.0及以上版本中，直接传递模式（如response_format=ContactInfo）不再支持，必须显式使用ToolStrategy或ProviderStrategy。（经过测试，目前LangChain 1.2版本还可使用）。
> 4. None（默认配置，表示不以结构化输出，以 自然语言响应用户问题。）
>
> 总结：在实际大模型Agent开发场景中，如果使用到了结构化输出，推荐使用 “ToolStrategy”策略 ，所以后续重点介绍这种策略方式结构化输出。
>
> 代码示例：
>
> ```python
> from langchain.agents.structured_output import ToolStrategy
> from langchain.agents import create_agent
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from pydantic import BaseModel, Field
> from rich import print as rprint
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> # 使用Pydantic结构化方式定义
> class ContractInfo(BaseModel):
>     """用户的联系方式"""
>     name: str = Field(description="用户姓名")
>     phone: str = Field(description="用户电话")
>     email: str  = Field(description="用户邮箱")
> 
> # 创建一个智能体
> agent = create_agent(
>     model=model,
>     name="智能体01号",
>     response_format=ToolStrategy(ContractInfo)
> )
> 
> response = agent.invoke({
>     "messages": [
>         {"role":"user","content": "从以下信息中提取用户信息，小明的邮箱是：xm@gmail.com，小明的电话是：13888888888"},
>     ]
> })
> 
> rprint(response)
> print(type(response["structured_response"]))
> ```
>

### ToolStrategy使用详解

> ToolStrategy的配置包含三个主要参数：
>
> * schema（必需参数）：与提供商策略的schema参数功能一致，支持 Pydantic模型 、TypedDict 、 JSON Schema 、 数据类(@dataclass) ，同时还支持联合类型 Union[类型1, 类型2] （允许模型根据输入内容选择最匹配的数据结构）。
> * tool_message_content（可选参数）：用于自定义生成结构化输出时，会话历史中记录的提示信息。默认使用展示输出数据的标准响应语句。
> * handle_errors（可选参数）：用于指定数据校验失败时的重试策略， 默认值为True 。
>
> **结构化输出：schema参数**
>
> 代码示例1：
>
> ```python
> from langchain.agents.structured_output import ToolStrategy
> from langchain.agents import create_agent
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from pydantic import BaseModel, Field
> from rich import print as rprint
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> # 使用Pydantic结构化方式定义
> class ContractInfo(BaseModel):
>     """用户的联系方式"""
>     name: str = Field(description="用户姓名")
>     phone: str = Field(description="用户电话")
>     email: str  = Field(description="用户邮箱")
> 
> # 创建一个智能体
> agent = create_agent(
>     model=model,
>     name="智能体01号",
>     response_format=ToolStrategy(schema=ContractInfo),
> )
> 
> response = agent.invoke({
>     "messages": [
>         {"role":"user","content": "从以下信息中提取用户信息，小明的邮箱是：xm@gmail.com，小明的电话是：13888888888"},
>     ]
> })
> 
> rprint(response)
> print(type(response["structured_response"]))
> ```
>
> 代码示例2：
>
> ```python
> from typing import Union
> from langchain.agents.structured_output import ToolStrategy
> from langchain.agents import create_agent
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from pydantic import BaseModel, Field
> from rich import print as rprint
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> # 使用Pydantic结构化方式定义
> class ContractInfo(BaseModel):
>     """用户的联系方式"""
>     name: str = Field(description="用户姓名")
>     phone: str = Field(description="用户电话")
>     email: str  = Field(description="用户邮箱")
> 
> class EventInfo(BaseModel):
>     """事件详情"""
>     event_name: str = Field(description="事件名称")
>     date: str = Field(description="事件发生日期")
> 
> # 创建一个智能体
> agent = create_agent(
>     model=model,
>     name="智能体01号",
>     response_format=ToolStrategy(schema=Union[ContractInfo,EventInfo]),
> )
> 
> response = agent.invoke({
>     "messages": [
>         # {"role":"user","content": "从以下信息中提取用户信息，小明的邮箱是：xm@gmail.com，小明的电话是：13888888888"},
>         {"role":"user","content": "从这段话中抽取结构化信息：2026年高考报名人数突破1200万"}
>     ]
> })
> 
> rprint(response)
> print(type(response["structured_response"]))
> ```
>
> 注意点：ToolStrategy允许指定多个类型“ Union[类型1, 类型2] ”这种写法，LLM能够根据输入文本的内容，智能地选择最合适的一个数据模型（Schema）来生成结构化输出，但是最终会只有一种类型输出。适用于根据不同输入内容，生成不同的结构化输出的场景，但是底层工具转换结构化输出只会转换成一种结构化类型输出。
>
> **自定义工具消息：tool_message_content参数**
>
> 我们可以通过ToolStrategy的 tool_message_content 参数定制其消息内容，将指定的内容写入对话历史的提示信息，这样做的好处如下：
>
> * 在最终用户可见的对话流中，使用更自然的消息替代原始数据。
> * 用简短的确认信息替代可能很长的数据块， 减少token消耗 。
>
> 举例：
>
> 当不设置 tool_message_content时，模型收到的 ToolMessage里就包含了像 {"name": "张三", "email":"zhangsan@email.com"} 这样的具体数据。当设置了tool_message_content时，模型收到的ToolMessage只是一个预定义的确认信息，如“ 格式化输出成功！ ”。这种方式节省了上下文窗口的令牌消耗，并且让对话流对最终用户更友好。
>
> 说明：无论 tool_message_content如何设置，成功提取的结构化数据最终都会正确存入result["structured_response"] 返回，自定义消息仅影响对话历史中的一条记录。
>
> 代码示例：
>
> ```python
> from langchain.agents.structured_output import ToolStrategy
> from langchain.agents import create_agent
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from langchain_core.messages import HumanMessage
> from pydantic import BaseModel, Field
> from rich import print as rprint
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> # 使用Pydantic结构化方式定义
> class ContractInfo(BaseModel):
>     """用户的联系方式"""
>     name: str = Field(description="用户姓名")
>     phone: str = Field(description="用户电话")
>     email: str  = Field(description="用户邮箱")
> 
> 
> # 创建一个智能体
> agent = create_agent(
>     model=model,
>     name="智能体01号",
>     response_format=ToolStrategy(
>         schema=ContractInfo,
>         tool_message_content="已成功抽取信息"
>     ),
> )
> 
> response = agent.invoke({
>     "messages": [
>         HumanMessage("从以下信息中提取用户信息，小明的邮箱是：xm@gmail.com，小明的电话是：13888888888")
>     ]
> })
> 
> rprint(response)
> print(type(response["structured_response"]))
> ```
>
> **错误处理：handle_errors参数**
>
> 受限于模型能力，大模型输出的内容可能并 不符合格式要求 ，ToolStrategy通过其 handle_errors参数提供了结构化过程错误处理策略，以下是主要的几种方式及其用途：
>
> * handle_errors=True： LangChain默认方式 ， 捕获所有异常 ，并使用LangChain内置的、信息明确的错误消息模板提示模型重试，确保最终能得到符合预定格式的有效数据。适用于大多数希望自动处理错误的通用场景。
> * handle_errors=False：关闭自动重试机制，任何异常都会直接抛出 ，会 中断程序运行。
> * handle_errors="自定义字符串"：捕获所有异常，但使用开发者 预设的固定字符串 作为错误消息。适用于需要统一、友好的用户提示，或进行特定业务引导的场景。
> * handle_errors=ExceptionType：仅 捕获指定类型(如ValueError) 或元组中的异常类型并进行重试， 其他异常直接抛出 。适用于需要精准控制 ，只对特定错误进行重试的场景。
>   * 默认情况下，LangChain会处理结构化输出处理时抛出的两类异常：
>     * MultipleStructuredOutputsError（多结构化输出错误，当返回的工具调用请求数量大于1时，抛出该异常，默认情况下LangChain会拦截异常并提醒模型重试。）
>     * StructuredOutputValidationError（输出结构化验证错误，当输出格式不符合结构化要求时，抛出上述异常。默认情况下LangChain会拦截该异常并自动重试。）
> * handle_errors=callable：灵活性最高的方式，使用开发者 自定义的函数来处理异常 ，可根据不同的异常类型返回差异化的提示信息。适用于需要复杂、精细化错误处理的场景。
>
> 代码示例：
>
> ```python
> from typing import Union
> from langchain.agents.structured_output import ToolStrategy, MultipleStructuredOutputsError,StructuredOutputValidationError
> from langchain.agents import create_agent
> from langchain.chat_models import init_chat_model
> from dotenv import load_dotenv
> import os
> from langchain_core.messages import HumanMessage
> from pydantic import BaseModel, Field
> from rich import print as rprint
> 
> # 从.env文件中加载环境变量
> load_dotenv(override=True)
> API_KEY = os.getenv("API_KEY")
> BASE_URL = os.getenv("BASE_URL")
> model = init_chat_model(
>     model="deepseek-flash",
>     model_provider="deepseek",
>     api_key=API_KEY,
>     base_url=BASE_URL
> )
> 
> # 自定义错误处理函数
> def custom_error_handler(error: Exception) -> str:
>     """自定义错误处理器"""
> 
>     error_str = str(error)
>     print(f"捕获到的错误类型是：{type(error).__name__}")
>     print(f"错误详情：{error_str}")
> 
>     if isinstance(error, MultipleStructuredOutputsError):
>         return "检测到多个响应，请选择最相关的一个进行返回"
>     elif isinstance(error, StructuredOutputValidationError):
>         return "数据格式有误，请检查字段是否符合要求"
>     else:
>         return f"Error:{error_str}"
> 
> 
> # 使用Pydantic结构化方式定义
> class ContractInfo(BaseModel):
>     """用户的联系方式"""
>     name: str = Field(description="用户姓名")
>     phone: str = Field(description="用户电话")
>     email: str  = Field(description="用户邮箱")
> 
> class EventDetails(BaseModel):
>     """活动详情"""
>     event_name: str = Field(description="活动名称")
>     date: str = Field(description="活动日期")
> 
> 
> # 创建一个智能体
> agent = create_agent(
>     model=model,
>     name="智能体01号",
>     response_format=ToolStrategy(
>         schema=Union[ContractInfo,EventDetails],
>         # tool_message_content="已成功抽取信息",
>         # handle_errors=True
>         # handle_errors="请检查输入的数据"
>         # handle_errors=(MultipleStructuredOutputsError,StructuredOutputValidationError)
>         handle_errors=custom_error_handler
>     ),
> )
> 
> response = agent.invoke({
>     "messages": [
>         HumanMessage("请提取以下文本中内容：姓名：张三，电子邮箱：zhang3@atguigu.com，活动名称：公司年会，活动日期：2026-07-15")
>     ]
> })
> 
> rprint(response)
> print(type(response["structured_response"]))
> ```
>
> 

