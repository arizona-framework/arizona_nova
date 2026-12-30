# arizona_nova

[Arizona](https://github.com/arizona-framework/arizona) on the
[Nova](https://github.com/novaframework/nova) web framework.

Nova owns the Cowboy listener and its routing. Arizona serves its own routes on that same
listener through [`arizona_cowboy`](https://github.com/arizona-framework/arizona_cowboy)'s
mounted mode: a request an Arizona route matches (a live page, the live WebSocket, a controller,
an asset, MCP, dev reload) is answered by Arizona, and everything else reaches Nova's router
untouched.

## Installation

```erlang
{deps, [
    nova,
    arizona,
    arizona_cowboy,
    arizona_nova
]}.
```

and list `arizona_nova` in your application's `applications`. With rebar3 it brings
Cowboy 2.23 or later, also where Nova asks for an older one.

### Mix

Nova asks for exactly Cowboy 2.21.0, which Mix takes at its word. Cowboy 2.22 and later have
security fixes, so `arizona_nova` needs those, and your `mix.exs` has to choose:

```elixir
defp deps do
  [
    {:arizona_nova, "~> 0.3"},
    {:cowboy, "~> 2.23", override: true}
  ]
end
```

In a Mix project Nova looks for routers under other names, its own among them, and does not
start. Name both in `config/config.exs`:

```elixir
config :nova, router_module: :nova_router
config :my_app, router_module: :my_app_router
```

## Setup

Put Arizona's middleware in front of Nova's chain, and declare the Arizona routes:

```erlang
[
    {nova, [
        {bootstrap_application, my_app},
        {cowboy_configuration, #{
            port => 8080,
            middleware_handlers => [
                arizona_cowboy_middleware,
                nova_router,
                nova_plugin_handler,
                nova_security_handler,
                nova_handler,
                nova_plugin_handler
            ]
        }}
    ]},
    {arizona_nova, [
        {routes, [
            {live, ~"/", my_page, #{layouts => [{my_layout, render}]}},
            {ws, ~"/ws", #{}},
            {asset, ~"/assets", {priv_dir, arizona, "static/assets/js"}}
        ]}
    ]}
].
```

`middleware_handlers` is Nova's default chain with `arizona_cowboy_middleware` in front, spelled
out since a config file holds terms, not calls. Code that sets the config calls
`arizona_nova:middlewares/0`, or `arizona_nova:middlewares/1` with a chain of your own.

When `arizona_nova` starts it mounts the routes on Nova's bootstrap listener. When it stops
(before Nova, which it depends on) it drains Arizona's live sessions, which reconnect to the
next node, and unmounts the routes; Nova keeps serving until its own shutdown.

Arizona routes do not pass through Nova's plugins and security handlers: Arizona's own route
`middlewares` (the CSRF Origin check among them) apply.

A complete application, with a live page beside a Nova controller, is in [`example/`](https://github.com/arizona-framework/arizona_nova/tree/main/example).

## Env

| Key | Default | Description |
| --- | ------- | ----------- |
| `routes` | (required) | The Arizona route list |
| `listener` | `nova_listener` | The Nova listener to mount on (the bootstrap application's) |
| `drain_timeout` | `5000` | Milliseconds a stop waits for Arizona's sessions and requests |
| `compress`, `error_template`, `ws_opts`, `max_content_length`, `max_query_keys` | | As in `arizona_cowboy_server` |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE.md)
