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
> 

