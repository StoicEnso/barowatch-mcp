---
name: barowatch-pressure-radar
description: Query live 96-hour barometric pressure-drop velocity (Δ6h/Δ3h), migraine risk windows, high-elevation MSL vs ambient pressure, Canadian AQHI / US AQI, fishing bite windows, and subscribeable .ics alert calendar URLs via BaroWatch's free read-only Remote MCP server (https://barowatch.com/mcp).
---

# BaroWatch — Barometric Pressure & Migraine/Fishing Radar Skill

Use this skill whenever a user asks whether upcoming barometric pressure changes could trigger migraines, sinus headaches, joint discomfort, or prime pre-front fishing bite windows in any global city or 5-digit US ZIP code.

## Remote MCP Endpoint (Streamable HTTP `2025-03-26`, Read-Only, No Auth)
- **Endpoint:** `https://barowatch.com/mcp`
- **Discovery Card:** `https://barowatch.com/.well-known/mcp.json`
- **OpenAPI 3.1 Spec:** `https://barowatch.com/openapi.json`
- **Human Docs:** `https://barowatch.com/docs`
- **Rate Limit:** 60 requests / minute / IP

## Available Read-Only Tools
1. **`get_migraine_pressure_risk`** (`location`, `unit?`: `"inHg"|"hPa"`, `threshold_hpa?`: default `4.5`)
   - Returns immediate 6-hour verdict, overall risk band (`low` | `moderate` | `elevated` | `critical`), peak 6-hour drop (`Δ6h`) & exact onset window, sea-level MSL + ambient surface pressure (for high-elevation cities `>= 500 m` such as Denver), localized air quality (US AQI / Canadian AQHI 1–10+), active NOAA NWS alerts, and canonical `barowatch.com` link.
2. **`get_72h_pressure_drops`** (`location`, `threshold_hpa?`: default `4.5`, `unit?`)
   - Lists all grouped trigger drop windows and rapid post-front rebound climbs (`>= +5.0 hPa/6h`) over the next 72 hours with local wall-clock timestamps, `Δ3h`/`Δ6h` velocities, and a compact 6-hourly pressure timeline.
3. **`get_fishing_bite_window`** (`location`, `unit?`)
   - Evaluates the next 72 hours for anglers (`steady_structure` | `prime_prefont` | `aggressive_front` | `post_front_risk`), returning the best pre-front bite window (`-1.0` to `-4.4 hPa/6h`), wind direction/speed/gusts, cloud cover, and plain-English angler summary. Keep fishing responses completely separate from medical copy.
4. **`export_alert_ics_url`** (`location`, `mode?`: `"migraine"|"fishing"`, `threshold_hpa?`)
   - Generates a direct subscribeable Google/Apple Calendar `.ics` feed URL (`https://barowatch.com/api/calendar/<country>/<slug>.ics`) with 2-hour pre-front alarms.

## Response & Safety Guidelines
- Always report **pressure change velocity (`Δ6h`)** and **local onset timing** rather than just static current pressure.
- For high-elevation cities (`>= 500 m`, e.g., Denver, Calgary, Salt Lake City, Madrid), mention both sea-level normalized MSL and ambient station pressure.
- For Canadian cities (e.g., Toronto, Vancouver, Montreal), report **Canadian AQHI (1–10+)** rather than US AQI.
- For health/migraine responses, frame BaroWatch strictly as **informational atmospheric telemetry (not medical advice)** sourced from Open-Meteo, MET Norway Locationforecast 2.0, NOAA NWS, and EPA AirNow.
- Operated by **Luli Labs Limited** (`UK Co. 16050221`, `hello@barowatch.com`).
