![Samba logo](assets/icon-512.png)

# Samba MCP

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-sambahq-samba-mcp-a597d20c/badge.svg)](https://www.tensorblock.co/mcp/servers/github-sambahq-samba-mcp-a597d20c)

[![mcptry](https://mcptry.com/badge/com.sambahq/mcp)](https://mcptry.com/servers/com.sambahq/mcp)

Run your tour business from your AI tools.

Samba MCP connects Claude, ChatGPT and other MCP clients to [Samba](https://www.sambahq.com), the booking and payments system for tour and activity businesses. Operators ask questions in plain language and get answers from their live Samba data: a chart of this season's bookings and revenue, the balances due in the next two weeks and the installments that failed, tomorrow's participant list with missing medical forms, or seats left on every departure.

Setup takes a few minutes: paste `https://mcp.sambahq.com` into your AI tool, sign in to Samba and approve the workspace. There's no code and no API key.

## What you get

- Reports and charts from live booking and revenue data
- Balances due, installments and failed payments at a glance
- Participant lists and missing traveler forms for any departure
- Seats left on every departure
- Invoices, transactions, cancellation requests, discount codes and gift cards
- Hosted at mcp.sambahq.com, nothing to install
- OAuth sign-in approved by a workspace Owner or Admin, one workspace per connection
- See and disconnect every AI tool from Samba settings

## Example prompts

- "Chart this season's bookings and revenue by month, split by experience, and tell me what changed."
- "Which balances are due in the next two weeks, and which installments failed?"
- "Who's on tomorrow's 7am kayak tour, and who hasn't filled in the medical form?"
- "How many seats are left on every March departure?"
- "Which departures next month are less than half full?"
- "Find the invoice for booking SMB-2026-000123 and give me the PDF link."

## Connect

You need to be an Owner or Admin of the Samba workspace. Whichever tool you use, your browser opens Samba's consent screen, where you sign in, pick the workspace and approve.

### Claude (claude.ai and Claude Desktop)

1. Open Settings → Connectors → Add custom connector.
2. Paste `https://mcp.sambahq.com` and click Add.
3. Click Connect.

[Claude setup guide](https://www.sambahq.com/integrations/claude)

### ChatGPT

1. Open Settings → Plugins → Add → Add custom MCP server.
2. Paste `https://mcp.sambahq.com`, choose OAuth and create it as a plugin.
3. Click Connect.

The official Samba plugin in ChatGPT's directory connects to `https://mcp.sambahq.com/chatgpt` instead. It has the same tools except the three waiver ones: `list_waivers`, `get_waiver` and `get_waiver_pdf_link`.

[ChatGPT setup guide](https://www.sambahq.com/integrations/chatgpt)

### Claude Code

```bash
claude mcp add --transport http samba https://mcp.sambahq.com
```

Then run `/mcp` in Claude Code and pick `samba` to sign in.

### Gemini CLI

```bash
gemini extensions install https://github.com/sambahq/samba-mcp
```

Then run `/mcp auth samba` in Gemini CLI to sign in.

### Claude Code plugin

This sets up the same server as the `claude mcp add` command above, so you only need one of the two.

```
/plugin marketplace add sambahq/samba-mcp
/plugin install samba@samba
```

Then run `/mcp` and pick `samba` to sign in.

### Other MCP clients

Add Samba as a remote (streamable HTTP) server. This works with clients whose sign-in returns only to your own computer (`localhost` or `127.0.0.1`):

```json
{
  "mcpServers": {
    "samba": { "type": "http", "url": "https://mcp.sambahq.com" }
  }
}
```

Samba accepts sign-ins that return to claude.ai, chatgpt.com or your own computer, and refuses a client that also registers any other return address.

## Tools

The server has 38 tools. The `list_*` tools return up to 100 records per page and can be limited to records changed since a given time, on top of the filters below.

### Workspace

- `get_workspace`: The connected workspace's name, default currency, timezone and languages.

### Experiences and departures

- `list_experiences`: The tours and activities you sell, with their packages, passenger types, prices and add-ons, filtered by status or type.
- `get_experience`: One experience with its description, packages, passenger types, add-ons, pickup points, cancellation policy and the resources it needs.
- `list_departures`: Scheduled dates with their start and end, capacity, seats left and price range, filtered by date, experience, status or reference.
- `get_departure`: One departure with its capacity, seats left, price range and whether it can be booked.
- `list_resources`: The vehicles, boats, rooms and equipment your experiences share, with their units and seats per unit, filtered by category or archived state.
- `get_resource`: One resource with its units, seats per unit and turnaround time.
- `list_resource_downtime`: Periods when units of a resource are out of service, filtered by resource or date.
- `get_resource_downtime_record`: One downtime period: which resource, how many units, and from when to when.

### Bookings and requests

- `list_bookings`: Bookings with their customer, participants, add-ons and amounts (total, paid and outstanding), filtered by status, payment status, source, departure, customer, reference or creation date.
- `get_booking`: One booking with its participants, add-ons, amounts, payment schedule, pickup, discount code, cancellation terms and waiver status.
- `list_booking_requests`: Requests for private tours and for departures that need your approval, filtered by status, experience, customer or departure.
- `get_booking_request`: One booking request with the dates, party and package asked for, your decision and the booking it led to.
- `list_cancellation_requests`: Travelers' requests to cancel, with the refund asked for, the refund your policy suggests and the refund sent, filtered by status or booking.
- `get_cancellation_request`: One cancellation request with the traveler's reason, its status, your reply and the refund amounts.

### Customers and leads

- `list_customers`: Travelers who booked or inquired, with their contact details, store credit and booking history, filtered by email.
- `get_customer`: One customer with their contact details, store credit and booking history.
- `list_opportunities`: Leads from abandoned checkouts, waitlists, pre-sale interest, the inquiry form and brochure downloads, filtered by source, stage, experience, departure, customer or email.
- `get_opportunity`: One lead with its source, stage, contact, estimated value and the experience or departure it is about.
- `list_newsletter_opt_ins`: Customers and leads who agreed to receive your news, with their bookings and what they spent, filtered by type or email.

### Traveler forms and waivers

- `list_tasks`: The questions and forms travelers fill in for a booking, such as passport details or dietary needs, filtered by scope or type.
- `get_task`: One task with its question, answer type and options, who answers it and when it is due.
- `list_task_answers`: Travelers' answers and whether each one is completed, filtered by booking, participant, task or completion.
- `get_task_answer`: One answer: the task, who answered and what they answered.
- `get_task_answer_file_link`: A download link for a file a traveler uploaded as an answer.
- `list_waivers`: Signed waivers with who signed, for whom, their answers and how identity was confirmed, filtered by booking, participant, departure or status.
- `get_waiver`: One signed waiver with the same details.
- `get_waiver_pdf_link`: A download link for a signed waiver's PDF.

### Payments and invoices

- `list_transactions`: Payments, refunds, store credit, gift card money, disputes, write-offs and adjustments, filtered by kind, status, booking, customer, gift card or date.
- `get_transaction`: One transaction with its kind, status, amount, payment method and the booking, installment or gift card it belongs to.
- `list_invoices`: Invoices and credit notes with their lines, VAT and payments, filtered by kind, status, booking, gift card or issue date.
- `get_invoice`: One invoice or credit note with its lines, VAT and payments.
- `get_invoice_pdf_link`: A download link for an invoice's PDF.

### Discount codes and gift cards

- `list_discount_codes`: Discount codes with their value, limits and redemptions, filtered by status, experience or code.
- `get_discount_code`: One discount code with its value, what it applies to, its limits, validity and redemptions.
- `list_gift_cards`: Gift cards with their value, remaining balance and status, filtered by status, channel, customer or code.
- `get_gift_card`: One gift card with its initial value, remaining balance, status, validity and who bought it.

### Feedback

- `get_more_tools`: Tells Samba what you wanted when no other tool covers it. Samba uses these notes to decide what to add next.

The three download-link tools (`get_invoice_pdf_link`, `get_task_answer_file_link` and `get_waiver_pdf_link`) return a link that works for 5 minutes without signing in.

## Sign-in and security

- Sign-in uses OAuth 2.1 with dynamic client registration and PKCE. There is no API key to create or store.
- An Owner or Admin approves the connection on Samba's consent screen and picks one workspace. To use a second workspace, connect again and pick that one.
- The consent screen is shown on every connection, even if you approved the same AI tool before.
- Owners and Admins see every connected AI tool under Settings → Integrations → Connect your AI, and can disconnect any of them, including one a colleague approved.
- A connection ends when the person who approved it stops being an Owner or Admin of the workspace.
- Each connection can make 120 tool calls per minute.

## Pricing

Samba MCP is included in every Samba workspace at no extra cost.

## Links

- [Samba MCP overview](https://www.sambahq.com/features/ai-connector)
- [MCP documentation](https://api-docs.sambahq.com/#mcp)
- Setup guides for [Claude](https://www.sambahq.com/integrations/claude) and [ChatGPT](https://www.sambahq.com/integrations/chatgpt)
- Official MCP Registry name: `com.sambahq/mcp`
- Support: [hello@sambahq.com](mailto:hello@sambahq.com)

## About this repository

Samba hosts and operates the server. This repository holds its listing files: `server.json`, the plugin and extension manifests, and the logo. Send issues and questions to [hello@sambahq.com](mailto:hello@sambahq.com) or open a GitHub issue.

## License

[MIT](LICENSE). It covers the docs and manifests in this repository.
