[Draftkings Predictions](https://apify.com/hypebridge/draftkings-predictions?fpr=data)

# DraftKings Predictions Scraper

Scrape prediction markets, odds, and pricing data from [DraftKings Predictions](https://predictions.draftkings.com/) platform.

## Features

- **Multi-Category Support**: Scrape sports (NFL, NBA, NHL, CFB, CBB) and financial markets (Economics, Stock Market, Crypto, Commodities)
- **Flexible Subcategories**: Sports support Games/Futures; financial categories have specific market types (S&P, Bitcoin, Gold, etc.)
- **More Markets**: Scrape additional alternate lines from event detail pages (enabled by default)
- **Complete Market Data**: Extract spreads, totals, and moneyline odds for sports; threshold lines for financial markets
- **Live & Upcoming Events**: Capture both live in-progress events and upcoming matches
- **Team Information**: Team names, logos, and live scores when available

## Supported Categories

### Sports Categories

| Category | Subcategories | Description |
| --- | --- | --- |
| Featured | - | Featured/highlighted prediction markets |
| NFL | games, futures | National Football League |
| CFB | games, futures | College Football |
| NBA | games, futures | National Basketball Association |
| NHL | games, futures | National Hockey League |
| CBB | games, futures | College Basketball |

### Financial Categories

| Category | Subcategories | Description |
| --- | --- | --- |
| Economics | - | Economic indicators and forecasts |
| Stock Market | s&p, nasdaq, dow, russell | Stock index predictions |
| Crypto | bitcoin | Cryptocurrency predictions |
| Commodities | oil-gas, gold, silver, copper, currency | Commodity market predictions |

## Input

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `sportsCategory` | array | [] (all) | Categories to scrape. Leave empty for all categories. |
| `subcategory` | string | "" | Subcategory to scrape. For sports: `games` or `futures`. For financial categories, see table above. Leave empty for default behavior. |
| `includeMoreMarkets` | boolean | true | When enabled, scrapes additional market lines from each event's detail page (e.g., alternate spreads, alternate totals). |

### Example Input

**Scrape NFL games only:**

```
{
  "sportsCategory": ["nfl"],
  "subcategory": "games"
}
```

**Scrape NBA futures (outright winners):**

```
{
  "sportsCategory": ["nba"],
  "subcategory": "futures"
}
```

**Scrape Stock Market Russell index:**

```
{
  "sportsCategory": ["stock-market"],
  "subcategory": "russell"
}
```

**Scrape Commodities copper markets:**

```
{
  "sportsCategory": ["commodities"],
  "subcategory": "copper"
}
```

**Scrape Crypto Bitcoin markets:**

```
{
  "sportsCategory": ["crypto"],
  "subcategory": "bitcoin"
}
```

**Scrape all categories (default settings):**

```
{
  "sportsCategory": []
}
```

## Output

The scraper produces two types of output based on the category type.

### Sports Output

Each sports record includes:

- **Event Info**: eventId, homeTeam, awayTeam, eventStatus, eventTime
- **Market Data**: marketType (Spread/Total/Moneyline), line, homeOdds, awayOdds
- **Team Details**: homeTeamLogo, awayTeamLogo, homeScore, awayScore (if live)
- **Metadata**: category, subcategory, type, marketGroupId, marketId, url, isMoreMarkets, scrapedAt

```
{
  "category": "nfl",
  "subcategory": "games",
  "type": "sport",
  "eventId": "896217",
  "homeTeam": "NE Patriots",
  "awayTeam": "DEN Broncos",
  "homeTeamLogo": "https://dkn.gs/sports/images/nfl/teams/helmets-right-non-ip/160/18415.png",
  "awayTeamLogo": "https://dkn.gs/sports/images/nfl/teams/helmets-right-non-ip/160/18342.png",
  "homeScore": null,
  "awayScore": null,
  "marketType": "Spread",
  "line": "-5.5",
  "homeOdds": "-5.5-104",
  "awayOdds": "+5.5-113",
  "marketGroupId": "DKP2-FHDKOFMM2E6YED",
  "marketId": "DKP2-FHDKOFMM2E6YED-NEXM-5.5",
  "eventStatus": "Upcoming",
  "eventTime": "Sun 3:00 PM",
  "url": "https://predictions.draftkings.com/en/nfl/events/896217",
  "isMoreMarkets": false,
  "scrapedAt": "2026-01-19T12:00:00.000Z"
}
```

### Financial Output

Each financial record includes:

- **Market Info**: marketTitle, marketIcon, marketGroupId
- **Lines**: Array of threshold lines with description, marketId, yesOdds, noOdds
- **Metadata**: category, subcategory, type, url, isMoreMarkets, scrapedAt

```
{
  "category": "stock-market",
  "subcategory": "russell",
  "type": "financial",
  "marketTitle": "CME E-mini Russell futures at 10AM ET on Jan. 20th, 2026",
  "marketIcon": "https://predictions.draftkings.com/assets/fallback-images/flame-graph.webp",
  "marketGroupId": "DKP2-ECR10F620",
  "lines": [
    {
      "description": "Above $2,650.00",
      "marketId": "DKP2-ECR10F620-M2650",
      "yesOdds": "-270",
      "noOdds": "+213"
    },
    {
      "description": "Above $2,675.00",
      "marketId": "DKP2-ECR10F620-M2675",
      "yesOdds": "+257",
      "noOdds": "-335"
    }
  ],
  "url": "https://predictions.draftkings.com/en/stock-market/market-group-details/DKP2-ECR10F620",
  "isMoreMarkets": false,
  "scrapedAt": "2026-01-20T05:44:30.377Z"
}
```

## Notes

- Odds are displayed in American format (e.g., -104, +113)
- Sports lines include the point spread value (e.g., -5.5, +2.5)
- Total markets show Over/Under with the line (e.g., "O 42.5-104", "U 42.5-113")
- Live sports events include current scores when available
- Financial markets show Yes/No odds for threshold predictions (e.g., "Above $2,650.00")
- The `type` field distinguishes between `sport` and `financial` records
- When `includeMoreMarkets` is enabled, additional lines are scraped from detail pages and marked with `isMoreMarkets: true`