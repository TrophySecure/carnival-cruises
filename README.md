[Carnival Cruises](https://apify.com/sercul/carnival-cruises?fpr=data)

# Carnival Cruise Scraper

Extracts cruise listings and cabin-level pricing from Carnival Cruise Line.

## Supported Markets

| Region | Domain | Currency |
| --- | --- | --- |
| `en_US` | carnival.com | USD |
| `en_AU` | carnival.com.au | AUD |

## Input

| Parameter | Type | Description | Default |
| --- | --- | --- | --- |
| region* | string | Market to scrape | en_US |
| maxRows | number | Maximum sailing results | 2000 |
| destinations | string[] | Filter by destination | All |
| pageSize | number | Itineraries per API page | 100 |
| maxRequestRetries | number | Retries for failed requests | 5 |
| requestHandlerTimeoutSecs | number | Request timeout (seconds) | 30 |
| useApifyProxy | boolean | Use Apify Residential proxy | false |
| proxyUrl | string | Custom proxy URL | — |
| apifyProxyGroups | string | Proxy group tier (e.g., RESIDENTIAL) | — |
| apifyProxyCountryCode | string | Override proxy country (e.g., US, AU) | Auto |
| useSessionPool | boolean | Session pool for rotation on errors | false |

## Output

Each result includes:

- Cruise and itinerary identifiers
- Ship name, departure/arrival ports, sailing dates, duration
- Lowest available price with currency
- Ports of call with day numbers
- Per-cabin pricing (Interior, Oceanview, Balcony, Suite)
- Direct booking URL per sailing

## Usage

```
{
  "region": "en_US",
  "maxRows": 500,
  "destinations": ["C", "M"],
  "useApifyProxy": false
}
```