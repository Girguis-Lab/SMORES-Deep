Project Overview:
 - A 16 RS232 optode sensor array driven by either 1 or 4 TTL serial ports of a raspberry Pi.

Notes:
- Targeting 2 layer economic PCBA from JLCPCB.
- When importing parts from LCSC / JLCPCBA - stop and ask the user to import the part via the LCSC plugin. Small parts like capacitors and resistors do not need an imported footprint, but the kicad footprint should be specified and MPN and LCSC fields should be set on the part in the Schematic and PCB.
- Prefer schematic labels with direction marking / boxed design over text only labels wherever possible.
- If a user UI interaction is needed stop and ask the user to complete it rather than relying on the UI interaction skill.
- Use a rear ground plane to route grounds. Add ground via jumps when the ground plane is bisected and needs to reach another area. Use the fill all areas/zones tool to ensure connectivity before running other checks.
 - Use konnect MCP server and skills to control Kicad. Note that kicad should be closed by the user and the whole kicad project file opened by the MCP server to allow updating the board from the schematic programatically. The schematic must be closed in the UI to avioid MCP errors while editing it. Prompt the user to close and save if the schematic remains open.
 - When routing multiple connections use Freerouting with the standalone MCP server instead of the Konnect integration. Freerouting is not installed locally but is self hosted online. Do not call the native freerouting java binary. Refer to the freerouting MCP server documentation for routing tasks.
