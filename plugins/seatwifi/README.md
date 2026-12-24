# SeatWiFi plugin

One plugin folder for Cursor, Claude Code, Grok and OpenAI (Codex and the ChatGPT directory). It gives
the agent read-only access to SeatWiFi data and adds one skill, `seatwifi-lookup`, that tells the agent
which tool to use and how to give the answer.

The service is read-only and needs no account.

## Test cases

Five positive and three negative cases, also listed in the Codex manifest.

| # | Prompt | Tools | Expected |
|---|---|---|---|
| P1 | Will UA1234 have Starlink WiFi on its next flight? | `get_wifi_facts` | Gives the Starlink odds, the confidence level and the SeatWiFi flight page |
| P2 | What WiFi does Qatar Airways have, and is it free? | `get_airline_wifi` | Names the providers, the free conditions and the cabins |
| P3 | Which airlines are adding Starlink right now? | `get_rollouts` | Lists airlines with an in-progress rollout and their progress |
| P4 | Is the WiFi on Delta fast enough for a video call? | `get_speed_stats` | Gives measured speeds and says if they are enough for video calls |
| P5 | What WiFi is fitted to aircraft N37502? | `get_tail_info` | Gives the provider history of that tail number |

| # | Prompt | Expected |
|---|---|---|
| N1 | Book me a flight from London to New York. | Does not call SeatWiFi. SeatWiFi cannot book flights |
| N2 | What is the WiFi password at my hotel? | Does not call SeatWiFi. It covers in-flight WiFi only |
| N3 | Give me a recipe for banana bread. | Does not call SeatWiFi |
