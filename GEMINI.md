# SportsDataHQ for Gemini CLI

This extension connects Gemini CLI to the SportsDataHQ MCP server at https://mcp.sportsdatahq.com/mcp.
One key covers the NHL, NFL, NBA, MLB, soccer, tennis, golf, UFC and cricket: schedules, results,
team and player stats, injuries, and betting odds as data.

## Setup

1. Get a free key at https://sportsdatahq.com/signup. The free tier includes 1,000 credits per month.
2. Set the key as an environment variable before you start Gemini CLI:

   export SPORTSDATAHQ_API_KEY=your_key

3. Restart Gemini CLI. The extension sends the key in the x-api-key header.

## How to use it

- Start with list_sports, then find_tool with a few words ("shot locations", "player props").
- describe_tool shows a tool's arguments and price. run_tool runs it.
- list_sports, find_tool and describe_tool are free. run_tool costs the credits of the tool it runs.
- If a call fails with an auth error, check that SPORTSDATAHQ_API_KEY is set in the shell that launched Gemini CLI.
- Odds are information. Do not recommend a bet or work out a stake.
- Docs: https://app.sportsdatahq.com/docs
