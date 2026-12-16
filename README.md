# WebMCP Kit

WebMCP Kit lets a React page expose selected data to AI agents. For example, an agent can read the number of results on the page without receiving the records behind that count.

Install from GitHub in a React 18+ project. The repository includes the compiled JavaScript and TypeScript declarations.

```sh
npm install github:bdjones0545/webmcp-kit#v0.1.1 @mcp-b/webmcp-types@5.0.1
```

[Explore the AgentExchange catalog](https://www.agentsexchange.ai/buy?utm_source=github&utm_medium=webmcp&utm_campaign=ax-09) · [Read the WebMCP proposal](https://github.com/webmachinelearning/webmcp)

## Register a read-only tool

In a project that uses the kit, mount this component next to a list of public services. The tool reads the latest count after each render.

```tsx
import { defineReadOnlyTool, useWebMcpTools } from "@bdjones/webmcp-kit";

export function CatalogTools({ count }: { count: number }) {
  useWebMcpTools(
    getCount => [defineReadOnlyTool({
      name: "count_services",
      description: "Count public services in the current result list.",
      read: () => ({ count: getCount() }),
    })],
    count,
    { enabled: true, polyfill: false },
  );
  return null;
}
```

The hook registers tools on mount and unregisters them on unmount. The example uses the browser’s native WebMCP API. If the browser lacks that API, the example leaves the page unchanged.

For a feature flag, use the [Vite](templates/config.vite.ts) or [Next.js](templates/config.next.ts) template. Your app supplies the configuration when the component mounts. Set `enabled` to false to skip registration. Set `polyfill` to true to load `@mcp-b/global` when needed.

## What a tool can read

Each tool runs in the current browser session. `readOnlyHint` describes your callback to the agent. Your code must still enforce permissions, avoid writes and return only the data the caller needs. Set `untrustedContent: true` for results that contain text from other users.

## Verify a change

Use Node.js 22 and run the following from the repository root.

```sh
npm ci
npm run typecheck
npm test
npm run verify:dist
```

The apps install this package from GitHub. Commit the rebuilt [dist](dist/) files alongside any changes to [src](src/). The verification command rebuilds the package and checks the output against the committed files.

## License

[Apache License 2.0](LICENSE) · [Notice](NOTICE)
