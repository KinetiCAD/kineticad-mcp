# KinetiCAD MCP server: get CNC machined parts from your AI agent

[![KinetiCAD CNC Parts MCP connector](https://glama.ai/mcp/connectors/ai.kineticad.get/cnc-parts/badges/score.svg)](https://glama.ai/mcp/connectors/ai.kineticad.get/cnc-parts)

Let Claude Code, Cursor, VS Code, Gemini CLI or any MCP client check, price and order a custom CNC machined part from a CAD design: a STEP file you already have, or a part the agent writes as CadQuery or build123d code. A partner machine shop in the US makes it.

- **Address:** `https://get.kineticad.ai/mcp` (Streamable HTTP)
- **No account, no API key.** Checking and pricing are free. An order request takes no payment.
- **Official MCP Registry:** `ai.kineticad.get/cnc-parts`
- **Website:** [kineticad.ai](https://kineticad.ai/) · **Guide for agents:** [kineticad.ai/agents.md](https://kineticad.ai/agents.md)

## Connect

**Claude Code**

```sh
claude mcp add --transport http kineticad https://get.kineticad.ai/mcp
```

Or install the plugin, which adds the server and a skill for getting a part made:

```
/plugin marketplace add KinetiCAD/kineticad-mcp
/plugin install kineticad@kineticad
```

**Cursor:** add to `.cursor/mcp.json`

```json
{ "mcpServers": { "kineticad": { "url": "https://get.kineticad.ai/mcp" } } }
```

**VS Code:** add to `.vscode/mcp.json`

```json
{ "servers": { "kineticad": { "type": "http", "url": "https://get.kineticad.ai/mcp" } } }
```

**Gemini CLI**

```sh
gemini extensions install https://github.com/KinetiCAD/kineticad-mcp
```

**Claude Desktop and claude.ai:** Settings > Connectors > Add custom connector, URL `https://get.kineticad.ai/mcp`.

**Any other MCP client:** Streamable HTTP at `https://get.kineticad.ai/mcp`, no authentication.

## Try it

> Get bracket.step machined in aluminum, 4 pieces.

> Design a NEMA 17 motor mount with slotted holes and tell me what it costs to machine 2 of them.

## Works with your CAD agent

If your agent already designs parts with another tool, KinetiCAD is the step after it: export the part as STEP and send it here for a price and an order.

| You design with | Then |
|---|---|
| Plain CadQuery or build123d (0.14, most 0.13 scripts run too) | Send the code to `build_part` as it is, then `price_part` |
| [build123d-mcp](https://github.com/pzfreo/build123d-mcp), [text-to-cad](https://github.com/earthtojake/text-to-cad), [SOMA](https://github.com/Kai-Jungsthoefel/SOMA) or other build123d versions | Export STEP, upload it with the `curl` line below, then `price_part` |
| [FreeCAD MCP](https://github.com/neka-nat/freecad-mcp), Onshape, Fusion, SolidWorks | Export STEP from the CAD program, then the same |
| Nothing yet | Let the agent write CadQuery or build123d and call `build_part` directly |

Example prompt for an agent with both servers connected:

> Design a NEMA 17 motor mount, export it as STEP, then get a price from KinetiCAD for 2 pieces in aluminum 6061.

## Tools

| Tool | What it does |
|---|---|
| `build_part` | Builds a part from CadQuery or build123d (0.14) code and checks that it is one closed solid a shop can machine. Returns a `part_id`, the measured size, holes and round features, warnings, a picture and a 3D link. |
| `view_part` | A picture of the part from one side, with its size and features. |
| `price_part` | The price and delivery date from a machining plan made for the part: setup and machine time at a US shop rate, plus material, line by line. |
| `request_order` | Sends an order request after the user has seen the price and said yes. No payment is taken; KinetiCAD confirms the price and delivery date by email within 1 business day. |

A STEP file on disk is uploaded over HTTP, and the `part_id` you get back works with the tools above:

```sh
curl -sS -F file=@part.step -F name="Mounting plate" https://get.kineticad.ai/api/agent/parts
```

## What KinetiCAD makes

- CNC milled and turned parts, 1 to 1,000 pieces, up to 1,000 mm long. Shipping within the US.
- Aluminum 6061-T6 and 7075-T6, steel 1045, stainless steel 304, acetal (POM-C).
- Good fits: brackets, motor mounts, plates, housings and enclosures, gears, pulleys, shafts, manifold blocks, heat sinks.
- Not offered: sheet metal, castings, 3D printing, firearm parts, export-controlled (ITAR) work, and parts that need a certificate of conformance.

## Privacy

Parts are stored on KinetiCAD's own server and kept for 30 days, longer once downloaded or ordered. Email contact@kineticad.ai to have a part deleted sooner. Full privacy policy: [kineticad.ai/privacy](https://kineticad.ai/privacy).

## Contact

contact@kineticad.ai · KinetiCAD, Berkeley SkyDeck, 2150 Shattuck Ave, Berkeley, CA 94704

The files in this repository are under the MIT license. The service itself is run by KinetiCAD.
