# Black Swan | Invoice checks for purchasing teams

[View a worked example](https://fifty-million-agent-gateway.onrender.com/invoice-check) · [Download an example CSV](https://fifty-million-agent-gateway.onrender.com/examples/three-way-match.csv) · [OpenAPI](https://fifty-million-agent-gateway.onrender.com/openapi.json)

A vendor invoices 100 units at $27. The purchase order says $25 and the receiving team has logged 90 units. The report flags $450 for review, split between $270 of unconfirmed quantity and $180 of price variance on received units. Check delivery records and approved changes before drawing conclusions.

| Task | Price per batch on Base | Request and response |
| --- | ---: | --- |
| Check arithmetic on up to 1,000 invoice lines | 1 USDC | [Inspect JSON](https://fifty-million-agent-gateway.onrender.com/examples/invoice-lines) |
| Match purchase orders, receipts and invoices | 10 USDC | [Inspect JSON](https://fifty-million-agent-gateway.onrender.com/examples/three-way-match) |
| Match invoices to payments | 1 USDC | [Inspect JSON](https://fifty-million-agent-gateway.onrender.com/examples/reconcile) |

## Check invoice arithmetic

[Get a free quote](https://fifty-million-agent-gateway.onrender.com/invoice-check?utm_source=github&utm_medium=readme#lines) using two fictional lines. The second bills $11 for four units at $2.50. The report flags the $1 difference and identifies the source row.

To preview the price without spending funds, run this unsigned request. Expect HTTP 402. For a paid report, review the amount and recipient in an x402 client before approving payment.

```sh
curl -i https://fifty-million-agent-gateway.onrender.com/v1/data/invoice-lines \
  -H 'Content-Type: application/json' \
  --data '{"lines":[{"id":"A1","quantity":12,"unitMinor":325,"totalMinor":3900},{"id":"A2","quantity":4,"unitMinor":250,"totalMinor":1100}]}'
```

Use unique anonymous line IDs, whole quantities and integer amounts in one minor unit such as cents. Exclude tax and discounts. Positive differences mean the bill exceeds quantity times unit price. The service checks arithmetic only.

## Compare bank and ledger CSV files offline

A ledger entry of $800 can match two bank entries of $500 and $300 in total. Ledger Match flags the repeated reference so you can verify the split. Compare up to 10,000 rows per file on a desktop and export exceptions with source row numbers. Both files need shared references and a single signed amount column.

[Try three sample statements](https://black-swan-quote-engine.onrender.com/ledger-match.html) · [Get the one-time download on Selar](https://selar.com/f887qzh873?utm_source=github&utm_medium=readme)

## Try an unsigned quote

The following commands use only sample data. Expect HTTP 402. No wallet or payment is needed to view a quote.

```sh
host=https://fifty-million-agent-gateway.onrender.com
curl -fsS "$host/examples/three-way-match" | jq '.request' > example-orders.json
curl -i -H 'Content-Type: application/json' --data-binary @example-orders.json "$host/v1/data/three-way-match"
```

Use an x402 client to review the exact price, asset and recipient before authorizing a paid call. Never send wallet keys or bank details. MCP clients can call `invoice_match_example` with no arguments at [the gateway](https://fifty-million-agent-gateway.onrender.com/mcp) for a free fixed example.

For three-way matching, send complete records for each purchase order line. Use one currency per batch, positive whole quantities, prices in minor units and consistent units of measure. Keep identifiers opaque and unique within each document type. Exclude credits, taxes, refunds and freight. Limit each request to 10,000 combined rows and 4 MB. This service compares supplied records. It does not approve invoices or move supplier funds.

## 50M Agent Utility Gateway

[View all routes and prices](https://fifty-million-agent-gateway.onrender.com/.well-known/x402). The name refers to internal logical slots. Usage and sales are measured separately.

- Network — Base mainnet USDC
- Pay-to — 0xf744573cdfFC211163c11c0a31730851Da78f708
- Facilitator — PayAI
