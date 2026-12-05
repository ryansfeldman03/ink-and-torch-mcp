# Ink & Torch

Make tabletop battle maps in your chat. Ask Claude or another MCP client for a dungeon, a cave, a tavern or a forest. You get a picture of the map on a square grid and a numbered room key. You also get a VTT file with walls and doors for Foundry or Owlbear Rodeo.

![A dungeon map from Ink & Torch](map.jpg)

Code draws each map from a seed. It isn't an AI image model, so the same seed always gives the same map. Keep the seed and you can get the map back later.

The server is hosted, so there's nothing to install or run. This repo holds the listing file and an example config. The server code isn't here.

## Connect

Endpoint: `https://maps.rowhousesoftware.com/mcp` (Streamable HTTP, no sign-in)

```json
{
  "mcpServers": {
    "ink-and-torch": {
      "type": "http",
      "url": "https://maps.rowhousesoftware.com/mcp"
    }
  }
}
```

In Claude: Settings, Connectors, Add custom connector, then paste the endpoint.

## Tools

| Tool | What it does |
|-|-|
| `make_map` | Draws a map and returns the picture, plus a link to the same map on the site. |
| `room_key` | The numbered room key for a map. |
| `vtt_file` | A VTT file with walls and doors. |
| `list_map_types` | Every map type and size, and which are free. |
| `pro_status` | What Pro adds and how to get it. |

## What's free

Dungeon, cave, tavern and forest maps are free. Pro adds ships, towers, villages, towns, sewers and more. See [maps.rowhousesoftware.com](https://maps.rowhousesoftware.com/?utm_source=github).

## Try these

- "Make me a medium dungeon map with the seed ember-vault-12."
- "Show me its room key."
- "Give me the VTT file for it."
- "Make a forest map for a goblin ambush."

Support: support@rowhousesoftware.com
