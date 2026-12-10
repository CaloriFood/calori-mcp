# Calori MCP server

The Calori MCP server connects an AI assistant to a person's own Calori account: their daily nutrition targets, what they've eaten, their weight and profile, and the meals they order each week.

```
https://mcp.calori.health/mcp
```

Streamable HTTP with OAuth 2.1 sign-in. Hosted by Calori; nothing to install.

Calori sets daily targets for calories, protein, carbs and fat, tracks what a person eats, and plans chef-made meals around those targets. Targets and food logging work in any country; the meals are delivered in Helsinki, Espoo, Vantaa, Tampere, Turku, Stockholm and Solna.

## Connect

| Client | How |
| --- | --- |
| Claude | Settings → Connectors → Add custom connector. Paste the URL, then Connect. |
| ChatGPT | Settings → Apps & Connectors. Turn on Developer mode, choose Create and paste the URL. |
| Claude Code | `claude mcp add --transport http calori https://mcp.calori.health/mcp` |
| Cursor | [Add to Cursor](https://cursor.com/en/install-mcp?name=Calori&config=eyJ1cmwiOiJodHRwczovL21jcC5jYWxvcmkuaGVhbHRoL21jcCJ9) |
| VS Code | [Add to VS Code](https://vscode.dev/redirect?url=vscode:mcp/install%3F%7B%22name%22%3A%22Calori%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.calori.health%2Fmcp%22%7D) |

On first use the client opens Calori's sign-in. The user enters a code sent to their email (a new address creates an account) and approves the assistant's access.

## Sign-in

For clients that implement MCP authorization themselves:

1. A request without a token gets `401` with `WWW-Authenticate: Bearer resource_metadata="https://mcp.calori.health/.well-known/oauth-protected-resource"`.
2. That document ([RFC 9728](https://www.rfc-editor.org/rfc/rfc9728)) names the authorization server, whose metadata ([RFC 8414](https://www.rfc-editor.org/rfc/rfc8414)) has its registration endpoint. Register the client there ([RFC 7591](https://www.rfc-editor.org/rfc/rfc7591)).
3. Get a token with the authorization code flow and PKCE (`S256`), and send it as `Authorization: Bearer <token>` on every request.

The token works only on this server. When the user disconnects the assistant, its next request gets `401`.

## Tools

A *read* tool changes nothing. A *write* changes the user's account right away and shows in their Calori app; an *undoable* one can be reverted with `undo`. A tool that *spends money* commits the user to a charge on their saved card, so ask them first. There is no sandbox.

<!-- tools:start -->
<!-- Generated from the Calori MCP server. Edits here are overwritten. -->

32 tools. [TOOLS.md](TOOLS.md) has their parameters, and [reference/tools.json](reference/tools.json) is the `tools/list` answer itself.

### Days and logging

| Tool | Title | Effect |
| --- | --- | --- |
| [`get_days`](TOOLS.md#get_days) | Days | read |
| [`show_day`](TOOLS.md#show_day) | Show day | read |
| [`log_food`](TOOLS.md#log_food) | Log food | write, undoable |
| [`edit_food_log`](TOOLS.md#edit_food_log) | Fix a food log | write, undoable |
| [`get_weight`](TOOLS.md#get_weight) | Weight | read |
| [`log_weight`](TOOLS.md#log_weight) | Log a weigh-in | write, undoable |
| [`undo`](TOOLS.md#undo) | Undo | write |

### Food and menus

| Tool | Title | Effect |
| --- | --- | --- |
| [`find_food`](TOOLS.md#find_food) | Find food | read |
| [`get_meal_details`](TOOLS.md#get_meal_details) | Meal details | read |
| [`score_menu`](TOOLS.md#score_menu) | Score a menu | read |
| [`record_order`](TOOLS.md#record_order) | Record a food order | write, undoable |

### Profile and targets

| Tool | Title | Effect |
| --- | --- | --- |
| [`get_me`](TOOLS.md#get_me) | Profile and account | read |
| [`set_profile`](TOOLS.md#set_profile) | Set up or change profile | write, undoable |
| [`update_profile`](TOOLS.md#update_profile) | Update profile: activity, height, timezone | write, undoable |
| [`preview_eating_change`](TOOLS.md#preview_eating_change) | Preview a change to daily targets | read |
| [`set_eating_change`](TOOLS.md#set_eating_change) | Change daily targets | write, undoable |
| [`use_calori_targets`](TOOLS.md#use_calori_targets) | Go back to Calori's targets | write, undoable |
| [`set_food_preferences`](TOOLS.md#set_food_preferences) | Food likes and dislikes | write, undoable |
| [`set_own_meal`](TOOLS.md#set_own_meal) | Set a meal they make themselves | write, undoable |
| [`remove_own_meal`](TOOLS.md#remove_own_meal) | Remove a meal they make themselves | write, undoable |

### Weekly meals

| Tool | Title | Effect |
| --- | --- | --- |
| [`check_area`](TOOLS.md#check_area) | Check delivery area | read |
| [`set_address`](TOOLS.md#set_address) | Set delivery address | write |
| [`preview_week`](TOOLS.md#preview_week) | Preview a week | read |
| [`order_week`](TOOLS.md#order_week) | Order a week | spends money |
| [`edit_plan`](TOOLS.md#edit_plan) | Change planned meals | write, undoable |
| [`set_my_day`](TOOLS.md#set_my_day) | Choose which meals Calori brings | write, undoable |
| [`pause_weeks`](TOOLS.md#pause_weeks) | Pause deliveries | write, undoable |
| [`edit_pause`](TOOLS.md#edit_pause) | End or shorten a pause | spends money |
| [`cancel_deliveries`](TOOLS.md#cancel_deliveries) | Pause deliveries with no end date | write |

### Delivery

| Tool | Title | Effect |
| --- | --- | --- |
| [`get_deliveries`](TOOLS.md#get_deliveries) | Deliveries | read |
| [`send_delivery`](TOOLS.md#send_delivery) | Today's bag: courier or pickup | write |
| [`set_delivery_time`](TOOLS.md#set_delivery_time) | Standing courier time | write, undoable |

<!-- tools:end -->

## Cards

In hosts that support [MCP Apps](https://github.com/modelcontextprotocol/ext-apps), Claude and ChatGPT among them, some results show as a card in the conversation:

| Card | Shown by | What it shows |
| --- | --- | --- |
| Day | `show_day` | A ring for each of the day's targets, and the day's meals with photos. |
| Week | `preview_week` | A week of Calori meals by day, with its total. The user can swap, add or leave out meals and order the week on the card. |
| Receipt | writes marked *undoable* | What changed, in one line, with an Undo button. |

Each card is one HTML file with inline styles and scripts, in [reference/cards](reference/cards) exactly as served; the hash in its `ui://` URI is of its content. It loads only Calori's fonts and dish photos, from the two origins its resource declares. It holds no token: its buttons call Calori's tools through the host. Hosts without MCP Apps get the same tool results without the card.

## Limits

- Requests are rate-limited per user and per client; past a limit the server answers `429`.
- `preview_week` and the writes that re-plan a week count toward a daily limit per user, which resets at midnight UTC. Past it the tool returns an error and changes nothing; the user can still make the change in the Calori app.

## Data and privacy

An assistant reads and changes only the account of the user who signed in, and only through the tools above: their targets, food log, weight, activity synced from their devices, profile, food preferences, delivery address and orders, and the saved card's brand and last four digits. What it reads goes to the assistant's provider, under that provider's terms. Every change it makes is recorded and shows in the user's Calori app. The user disconnects an assistant, or deletes their account, at [calori.health/account](https://calori.health/en-fi/account). How Calori handles personal data, including with connected assistants, is in the [privacy policy](https://calori.health/en-fi/privacy).

Calori is for everyday eating and wellness. It doesn't diagnose or treat any condition.

## This repository

The server's source isn't public. This repository documents it, generated from the server's own code:

- [TOOLS.md](TOOLS.md) and the tool tables above
- [reference](reference): the server's answers to `initialize`, `tools/list`, `resources/list` and `resources/templates/list`, and the card pages, as served

They're regenerated whenever the server changes, so the commit history is its changelog. [server.json](server.json) is the server's entry in the [MCP Registry](https://registry.modelcontextprotocol.io), `health.calori/calori`.

## Contact

Questions and problems: [info@calori.health](mailto:info@calori.health). Security reports: see [SECURITY.md](SECURITY.md).

© 2026 Lagom food Oy, trading as Calori, Espoo, Finland. All rights reserved.
