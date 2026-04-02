### 1.调用链路
知识核心：

+ **API key 只能放服务端，不能直接写在 React 前端里**。OpenAI 官方文档明确要求不要把 API key 暴露在浏览器或客户端代码中，而应通过环境变量或密钥管理方式在服务端安全加载。
+ **OpenAI API 用 Bearer 方式鉴权**，请求头形如 `Authorization: Bearer OPENAI_API_KEY`。
+ 现在官方的主线能力里，**Responses API** 是核心接口之一；做流式输出时，可以在 Responses API 请求里设置 `stream: true`。
+ 流式返回采用 **SSE / 语义事件流**，可以边生成边消费，不必等整段文本全部完成。
+ React 页面 -> 你自己的后端接口 -> OpenAI API

<!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2026/png/61538743/1774054738774-fffc44cf-bff7-46cd-bef7-c7809fc5c532.png)

```javascript

结论 A：React 项目里，AI 接口不能直接在组件里拿 key 调（因为 key 会暴露）
fetch("https://api.openai.com/v1/...", {
  headers: {
    Authorization: `Bearer ${OPENAI_API_KEY}`
  }
})

结论 B：你的 React 项目应该只请求自己的后端
fetch("/api/ai/recommend", {
  method: "POST",
  body: JSON.stringify({ query: userInput })
})

```

### 2.制作本地 AI 后端
```javascript

1.确认node，npm
node -v
npm -v

2.新建后端文件夹
mkdir ai-server
cd ai-server

3.初始化
npm init -y

4.安装express dependencies
npm install express cors dotenv

openAI
npm install openai

```

```javascript

express：作用：构建web服务（http server）；本质：封装了node原生http模块；提供能力：1.路由；2.中间件机制（核心）；3.请求/响应对象封装（req/rep）
import express from "express";

cors：cross-origin resource sharing跨域资源共享；作用：解决跨域问题；前后端不同端口不同源=浏览器默认禁止
import cors from "cors";

dotenv：作用：加载。env文件到process。env；用于管理KEY；数据库密码；端口号等配置
import dotenv from "dotenv";

dotenv。config（）启用
dotenv.config();

app：整个后端服务器：注册中间件；定义路由；启动服务
const app = express();

// 允许跨域
app.use(cors());

// 解析 json 请求体
非常关键！作用：把请求体JSON转为JS对象，挂到req。body
app.use(express.json());

// 测试接口
app.get("/", (req, res) => {
  res.send("后端服务已启动");
});

// 测试 POST 接口
app.post("/api/test", (req, res) => {
  console.log("收到前端数据：", req.body);

  res.json({
    message: "后端收到请求成功",
    data: req.body,
  });
});

const PORT = 3001;

app.listen(PORT, () => {
  console.log(`server running at http://localhost:${PORT}`);
});


整个流程：1.加载环境变量（dotenv）
  2.创建express app
  3.注册中间件 cors + json解析
  4.注册路由 get， post /api/test
  5.启动服务器监听3001端口
请求进入后：
  请求 - cors - json解析 - 路由匹配 - 执行处理函数 - 返回响应

```

```javascript
{
  "name": "ai-server",
  "version": "1.0.0",
  "description": "",
  "main": "server.js",
  "type": "module",
  "scripts": {
    "dev": "node server.js"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "dependencies": {
    "cors": "^2.8.5",
    "dotenv": "^16.4.5",
    "express": "^4.21.0",
    "openai": "^4.0.0"
  }
}

```

```javascript
OPENAI_API_KEY=OpenAI key
```

```javascript
1.最简单的目录结构
ai-server/
  node_modules/
  .env
  package.json
  server.js

2.升级结构
ai-server/
  routes/
  controllers/
  services/
  .env
  package.json
  server.js
```

```javascript
热更新
npm install -D nodemon

package.json
"scripts": {
  "dev": "nodemon server.js"
}
```

### 3.接入 AI 商品推荐接口
#### 1.在 server.js 基础上，加上 AI 接口
```javascript
import express from "express";
import cors from "cors";
import dotenv from "dotenv";
import OpenAI from "openai";

dotenv.config();

const app = express();

app.use(cors());
app.use(express.json());

// ✅ 初始化 AI
const client = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
});

// ✅ 测试接口（保留）
app.get("/", (req, res) => {
  res.send("后端服务已启动");
});

// ✅ AI 推荐接口
app.post("/api/ai/recommend", async (req, res) => {
  try {
    const { query } = req.body;

    if (!query || !query.trim()) {
      return res.status(400).json({
        message: "query 不能为空",
      });
    }

    const response = await client.responses.create({
      model: "gpt-5",
      input: [
        {
          role: "system",
          content:
            "你是一个电商商品推荐助手，请根据用户需求推荐商品，并给出理由。",
        },
        {
          role: "user",
          content: `用户需求：${query}`,
        },
      ],
    });

    return res.json({
      content: response.output_text,
    });
  } catch (error) {
    console.error("AI recommend error:", error);

    return res.status(500).json({
      message: "AI 推荐失败",
    });
  }
});

const PORT = 3001;

app.listen(PORT, () => {
  console.log(`server running at http://localhost:${PORT}`);
});
```

```javascript
使用浏览器/postman测试AI接口
POST http://localhost:3001/api/ai/recommend

postman/body/raw
{
  "query": "我预算3000，想买拍照好的手机"
}

postman/headers
Content-Type:application/json

```

#### 2.mock AI 数据返回
```javascript
import { useState } from "react";
import { postAiRecommend } from "@/api/ai";

import "./aiRecommend.scss";

const quickQuestions = [
  "我预算3000，想买拍照好的手机",
  "推荐一款适合打游戏的高性价比手机",
  "给父母买手机，要求大屏和续航好",
];

export default function AiRecommend() {
  const [query, setQuery] = useState("");
  const [result, setResult] = useState("");
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState("");

  const handleAskAI = async (customQuery?: string) => {
    const text = (customQuery ?? query).trim();
    if (!text) return;

    try {
      setLoading(true);
      setError("");
      setResult("");

      const res = await postAiRecommend({ query: text });
      setResult(res.data.content || "暂无推荐结果");
    } catch (err: any) {
      console.error("handleAskAI error:", err);
      setError(
        err?.response?.data?.message || err?.message || "请求失败，请稍后重试",
      );
    } finally {
      setLoading(false);
    }
  };

  const handleClickQuickQuestion = (text: string) => {
    setQuery(text);
    handleAskAI(text);
  };

  return (
    <div className="ai-recommend">
      <div className="ai-recommend__header">
        <h2 className="ai-recommend__title">AI 选购助手</h2>
        <p className="ai-recommend__desc">
          告诉我你的预算和需求，我来帮你推荐更合适的商品
        </p>
      </div>

      <div className="ai-recommend__quick-list">
        {quickQuestions.map((item) => (
          <button
            key={item}
            className="ai-recommend__quick-item"
            onClick={() => handleClickQuickQuestion(item)}
            disabled={loading}
          >
            {item}
          </button>
        ))}
      </div>

      <textarea
        className="ai-recommend__textarea"
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="例如：我预算3000，想买拍照好的手机"
        rows={4}
      />

      <button
        className="ai-recommend__button"
        onClick={() => handleAskAI()}
        disabled={loading}
      >
        {loading ? "分析中..." : "开始推荐"}
      </button>

      {error ? <div className="ai-recommend__error">{error}</div> : null}

      {!loading && !error && !result ? (
        <div className="ai-recommend__empty">
          你可以输入预算、用途、品牌偏好等信息，例如“预算 4000，偏向拍照和轻薄”
        </div>
      ) : null}

      {loading ? (
        <div className="ai-recommend__loading">
          AI 正在分析你的需求，请稍候...
        </div>
      ) : null}

      {result ? (
        <div className="ai-recommend__result">
          <h3 className="ai-recommend__result-title">推荐结果</h3>
          <div className="ai-recommend__result-content">{result}</div>
        </div>
      ) : null}
    </div>
  );
}

```

```javascript
.ai-recommend {
  margin: 16px 0;
  padding: 16px;
  background: #fff;
  border-radius: 12px;

  &__header {
    margin-bottom: 12px;
  }

  &__title {
    margin: 0;
    font-size: 18px;
    font-weight: 600;
    color: #222;
  }

  &__desc {
    margin: 6px 0 0;
    font-size: 13px;
    color: #888;
    line-height: 1.6;
  }

  &__quick-list {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-bottom: 12px;
  }

  &__quick-item {
    padding: 8px 12px;
    border: 1px solid #e5e6eb;
    border-radius: 999px;
    background: #f7f8fa;
    font-size: 13px;
    color: #444;
    cursor: pointer;
  }

  &__textarea {
    width: 100%;
    min-height: 96px;
    padding: 12px;
    border: 1px solid #ddd;
    border-radius: 8px;
    resize: vertical;
    font-size: 14px;
    line-height: 1.6;
    box-sizing: border-box;
    outline: none;

    &:focus {
      border-color: #666;
    }
  }

  &__button {
    margin-top: 12px;
    padding: 10px 16px;
    border: none;
    border-radius: 8px;
    background: #222;
    color: #fff;
    cursor: pointer;

    &:disabled {
      opacity: 0.6;
      cursor: not-allowed;
    }
  }

  &__error {
    margin-top: 12px;
    color: #d93025;
    font-size: 14px;
  }

  &__empty,
  &__loading {
    margin-top: 16px;
    padding: 12px;
    border-radius: 8px;
    background: #f7f8fa;
    color: #666;
    font-size: 14px;
    line-height: 1.7;
  }

  &__result {
    margin-top: 16px;
    padding: 12px;
    background: #f7f8fa;
    border-radius: 8px;
  }

  &__result-title {
    margin: 0 0 8px;
    font-size: 16px;
    color: #333;
  }

  &__result-content {
    white-space: pre-wrap;
    line-height: 1.8;
    color: #444;
    font-size: 14px;
  }
}
```

```javascript
import axios from "axios";

export type ReqAiRecommend = {
  query: string;
};

export type ResAiRecommend = {
  content: string;
};

export function postAiRecommend(data: ReqAiRecommend) {
  return axios.post<ResAiRecommend>(
    先使用本地后端地址，TODO：解决跨域问题
    "http://localhost:3001/api/ai/recommend",
    data,
  );
}

```

#### 3.更改架构
```javascript
流式返回AI数据

现在： React -> Node 后端 -> 一次性 res.json(...)
优化：	React -> Node 后端 -> chunk 分段写出 -> React 持续读取

```

```javascript
app.post("/api/ai/recommend", async (req, res) => {
  try {
    const query = req.body?.query;

    if (!query || !String(query).trim()) {
      return res.status(400).json({
        message: "query 不能为空",
      });
    }

    let result = "";

    if (query.includes("拍照")) {
      result = `
【推荐商品】
高像素拍照手机

【推荐理由】
1. 更适合日常拍照和旅行记录
2. 夜景、人像表现更好
3. 更适合注重影像体验的用户

【适合人群】
喜欢拍照、记录生活、经常发社交媒体的用户
`;
    } else if (query.includes("游戏")) {
      result = `
【推荐商品】
高性能游戏手机

【推荐理由】
1. 处理器性能更强，适合大型游戏
2. 散热和续航表现更稳定
3. 高刷屏体验更流畅

【适合人群】
重度手游用户、注重性能体验的用户
`;
    } else {
      result = `
【推荐商品】
高性价比全能手机

【推荐理由】
1. 价格和配置更均衡
2. 适合大多数日常使用场景
3. 在预算范围内更容易买到综合表现好的产品

【适合人群】
预算明确、希望兼顾性能和日常体验的用户
`;
    }

    res.setHeader("Content-Type", "text/plain; charset=utf-8");
    res.setHeader("Cache-Control", "no-cache");
    res.setHeader("Connection", "keep-alive");

    const chars = result.split("");

    let index = 0;

    const timer = setInterval(() => {
      if (index < chars.length) {
        res.write(chars[index]);
        index += 1;
      } else {
        clearInterval(timer);
        res.end();
      }
    }, 30);
  } catch (error) {
    console.error("mock stream error:", error);
    res.status(500).end("模拟流式返回失败");
  }
});
```

```javascript
前端需要新增一个专门做流式数据的函数

export async function streamAiRecommend(query: string) {
  const res = await fetch("http://localhost:3001/api/ai/recommend", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify({ query }),
  });

  if (!res.ok) {
    throw new Error("流式请求失败");
  }

  if (!res.body) {
    throw new Error("当前浏览器不支持流式读取");
  }

  return res.body;
}
```

```javascript
import { useState } from "react";
import { streamAiRecommend } from "@/api/ai";

import "./aiRecommend.scss";

const quickQuestions = [
  "我预算3000，想买拍照好的手机",
  "推荐一款适合打游戏的高性价比手机",
  "给父母买手机，要求大屏和续航好",
];

export default function AiRecommend() {
  const [query, setQuery] = useState("");
  const [result, setResult] = useState("");
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState("");

  const handleAskAI = async (customQuery?: string) => {
    const text = (customQuery ?? query).trim();
    if (!text) return;

    try {
      setLoading(true);
      setError("");
      setResult("");

      const stream = await streamAiRecommend(text);
      const reader = stream.getReader();
      const decoder = new TextDecoder("utf-8");

      let done = false;

      while (!done) {
        const { value, done: readerDone } = await reader.read();
        done = readerDone;

        if (value) {
          const chunk = decoder.decode(value, { stream: true });
          setResult((prev) => prev + chunk);
        }
      }
    } catch (err: any) {
      console.error("handleAskAI error:", err);
      setError(err?.message || "请求失败，请稍后重试");
    } finally {
      setLoading(false);
    }
  };

  const handleClickQuickQuestion = (text: string) => {
    setQuery(text);
    handleAskAI(text);
  };

  return (
    <div className="ai-recommend">
      <div className="ai-recommend__header">
        <h2 className="ai-recommend__title">AI 选购助手</h2>
        <p className="ai-recommend__desc">
          告诉我你的预算和需求，我会边分析边给出推荐
        </p>
      </div>

      <div className="ai-recommend__quick-list">
        {quickQuestions.map((item) => (
          <button
            key={item}
            className="ai-recommend__quick-item"
            onClick={() => handleClickQuickQuestion(item)}
            disabled={loading}
          >
            {item}
          </button>
        ))}
      </div>

      <textarea
        className="ai-recommend__textarea"
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="例如：我预算3000，想买拍照好的手机"
        rows={4}
      />

      <button
        className="ai-recommend__button"
        onClick={() => handleAskAI()}
        disabled={loading}
      >
        {loading ? "分析中..." : "开始推荐"}
      </button>

      {error ? <div className="ai-recommend__error">{error}</div> : null}

      {!loading && !error && !result ? (
        <div className="ai-recommend__empty">
          你可以输入预算、用途、品牌偏好等信息，例如“预算 4000，偏向拍照和轻薄”
        </div>
      ) : null}

      {result ? (
        <div className="ai-recommend__result">
          <h3 className="ai-recommend__result-title">推荐结果</h3>
          <div className="ai-recommend__result-content">{result}</div>
        </div>
      ) : null}
    </div>
  );
}
```

#### 4.停止生成+重新生成+输出状态分层
```javascript
export async function streamAiRecommend(
  query: string,
  signal?: AbortSignal,
) {
  const res = await fetch("http://localhost:3001/api/ai/recommend", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
    },
    body: JSON.stringify({ query }),
    signal,
  });

  if (!res.ok) {
    throw new Error("流式请求失败");
  }

  if (!res.body) {
    throw new Error("当前浏览器不支持流式读取");
  }

  return res.body;
}
```

```javascript
import { useRef, useState } from "react";
import { streamAiRecommend } from "@/api/ai";

import "./aiRecommend.scss";

const quickQuestions = [
  "我预算3000，想买拍照好的手机",
  "推荐一款适合打游戏的高性价比手机",
  "给父母买手机，要求大屏和续航好",
];

export default function AiRecommend() {
  const [query, setQuery] = useState("");
  const [result, setResult] = useState("");
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState("");
  const [isStopped, setIsStopped] = useState(false);

  const controllerRef = useRef<AbortController | null>(null);

  const handleAskAI = async (customQuery?: string) => {
    const text = (customQuery ?? query).trim();
    if (!text) return;

    if (controllerRef.current) {
      controllerRef.current.abort();
    }

    const controller = new AbortController();
    controllerRef.current = controller;

    try {
      setLoading(true);
      setError("");
      setResult("");
      setIsStopped(false);

      const stream = await streamAiRecommend(text, controller.signal);
      const reader = stream.getReader();
      const decoder = new TextDecoder("utf-8");

      let done = false;

      while (!done) {
        const { value, done: readerDone } = await reader.read();
        done = readerDone;

        if (value) {
          const chunk = decoder.decode(value, { stream: true });
          setResult((prev) => prev + chunk);
        }
      }
    } catch (err: any) {
      if (err?.name === "AbortError") {
        setIsStopped(true);
      } else {
        console.error("handleAskAI error:", err);
        setError(err?.message || "请求失败，请稍后重试");
      }
    } finally {
      setLoading(false);
      controllerRef.current = null;
    }
  };

  const handleStop = () => {
    controllerRef.current?.abort();
  };

  const handleRegenerate = () => {
    handleAskAI();
  };

  const handleClickQuickQuestion = (text: string) => {
    setQuery(text);
    handleAskAI(text);
  };

  return (
    <div className="ai-recommend">
      <div className="ai-recommend__header">
        <h2 className="ai-recommend__title">AI 选购助手</h2>
        <p className="ai-recommend__desc">
          告诉我你的预算和需求，我会边分析边给出推荐
        </p>
      </div>

      <div className="ai-recommend__quick-list">
        {quickQuestions.map((item) => (
          <button
            key={item}
            className="ai-recommend__quick-item"
            onClick={() => handleClickQuickQuestion(item)}
            disabled={loading}
          >
            {item}
          </button>
        ))}
      </div>

      <textarea
        className="ai-recommend__textarea"
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="例如：我预算3000，想买拍照好的手机"
        rows={4}
      />

      <div className="ai-recommend__actions">
        <button
          className="ai-recommend__button"
          onClick={() => handleAskAI()}
          disabled={loading}
        >
          {loading ? "分析中..." : "开始推荐"}
        </button>

        {loading ? (
          <button
            className="ai-recommend__button ai-recommend__button--secondary"
            onClick={handleStop}
          >
            停止生成
          </button>
        ) : result ? (
          <button
            className="ai-recommend__button ai-recommend__button--secondary"
            onClick={handleRegenerate}
          >
            重新生成
          </button>
        ) : null}
      </div>

      {error ? <div className="ai-recommend__error">{error}</div> : null}

      {isStopped && !loading ? (
        <div className="ai-recommend__tips">已停止生成，可继续重新生成。</div>
      ) : null}

      {!loading && !error && !result ? (
        <div className="ai-recommend__empty">
          你可以输入预算、用途、品牌偏好等信息，例如“预算4000，偏向拍照和轻薄”
        </div>
      ) : null}

      {result ? (
        <div className="ai-recommend__result">
          <h3 className="ai-recommend__result-title">推荐结果</h3>
          <div className="ai-recommend__result-content">{result}</div>
        </div>
      ) : null}
    </div>
  );
}
```

```javascript
scss新增

.ai-recommend {
  &__actions {
    display: flex;
    gap: 8px;
    margin-top: 12px;
  }

  &__button--secondary {
    background: #f3f4f6;
    color: #333;
    border: 1px solid #ddd;
  }

  &__tips {
    margin-top: 12px;
    padding: 10px 12px;
    border-radius: 8px;
    background: #fff7e6;
    color: #9a6700;
    font-size: 14px;
  }
}
```

#### 5.AI 输出内容结构化渲染
```javascript
export type ParsedAiRecommend = {
  product: string;
  reasons: string[];
  audience: string;
};

export function parseAiRecommendText(text: string): ParsedAiRecommend | null {
  if (!text.trim()) return null;

  const productMatch = text.match(/【推荐商品】\s*([\s\S]*?)(?=【推荐理由】|$)/);
  const reasonsMatch = text.match(/【推荐理由】\s*([\s\S]*?)(?=【适合人群】|$)/);
  const audienceMatch = text.match(/【适合人群】\s*([\s\S]*?)$/);

  const product = productMatch?.[1]?.trim() || "";
  const reasonsRaw = reasonsMatch?.[1]?.trim() || "";
  const audience = audienceMatch?.[1]?.trim() || "";

  const reasons = reasonsRaw
    .split("\n")
    .map((item) => item.trim())
    .filter(Boolean)
    .map((item) => item.replace(/^\d+\.\s*/, ""));

  if (!product && !reasons.length && !audience) {
    return null;
  }

  return {
    product,
    reasons,
    audience,
  };
}
```

```javascript
import { parseAiRecommendText } from "@/utils/parseAiRecommend";

const parsedResult = useMemo(() => {
  return parseAiRecommendText(result);
}, [result]);

{result ? (
  <div className="ai-recommend__result">
    <h3 className="ai-recommend__result-title">推荐结果</h3>
    <div className="ai-recommend__result-content">{result}</div>
  </div>
) : null}替换为：

{result ? (
  <div className="ai-recommend__result">
    <h3 className="ai-recommend__result-title">推荐结果</h3>

    {parsedResult ? (
      <div className="ai-recommend__cards">
        <div className="ai-recommend__card">
          <div className="ai-recommend__card-label">推荐商品</div>
          <div className="ai-recommend__card-value">{parsedResult.product}</div>
        </div>

        <div className="ai-recommend__card">
          <div className="ai-recommend__card-label">推荐理由</div>
          <ul className="ai-recommend__reason-list">
            {parsedResult.reasons.map((item) => (
              <li key={item} className="ai-recommend__reason-item">
                {item}
              </li>
            ))}
          </ul>
        </div>

        <div className="ai-recommend__card">
          <div className="ai-recommend__card-label">适合人群</div>
          <div className="ai-recommend__card-value">{parsedResult.audience}</div>
        </div>
      </div>
    ) : (
      <div className="ai-recommend__result-content">{result}</div>
    )}
  </div>
) : null}
```

```javascript
新增
.ai-recommend {
  &__cards {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  &__card {
    padding: 12px;
    background: #fff;
    border: 1px solid #ececec;
    border-radius: 10px;
  }

  &__card-label {
    margin-bottom: 8px;
    font-size: 13px;
    color: #888;
  }

  &__card-value {
    font-size: 14px;
    color: #333;
    line-height: 1.8;
    white-space: pre-wrap;
  }

  &__reason-list {
    margin: 0;
    padding-left: 18px;
  }

  &__reason-item {
    margin-bottom: 6px;
    color: #333;
    line-height: 1.8;
    font-size: 14px;
  }
}
```

#### 6.流式打字光标+markdown/富文本显示的轻量升级
```javascript

流式打字光标
<div className="ai-recommend__result-content">{result}</div>
替换为：

<div className="ai-recommend__result-content">
  {result}
  {loading ? <span className="ai-recommend__cursor">|</span> : null}
</div>

样式补充    
.ai-recommend {
  &__cursor {
    display: inline-block;
    margin-left: 2px;
    font-weight: 600;
    animation: aiCursorBlink 1s step-start infinite;
  }
}

@keyframes aiCursorBlink {
  50% {
    opacity: 0;
  }
}   


富文本显示的轻量升级
const showStructured = !loading && parsedResult;

{result ? (
  <div className="ai-recommend__result">
    <h3 className="ai-recommend__result-title">推荐结果</h3>

  把这里的parsedResult更改为了showStructured（组件会在完全翻译返回数据后再渲染结构化，避免用户收到停止生成，仍旧渲染dom结构的措施）
    {showStructured ? (
      <div className="ai-recommend__cards">
        ...
      </div>
    ) : (
      <div className="ai-recommend__result-content">
        {result}
        {loading ? <span className="ai-recommend__cursor">|</span> : null}
      </div>
    )}
  </div>
) : null}
```

#### 7.轻量消息历史
```javascript
type MessageItem = {
  id: string;
  role: "user" | "assistant";
  content: string;
};

const [result, setResult] = useState("");替换为：
const [messages, setMessages] = useState<MessageItem[]>([]);推荐直接用 messages 作为唯一结果源。

const handleAskAI = async (customQuery?: string) => {
  const text = (customQuery ?? query).trim();
  if (!text) return;

  if (controllerRef.current) {
    controllerRef.current.abort();
  }

  const controller = new AbortController();
  controllerRef.current = controller;

  const userMessageId = `${Date.now()}-user`;
  const assistantMessageId = `${Date.now()}-assistant`;

  try {
    setLoading(true);
    setError("");
    setIsStopped(false);

    setMessages((prev) => [
      ...prev,
      {
        id: userMessageId,
        role: "user",
        content: text,
      },
      {
        id: assistantMessageId,
        role: "assistant",
        content: "",
      },
    ]);

    setQuery("");

    const stream = await streamAiRecommend(text, controller.signal);
    const reader = stream.getReader();
    const decoder = new TextDecoder("utf-8");

    let done = false;

    while (!done) {
      const { value, done: readerDone } = await reader.read();
      done = readerDone;

      if (value) {
        const chunk = decoder.decode(value, { stream: true });

        setMessages((prev) =>
          prev.map((item) =>
            item.id === assistantMessageId
              ? { ...item, content: item.content + chunk }
              : item,
          ),
        );
      }
    }
  } catch (err: any) {
    if (err?.name === "AbortError") {
      setIsStopped(true);
    } else {
      console.error("handleAskAI error:", err);
      setError(err?.message || "请求失败，请稍后重试");
    }
  } finally {
    setLoading(false);
    controllerRef.current = null;
  }
};
```

```javascript
完整代码

import { useRef, useState } from "react";
import { streamAiRecommend } from "@/api/ai";

import "./aiRecommend.scss";

const quickQuestions = [
  "我预算3000，想买拍照好的手机",
  "推荐一款适合打游戏的高性价比手机",
  "给父母买手机，要求大屏和续航好",
];

type MessageItem = {
  id: string;
  role: "user" | "assistant";
  content: string;
};

export default function AiRecommend() {
  const [query, setQuery] = useState("");
  const [messages, setMessages] = useState<MessageItem[]>([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState("");
  const [isStopped, setIsStopped] = useState(false);

  const controllerRef = useRef<AbortController | null>(null);

  const handleAskAI = async (customQuery?: string) => {
    const text = (customQuery ?? query).trim();
    if (!text) return;

    if (controllerRef.current) {
      controllerRef.current.abort();
    }

    const controller = new AbortController();
    controllerRef.current = controller;

    const timestamp = Date.now();
    const userMessageId = `${timestamp}-user`;
    const assistantMessageId = `${timestamp}-assistant`;

    try {
      setLoading(true);
      setError("");
      setIsStopped(false);

      setMessages((prev) => [
        ...prev,
        {
          id: userMessageId,
          role: "user",
          content: text,
        },
        {
          id: assistantMessageId,
          role: "assistant",
          content: "",
        },
      ]);

      setQuery("");

      const stream = await streamAiRecommend(text, controller.signal);
      const reader = stream.getReader();
      const decoder = new TextDecoder("utf-8");

      let done = false;

      while (!done) {
        const { value, done: readerDone } = await reader.read();
        done = readerDone;

        if (value) {
          const chunk = decoder.decode(value, { stream: true });

          setMessages((prev) =>
            prev.map((item) =>
              item.id === assistantMessageId
                ? { ...item, content: item.content + chunk }
                : item,
            ),
          );
        }
      }
    } catch (err: any) {
      if (err?.name === "AbortError") {
        setIsStopped(true);
      } else {
        console.error("handleAskAI error:", err);
        setError(err?.message || "请求失败，请稍后重试");
      }
    } finally {
      setLoading(false);
      controllerRef.current = null;
    }
  };

  const handleStop = () => {
    controllerRef.current?.abort();
  };

  const handleRegenerate = () => {
    const lastUserMessage = [...messages]
      .reverse()
      .find((item) => item.role === "user");

    if (!lastUserMessage) return;

    handleAskAI(lastUserMessage.content);
  };

  const handleClickQuickQuestion = (text: string) => {
    setQuery(text);
    handleAskAI(text);
  };

  const handleClearMessages = () => {
    if (loading) {
      controllerRef.current?.abort();
    }

    setMessages([]);
    setError("");
    setIsStopped(false);
  };

  const lastMessageId = messages[messages.length - 1]?.id;

  return (
    <div className="ai-recommend">
      <div className="ai-recommend__header">
        <h2 className="ai-recommend__title">AI 选购助手</h2>
        <p className="ai-recommend__desc">
          告诉我你的预算和需求，我会边分析边给出推荐
        </p>
      </div>

      <div className="ai-recommend__quick-list">
        {quickQuestions.map((item) => (
          <button
            key={item}
            className="ai-recommend__quick-item"
            onClick={() => handleClickQuickQuestion(item)}
            disabled={loading}
          >
            {item}
          </button>
        ))}
      </div>

      <textarea
        className="ai-recommend__textarea"
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="例如：我预算3000，想买拍照好的手机"
        rows={4}
      />

      <div className="ai-recommend__actions">
        <button
          className="ai-recommend__button"
          onClick={() => handleAskAI()}
          disabled={loading}
        >
          {loading ? "分析中..." : "开始推荐"}
        </button>

        {loading ? (
          <button
            className="ai-recommend__button ai-recommend__button--secondary"
            onClick={handleStop}
          >
            停止生成
          </button>
        ) : messages.length > 0 ? (
          <button
            className="ai-recommend__button ai-recommend__button--secondary"
            onClick={handleRegenerate}
          >
            重新生成
          </button>
        ) : null}

        {messages.length > 0 ? (
          <button
            className="ai-recommend__button ai-recommend__button--secondary"
            onClick={handleClearMessages}
          >
            清空会话
          </button>
        ) : null}
      </div>

      {error ? <div className="ai-recommend__error">{error}</div> : null}

      {isStopped && !loading ? (
        <div className="ai-recommend__tips">已停止生成，可继续重新生成。</div>
      ) : null}

      {!loading && !error && messages.length === 0 ? (
        <div className="ai-recommend__empty">
          你可以输入预算、用途、品牌偏好等信息，例如“预算4000，偏向拍照和轻薄”
        </div>
      ) : null}

      {messages.length > 0 ? (
        <div className="ai-recommend__message-list">
          {messages.map((item) => (
            <div
              key={item.id}
              className={`ai-recommend__message ai-recommend__message--${item.role}`}
            >
              <div className="ai-recommend__message-role">
                {item.role === "user" ? "我" : "AI"}
              </div>

              <div className="ai-recommend__message-content">
                {item.content}
                {loading &&
                item.role === "assistant" &&
                item.id === lastMessageId ? (
                  <span className="ai-recommend__cursor">|</span>
                ) : null}
              </div>
            </div>
          ))}
        </div>
      ) : null}
    </div>
  );
}
```

```javascript
补充
.ai-recommend {
  &__message-list {
    margin-top: 16px;
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  &__message {
    padding: 12px;
    border-radius: 10px;
    line-height: 1.8;
    font-size: 14px;
  }

  &__message--user {
    align-self: flex-end;
    background: #222;
    color: #fff;
    max-width: 80%;
  }

  &__message--assistant {
    align-self: stretch;
    background: #f7f8fa;
    color: #333;
  }

  &__message-role {
    margin-bottom: 6px;
    font-size: 12px;
    opacity: 0.7;
  }

  &__message-content {
    white-space: pre-wrap;
    word-break: break-word;
  }
}
```

#### 8.轻量历史记录
```javascript
export type ParsedAiRecommend = {
  product: string;
  reasons: string[];
  audience: string;
};

export function parseAiRecommendText(text: string): ParsedAiRecommend | null {
  if (!text.trim()) return null;

  const productMatch = text.match(/【推荐商品】\s*([\s\S]*?)(?=【推荐理由】|$)/);
  const reasonsMatch = text.match(/【推荐理由】\s*([\s\S]*?)(?=【适合人群】|$)/);
  const audienceMatch = text.match(/【适合人群】\s*([\s\S]*?)$/);

  const product = productMatch?.[1]?.trim() || "";
  const reasonsRaw = reasonsMatch?.[1]?.trim() || "";
  const audience = audienceMatch?.[1]?.trim() || "";

  const reasons = reasonsRaw
    .split("\n")
    .map((item) => item.trim())
    .filter(Boolean)
    .map((item) => item.replace(/^\d+\.\s*/, ""));

  if (!product && !reasons.length && !audience) {
    return null;
  }

  return {
    product,
    reasons,
    audience,
  };
}
```

```javascript
import { useEffect, useMemo, useRef, useState } from "react";
import { streamAiRecommend } from "@/api/ai";
import { parseAiRecommendText } from "@/utils/parseAiRecommend";

import "./aiRecommend.scss";

const quickQuestions = [
  "我预算3000，想买拍照好的手机",
  "推荐一款适合打游戏的高性价比手机",
  "给父母买手机，要求大屏和续航好",
];

const AI_RECOMMEND_HISTORY_KEY = "ai_recommend_history";

type MessageItem = {
  id: string;
  role: "user" | "assistant";
  content: string;
};

function getInitialMessages(): MessageItem[] {
  try {
    const raw = localStorage.getItem(AI_RECOMMEND_HISTORY_KEY);
    if (!raw) return [];

    const parsed = JSON.parse(raw);

    if (!Array.isArray(parsed)) return [];

    return parsed.filter(
      (item) =>
        item &&
        typeof item.id === "string" &&
        (item.role === "user" || item.role === "assistant") &&
        typeof item.content === "string",
    );
  } catch (error) {
    console.error("读取 AI 历史记录失败:", error);
    return [];
  }
}

export default function AiRecommend() {
  const [query, setQuery] = useState("");
  const [messages, setMessages] = useState<MessageItem[]>(getInitialMessages);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState("");
  const [isStopped, setIsStopped] = useState(false);

  const controllerRef = useRef<AbortController | null>(null);

  const lastMess