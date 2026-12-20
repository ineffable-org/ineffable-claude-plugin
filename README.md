# Ineffable

Search and read your Ineffable notes and tasks, and review your planner in Claude. Add this plugin from the Claude directory, then connect Ineffable and sign in to the account whose data you want to use. Ineffable asks for read access to notes and tasks. You can disconnect it later in Ineffable account settings.

## Try these prompts

- “Find my notes about the project launch.”
- “What open tasks do I have today?”
- “Show my planner for this week.”

## Data and privacy

When you ask Claude to use Ineffable, Claude sends the search terms or date and status filters needed for that request to the Ineffable MCP service at `https://mcp.infb.app/mcp`. The service uses your OAuth authorization to request matching notes, tasks, or planner data from Ineffable and returns the results to Claude. The plugin has read-only access and does not create, update, or delete Ineffable data.

The plugin does not keep a local copy of your notes or task content. Ineffable keeps the original account content until you request account deletion. The MCP service keeps encrypted OAuth grant and refresh-token records for up to 30 days; revoking the connection removes its authorization records. Operational logs can include account IDs, IP address, user-agent, operation type, status, timing, and result counts for up to seven days, but not note or task content or search terms. Claude processes the returned content to answer your request. See the [Ineffable privacy policy](https://infb.app/privacy) for service-wide privacy information.

## Support

For account and connection help, contact [Ineffable support](https://infb.app/terms-of-service#contact).
