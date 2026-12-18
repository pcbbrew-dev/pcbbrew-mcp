# PCBBrew MCP server

Design a real printed circuit board by chatting with your AI assistant.

[PCBBrew](https://pcbbrew.dev) is a PCB design tool for makers and hobbyists. This repository has the
instructions to connect its hosted MCP server to Claude, ChatGPT, Cursor, VS Code and other MCP clients.
The server runs on pcbbrew.dev: there is nothing to install.

```
https://pcbbrew.dev/mcp/agent
```

Transport: Streamable HTTP. Sign-in: OAuth (a PCBBrew account; new accounts start with free credits).

## What your assistant can do with it

You describe the project ("a soil moisture sensor with an ESP32 that waters my plants"), the assistant
designs the circuit and PCBBrew does the engineering work:

- **Parts**: microcontroller boards (ESP32, Arduino, Raspberry Pi Pico, STM32, display boards) and plug-in
  modules from the PCBBrew catalogue, plus the KiCad symbol and footprint libraries.
- **Schematic**: a KiCad schematic, checked against KiCad's netlist and an electrical rules check.
- **PCB**: automatic placement and routing, ground planes, design rule check (DRC), mounting holes.
- **Simulation**: ngspice analog simulation with virtual instruments, and the Arduino firmware compiled and run
  in an emulator (serial output, pins, PWM, displays).
- **3D**: an interactive 3D view of the board in the chat.
- **Files**: Gerber, drill, pick-and-place, BOM, KiCad project, STEP and a PDF with the documentation.

Projects open in the PCBBrew web app, where you can keep editing them.

## Connect

### Claude

PCBBrew is in the Claude connector directory: search for **PCBBrew** in Settings → Connectors.
To add the server by hand: Settings → Connectors → Add custom connector, and paste the URL above.

### ChatGPT

PCBBrew is in the ChatGPT app directory: search for **PCBBrew** in the apps.

### Cursor

`~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "pcbbrew": { "url": "https://pcbbrew.dev/mcp/agent" }
  }
}
```

### VS Code

`.vscode/mcp.json`:

```json
{
  "servers": {
    "pcbbrew": { "type": "http", "url": "https://pcbbrew.dev/mcp/agent" }
  }
}
```

### Claude Code

```
claude mcp add --transport http pcbbrew https://pcbbrew.dev/mcp/agent
```

The first call opens the PCBBrew sign-in page in your browser.

## Tools

| Tool | What it does |
|---|---|
| `get_guide` | The design guide the assistant reads first: workflow and design format |
| `search_catalog`, `catalog_part` | Microcontroller boards and modules, with pins and libraries |
| `search_library`, `part_info` | KiCad symbols and footprints |
| `check_wiring`, `power_budget` | Checks module wiring pin by pin, and the supply current |
| `read_github` | Reads a public GitHub repository (an existing project to start from) |
| `create_project`, `list_projects`, `get_project` | Your projects |
| `set_requirements`, `set_design` | Requirements and the circuit, validated |
| `generate_schematic` | KiCad schematic |
| `place_pcb`, `route_pcb`, `wait_job` | PCB placement and routing with DRC |
| `simulate_circuit` | ngspice simulation |
| `set_firmware`, `test_firmware` | Arduino firmware: compile and emulate |
| `show_board` | Interactive 3D board in the chat |
| `write_documentation`, `export_files`, `get_files` | PDF, manufacturing files and download links |
| `list_showcase` | Boards that users chose to publish |

## Limits

- Every voltage on the board stays within 30 V: no mains (230/110 V) circuits.
- One microcontroller board from the catalogue per project, up to about 80 parts.
- Projects on the free plan are public.

## Important

The circuit is designed by an AI, and AI makes mistakes. Have every design checked by an experienced person,
ideally a qualified electronics engineer, before you manufacture, assemble or power it. PCBBrew accepts no
responsibility for the designs or their use.

## Links

- Website: https://pcbbrew.dev
- Connection guide: https://pcbbrew.dev/mcp/docs
- Privacy: https://pcbbrew.dev/privacy
- Terms: https://pcbbrew.dev/terms
- Support: support@pcbbrew.dev

This repository has no server code: the server is a hosted service.
