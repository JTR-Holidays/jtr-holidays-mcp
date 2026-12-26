# JTR Holidays MCP Server

Search activities, attraction tickets, hotels, private airport transfers and holiday packages from [JTR Holidays](https://www.jtrholidays.com) with an AI assistant, over the [Model Context Protocol](https://modelcontextprotocol.io).

- **Endpoint:** `https://api.jtrholidays.com/mcp/v1` (Streamable HTTP, JSON-RPC 2.0)
- **No key, no sign-up.** 100 requests a minute per IP address.
- **Read only.** The tools search and show prices. Booking happens on the page each result links to.
- **Registry name:** `com.jtrholidays/jtr-holidays`

## Connect

In a client that takes a remote server by address:

```json
{
  "mcpServers": {
    "jtr-holidays": {
      "type": "http",
      "url": "https://api.jtrholidays.com/mcp/v1"
    }
  }
}
```

Or call it directly:

```bash
curl -X POST https://api.jtrholidays.com/mcp/v1 \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_hotels","arguments":{"destination":"Dubai","stars_min":5,"limit":3}}}'
```

## About the prices

- **Activities:** `check_availability` gives the options and prices for one date. Search results show a "from" price.
- **Hotels:** a stored "from" price in AED for one night and two adults, with the date it is for.
- **Transfers:** a stored "from" price in AED per car, not per person.
- The live price for exact dates is on the linked page.

## Tools

`tools/list` always gives the current list.

### Activities

#### `search_activities`

Search JTR Holidays activity/tour catalog by destination, category, and budget

| Parameter | Type | Required | Description |
|---|---|---|---|
| `destination` | string | No | City or country name (e.g. "Dubai", "Singapore") |
| `category` | string | No | Activity category (e.g. "Desert Safari", "Sightseeing") |
| `budget_max` | number | No | Maximum price per person in the activity's local currency |
| `limit` | integer | No | Max results to return (default: 20, max: 50) |

#### `get_activity_details`

Get full details for a single activity including inclusions, exclusions, cancellation policy, and reviews

| Parameter | Type | Required | Description |
|---|---|---|---|
| `activity_id` | string | Yes | Activity UUID from search_activities results |

#### `check_availability`

Check if an activity is available on a specific date and get pricing options

| Parameter | Type | Required | Description |
|---|---|---|---|
| `activity_id` | string | Yes | Activity UUID |
| `date` | string | Yes | Date to check in Y-m-d format (e.g. "2025-12-25") |
| `pax` | integer | No | Number of people (default: 1) |

#### `compare_activities`

Compare 2–5 JTR activities side-by-side on price, discount, rating, inclusions, and cancellation policy. Use this when a user asks "which is better?" or wants to choose between specific activities.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `activity_ids` | array | Yes | Array of 2–5 activity UUIDs to compare (from search_activities results) |

#### `get_nearby_activities`

List up to 6 other kinds of activity in the same city as one activity, nearest first. Similar activities (same category) are left out. Each has distance_km (null when unknown). Use this when a user asks what else to do nearby.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `activity_id` | string | Yes | Activity UUID from search_activities results |

#### `get_current_offers`

Return activities with active discounts — where the current price is lower than the original price. Sorted by discount percentage. Use this when a user asks for deals, discounts, or best value.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `destination` | string | No | Filter offers to a specific city or country |
| `limit` | integer | No | Max results (default: 20, max: 50) |

#### `get_destinations`

List all destinations (countries) where JTR Holidays offers tours, with activity counts and popular picks

### Hotels

#### `search_hotels`

Search the hotels JTR Holidays sells, by city or country and lowest hotel class. Each has a "from" price (one night, two adults, AED, on a named date) when one is stored, and a link to the hotel page, where live prices for any dates are shown.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `destination` | string | No | City or country name (e.g. "Dubai") |
| `stars_min` | number | No | Lowest hotel class, 1 to 5 |
| `limit` | integer | No | Max results to return (default: 20, max: 50) |

#### `get_hotel_details`

Full details of one hotel from search_hotels: description, rooms, facilities, photos, check-in and check-out times, location and the stored "from" price.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `hotel_id` | string | Yes | hotel_id from search_hotels results |

### Transfers

#### `get_transfer_prices`

Private transfers and chauffeur by the hour (UAE): our fixed transfer pages that match, each with a stored "from" price per car in AED, the car classes and the page link. Indicative only, never a live quote: the live price for a date and address is on the page.

| Parameter | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | City name, e.g. Dubai |
| `from` | string | No | Start place, e.g. Dubai Airport |
| `to` | string | No | End place, e.g. Palm Jumeirah |
| `kind` | string | No | transfer or hourly |

### Holiday packages

#### `get_holiday_packages`

Browse multi-day holiday packages with itineraries, departures, and pricing

| Parameter | Type | Required | Description |
|---|---|---|---|
| `destination` | string | No | Filter by country or region |
| `duration_days` | integer | No | Filter by exact number of days |
| `limit` | integer | No | Max results to return (default: 20, max: 50) |

## Errors

| Code | HTTP | Meaning |
|---|---|---|
| `-32600` | 400 | Invalid JSON-RPC request |
| `-32601` | 404 | Method not found |
| `-32602` | 422 | Invalid parameters, or nothing found for the id |
| `-32603` | 500 | Internal error |

## Contact

- Documentation: https://www.jtrholidays.com/mcp-docs
- Email: [it@jtrholidays.com](mailto:it@jtrholidays.com)
- Problems: [GitHub issues](https://github.com/JTR-Holidays/jtr-holidays-mcp/issues)
