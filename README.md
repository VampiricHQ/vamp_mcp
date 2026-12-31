# vamp_mcp

Give an assistant a small set of app operations. One Blood declaration describes each tool and validates its arguments before a handler runs. The design follows [FastMCP’s explicit tool registration](https://gofastmcp.com/servers/tools). No controller, model, shell command or database table is exposed automatically.

## Install

The CLI skips the [local setup](https://github.com/VampiricHQ/web/blob/main/CONTRIBUTING.md#extension-setup) prompt because [setup.blood](setup.blood) declares no tasks. Register tools and choose an authorization policy before exposing a route.

In a Vampiric app using Blood 0.0.24, run `vamp add mcp`. Review the generated `app/services/vamp_mcp.blood` and the package lock. The starter includes a read-only `site_status` tool. It denies access by default and leaves routing to your app.

For the package alone, run `blood pkg add github:VampiricHQ/vamp_mcp@v0.0.1 --caps Clock,Fs,Net,Process,Random,Scheduler`. The HTTP dependency uses the same capability grants as a generated Vampiric application.

## Connect a website

In `config/routes.blood`, add this entry to the route list in `app_routes` alongside the health checks.

```blood
Route {
    method: .Post, info: vamp_web.RouteInfo {
        method: "POST", pattern: "/mcp", name: "mcp",
        handler: "extension_mcp", origin: "config/routes.blood",
    },
},
```

In `app_response` just after the route lookup, call the generated service.

```blood
if info.name == "mcp" { return extension_mcp(req) }
```

Run `vamp check` and `vamp test`. Verify that POST requests receive 403. Now replace the invocation with `extension_mcp(req, allowed)`, where `allowed` is the result of your server’s authorization check for this caller on **every** request. The package does not implement an identity provider. Validate credentials, token audience and scopes in your app. Use TLS, enforce host and size limits before buffering, and apply rate limits. Cookie-based hosts also need CSRF protection. Browser requests require an exact configured origin such as `https://garden.example`. An absent Origin never grants access.

## Add a command

The following service illustrates a second tool. Replace the example lookup with a query scoped to the authenticated caller. Only include tools this caller may discover and invoke. Enforce permissions on the selected record inside the handler too.

```blood
priv layer SiteTools: vamp_mcp.Handler {
    fn call(name: str, args: std.json.Value) -> vamp_mcp.Outcome {
        if name == "site_status" { return .Text("Ready") }
        if name == "event" {
            let id = args.get("id") ?? return .Error("Missing event ID")
            if id.as_i64() == .Some(7) { return .Text("Saturday garden walk") }
        }
        .Error("Unavailable")
    }
}

priv fn extension_mcp(req: http.Request, authorized: bool = false) -> http.Response {
    let server = vamp_mcp.Server {
        name: "garden", version: "1.0.0",
        tools: [
            .{ name: "site_status", description: "Show service status", read_only: true },
            .{ name: "event", description: "Find a public event", read_only: true,
               inputs: [.{ name: "id", kind: .Integer, description: "Public event ID" }] },
        ],
    }
    provide { SiteTools } {
        vamp_mcp.respond(req, server, .{ authorized, origin: "" })
    }
}
```

The schema supports string, integer (i64), number and boolean fields, required unless marked `required: false`. Missing, unknown, duplicate and mistyped arguments are rejected. `read_only` is an annotation for clients and does not restrict handler effects. Both `.Text` and `.Error` messages reach the caller. Keep diagnostic and private details out of them.

## Try it

Connect a Streamable HTTP client to `/mcp` with the credentials your host requires. For a [2025-11-25 client](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports), after initialization, POST these requests individually with `Content-Type: application/json`, `Accept: application/json, text/event-stream` and `MCP-Protocol-Version: 2025-11-25`.

```json
{"jsonrpc":"2.0","id":1,"method":"tools/list"}
```

```json
{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"site_status","arguments":{}}}
```

The call returns `Ready`. An unknown tool returns JSON-RPC error −32602. A handler returning `.Error` produces a tool result with `isError: true`.

## Scope

- Stateless JSON replies over POST. GET streaming is disabled. Notifications receive HTTP 202 and never run handlers. No SSE, sessions, prompts, resources or subscriptions.
- Legacy initialization for 2025-03-26, 2025-06-18 and 2025-11-25. The [2026-07-28 transport](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http) supports `server/discover` and checks version, method and plain ASCII tool headers against the request body.
- Up to 32 tools with 16 scalar inputs each. Names use ASCII letters, digits, dots, hyphens and underscores. Request bodies are limited to 64 KiB and JSON nesting to 32 levels. No batch requests.
- For a trusted stdio host, pass one line to `vamp_mcp.dispatch(server, line)` within the same `provide` block. Write a returned string followed by a newline and emit nothing for `.None`. This lower-level API assumes authentication is complete.
- Check the package with `blood check --frozen`, `blood lint` and `blood test --engine native`.

MIT licensed. Experimental software.
