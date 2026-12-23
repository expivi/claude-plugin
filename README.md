# Expivi

Set up and manage your Expivi product configurator catalogs, product offers, prices, rules and media from Claude.

Expivi is a 3D and 2D product configurator platform for manufacturers and retailers. This plugin adds the Expivi connector to Claude. The connector gives your assistant access to the Expivi back office of your team, so you can read and manage your configurator setup in plain language.

## What you can do

With it, your assistant can:

- Browse catalogs, categories, product offers and their attributes and values.
- Create and update product offers, attributes, attribute values and categories.
- Set up prices: base prices, price variations, surcharges per attribute value and bill-of-materials prices.
- Build and review configuration rules, such as warnings, hidden attributes or allowed value combinations.
- Manage the media library, layouts, 2D visualizations, templates, forms, offer configurations and hooks.
- Translate attributes and their values into other languages of your team.
- Check what uses a record before deleting it.

Tools that change data ask for confirmation in your assistant before they run.

## What you need

You need an Expivi account on a team with the V2 back office. Some tools need a module or a role permission, for example the Script Engine tools.

## Install

1. Open the plugins page of Claude: <https://claude.ai/customize/plugins>.
2. Find the Expivi plugin and select **Add**.

Claude saves the plugin to your Claude account. Claude Code downloads the plugin at the next session start with the same account.

## Sign in

The plugin contains one remote MCP server, `https://expivi.net/mcp`. The server uses OAuth sign-in.

- **claude.ai and Cowork:** open the Expivi plugin from your plugins. Under **Connectors**, add or connect Expivi. Then sign in with your Expivi credentials.
- **Team and Enterprise plans:** an Owner adds the connector for the organization first. Then each member connects with their own Expivi account.
- **Claude Code:** run `/mcp`, select the Expivi server and sign in from its menu.

The connector acts as the signed-in Expivi user, on their own team, with that user's permissions.

## Data

The plugin contains no code and runs nothing on your computer. It contains only the address of the Expivi MCP server. When your assistant uses an Expivi tool, Claude sends the request to `https://expivi.net/mcp`. The server reads or changes the data of your Expivi team and returns the result to Claude. The plugin sends data to no other destination.

## Documentation and support

- Documentation: <https://docs.expivi.com/docs/ai/use-expivi-mcp>
- Support: <https://www.expivi.com/contact-us/>
- Privacy statement: <https://www.expivi.com/privacy-statement/>
