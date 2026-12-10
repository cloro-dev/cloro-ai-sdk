# @cloro-dev/ai-sdk

[cloro](https://cloro.com/?utm_source=ai-sdk&utm_medium=byok) tools for the [Vercel AI SDK](https://ai-sdk.dev).

- `webSearch` sends a query to Google or Bing and returns the AI Overview (when the search engine shows one), the top organic results with title, link and snippet, and the ads on the page.
- `aiAnswer` asks ChatGPT, Gemini, Google AI Mode, Bing AI Mode or Meta AI a question and returns the answer with the sources it cites.

Each tool is a factory that returns an AI SDK `tool()` with a Zod input schema and a typed output.

## Install

```bash
npm install @cloro-dev/ai-sdk ai zod
```

The package supports `ai` 6 and 7, and `zod` 3.25.76 or later and 4.

## API key

Get an API key in the [cloro dashboard](https://dashboard.cloro.com/api-keys?utm_source=ai-sdk&utm_medium=byok) and set it in the environment:

```bash
CLORO_API_KEY=sk_live_...
```

You can also give the key to each tool: `webSearch({ apiKey: "sk_live_..." })`. The tool reads the key when it runs, not when you make it.

## Example

```ts
import { generateText, isStepCount } from "ai";
import { webSearch } from "@cloro-dev/ai-sdk";

const { text } = await generateText({
  model: "openai/gpt-5-mini",
  prompt: "What is the boiling point of water at 2,000 meters?",
  tools: {
    webSearch: webSearch(),
  },
  stopWhen: isStepCount(3),
});

console.log(text);
```

This example uses a model through the Vercel AI Gateway (`AI_GATEWAY_API_KEY`). You can use a provider package such as `@ai-sdk/openai` instead. With `ai` 6, use `stepCountIs` in place of `isStepCount`.

## Tools

### `webSearch(options?)`

The model sends `{ query }`. The tool returns:

```ts
{
  query: string;
  aiOverview: { text: string; sources: { title: string; link: string }[] } | null;
  results: { position: number; title: string; link: string; snippet: string }[];
  ads: {
    position?: number;
    blockPosition?: string; // "top", "middle", "bottom" or "rhs" (side rail)
    type?: string; // "RESULT" (text ad) or "SHOPPING_CARD"
    title?: string;
    link?: string;
    description?: string;
    price?: string;
    store?: string;
  }[];
}
```

`aiOverview` is `null` when the search engine shows no AI Overview for the query, or when you set `includeAiOverview: false`. The tool removes results that have no resolved link.

`ads` has the ads on the Google or Bing page, in page order. An ad has only the fields that the page shows. `ads` is empty when the page has no ads. The ads cost no extra credits.

| Option | Type | Default | Description |
| - | - | - | - |
| `apiKey` | `string` | `CLORO_API_KEY` | Your cloro API key. |
| `engine` | `"google" \| "bing"` | `"google"` | The search engine to query. |
| `country` | `string` | `"US"` | ISO 3166-1 alpha-2 country code for the search, for example `"DE"`. For Bing, the country selects the Bing market. |
| `maxResults` | `number` | `10` | Number of organic results to return, from 1 to 10 (the first results page). It does not limit `ads`. |
| `includeAiOverview` | `boolean` | `true` | Include the AI Overview. For Bing, this is the Bing AI summary at the top of the results page. Set it to `false` to pay 2 credits less for each search. |

`webSearch({ engine: "bing" })` returns the Bing results with the AI Overview, in the same output shape as Google. To give the model both search engines, make one tool for each:

```ts
const tools = {
  googleSearch: webSearch(),
  bingSearch: webSearch({ engine: "bing" }),
};
```

Bing accepts a query of 3,500 characters or fewer after URL encoding. The tool refuses a longer query before it sends the request.

### `aiAnswer(options?)`

The model sends `{ prompt }`. The tool returns:

```ts
{
  engine: "chatgpt" | "gemini" | "google-ai-mode" | "bing-ai-mode" | "meta-ai";
  text: string;
  sources: { title: string; link: string }[];
}
```

| Option | Type | Default | Description |
| - | - | - | - |
| `apiKey` | `string` | `CLORO_API_KEY` | Your cloro API key. |
| `country` | `string` | `"US"` | ISO 3166-1 alpha-2 country code for the request. |
| `engine` | `"chatgpt" \| "gemini" \| "google-ai-mode" \| "bing-ai-mode" \| "meta-ai"` | `"chatgpt"` | The AI engine to ask. |

To give the model more than one engine, make one tool for each engine:

```ts
import { aiAnswer, webSearch } from "@cloro-dev/ai-sdk";

const tools = {
  webSearch: webSearch(),
  askChatGPT: aiAnswer({ engine: "chatgpt" }),
  askGemini: aiAnswer({ engine: "gemini" }),
};
```

Bing AI Mode accepts a prompt of 3,500 characters or fewer after URL encoding. The tool refuses a longer prompt before it sends the request.

Meta AI accepts a prompt of 10,000 characters or fewer and is not available in CN and RU. Meta AI gives no answer to some product prompts (for example "best X"). The tool then throws the API error, and a retry does not help.

## Pricing

The tools use the cloro sync endpoints, which wait for the result. A sync request costs the base credits plus 2. The cost of each tool call:

| Tool call | Credits |
| - | - |
| `webSearch()` (with the AI Overview) | 7 (3 for the search, 2 for the AI Overview, 2 for sync) |
| `webSearch({ includeAiOverview: false })` | 5 |
| `webSearch({ engine: "bing" })` (with the AI Overview) | 7 (3 for the search, 2 for the AI Overview, 2 for sync) |
| `webSearch({ engine: "bing", includeAiOverview: false })` | 5 |
| `aiAnswer({ engine: "chatgpt" })` | 7 |
| `aiAnswer({ engine: "gemini" })` | 6 |
| `aiAnswer({ engine: "google-ai-mode" })` | 6 |
| `aiAnswer({ engine: "bing-ai-mode" })` | 6 |
| `aiAnswer({ engine: "meta-ai" })` | 6 |

See [credit pricing](https://cloro.com/docs/guides/providers?utm_source=ai-sdk&utm_medium=byok) and [plans](https://cloro.com/pricing/?utm_source=ai-sdk&utm_medium=byok). Each response has the real charge in the `X-Credits-Charged` header.

## Errors

When the API refuses a request (for example, a bad API key or no credits), the tool throws an error with the API message. The AI SDK gives the error to the model as a tool error. The client tries again 2 times after a timeout, a connection error, a 429 or a 5xx response.

## Development

```bash
npm install
npm run typecheck
npm test                                   # unit tests with a mocked fetch
CLORO_API_KEY=sk_live_... npm run test:live # live test, uses 13 credits
npm run build
```

## Links

- [cloro API documentation](https://cloro.com/docs?utm_source=ai-sdk&utm_medium=byok)
- [cloro Node SDK](https://www.npmjs.com/package/@cloro-dev/cloro), which this package uses

## License

MIT
