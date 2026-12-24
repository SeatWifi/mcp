# SeatWiFi plugins

[SeatWiFi](https://seatwifi.com) tracks in-flight WiFi: which provider is fitted to which aircraft, whether it is free, how fast it is, and how far each airline's Starlink rollout has progressed.

This repository holds the SeatWiFi plugin for Cursor, Claude Code, Grok and OpenAI Codex. The plugin gives your agent read-only access to SeatWiFi data and adds a `seatwifi-lookup` skill. No account is needed.

## Tools

`get_wifi_facts`, `get_flight_wifi`, `get_airline_wifi`, `list_airlines`, `search_wifi`,
`get_rollouts`, `get_speed_stats`, `get_tail_info`, `open_seatwifi`. All tools are read-only.

Answers are predictions from fleet data, not live readings, and each answer gives its confidence.

## Links

- [Docs](https://seatwifi.com/for-developers)
- [Privacy](https://seatwifi.com/privacy)
- [Terms](https://seatwifi.com/terms)
- [Support](https://seatwifi.com/contact)
