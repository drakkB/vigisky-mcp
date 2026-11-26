# Vigi-Sky MCP

**Connect your AI to the real sky.**

Public, read-only-first [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server for factual astronomy, satellite tracking, aurora forecasts, cultural sky knowledge, and rational light-in-the-sky verification — **no account, no API key, no ads, and never claims "UFO detected."**

- **Live Endpoint (Streamable HTTP):** `https://vigi-sky.fr/mcp` (French & English) · `https://vigi-sky.com/mcp`
- **Official MCP Registry:** `fr.vigi-sky/vigisky` (v2.9.1)
- **Protocol:** `2025-11-25` (backwards-compatible with `2025-03-26` & `2024-11-05`)
- **Documentation:** [English](https://vigi-sky.com/mcp/en) · [Français](https://vigi-sky.fr/mcp/documentation)
- **Discovery & Health:** [`/.well-known/mcp`](https://vigi-sky.fr/.well-known/mcp) · [`/mcp/server-card`](https://vigi-sky.fr/mcp/server-card) · [`/mcp/server.json`](https://vigi-sky.fr/mcp/server.json) · [`/mcp/health`](https://vigi-sky.fr/mcp/health)

---

## Quick Start

### Claude.ai / Claude Desktop (Remote Connector)
Open **Settings → Connectors → Add custom connector** and paste:
```text
https://vigi-sky.fr/mcp
```

### OpenAI Codex CLI (`~/.codex/config.toml`)
```toml
[mcp_servers.vigisky]
url = "https://vigi-sky.fr/mcp"
```

### Cursor / VS Code / Generic Streamable HTTP Client
```json
{
  "mcpServers": {
    "vigisky": {
      "url": "https://vigi-sky.fr/mcp"
    }
  }
}
```

### Verify live with `curl`
```bash
curl -sS https://vigi-sky.fr/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"curl-check","version":"1.0"}}}'
```

---

## Scientific Doctrine & Boundaries

Vigi-Sky is a citizen sky observatory founded on 15 January 2026 by Christophe Boiral (`drakkB`). Every tool follows strict evidentiary rules:

- **Real computations & open public data only:** SGP4 orbital propagation (CelesTrak / SatNOGS), JPL DE421 ephemerides, NOAA SWPC Kp & OVATION aurora oval, NASA DONKI / APOD / NeoWs, MET Norway cloud forecasts, and NASA/GSFC Besselian elements.
- **Four documented verdicts:** `compatible`, `contredit` (contradicted), `intestable`, `à revoir` (to review). **Vigi-Sky never proclaims "UFO detected."**
- **Strict archive separation:** The Hatch UFO Database (`18,116` historical cases, `1900–2002`) is clearly labeled as a frozen historical archive, distinct from live Vigi-Sky observations. In France, the official reporting body is [GEIPAN (CNES)](https://www.cnes-geipan.fr/).
- **Privacy & explicit consent:** Read tools require zero login or personal data. Sighting submission (`draft_sighting_report` → `submit_sighting_report`) is strictly 2-step with explicit witness confirmation and HMAC-protected rate limits.

---

## What It Provides (v2.9.1)

**29 tools · 30 resources · 6 prompts**

### Live Sky, Ephemerides & Space Weather
| Tool | Description |
|---|---|
| `tonight_sky` | One-call summary for tonight at any location: aurora odds (Kp), next naked-eye satellite pass, and sky conditions. |
| `iss_passes` | Upcoming ISS and bright satellite passes over any latitude/longitude (SGP4). |
| `iss_city_passes` | Next naked-eye ISS & Tiangong passes over 41 FR/BE/CH/UK/IE cities. |
| `sky_events` | Predicted bright ISS passes and Starlink trains (next 48 h) plus recent explained sightings. |
| `aurora` | Live NOAA SWPC geomagnetic Kp index and visibility verdict for any latitude. |
| `solar` | Recent coronal mass ejections (NASA DONKI) and current Kp index. |
| `moon` | Exact Moon phase, illumination %, and next Full/New Moon dates. |
| `observation_conditions` | Current sky observing score for a latitude (night darkness, Moon glare, solar activity). |
| `eclipse_2027` | Exact local circumstances for the **2 August 2027 solar eclipse** (totality/partiality, magnitude, contact times). |
| `nasa_apod` | Today's NASA Astronomy Picture of the Day. |
| `neo_watch` | Today's near-Earth asteroid close approaches (NASA NeoWs). |

### Light Identification & Witness Verification
| Tool | Description |
|---|---|
| `what_did_i_see` | Explain a light seen in the sky (even days earlier) by comparing time & place against ISS, Tiangong, ~100 bright satellites, Starlink trains, bright planets, Moon, and bright stars. |
| `identify` | Match a precisely measured sky direction (azimuth, elevation, exact timestamp) against orbital objects (SGP4). |
| `which_star` | Name the brightest star, planet, or Moon closest to an azimuth/elevation at a given place and time. |
| `triangulate` | Estimate 3D altitude and distance of an object seen simultaneously by 2 to 6 witnesses. |

### Historical Archives & Cultural Astronomy
| Tool | Description |
|---|---|
| `first_skies` | Query *Le ciel des peuples / First Skies*: sourced astronomical traditions of 9 named nations (Diné, Pawnee, Inca, Maya, Mexica, Lakota, Ojibwe, Inuit, Polynesia). |
| `nearby_cases` | Search historical reports in the Hatch UDB archive (`1900–2002`) by place, country, or keyword. |
| `hatch_stats` | Aggregate statistics of the Hatch UFO archive (by decade, category, geography). |

### Physics & Astro Calculators
| Tool | Description |
|---|---|
| `asteroid_impact` | Impact energy, airburst vs. crater, blast, thermal, and seismic radii. |
| `hawking_black_hole` | Schwarzschild radius, Hawking temperature, entropy, and evaporation time for any mass. |
| `drake_equation` | Compute Drake equation `N` from custom parameters or literature presets. |

### Consented Sighting Reporting (2-Step)
| Tool | Description |
|---|---|
| `draft_sighting_report` | Step 1: structure a sighting draft without sending or publishing anything. |
| `submit_sighting_report` | Step 2: submit a confirmed draft to the Vigi-Sky Witness station. |
| `cancel_sighting_report` | Delete an unsubmitted draft and erase personal fields. |
| `sighting_report_limits` | Inspect current draft counters and rate limits. |

### Identity, Citations & Discovery
`doctrine` · `cite` · `status` · `capabilities`

### Resources (30) & Prompts (6)
- **30 static & structured resources** under `vigisky://` (`vigisky://doctrine`, `vigisky://glossary`, `vigisky://pan-classes`, `vigisky://confusion-matrix`, `vigisky://venus-trap`, `vigisky://witness-checklist`, `vigisky://photo-recipe`, `vigisky://sky-proof`, `vigisky://meteor-calendar`, `vigisky://sentinel-contract`, `vigisky://first-skies/*`, plus interactive view `ui://vigisky/sky-view-v1.html`).
- **6 prompts:** `witness_intake`, `debunk_checklist`, `night_planning`, `geipan_form`, `sentinel_session`, `cultural_sky`.

---

## Companion Local Rust Server: `sentinel-mcp`

For local image/video analysis without uploading files to the internet, Vigi-Sky also ships **[VigiSky Sentinel](https://vigi-sky.fr/sentinel)** (Rust + Tauri 2 + optional CUDA) with a companion local MCP server (`sentinel-mcp`, 23 typed tools):

- **Deep Sky Engine:** SExtractor-style sigma-clipped background, PSF matched filtering, source classification (point / streak / hot pixel / extended / to review).
- **Local Astrometry (Plate-Solving):** Embedded Yale/Hipparcos catalog, pinhole + fisheye solver (also compiled to zero-upload WebAssembly at [vigi-sky.fr/photo-du-ciel.html](https://vigi-sky.fr/photo-du-ciel.html)).
- **Offline SGP4 & Orbitometry:** Local TLE matching, single-station circular orbit altitude estimation (WGS84), dark-flight RK4 strewn field, FITS 2D I/O, and video trajectory/strobe analysis.
- **Security model:** `stdio` or `127.0.0.1`-only HTTP with constant-time Bearer token auth, strict exact-host `Origin` check, symlink-safe media sandbox, and zero generic shell/command execution tool.

---

## Related Links

- **Primary Website (FR):** https://vigi-sky.fr
- **English Site:** https://vigi-sky.com
- **Browser WASM Plate-Solver:** https://vigi-sky.fr/photo-du-ciel.html
- **2027 Astronomy Calendar (JPL DE421):** https://vigi-sky.fr/calendrier-astronomie-2027.html
- **AI Video Authenticity Clues (Rust, MIT):** https://github.com/drakkB/sky-proof
- **3D Planetarium Engine:** https://github.com/drakkB/skyengine

## License

Documentation, schemas, and examples in this repository are released under the [MIT License](LICENSE). The public remote MCP endpoint `https://vigi-sky.fr/mcp` is free to query with attribution to Vigi-Sky.
