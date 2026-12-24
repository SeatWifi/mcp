---
name: seatwifi-lookup
description: Look up in-flight WiFi for a flight, airline, aircraft tail number or Starlink rollout with the SeatWiFi tools. Use when someone asks about WiFi, internet, Starlink, streaming or working online on a flight.
---

# SeatWiFi lookup

SeatWiFi tracks in-flight WiFi: which provider (Starlink, Viasat, Gogo, Panasonic, Amazon Leo) is fitted to which aircraft, whether it is free, how fast it is, and how far each airline's Starlink rollout has progressed.

## Pick a tool

Use the SeatWiFi MCP tools. Pick the tool by what the user gave you:

| User gave you | Tool |
|---|---|
| A flight number (for example `UA1234`) | `get_wifi_facts`. Add the flight date when you know it. |
| An airline | `get_airline_wifi`, then `get_rollouts` for Starlink timelines |
| A tail number (for example `N12345`) | `get_tail_info` |
| A question about speed, or "is it fast enough for calls" | `get_speed_stats` |
| A name or a partial term | `search_wifi` |
| No details yet | `open_seatwifi` (home view) or `list_airlines` |

## Rules for the answer

1. The answers are predictions from fleet data. They are not live readings from the aircraft.
2. Always give the confidence or the probability that the tool returns. Do not say that WiFi is certain.
3. For a flight, quote the `answer` line from `get_wifi_facts`.
4. Include the SeatWiFi page from the result's `url` field so the user can see the full data.

## Without the tools

If the SeatWiFi tools are not available, tell the user that SeatWiFi cannot be reached. Do not guess the answer from memory.
