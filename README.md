# Osaka Charter Bus for Claude

Private charter buses, minibuses and coaches with driver in Osaka and Kansai, operated by MIA Co., Ltd. This package connects Claude to the public, read-only MCP server at https://osakacharterbus.com/api/mcp/ (no sign-in, no API key).

| Tool | What it does |
|---|---|
| `list_charter_bus_options` | Published vehicle categories, seats and luggage capacity. |
| `recommend_charter_bus` | Vehicles that fit a passenger and large-suitcase count. |
| `get_service_areas_and_routes` | Areas and airports served in Osaka and Kansai. |
| `get_charter_price_guidance` | Published reference rates; never a confirmed quote. |
| `prepare_quote_request` | The official website quote form link and the information it asks for. Sends nothing. |
| `get_quote_tracking_link` | The official quote tracking page. Accepts no input and reads no quote. |

All tools are read-only. The server never submits a quote request, looks up an existing quote, takes payment or reserves a vehicle.

Website: https://osakacharterbus.com/en/ · Privacy policy: https://osakacharterbus.com/en/privacy/ · Contact: helo@osakacharterbus.com. License: see LICENSE.
