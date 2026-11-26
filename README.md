# MCP 学习示例：日期工具服务与 LangChain 客户端

基于 FastMCP 官方 SDK（`mcp` 包）实现一个最简 MCP 服务器（提供 `get_today` 工具，返回当前日期），并用 `langchain-mcp-adapters` 编写客户端，让 LangChain Agent 通过自然语言自动调用 MCP 工具。

## 项目结构

```
MCP/
├── mcp_demo/
│   ├── README.md            # 本说明文件
│   ├── server.py            # SSE 传输服务器（date-tool-mcp）
│   └── requirements.txt     # 依赖清单
├── mcp_server_stdio.py      # stdio 传输服务器
├── mcp_server_sse.py        # SSE 传输服务器（127.0.0.1:8000/sse）
├── mcp_server_streamable.py # Streamable HTTP 传输服务器（127.0.0.1:8000/mcp）
├── mcp_client.py            # LangChain MCP 客户端（Agent 演示）
├── mcp_demo.py              # bing-cn-mcp 第三方 MCP 接入演示
└── .env                     # API 密钥（DASHSCOPE_API_KEY 等，勿提交）
```

## 环境准备

```powershell
# Python 3.12
pip install "mcp>=1.28.1" langchain langchain-openai langchain-mcp-adapters python-dotenv -i https://pypi.tuna.tsinghua.edu.cn/simple
```

在 `.env` 中配置模型密钥：

```
DASHSCOPE_API_KEY=你的阿里云DashScope密钥
```

模型使用阿里云 `qwen3.7-plus`（OpenAI 兼容模式），也可在 `mcp_client.py` 中换成其他模型。

## 三种传输方式的服务器

三个服务器实现完全相同的 `get_today` 工具，只是传输层不同：

| 文件 | 传输方式 | 端点 | 特点 |
|------|----------|------|------|
| `mcp_server_stdio.py` | stdio | 标准输入/输出 | 由客户端拉起子进程，适合本地集成 |
| `mcp_server_sse.py` | SSE | `http://127.0.0.1:8000/sse` | 服务常驻，长连接推送 |
| `mcp_server_streamable.py` | Streamable HTTP | `http://127.0.0.1:8000/mcp` | 服务常驻，当前官方推荐 |

启动方式（stdio 服务器启动后静默等待是正常现象，它只响应 MCP 协议消息）：

```powershell
python mcp_server_stdio.py       # 前台运行，Ctrl+C 停止
python mcp_server_sse.py         # 监听 8000 端口
python mcp_server_streamable.py  # 监听 8000 端口
```

注意：SSE 与 Streamable HTTP 服务器都用 8000 端口，**二者只能同时运行一个**。

## 运行客户端

先启动其中一个服务器（SSE 或 Streamable HTTP），再运行客户端：

```powershell
python mcp_client.py
```

客户端流程：`MultiServerMCPClient` 连接 MCP 服务器 → `get_tools()` 拉取工具 → `create_agent` 创建 Agent → 用户提问"今天几号?" → Agent 自主调用 `get_today` → 输出最终回答。

运行输出示例：

```
--- [1] AIMessage ---
工具调用: get_today {} id: call_xxx

--- [2] ToolMessage ---
工具返回: get_today call_xxx -> 2026-11-26

最终回答: 今天是 2026 年 11 月 26 日。
```

切换传输方式只需修改 `mcp_client.py` 中的客户端配置：

```python
client = MultiServerMCPClient(
    {
        "date-tool-stdio": {
            "transport": "stdio",
            "command": "python",
            "args": ["mcp_server_stdio.py"],
        },
        # "date-tool-sse": {"transport": "sse", "url": "http://127.0.0.1:8000/sse"},
        "date-tool-streamable": {"transport": "streamable_http", "url": "http://127.0.0.1:8000/mcp"},
    }
)
```

`mcp_demo.py` 则演示接入第三方 MCP（必应中文搜索）， Agent 可自主完成"搜索 → 抓取网页 → 总结回答"。

## 已踩过的坑（重要）

1. **脚本不能命名为 `mcp.py`**：会遮蔽官方 `mcp` 库，导致 `langchain_mcp_adapters` 循环导入（`ImportError: partially initialized module`）。
2. **本地服务必须绕过系统代理**：本机开启系统代理（如 Clash，127.0.0.1:7897）时，httpx 会把发往 `127.0.0.1:8000` 的请求交给代理，返回 `502 Bad Gateway`。客户端需设置：

   ```python
   os.environ.setdefault("NO_PROXY", "127.0.0.1,localhost")
   ```

3. **`.env` 必须加载**：忘了 `load_dotenv()` 会导致 `api_key` 为 None，报 `Missing credentials`。
4. **stdio 服务器启动后"没反应"是正常的**：它监听标准输入，只认 JSON-RPC 协议消息，由 MCP 客户端启动使用。
5. **LangChain 消息对象用 `.content` 取内容**：`result['messages'][-1].content`，不能用字典下标 `['content']`。
6. **`create_agent` 没有 `verbose` 参数**（langchain 1.x）：调试输出用 `debug=True`。
