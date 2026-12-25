# PantryPilot

PantryPilot is an MCP server designed for a voice-based kitchen assistant. It helps people decide what to cook from their pantry and use ingredients before they expire.

The server exposes tools for checking inventory and expiry dates, suggesting recipes, planning meals, managing a grocery list, and summarizing potential waste and nutrition.

## Run locally

Use Node.js 18 or newer. Run `npm start` from the repository root, then configure your MCP client to use `http://localhost:8787/mcp`. The `/health` endpoint can be used to check that the server is running. Set `PORT` to override the default port.

## Check the demo

Run `npm test` to exercise MCP initialization, tool discovery, expiry checks, recipes, meal planning, and waste and nutrition summaries. The test starts its own server on port 8799.

The reference setup uses sample inventory. Treat this as a local demo and use sample data while evaluating it.
