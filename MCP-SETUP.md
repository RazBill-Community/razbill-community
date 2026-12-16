# AI Connections (MCP) — Setup Guide

## What MCP does

MCP (Model Context Protocol) lets an MCP-compatible AI client connect to selected RazBill tools. MCP is optional; normal billing works without it. RazBill does not include an AI model.

## Create a connection

1. Sign in to RazBill as the business owner or an authorized administrator.
2. Open **Settings → AI Connections (MCP)**.
3. Choose **Read only** or **Manage basics**.
4. Give the connection a name you recognize.
5. Create the connection and copy the token when it is displayed. The token is shown once.
6. Add the endpoint and Bearer token to your MCP-compatible client, following that client's instructions.

The endpoint is `/mcp` on your RazBill installation. It uses Streamable HTTP and JSON-RPC 2.0.

## Read-only tools

- `get_sales_summary`
- `search_customers`
- `search_products`
- `list_unpaid_invoices`

## Manage Basics tools

- `create_customer`
- `create_supplier`
- `create_product`
- `create_expense`

Write tools require `confirm: true`. The AI client should obtain your approval before calling a write tool. Creating a product starts it at zero stock; it does not create a stock movement.

Manage Basics does not allow the AI client to finalize invoices, record payments, create purchases, process returns, adjust stock, cancel transactions or delete records. These operations are not exposed as MCP write tools in this release.

## Business and role restrictions

Each connection is pinned to one business. RazBill checks the user's active membership against that business for each request. Manage Basics is limited to owner, admin or manager roles.

## Revoke a connection

If a token is exposed or no longer needed:

1. Open **Settings → AI Connections (MCP)**.
2. Find the connection.
3. Revoke it.

Revoking the connection invalidates its token. Create a new connection if you still need access.

## Keep tokens safe

Treat an MCP token like a password. Never post it in public issues, screenshots, source repositories or shared documents. Give each connection only the permission it needs and review write actions before confirming them.

For the in-app guide, open the AI Connections page and choose **User Guide**.
