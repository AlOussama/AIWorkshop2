# AIWorkshop2

AI-assisted workflows for power-system analysis, built around the Power-Agent
ecosystem and PyPSA.

## Upstream projects

The Power-Agent organization maintains these projects:

- [PowerSkills](https://github.com/Power-Agent/PowerSkills) — agent skills for
  power-system studies and engineering workflows.
- [PowerMCP](https://github.com/Power-Agent/PowerMCP) — MCP servers for power
  system software, including PyPSA and PowerIO.
- [PowerWorkflow](https://github.com/Power-Agent/PowerWF) — agentic workflows
  for power-system applications.

[PowerIO](https://github.com/eigenergy/powerio) is maintained separately; it is
not a Power-Agent organization repository.

## PyPSA MCP server

This repository configures the standalone
[PyPSA MCP server](https://github.com/open-energy-transition/pypsa-mcp) in
[`.mcp.json`](.mcp.json). Install [uv](https://docs.astral.sh/uv/) and use an
MCP client that reads this file; the server package is fetched when the client
starts it.

For PowerMCP's additional software integrations, install and configure it
separately by following its
[installation instructions](https://github.com/Power-Agent/PowerMCP#installation).
Some integrations require locally installed power-system software.
