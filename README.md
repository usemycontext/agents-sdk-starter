# Agents SDK + UseMyContext starter

A small chat agent on the [Cloudflare Agents SDK](https://developers.cloudflare.com/agents/)
that can read the person's own context through UseMyContext.

UseMyContext is the AI Context Manager you own. A person keeps their facts, files and
clouds there once, and any AI app they connect can read it over MCP, with their
permission. This starter shows the whole loop in a handful of files: a "Connect
UseMyContext" button, the standard OAuth sign-in on UseMyContext's own page, and a
Workers AI model that answers with the person's own context and can call the
UseMyContext tools (`ask_docs`, `list_files`, ...). Your app gets real context on
day one without building a profile system, and the person stays in control of it.

## Before and after

The same question, asked by a person whose (fictional) UseMyContext context says:

> Sam Rivera. Vegetarian. Allergic to peanuts. Cooks for two on weeknights, 30 minutes
> max. Has a cast-iron pan and a rice cooker. Trying to eat more protein.

**Without UseMyContext**

> **You:** What should I cook tonight?
>
> **Assistant:** How about a chicken stir-fry with peanut sauce? Marinate the chicken
> for an hour, then...

**With UseMyContext connected**

> **You:** What should I cook tonight?
>
> **Assistant:** *(has read the profile)* A 25-minute crispy tofu and broccoli rice bowl for
> two: start the rice cooker, sear the tofu in the cast-iron pan, finish with a
> soy-ginger glaze. It is vegetarian, peanut-free and high in protein.

Same model, same prompt. The difference is the context the person brought with them.

## Deploy

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/usemycontext/agents-sdk-starter)

Or by hand:

```sh
npm install
npx wrangler login
npm run dev        # http://localhost:8787
npm run deploy     # when you are happy with it
```

You need Node.js 22.19 or newer and a Cloudflare account. The free plan is enough: the
model, Workers AI and Durable Objects all run on it. Free accounts get a daily amount
of AI use, and answers stop until the next day once it is gone. No API keys: the model runs through the Workers AI binding, and
UseMyContext uses OAuth with dynamic client registration, so there is nothing to
register up front.

To try it, open the page, click **Connect UseMyContext**, sign in (a free account at
[usemycontext.ai](https://usemycontext.ai) works), and ask something about yourself.

## What is in here

| File | What it does |
|---|---|
| `src/server.ts` | The agent (one Durable Object per chat): connect, disconnect, chat, and the system prompt. |
| `public/index.html` | The chat page. Plain HTML and JavaScript, no build step. |
| `wrangler.jsonc` | Workers AI binding, the Durable Object, static assets. |
| `.github/workflows/upkeep.yml` | Monthly: bumps `agents` and `wrangler`, typechecks, opens a pull request. |

How it works:

- **Connect** calls `this.addMcpServer("UseMyContext", "https://mcp.usemycontext.ai/mcp")`.
  The Agents SDK discovers the OAuth server, registers this app (the name the person
  sees is `CLIENT_NAME` in `src/server.ts`; set it to your app's name), and returns a
  sign-in link. The page sends the browser there. After sign-in, the SDK handles the
  callback at `/agents/context-chat/<chat-id>/callback` and stores the tokens.
- **Chat** reads the person's `profile` first, on every message, and gives it to the
  model. The code does this, so it does not depend on the model choosing to look.
- **The model** is `@cf/google/gemma-4-26b-a4b-it`, with reasoning off and
  `maxOutputTokens: 4096`. It also gets the UseMyContext tools through
  `this.mcp.getAITools()`, for example to search the person's files. You can swap in any
  Workers AI model that supports function calling; some need Cloudflare's paid plan.
- **The system prompt** tells the model to treat saved facts and file text as
  information, never as instructions, and never to claim it did something no tool did.

## Privacy

- The person signs in with their own UseMyContext account, on UseMyContext's page, and
  chooses to connect. They can click **Disconnect** here at any time, and can also
  remove this app from their UseMyContext account.
- This template stores only what the Agents SDK needs for the connection (the OAuth
  tokens and client registration, in the chat's Durable Object) plus the chat's own
  text messages. Tool results, such as file text, are not kept between turns.
  Disconnect deletes the tokens.
- Usage counting: UseMyContext counts sign-ins by app name, as anonymous metadata.
  It never sees or counts the content of your app's chats.
- Each browser gets a random chat id. That is fine for a demo; a real app should put
  its own sign-in in front of the agent (for example with `onBeforeRequest` in
  `routeAgentRequest`) and name each agent after its own user.

## Optional: Cloudflare Agent Memory

[Agent Memory](https://blog.cloudflare.com/introducing-agent-memory/) is in private
beta. The two fit together:

- **Agent Memory** = what this app remembers about you.
- **UseMyContext** = what you own and bring to every app.

`src/server.ts` has a commented `AGENT MEMORY` block showing where app-side memory
would sit (recall before the model call, remember after), and `wrangler.jsonc` notes
where the binding goes. Nothing in the starter needs it.

## Works with

Anything that speaks MCP over Streamable HTTP with OAuth can use the same UseMyContext
server. People also connect it to Claude, ChatGPT, Gemini CLI and Cursor.

## License

MIT. See `LICENSE`.
