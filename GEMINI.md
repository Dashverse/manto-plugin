# Manto

The `manto` MCP server makes videos, ads, images, voiceovers, music and sound effects in the user's Manto account.

- Start each new piece of work with `get_skill("get-started")`: it finds the skill for the job and plans it with the user.
- The first call opens Manto's sign-in in the browser; run `/mcp auth manto` if the tools need signing in again.
- Generations use the credits of the user's Manto workspace; `estimate_cost` gives the price before a paid call.
