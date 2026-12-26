<!--
SPDX-FileCopyrightText: 2026 ash_rest contributors

SPDX-License-Identifier: MIT
-->

# Getting started

This guide adds a REST API to an existing Ash application: one resource, one router, a Phoenix
mount and a test.

## 1. Install

AshRest needs Elixir 1.18 or later and Ash 3.40.1 or later. If you upgrade Ash to get there, recent
Ash releases also require `config :ash, :default_string_length_count` (`:codepoints` for new apps)
once a string has a `min_length`/`max_length` constraint.

AshRest is not on Hex yet. Add it, and optionally `oaskit` for the OpenAPI document, to
`mix.exs`:

```elixir
def deps do
  [
    {:ash_rest, github: "xantrac/ash_rest"},
    {:oaskit, "~> 0.18"}
  ]
end
```

AshRest depends on [`ash_rpc`](https://hex.pm/packages/ash_rpc) `~> 0.3.0`; Mix fetches it for
you. Then add `:ash_rest` to `import_deps` in `.formatter.exs`:

```elixir
[
  import_deps: [:ash, :ash_rest],
  # ...
]
```

## 2. Expose a resource

Add the `AshRest` extension and a `rest` block. `base` is required; everything else has a
default.

```elixir
defmodule MyApp.Blog.Post do
  use Ash.Resource,
    domain: MyApp.Blog,
    data_layer: AshPostgres.DataLayer,
    extensions: [AshRest]

  rest do
    # defaults to the underscored module name: "post"
    type "post"
    base "/posts"

    routes do
      get :read
      index :read
      post :create
      patch :update
      delete :destroy
    end
  end

  # attributes, relationships, actions ...
end
```

Only public attributes, calculations, aggregates and relationships are part of the API, and only
public actions can be routed. AshRest checks at compile time that every route points to an
existing public action of the right type.

The domain can carry an optional `rest` section with domain-wide error options (see
[Errors](errors.md)):

```elixir
defmodule MyApp.Blog do
  use Ash.Domain, extensions: [AshRest.Domain]

  resources do
    resource MyApp.Blog.Post
  end
end
```

## 3. Create a router

```elixir
defmodule MyAppWeb.RestRouter do
  use AshRest.Router,
    domains: [MyApp.Blog],
    otp_app: :my_app,
    open_api_info: [title: "My App API", version: "1.0.0"]
end
```

Router options:

| option | default | |
|---|---|---|
| `:domains` | required | domains whose `AshRest` resources are served |
| `:otp_app` | `:ash_rest` | passed to the `Ash.Info.Manifest` generator |
| `:open_api` | `"/openapi.json"` with oaskit, else `false` | path of the OpenAPI document |
| `:docs` | `"/docs"` with oaskit and `:open_api`, else `false` | path of a Redoc page |
| `:open_api_info` | `[]` | `:title`, `:version`, `:description` of the document |
| `:error_responses` | `[]` | error statuses sent by plugs in front of the router, documented on every operation (see [Actors and tenants](#5-actors-and-tenants)) |
| `:error_handler` | the domain's, else none | see [Errors](errors.md) |
| `:show_raised_errors?` | the domain's, else `false` | see [Errors](errors.md) |

The router is also the `AshRpc.Profile` its requests run through. The API description (an
`Ash.Info.Manifest` decorated by `ash_rpc`) is built on the first request and cached in
`:persistent_term`. After hot code reloading in development, call
`AshRest.Manifest.clear(MyAppWeb.RestRouter)` if a change does not show up.

## 4. Mount it

The router is a `Plug`. In Phoenix, `forward` a path to it:

```elixir
# lib/my_app_web/router.ex
pipeline :api do
  plug :accepts, ["json"]
end

scope "/api" do
  pipe_through :api
  forward "/", MyAppWeb.RestRouter
end
```

Without Phoenix, run it directly with Bandit or Cowboy:

```elixir
children = [{Bandit, plug: MyAppWeb.RestRouter, port: 4001}]
```

The router parses JSON bodies itself. If an upstream `Plug.Parsers` (such as the one in a
Phoenix endpoint) already parsed the body, the parsed params are used.

## 5. Actors and tenants

AshRest does not authenticate. It reads the actor and the tenant from the conn with
`Ash.PlugHelpers.get_actor/1` and `Ash.PlugHelpers.get_tenant/1`, so authorize requests by
setting them in a plug before the router:

```elixir
pipeline :api do
  plug :accepts, ["json"]
  plug :load_from_bearer   # AshAuthentication
  plug :set_actor, :user
end
```

or by hand:

```elixir
plug :put_actor

defp put_actor(conn, _opts) do
  user = MyApp.Accounts.user_from_token(conn)
  Ash.PlugHelpers.set_actor(conn, user)
end
```

Policies then apply as usual. A forbidden request is a `403`:

```json
{"error": {"code": "forbidden", "message": "forbidden", "status": 403}}
```

### Rejecting unauthenticated requests

A plug that rejects a request before it reaches the router (a missing or revoked API key, a rate
limit) should answer with the same envelope, using `AshRest.Errors.send_error/5`, and the router
should declare that status with `:error_responses` so the OpenAPI document lists it on every
operation:

```elixir
defmodule MyAppWeb.Plugs.ApiKeyAuth do
  @behaviour Plug

  @impl true
  def init(opts), do: opts

  @impl true
  def call(conn, _opts) do
    case MyApp.Accounts.api_key_from_header(conn) do
      {:ok, api_key} ->
        Ash.PlugHelpers.set_actor(conn, api_key)

      :error ->
        conn
        |> AshRest.Errors.send_error(401, "unauthorized", "Send a valid API key.")
        |> Plug.Conn.halt()
    end
  end
end
```

```elixir
defmodule MyAppWeb.RestRouter do
  use AshRest.Router,
    domains: [MyApp.Blog],
    error_responses: [401, {429, "Too many requests: retry after a minute."}]
end
```

Each entry is a status or `{status, description}`. It becomes a response component named after
the status (`Unauthorized`, `TooManyRequests`) with the error envelope as its schema, referenced
from every operation. Add the matching security scheme with `modify_open_api/1` (see
[OpenAPI](open-api.md#changing-anything-else)).

## 6. Try it

```sh
curl -s localhost:4000/api/posts
curl -s -X POST localhost:4000/api/posts \
  -H 'content-type: application/json' \
  -d '{"title": "Hello"}'
curl -s localhost:4000/api/openapi.json
open http://localhost:4000/api/docs
```

Request bodies must be JSON objects sent as `application/json`; anything else on a write route
is a `415` (see [Errors](errors.md)).

## 7. Test it

`AshRest.Test` calls the router through `Plug.Test`; it needs no endpoint and no Phoenix.
Requests assert the status (default `200`, `201` for `post`) and the JSON content type, and
return the conn with the decoded body in `conn.assigns.json`:

```elixir
defmodule MyApp.PostApiTest do
  use MyApp.DataCase, async: true

  import AshRest.Test

  alias MyAppWeb.RestRouter, as: Router

  test "create, read and list posts" do
    %{"id" => id} =
      Router
      |> post("/posts", %{title: "Hello"})
      |> assert_record(%{"type" => "post", "title" => "Hello"})

    Router
    |> get("/posts/#{id}")
    |> assert_record(%{"id" => ^id})

    Router
    |> get("/posts", query: [filter: [title: "Hello"]])
    |> assert_list([%{"id" => ^id}])
  end

  test "errors" do
    Router
    |> post("/posts", %{}, status: 400)
    |> assert_error_detail("title", "required")

    Router
    |> get("/posts/#{Ash.UUID.generate()}", status: 404)
    |> assert_error(404, "not_found")
  end
end
```

Options include `:actor`, `:tenant`, `:headers`, `:query`, `:content_type`, `:raw_body` and
`:openapi`. To validate every response against the generated OpenAPI document, add this to
`test/test_helper.exs`:

```elixir
AshRest.Test.validate_openapi(true)
```

## Next steps

- [Routes](routes.md): every route type and option.
- [Filtering, sorting and pagination](filtering-sorting-pagination.md): the list query string.
- [Errors](errors.md): the error envelope and status codes.
