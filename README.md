# BaroWatch MCP server

[![BaroWatch MCP connector](https://glama.ai/mcp/connectors/com.barowatch/pressure-radar/badges/score.svg)](https://glama.ai/mcp/connectors/com.barowatch/pressure-radar)

Query live 96-hour barometric pressure-drop velocity (`Δ3h` / `Δ6h`), migraine trigger risk windows, high-elevation MSL vs. ambient station pressure, localized US AQI / Canadian AQHI, pre-front fishing bite windows, and subscribeable `.ics` alert calendar feeds from any AI assistant or agent.

BaroWatch is a standalone web application, API, and Remote MCP barometric pressure radar (not an Apple Watch app). Covers any global city or 5-digit U.S. ZIP code with live multi-model atmospheric telemetry (Open-Meteo + MET Norway Locationforecast 2.0, NOAA NWS alerts, EPA AirNow).

- **Endpoint (Streamable HTTP):** `https://barowatch.com/mcp`
- **Auth:** none. Free read-only access (60 req/min/IP).
- **Registry ID:** `com.barowatch/pressure-radar`
- **Docs:** https://barowatch.com/docs · **API (OpenAPI 3.1):** https://barowatch.com/openapi.json · **Agent Skill:** https://barowatch.com/skill.md
- **MCP Server Card (SEP-1649):** https://barowatch.com/.well-known/mcp/server-card.json
- **Google A2A Agent Card:** https://barowatch.com/.well-known/agent.json (alias: https://barowatch.com/.well-known/agent-card.json)

## Connect

Claude (Settings -> Connectors -> Add custom connector), ChatGPT, Cursor, VS Code, and any MCP client supporting Streamable HTTP (`2025-03-26`): add a remote server with the URL `https://barowatch.com/mcp`.

```json
{
  "mcpServers": {
    "barowatch": {
      "type": "http",
      "url": "https://barowatch.com/mcp"
    }
  }
}
```

## Tools (4, all read-only)

| Tool | What it does |
| :--- | :--- |
| `get_migraine_pressure_risk` | Immediate 6-hour verdict, risk band (`low` / `moderate` / `elevated` / `critical`), peak `Δ6h` drop & local onset window, sea-level MSL + ambient elevation pressure, US AQI or Canadian AQHI, and active NOAA NWS alerts |
| `get_72h_pressure_drops` | Grouped trigger drop windows and rapid post-front rebound climbs (`>= +5.0 hPa/6h`) over the next 72 hours with local wall-clock timestamps and `Δ3h`/`Δ6h` timeline |
| `get_fishing_bite_window` | 72-hour angler front analysis (`steady_structure` / `prime_prefont` / `aggressive_front` / `post_front_risk`), peak pre-front bite window (`-1.0` to `-4.4 hPa/6h`), wind, and cloud cover |
| `export_alert_ics_url` | Direct subscribeable Google/Apple Calendar `.ics` feed URL with 2-hour pre-front alarms for migraine or fishing alerts |

## Client Setup Snippets

### Cursor / Windsurf / Antigravity (`mcp_config.json`)

```json
{
  "mcpServers": {
    "barowatch": {
      "url": "https://barowatch.com/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "barowatch": {
      "type": "http",
      "url": "https://barowatch.com/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http barowatch https://barowatch.com/mcp
```

## Open Dataset, Research Guide & Glama Listing

- **Glama Connector:** [https://glama.ai/mcp/connectors/com.barowatch/pressure-radar](https://glama.ai/mcp/connectors/com.barowatch/pressure-radar) (inspect tool quality score and test live via MCP Inspector)
- **Research Guide:** [Barometric Pressure Drop Thresholds Guide](https://barowatch.com/guides/barometric-pressure-drop-threshold)
- **Open Dataset (CC BY 4.0):** [StoicEnso/barometric-pressure-volatility-dataset (CC BY 4.0)](https://github.com/StoicEnso/barometric-pressure-volatility-dataset)

### Migraine Pressure & Calendar Alert Tools

- **Interactive 30-City `.ics` Builder:** [Migraine Pressure `.ics` Calendar Tool](https://barowatch.com/tools/migraine-pressure-ics-calendar) (zero-install calendar subscription URLs for Google Calendar, Apple Calendar, and Outlook)
- **Calendar Feed Setup Guide:** [Barometric Pressure Calendar `.ics` Feed Guide](https://barowatch.com/guides/barometric-pressure-calendar-ics-feed)
- **26-City Volatility Study:** [Barometric Volatility Index](https://barowatch.com/research/barometric-volatility-index)

### Angler & Pre-Front Fishing Tools

- **Live Pre-Front Bite Windows:** [Barometric Pressure Fishing Forecast](https://barowatch.com/fishing) (72-hour frontal timing, barometric delta tracking, wind, and cloud cover for charter captains and anglers)

## Video Walkthroughs

Channel: [BaroWatch on YouTube (`@BaroWatchApp`)](https://www.youtube.com/channel/UClLEThwRglDhJ7dhdsioT0Q)

- [Best Barometric Pressure App for Migraines 2027? (Live Test)](https://youtu.be/_PIUiwpZR7g) (full walkthrough of live 72-hour pressure-drop velocity forecasts and `.ics` alerts)
- [Best Barometric Pressure Migraine Tools 2027 (No Apple Watch Needed)](https://youtu.be/r8yijQVsSmQ) (comparison of web, PWA, and calendar tools; BaroWatch is a standalone web and MCP radar, not an Apple Watch app)
- [Why Your Weather App Misses Migraine Pressure Drops #shorts](https://youtube.com/shorts/fhW5Z2Gcg-s) (60-second Short explaining 6-hour drop velocity thresholds)
- [Free Barometric Pressure Migraine Calendar (.ics Feed) for Apple Watch & iPhone](https://www.youtube.com/watch?v=qyYSMAmpKzM) (subscribeable `.ics` pressure-drop alert calendar feed synced to Apple Calendar, viewable on iPhone and Apple Watch; BaroWatch is a standalone web and MCP radar)
- [Free Barometric Pressure Fishing Bite Forecast Embed Widget (150+ Harbors, Zero Login)](https://www.youtube.com/watch?v=yxxYC7eJPac) (walkthrough of the [free fishing bite pressure embed widget](https://barowatch.com/tools/fishing-bite-pressure-widget) for 150+ harbors with zero login and live pre-front delta windows)
- [Barometric Pressure Forecast Web App (No Account, 1,660+ Cities, Live 6h Drop Velocity)](https://www.youtube.com/watch?v=8LmqXlLfPpo) (walkthrough of the [no-account barometric pressure forecast web app](https://barowatch.com/tools/no-account-barometric-pressure-forecast) covering 1,660+ cities with live 6h drop velocity)

## Example prompts

- "Will barometric pressure drop enough in London over the next 72 hours to trigger a migraine?"
- "Compare sea-level MSL and ambient barometric pressure for Denver today."
- "Check Toronto barometric pressure risk and Canadian AQHI for the next 48 hours."
- "When is the best pre-front bass fishing bite window near Orlando this week?"
- "Give me a subscribeable .ics calendar alert URL for pressure drops >= 5 hPa/6h in Chicago."

## Agent Skill

This repository also includes `SKILL.md` for Agent Skills compatible clients and `skills.sh`.

---

This repository holds the MCP registry listing (`server.json`), client manifest (`mcp.json`), Agent Skill (`SKILL.md`), and documentation. BaroWatch is operated by **Luli Labs Limited** (UK Company No. 16050221) and provides informational atmospheric telemetry only (not medical advice). Contact: hello@barowatch.com.

## Live Setup Guides & Free Tools

- [Barometric Pressure Remote MCP Server Setup Guide](https://barowatch.com/guides/barometric-pressure-remote-mcp-server)
- [Free Migraine Pressure .ics Calendar Feed Builder](https://barowatch.com/tools/migraine-pressure-ics-calendar)
- [Free Fishing Bite Pressure Embed Widget Builder (150 Harbors)](https://barowatch.com/tools/fishing-bite-pressure-widget)
- [Free No-Account 48-Hour Barometric Pressure Forecast Web App](https://barowatch.com/tools/no-account-barometric-pressure-forecast)
- [Live UK Fishing Pressure Forecast Example (London)](https://barowatch.com/fishing/gb/london)
