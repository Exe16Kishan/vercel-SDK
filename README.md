# 🧠 Vercel AI SDK Learning Guide  
_Building Generative-AI Apps & Autonomous Agents with TypeScript_

---

## 🎯 What is the Vercel AI SDK?

Vercel AI SDK is an **open-source TypeScript toolkit** that unifies 20+ LLM providers (OpenAI, Anthropic, Google, Replicate, Cohere, Fireworks, Together, DeepSeek, Grok, etc.) behind a **single, streaming-first API**.  
It gives you:

| Capability | Why it matters for Generative AI & Agents |
|------------|-------------------------------------------|
| **Provider swap** | Change model with **1-line** – no prompt rewrites  |
| **Streaming UI** | Real-time tokens in React/Vue/Svelte via hooks (`useChat`, `useCompletion`)  |
| **Tool calling** | LLMs can **invoke your functions** (REST, DB, 3rd-party APIs) → autonomous agents  |
| **Generative UI** | LLM decides **which React component to render** and with what props  |
| **Edge-native** | Runs on Vercel Edge Functions → sub-100 ms cold-start, auto-scale  |
| **Multi-modal** | Text, image, structured objects, even **image generation** in 4.1+  |

---

## 📦 Core Packages

| Package | Purpose |
|---------|---------|
| `ai` | **Core** – `generateText`, `generateObject`, `streamText`, `streamObject`, tool orchestration |
| `@ai-sdk/ui` | **Hooks** – `useChat`, `useCompletion`, `useObject` (React/Vue/Svelte) |
| `@ai-sdk/provider-*` | **Adapters** – `openai`, `anthropic`, `google`, `replicate`, `xai`, etc. |

---

## 🚀 Quick Start – 30 s “Hello LLM”

```bash
npm i ai @ai-sdk/openai
```

```ts
// app/api/chat/route.ts
import { openai } from '@ai-sdk/openai';
import { streamText } from 'ai';

export async function POST(req: Request) {
  const { messages } = await req.json();
  const result = streamText({
    model: openai('gpt-4o'),
    messages,
  });
  return result.toDataStreamResponse(); // ➜ streaming to frontend
}
```

```tsx
// app/page.tsx
'use client';
import { useChat } from 'ai/react';

export default function Chat() {
  const { messages, input, handleInputChange, handleSubmit } = useChat();
  return (
    <form onSubmit={handleSubmit}>
      <input value={input} onChange={handleInputChange} placeholder="Ask me..." />
      {messages.map(m => (
        <div key={m.id} className={m.role}>
          {m.content}
        </div>
      ))}
    </form>
  );
}
```

Deploy to Vercel → instant global edge streaming.

---

## 🧠 Building Generative AI Features

| Pattern | Code Snippet |
|---------|--------------|
| **Structured JSON** | `const { object } = await generateObject({ model, schema: z.object({ city: z.string(), temp: z.number() }), prompt: 'Weather in Paris?' });` |
| **Image gen (4.1)** | `const { image } = await experimental_generateImage({ model: openai.image('dall-e-3'), prompt: 'cyber-panda' });` |
| **Provider switch** | swap `openai('gpt-4o')` ➜ `anthropic('claude-3-5-sonnet')` — zero other changes  |

---

## 🤖 Creating AI Agents

Agents = **LLM + tools + loop**.

### 1. Define Tools (Type-safe)

```ts
import { tool } from 'ai';
import { z } from 'zod';

const weatherTool = tool({
  description: 'Get current weather',
  parameters: z.object({ location: z.string() }),
  execute: async ({ location }) => {
    const res = await fetch(`https://wttr.in/${location}?format=j1`);
    return res.json();
  },
});
```

### 2. Run Agent Loop

```ts
import { generateText } from 'ai';
import { openai } from '@ai-sdk/openai';

const { text, toolCalls } = await generateText({
  model: openai('gpt-4o'),
  tools: { weather: weatherTool },
  prompt: 'Plan my day in Tokyo.',
});
// LLM can call weatherTool → you get structured answer
```

### 3. Autonomous Deployments
Vercel lets agents **create/destroy deployments** via:
- TypeScript SDK (`vercel` package)  
- REST API  
- MCP (Model-Context-Protocol) servers   
→ Build agents that spin up preview environments for every PR, or on user request.

---

## 🎨 Generative UI – LLM Renders React

```tsx
// app/actions.tsx
import { streamUI } from 'ai/rsc';
import { openai } from '@ai-sdk/openai';
import { z } from 'zod';

export async function showChart() {
  return streamUI({
    model: openai('gpt-4o'),
    prompt: 'Display a pie chart of wallet balances',
    tools: {
      showPie: {
        description: 'Show pie chart',
        parameters: z.object({ data: z.array(z.object({ label: z.string(), value: z.number() })) }),
        generate: async ({ data }) => <PieChart data={data} />, // ← React component
      },
    },
  });
}
```

LLM decides **which** component to call and with **what props** → streamed to client .

---

## ⚙️ Advanced Patterns

| Pattern | Vercel AI SDK helpers |
|---------|-----------------------|
| **Parallel tools** | `Promise.all(toolCalls.map(t => t.execute()))` |
| **Sequential agents** | `while (toolCalls.length) { const next = await runTools(); messages.push(next); }` |
| **Eval loops** | `streamObject` + `maxIterations` to self-correct  |
| **Background jobs** | `waitUntil()` or Inngest/Upstash Qstash for long agents  |

---

## 🗂️ Project Map – What to Build Next

```
├── 01-streaming-chat          (useChat)
├── 02-structured-output       (generateObject)
├── 03-tool-calling            (weather, calendar, DB)
├── 04-generative-ui           (charts, tables, forms)
├── 05-rag-chatbot             (pinecone, supabase, pgvector)
├── 06-multi-modal             (image in + image out)
├── 07-agent-orchestrator      (sequential/parallel)
├── 08-deployment-agent        (create Vercel project via SDK)
└── 09-mcp-ecosystem           (plug any MCP server)
```

Starter templates:  
`npm create next-app --example https://github.com/vercel/ai-chatbot`  
`npm create next-app --example https://github.com/vercel-labs/ai-sdk-preview-rsc-genui`

---

## 🧪 Dev Tips & Gotchas

- Always **validate & parse** with Zod – LLMs are non-deterministic.  
- Use **Edge Runtime** (`export const runtime = 'edge'`) for streaming.  
- Enable **Fluid Compute** for long agents (no 30 s timeout) .  
- Swap models in **1 line** – benchmark cost vs quality .  
- Cache **tool results** (Upstash Redis) to save tokens & latency.

---

## 📚 Cheat-Sheets & Links

| Resource | Link |
|----------|------|
| Official docs | https://ai-sdk.dev |
| Templates | https://vercel.com/templates/ai |
| Agent guide | https://vercel.com/docs/agents |
| GitHub Discussions | https://github.com/vercel/ai/discussions |
| Provider list | 20+ adapters in `@ai-sdk/*` namespace |

---

## 🏁 Next Steps

1. Clone a starter → deploy in 2 min.  
2. Add your first **tool** → turn chat into agent.  
3. Experiment with **Generative UI** – let LLM draw charts.  
4. Plug vector DB → RAG chatbot.  
5. Give agent **deployment keys** → watch it ship code for you.

Happy building — may your tokens stream forever!
